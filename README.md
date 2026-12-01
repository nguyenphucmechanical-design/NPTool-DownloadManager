<div align="right">
  <strong>English</strong> · <a href="README.vi.md">Tiếng Việt</a>
</div>

<div align="center">

<img src="assets/logo.png" alt="NPTool_DownloadManager Logo" width="112" height="112" />

<h1>NPTool_DownloadManager</h1>

<h3>Accelerate any file, 4K/8K video, cloud link, or torrent at full line speed.</h3>

<p>
  The free, native Windows alternative to <strong>IDM</strong> — powered by a dual <strong>Go 1.26 (x64 / x86)</strong> engine with
  <strong>HTTP/3 QUIC</strong>, adaptive stream ramp-up, <strong>zero-FFmpeg 4K/8K HDR video muxing</strong>,
  <strong>Google Drive quota bypass</strong>, <strong>MEGA parallel decryption</strong>, and built-in <strong>BitTorrent</strong>.<br/>
  <sub>No paywall, no ads, no pre-download nags — 100% freeware for Windows 7 SP1 – Windows 11.</sub>
</p>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest">
    <img src="https://img.shields.io/github/v/release/nguyenphucmechanical-design/NPTool-DownloadManager?label=release&color=2563eb&style=flat" alt="Latest Release" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/stargazers">
    <img src="https://img.shields.io/github/stars/nguyenphucmechanical-design/NPTool-DownloadManager?color=eab308&style=flat" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases">
    <img src="https://img.shields.io/github/downloads/nguyenphucmechanical-design/NPTool-DownloadManager/total?label=downloads&color=10b981&style=flat" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-7%20--%2011%20(x64%20%2F%20x86)-0078D6?style=flat" alt="Windows 7 to 11" />
  <img src="https://img.shields.io/badge/Signed-SHA--256%20%2B%20RFC3161-8b5cf6?style=flat" alt="Authenticode Signed" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Freeware-0ea5e9?style=flat" alt="Freeware License" />
  </a>
</p>

<br/>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest">
    <img src="assets/btn-download.svg" alt="Download NPTool Download Manager v1.0.0" width="296" />
  </a>
  &nbsp;&nbsp;
  <a href="README.vi.md">
    <img src="assets/btn-vi.svg" alt="Đọc bản Tiếng Việt" width="296" />
  </a>
</p>

<br/>

<img src="assets/demo-showcase.gif" alt="NPTool_DownloadManager — Live UI Showcase (Night, Dawn, 4K/8K Video & Cloud, BitTorrent, 2-in-1 Installer)" width="920" />

<sub><em>Interactive Tour — Multi-stream acceleration, circadian themes, 4K/8K video &amp; cloud scanner, built-in BitTorrent, and 2-in-1 installer.</em></sub>

</div>

---

## Why NPTool_DownloadManager?

- **Dual Native Go 1.26 Engine (`x64` + `x86`)** — Packs both `NPToolCore64.dll` and `NPToolCore32.dll` with zero external MinGW or VC++ runtime requirements. Pairs with a crisp `.NET Framework 4.8` WPF interface.
- **Adaptive Concurrency & Dynamic Work-Stealing** — Supports `1–128` manual streams or smart `Auto` mode that ramps progressively (`8 → 12 → 16 → 24 → 32`), locks at peak mirror throughput, and rolls back automatically on server contention.
- **Crash-Safe Resume** — Flushes RAM write buffers roughly every 800 ms and writes atomic `.hdm` checkpoints every second, preserving progress even on sudden power loss or hard termination. Refresh expired signed links without re-downloading saved bytes.
- **Zero-FFmpeg / Zero-yt-dlp 4K & 8K Video Engine** — Extracts streams natively from YouTube, Facebook, TikTok, and HLS (including AES-128), then muxes Faststart MP4 and WebM directly in Go without external binaries.
- **Cloud & Google Drive Quota Bypass** — Built-in Google Drive folder scanner with 2-layer 24-hour quota bypass (in-app Google sign-in + broker fallback), parallel MEGA.nz AES-128-CTR decryption, and direct resolution for MediaFire, Gofile, Pixeldrain, and Dropbox.
- **Integrated BitTorrent Client** — Full `anacrolix/torrent` engine supporting Magnet links, `.torrent` files, DHT, WebSeeds, selective file picking, piece-map inspection, and `.torrent` creation.
- **100% Freeware & Signed** — Every released binary is Authenticode-signed (`SHA-256` + DigiCert `RFC3161` timestamp). No license nag, no ads, and no forced donate popups.

