<p align="center">
  <img src="docs/images/banner.png" alt="PULSE: Cybersecurity Command Center for Windows 11. Monitor. Diagnose. Defend. All from one screen." width="100%">
</p>

<p align="center">
  <a href="CHANGELOG.md"><img alt="Version 0.14.1" src="https://img.shields.io/badge/Version-0.14.1-00FF88?style=for-the-badge&labelColor=050B0A"></a>
  <img alt="Platform: Windows 11" src="https://img.shields.io/badge/Windows%2011-050B0A?style=for-the-badge&labelColor=050B0A&color=00A86B">
  <img alt="Python 3.11 or newer" src="https://img.shields.io/badge/Python-3.11%2B-1F9E8F?style=for-the-badge&labelColor=050B0A">
  <img alt="Interface: PySide6" src="https://img.shields.io/badge/UI-PySide6-2787C9?style=for-the-badge&labelColor=050B0A">
  <img alt="Data: local first" src="https://img.shields.io/badge/Data-Local%20first-2F9BFF?style=for-the-badge&labelColor=050B0A">
</p>

<p align="center">
  <b>Latest version: v0.14.1</b> &nbsp;·&nbsp; <a href="CHANGELOG.md">What's new</a>
</p>

<p align="center">
  <a href="#see-it-in-action"><b>Screenshots</b></a> &nbsp;·&nbsp;
  <a href="#capabilities"><b>Capabilities</b></a> &nbsp;·&nbsp;
  <a href="#download"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#security-by-design"><b>Security</b></a> &nbsp;·&nbsp;
  <a href="#roadmap"><b>Roadmap</b></a>
</p>

---

This is project PULSE. Your all in one cybersecurity command center. PULSE puts the power of system monitoring, network diagnostics, and cybersecurity analysis into one intelligent, secure desktop application - giving users complete visibility and control over their systems.

**Your system. Your data. Your command.** PULSE reads live from the heart of your PC and keeps
what it finds on your PC. What you see is real, up to the second, and yours alone.

<p align="center">
  <img src="docs/images/command-center.png" alt="The PULSE Command Center: live activity radar, CPU, memory and disk gauges, history charts and network throughput" width="100%">
</p>

## See it in action

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/system-health.png"><img src="docs/images/system-health.png" alt="System Health: CPU load per core and the process inspector with CPU, memory, disk and network use per program" width="100%"></a>
      <p><b>System Health</b><br><sub>Every drive, every core, every running process.</sub></p>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/endpoint-security.png"><img src="docs/images/endpoint-security.png" alt="Endpoint Security: the status of Defender, firewall, Secure Boot, BitLocker and Windows Update" width="100%"></a>
      <p><b>Endpoint Security</b><br><sub>Your Windows protections, and how to fix a weak spot.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/alerts.png"><img src="docs/images/alerts.png" alt="The Alerts page: active warnings ranked by severity, each with what to do about it" width="100%"></a>
      <p><b>Alerts</b><br><sub>Every warning in one place, most severe first.</sub></p>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/network-terminal.png"><img src="docs/images/network-terminal.png" alt="The PULSE terminal showing DNS, ping and port test results" width="100%"></a>
      <p><b>Built-in Terminal</b><br><sub>Network troubleshooting, locked to read-only commands.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/response.png"><img src="docs/images/response.png" alt="The Response page: run a Defender scan, block addresses and turn startup items off" width="100%"></a>
      <p><b>Response</b><br><sub>Act on a problem in one click. PULSE always asks first.</sub></p>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/vulnerability-check.png"><img src="docs/images/vulnerability-check.png" alt="The Vulnerability Check page: Windows updates waiting to install and a list of outdated apps" width="100%"></a>
      <p><b>Vulnerability Check</b><br><sub>Missing updates and outdated apps, riskiest first.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/change-tracking.png"><img src="docs/images/change-tracking.png" alt="The Change Tracking page: new, changed and removed services, startup items and programs since the snapshot" width="100%"></a>
      <p><b>Change Tracking</b><br><sub>What is different since your PC was healthy.</sub></p>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/history.png"><img src="docs/images/history.png" alt="The History page: charts of a week of readings above a timeline of alerts and actions" width="100%"></a>
      <p><b>History</b><br><sub>What happened on your PC, and when.</sub></p>
    </td>
  </tr>
</table>

