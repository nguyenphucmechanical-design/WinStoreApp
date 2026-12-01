<div align="right">
  <strong>English</strong> · <a href="README.vi.md">Tiếng Việt</a>
</div>

<div align="center">

<img src="assets/logo.png" alt="WinStoreApp Logo" width="112" height="112" />

<h1>WinStoreApp</h1>

<h3>Install, batch-download, and uninstall 16,587+ official Windows apps in one click.</h3>

<p>
  A <strong>100% independent, native C++20 &amp; DirectX 11</strong> Windows AppStore — reads Microsoft's official
  <code>source2.msix</code> Winget index locally via embedded <strong>SQLite 3.54.1</strong>, supports
  <strong>4 WinGet / Chocolatey engine modes (334 fallback packages)</strong>, <strong>1-click Winget installer for Windows 10 LTSC</strong>,
  <strong>offline installer downloads</strong>, a <strong>4-hive Registry batch uninstaller</strong>, and <strong>16 built-in languages</strong>.<br/>
  <sub>Single 4.22 MB portable executable · Zero external DLLs · Zero web API dependency · 100% freeware.</sub>
</p>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest">
    <img src="https://img.shields.io/github/v/release/nguyenphucmechanical-design/WinStoreApp?label=release&color=0ea5e9&style=flat" alt="Latest Release" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/stargazers">
    <img src="https://img.shields.io/github/stars/nguyenphucmechanical-design/WinStoreApp?color=eab308&style=flat" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases">
    <img src="https://img.shields.io/github/downloads/nguyenphucmechanical-design/WinStoreApp/total?label=downloads&color=10b981&style=flat" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20%26%20LTSC-0078D6?style=flat" alt="Windows 10/11 and LTSC" />
  <img src="https://img.shields.io/badge/Languages-16-8b5cf6?style=flat" alt="16 Languages" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Freeware-0284c7?style=flat" alt="Freeware License" />
  </a>
</p>

<br/>

<p>
  <a href="https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest">
    <img src="assets/btn-download.svg" alt="Download WinStoreApp v1.0.0" width="296" />
  </a>
  &nbsp;&nbsp;
  <a href="README.vi.md">
    <img src="assets/btn-vi.svg" alt="Đọc bản Tiếng Việt" width="296" />
  </a>
</p>

<br/>

<img src="assets/demo-showcase.gif" alt="WinStoreApp — Interactive UI Showcase across 6 real screens" width="920" />

<sub><em>Interactive Showcase — Dark Glass &amp; Aero Glass themes, 14 curated categories, 16.6K catalog + queue/history, 4-hive uninstaller, and 1-click Win 10 LTSC Winget installer.</em></sub>

</div>

---

## Why WinStoreApp?

- **100% Independent Microsoft Official Catalog (`16,587+` Packages)** — Downloads and parses Microsoft's official `cdn.winget.microsoft.com/cache/source2.msix` directly using embedded `miniz` + `SQLite 3.54.1` (FTS5). Never breaks when third-party web wrappers go down.
- **Built-in 1-Click Winget Installer for Windows 10 LTSC** — Automatically detects missing `winget.exe` on startup (such as Windows 10 LTSC without Microsoft Store) and installs the official `microsoft/winget-cli` bundle (`msixbundle` + `Dependencies.zip` + `License1.xml`) natively over WinHTTP.
- **Dual Engine: WinGet + Chocolatey Fallback (`334` Mapped Packages)** — Choose among 4 engine modes (`WinGet → Choco`, `WinGet Only`, `Choco → WinGet`, `Choco Only`). If a Winget package fails hash or download checks, WinStoreApp seamlessly falls back to Chocolatey.
- **Silent Batch Install, Offline Installer Download & `.bat` Export** — Install 14 curated Starter Packs (Visual C++ AIO 2005–2022, New PC Essentials, PC Tech Toolkit, AI & Local LLMs, Dev & SDKs) or build your own custom packs. Flip to **Download-Only** (`winget download`) to save raw `.exe`/`.msi` installers to USB and export a `.bat` deployment script.
- **Native 4-Hive Registry Batch Uninstaller** — Scans all 4 Windows Registry uninstall hives (`HKLM`/`HKCU` × `64-bit`/`32-bit`) natively, displaying versions, install dates, `MSI`/`64-bit` badges, disk footprint, and one-click silent batch removal.
- **4-Layer Independent Icon System & 16 Built-in Languages** — Packs **89** offline PNG app icons + **59** 3D Fluent UI icons & flags inside the EXE (`RCDATA`), backed by local disk cache, native Registry icon extraction (`ExtractIconExW`), and UniGetUI's open GitHub icon map. Renders 16 languages (Vietnamese, English, CJK, Korean, Russian, Ukrainian, European languages) cleanly via **DirectWrite** with zero `?` glyphs.
- **Tiny 4.22 MB Standalone C++20 Executable** — Statically linked (`/MT`) with **DirectX 11** (`WARP` software fallback for VM/headless/RDP) and **Dear ImGui 1.91.8**. Zero `.NET`, zero Electron, zero external DLLs.