---

## Feature Matrix

| Category | Capabilities |
| :--- | :--- |
| **Network & Protocol** | HTTP/1.1, HTTP/2, **HTTP/3 (QUIC)**, Chrome **uTLS** fingerprinting, HTTP/SOCKS5 proxy, custom headers & cookies |
| **Acceleration** | `1–128` streams, `Auto` progressive ramp-up (`8 → 12 → 16 → 24 → 32`), dynamic Work-Stealing, per-job & global speed limiter |
| **Resilience** | Periodic buffer flush (~0.8 s), atomic `.hdm` state checkpoint (~1 s), instant Pause/Resume, expired URL refresh with zero progress loss |
| **4K / 8K Video** | YouTube (InnerTube multi-client), Facebook, TikTok, HLS (AES-128) — **Pure-Go Faststart MP4 & WebM muxer** (no FFmpeg / yt-dlp needed) |
| **Cloud Storage** | Google Drive (single file, folder scan, 24h quota bypass), MEGA.nz (parallel AES-128-CTR), MediaFire, Gofile, Pixeldrain, Dropbox |
| **BitTorrent** | Magnet & `.torrent`, DHT, WebSeeds, selective file tree, visual piece map, built-in `.torrent` creator |
| **Browser Capture** | **Manifest V3** extension (`v1.2.10`) for Chrome, Edge, Brave, Cốc Cốc, Opera, Vivaldi — intercepts downloads, right-click video & Magnet links |
| **Workflow & UI** | Smart Queue, Scheduler, Auto-Extract (ZIP/RAR/7Z), MD5/SHA-256 verifier, Clipboard watcher, 4 circadian themes (**Dawn / Day / Dusk / Night**), VI/EN instant switch |
| **Distribution** | Single **2-in-1 Setup & Portable** installer (~18.3 MB), standalone Portable ZIP (`portable.flag`), CLI mode (`--cli`), Authenticode signed |

---

## Visual Tour

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-dawn.webp"><img src="assets/shot-dawn.webp" alt="Dawn Theme UI" width="100%" /></a>
      <br/><sub><strong>Dawn Theme (Warm Light)</strong> — Soft stone-cream palette with terracotta accents</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-video-cloud.webp"><img src="assets/shot-video-cloud.webp" alt="4K/8K Video & Cloud Scanner" width="100%" /></a>
      <br/><sub><strong>4K/8K Video &amp; Cloud Scanner</strong> — Native stream picker &amp; batch folder grabber</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-torrent.webp"><img src="assets/shot-torrent.webp" alt="BitTorrent Client" width="100%" /></a>
      <br/><sub><strong>Built-in BitTorrent</strong> — Magnet/torrent downloads, selective files &amp; piece map</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-settings.webp"><img src="assets/shot-settings.webp" alt="Settings Center" width="100%" /></a>
      <br/><sub><strong>Settings Center</strong> — Categories, threads, Extension MV3, Drive &amp; Proxy</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-night.webp"><img src="assets/shot-night.webp" alt="Night Theme UI" width="100%" /></a>
      <br/><sub><strong>Night Theme (Obsidian Dark)</strong> — High-contrast dark workspace &amp; live graph</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-setup.webp"><img src="assets/shot-setup.webp" alt="2-in-1 Setup & Portable Installer" width="100%" /></a>
      <br/><sub><strong>2-in-1 Multi-DPI Installer</strong> — Switch between Standard Setup or Portable in 1 click</sub>
    </td>
  </tr>
</table>

---

## Quick Start

### Option 1 — Standard Installer or Portable Wizard (Recommended)
1. Download **`NPTool_DownloadManager_Setup.exe`** from the [Latest Release](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest).
2. Run the wizard and choose **English** or **Tiếng Việt**.
3. Pick **Standard Installation** (Start Menu, auto-start, clean uninstaller) or **Portable Mode** (extracts ready-to-run folder with `portable.flag`).

### Option 2 — Standalone Portable Archive
1. Download **`NPTool_DownloadManager_v1.0.0_Portable.zip`** from the [Latest Release](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest).
2. Extract anywhere (USB drive or local folder) and run `NPTool_DownloadManager.exe`.
3. `portable.flag` is pre-included so settings stay inside the app directory without touching Windows startup registry entries.