<p align="center"><sub>Select any picture to view it full size. Every screen is the real PULSE interface, filled with sample data to keep personal details private.</sub></p>

## Capabilities

### Command Center
Your whole system at a glance, updated live.

- **Live activity radar** with download and upload arcs and an Idle, Active or Busy status
- **CPU, memory and disk gauges** that turn amber at 75% and red at 90%
- **History charts** for CPU, memory and network traffic, with peak values
- **Host details:** Windows 11 edition and build, processor, process count and uptime

### Alerts
One place for every warning, so you don't have to go looking for problems.

- **Ranked by severity:** critical, high, medium, low and info, with what to do about each one
- **Windows notifications** for medium and above while PULSE is running, sent once per problem and kept
  in the Windows notification list if you miss them
- **Clears itself** when the problem is fixed, and dismissed alerts come back if things get worse
- **Watches** your Windows protections, free disk space, changes since your snapshot and the
  results of your app checks

### Response
Fix a problem from the same screen that found it. PULSE explains each action and waits for your yes.

- **Scan:** start a Microsoft Defender quick scan and see what it found
- **Block an address** in Windows Firewall, in both directions, and unblock it whenever you like
- **Stop a program** from the process inspector. Programs that Windows needs are off limits
- **Startup items:** turn off what starts with Windows, and turn it back on, without uninstalling
- **Recorded:** every confirmed action goes into a log on your PC

### System Health
Find out what is using your PC, and where it lives on disk.

- **Storage** for every real drive, with the Windows drive first
- **Per-core CPU load**
- **Process inspector** laid out like Task Manager: apps, background and Windows processes, with
  live CPU, memory, disk and network percentages you can sort and search

### Network Intelligence
Four tools for understanding your network, in one place.

- **Interfaces:** IP addresses, MAC, speed and status for every adapter
- **Terminal:** `ping`, `tracert`, `pathping`, `nslookup`, `ipconfig`, `netstat`,
  `Test-NetConnection` and more, with live output, history and tab completion
- **Connections:** active TCP and UDP connections and listening ports, matched to their process
- **Subnet calculator:** network, broadcast, host range, mask and host count for any CIDR

### Endpoint Security
See whether Windows is protecting you, in plain English.

- **Five checks:** Microsoft Defender, Windows Firewall, Secure Boot, BitLocker and Windows Update
- **What it means and what to do:** every problem comes with the exact place to fix it
- **Never a false all-clear:** a check Windows won't answer is shown as unknown, not safe
- **Read-only and offline:** the checks need no administrator rights and change or send nothing

### Vulnerability Check
Find the missing updates that attackers count on.

- **Windows updates:** everything waiting to install, with security updates marked
- **Outdated apps:** the version you have, the newest one, and a command you can copy to update it
- **Riskiest first:** browsers, PDF readers and other apps that open things from the internet
- **Your choice to go online:** the app check runs when you press the button, or once a day if you
  switch that on. It uses Microsoft's `winget` to download Microsoft's app list and compares it on
  your PC. PULSE itself sends nothing; `winget` may send Microsoft usage data, depending on your
  Windows privacy settings

### Change Tracking
Know when something on your PC isn't the way you left it.

- **Save a snapshot** while your PC is healthy. PULSE compares it every 15 minutes while it runs
- **Five things watched:** accounts and who is an administrator, services, startup items, programs
  and the ports other devices could reach
- **Quiet about updates:** a new version of a program you already have doesn't count as a change
- **You decide:** mark a change as expected, or look into it with the advice next to it
- **Offline:** the snapshot stays on your PC, and nothing needs administrator rights

### History
Look back at what happened, and when.

- **Timeline:** past alerts with how long they lasted, what you did in PULSE, and when it started
- **Charts:** CPU, memory, network speed and the Windows drive, from the last hour to everything kept
- **Step back in time:** move a day or a week at a time, and point at a moment to compare all four
- **Honest gaps:** PULSE records only while it runs, and shows a gap when it wasn't
- **Yours:** history stays on your PC, for 30 days unless you choose another number in Settings

### Gaming mode
PULSE steps back while you play.

- **Automatic:** notices games by name, from the games Windows and Steam recognise. It never opens
  or reads the game itself
- **What pauses:** the process list, the connection list, change tracking, the daily app check and
  animations. Windows protection checks and live readings keep running
