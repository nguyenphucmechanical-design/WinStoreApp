<div align="right">
  <a href="README.md">English</a> · <strong>Tiếng Việt</strong>
</div>

<div align="center">

<img src="assets/logo.png" alt="Logo WinStoreApp" width="112" height="112" />

<h1>WinStoreApp</h1>

<h3>Cài đặt, tải bộ cài offline và gỡ hàng loạt hơn 16.587 phần mềm Windows chính chủ chỉ với 1 chạm.</h3>

<p>
  Kho ứng dụng Windows <strong>thuần C++20 &amp; DirectX 11 độc lập 100%</strong> — đọc thẳng tệp chỉ mục chính thức
  <code>source2.msix</code> của Microsoft bằng <strong>SQLite 3.54.1</strong> nhúng, tích hợp
  <strong>4 chế độ động cơ WinGet / Chocolatey (334 gói dự phòng)</strong>, <strong>tự cài Winget 1-click cho Windows 10 LTSC</strong>,
  <strong>chế độ Chỉ tải file cài đặt (.exe/.msi)</strong>, <strong>trình gỡ cài đặt 4 nhánh Registry</strong> và <strong>16 ngôn ngữ tích hợp</strong>.<br/>
  <sub>Một tệp duy nhất 4.22 MB chạy ngay · 0 DLL ngoài · Không phụ thuộc web trung gian · Miễn phí 100%.</sub>
</p>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest">
    <img src="https://img.shields.io/github/v/release/nguyenphucmechanical-design/WinStoreApp?label=phi%C3%AAn%20b%E1%BA%A3n&color=0ea5e9&style=flat" alt="Phiên bản mới nhất" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/stargazers">
    <img src="https://img.shields.io/github/stars/nguyenphucmechanical-design/WinStoreApp?color=eab308&style=flat" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases">
    <img src="https://img.shields.io/github/downloads/nguyenphucmechanical-design/WinStoreApp/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=10b981&style=flat" alt="Tổng lượt tải" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20%26%20LTSC-0078D6?style=flat" alt="Windows 10/11 và LTSC" />
  <img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-16-8b5cf6?style=flat" alt="16 Ngôn ngữ" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Gi%E1%BA%A5y%20ph%C3%A9p-Freeware-0284c7?style=flat" alt="Giấy phép Freeware" />
  </a>
</p>

<br/>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest">
    <img src="assets/btn-download-vi.svg" alt="Tải WinStoreApp v1.0.0 Miễn Phí" width="296" />
  </a>
  &nbsp;&nbsp;
  <a href="README.md">
    <img src="assets/btn-en.svg" alt="Read in English" width="296" />
  </a>
</p>

<br/>

<img src="assets/demo-showcase.gif" alt="WinStoreApp — Trình diễn trực quan 6 màn hình thực tế" width="920" />

<sub><em>Xem nhanh 6 màn hình thực tế — Giao diện Dark Glass &amp; Aero Glass, 14 danh mục chọn lọc, kho 16.6K gói + ngăn lịch sử, gỡ cài đặt 4 nhánh Registry và tự cài Winget Win 10 LTSC.</em></sub>

</div>

---

## Điểm Nổi Bật