### Option 3 — Browser Extension (Manifest V3)
1. Open **Settings → Browser & Drive** inside `NPTool_DownloadManager`, or extract **`BrowserExtension_StoreUpload.zip`** from the release.
2. Navigate to `chrome://extensions` (or `edge://extensions`, `brave://extensions`).
3. Enable **Developer mode**, click **Load unpacked**, and select the `BrowserExtension` folder.

### CLI Mode
Run high-speed multi-stream downloads directly from PowerShell or Command Prompt:

```powershell
NPTool_DownloadManager.exe --cli <url> [output_file] [connections=32]
```

> Press `Ctrl+C` during a CLI download to pause cleanly and save `.hdm` resume state.

---

## System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 7 SP1, Windows 8.1, Windows 10, Windows 11 (64-bit or 32-bit) |
| **Runtime** | .NET Framework 4.8 (built into Windows 10/11; no VC++ / MinGW / FFmpeg required) |
| **Disk Space** | ~60 MB extracted (~18.3 MB compressed installer) |

---

## Security, SmartScreen & Integrity Verification

All 7 release binaries (`NPTool_DownloadManager_Setup.exe`, `NPTool_DownloadManager.exe`, `NPToolCore64.dll`, `NPToolCore32.dll`, `NPToolEngine.dll`, `NPToolBrowser.dll`, and `NPToolUI.dll`) are signed with our **SHA-256 Authenticode publisher certificate** (`CN=NguyenPhucTool`, SHA-1 Thumbprint `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`) and timestamped by **DigiCert SHA256 RSA4096 Timestamp Responder (`RFC3161`)**.

### Windows SmartScreen Note
Because **NPTool_DownloadManager** is independent freeware signed with a self-signed publisher certificate (rather than a paid EV/OV commercial CA), Windows Defender SmartScreen may display *"Windows protected your PC"* on first run, and `Get-AuthenticodeSignature` will report `UnknownError` for the untrusted root while preserving the verified Thumbprint and DigiCert timestamp.

To verify your download before running:

1. **Check SHA-256 & VirusTotal** against `SHA256SUMS.txt` attached to the release:

| Release File | SHA-256 | VirusTotal Lookup |
| :--- | :--- | :--- |
| `NPTool_DownloadManager_Setup.exe` | `ac3daa4ad56553d7ee2a9d6181a7d0ceeb78f09b0b721a9c350054e093636bda` | [Check on VirusTotal](https://www.virustotal.com/gui/file/ac3daa4ad56553d7ee2a9d6181a7d0ceeb78f09b0b721a9c350054e093636bda) |
| `NPTool_DownloadManager_v1.0.0_Portable.zip` | `13a94756ba8677136e61ba8185c93e0c178d6fcb9a833ebee0aa76da323dfc3c` | [Check on VirusTotal](https://www.virustotal.com/gui/file/13a94756ba8677136e61ba8185c93e0c178d6fcb9a833ebee0aa76da323dfc3c) |
| `BrowserExtension_StoreUpload.zip` | `6d5ad4a685f1ba3b964b68bf872686ab10aa563af970a1564a0f9324434cec43` | [Check on VirusTotal](https://www.virustotal.com/gui/file/6d5ad4a685f1ba3b964b68bf872686ab10aa563af970a1564a0f9324434cec43) |

2. **Verify hash, certificate thumbprint & DigiCert timestamp in PowerShell:**

```powershell
Get-FileHash .\NPTool_DownloadManager_Setup.exe -Algorithm SHA256
Get-AuthenticodeSignature .\NPTool_DownloadManager_Setup.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

3. If SmartScreen prompts, click **More info → Run anyway** once the SHA-256 hash matches.

See [SECURITY.md](SECURITY.md) for security reporting details and [LICENSE](LICENSE) for freeware distribution terms.

---

## Community & Support

- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/issues)
- **Zalo Community Group:** [Join Nguyen Phuc Software Group](https://zalo.me/g/fnmq6fhri4dfoenzawhn)
- **Direct Developer Contact (Zalo):** [zalo.me/84392977544](https://zalo.me/84392977544)
- **Email:** `NguyenPhucSoftwareIT@gmail.com`

---

<div align="center">
  <sub>Built with care by <strong>Nguyen Phuc Software</strong> · Freeware · Official Release Repository</sub>
</div>
