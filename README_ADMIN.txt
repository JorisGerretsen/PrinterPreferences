Printer Preferences - Administrator & Deployment Guide
======================================================

This guide is for administrators who install and manage Printer Preferences on
session hosts. For end-user instructions see README_EN.txt / README_NL.txt /
README_DE.txt.


Overview
--------
Printer Preferences saves and restores each user's default printer and per-printer
printing preferences (duplex, colour, paper tray, etc.) across sessions and
session hosts. It is designed for RDS / AVD / Citrix environments with roaming
profiles (FSLogix or similar). The application runs entirely in the user context
and needs no administrator rights while running; administrator rights are only
required once, for a machine-wide installation.


System requirements
--------------------
- Windows 10 / 11, or Windows Server 2016 / 2019 / 2022 / 2025 (x64).
- .NET Framework 4.8 (included in supported Windows versions by default).


Installation
------------
Interactive (current user):
  PrinterPreferences_Setup.exe

Silent, machine-wide (all users) - run as administrator:
  PrinterPreferences_Setup.exe /ALLUSERS /VERYSILENT /SUPPRESSMSGBOXES /NORESTART

- A machine-wide install places the program in
  "C:\Program Files (x86)\Printer Preferences" and starts it for every user at
  logon via HKLM...\Run.
- A per-user install places it in the user's profile and starts it via HKCU...\Run.
- During a machine-wide upgrade the installer closes any running instances in all
  sessions (CloseApplications=force, RestartApplications=no); they start again at
  the next logon.


Deployment recommendations
--------------------------
- Run machine-wide installs from a deployment tool or service account
  (SCCM / Intune / SYSTEM context), not from a personal administrator account.
  The uninstall record (unins000.dat) stores the installing account and computer
  name and is readable by all users; a deployment/system account avoids exposing a
  personal admin identity on shared session hosts.
- Deploy during a maintenance window or in drain mode, because a machine-wide
  upgrade closes running instances in active sessions.
- Never pass /DIR= pointing to a user-writable directory for a machine-wide
  install (that would make the autostart target writable by standard users).


Code signing
------------
The binaries, installer and uninstaller are digitally signed. If the signing
certificate is issued by an internal (non-public) authority, distribute that
certificate to the session hosts via GPO - into Trusted Root Certification
Authorities and Trusted Publishers - so the signatures validate as trusted. If a
publicly trusted certificate is used, no distribution is required.


File and registry locations
---------------------------
Per-user data (stored in the roaming profile / FSLogix container):
- Settings : %APPDATA%\Printer Preferences\printer_settings.dat   (DPAPI-encrypted)
- Log file : %APPDATA%\Printer Preferences\printerpref.log
- Registry : HKEY_CURRENT_USER\Software\Printer Preferences

Program files (machine-wide install):
- C:\Program Files (x86)\Printer Preferences

Autostart:
- Machine-wide : HKLM\...\Microsoft\Windows\CurrentVersion\Run "Printer Preferences"
- Per-user     : HKCU\...\Microsoft\Windows\CurrentVersion\Run "Printer Preferences"
  (a per-user entry is not created when a machine-wide entry already exists, to
   avoid starting the app twice at logon)


Windows default-printer behaviour
---------------------------------
To restore a chosen default printer reliably, the application sets
LegacyDefaultPrinterMode = 1 under
HKCU\Software\Microsoft\Windows NT\CurrentVersion\Windows (this turns off
"Let Windows manage my default printer"). If you manage this setting centrally via
GPO or Intune, account for this behaviour.


Uninstall
---------
Interactive : via "Apps & features", or run unins000.exe in the install folder.
Silent      : "C:\Program Files (x86)\Printer Preferences\unins000.exe" /VERYSILENT

The uninstaller removes only the files and shortcuts this product installed; it
does not delete user-chosen directories or other products' Start-menu folders.
Per-user settings in the profile are left in place.


Support
-------
When reporting an issue, include the user's log file:
  %APPDATA%\Printer Preferences\printerpref.log
(Tray icon -> Help -> View log file opens it directly.)

Copyright (C) 2026 Joris Gerretsen
