# WinCare Studio Lite

**Clean, quiet, 100% source-visible Windows 10/11 care & security utility.**  
Zero unsigned `.exe` · Zero telemetry · Zero ads · Recycle Bin–only safety · 7 built-in languages.

**Official Website & Demo:** https://winstudio-hub.pages.dev

![WinCare Studio Screenshot](wincare-lite.png)

## Why WinCare Studio?
- **100% Source-Visible:** Read every `.cs` file in `Program.cs` and `src/` before running — compiles in memory via Windows PowerShell 5.1 (`Add-Type`).
- **No Smart App Control Warnings:** Zero unsigned `.exe` binaries.
- **Zero Telemetry / Zero Subscriptions:** Runs completely offline.
- **Multi-Language:** English (default), Tiếng Việt, Español, Deutsch, Français, 日本語, 简体中文 — drop any UTF-8 `*.lang` file into `lang/` to add your own.

## What's Free in Lite
- **Safe Junk Cleaner:** User/Windows Temp, browser caches (preserves logins & history), app caches, CrashDumps, optional GPU shader cache & Windows Update cache.
- **Windows Security Runner:** Live Microsoft Defender status + Quick, Full, Folder scan & signature update (`MpCmdRun.exe`).
- **Hardware Health Dashboard (2×2):** Drive space, SSD health/TRIM & SMART (Admin), battery wear/cycles/limit, CPU/RAM/slots, GPU temperature, device errors & 30-day hardware crash log.
- **Core System Tools:** Flush DNS, Disk Cleanup, Startup Apps, DISM + SFC integrity check, SSD ReTrim.

## Quick Start (2 steps)
1. Download `WinCareStudio-Lite-v1.0.zip` from Releases and extract it to a folder.
2. Double-click **`Start-WinCare.cmd`**. *(Optional: `Create-Desktop-Shortcut.cmd` adds a Desktop icon.)*

## Upgrade to WinCare Studio Pro (Optional)
One-time license (**$9 Early Bird** / **99.000₫** — offline forever) unlocks all 8 Pro tools:
- SHA-256 Duplicate Finder (code/3D project protection, Recycle Bin–only)
- Deep App Uninstaller + Leftover Cleaner (Win32 & Store, multi-OEM driver lock)
- Disk Space Analyzer (read-only top folders & ≥100 MB files)
- 1-Click Weekly Maintenance · Bulk Winget Updater · Background RAM Cleaner · Old Installers (>30d) · Export `.txt` Health Report

- **[Get WinCare Studio Pro ($9 Early Bird)](https://winstudio4.gumroad.com/l/wincare-studio-pro)**
- **[Get Complete 2-App Suite — WinCare Pro + WinMode Pro ($19 Early Bird)](https://winstudio4.gumroad.com/l/windows-studio-suite)**
- Support: `winstudio.support@gmail.com`

## Requirements & Integrity
- Windows 10 / 11 with built-in Windows PowerShell 5.1.
- Verify downloads with `SHA256SUMS.txt`:
```text
180dddcd5f1c170bb75c8257eddbf55c8a9c51974b70cf52258395cc7df3dfc7  WinCareStudio-Lite-v1.0.zip
```

## Contributing a Language
Copy `lang/en.lang` to `lang/<code>.lang`, update `_code=` and `_name=`, translate values in UTF-8, and open a PR — new files appear automatically in the sidebar dropdown.