---

## Feature Matrix

| Category | Capabilities |
| :--- | :--- |
| **Core Engine** | Native **C++20** (MSVC static `/MT`), **DirectX 11** (+ WARP fallback), **Dear ImGui 1.91.8**, **DirectWrite** Per-Monitor DPI v2 |
| **App Catalog** | **16,587+** official Microsoft Winget packages via embedded **SQLite 3.54.1** (FTS5) + `miniz`; optional `Auto (Winstall + MS)` mode |
| **Execution Modes** | **Silent Install** (`winget install --silent`), **Download-Only** (`winget download` `.exe`/`.msi`), **Manual Winget ID** input, **Export `.bat`** |
| **Fallback Engine** | 4 **WinGet / Chocolatey** modes with **334** verified Chocolatey mappings + 1-click Chocolatey installation inside Settings |
| **Windows 10 LTSC** | Automatic missing-`winget.exe` detection + 1-click official installer (`msixbundle` + `Dependencies.zip` + `License1.xml`) |
| **Starter Packs** | **14** built-in Starter Packs (VC++ AIO, Essentials, PC Tech, AI/LLM, Office, Remote, Dev...) + **Custom Pack Creator** (`custom_packs.json`) |
| **Batch Uninstaller** | Native **4-hive Registry scanner** (`HKLM`/`HKCU` 64/32-bit) showing sizes, `MSI`/arch tags, search filter & multi-select silent uninstall |
| **Icons & Shortcuts** | 4-layer icon stack (**89** embedded PNGs + disk cache + Registry extractor + UniGetUI DB) + COM `IShellLinkW` Auto Desktop Shortcut |
| **Themes & i18n** | **Dark Glass** & **Aero Glass Light** (synced with Windows DWM titlebar) · **16 built-in languages** with crisp flags |
| **Packaging** | Single **4.22 MB** standalone portable `WinStoreApp.exe` · Zero DLLs · Settings stored in `%LOCALAPPDATA%\WinStoreCPP` |

---

## Visual Tour (8 Real Screenshots)

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-dark-glass.webp"><img src="assets/shot-dark-glass.webp" alt="Dark Glass Theme" width="100%" /></a>
      <br/><sub><strong>Explore (Dark Glass)</strong> — Essential apps, live Winget status &amp; installed badges</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-aero-light.webp"><img src="assets/shot-aero-light.webp" alt="Aero Glass Light Theme" width="100%" /></a>
      <br/><sub><strong>Explore (Aero Glass Light)</strong> — Translucent light cards &amp; hide-installed filter</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-ai-category.webp"><img src="assets/shot-ai-category.webp" alt="14 Curated Categories — AI & Assistants" width="100%" /></a>
      <br/><sub><strong>14 Curated Categories</strong> — AI &amp; Assistants (333 official packages) with popularity filter</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-allapps-history.webp"><img src="assets/shot-allapps-history.webp" alt="All Apps Catalog & Slide-Over Queue/History" width="100%" /></a>
      <br/><sub><strong>All Apps (16.6K) &amp; Slide-Over Drawer</strong> — Queue, live progress, `.bat` export &amp; history</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-uninstaller.webp"><img src="assets/shot-uninstaller.webp" alt="4-Hive Registry Batch Uninstaller" width="100%" /></a>
      <br/><sub><strong>Native Batch Uninstaller</strong> — 4-hive Registry scan with disk size &amp; MSI/64-bit tags</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-settings.webp"><img src="assets/shot-settings.webp" alt="Settings Center" width="100%" /></a>
      <br/><sub><strong>Settings Center</strong> — 4 WinGet/Choco modes, Auto Desktop Shortcut &amp; offline save path</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/shot-lang16.webp"><img src="assets/shot-lang16.webp" alt="16 Languages & 4-Column Multi-DPI Grid" width="100%" /></a>
      <br/><sub><strong>16 Built-in Languages</strong> — DirectWrite TrueType (VN/CJK/KR/RU/EU) &amp; multi-DPI grid</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/shot-winget-ltsc.webp"><img src="assets/shot-winget-ltsc.webp" alt="1-Click Auto Winget Installer for Windows 10 LTSC" width="100%" /></a>
      <br/><sub><strong>Win 10 LTSC Auto Winget Installer</strong> — Official <code>msixbundle</code> + Dependencies + <code>License1.xml</code></sub>
    </td>
  </tr>