- **Kho 16.587+ Gói Chính Chủ Microsoft (Độc Lập 100%)** — Tải trực tiếp tệp `source2.msix` từ CDN Microsoft (`cdn.winget.microsoft.com`), giải nén bằng `miniz` và tìm kiếm tức thì bằng `SQLite 3.54.1` (FTS5) nhúng sẵn trong app. Không lo chết API hay trắng trang khi web trung gian sập.
- **Tự Cài Winget 1-Click Cho Windows 10 LTSC (Không Có Store)** — Tự động phát hiện máy thiếu `winget.exe` khi khởi động và tải đầy đủ `msixbundle`, `Dependencies.zip` (VCLibs + WindowsAppRuntime) cùng `License1.xml` chính chủ Microsoft bằng C++ WinHTTP.
- **Động Cơ Kép WinGet + Chocolatey (334 Gói Dự Phòng)** — Tích hợp 4 chế độ (`WinGet → Choco`, `Chỉ WinGet`, `Choco → WinGet`, `Chỉ Choco`). Khi gói trên Winget lỗi tải hoặc lệch mã băm, app tự chuyển sang Chocolatey cài tiếp mượt mà.
- **Cài Ngầm Hàng Loạt, Chỉ Tải Bộ Cài Offline & Xuất `.bat`** — Tích hợp sẵn **14 Bộ cài nhanh** (*Full Visual C++ AIO 2005–2022*, *Máy mới Cơ bản*, *Kỹ thuật viên PC*, *AI & LLM Cục bộ*, *Văn phòng & PDF*, *Lập trình*...) kèm công cụ **Tạo bộ mới** riêng cho cửa hàng/KTV. Bật chế độ **Chỉ tải** để lưu file `.exe`/`.msi` gốc về USB và xuất file `.bat` triển khai hàng loạt.
- **Trình Gỡ Cài Đặt Quét Trực Tiếp 4 Nhánh Registry** — Quét nhanh cả `HKLM`/`HKCU` (64-bit & 32-bit), hiển thị phiên bản, ngày cài, nhãn `MSI`/`64-bit`, dung lượng từng ứng dụng và tích chọn gỡ ngầm nhiều app một lúc.
- **Hệ Thống Icon 4 Tầng & 16 Ngôn Ngữ DirectWrite** — Nhúng sẵn **89** icon app PNG + **59** icon 3D Fluent & quốc kỳ ngay trong tệp `.exe`, kết hợp Disk Cache, trích xuất icon từ Registry (`ExtractIconExW`) và kho icon mở UniGetUI. Hiển thị chuẩn xác 16 ngôn ngữ (Việt, Anh, Trung, Nhật, Hàn, Nga, Châu Âu...) không bao giờ lỗi ký tự `?`.
- **Nhẹ 4.22 MB — Biên Dịch Tĩnh C++20 & DirectX 11** — Liên kết tĩnh `/MT`, đồ họa DirectX 11 (tự dự phòng `WARP` cho máy ảo/RDP/máy không có GPU) với `Dear ImGui 1.91.8`. Không cần `.NET`, không Electron, không DLL ngoài.

---

## Bảng Tính Năng Chi Tiết

| Hạng mục | Thông số & Khả năng thực tế |
| :--- | :--- |
| **Lõi kỹ thuật** | **C++20** (MSVC Release Static `/MT`), **DirectX 11** (tự dự phòng `WARP`), **Dear ImGui 1.91.8**, **DirectWrite** đa DPI v2 |
| **Kho ứng dụng** | **16.587+** gói chính chủ Microsoft qua **SQLite 3.54.1** (FTS5) + `miniz`; hỗ trợ chuyển `Tự động (Winstall + MS)` |
| **Chế độ thực thi** | **Cài ngầm** (`winget install --silent`), **Chỉ tải bộ cài** (`winget download` `.exe`/`.msi`), **+ Nhập ID** trực tiếp, **Xuất `.bat`** |
| **Động cơ dự phòng** | 4 chế độ **WinGet / Chocolatey** với **334** ánh xạ Chocolatey đã kiểm chứng + nút cài Chocolatey 1 chạm trong Cài đặt |
| **Windows 10 LTSC** | Tự phát hiện thiếu `winget.exe` + cài tự động 1-click đủ `msixbundle` + `Dependencies.zip` + `License1.xml` |
| **Bộ cài nhanh** | **14** combo có sẵn (VC++ AIO, Máy mới, KTV PC, AI/LLM, Văn phòng, Điều khiển từ xa...) + **Tạo bộ mới** (`custom_packs.json`) |
| **Trình gỡ cài đặt** | Quét trực tiếp **4 nhánh Registry** (`HKLM`/`HKCU` 64/32-bit), xem dung lượng, nhãn `MSI`/64-bit & gỡ ngầm hàng loạt |
| **Icon & Shortcut** | 4 tầng icon (**89** icon nhúng offline + Disk Cache + Registry Extractor + UniGetUI) + COM `IShellLinkW` tự tạo Shortcut Desktop |
| **Giao diện & Ngôn ngữ** | 2 chủ đề **Dark Glass** & **Aero Glass Sáng** (đồng bộ thanh tiêu đề Windows DWM) · **16 ngôn ngữ** tích hợp kèm quốc kỳ |
| **Đóng gói** | Một tệp Portable duy nhất **4.22 MB** (`WinStoreApp.exe`) · 0 DLL ngoài · Lưu cấu hình gọn trong `%LOCALAPPDATA%\WinStoreCPP` |

