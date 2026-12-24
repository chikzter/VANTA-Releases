# VANTA downloads

A valid, privately issued household licence is required. Public downloads do not include activation or provider settings. Never post your licence, password or configured links in an issue.

## [Windows x64 Stable](https://github.com/chikzter/VANTA-Releases/releases/latest)

Choose Setup or extract the entire Portable ZIP. Keep the player and notices alongside VANTA.exe. Windows 10 or 11 x64 and Microsoft Evergreen WebView2 are required. Close Vanta and back up the full data directory before upgrading. Keep the previous version with its matching backup for rollback.

Use Settings → Updates for manual updates. Vanta verifies the signed Stable metadata and the Core download. Core alone is for the updater. Windows executables lack Authenticode signatures. You may see SmartScreen warnings. To check a downloaded package, run `Get-FileHash -Algorithm SHA256 .\filename` in PowerShell with the actual filename and compare it with SHA256SUMS.txt.

## [Linux x64 Preview](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.60-linux-preview)

Tested on Debian 13 in a virtual machine. Full platform parity remains incomplete. Read the Preview release for installation commands, dependencies and limitations. Use a separate Linux data directory and an unlocked Secret Service keyring. Updates are manual downloads.

[All releases and previous versions](https://github.com/chikzter/VANTA-Releases/releases)
