# DisklessBoot (Official Public Releases)

Modern Windows Diskless Boot Suite (**PXE / iSCSI / ProxyDHCP / Full DHCP / TFTP**) by **artphoney** — built for internet cafes (warnet), gaming arenas, schools, and labs.

## Download Latest Release

👉 **[Download DisklessBoot Latest Release](https://github.com/artphoney12/DisklessBoot-Release/releases/latest)**

Choose the installer files from the **Assets** section:
- **DisklessBoot-Server-Setup-Lite.exe** — Install on the **Server PC**
- **DisklessBoot-Client-Setup-Lite.exe** — Install inside your **Client OS Image** (Super Client / Master PC)

*(Files DisklessBoot-Update-v*.zip and update-manifest.json are used automatically by the built-in Auto-Updater; you do not need to download them manually.)*

---

## Key Features
- **UEFI Secure Boot (Zero-MOK) & Legacy BIOS (MBR)** — Supports Windows 11 26H2 / 24H2 / 23H2 & Windows 10 22H2 (including anti-cheat HVCI/TPM setups and custom PXE files).
- **Modern Web Dashboard** (http://<server-ip>:8080, Dark/Light theme, English & Bahasa Indonesia).
- **Multi-Tier Caching & Multi-Disk Pooling** — Dedicated RAM Cache for OS Image, Multi-Game Disks, Multi-SSD Writeback, plus optional Tier-2 SSD Read Cache and Client Local SSD Writeback Offload.
- **Super Client & Snapshots (Restore Points)** + **Child Disk (Differencing VHD/VHDX)** + **1-Click Offline Fix Boot 0x7B & Offline Client Patch**.
- **Auto-Discovery, PC Name Prefix (EMP-00x), Rename + Set IP on PXE Boot, & Client Templates**.
- **Multi-IP Server & Per-Client Failover** (Primary → Fallback Server IPs).
- **Built-in Native Remote Control / View (TightVNC)**, **Resolution & Hz Control (QRes)**, **Hardware Temp/Spec Telemetry**, and **1-Click CCBoot db.xml Database Import**.
- **Built-in Auto-Update** — Server & LAN Clients update automatically from this repository.

---

## Quick Start / Panduan Singkat

### 1. Prerequisite / Syarat
- Windows 10 / 11 (64-bit) or Windows Server (64-bit)
- **[Microsoft .NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)** *(required for -Lite.exe installers)*

> **Windows SmartScreen Notice:** Because the installer is not signed with a commercial code-signing certificate yet, Windows SmartScreen may show a blue prompt on first launch. Click **"More info"** → **"Run anyway"**.

### 2. Server Setup
1. Run DisklessBoot-Server-Setup-Lite.exe as Administrator.
2. Open the dashboard at http://127.0.0.1:8080.
3. Configure **Network & PXE** (choose ProxyDHCP if you already have a router/MikroTik DHCP, or Full DHCP) and **Storage & Cache** (OS Image, Game Disks, Writeback SSD).
4. *(Optional)* Migrating from CCBoot? Go to **Backup & Restore** → **Import CCBoot Backup (db.xml)**.

### 3. Client OS Image Setup
1. Place/upload your Windows VHD/VHDX into the Server's Image folder.
2. *(For fresh Windows images)* Click **Fix Boot 0x7B (Prep Offline)** in **Images** before the first diskless boot.
3. Boot one PC in **Super Client** mode, run DisklessBoot-Client-Setup-Lite.exe, then **Shutdown** and **Save Super Client**.

---

## Third-Party Open-Source Components
- **iPXE** & **ipxe/shim** (UEFI Secure Boot & PXE bootloaders)
- **TightVNC** (GPLv2 — Remote Control / View)
- **LibreHardwareMonitor** (Hardware temperature & sensor telemetry)