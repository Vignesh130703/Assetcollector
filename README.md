<div align="center">

<img src="./docs/images/hero-banner.svg" alt="Asset Collector Banner" width="100%" />

<br/>
<br/>

[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_Install-00C853?style=for-the-badge&logo=windows&logoColor=white)](#-instant-start-zero-setup)
[![Platform](https://img.shields.io/badge/Platform-Windows%20|%20macOS%20|%20Linux-0288D1?style=for-the-badge)](#-client-audit-collection)
[![Excel Reporting](https://img.shields.io/badge/Export-Native_ExcelJS_(.xlsx)-1B5E20?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#-enterprise-excel-reporting)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_Local_Network-D50000?style=for-the-badge&logo=shield&logoColor=white)](#-architecture--privacy)

<p align="center">
  <b>A zero-dependency, agentless network asset collector &amp; inventory auditor.</b><br>
  Capture deep hardware, software licenses, antivirus telemetry, and OS states in seconds with a single terminal command.<br>
  Exports client-ready, OS-color-coded Excel spreadsheets with AutoFilters and frozen headers.
</p>

[Quick Start](#-instant-start-zero-setup) • [Client Audit Guide](#-client-audit-collection) • [Excel Format Specs](#-enterprise-excel-reporting) • [Architecture](#-architecture--privacy) • [Screenshots & UI](#-interface-highlights)

</div>

---

## ⚡ Instant Start (Zero Setup)

Asset Collector requires **no prior software installations** on the host machine. You do not need Git, Node.js, Python, or npm.

```
┌─────────────────────────────────────────────────────────────┐
│                      1-CLICK LAUNCH                         │
│                                                             │
│   Double-click  👉  Inventory.exe                           │
│                                                             │
│   Dashboard opens automatically: http://localhost:8080      │
└─────────────────────────────────────────────────────────────┘
```

> **Prefer command line?**  
> An embedded portable Node runtime is bundled in the root directory:
> ```cmd
> .\node.exe server\server.js
> ```

---

## 🏗️ Architecture & Privacy

Asset Collector operates a **dual-server architecture** inside a private local network:

<div align="center">
  <img src="./docs/images/architecture.svg" alt="Asset Collector Architecture Flowchart" width="100%" />
</div>

- **Port 8080 (Web Dashboard)**: Interactive GUI, real-time activity loggers, multi-sheet navigation, and custom column configurations.
- **Port 8081 (Telemetry Receiver)**: High-speed ingestion API and dynamic PowerShell/Bash script server.
- **100% Offline & Private**: Telemetry never touches third-party clouds or external trackers. Data stays completely on your network.

---

## 📡 Client Audit Collection

Any client computer connected to your LAN or Wi-Fi can report its full audit state in under 5 seconds. **No client agent installation is needed.**

### 🖥️ Windows Devices
Open **PowerShell (Run as Administrator)** on the client device and run:

```powershell
irm http://<HOST-IP>:8081/run.ps1 | iex
```
*(Replace `<HOST-IP>` with the address shown in your dashboard header, e.g. `192.168.1.100`)*

### 🍎 macOS & 🐧 Linux Devices
Open the Terminal on the target machine and execute:

```bash
curl -s http://<HOST-IP>:8081/collect.sh | bash
```

---

## 🔍 Data Points Captured Per Device

| Category | Telemetry & Audit Parameters Captured |
|:---|:---|
| <img src="./docs/images/home.png" width="16" /> **Hardware** | Computer Name, Motherboard Serial #, OEM Manufacturer, Model, CPU specs, RAM (GB), GPU adapter & VRAM, Disk Drive Media (NVMe / SSD / HDD), Total & Free Storage |
| <img src="./docs/images/filter.png" width="16" /> **Operating System** | OS Edition & Build Version, Windows Activation State, Licensing Channel (Retail, OEM, Volume) |
| <img src="./docs/images/file-excel.png" width="16" /> **Software Suite** | MS Office Installation State, Office Version & Channel, Complete Installed Applications catalog with Publisher & Version metadata |
| <img src="./docs/images/log-file.png" width="16" /> **Security & Net** | Active Antivirus Name, Real-Time Protection status, Antivirus Definition currency, Local User Accounts & Privilege Levels, Physical LAN & Wi-Fi MAC Addresses |

---

## 📊 Enterprise Excel Reporting

The export system is powered by **ExcelJS** with native OpenXML rendering:

<div align="center">

| Section | Visual Specification | Excel Feature |
|:---|:---|:---|
| **Header Row** | Solid Dark Navy (`#17365D`), 12pt Bold White Text, 28pt Row Height | **AutoFilter Dropdowns** on all columns |
| **Windows Row** | Subtle Light Blue (`#DCEAF7`) with dynamic alternating shades | Full row OS visual differentiation |
| **macOS Row** | Subtle Light Purple (`#E9DDF7`) with dynamic alternating shades | Full row OS visual differentiation |
| **Linux Row** | Subtle Light Green (`#DDEEDC`) with dynamic alternating shades | Full row OS visual differentiation |
| **Freeze Pane** | Top row locked (`ySplit: 1`) | **Frozen Pane**: Headers remain visible on scroll |
| **All Apps Tab** | Dedicated Catalog Worksheet | Full catalog of installed software per device |

</div>

---

## 📁 Project Directory Map

```text
Asset collector/
├── Inventory.exe                # Standalone Windows launcher with system tray
├── node.exe                     # Bundled portable Node.js runtime
├── docs/                        # Modern SVG graphics & diagrams
│   └── images/
│       ├── hero-banner.svg      # High-res vector dashboard banner
│       ├── architecture.svg     # Complete dual-server network flowchart
│       └── *.png                # High-contrast action icons
├── public/                      # Web interface
│   ├── index.html               # Main enterprise dashboard layout
│   ├── app.js                   # Client state, table rendering & ExcelJS exporter
│   ├── theme.css                # Dark enterprise theme
│   ├── vendor/                  # Offline vendor bundles (ExcelJS)
│   └── assets/png/              # UI Action iconography
├── server/                      # Dual-server system
│   ├── server.js                # Master process supervisor
│   ├── apiServer.js             # Port 8081: Ingestion & dynamic scripts
│   ├── webServer.js             # Port 8080: Web dashboard server
│   └── StandaloneApp.cs         # C# launcher source
├── client/                      # Agentless audit scripts
│   ├── Collect-And-Report.ps1   # Native Windows WMI/CIM/Registry collector
│   ├── collect.sh               # macOS & Linux audit script
│   └── collect.py               # Cross-platform fallback script
└── package.json                 # Project configuration
```

---

## 💾 Snapshots & Recent Assets

- **Zero-Data Loss Auto-Snapshots**: Inventory is automatically backed up every 60 seconds into `Documents/AssetCollector`.
- **1-Click Historical Inspection**: Open and inspect historical reports from the Recent Assets drawer with instantaneous popup dismissal.
- **Non-Destructive Workflows**: Historical sheets can be reviewed, edited, or re-exported without overwriting existing data.

---

<div align="center">
  <sub>Engineered for IT Administrators, Network Engineers, and Compliance Auditors.</sub><br>
  <sub>100% On-Premise · Agentless · Zero-Setup</sub>
</div>
