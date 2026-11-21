# Lab 02 – Update Management with Intune Update Rings

![Status](https://img.shields.io/badge/status-complete-brightgreen) ![Platform](https://img.shields.io/badge/platform-Windows%2011-blue) ![Intune](https://img.shields.io/badge/Microsoft-Intune-0078D4)

## Business Scenario

A company's IT team wants to roll out Windows quality updates (Patch Tuesday) and feature updates (version upgrades) in a controlled way instead of letting every device grab them on day one. The pattern most enterprises follow:

1. A small **Pilot ring** gets every update immediately and acts as the canary
2. A larger **Broad ring** gets the same updates on a delay, so a bad patch that bricks Pilot never reaches the rest of the fleet
3. If something goes wrong in Pilot, the Broad ring is **paused** before its deferral expires

This lab builds that two-ring pattern in Intune and uses the two Autopilot VMs from Lab 01 as the ring members.

---

## Architecture

```mermaid
flowchart TD
    MS[Microsoft Update servers]
    MS --> Pilot[URing_Pilot<br/>0-day deferrals]
    MS --> Broad[URing_Broad<br/>7-day quality · 30-day feature]
    Pilot --> LAB02[LAB-02<br/>canary]
    Broad --> LAB01[LAB-01<br/>delayed]
    LAB02 -. bad patch detected .-> Pause[⏸ Pause URing_Broad<br/>before deferral expires]
    Pause -. intervention .-> Broad
```

| Component | Role in this lab |
|-----------|------------------|
| Windows Autopilot | Re-deploys `W11-LAB-02` from the Clean-OOBE checkpoint so it enrolls against the Lab 01 tenant |
| Microsoft Intune – Update rings | The policy object that carries quality/feature deferrals and user-experience settings |
| Entra ID – Security groups | `SG-Updates-Pilot` and `SG-Updates-Broad` hold the device objects each ring targets |
| Windows Update for Business | The in-OS engine that honors the deferral values pushed down by Intune |

---

## Environment

This lab reuses the Lab 01 tenant and VMs. Nothing new was provisioned at the tenant level.

| Item | Details |
|------|---------|
| Tenant | `JphanLabs.onmicrosoft.com` (Microsoft 365 Business Premium trial from Lab 01) |
| Devices | `W11-LAB-01` and `W11-LAB-02` from Lab 01, redeployed via Autopilot |
| Build after deployment | Windows 11 **Version 26H2, OS Build 26300.9457** on both VMs |
| Users | `lab.user1`, `lab.user2` (licensed Business Premium, from Lab 01) |
| Intune objects reused | `SG-Autopilot-Devices`, `AP_UserDriven_EntraJoin`, `ESP_Lab01`, `BitLocker_Lab01`, `LAPS_Lab01`, `Compliance_Lab01`, `Microsoft 365 Apps`, `Google Chrome Enterprise` |

> Lab 01's Conditional Access policy `CA01` is left in **Report-only** during this lab so an accidental noncompliance during update testing doesn't block sign-in.

---

## Build Steps

### Phase 0 – Redeploy W11-LAB-02 via Autopilot ✅

`W11-LAB-02` was rolled back to its `Clean-OOBE` checkpoint and booted. The device was already registered in Autopilot from Lab 01 Phase 3, so the OOBE flow recognized the profile and launched the Autopilot sign-in automatically.

| Step | Result |
|------|--------|
| Sign in as `lab.user2@JphanLabs.onmicrosoft.com` | Authenticated with MFA via Authenticator |
| Enrollment Status Page | All three stages (Device prep, Device setup, Account setup) completed |
| Required apps installed by ESP | Microsoft 365 Apps and Google Chrome Enterprise |
| Windows Hello for Business PIN setup | **Skipped** — PIN setup errored, same behavior seen in Lab 01. Not required for this lab. |
| Hyper-V console connection | **Basic Session** mode required (Enhanced Session Mode fails because Autopilot-provisioned users are not in the local Remote Desktop Users group) |

**Winver baseline**

```text
Windows 11 Version 26H2 (OS Build 26300.9457)
```

![winver baseline on W11-LAB-02](screenshots/00d-winver-baseline.png)
*Baseline Windows version after Autopilot. The identical build on both VMs makes any post-ring divergence attributable to ring policy.*

**Both devices visible and compliant in Intune**

![Both LAB devices in Intune, compliant, same build](screenshots/00e-devices-in-intune.png)
*`LAB-6821636545` (lab.user1, originally `W11-LAB-01`) and `LAB-8927379989` (lab.user2, redeployed `W11-LAB-02`). Both Intune-managed, Corporate, Compliant, on build 10.0.26300.9457. The portal truncates the trailing digit of each device name — the full names are `LAB-68216365451` and `LAB-89273799899` as shown in the Entra group member lists below.*

> **Hyper-V tip:** when connecting to a VM running an Entra-joined Autopilot session, flip **View → Enhanced Session off** or press `Ctrl + Alt + Break`. Enhanced Session Mode requires the signed-in user to be in the local Administrators or Remote Desktop Users group; Autopilot users start in neither. Basic Session loses clipboard sharing but works reliably.

### Phase 1 – Ring Groups ✅

Two Security groups with **Assigned** membership hold the ring members. Device-targeted groups are used (not user-targeted) so the update ring follows the hardware regardless of who signs in.

**Entra → Groups → New group**

| Group | Type | Membership | Member | Role |
|-------|------|------------|--------|------|
| `SG-Updates-Pilot` | Security | Assigned | `LAB-89273799899` (LAB-02) | Pilot / canary device |
| `SG-Updates-Broad` | Security | Assigned | `LAB-68216365451` (LAB-01) | Broad / delayed-ring device |

> **Why assigned and not dynamic?** With only two lab devices, explicit membership is simpler and more deterministic. Lab 01 already demonstrates a dynamic rule in `SG-Autopilot-Devices`, so using Assigned here covers the other half of the MD-102 group membership knowledge area.

> **Why device groups and not user groups?** Update rings targeted at device groups follow the hardware regardless of which user signs in, which matches how enterprises actually ring devices (IT pilot laptops vs. everyone else). Targeting a user group would mean the ring policy effectively follows the user to any device they touch.

![SG-Updates-Pilot overview with 1 Device member](screenshots/01a-pilot-group-created.png)
*`SG-Updates-Pilot`: Security / Assigned, 1 Device member, 0 Users. Description records the ring's purpose for future reference.*

![SG-Updates-Broad overview with 1 Device member](screenshots/01b-broad-group-created.png)
*`SG-Updates-Broad`: identical shape, holding `LAB-68216365451`.*

### Phase 2 – Update Rings ✅

**Intune → Devices → Manage updates → Windows updates → Update rings → Create profile**

Two update rings were created. Every setting is identical between them **except the two deferral values**, so any divergence in behavior between the rings is attributable only to the deferral timing — not to drift in any other setting.

| Setting | URing_Pilot | URing_Broad |
|---------|-------------|-------------|
| Microsoft product updates | Allow | Allow |
| Windows drivers | Allow | Allow |
| **Quality update deferral (days)** | **0** | **7** |
| **Feature update deferral (days)** | **0** | **30** |
| Upgrade Windows 10 to Windows 11 | No | No |
| Feature update uninstall period | 10 | 10 |
| Enable pre-release builds | Not Configured | Not Configured |
| Servicing channel | General Availability | General Availability |
| Automatic update behavior | Auto install at maintenance time | Auto install at maintenance time |
| Active hours start / end | 8 AM / 5 PM | 8 AM / 5 PM |
| Option to pause Windows updates | Disable | Disable |
| Option to check for Windows updates | Enable | Enable |
| Change notification update level | Default | Default |
| Use deadline settings | Allow | Allow |
| Deadline for feature updates / quality updates | 2 / 2 | 2 / 2 |
| Grace period | 1 | 1 |
| Auto reboot before deadline | Yes | Yes |
| Assigned group | `SG-Updates-Pilot` | `SG-Updates-Broad` |

> **Quality vs feature updates (MD-102 vocabulary):** Quality updates are the monthly Patch Tuesday security/reliability updates. Feature updates are major Windows version upgrades (e.g. 25H2 → 26H2). Enterprises typically defer quality updates by days-to-weeks and feature updates by weeks-to-months.

> **Deadline settings walkthrough:** when a quality update arrives on a device in either ring, the user has **2 days** to reboot on their own. After the deadline, a **1-day grace period** begins. If the user still hasn't rebooted, Windows forces the restart. Because *Auto reboot before deadline* is **Yes**, Windows attempts the restart during non-active hours before the deadline hits, so the forced reboot at the deadline only affects stubborn devices.

> **Pause behavior:** `Option to pause Windows updates: Disable` prevents end users from self-pausing updates via the Windows Update settings page. Admin-controlled rings only.

#### URing_Pilot

![URing_Pilot full settings page](screenshots/02a-pilot-ring-settings.png)
*All update settings and user experience settings for `URing_Pilot`. 0/0 deferrals, Microsoft products and drivers allowed, 8-5 active hours, 2/2/1 deadline with auto reboot before deadline.*

![URing_Pilot assignment to SG-Updates-Pilot](screenshots/02b-pilot-ring-assignment.png)
*Included group `SG-Updates-Pilot` — Active, 1 device, 0 users. No excluded groups, no filter.*

![URing_Pilot review + create summary](screenshots/02c-pilot-ring-review.png)
*Review summary before creation. The **Servicing channel: General Availability channel** line only appears here, not on the settings page — it is the correct default for production rings.*

![URing_Pilot overview after creation](screenshots/02d-pilot-ring-overview.png)
*Ring in a Running state for both Quality and Feature pipelines. The device check-in count shows 0/0/0/0 immediately after creation; counts populate once the device syncs. The toolbar `Pause ▼ / Resume ▼ / Extend ▼ / Uninstall ▼` controls are the per-ring ops used in production triage.*

#### URing_Broad

![URing_Broad full settings page](screenshots/02e-broad-ring-settings.png)
*Same page, same template, only the two deferral values differ: Quality = 7 days, Feature = 30 days. Every other setting matches Pilot exactly.*

![URing_Broad review + create summary](screenshots/02f-broad-ring-review.png)
*Review summary after the pause-option fix (see Issues below). Included group `SG-Updates-Broad`, 1 device, 0 users.*

#### Both rings — the hero shot

![Update rings list showing both rings Running with their deferral values](screenshots/02g-both-rings-list.png)
*`Devices → Windows updates → Update rings`. Both rings in **Running** state for Quality and Feature pipelines. The deferral columns (Quality deferral 0d/7d, Feature deferral 0d/30d) are the only differences — the matched-pair design means any divergence seen on the devices in Phase 4 is attributable to the ring policy.*

### Phase 3 – Feature Update Policy (the hold-back demo) ✅

**Intune → Devices → Manage updates → Windows updates → Feature updates → + Create → Create feature update policy**

Where update rings carry the *timing* of updates (deferrals), feature update policies carry the *destination* — which Windows feature version devices should land on. They answer one question: **"what version should this ring's devices be running?"**

Policy behavior at boundaries:

| Device state relative to target | Policy action |
|----|----|
| Device version **behind** target | Push device forward to target (respecting the ring's feature deferral) |
| Device version **at** target | Nothing — device already compliant |
| Device version **past** target | Nothing — FUPs do **not** downgrade; device reported as beyond target |

This last behavior — the non-destructive property — is what this phase is designed to prove.

#### Rationale for the two targets

26H2 is the current latest Windows 11 feature release at the time of this lab. A straightforward "pilot gets 26H2 first, broad gets it later" demo therefore produces nothing observable because both devices are already on 26H2. Instead, this lab uses a realistic enterprise scenario: **the Pilot ring is held back to 25H2** to simulate an application compatibility hold (common in finance/healthcare/manufacturing when a critical vendor app isn't certified on the latest Windows version yet). This produces an observable "device beyond target version" state on LAB-02 and proves the policy is safe against devices already past target.

| Policy | Target version | Assigned ring | Expected device behavior |
|----|----|----|----|
| `FUP_Pilot` | Windows 11, version **25H2** | `SG-Updates-Pilot` (LAB-02) | Beyond target (device on 26H2) — no action, non-destructive proof |
| `FUP_Broad` | Windows 11, version **26H2** | `SG-Updates-Broad` (LAB-01) | At target — no action needed |

Rollout options: **Make update available as soon as possible** for both. Alternatives not used here, but exam-relevant: *Make update available on a specific date* (cutover for change windows) and *Make update available gradually* (staggered start/end dates for large fleets).

> **Supported-version check (good habit):** Intune shows a **Support End Date** column on the Feature updates list — Microsoft's servicing end date for each pinned version. 25H2 ended 10/9/2028; 26H2 ends 10/8/2029. Always check this column before pinning; deploying an unsupported version is a compliance risk.

#### FUP_Pilot build

![FUP_Pilot assignment to SG-Updates-Pilot](screenshots/03b-fup-pilot-assignment.png)
*Assignments tab: Included group `SG-Updates-Pilot`, Active, 1 device, 0 users. No excluded groups, no filter.*

![FUP_Pilot review and create summary](screenshots/03c-fup-pilot-review.png)
*Review + create summary. `Rollout options: ImmediateStart` is the backend name for "Make update available as soon as possible" — same thing, different label on this page.*

#### FUP_Broad build

![FUP_Broad assignment after fixing the included/excluded groups swap](screenshots/03d-fup-broad-assignment.png)
*Assignments tab for FUP_Broad after fixing the included/excluded groups swap (see Issue #3). Included: `SG-Updates-Broad`, Active, 1 device.*

#### Both FUPs — the hero shot

![Feature updates list showing FUP_Broad pinned to 26H2 and FUP_Pilot pinned to 25H2](screenshots/03f-both-fups-list.png)
*`Devices → Windows updates → Feature updates`. Both FUPs in state **In progress** (initial evaluation). FUP_Broad targeting Windows 11, version 26H2 (support end 10/8/2029); FUP_Pilot targeting Windows 11, version 25H2 (support end 10/9/2028). The differentiated targeting is the point.*

#### Proof the policies reached the devices — device-side

A manual sync was triggered on LAB-02 from **Settings → Accounts → Access work or school → Managed by Jphan Labs → Info → Sync** (the "Sync" button under *Device sync status*), then Windows Update settings were inspected.

![Advanced options showing two settings locked by organization policy](screenshots/03g-lab02-advanced-options-managed.png)
*`Settings → Windows Update → Advanced options` on LAB-02. Two settings are explicitly greyed as **"This setting isn't available due to your organization's policy"** — `Receive updates for other Microsoft products: On` and `Get me up to date: Off` — matching the ring's `Microsoft product updates: Allow` and `Pre-release builds: Not Configured` settings. The phrase "isn't available due to your organization's policy" is the fingerprint of an Intune ring policy applied to the device.*

![Optional updates gated by ring policy](screenshots/03g2-lab02-optional-updates-gated.png)
*Bonus observation — `Advanced options → Optional updates` lists a 2026-11 Preview quality update (KB5132057) and a .NET Framework Preview update available, but the **Download & install** button is greyed until a checkbox is selected. This is the ring policy actively gating update delivery: the device sees updates but won't auto-install them, which is exactly the behavior `Auto install at maintenance time` combined with `Option to pause: Disable` is supposed to produce.*

![Policies set on your device - top half showing ring settings](screenshots/03h-lab02-configured-policies-top.png)
![Policies set on your device - bottom half showing deferral and deadline settings](screenshots/03h2-lab02-configured-policies-bottom.png)
*`Settings → Windows Update → Advanced options → Configured update policies`. This is Windows 11's modern view of every Intune policy pushed to the device. Every ring setting from URing_Pilot maps to a row with its MDM-pushed value — see the mapping table below.*

**Device-side policy audit — every ring setting present:**

| Policy on device | Value | Ring setting source |
|----|----|----|
| Get updates for other Microsoft products | 1 (Enabled) | Microsoft product updates: **Allow** |
| Do not include drivers with Windows Updates | 0 (Disabled) | Windows drivers: **Allow** |
| Remove access to 'Pause updates' feature | 1 (Enabled) | Option to pause: **Disable** |
| Disable automatic restarts before deadline (Feature / Quality Updates) | 0 / 0 | Auto reboot before deadline: **Yes** |
| Configure automatic updates | 1 (Auto install at maintenance window, notify to schedule restart) | Automatic update behavior: **Auto install at maintenance time** |
| Display options for update notifications | 0 (Default) | Change notification update level: **Default** |
| **Select when quality updates are received** | **0 day(s)** | **Quality update deferral: 0** |
| **Select when preview builds and feature updates are received** | **0 day(s)** | **Feature update deferral: 0** |
| Enable deadline for automatic updates and restarts (Quality / Feature) | 2 / 2 day(s) | Deadline for quality / feature updates: **2** |
| Enable grace period for automatic restart deadline (Quality Updates) | 1 day(s) | Grace period: **1** |
| Set when Active Hours start | 8:00 AM | Active hours start: **8 AM** |
| Set when Active Hours end | 5:00 PM | Active hours end: **5 PM** |

Every URing_Pilot setting is present on the device with the correct value. A `Managed Feature updates: 0 (Disabled)` row of type **Cloud** is also listed — this is the Autopatch-managed status flag (not applicable here) and is separate from our FUP. `Enable Hotpatching when available: 1 (Enabled)` is also enabled by the tenant automatically, independent of this lab's policies.

> **Where the Feature Update target version lives:** Microsoft does not currently surface the FUP target version as its own named row in the `Configured update policies` view on Win 11 26H2. The pin takes effect at the Intune service level (reflected in the FUP report in the next section) rather than being advertised on the device-side policy audit page.

#### Proof the policies reached the devices — Intune-side

![Monitor tab showing zero errors and zero conflicts across all ring and FUP state](screenshots/03i-monitor-tab-no-errors.png)
*`Devices → Windows updates → Monitor`. **Autopatch management status → Managed by cloud policies: 2** confirms both LAB-01 and LAB-02 are governed by cloud-delivered policies (the FUPs). All "Devices with error / conflict" counters are **0** across Feature update policies, Expedited quality update policies, and Driver update policies — the ring + FUP configuration is healthy.*

![Feature update report for FUP_Pilot showing zero items — the non-destructive proof](screenshots/03j-fup-pilot-report-zero-items.png)
*`Reports → Windows updates → Reports → Windows Feature Update Report`, filtered to **FUP_Pilot**. The result is **0 items found** across every tracked state (In progress / Success / Error / Rollback / Cancelled / On hold). **This empty state IS the non-destructive proof.** The report tracks devices actively moving through a deployment. LAB-02 is on 26H2, which is beyond the 25H2 pin target, so the policy correctly takes no action and the device is not counted in any state. The hold-back policy applied cleanly without downgrading the device.*

![Feature update device readiness report showing prerequisite requirement](screenshots/03k-fup-readiness-report-prereqs.png)
*`Reports → Windows updates → Reports → Windows Feature Update Device Readiness Report`. The banner at top makes the prerequisite explicit: this richer per-device report requires the **Windows diagnostic data connector** and **Windows license verification** to be enabled at the tenant level. This lab deliberately does not enable those — the "0 items" FUP report is sufficient proof that the policy applied non-destructively, and enabling diagnostic data would require 24–48 hours for data to populate on a trial tenant that expires in 15 days.*

---

## Issues & Fixes

### #1 — Enhanced Session Mode fails for the Autopilot user

**Symptom:** vmconnect to `W11-LAB-02` after Autopilot sign-in displayed a Remote Desktop Services error screen for `Lab User 2` and never reached the desktop.

**Cause:** Hyper-V Enhanced Session Mode uses RDP over the VMBus. The signed-in guest user must be in the local **Administrators** or **Remote Desktop Users** group. Autopilot-provisioned Entra users start in neither (Lab 01 confirmed `lab.user1` is also not a local admin), so RDP is refused.

**Fix:** `View → Enhanced Session` (uncheck) or `Ctrl + Alt + Break` to toggle Basic Session. Basic Session connects to the VM's framebuffer directly, same as a physical monitor.

**Tradeoff:** Basic Session loses clipboard sharing and shared drives between host and VM. Clipboard can still be sent one-way via `Clipboard → Type clipboard text` in the menu bar.

### #2 — "Option to pause Windows updates" caught as Enable on the Broad ring Review page

**Symptom:** Broad ring Review + create page summarized `Option to pause Windows updates: Enable`, but Pilot had been created with `Disable`. The toggle pill in dark mode made it hard to see which side was active on the settings page itself.

**Cause:** The setting was left at its default (Enable) because the settings page toggle didn't visually commit when clicked.

**Fix:** Clicked **Previous** back to the Update ring settings tab, explicitly clicked **Disable**, returned to Review + create, confirmed the value now showed **Disable**, then created.

**Lesson:** Toggle pills in the Intune admin center don't always provide strong visual feedback for the currently selected side. The Review + create summary is the source of truth — always scan it before committing.

### #3 — FUP_Broad group landed in Excluded instead of Included

**Symptom:** On the FUP_Broad Assignments tab, `SG-Updates-Broad` was added under **Excluded groups** (the Add groups button at the bottom of the page) instead of **Included groups** (the Add groups button at the top).

**Cause:** Easy miss — both sections carry a near-identical `+ Add groups` button, and the Included section's button looks nearly identical to the Excluded section's. The cursor landed on the lower one.

**Impact if committed:** The policy would include nothing and exclude `SG-Updates-Broad`, effectively applying to zero devices. Silent misconfiguration.

**Fix:** Clicked **Remove** next to `SG-Updates-Broad` in the Excluded section, scrolled up, clicked the **+ Add groups** button in the Included section, re-added the group.

**Lesson:** The Include/Exclude layout on Intune assignment blades is visually ambiguous. Always verify on the Review page that your group ends up in the correct section — `Included groups` with Status `Active` is the only valid outcome.

---

## Scope and known limitations

This lab is scoped to **policy configuration, assignment, and verification of policy application to devices**. Timing-based verification of actual update delivery across rings and exercise of operator controls (Pause / Resume / Uninstall) are not included and would require conditions outside the trial tenant's lifespan.

### What this lab verifies

- Both update rings (`URing_Pilot`, `URing_Broad`) created with matched-pair settings — identical except the two deferral values — and both in **Running** state for Quality and Feature pipelines
- Both feature update policies (`FUP_Pilot`, `FUP_Broad`) created and pinned to differentiated targets (25H2 hold-back vs 26H2 current) and assigned to the correct rings
- Every ring setting is pushed to LAB-02 as shown in the device-side `Configured update policies` view (full policy-to-setting mapping table above)
- Intune `Monitor` tab shows **0 errors** and **0 conflicts** across all policy types
- `FUP_Pilot` report returns **0 items**, confirming the non-destructive property for a device beyond the pinned target (the entire hold-back claim)
- `Advanced options → Optional updates` on LAB-02 shows November 2026 preview updates offered but not auto-installed — the ring's `Auto install at maintenance time` + `Option to pause: Disable` combination correctly gating delivery

### What is not exercised in this lab

- **Pause / Resume operator behavior** — the per-pipeline (Quality / Feature) `Pause ▼` and `Resume ▼` controls on URing_Broad are documented in the rings overview screenshot (`02d`) but not clicked through. These controls are independent of the policy configuration this lab proves.
- **Uninstall ▼ rollback** — only meaningful after a quality update has installed on a device, which did not occur during the lab.
- **Patch Tuesday timing proof** — verifying LAB-02 (Pilot, 0-day deferral) receives the next Patch Tuesday quality update 7 days before LAB-01 (Broad, 7-day deferral). The next Patch Tuesday (2026-12-09) falls after the 30-day trial tenant's expiration (2026-12-06), so this timing proof is not reachable within this tenant's lifespan.
- **Device Readiness / Compatibility Risks reports** — require the Windows diagnostic data connector enabled at the tenant level, which takes 24–48 hours to populate and would consume the remaining trial window.

A follow-up addendum covering operator actions and timing proof would be appropriate if the lab is re-run on a renewed tenant.

---

## Why these settings matter (MD-102 exam angles)

- **Deferral values** are the single most tested concept in the update management domain — remember quality 0-30 days typical, feature 0-365 days typical
- **Device-group vs user-group assignment** — device-group is the canonical answer for update rings; user-group is correct when the use case is "this user's devices must defer updates"
- **Pause/Resume ↓** splits into Quality and Feature pipelines independently — the exam often tests this split
- **Pre-release builds / Servicing channel** — General Availability is default; Windows Insider channels are only for Insider testing and should not be the answer for production ring questions
- **Active hours + Deadline settings** — Microsoft's recommended approach for balancing patch compliance with user disruption; `Auto reboot before deadline: Yes` is the modern default
- **Enrollment Status Page did not require reconfiguration** — a policy-in-depth point: the ESP from Lab 01 continues to work for LAB-02's redeployment because it is assigned to `SG-Autopilot-Devices`, which is dynamic. New ring policies do not interfere with enrollment policies.
- **Feature update policies are non-destructive** — Intune FUPs will push a device forward to the target version but will never downgrade. A device past the target is reported as beyond target and the policy takes no action. This is the safety property proven by the `0 items found` state in the Phase 3 FUP report.
- **Support End Date** on the Feature updates list is the servicing cutoff for each pinned version — a critical admin check before deploying a pinned version. Deploying an unsupported version is a compliance risk.
- **Device-side vs Intune-side proof of policy application** — the device-side `Configured update policies` view and the Intune-side `Monitor` + `Reports` are both authoritative in different ways. The device view proves the policy reached the endpoint; the Intune view proves the service has registered the device as compliant with the policy. Both should agree for a healthy deployment.
- **Diagnostic data prerequisites** — richer FUP reports (Device Readiness, Compatibility Risks) require the tenant to have enabled the Windows diagnostic data connector and Windows license verification. This is a prerequisite dependency worth understanding for the exam and for production deployments.
- **Autopilot multi-phase release vs classic FUP + Update Rings** — Microsoft's newer Autopilot multi-phase release construct packages pilot/fast/broad phases into a single object. This lab deliberately uses the classic two-object approach (one FUP per ring + one Update ring per ring) because it demonstrates more of the exam blueprint and produces cleaner matched-pair proof shots.
