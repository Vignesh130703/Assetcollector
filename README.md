<div align="center">

# Asset Collector

**All-in-One Local Network Asset Inventory & Auditing Desktop App**

Discover, organize, edit, and export complete hardware, software, peripheral, printer, and CCTV/NVR inventories across your local network — with zero installation and 100% on-premise privacy.

[![Download Latest Release](https://img.shields.io/badge/Download-AssetCollector.exe-D50000?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Vignesh130703/Assetcollector/raw/main/AssetCollector.exe)
[![100% Local](https://img.shields.io/badge/Privacy-100%25_Local_Network-1B5E20?style=for-the-badge&logo=shield&logoColor=white)](#-privacy--data-safety)
[![Exports](https://img.shields.io/badge/Export-Excel_%26_Portrait_PDF-0288D1?style=for-the-badge)](#-professional-reporting--exports)

<br/><br/>

<img src="./images/dashboard-preview.svg" alt="Asset Collector Dashboard Preview" width="100%" />

</div>

---

## Overview

**Asset Collector** is a standalone Windows desktop application built for IT administrators, network engineers, and system auditors. Instead of manually checking machines one by one or relying on cloud-based agents, Asset Collector brings every workstation, monitor, peripheral, printer, CCTV camera, and NVR on your network into a single, spreadsheet-style workspace.

Everything runs locally inside your own network. When you launch the app, the host dashboard opens immediately; when you close the app window, all background services stop cleanly.

---

## Download & Quick Start

1. Download **[`AssetCollector.exe`](https://github.com/Vignesh130703/Assetcollector/raw/main/AssetCollector.exe)** directly from this repository.
2. Double-click **`AssetCollector.exe`** to launch the application — no setup wizard or extra software required.
3. Start collecting device inventories, scanning your network for cameras and NVRs, or adding records manually.

---

## Key Features

<div align="center">
  <img src="./images/features-overview.svg" alt="Asset Collector Key Capabilities" width="100%" />
</div>

<br/>

### 1. Multi-Sheet Asset Inventory
Organize your entire infrastructure across dedicated, customizable sheets:

- **Systems**
  - Captures device name, manufacturer, model, and serial number.
  - Detects **Windows Activation** status, **Windows Product Key**, OS version, and licensing channel.
  - Identifies **Microsoft Office** edition and license status (including Business Standard / Retail / Volume).
  - Catalogs installed applications, antivirus name, protection status, and subscription state.
  - Collects hardware specifications: CPU, GPU, RAM, total storage, and disk type (NVMe / SSD / HDD).
  - Records local user accounts, LAN & Wi-Fi MAC addresses, IP address, and network assignment (**DHCP** or **Static**).
- **Monitors**
  - Automatically detects connected external monitors (skipping built-in laptop screens) with screen size, brand, model, and serial number.
- **Peripherals**
  - Catalogs connected keyboards, mice, audio devices, and external accessories with category, brand, and model.
- **Printers**
  - Lists local and network printers with printer name, brand, model, and IP address or network share path — automatically deduplicated across machines.
- **CCTV & NVR**
  - Built-in network scanner with subnet selection and live progress indicator to discover IP cameras and NVR/DVR recorders, capturing IP address, brand, and model into separate `CCTV` and `NVR` sheets.

---

### 2. Host Dashboard & Client Self-View

- **Host Control Panel**:
  - Interactive dark-themed spreadsheet interface with multi-sheet tabs and custom sheet creation.
  - **Drag-and-Drop Reordering**: Grab and move rows up or down within any sheet.
  - **Right-Click Context Menu**: Move selected records between sheets or delete entries in one click.
  - **Manual Record Entry**: Use **Record Data** to insert a new blank row in any sheet and enter asset details directly.
  - **Inline Editing & Details Inspector**: Click any row to view or edit individual fields in the detail panel below.
  - **Live Search & Service Controls**: Filter records instantly and monitor active background services.
- **Client Self-View**:
  - Devices on the same local network can open the host's LAN address in a browser to view, edit, and submit their own system details straight to the host dashboard.
- **Live Activity Logs**:
  - Real-time log viewer with filtering, auto-scroll, and quick connection status for the host.

---

### 3. Professional Reporting & Exports

<div align="center">
  <img src="./images/reports-preview.svg" alt="Multi-Sheet Excel and Portrait A4 PDF Reports" width="100%" />
</div>

<br/>

- **Excel Workbook (`.xlsx`)**
  - Exports multi-sheet workbooks with formatted headers, AutoFilters, frozen header rows, OS-based row color coding, and tailored columns for each sheet (`Systems`, `Monitor`, `Peripherals`, `Printers`, `CCTV`, `NVR`).
- **Portrait PDF Reports (`.pdf`)**
  - Generates print-ready **Portrait A4** inventory reports with clean, sheet-specific tables and compact system cards designed to fit **7–10 records per page**.

---

### 4. Privacy & Data Safety

- **100% On-Premise**: No cloud uploads, no external tracking, and no third-party servers. All inventory data stays strictly on your local network.
- **Clean Startup & Save Guard**: Starts with a clean workspace until you load or collect data, and alerts you before closing or refreshing if you have unsaved changes.
- **Save & Reload Anytime**: Save your workbook locally and reload historical snapshots whenever needed.

---

<div align="center">
  <sub>Developed by <b>BhalaViknesh Ramesh</b></sub><br>
  <a href="https://github.com/Vignesh130703">GitHub</a> • <a href="https://www.linkedin.com/in/bhalavikneshramesh/">LinkedIn</a>
</div>
