<div align="right">
  <a href="README.md">English</a> · <strong>Tiếng Việt</strong>
</div>

<div align="center">

<img src="assets/logo.png" alt="Logo NPTool_DownloadManager" width="112" height="112" />

<h1>NPTool_DownloadManager</h1>

<h3>Tăng tốc tải file, video 4K/8K, link Cloud và BitTorrent tối đa băng thông đường truyền.</h3>

<p>
  Trình quản lý tải xuống miễn phí cho Windows thay thế <strong>IDM</strong> — vận hành bằng lõi kép <strong>Go 1.26 (x64 / x86)</strong> hỗ trợ
  <strong>HTTP/3 QUIC</strong>, tự động tăng/giảm luồng thích ứng, <strong>ghép video 4K/8K HDR không cần FFmpeg</strong>,
  <strong>vượt giới hạn 24h Google Drive</strong>, <strong>giải mã song song MEGA.nz</strong> và tích hợp sẵn <strong>BitTorrent</strong>.<br/>
  <sub>Không quảng cáo, không khóa tính năng, không hiện bảng quyên góp chặn tải — miễn phí 100% cho Windows 7 SP1 – Windows 11.</sub>
</p>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest">
    <img src="https://img.shields.io/github/v/release/nguyenphucmechanical-design/NPTool-DownloadManager?label=phi%C3%AAn%20b%E1%BA%A3n&color=2563eb&style=flat" alt="Phiên bản mới nhất" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/stargazers">
    <img src="https://img.shields.io/github/stars/nguyenphucmechanical-design/NPTool-DownloadManager?color=eab308&style=flat" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases">
    <img src="https://img.shields.io/github/downloads/nguyenphucmechanical-design/NPTool-DownloadManager/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=10b981&style=flat" alt="Tổng lượt tải" />
  </a>
  <img src="https://img.shields.io/badge/Windows-7%20--%2011%20(x64%20%2F%20x86)-0078D6?style=flat" alt="Windows 7 đến 11" />
  <img src="https://img.shields.io/badge/K%C3%BD%20s%E1%BB%91-SHA--256%20%2B%20RFC3161-8b5cf6?style=flat" alt="Đã ký số Authenticode" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Gi%E1%BA%A5y%20ph%C3%A9p-Freeware-0ea5e9?style=flat" alt="Giấy phép Freeware" />
  </a>
</p>

<br/>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest">
    <img src="assets/btn-download-vi.svg" alt="Tải NPTool Download Manager v1.0.0 Miễn Phí" width="296" />
  </a>
  &nbsp;&nbsp;
  <a href="README.md">
    <img src="assets/btn-en.svg" alt="Read in English" width="296" />
  </a>
</p>

<br/>

<img src="assets/demo-showcase.gif" alt="NPTool_DownloadManager — Giới thiệu trực quan 5 màn hình thực tế" width="920" />

<sub><em>Xem nhanh 5 màn hình thực tế — Tăng tốc đa luồng (Night), chủ đề sáng (Dawn), quét Video 4K/8K &amp; Cloud, BitTorrent và Bộ cài 2-trong-1.</em></sub>

</div>

---

## Điểm Nổi Bật