</table>

---

## Quick Start

### Option 1 — Direct Standalone Run (Recommended)
1. Download **`WinStoreApp.exe`** (`4.22 MiB`) or **`WinStoreApp_v1.0.0_Portable.zip`** (`2.53 MiB`) from the [Latest Release](https://github.com/nguyenphucmechanical-design/WinStoreApp/releases/latest).
2. Double-click `WinStoreApp.exe` — no installation required.
3. On **Windows 10 LTSC** (or systems without `winget.exe`), click **Install Winget now** on the startup prompt to install Microsoft's official Winget bundle automatically.

### Saving Offline Installers to USB
1. Switch the top toolbar mode from **Install** to **Download Only** (or click the blue download arrow on any app card).
2. Raw official `.exe` / `.msi` installers are saved to `Downloads\WinStoreApps` (customizable in **Settings**).
3. Use **Export `.bat`** inside the Queue drawer to generate a reusable batch deployment script for multiple PCs.

---

## System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10 (all editions, including **Windows 10 LTSC**) & Windows 11 (21H2 – 24H2+, 64-bit) |
| **Runtime & GPU** | None required — statically linked C++20 (`/MT`), DirectX 11 with automatic **WARP** software rendering fallback |
| **Disk Space** | `4.22 MiB` executable; local index/icon cache stored cleanly in `%LOCALAPPDATA%\WinStoreCPP` |

---

## Security, SmartScreen & Integrity Verification

`WinStoreApp.exe` is compiled with Windows binary hardening flags (`/GUARD:CF`, `/CETCOMPAT`, `/NXCOMPAT`), signed with our **SHA-256 Authenticode publisher certificate** (`CN=NguyenPhucTool`, SHA-1 Thumbprint `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`), and timestamped by **DigiCert SHA256 RSA4096 Timestamp Responder (`RFC3161`)**.

### Windows SmartScreen Note
Because **WinStoreApp** is independent freeware signed with a self-signed publisher certificate (rather than a paid EV/OV commercial CA), Windows Defender SmartScreen may display *"Windows protected your PC"* on first run, and `Get-AuthenticodeSignature` will report `UnknownError` for the untrusted root while preserving the verified Thumbprint and DigiCert timestamp.

To verify your download before running:

1. **Check SHA-256 & VirusTotal** against `SHA256SUMS.txt` attached to the release:

| Release File | SHA-256 | VirusTotal Lookup |
| :--- | :--- | :--- |
| `WinStoreApp.exe` | `91a0b4d9dcae772d028ca528e103fede5757ef32143851c318ff75819c3681a9` | [Check on VirusTotal](https://www.virustotal.com/gui/file/91a0b4d9dcae772d028ca528e103fede5757ef32143851c318ff75819c3681a9) |
| `WinStoreApp_v1.0.0_Portable.zip` | `35e9fbb274765b29ad8f157e799bd580e63a7af92adc89924ea4056c307c5fa9` | [Check on VirusTotal](https://www.virustotal.com/gui/file/35e9fbb274765b29ad8f157e799bd580e63a7af92adc89924ea4056c307c5fa9) |

2. **Verify hash, publisher thumbprint & DigiCert timestamp in PowerShell:**

```powershell
Get-FileHash .\WinStoreApp.exe -Algorithm SHA256
Get-AuthenticodeSignature .\WinStoreApp.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

3. If SmartScreen prompts, click **More info → Run anyway** once the SHA-256 hash matches.

See [SECURITY.md](SECURITY.md) for full details and [LICENSE](LICENSE) for freeware distribution terms.

---

## Community & Support

- **Official Webpage:** [NguyenPhucSoftware.com — WinStoreApp](https://www.nguyenphucsoftware.com/p/winstoreapp.html)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/nguyenphucmechanical-design/WinStoreApp/issues)
- **Zalo Community Group:** [Join Nguyen Phuc Software Group](https://zalo.me/g/fnmq6fhri4dfoenzawhn)
- **Direct Developer Contact (Zalo):** [zalo.me/84392977544](https://zalo.me/84392977544)
- **Email:** `NguyenPhucSoftwareIT@gmail.com`

---

<div align="center">
  <sub>Built with care by <strong>Nguyen Phuc Software</strong> · Freeware · Official Release Repository</sub>
</div>
