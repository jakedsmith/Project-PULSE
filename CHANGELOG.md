# Changelog

Every merge into `main` gets its own version, newest first. The version you are running is
shown in the bottom right corner of PULSE.

- **0.X.0:** a new feature or a new look
- **0.x.X:** a fix, a small improvement or a documentation change
- **1.0.0:** the first full release, described in the roadmap

Versions 0.1.0 to 0.6.0 were numbered afterwards, so PULSE itself showed v0.1.0 for all of them.

## 0.14.2 (2026-12-30)

- While a quick scan runs, "Scan for threats" on the Response page shows the heartbeat from the
  PULSE logo, moving until Defender is done. With animations off, or while you play a game, the
  line stays still

## 0.14.1 (2026-12-30)

- "Check for updates" in Settings now finds new versions. In 0.13.0 and 0.14.0 it looked for them
  in the wrong place on GitHub, so those versions need this one installed by hand once

## 0.14.0 (2026-12-30)

- PULSE now starts to support Debian and Ubuntu. This is an early version without a download of
  its own yet. Windows works as before
- On Linux you get the Command Center, System Health with every running program, Network
  Intelligence, disk space alerts, and History
- The terminal in Network Intelligence has the Linux commands: ping, tracepath, traceroute,
  nslookup, ip, ss, nc and hostname. They only read, and PULSE says what to install when one is
  missing
- Protection status, the vulnerability check, change tracking and responses don't work on Linux
  yet, so PULSE lists them there under "Coming soon"

## 0.13.0 (2026-12-29)

- Updates in Settings: check for a new version of PULSE, read what is new, and install it with
  one button. PULSE closes, updates and opens again
- Tick "Check once a day" to get a notification when a new version is out. It is off until you
  turn it on
- Before installing, PULSE checks that the download is exactly the file published on GitHub
- PULSE has its own public page to download it from, so updating needs no GitHub account
- PULSE comes with license terms, and with the licenses of the open source software in it
- Parts of Qt that PULSE never used are gone, so the installer is smaller
- Running from source? Settings shows the command to update with Git

## 0.12.0 (2026-12-28)

- The process inspector on System Health now looks and works like Task Manager: Apps, Background
  processes and Windows processes, with icons, and programs with several processes in one row
- Live CPU, memory, disk and network percentages for every program, and for the whole PC in the
  column titles. Click a title to sort, or switch to MB, MB/s and Mbps with **Show amounts**
- It updates every 2 seconds while the page is open, so the Refresh button is gone. Gaming mode
  still pauses it
- Windows only shares the network use of your own programs with a standard user. The others show
  "–" unless PULSE runs as administrator

## 0.11.0 (2026-12-28)

- PULSE is now a normal Windows app: every release has an installer to download. No Python, Git,
  VS Code or administrator rights needed
- It uses the same settings and history as running from source, and keeps them when you update or
  uninstall
- Windows warns about an unknown publisher the first time, because PULSE isn't signed yet. The
  [setup guide](docs/INSTALL.md#why-windows-warns-you) explains what to do
- Fixed: PULSE could crash while closing if it had shown a notification
- Unexpected errors are now written to PULSE's log file

## 0.10.0 (2026-12-28)

- Gaming mode: PULSE notices when a game is running and pauses the process list, the connection
  list, change tracking and the daily app check. They pick up again when you stop playing
- A button at the top of the window shows whether it is on. Use it to switch gaming mode on or off
  yourself, or to tell PULSE that something isn't a game
- Animations stop while you play. Windows protection checks and live readings keep running
- It lowers the chance of trouble with anti-cheat software, but can't rule it out

## 0.9.0 (2026-12-28)

- History page: past alerts, what you did in PULSE and when it was running, in one timeline
- Charts of CPU, memory, network and the Windows drive for the last hour, day, week, month or
  everything kept. Point at a chart to see the same moment in all four
- PULSE now stores the average of each minute instead of a single reading, and adds network speed
  and disk use
- The "Keep history for" setting (30 days unless you change it) now also covers your actions

## 0.8.1 (2026-12-28)

- Fixed: notifications disappeared without a trace when Windows' Do not disturb was on. They now
  wait in the notification list, under PULSE's own name and icon
- The test notification button says what Windows did with it, right next to the button, and a new
  button opens Windows' notification settings
- Needs one new package: run `.venv\Scripts\python -m pip install -e .` after updating

## 0.8.0 (2026-12-28)

- Change Tracking page: save a snapshot of your healthy PC, then see new, changed and removed
  accounts, services, startup items, programs and open ports
- PULSE compares every 15 minutes while it is running, and new changes show up on the Alerts page
- Mark a change as expected to add it to your snapshot

## 0.7.0 (2026-12-28)

- Vulnerability Check page: Windows updates waiting to install, and outdated apps with the
  newest version and a command you can copy to update each one
- The app check uses Microsoft's winget and goes online only when you press the button, or once
  a day if you switch that on in Settings
- Outdated apps show up on the Alerts page

## 0.6.1 (2026-12-28)

- Every merge now has a version number, listed here with what changed
- The latest version is shown on the repo page, and each new one is published under Releases

## 0.6.0 (2026-12-28)

- Response page: run a Defender quick scan, block an address and manage startup items
- Stop a program from System Health and block an address from Connections
- Every action asks first and is recorded in a log on the PC

## 0.5.0 (2026-12-28)

- Alerts page: every warning in one place, ranked by severity
- Windows notifications for new warnings

## 0.4.1 (2026-12-28)

- README screenshots arranged as an even gallery

## 0.4.0 (2026-12-28)

- Protection status for Microsoft Defender, Windows Firewall, Secure Boot, BitLocker and
  Windows Update, on the new Endpoint Security page and the Command Center

## 0.3.3 (2026-12-28)

- README screenshots aligned side by side

## 0.3.2 (2026-12-28)

- README privacy statement reworded

## 0.3.1 (2026-12-28)

- README redesigned with a banner and screenshots; the setup guide has its own page

## 0.3.0 (2026-12-28)

- New look: the original HUD frames combined with a clean green-to-blue layout

## 0.2.2 (2026-12-19)

- Complete Windows 11 setup guide

## 0.2.1 (2026-12-19)

- README rewritten with the PULSE logo and feature list

## 0.2.0 (2026-12-19)

- Green tactical HUD with a live activity core and range rings
- Terminal tab for read-only network commands

## 0.1.1 (2026-12-19)

- Test that the Windows drive is listed first

## 0.1.0 (2026-12-19)

- First Windows 11 version: Command Center, System Health, Network Intelligence and Settings
