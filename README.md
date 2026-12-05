# IT Labs

Hands-on labs covering Microsoft endpoint management and Linux self-hosting. Each lab is built on real hardware or a live tenant and documents the business scenario, configuration, verification, and the issues hit along the way.

**John Phan** · Allen, TX · 10+ years technical experience, 7+ in enterprise IT

---

## Labs

### 🖥️ MD-102 – Endpoint Administrator

| # | Lab | Technologies | Status |
|---|-----|--------------|--------|
| 01 | [Zero-Touch Windows Deployment](md-102/lab01-zero-touch-deployment/) | Autopilot, Intune, Entra ID, BitLocker, Windows LAPS, Conditional Access | 🟢 Complete |
| 02 | [Update Management with Update Rings](md-102/lab02-update-management/) | Intune Update Rings, Windows Update for Business, Autopilot | 🟢 Complete |
| 06 | [Intune & Entra Tenant Backup and Restore](md-102/lab06-tenant-backup-restore/) | IntuneManagement, Microsoft Graph PowerShell, admin consent, SSH/SCP | 🟢 Complete |

### 🏠 Homelab

| # | Project | Technologies | Status |
|---|---------|--------------|--------|
| 01 | [Debian Docker Server](homelab/) | Debian, Docker, Frigate, Home Assistant, systemd | 🟢 In production |

---

## Repo Layout

```text
it-labs/
├── md-102/      Intune, Autopilot, endpoint security
├── homelab/     Self-hosted Linux and Docker infrastructure
└── practice/    Reusable PowerShell scripts
```

## Certifications

| Cert | Status |
|------|--------|
| MD-102 Endpoint Administrator | 📘 In progress |
| SC-300 Identity and Access Administrator | 📘 In progress |

> Serial numbers, tenant and object IDs, and personal contact details are redacted. Lab tenants are short-lived trial tenants created only for these labs. No credentials or secrets are stored in this repo.
