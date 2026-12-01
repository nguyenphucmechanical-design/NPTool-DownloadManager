# Security & Integrity Policy

## Official Distribution Channels

Only download **NPTool_DownloadManager** binaries from the official GitHub Releases page of this repository:

- https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases

## Authenticode Publisher Certificate & Windows SmartScreen

Every official release binary (`NPTool_DownloadManager_Setup.exe`, `NPTool_DownloadManager.exe`, `NPToolCore64.dll`, `NPToolCore32.dll`, `NPToolEngine.dll`, `NPToolBrowser.dll`, and `NPToolUI.dll`) is signed with our self-signed **SHA-256 Authenticode** publisher certificate and a **DigiCert RFC3161** trusted timestamp:

- **Subject / Issuer:** `CN=NguyenPhucTool, E=NguyenPhucSoftwareIT@gmail.com`
- **SHA-1 Thumbprint:** `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`
- **Validity:** `2026-09-04` to `2036-09-04`
- **Timestamp Authority:** `CN=DigiCert SHA256 RSA4096 Timestamp Responder 2026 1, O="DigiCert, Inc.", C=US`

Because this is a self-signed publisher certificate rather than a commercial EV/OV CA certificate:
1. Windows Defender SmartScreen may display *"Windows protected your PC"* on fresh machines until download reputation builds.
2. `Get-AuthenticodeSignature` on machines without the publisher root installed will report `Status: UnknownError`, while still allowing you to confirm the exact `Thumbprint` (`89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`) and DigiCert timestamp.

## Verifying Checksums & VirusTotal

Each release publishes `SHA256SUMS.txt`. Verify your downloaded installer in PowerShell before bypassing SmartScreen (*More info → Run anyway*):

```powershell
# 1. Verify SHA-256 hash against SHA256SUMS.txt from the release page
Get-FileHash .\NPTool_DownloadManager_Setup.exe -Algorithm SHA256

# 2. Verify publisher Thumbprint & DigiCert RFC3161 timestamp
Get-AuthenticodeSignature .\NPTool_DownloadManager_Setup.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

You can also inspect any release artifact by its SHA-256 hash on VirusTotal:
- `NPTool_DownloadManager_Setup.exe`: https://www.virustotal.com/gui/file/ac3daa4ad56553d7ee2a9d6181a7d0ceeb78f09b0b721a9c350054e093636bda
- `NPTool_DownloadManager_v1.0.0_Portable.zip`: https://www.virustotal.com/gui/file/13a94756ba8677136e61ba8185c93e0c178d6fcb9a833ebee0aa76da323dfc3c
- `BrowserExtension_StoreUpload.zip`: https://www.virustotal.com/gui/file/6d5ad4a685f1ba3b964b68bf872686ab10aa563af970a1564a0f9324434cec43

## Reporting a Vulnerability or False Positive

If you discover a security issue, mismatched checksum, or antivirus false positive, please contact the developer directly instead of opening a public exploit report:

- **Email:** NguyenPhucSoftwareIT@gmail.com
- **Zalo:** https://zalo.me/84392977544

Please include the release version (`v1.0.0`), the SHA-256 hash of the file, Windows version/architecture, and steps to reproduce.
