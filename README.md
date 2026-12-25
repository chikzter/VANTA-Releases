# VANTA downloads

A valid, privately issued household licence is required. Public downloads do not include activation or provider settings. Never post your licence, password or configured links in an issue.

## Connected Household · v0.3.61

On the enrolled primary computer use **Manage devices → Invite device**. On the other computer choose **Join an existing household**. Compare the code directly before approving. Paired devices can switch among all profiles. Offline copies remain accessible until the device reconnects and receives revocation. Only share providers that permit household use.

Physical controller and audio/video checks, signed-in distribution testing and hosted household acceptance are pending. An intermittent WebKit networking issue affected layout switching during rapid browsing on Debian 13. Two repeats passed. The cause remains open.

## [Windows x64 Stable](https://github.com/chikzter/VANTA-Releases/releases/latest)

[Download Setup](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.61/VANTA_Windows_Setup_v0.3.61_x64.exe) · [Portable ZIP](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.61/VANTA_Windows_Portable_v0.3.61_x64.zip) · [SHA-256 checksums](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.61/SHA256SUMS.txt) · [Release notes](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.61)

Choose Setup or extract the entire Portable ZIP. Keep the player and notices alongside VANTA.exe. Windows 10 or 11 x64 and Microsoft Evergreen WebView2 are required. Close Vanta and back up the full data directory before upgrading. Keep the previous version with its matching backup for rollback.

Use Settings → Updates for manual updates. Vanta verifies the signed Stable metadata and the Core download. Core alone is for the updater. Windows executables lack Authenticode signatures. You may see SmartScreen warnings. To check a downloaded package, run `Get-FileHash -Algorithm SHA256 .\filename` in PowerShell with the actual filename and compare it with SHA256SUMS.txt.

## [Linux x64 Preview](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.61-linux-preview)

[Download Linux Preview](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.61-linux-preview/VANTA_Linux_Portable_v0.3.61_x64.tar.gz) · [SHA-256 checksum](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.61-linux-preview/VANTA_Linux_Portable_v0.3.61_x64.tar.gz.sha256) · [Installation and dependencies](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.61-linux-preview)

Tested on Debian 13 in a virtual machine. Full platform parity remains incomplete. Read the Preview release for installation commands, dependencies and limitations. Use a separate Linux data directory and an unlocked Secret Service keyring. Updates are manual downloads.

## Rollback

Close Vanta and preserve the newer data separately. Restore your whole pre-upgrade backup with the matching [Windows v0.3.60](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.60) or [Linux v0.3.60 Preview](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.60-linux-preview). Restore the matching Linux keyring too. The previous version cannot use a paired-device grant or read cloud changes.

[All releases and previous versions](https://github.com/chikzter/VANTA-Releases/releases)