- **Lõi Native Go 1.26 Kép (`x64` & `x86`)** — Tích hợp sẵn `NPToolCore64.dll` và `NPToolCore32.dll`, hoàn toàn không phụ thuộc DLL MinGW hay gói VC++ bên ngoài; kết hợp giao diện WPF `.NET Framework 4.8` sắc nét đa DPI.
- **Tăng Luồng Thích Ứng & Work-Stealing Động** — Hỗ trợ chọn thủ công `1–128` luồng hoặc chế độ **Tự động (Auto)** dò dần `8 → 12 → 16 → 24 → 32` luồng, tự khóa ngưỡng tối ưu và lùi luồng khi mirror bị nghẽn để tránh tụt tốc độ.
- **Tải Tiếp An Toàn Khi Mất Điện / Đóng Đột Ngột** — Xả đệm RAM xuống đĩa định kỳ mỗi ~800 ms và lưu điểm phục hồi `.hdm` nguyên tử mỗi 1 giây. Hỗ trợ làm mới link tải hết hạn mà không mất phần dung lượng đã tải.
- **Tải Video 4K / 8K HDR & Chuyển MP3 Không Cần FFmpeg** — Phân tích trực tiếp YouTube, Facebook, TikTok, HLS (AES-128), ghép MP4/WebM bằng lõi Go thuần, **chuyển âm thanh sang MP3 320 / 192 kbps kèm thẻ ID3v2.3 & ảnh bìa** không cần FFmpeg, hỗ trợ tải riêng phụ đề `.srt` hoặc nhúng thẳng vào MP4.
- **Hỗ Trợ Cloud & Vượt Quota 24h Google Drive** — Quét toàn bộ thư mục Google Drive, vượt giới hạn 24h hai lớp (đăng nhập Google ngay trong app + hệ thống cấp phát dự phòng), giải mã song song MEGA.nz AES-128-CTR, hỗ trợ MediaFire, Gofile, Pixeldrain, Dropbox.
- **Trình Tải BitTorrent Nâng Cao (Chuẩn qBittorrent)** — Lõi `anacrolix/torrent` với **cây thư mục phân cấp**, thêm trực tiếp **Tracker lẻ & nhiều link nguồn danh sách Tracker** (`ngosang`, `XIU2`, `newTrackon`) ngay cả khi đang tải, **tải tuần tự** (xem trước video), **ưu tiên mảnh đầu/cuối**, tự dừng **Share Ratio**, DHT, WebSeeds và tạo tệp `.torrent`.
- **Trải Nghiệm Gọn Nhanh & Miễn Phí 100%** — Hộp thoại thêm link/torrent 1 bước tự nhận Clipboard, bảng Chi tiết đóng/mở nhanh (`Ctrl+I`), ẩn/hiện nút thanh tiêu đề, **Xuất/Nhập cài đặt (`.json`)**, thông báo Toast góc màn hình kèm chuông báo, toàn bộ 7 tệp nhị phân được ký số `SHA-256` + `DigiCert RFC3161`.

---

## Bảng Tính Năng Chi Tiết

| Nhóm tính năng | Khả năng thực tế |
| :--- | :--- |
| **Giao thức mạng** | HTTP/1.1, HTTP/2, **HTTP/3 (QUIC)**, giả lập dấu vân tay TLS Chrome (**uTLS**), Proxy HTTP/SOCKS5, hỗ trợ Cookie & Header trình duyệt |
| **Tăng tốc tải** | `1–128` luồng, chế độ `Auto` nâng luồng thích ứng (`8 → 12 → 16 → 24 → 32`), Work-Stealing động, giới hạn tốc độ tổng hoặc từng tác vụ |
| **Chống mất tiến độ** | Xả đệm ~0.8 giây, lưu `.hdm` nguyên tử mỗi ~1 giây, Tạm dừng / Tải tiếp tức thì, làm mới link hết hạn giữ nguyên `%` đã lưu |
| **Video 4K / 8K & MP3** | YouTube (InnerTube đa client), Facebook, TikTok, HLS (AES-128) — **bộ ghép MP4/WebM Go thuần**, **chuyển MP3 320/192 kbps + thẻ ID3v2.3 & ảnh bìa**, tách riêng `.srt` hoặc nhúng phụ đề, công tắc lưu ảnh bìa (không cần FFmpeg / yt-dlp) |
| **Kho lưu trữ Cloud** | Google Drive (file lẻ, quét thư mục, vượt quota 24h), MEGA.nz (giải mã AES-128-CTR song song), MediaFire, Gofile, Pixeldrain, Dropbox |
| **BitTorrent** | Magnet & `.torrent`, **cây thư mục 3 trạng thái**, bơm **Tracker & nhiều link nguồn Tracker** trực tiếp khi đang tải, **tải tuần tự** & **ưu tiên mảnh đầu/cuối**, tự dừng **Share Ratio**, DHT, WebSeeds, bản đồ mảnh & tạo `.torrent` |
| **Tiện ích trình duyệt** | Extension **Manifest V3** (`v1.2.10`) cho Chrome, Edge, Brave, Cốc Cốc, Opera, Vivaldi — tự bắt link tải, chuột phải tải video & link Magnet |
| **Giao diện & Tiện ích** | Hàng đợi thông minh, giới hạn tốc độ nhanh, Hẹn giờ, Tự giải nén (ZIP/RAR/7Z), Kiểm tra MD5/SHA-256, Toast góc màn hình + chuông báo, bảng Chi tiết đóng mở (`Ctrl+I`), **Xuất/Nhập cài đặt (`.json`)**, tùy chỉnh thanh tiêu đề, 4 chủ đề sinh học, đổi VI/EN tức thì |
| **Đóng gói** | Bộ cài **2-trong-1 Setup & Portable** (~18.4 MB), bản ZIP Portable (`portable.flag`), hỗ trợ dòng lệnh (`--cli`), ký số đầy đủ |

