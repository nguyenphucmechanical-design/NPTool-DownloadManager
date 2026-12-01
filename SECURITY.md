# Security & Integrity Policy

## Official Distribution Channels

Only download **NPTool_DownloadManager** binaries from the official GitHub Releases page of this repository:

- https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases

## Verifying Authenticode Signatures & Checksums

Every official release binary (`NPTool_DownloadManager_Setup.exe`, `NPTool_DownloadManager.exe`, `NPToolCore64.dll`, `NPToolCore32.dll`, `NPToolEngine.dll`, `NPToolBrowser.dll`, and `NPToolUI.dll`) is signed with **SHA-256 Authenticode** and a **DigiCert RFC3161** trusted timestamp.

Each release also publishes `SHA256SUMS.txt`. You can verify your downloaded installer in PowerShell:

```powershell
# 1. Verify SHA-256 hash against SHA256SUMS.txt from the release page
Get-FileHash .\NPTool_DownloadManager_Setup.exe -Algorithm SHA256

# 2. Inspect the embedded Authenticode digital signature & timestamp
Get-AuthenticodeSignature .\NPTool_DownloadManager_Setup.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
```

## Reporting a Vulnerability or False Positive

If you discover a security issue, broken signature, or antivirus false positive, please contact the developer directly instead of opening a public exploit report:

- **Email:** NguyenPhucSoftwareIT@gmail.com
- **Zalo:** https://zalo.me/84392977544

Please include the release version (`v1.0.0`), the SHA-256 hash of the file, Windows version/architecture, and steps to reproduce.
