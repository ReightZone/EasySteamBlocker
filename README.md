# EasySteamBlocker
Follow Up on the work of Rossy167, an user-friendly version of the same work out of the same principle with an AI-asisted development.

Easy Steam Blocker (GUI)

# A simple two-button interface to block and unblock Steam's internet access on Windows — no more manual PowerShell back-and-forth.

Why? Steam's Family Sharing won't let two people play at the same time on the same network. Blocking Steam.exe's network access stops it from checking in, so multiple accounts can play simultaneously.

Built on top of the original script by Rossy167/steam-blocker — this wraps that idea in a small WinForms GUI so you don't have to touch the terminal.

# Features

Auto-detects your Steam install path
One-click Block / Unblock buttons
Live status indicator
No persistent background process — it just toggles a Windows Firewall rule

# Usage

1- Close Steam completely.

2- Run EasySteamBlocker.exe (or EasySteamBlocker.ps1 if running from source) — you'll get a UAC prompt, since firewall rules require admin rights.

3- Click Block Steam before your second account logs in, Unblock Steam when you're done.
Running from source

# One-time: allow local scripts to run from powershell

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\SteamBlocker.ps1

# Building the .exe yourself on powershell using PS2EXE

Install-Module ps2exe -Scope CurrentUser
ps2exe .\SteamBlocker.ps1 .\SteamBlocker.exe -requireAdmin -noConsole

# ⚠️ Notes
This tool modifies your Windows Firewall rules (adds/removes a rule named SteamBlocker-NoInternet). It doesn't touch anything else on your system.

Because it's an unsigned executable that edits firewall rules, Windows SmartScreen or Defender may flag it on first run.
That's a false positive common to small unsigned utilities — you can inspect the source yourself (SteamBlocker.ps1) since it's fully readable, plain PowerShell.

# Use at your own discretion — this isn't officially sanctioned by Valve, just a network-level workaround.

# License

MIT — do whatever you want with it.

# Credit

Original concept and PowerShell scripts: Rossy167