---

## Hình Ảnh Giao Diện Thực Tế

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-dawn.webp"><img src="assets/shot-dawn.webp" alt="Chủ đề Bình Minh" width="100%" /></a>
      <br/><sub><strong>Chủ đề Bình Minh (Dawn)</strong> — Tông kem đá ấm dịu mắt kết hợp điểm nhấn cam đất</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-video-cloud.webp"><img src="assets/shot-video-cloud.webp" alt="Tab Quét Video 4K/8K và Cloud" width="100%" /></a>
      <br/><sub><strong>Quét Video 4K/8K &amp; Cloud</strong> — Chọn độ phân giải gốc &amp; tải hàng loạt thư mục</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-torrent.webp"><img src="assets/shot-torrent.webp" alt="Tab BitTorrent" width="100%" /></a>
      <br/><sub><strong>Trình tải BitTorrent tích hợp</strong> — Magnet, chọn file lẻ &amp; bản đồ mảnh</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-settings.webp"><img src="assets/shot-settings.webp" alt="Tab Cài đặt" width="100%" /></a>
      <br/><sub><strong>Trung tâm Cài đặt</strong> — Phân mục file, luồng tải, Extension MV3, Drive &amp; Proxy</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-night.webp"><img src="assets/shot-night.webp" alt="Chủ đề Ban Đêm" width="100%" /></a>
      <br/><sub><strong>Chủ đề Ban Đêm (Night)</strong> — Nền tối Obsidian sâu bảo vệ mắt cùng biểu đồ tốc độ</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-setup.webp"><img src="assets/shot-setup.webp" alt="Bộ cài 2-trong-1 Setup và Portable" width="100%" /></a>
      <br/><sub><strong>Bộ cài 2-trong-1 Đa DPI</strong> — 1 cú click chọn Cài đặt chuẩn hoặc giải nén Portable</sub>
    </td>
  </tr>
</table>

---

## Hướng Dẫn Cài Đặt Nhanh

### Cách 1 — Bộ cài 2-trong-1 Setup & Portable (Khuyên dùng)
1. Tải **`NPTool_DownloadManager_Setup.exe`** tại trang [Phát hành mới nhất (Releases)](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest).
2. Chạy tệp cài đặt và chọn ngôn ngữ **Tiếng Việt** hoặc **English**.
3. Chọn **Cài đặt chuẩn** (tạo shortcut Start Menu, gỡ cài đặt sạch 100%) hoặc **Chế độ Portable** (giải nén sẵn tệp `portable.flag` để chạy ngay không ghi Registry).

### Cách 2 — Bản Portable Nén Sẵn (Không cần cài)
1. Tải **`NPTool_DownloadManager_v1.0.0_Portable.zip`** tại trang [Releases](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/releases/latest).
2. Giải nén ra bất kỳ thư mục hoặc USB nào rồi chạy `NPTool_DownloadManager.exe`.
3. Thư mục đã tích hợp sẵn `portable.flag` để lưu toàn bộ cấu hình ngay cạnh file chạy.

### Cách 3 — Cài Tiện Ích Bắt Link Trình Duyệt (Extension MV3)
1. Mở mục **Cài đặt → Trình duyệt & Drive** trong phần mềm, hoặc giải nén tệp **`BrowserExtension_StoreUpload.zip`** từ trang Release.
2. Vào `chrome://extensions` (hoặc `edge://extensions`, `brave://extensions`).
3. Bật **Chế độ dành cho nhà phát triển (Developer mode)** → bấm **Tải tiện ích đã giải nén (Load unpacked)** → chọn thư mục `BrowserExtension`.

### Sử Dụng Qua Dòng Lệnh (CLI)

```powershell
NPTool_DownloadManager.exe --cli <url> [tệp_đầu_ra] [số_luồng=32]
```

> Nhấn `Ctrl+C` trong lúc tải bằng CLI để tạm dừng an toàn và lưu trạng thái `.hdm` cho lần tải tiếp.

---

## Yêu Cầu Hệ Thống