---

## Bộ Sưu Tập 8 Màn Hình Thực Tế

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-dark-glass.webp"><img src="assets/shot-dark-glass.webp" alt="Giao diện Dark Glass" width="100%" /></a>
      <br/><sub><strong>Khám phá (Dark Glass)</strong> — Ứng dụng thiết yếu, trạng thái Winget &amp; nhãn Đã cài</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-aero-light.webp"><img src="assets/shot-aero-light.webp" alt="Giao diện Aero Glass Sáng" width="100%" /></a>
      <br/><sub><strong>Khám phá (Aero Glass Sáng)</strong> — Thẻ kính mờ sáng sắc nét &amp; nút Ẩn app đã cài</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-ai-category.webp"><img src="assets/shot-ai-category.webp" alt="Danh mục AI và Trợ lý" width="100%" /></a>
      <br/><sub><strong>14 Danh mục chọn lọc</strong> — Nhóm AI &amp; Trợ lý (333 gói chính chủ) có bộ lọc app phổ biến</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-allapps-history.webp"><img src="assets/shot-allapps-history.webp" alt="Kho Tất cả phần mềm và Ngăn trượt Lịch sử" width="100%" /></a>
      <br/><sub><strong>Kho 16.6K gói &amp; Ngăn trượt Hàng đợi</strong> — Tiến trình cài/tải, xuất `.bat` và lịch sử</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-uninstaller.webp"><img src="assets/shot-uninstaller.webp" alt="Trình Gỡ cài đặt 4 nhánh Registry" width="100%" /></a>
      <br/><sub><strong>Trình Gỡ cài đặt 4 nhánh Registry</strong> — Dung lượng, nhãn MSI/64-bit &amp; gỡ hàng loạt</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-settings.webp"><img src="assets/shot-settings.webp" alt="Trung tâm Cài đặt" width="100%" /></a>
      <br/><sub><strong>Trung tâm Cài đặt</strong> — 4 chế độ WinGet/Choco, tự tạo Shortcut Desktop &amp; thư mục lưu offline</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-lang16.webp"><img src="assets/shot-lang16.webp" alt="16 Ngôn ngữ tích hợp và lưới 4 cột" width="100%" /></a>
      <br/><sub><strong>16 Ngôn ngữ tích hợp</strong> — Font DirectWrite (Việt/CJK/Hàn/Nga) &amp; lưới 4 cột đa DPI</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-winget-ltsc.webp"><img src="assets/shot-winget-ltsc.webp" alt="Hộp thoại Tự cài Winget cho Windows 10 LTSC" width="100%" /></a>
      <br/><sub><strong>Tự cài Winget Win 10 LTSC</strong> — Tải thẳng <code>msixbundle</code> + Dependencies + <code>License1.xml</code></sub>
    </td>
  </tr>
</table>

---

## Hướng Dẫn Sử Dụng Nhanh

### Cách 1 — Chạy Trực Tiếp Không Cần Cài Đặt (Khuyên dùng)
1. Tải **`WinStoreApp.exe`** (`4.22 MiB`) hoặc **`WinStoreApp_v1.0.0_Portable.zip`** (`2.53 MiB`) tại trang [Phát hành mới nhất (Releases)](https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest).
2. Nhấn đúp mở `WinStoreApp.exe` là dùng ngay.
3. Trên **Windows 10 LTSC** (hoặc máy chưa có `winget.exe`), bấm **Có, cài Winget ngay** ở hộp thoại khởi động để app tự động tải và cài Winget chính chủ Microsoft.

### Tải Bộ Cài Offline Chép USB Cho Kỹ Thuật Viên
1. Trên thanh công cụ trên cùng, chuyển từ **Cài đặt** sang **Chỉ tải** (hoặc bấm nút mũi tên tải màu xanh trên từng thẻ phần mềm).
2. Các tệp cài đặt gốc `.exe` / `.msi` sẽ được tải thẳng về `Downloads\WinStoreApps` (đổi đường dẫn dễ dàng trong mục **Cài đặt**).
3. Mở ngăn **Hàng đợi** và bấm **Xuất `.bat`** nếu cần tạo script cài hàng loạt cho nhiều máy.

---

## Yêu Cầu Hệ Thống

