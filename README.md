<p align="center">
  <img src="assets/logo.png" width="128" alt="Eternal System logo">
</p>

<h1 align="center">Eternal System</h1>

<p align="center">
  <b>Clean, speed up, protect, repair and watch over your Windows PC and network, all in one free app.</b><br>
  No ads. No subscription. No data collection. No "Pro" version: every feature is included.<br>
  Created by <b>DrBoz</b>.
</p>

<p align="center">
  <a href="https://github.com/AnonyBoz/Eternal-System/releases/latest/download/EternalSystem-Setup.exe"><b>⬇ Download Eternal System</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AnonyBoz/Eternal-System/releases">All versions</a>
</p>

---

## What is Eternal System?

Eternal System replaces the whole stack of "PC care" tools most people end up installing (a cleaner, a startup
manager, an uninstaller, a driver updater, a software updater, a memory cleaner, a defragmenter, a disk analyzer,
a file-recovery tool, a network monitor, a per-app firewall and an extra security layer) with **one fast, modern app** that does all of it, explains what it does in plain words,
and never deletes anything without asking you first.

It also stays quietly in the background (icon next to the clock) to protect your PC in real time and to warn you with a
small notification when something deserves your attention, while staying light: animations pause when the window is
hidden, the window itself is released after a couple of minutes in the background so only the monitoring stays in
memory, and the background monitoring only asks Windows for what it really needs.

> Available in **English (US)**, **English (UK)**, **French**, **Spanish**, **German**, **Italian** and **Dutch**:
> pick your language at the top of the Settings page.

## At a glance

| Module | What it does |
| --- | --- |
| 🧹 **Cleaning** | Temporary files, Windows, browser and game caches, history and cookies, Recycle Bin, with a live view of what is being cleaned. |
| ⚡ **Startup** | Programs, scheduled tasks and services that slow down startup, turned on or off with one switch. |
| 🧠 **Memory** | Live RAM, virtual memory and system cache usage; frees memory in one click or automatically. |
| 💽 **Disks** | Drive health (SMART), fragmentation analysis, TRIM for SSDs, defragmentation for hard drives. |
| 🗑️ **Uninstall** | Programs (one or several at once) and **everything they leave behind** (folders, caches, shortcuts, startup entries, registry), built-in Windows apps, suspicious browser extensions. |
| 🗺️ **Disk space** | A visual map of your disk: see at a glance what takes up space. |
| ♻️ **File recovery** | Finds deleted files, even after emptying the Recycle Bin. |
| 🧰 **Toolbox** | Large files, duplicates, empty folders, broken shortcuts, file shredder, network repair, game mode. |
| 🔄 **Software & drivers** | Software and driver updates, driver backup and restore. |
| 🛡️ **Eternal Protection** | Real-time protection (downloads, USB drives, launched programs), quarantine, security audit, per-app camera & microphone blocking. |
| 📶 **Network** | Smart network manager: live bandwidth graph, usage per app, devices on your network, Wi-Fi analysis, outage history, per-app blocking and upload limit. |
| 🧱 **Firewall & privacy** | Sites contacted by each app, ad / tracker / malware filters, encrypted DNS, protection mode. |
| 🔔 **Alerts** | Small notifications when something matters, never during a full-screen game or video. |

## Features in detail

### 🧹 Cleaning
Removes junk safely: temporary files, Windows and Windows Update caches, crash reports, browser caches (Chrome, Edge,
Brave, Firefox), game shader caches, Discord cache and, only if you tick it, browsing history, cookies and the
Recycle Bin. You see **live** what is being cleaned and how much space is freed. Your personal files are never touched.

### ⚡ Startup
Shows everything that launches with Windows (programs, **scheduled tasks** and **services** installed by your
software) with their publisher, icon and digital-signature status. Turn anything off (or back on) with one switch.
Services can also be set to start a bit later ("delayed") to boot faster.

