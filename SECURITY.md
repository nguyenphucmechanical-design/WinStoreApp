# Security & Integrity Policy

## Official Distribution Channels

Only download **WinStoreApp** binaries from the official GitHub Releases page of this repository (or the official product page):

- https://github.com/nguyenphucmechanical-design/WinStoreApp/releases
- https://www.nguyenphucsoftware.com/p/winstoreapp.html

## Authenticode Publisher Certificate & Windows SmartScreen

`WinStoreApp.exe` is compiled statically (`/MT`, `/GUARD:CF`, `/CETCOMPAT`, `/NXCOMPAT`) and signed with our self-signed **SHA-256 Authenticode** publisher certificate and a **DigiCert RFC3161** trusted timestamp:

- **Subject / Issuer:** `CN=NguyenPhucTool, E=NguyenPhucSoftwareIT@gmail.com`
- **SHA-1 Thumbprint:** `89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`
- **Validity:** `2026-09-04` to `2036-09-04`
- **Timestamp Authority:** `CN=DigiCert SHA256 RSA4096 Timestamp Responder 2026 1, O="DigiCert, Inc.", C=US`

Because this is a self-signed publisher certificate rather than a commercial EV/OV CA certificate:
1. Windows Defender SmartScreen may display *"Windows protected your PC"* on fresh machines until download reputation builds.
2. `Get-AuthenticodeSignature` on machines without the publisher root installed will report `Status: UnknownError`, while confirming the exact `Thumbprint` (`89C85DFE8D716BA5BF146B72FC1FF0B9B99BC8F5`) and DigiCert timestamp.

## Verifying Checksums & VirusTotal

Each release publishes `SHA256SUMS.txt`. Verify your download in PowerShell before clicking **More info → Run anyway**:

```powershell
# 1. Verify SHA-256 hash against SHA256SUMS.txt from the release page
Get-FileHash .\WinStoreApp.exe -Algorithm SHA256

# 2. Verify publisher Thumbprint & DigiCert RFC3161 timestamp
Get-AuthenticodeSignature .\WinStoreApp.exe | Select-Object Status, @{N='Thumbprint';E={$_.SignerCertificate.Thumbprint}}, @{N='TSA';E={$_.TimeStamperCertificate.Subject}}
```

Inspect release files by SHA-256 hash on VirusTotal:
- `WinStoreApp.exe`: https://www.virustotal.com/gui/file/91a0b4d9dcae772d028ca528e103fede5757ef32143851c318ff75819c3681a9
- `WinStoreApp_v1.0.0_Portable.zip`: https://www.virustotal.com/gui/file/35e9fbb274765b29ad8f157e799bd580e63a7af92adc89924ea4056c307c5fa9

## Reporting a Vulnerability or False Positive

If you discover a security issue, mismatched hash, or antivirus false positive, please contact the developer directly:

- **Email:** NguyenPhucSoftwareIT@gmail.com
- **Zalo:** https://zalo.me/84392977544

Please include the release version (`v1.0.0`), the SHA-256 hash of the file, Windows version/edition (e.g., Win 10 LTSC / Win 11 24H2), and steps to reproduce.
