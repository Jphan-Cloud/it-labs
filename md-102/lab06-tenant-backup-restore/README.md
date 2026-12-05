# Lab 06 – Intune & Entra Tenant Backup and Restore

![Status](https://img.shields.io/badge/status-complete-brightgreen) ![Platform](https://img.shields.io/badge/platform-Windows%2011-blue) ![Intune](https://img.shields.io/badge/Microsoft-Intune-0078D4) ![Entra](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4)

## Business Scenario

A lab tenant, a POC tenant, or a pre-production tenant built on a time-limited trial will stop working the day the trial expires. If the policies, Autopilot profiles, Conditional Access rules, and group assignments inside it were built by hand in the GUI, they are lost too. The same problem shows up in production as a tenant-to-tenant migration (acquisition, divestiture, rebrand) or when a Global Admin wants a known-good copy of configuration before a large change.

This lab captures a complete, portable snapshot of a tenant so it can be:

1. Restored into a fresh trial tenant to continue lab work without rebuilding from scratch
2. Diffed against a future state to prove exactly what changed
3. Carried into a new tenant during a migration
4. Kept off-tenant as an independent record of configuration

The backup is JSON for policies and CSV for identity, small enough to store in a homelab and portable enough to sanitize for a public repo.

---

## Architecture

```mermaid
flowchart LR
    A[JphanLabs tenant<br/>Entra + Intune] -->|Microsoft Graph API<br/>beta endpoint| B[Admin PC<br/>PowerShell 5.1]
    B --> C[IntuneManagement tool<br/>GUI bulk export]
    B --> D[Microsoft.Graph<br/>PowerShell SDK]
    C --> E[(Intune JSON<br/>per object)]
    D --> F[(users.csv<br/>groups.csv)]
    E --> G[ZIP archive]
    F --> G
    G --> H[Debian homelab<br/>10.0.0.12]
    G --> I[Sanitized sample<br/>→ GitHub portfolio]
```

| Component | Purpose in this lab |
|-----------|--------------------|
| Microsoft Graph (beta) | Single API surface for everything in Intune and Entra |
| IntuneManagement (Mikael Karlsson) | Open-source WPF tool that bulk-exports and bulk-imports Intune and selected Entra objects as JSON |
| Microsoft Graph PowerShell SDK | Pre-consents Graph scopes and exports identity objects the tool doesn't cover (users, full group membership) |
| Microsoft Graph Command Line Tools enterprise app (App ID `14d82eec-...`) | The shared Entra app both the tool and the SDK sign in as; pre-consenting scopes here unlocks the tool |
| PowerShell 5.1 (host) | Runs the installer and the Graph SDK |
| Debian homelab (`10.0.0.12`) | Durable off-tenant storage, reached over SSH |
| GitHub `it-labs` repo | Public portfolio location for a sanitized sample and this procedure |

---

## Environment

| Item | Details |
|------|---------|
| Source tenant | `JphanLabs.onmicrosoft.com` (Microsoft 365 Business Premium trial) |
| Source admin | Global Administrator (`johnphan@jphanlabs.onmicrosoft.com`) |
| Admin PC | Windows 11 Pro, PowerShell 5.1 |
| Tool | IntuneManagement 3.11.0 (GitHub: `Micke-K/IntuneManagement`) |
| Graph modules | `Microsoft.Graph.Authentication 2.42.0`, `Microsoft.Graph.Users`, `Microsoft.Graph.Groups` |
| Working folder | `C:\IntuneBackup` |
| Backup folder | `C:\IntuneBackup\JphanLabs-2026-12-05` |
| Off-tenant copy | `homelab@10.0.0.12:~/backups/intune/` |

---

## Build Steps

### Phase 1 – Prepare the PowerShell Environment ✅

PowerShell 5.1 defaults to TLS 1.0, which the PowerShell Gallery refuses. The first module install fails until TLS 1.2 is forced for the session and the NuGet provider is in place.

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

# PS 5.1 only — PowerShell 7 already defaults to TLS 1.2
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force

Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force -AllowClobber
Get-Module Microsoft.Graph.Authentication -ListAvailable | Select Name, Version
```

> If the first `Install-Module` returns `Unable to resolve package source 'https://www.powershellgallery.com/api/v2'`, TLS 1.2 wasn't set. That one line fixes it (see [Issue #1](#issues--fixes)).

### Phase 2 – Pre-Consent Graph Scopes ✅

The most important step. The IntuneManagement tool signs in with `.default`, which grants only the scopes **already consented** for the shared `Microsoft Graph Command Line Tools` enterprise app (App ID `14d82eec-204b-4c2f-b7e8-296a70dab67e`). On a fresh trial, the initial sign-in prompt only asks for *Sign you in and read your profile*, so nothing else is granted, and every export in Phase 4 fails with **403 Forbidden**.

Pre-consenting the full scope set up front, using the same App ID the tool uses, unlocks everything in one approval.

```powershell
Connect-MgGraph -Scopes `
  "User.ReadWrite.All","Group.ReadWrite.All", `
  "DeviceManagementConfiguration.ReadWrite.All","Policy.Read.All", `
  "Policy.ReadWrite.ConditionalAccess","Application.Read.All", `
  "Agreement.ReadWrite.All","DeviceManagementScripts.ReadWrite.All", `
  "DeviceManagementApps.ReadWrite.All","Organization.ReadWrite.All", `
  "DeviceManagementServiceConfig.ReadWrite.All","DeviceManagementRBAC.ReadWrite.All", `
  "CloudPC.ReadWrite.All"
```

The browser opens the Microsoft sign-in dialog:

1. Pick **Work or school account** (not a personal MSA)
2. Sign in as the tenant's Global Administrator
3. On the permissions screen, **check "Consent on behalf of your organization"**
4. **Accept**

PowerShell confirms: `Welcome to Microsoft Graph!` and `Connected via delegated access using 14d82eec-204b-4c2f-b7e8-296a70dab67e`.

📸 *Screenshots: the full permissions list with "Consent on behalf of your organization" checked, and the PowerShell welcome banner showing the same App ID the tool will use*

> Without this phase, Phase 4 produces a folder of empty stubs and a console full of 403s (see [Issue #2](#issues--fixes)).

### Phase 3 – Install and Launch IntuneManagement ✅

```powershell
mkdir C:\IntuneBackup
cd C:\IntuneBackup

Invoke-WebRequest -Uri "https://github.com/Micke-K/IntuneManagement/archive/refs/heads/master.zip" `
  -OutFile "IntuneManagement.zip"
Expand-Archive -Path .\IntuneManagement.zip -DestinationPath .
Rename-Item .\IntuneManagement-master .\IntuneManagement

cd .\IntuneManagement
.\Start-WithConsole.cmd      # PS 5.1 (host)
# .\Start-WithConsole_PS7.cmd  # PS 7 alternative
```

`Start-WithConsole.cmd` opens the WPF GUI **and** keeps a console window visible behind it. The console is where every Graph call, warning, and 403 is logged — it is the single most useful piece of diagnostic output in this tool.

In the GUI:

1. Accept the welcome banner (**Accept conditions** → **OK**)
2. Click the person icon (top right) → **Sign in**
3. Use the same Global Admin account from Phase 2

Because the scopes were pre-consented, this sign-in is silent — no new permissions prompt. Top-right shows the tenant display name (`Jphan Labs`), which is the confirmation the tool is pointing at the right tenant before anything is exported.

📸 *Screenshots: the WPF main window with the object-type sidebar, and the top-right account chip showing the correct tenant*

### Phase 4 – Bulk Export Intune and Entra Objects ✅

**Bulk → Export** opens the export dialog.

| Setting | Value | Why |
|---------|-------|-----|
| Export root | `C:\IntuneBackup\JphanLabs-2026-12-05` | A dated subfolder keeps backups separate across runs |
| Name filter | *(empty)* | Export every object, not a subset |
| Add object name to path | ✅ | Objects land under readable folders, not GUIDs |
| Export Assignments | ✅ | Captures which groups each policy targets |
| Add company name to path | ✅ | Tool creates a `Jphan Labs` subfolder, helpful when restoring to a different tenant later |
| Export script | ✅ | Saves the body of PowerShell / shell scripts, not just metadata |
| Export application file | ❌ | Skips `.intunewin` binaries (can be gigabytes, often fails for store apps); metadata is enough to re-link installers on restore |
| Export Policy File | ✅ | Needed for Settings Catalog policies |
| Objects to export | **Select All** | Every object type is in scope |

Click **Export**. Watch the background console. A successful run logs one `Export <ObjectType> objects` block per type, with an `Export <ObjectType>: <Name>` line for each object found.

**What came out of the JphanLabs tenant:**

| Category | Objects captured |
|----------|------------------|
| Autopilot | `AP_UserDriven_EntraJoin` (Lab 01) |
| Enrollment Status Page | `ESP_Lab01` (Lab 01), default ESP |
| Compliance Policies | `Compliance_Lab01` (Lab 01) |
| Settings Catalog | `BitLocker_Lab01`, `LAPS_Lab01` (Lab 01) |
| Conditional Access | `CA01 – Require compliant device for M365` (Lab 01) |
| Feature Updates | `FUP_Broad`, `FUP_Pilot` (Lab 02) |
| Update Policies | `URing_Broad`, `URing_Pilot` (Lab 02) |
| Applications | Google Chrome Enterprise, Microsoft 365 Apps |
| Authentication Strengths | MFA, Passwordless MFA, Phishing-resistant MFA (built-ins) |
| Enrollment Restrictions / Intune Branding | Defaults |
| Groups | Group references pulled automatically from assignments |

> Three object types returned **403 Forbidden** even with the full scope set: `Device Categories` (needs `DeviceManagementManagedDevices.Read.All`, out of scope for this lab), `Inventory Policies` (preview feature, unused in this tenant), and `W365 Provisioning Policies / User Settings` (Windows 365 Cloud PC, not included in a Business Premium trial). None affect the MD-102 build.

📸 *Screenshots: the export dialog with every option set as above, and the console showing the final `Bulk export finished` banner*

### Phase 5 – Export Entra Users and Full Group Membership ✅

The tool pulls group **references** from assignments but does not export the user list or full membership. The Graph SDK fills that gap.

```powershell
Install-Module Microsoft.Graph.Users  -Scope CurrentUser -Force -AllowClobber
Install-Module Microsoft.Graph.Groups -Scope CurrentUser -Force -AllowClobber

# Installing modules can reset the Graph session; reconnect before using them
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All"

# Users
Import-Module Microsoft.Graph.Users
Get-MgUser -All |
  Select Id, DisplayName, UserPrincipalName, AccountEnabled, JobTitle, Department, Mail |
  Export-Csv C:\IntuneBackup\JphanLabs-2026-12-05\users.csv -NoTypeInformation

# Groups + members
Import-Module Microsoft.Graph.Groups
Get-MgGroup -All | ForEach-Object {
  $g = $_
  $members = @()
  try {
    $members = Get-MgGroupMember -GroupId $g.Id -All -ErrorAction Stop |
      ForEach-Object { $_.AdditionalProperties.userPrincipalName }
  } catch {}
  [PSCustomObject]@{
    DisplayName     = $g.DisplayName
    Id              = $g.Id
    GroupTypes      = ($g.GroupTypes -join ';')
    SecurityEnabled = $g.SecurityEnabled
    MailEnabled     = $g.MailEnabled
    MembershipRule  = $g.MembershipRule
    Members         = ($members -join ';')
  }
} | Export-Csv C:\IntuneBackup\JphanLabs-2026-12-05\groups.csv -NoTypeInformation
```

Verify:

```powershell
Import-Csv C:\IntuneBackup\JphanLabs-2026-12-05\users.csv  | Measure-Object | Select Count
Import-Csv C:\IntuneBackup\JphanLabs-2026-12-05\groups.csv | Measure-Object | Select Count
```

JphanLabs tenant result: **4 users, 7 groups**.

> Dynamic groups (like `SG-Autopilot-Devices` from Lab 01) export their membership rule, not a member list, which is exactly what is needed on restore. The rule recreates the group with the same behavior in a new tenant even though the member GUIDs will be different.

### Phase 6 – Verify, Archive, and Store Off-Tenant ✅

```powershell
cd C:\IntuneBackup\JphanLabs-2026-12-05
Get-ChildItem -Recurse -Directory | Select Name
Get-ChildItem -Recurse -File | Measure-Object | Select Count
```

JphanLabs tenant result: **12 object-type folders + Groups folder + users.csv + groups.csv = 24 files**.

```powershell
Compress-Archive -Path C:\IntuneBackup\JphanLabs-2026-12-05 `
  -DestinationPath C:\IntuneBackup\JphanLabs-2026-12-05.zip
```

Result: ~42 KB (all JSON / CSV, no binaries).

Copy off-tenant to the Debian homelab:

```powershell
ssh homelab@10.0.0.12 "mkdir -p ~/backups/intune"
scp C:\IntuneBackup\JphanLabs-2026-12-05.zip homelab@10.0.0.12:~/backups/intune/
ssh homelab@10.0.0.12 "ls -lh ~/backups/intune/"
```

Verified `-rw-rw-r-- 1 homelab homelab 42K` on `10.0.0.12`.

---

## Restore Procedure (When a New Trial Starts)

The IntuneManagement tool reads JSON back the same way it wrote it. The outline below is the plan for the next trial; it will be built out as its own lab.

1. Spin up a new M365 Business Premium trial (new tenant, new admin UPN)
2. Repeat Phases 1–2 against the new tenant to install modules and pre-consent scopes
3. Launch the tool, sign in to the new tenant, verify the top-right chip shows the new tenant name
4. Recreate the `SG-Lab-Users` and `SG-Autopilot-Devices` groups first (assignments reference them)
5. **Bulk → Import** → point at `C:\IntuneBackup\JphanLabs-2026-12-05`
6. Review each object before confirming; accept assignment fixups when prompted
7. Re-register device hardware hashes in Autopilot (device hashes are tenant-specific)
8. Re-upload any Win32 `.intunewin` installer binaries (metadata was exported, binaries were not)
9. Switch Conditional Access policies back to **Report-only** until a device has enrolled and reported compliant

> Items that cannot be exported and have to be rebuilt in the new tenant: Autopilot device hardware hashes, Apple MDM push certificate, SCEP / PKCS connectors, any secret (passwords, VPN pre-shared keys, SMTP credentials) which export as placeholders.

---

## Issues & Fixes

| # | Symptom | Root cause | Fix |
|---|---------|-----------|-----|
| 1 | `WARNING: Unable to resolve package source 'https://www.powershellgallery.com/api/v2'` on the first `Install-Module` | PowerShell 5.1 defaults to TLS 1.0/1.1, which the PowerShell Gallery no longer accepts | Ran `[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12` in the session, then `Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force`, then retried with `-AllowClobber`. Lesson: on PS 5.1, always set TLS 1.2 before the first Gallery call |
| 2 | Bulk export produced empty folders. The console showed `WARNING: Missing scopes: User.ReadWrite.All, Group.ReadWrite.All, DeviceManagementConfiguration.ReadWrite.All, ...` followed by a `403 Forbidden` on every object type | The tool signs in with `.default`, which only grants scopes **already consented** to the shared `Microsoft Graph Command Line Tools` app in this tenant. The initial sign-in pop-up only asked for *Sign you in and read your profile*, so nothing else was ever granted | Ran `Connect-MgGraph -Scopes ...` with the full list, checked *Consent on behalf of your organization* on the admin consent screen, signed out and back in in the tool. The second export produced real JSON. Lesson: pre-consent scopes **before** launching a `.default`-based tool |
| 3 | Clicked the person icon → the account menu popped up, the title bar changed to **(Not Responding)**, and sign-out was unreachable | WPF app blocks the UI thread during the account operation | Force-closed the app from the taskbar and relaunched `Start-WithConsole.cmd`. A fresh launch picks up newly-consented scopes without needing to toggle sign-out |
| 4 | `Get-MgUser: The term 'Get-MgUser' is not recognized` | Only `Microsoft.Graph.Authentication` was installed; the `Users` submodule was missing | `Install-Module Microsoft.Graph.Users -Scope CurrentUser -Force -AllowClobber`, reconnected, retried |
| 5 | Right after installing `Microsoft.Graph.Users`, `Get-MgUser` returned `Authentication needed. Please call Connect-MgGraph` | Installing a Graph submodule while another Graph module is loaded resets the session state | Ran `Connect-MgGraph -Scopes "User.Read.All","Group.Read.All"` again, then retried. Same pattern repeats for `Microsoft.Graph.Groups` |
| 6 | `Import-Csv \| Measure-Object` showed `Count : 0` after the users export | The CSV was written only with a header because `Get-MgUser` had errored out (see #5) and the pipe into `Export-Csv` captured nothing | After the reconnect in #5, `Get-MgUser -All` returned 4 users and `Count : 4`. Lesson: after any `Install-Module` that resets Graph state, reconnect, then verify the record count before trusting the output |
| 7 | Three object types returned 403 even with the full scope set: `Device Categories`, `Inventory Policies`, `W365 Provisioning / User Settings` | Scopes outside the pre-consent list (`DeviceManagementManagedDevices.Read.All`) or features not available in a Business Premium trial (Windows 365 Cloud PC) | Accepted and documented. None of these are used in Labs 01–05, so the backup is still complete for this portfolio |

<details>
<summary>Common issues reference</summary>

| Symptom | Likely cause |
|---------|-------------|
| Export writes empty folders | Scopes not consented; `.default` is granting only what was pre-approved |
| 403 on a specific object type | That type's scope isn't in the consented set |
| Tool launches but sign-in pop-up never appears | Browser blocking pop-ups, or an older MSAL window hidden behind other windows |
| App gets permissions but still 403 on CA policies | Admin needs `Policy.ReadWrite.ConditionalAccess` **and** sign-in from a session with the right Entra role |
| Import fails on a policy | Referenced group doesn't exist in the target tenant yet; create groups before importing policies |
| Win32 app imports but won't install | Installer binary wasn't included in the export; re-upload the `.intunewin` manually |

</details>

---

## Cleanup

- Keep the archived ZIP on the Debian homelab (`~/backups/intune/`); delete the working copy under `C:\IntuneBackup\` when space is tight
- Sign out of the IntuneManagement tool
- Run `Disconnect-MgGraph` to end the Graph PowerShell session
- The pre-consented app permissions on `Microsoft Graph Command Line Tools` remain in Entra. Review them in **Entra → Enterprise applications → Microsoft Graph Command Line Tools → Permissions** and revoke if the tenant is production

---

## Skills Demonstrated

- Microsoft Graph PowerShell SDK: module install, scope selection, admin consent flow
- Microsoft Entra ID enterprise app consent model (`.default` vs explicit scopes, App ID `14d82eec-...`)
- Bulk export and restore design for Intune and Entra configuration
- Diagnosing 403 Forbidden errors by reading missing-scope warnings
- PowerShell 5.1 TLS 1.2 remediation and PowerShell Gallery troubleshooting
- Off-tenant backup strategy with SSH / SCP to a Linux homelab
- Repo hygiene: separating a production backup (private) from a sanitized portfolio sample (public)