- **Yours to control:** switch it on or off at the top of the window, or mark a program as not a game
- **No promises about anti-cheat:** it makes trouble less likely, but every anti-cheat has its own
  rules. Don't run PULSE as administrator while you play, and close it when a ban would really hurt

### Make it yours
Set the refresh rate, how long history is kept, notifications, animations and the background style (range
rings, dots or plain).

## Download

1. Open the [latest release](https://github.com/jakedsmith/Project-PULSE/releases/latest) and, under
   **Assets**, download **PULSE for Windows 11 (installer)**.
2. Open the file. If Windows shows **Windows protected your PC**, choose **More info**, then
   **Run anyway**: PULSE isn't [signed](docs/INSTALL.md#why-windows-warns-you) yet.
3. PULSE is now in your Start menu. No Python, Git or administrator rights needed.

To update, open **Settings** and choose **Check for updates**. Your settings and history stay.


## Security by design

A security tool should be the last thing you have to worry about.

| Principle | What it means |
|---|---|
| **Local first** | Settings, history and logs stay in `%LOCALAPPDATA%\PULSE` on your PC |
| **Quiet by default** | PULSE goes online only when you run a diagnostic or check for updates or outdated apps. Anything that goes online by itself is opt-in and starts switched off |
| **Locked-down commands** | System tools run from a strict allowlist, only from Windows system folders, with every argument checked |
| **Asks first** | Nothing on your PC changes until you confirm it in PULSE. If it needs administrator rights, Windows asks you too, for that one change |
| **Read-only terminal** | No pipes, no chaining, and no commands that change settings |
| **Standard user** | Runs without administrator rights and tells you when a view is limited |
| **Honest status** | Modules that aren't built yet say so. PULSE never shows simulated data |

## Roadmap

| Module | Status | What it brings |
|---|:---:|---|
| **Command Center** | ✅ Live | Real-time overview of the whole system |
| **Alerts** | ✅ Live | Every warning in one place, ranked by severity, with Windows notifications |
| **System Health** | ✅ Live | Storage, per-core CPU and process inspector |
| **Network Intelligence** | ✅ Live | Interfaces, terminal, connections and subnet calculator |
| **Endpoint Security** | ✅ Live | Defender, Firewall, Secure Boot, BitLocker and Windows Update status. Still to come: security score |
| **Response** | ✅ Live | Defender scan, firewall block, stop a program and startup items, each with a confirmation |
| **Vulnerability Check** | ✅ Live | Missing Windows updates and outdated apps, riskiest first |
| **Change Tracking** | ✅ Live | New, changed and removed accounts, services, startup items, programs and open ports |
| **History** | ✅ Live | Past alerts, actions and readings, with charts and a timeline |
| **Event Log Analyzer** | Planned | Windows log viewer with detections for failed logons, new users, new services and cleared logs |
| **Threat Intelligence** | Planned | Opt-in reputation lookups for IPs, domains and file hashes, plus investigation cases |
| **PULSE AI Assistant** | Planned | Plain-English explanations of what PULSE finds. Local model first, read-only by design |
| **Reports & Analytics** | Planned | PDF and CSV reports from your history |

Support for Debian and Ubuntu is being built. The Command Center, System Health, Network
Intelligence and History already run there; the download is for Windows only for now.


## Under the hood

Built with **Python**, **PySide6 (Qt)**, **psutil** and **SQLite**. Data collection runs in
the background, so the interface stays responsive.

```mermaid
flowchart LR
    W["Windows 11"] --> C["Collectors<br/>real system data"]
    C --> B["Background workers"]
    B --> U["PULSE interface"]
    B --> D[("Local SQLite history")]
```

## License

Copyright © 2026 jakedsmith. All rights reserved. PULSE is free to use, but it is not open source:
you may not sell, republish or change it. See the [license terms](LICENSE.txt).

PULSE uses [Qt](https://www.qt.io) and PySide6 under the GNU Lesser General Public License,
version 3, and other open source software. `THIRD-PARTY-NOTICES.txt`, which is installed with
PULSE, has every license and says where to get the source code of Qt and PySide6.

---

<p align="center">
  <img src="assets/icons/pulse.png" alt="PULSE logo" width="56"><br>
  <b>PULSE</b><br>
  <sub>Monitor. Diagnose. Defend.</sub>
</p>
