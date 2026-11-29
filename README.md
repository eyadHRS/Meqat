![Meqat Banner](assets/meqat-banner.png)

<div align="center">

# Meqat

**A Windows application that tracks your application and game usage time.**

[Download](../../releases) · [Report a Bug](../../issues)

</div>

---

# Meqat

**A Windows application that tracks how much time you spend using your applications and games.**

Meqat automatically discovers applications running on your computer, tracks their usage time, and gives you a clear overview of where your time goes.

Built for accuracy, simplicity, and reliability.

---

## Features

### Automatic Application Tracking
- Automatically discovers and tracks applications and games.
- Tracks applications even when they are running in the background or minimized.
- Detects multiple instances of the same application without counting them as separate applications.
- Preserves application records and usage history after an application is uninstalled.
- Displays application names and original icons whenever available.

### Usage Statistics
- Total usage time for each application.
- Live session tracking.
- Usage charts with multiple time ranges:
  - Today
  - This Week
  - This Month
  - This Year
  - Custom Range
- Detailed session history, including start time, end time, and duration.

### Data Protection
- Local SQLite database.
- Automatic daily backups.
- Keeps the latest 7 valid backups.
- Manual backup restoration.
- Database integrity checks and recovery mechanisms.
- Preserves historical records when application identities are updated.

### Windows Integration
- System Tray support.
- Minimize to Tray.
- Optional startup with Windows.
- Single-instance protection.
- Automatic tracking recovery after unexpected application shutdowns.

### Interface
- Minimal dark interface.
- Charcoal black and teal green visual identity.
- Collapsible sidebar.
- Dedicated Dashboard and application details pages.

---

## Screenshots

<img width="1175" height="783" alt="Screenshot 2026-11-29 130716" src="https://github.com/user-attachments/assets/dbb592ff-7268-4bd8-9258-09d8ea14b551" />

<img width="1177" height="781" alt="Screenshot 2026-11-29 130735" src="https://github.com/user-attachments/assets/1ff42831-0dfc-43e0-8011-4b278a72f651" />

---

## Installation

1. Open the [Releases](../../releases) page.
2. Download the latest Meqat installer.
3. Run the installer and follow the instructions.
4. Launch Meqat.

Meqat is distributed as a self-contained Windows x64 application and does not require a separate .NET runtime installation.

---

## System Requirements

- Windows 10 (version 22H2 or later) or Windows 11.
- 64-bit Windows (x64).

**Compatibility note:** Windows 11 has been used for application verification. Windows 10 compatibility still requires additional real-world testing.

---

## Privacy & Data Storage

Meqat is designed to keep its tracking data locally on your computer.

- No user account is required.
- No cloud account is required.
- Usage records are stored locally.
- Application data is stored in:

`%LOCALAPPDATA%\Meqat\`

The local database and backup files remain under your Windows user profile.

---

## Technology Stack

- C#
- WPF
- .NET 10
- SQLite
- Windows APIs

Meqat uses Windows process information and system timing facilities to track application usage while accounting for system sleep and hibernation behavior.

---

## Current Version

**Meqat 1.4.0**

See [Releases](../../releases) for the latest version and release notes.

---

## Project Status

Meqat is currently in its first complete release cycle.

The core application, tracking engine, database, backup and restoration system, and main interface have been implemented and verified through automated testing and real-world usage.

Some application-specific background activity detection and Windows compatibility scenarios may still have limitations.

---

## License

All rights reserved unless a license is explicitly provided.

---

**Meqat** — Understand where your time goes.
