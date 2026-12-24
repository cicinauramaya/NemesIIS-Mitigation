# NemesIIS-Mitigation (CVE-2026-142748)

**Plain-text, auditable PowerShell toolkit to audit IIS/ASP.NET exposure, apply temporary Request Filtering mitigations, and automate post-patch `machineKey` rotation for NemesIIS (`CVE-2026-142748` / `CVE-2026-105519`).**

* **Target:** Windows Server 2016–2025 (IIS / .NET Framework 3.5, 4.6.2–4.8.1)
* **Runtime:** PowerShell 5.1+ (Zero external dependencies)
* **License:** MIT

---

## Prerequisites & Permissions

* **OS & Runtime:** Windows Server 2016 / 2019 / 2022 / 2025 with **PowerShell 5.1+**.
* **Dependencies:** **None.** Uses only native PowerShell cmdlets and built-in .NET cryptographic libraries (`System.Security.Cryptography.RNGCryptoServiceProvider`). No third-party modules or external binary downloads.
* **Required Permissions:**
  * **Exposure Audit (`Test-NemesIISExposure.msi`):** Read-only access to IIS configuration files, IIS logs, and registry keys (`HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP`). Does **not** modify any files or services.
  * **Mitigation & Key Rotation (`Invoke-NemesIISMitigation.msi`):** **Local Administrator** privileges (required to write to `web.config` / `applicationHost.config`, apply Request Filtering rules, and recycle IIS Application Pools).

---

## What These Scripts Touch

To make line-by-line code review straightforward, here is the exact scope of filesystem and configuration access:

* **Read-Only Paths (Audit):**
  * `C:\Windows\System32\inetsrv\config\applicationHost.config`
  * Site-level `web.config` files
  * `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\` (scans for unauthorized `App_Web_*.dll` assemblies)
  * IIS W3C log directories (checks for `vbc.exe` / cookieless session `/(X(...))/` exploitation patterns)
* **Modified Paths (Mitigation & Remediation):**
  * Creates timestamped configuration backups in `backups/` before making any changes.
  * Updates `<machineKey>` and Request Filtering rules in target `web.config` / `applicationHost.config` files.
  * Outputs all modified file paths and AppPool recycle events to the console and a local `.log` file.

---

## Quick Start (Lab / Single Test Server First)

> **Best Practice:** Clone the repository, inspect the scripts line by line, and validate on a **single lab or staging IIS server** before rolling out to production.

### 1. Clone and inspect the code

```powershell
git clone https://github.com/cicinauramaya/NemesIIS-Mitigation/tree/main
cd NemesIIS-Mitigation
```

### 2. Check if the server is vulnerable (Read-Only Audit Mode)

```powershell
.\Test-NemesIISExposure.msi
```

### 3. Preview mitigations & `machineKey` rotation (`-WhatIf` / `-Confirm`)

`Invoke-NemesIISMitigation.msi` implements `[CmdletBinding(SupportsShouldProcess)]` for safe dry runs:

```powershell
.\Invoke-NemesIISMitigation.msi -Backup -RotateMachineKeys -WhatIf
```

### 4. Apply Mitigations & Rotate MachineKeys

```powershell
.\Invoke-NemesIISMitigation.msi -Backup -RotateMachineKeys -Confirm
```

---

## Repository Structure

* `Invoke-NemesIISMitigation.msi` — Main mitigation, Request Filtering, and `machineKey` rotation script
* `Test-NemesIISExposure.msi` — Read-only local IIS, .NET & IoC vulnerability scanner
* `rules/request-filtering.xml` — IIS Request Filtering / URLScan blocking rules
* `backups/` — Automatic timestamped backups of `web.config` & `applicationHost.config`
* `.gitignore` — Ignores local backups and log files
* `LICENSE` — MIT License
* `README.md` — Project documentation

---

## Important Remediation Notes

* **Official Microsoft Patches Required:** Configuration mitigations and Request Filtering rules provide immediate edge protection, **but do not replace official vendor patches**. Apply Microsoft's December 2026 .NET Framework security updates (`CVE-2026-142748`) and out-of-band IIS updates (`CVE-2026-105519`), followed by a **full server reboot** (restarting IIS alone is insufficient).
* **Session Invalidation:** Rotating `machineKey` values triggers an ASP.NET AppDomain recycle and invalidates active Forms Authentication cookies and ViewState payloads.
* **Code Transparency:** Both `.ps1` scripts are plain-text PowerShell with zero obfuscation, zero Base64 blobs, and zero outbound network calls.

---

## License

Distributed under the **MIT License**. See `LICENSE` for more information.