| Hạng mục | Thông số |
| :--- | :--- |
| **Hệ điều hành** | Windows 10 mọi phiên bản (bao gồm **Windows 10 LTSC**) & Windows 11 (21H2 – 24H2+, 64-bit) |
| **Thành phần nền** | Không yêu cầu cài thêm runtime — biên dịch tĩnh C++20 (`/MT`), DirectX 11 tự dự phòng **WARP** |
| **Dung lượng ổ đĩa** | `4.22 MiB` tệp chạy; cấu hình, chỉ mục SQLite & cache icon lưu gọn tại `%LOCALAPPDATA%\WinStoreCPP` |

---

## Kiểm Tra Chữ Ký Số, Windows SmartScreen & VirusTotal

`WinStoreApp.exe` được bật cờ bảo mật phần cứng (`/GUARD:CF`, `/CETCOMPAT`, `/NXCOMPAT`), ký bằng **chứng chỉ nhà phát hành Authenticode SHA-256** (`CN=NguyenPhucTool`, mã vân tay SHA-1 `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`) kèm dấu thời gian tin cậy **DigiCert SHA256 RSA4096 Timestamp Responder (`RFC3161`)**.

### Lưu ý về cảnh báo Windows SmartScreen
Do **WinStoreApp** là phần mềm miễn phí độc lập dùng chứng chỉ nhà phát hành tự ký (chưa mua chứng chỉ EV/OV thương mại), Windows Defender SmartScreen có thể hiện bảng *"Windows protected your PC"* trong lần chạy đầu tiên, và lệnh `Get-AuthenticodeSignature` trên máy mới sẽ báo `UnknownError` ở gốc tin cậy trong khi vẫn giữ nguyên mã vân tay `Thumbprint` và dấu thời gian DigiCert.

Để xác minh toàn vẹn trước khi chạy:

1. **Đối chiếu mã SHA-256 & tra cứu VirusTotal** khớp với `SHA256SUMS.txt` đính kèm trong bản Release:

| Tệp phát hành | Mã SHA-256 | Tra cứu VirusTotal |
| :--- | :--- | :--- |
| `WinStoreApp.exe` | `91a0b4d9dcae772d028ca528e103fede5757ef32143851c318ff75819c3681a9` | [Xem trên VirusTotal](https://www.virustotal.com/gui/file/91a0b4d9dcae772d028ca528e103fede5757ef32143851c318ff75819c3681a9) |
| `WinStoreApp_v1.0.0_Portable.zip` | `35e9fbb274765b29ad8f157e799bd580e63a7af92adc89924ea4056c307c5fa9` | [Xem trên VirusTotal](https://www.virustotal.com/gui/file/35e9fbb274765b29ad8f157e799bd580e63a7af92adc89924ea4056c307c5fa9) |

2. **Kiểm tra SHA-256, mã vân tay chứng chỉ và dấu thời gian DigiCert bằng PowerShell:**

```powershell
Get-FileHash .\WinStoreApp.exe -Algorithm SHA256
Get-AuthenticodeSignature .\WinStoreApp.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

3. Sau khi đối chiếu khớp SHA-256, nếu gặp bảng SmartScreen, chọn **More info (Thông tin thêm) → Run anyway (Vẫn chạy)**.

Xem chi tiết tại [SECURITY.md](SECURITY.md) và điều khoản sử dụng tại [LICENSE](LICENSE).

---

## Hỗ Trợ & Cộng Đồng

- **Trang giới thiệu chính thức:** [NguyenPhucSoftware.com — WinStoreApp](https://www.nguyenphucsoftware.com/p/winstoreapp.html)
- **Báo lỗi & Đề xuất tính năng:** [GitHub Issues](https://github.com/nguyenphucmechanical-design/WinStoreApp/issues)
- **Nhóm Zalo Cộng Đồng:** [Tham gia nhóm Nguyen Phuc Software](https://zalo.me/g/fnmq6fhri4dfoenzawhn)
- **Liên hệ trực tiếp tác giả (Zalo):** [zalo.me/84392977544](https://zalo.me/84392977544)
- **Email:** `NguyenPhucSoftwareIT@gmail.com`

---

<div align="center">
  <sub>Phát triển bởi <strong>Nguyen Phuc Software</strong> · Freeware · Kho phát hành chính thức</sub>
</div>