### 🧠 Memory
When your PC slows down because memory is full, free it up in one click, or let Eternal System do it for you.
- **Live view** of physical memory (RAM), virtual memory (RAM + page file) and the system cache.
- **Choose what to clean**: the standby list (the bulk of Windows' cache), modified pages, the system file cache,
  identical (duplicate) pages, the registry cache and, only if you tick it, the memory of open programs.
- **Automatic cleaning** when RAM usage goes above 75, 85 or 90 %, and/or every 15 min, 30 min, 1 h or 2 h.
  It runs quietly in the background, even when the app is minimized next to the clock.
- Nothing is lost: Windows simply refills its caches when it needs them.

### 💽 Disks
Physical health of your drives (SMART: temperature, wear, errors), **fragmentation analysis**, TRIM for SSDs and
defragmentation for hard drives, never a useless defrag on an SSD.

### 🗑️ Uninstall *(improved in 1.0.3)*
Uninstall one program or **several at once**, then remove **everything it leaves behind**:
- its install folder (even when Windows doesn't record where it is), its data and **caches** in AppData (Roaming,
  Local, LocalLow), ProgramData and Temp;
- its Start menu folder, **broken shortcuts** on the desktop and in the Start menu;
- **startup entries** and "App Paths" entries pointing to the removed program, its registry keys, and publisher
  folders left empty.

Safe by design: folders still used by (or named after) another installed program are never offered, folders in
Documents / Saved Games are offered unchecked (they may hold your saves), folders go to the Recycle Bin and registry
entries are backed up first. Also removes built-in Windows apps and lists your **browser extensions**, flagging
those installed behind your back by other software.

### 🗺️ Disk space
A visual **map of your disk** (like WinDirStat): every block is a folder or file, sized by how much space it takes.
Click to dive into a folder, send anything to the Recycle Bin. On NTFS drives it reads the file table directly:
a million files are mapped in seconds.

### ♻️ File recovery
Finds **deleted files**, even after emptying the Recycle Bin, and tells you which ones are still intact. Read-only:
the search never writes to the drive it scans.

### 🧰 Toolbox
Large files, **duplicates** (compared byte by byte), empty folders, **broken shortcuts**, a secure **file shredder**,
network repair (DNS flush, IP renew, network reset, connection test) and a **Game mode** that gives your games full
power and restores everything afterwards.

### 🔄 Software & drivers
Updates your programs (through **winget**, Microsoft's official catalog) and your **drivers**, with an optional restore
point first:
- **Windows Update**, as in Windows settings.
- The **Microsoft Update Catalog**: certified drivers from Intel, AMD, Realtek, MediaTek, Qualcomm… found by hardware ID,
  often newer than what Windows Update offers on its own. Every package is checked for Microsoft's signature before it is
  installed with Windows' own tool.
- The latest **Game Ready driver straight from NVIDIA** for GeForce cards. Your graphics card is detected automatically.
- Newest drivers first, with a **progress bar** for each one: size downloaded, speed and time left.

Shows every installed driver with its version and date, and can **back up and restore** all your drivers.

### 🛡️ Eternal Protection
- **Real-time protection** running in the background:
  - **File protection**: every program, script or archive arriving in Downloads, Desktop, Documents or the startup
    folders is checked before you open it.
  - **USB protection**: every USB drive you plug in is checked (malicious autorun, "shortcut virus", full scan).
  - **Program protection**: unsigned programs launched from Downloads or Temp are checked and stopped if dangerous.
- Detection combines **its own rules** (fake extensions like `invoice.pdf.exe`, hidden right-to-left tricks, trapped
  USB drives, malicious shortcuts) with the **Microsoft Defender** engine built into Windows.
- **Scans** with Microsoft Defender's engine (quick, full, or a folder you pick), showing the **elapsed time and an
  estimate of the time left**, learned from your previous scans.
- **Quarantine**: dangerous files are neutralized but can be restored in one click if it was a false alarm.
- **Pause** protection for 15 min, 1 h, 4 h or until restart. It turns itself back on.
- **Security audit** with a score: firewall, antivirus, ransomware protection, UAC, Remote Desktop, SMB1, hosts file,
  DNS, Secure Boot… every issue explained and fixable in one click.
- **Camera & microphone**: see which apps used them and when, block them **app by app** (or for every app in one
  click), and get an alert the moment an app starts using them.

### 📶 Network: smart network manager
A lightweight alternative to dedicated network monitors and limiters:
- **Live graph** of your download and upload speed, and how much data **each app** uses.
- **Devices on your network**: every phone, TV, console or computer connected to your box, with its maker. Spot
  the ones you don't recognize.
- **Wi-Fi analysis**: nearby networks, channels and security, with advice to get a better signal.
- **Outage history**: every time your connection dropped, and for how long.
- **Per-app control**: block an app's Internet access, or limit how fast it can upload, in one click.

### 🧱 Firewall & privacy
- See **which sites each app contacts**, as it happens.
- **Filters** that block ads, trackers and malware sites for the whole PC (every browser and every app), plus
  optional categories (adult content, social networks, gambling, fake news). After each update Eternal System checks
  that websites can still be reached and puts the previous setup back if they can't; a **Reset filters** button
  removes everything in one click, even offline.
- **Encrypted DNS**, so your Internet provider can't read the sites you visit.
- **Protection mode**: refuses every incoming connection, ideal on public Wi-Fi.

### 🔔 Alerts
Small notifications in the bottom-right corner when it matters: threat blocked, new program added to startup, new
browser extension, disk almost full, lots of junk to clean, updates available, memory full, disk health problem…
They never show up while you play or watch a video in full screen, and each one can be turned off in the settings.

## Installation

1. Download **[EternalSystem-Setup.exe](https://github.com/AnonyBoz/Eternal-System/releases/latest/download/EternalSystem-Setup.exe)**.
2. Run it. Windows may show **"Windows protected your PC"**: the app does not have a paid code-signing certificate
   (yet). Click **More info**, then **Run anyway**.
3. Accept the administrator prompt (the app needs it to clean, repair and protect the system), then click
   **Install**.

That's it. You only say "Yes" to that prompt once: afterwards Eternal System opens as administrator directly, and it
**updates itself automatically** from this page.

**Uninstall:** Windows Settings › Apps › Eternal System › Uninstall.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Nothing else to install: everything is included in the download.

## Privacy & safety

- Eternal System **collects nothing and sends nothing**. It only connects to the Internet to check for updates on this
  page and, when you ask for it, to update your software and drivers through Windows' official tools, the Microsoft Update Catalog (and NVIDIA's own driver service for GeForce cards) or to download
  the public ad / tracker / malware block lists you turn on.
- Network monitoring happens **entirely on your PC**: no traffic is ever sent anywhere.
- Every update is verified with its **SHA-256 fingerprint** before being installed.
- Nothing is deleted without your confirmation; cleaned folders and leftovers go to the Recycle Bin whenever possible,
  and registry keys are backed up before removal.

---

<p align="center">© 2026 DrBoz · Eternal System is free. Please don't resell it.</p>
