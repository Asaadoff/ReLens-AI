# Download and SHA-256 verification

**No public download is available yet.** The current private P5B candidate is named `ReLens-AI-v1.2.0-Portable-Windows-x64-P5B-private.zip`. A future publisher-approved release must provide the ZIP and its `.sha256` file from an authenticated channel, and must update this page if either byte changes. A checksum helps detect transfer errors or unexpected changes; it does not by itself authenticate a compromised publisher account.

Private P5B candidate SHA-256, for internal review only:

```text
b4c69e1dfb25ca1789046aa0ab3ab978a362ca4a1d0ba292febd0c5c835ba883  ReLens-AI-v1.2.0-Portable-Windows-x64-P5B-private.zip
```

On Windows, after obtaining the publisher-approved archive, run:

```powershell
Get-FileHash -Algorithm SHA256 .\ReLens-AI-v1.2.0-Portable-Windows-x64-P5B-private.zip
```

Compare all 64 hexadecimal digits with the checksum published through the trusted release channel. If they differ, stop and obtain a fresh copy. Confirm the official [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe) is installed. Extract the **entire** ZIP, then launch `ReLens AI.exe` from the extracted `ReLens AI` folder. Do not run it inside the archive. Follow Windows and organizational security policy if an unsigned-app warning or block appears; do not disable protections.