| Hạng mục | Thông số |
| :--- | :--- |
| **Hệ điều hành** | Windows 7 SP1, Windows 8.1, Windows 10, Windows 11 (64-bit và 32-bit) |
| **Thành phần nền** | .NET Framework 4.8 (có sẵn trên Windows 10/11; không cần VC++ / MinGW / FFmpeg) |
| **Dung lượng ổ đĩa** | ~60 MB sau giải nén (~18.4 MB bộ cài nén) |

---

## Kiểm Tra Chữ Ký Số, Windows SmartScreen & VirusTotal

Toàn bộ 7 tệp nhị phân phát hành (`NPTool_DownloadManager_Setup.exe`, `NPTool_DownloadManager.exe`, `NPToolCore64.dll`, `NPToolCore32.dll`, `NPToolEngine.dll`, `NPToolBrowser.dll`, `NPToolUI.dll`) được ký bằng **chứng chỉ nhà phát hành Authenticode SHA-256** (`CN=NguyenPhucTool`, mã vân tay SHA-1 `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`) kèm dấu thời gian tin cậy **DigiCert SHA256 RSA4096 Timestamp Responder (`RFC3161`)**.

### Lưu ý về cảnh báo Windows SmartScreen
Do **NPTool_DownloadManager** là phần mềm miễn phí độc lập dùng chứng chỉ nhà phát hành tự ký (chưa mua chứng chỉ EV/OV thương mại), Windows Defender SmartScreen có thể hiện bảng *"Windows protected your PC"* trong lần chạy đầu tiên, và lệnh `Get-AuthenticodeSignature` trên máy mới sẽ báo `UnknownError` ở gốc tin cậy trong khi vẫn giữ nguyên mã vân tay `Thumbprint` và dấu thời gian DigiCert để chống chỉnh sửa tệp.

Để xác minh toàn vẹn trước khi chạy:

1. **Đối chiếu mã SHA-256 & tra cứu VirusTotal** khớp với tệp `SHA256SUMS.txt` trong bản Release:

| Tệp phát hành | Mã SHA-256 | Tra cứu VirusTotal |
| :--- | :--- | :--- |
| `NPTool_DownloadManager_Setup.exe` | `954a486a22a87fb395fadc894a82c9997e3770850319d19e1471f2cf6cc06664` | [Xem trên VirusTotal](https://www.virustotal.com/gui/file/954a486a22a87fb395fadc894a82c9997e3770850319d19e1471f2cf6cc06664) |
| `NPTool_DownloadManager_v1.0.0_Portable.zip` | `5e667425e00c0531ba48bbe1699a94107e3a70c8f8cf26eee5011007566437a6` | [Xem trên VirusTotal](https://www.virustotal.com/gui/file/5e667425e00c0531ba48bbe1699a94107e3a70c8f8cf26eee5011007566437a6) |
| `BrowserExtension_StoreUpload.zip` | `6d5ad4a685f1ba3b964b68bf872686ab10aa563af970a1564a0f9324434cec43` | [Xem trên VirusTotal](https://www.virustotal.com/gui/file/6d5ad4a685f1ba3b964b68bf872686ab10aa563af970a1564a0f9324434cec43) |

2. **Kiểm tra SHA-256, mã vân tay chứng chỉ và dấu thời gian DigiCert bằng PowerShell:**

```powershell
Get-FileHash .\NPTool_DownloadManager_Setup.exe -Algorithm SHA256
Get-AuthenticodeSignature .\NPTool_DownloadManager_Setup.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

3. Sau khi đối chiếu đúng mã SHA-256, nếu gặp bảng SmartScreen, chọn **More info (Thông tin thêm) → Run anyway (Vẫn chạy)**.

Xem chi tiết tại [SECURITY.md](SECURITY.md) và điều khoản sử dụng tại [LICENSE](LICENSE).

---

## Hỗ Trợ & Cộng Đồng

- **Báo lỗi & Đề xuất tính năng:** [GitHub Issues](https://github.com/nguyenphucmechanical-design/NPTool-DownloadManager/issues)
- **Nhóm Zalo Cộng Đồng:** [Tham gia nhóm Nguyen Phuc Software](https://zalo.me/g/fnmq6fhri4dfoenzawhn)
- **Liên hệ trực tiếp tác giả (Zalo):** [zalo.me/84392977544](https://zalo.me/84392977544)
- **Email:** `NguyenPhucSoftwareIT@gmail.com`

---

<div align="center">
  <sub>Phát triển bởi <strong>Nguyen Phuc Software</strong> · Freeware · Kho phát hành chính thức</sub>
</div>
