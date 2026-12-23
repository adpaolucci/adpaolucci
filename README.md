# Andrew D. Paolucci

**Senior Security & Infrastructure Consultant** — Greater Toronto Area, Ontario, Canada

[Portfolio & Advisory (andrew.paolucci.ca)](https://andrew.paolucci.ca/) • [AI Notes Blog (blog.paolucci.ca)](https://blog.paolucci.ca/) • [Medical AI (medical.paolucci.ca)](https://medical.paolucci.ca/) • [Paolucci Hub (paolucci.ca)](https://paolucci.ca/) • [TitanHold (titanhold.ca)](https://titanhold.ca/) • [GUAP Platform (guap.ca)](https://guap.ca/) • [EyeEh (eyeeh.ca)](https://eyeeh.ca/) • PGP [0xC82DD658FDA61CF1](https://andrew.paolucci.ca/pgp_key.asc)

---

### Focus Areas

- **POSIX & Zero-Trust Infrastructure:** Linux/BSD hardening, segmented VPN meshes, high-availability VoIP/telecom, and cloud/edge architecture (AWS & Cloudflare).
- **Healthcare IT & Ontario PHIPA Readiness:** Threat Risk Assessments, O. Reg. 329/04 ESP readiness, and NIST SP 800-88 sanitization governance.
- **Forensic, Systems & AI-Tooling Architecture & Development:** Memory-safe Rust binary parsers, read-only Windows/browser/Android DFIR workstations, native Win32 (`winsafe`) & Iced desktop GUIs, and policy-gated stdio Model Context Protocol (MCP) servers.

---

### Open-Source Software & Platforms

> **Development Status Notice:** All open-source software and platforms listed below are **experimental, unstable, and under active development**. Interfaces, CLI flags, MCP schemas, and binary formats may change without notice—review source code, test in isolated environments, and do not rely on them as production-hardened releases without independent validation.

#### Flagship Platform & Shared Infrastructure ([`guap.ca`](https://guap.ca/))

| Project | Language | Overview | Portal |
| :--- | :---: | :--- | :--- |
| [`guap`](https://github.com/TitanHold/guap) | `Rust` | Flagship single-machine offline AI & IT administration appliance federating all 10 GUAP domain suites (329 MCP tools) with deterministic runbooks, loopback-only local LLM routing, human Approval Cards, and dual Win32/Iced consoles. | [guap.ca/guap](https://guap.ca/guap/) |
| [`guap-kit`](https://github.com/TitanHold/guap-kit) | `Rust` | Shared 6-crate GUAP toolkit: tabular query & diff engine (`guap-table`), 7-format CWE-1236-safe forensic export & Merkle custody (`guap-export`), native Win32/Iced grids, host-volume verification (`guap-volume`), and policy-gated MCP server (`guap-mcp`). | [guap.ca](https://guap.ca/) |
| [`guap-e2e`](https://github.com/TitanHold/guap-e2e) | `Rust` | Unified 4-tier opaque-box E2E test harness, synthetic binary fixtures, and automated 56-rule R4 clean-room compliance scanner for the GUAP Rust suites. | [guap.ca](https://guap.ca/) |

#### GUAP Domain Suites (10)

| Project | Language | Overview | Portal |
| :--- | :---: | :--- | :--- |
| [`mail2rust`](https://github.com/TitanHold/mail2rust) | `Rust` | Pure-Rust `[MS-PST]` & email migration suite across MBOX, Thunderbird, Maildir, Apple Mail, Outlook MSG/OLM/PST, IMAP/JMAP, and EML with streaming MIME parsing, SHA-256/Merkle auditing, dual GUIs, and a 15-tool stdio MCP server. | [guap.ca/mail2rust](https://guap.ca/mail2rust/) |
| [`mail2mail`](https://github.com/TitanHold/mail2mail) | `Python` | Universal offline email & mailbox converter across MBOX, EML, PST, MSG, OLM, Maildir, Apple Mail, JMAP, and Takeout archives with RFC compliance, SHA-256 manifests, and an 8-tool policy-gated MCP server. | [guap.ca/mail2mail](https://guap.ca/mail2mail/) |
| [`chrome2rust`](https://github.com/TitanHold/chrome2rust) | `Rust` | Pure-Rust multi-browser (Chromium, Firefox, Opera, Safari) cache & profile forensic workstation, EXIF/video media carver, dual Win32/Iced GUI, CLI, and 29-tool policy-gated stdio MCP server (27 read-only forensics + 2 opt-in mutating). | [guap.ca/chrome2rust](https://guap.ca/chrome2rust/) |
| [`robocopy2rust`](https://github.com/TitanHold/robocopy2rust) | `Rust` | Native Win32 (`winsafe`) & cross-platform Iced GUI wrapper, bidirectional `.rcj`/CLI job orchestrator, `/L` dry-run guardrails, offline auditor, and 9-tool stdio MCP server for Microsoft Robocopy. | [guap.ca/robocopy2rust](https://guap.ca/robocopy2rust/) |
| [`android2rust`](https://github.com/TitanHold/android2rust) | `Rust` | Native Win32 & Iced ADB/Fastboot orchestrator, offline `.apk`/`.ab`/ABX/SQLite Android forensic inspector, WPD/MTP search, CLI, and 13-tool stdio MCP server. | [guap.ca/android2rust](https://guap.ca/android2rust/) |
| [`forensics2rust`](https://github.com/TitanHold/forensics2rust) | `Rust` | Strictly read-only 45-tool Windows DFIR suite covering EVTX BinXML, offline Registry hives, SRUM/ESE databases, Prefetch/JumpLists/ShellBags/VSS artifacts, crash dumps, and security posture, with dual GUIs and 45 read-only MCP tools. | [guap.ca/forensics2rust](https://guap.ca/forensics2rust/) |
| [`winctl2rust`](https://github.com/TitanHold/winctl2rust) | `Rust` | Non-hooking 22-tool Windows automation suite across command scripting, CoreAudio control, CCD/DDC-CI/EDID display management, and desktop/HWND/clipboard inspection, with dual GUIs and 40 policy-gated MCP endpoints. | [guap.ca/winctl2rust](https://guap.ca/winctl2rust/) |
| [`net2rust`](https://github.com/TitanHold/net2rust) | `Rust` | Credential-free 55-tool network diagnostics & zero-driver NDIS ETW/PCAP packet analysis suite covering sockets, routes, LAN/SMB discovery, offline OSINT, and redacted Wi-Fi/BLE telemetry, with 68 policy-gated MCP endpoints. | [guap.ca/net2rust](https://guap.ca/net2rust/) |
| [`sys2rust`](https://github.com/TitanHold/sys2rust) | `Rust` | 48-tool systems & binary inspection suite covering processes, handles, SCM/drivers, SMBIOS/ACPI firmware, startup/ShellEx/privacy audits, and pure-Rust PE32/PE32+/.NET analysis, with 70 policy-gated MCP endpoints. | [guap.ca/sys2rust](https://guap.ca/sys2rust/) |
| [`fs2rust`](https://github.com/TitanHold/fs2rust) | `Rust` | 24-tool storage & structured data suite covering wildcard/regex search, multi-algorithm hashing, NTFS `$UsnJrnl`/ADS/SMART telemetry, and CSV/EXIF/HTML/vCard tools, with 32 policy-gated MCP endpoints. | [guap.ca/fs2rust](https://guap.ca/fs2rust/) |

#### Hardened OS, Post-Quantum OTA & Reference Infrastructure

| Project | Language | Overview | Portal / Repo |
| :--- | :---: | :--- | :--- |
| [`TitaniumOS`](https://github.com/TitanHold/TitaniumOS) | `C++` / `Rust` | De-Googled, security-hardened ChromiumOS-based operating system targeting Hyper-V Gen 2 and UEFI x86_64 with a 12-patch hardening series, strict verified boot, hardware TPM2, and Offutt PQC OTA verification. | [titaniumos.org](https://titaniumos.org/) |
| [`Offutt`](https://github.com/TitanHold/Offutt) | `Rust` | Post-quantum authenticated OTA release catalog and verifier combining Ed25519, ML-DSA-87, and RSA-4096 signatures with SHA-256/SHA-512 payload verification and mandatory freshness timestamps. | [offutt.ca](https://offutt.ca/) |
| [`file-corpus`](https://github.com/TitanHold/file-corpus) | `Python` | Public clean-room synthetic binary test fixtures and edge datasets verified via SHA-256 manifests for reproducible parser and forensic validation. | [GitHub](https://github.com/TitanHold/file-corpus) |

#### Cloud, Edge Security & Status Infrastructure

| Project | Language | Overview | Portal |
| :--- | :---: | :--- | :--- |
| [`cloudflare-edge-hardening`](https://titanhold.ca/#projects) | `Python` | Zero-dependency Cloudflare Free-plan security & performance hardening toolkit, 5-rule Zero-Gap WAF stack, ASN-deduplicated `<10k` IP threat list builder, and live edge verification suite *(source repository currently private during Alpha review)*. | [titanhold.ca](https://titanhold.ca/) |
| [`EyeEh`](https://eyeeh.ca/) | `TypeScript` / `Static` | Public zero-sign-in Canadian business service status page monitoring 33 essential web services, 23 vendor advisory feeds, and 10 breach/cyber advisory feeds on pure-static Cloudflare Pages & R2 *(source repository currently private during Alpha review)*. | [eyeeh.ca](https://eyeeh.ca/) |

---

> *Transparency note: Public repositories on this account include code and documentation developed using Google's Antigravity toolset.*
