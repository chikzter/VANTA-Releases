# VANTA downloads

Vanta requires a privately created account. Sign in with your email and password, then choose a profile. Your household can use up to four profiles without pairing computers. Never post passwords, setup codes, account data or configured addon links in an issue.

## Windows x64 Stable · v0.3.64

[Installer](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.64/VANTA_Windows_Setup_v0.3.64_x64.exe) · [Portable ZIP](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.64/VANTA_Windows_Portable_v0.3.64_x64.zip) · [SHA-256 checksums](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.64/SHA256SUMS.txt) · [Release notes](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.64)

On Windows 10 or 11 x64 use the installer or extract the entire Portable ZIP. Keep the player, runtime notices and licences alongside VANTA.exe. Microsoft Evergreen WebView2 is required. Existing installations can check for signed Stable updates under Settings → Updates. Update manifests use Ed25519 signatures. Windows binaries do not carry Authenticode signatures.

## Linux x64 Preview · v0.3.64

[Portable archive](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.64-linux-preview/VANTA_Linux_Portable_v0.3.64_x64.tar.gz) · [SHA-256 checksum](https://github.com/chikzter/VANTA-Releases/releases/download/v0.3.64-linux-preview/VANTA_Linux_Portable_v0.3.64_x64.tar.gz.sha256) · [Dependencies and installation](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.64-linux-preview)

**Before updating**, run `sudo apt install libmpv2 python3-gi-cairo` on Debian 13, Ubuntu 24.04 or Mint 22. Keep mpv installed. See the release notes for other distributions. If these libraries are unavailable, keep v0.3.63. Video now plays inside Vanta. Software rendering can drop frames with 4K video. Physical controllers and GPU acceleration remain unverified.

For manual upgrades, close Vanta and extract the verified archive into a fresh writable folder. Keep the old folder, user account, data paths and unlocked keyring. Starting with v0.3.62 use Settings → Updates → Check Linux Preview. This channel remains separate from Windows Stable. Debian 13 VM testing passed. Full platform parity remains incomplete. WebKit can still exit intermittently. Physical controllers and wider hardware configurations have limited coverage.

## Your library

Back up application data before upgrading. On Linux keep a matching backup of the keyring. Use your existing cloud account. Clicking the profile name opens Account & Data. Check the Cloud library status and avoid repeating a completed import. Supported history, lists, preferences and eligible provider settings follow the account. Share only where your provider allows it. Some providers require separate authentication. Custom artwork stays on each computer.

## Rollback

Close Vanta and preserve newer data separately. Use the previous [Windows Stable](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.63) or [Linux Preview](https://github.com/chikzter/VANTA-Releases/releases/tag/v0.3.63-linux-preview) installation with its matching pre-upgrade backup and original credentials. Keep v0.3.61 for legacy migration only. Keep your Linux keyring with the matching backup.

[All releases and previous versions](https://github.com/chikzter/VANTA-Releases/releases)
