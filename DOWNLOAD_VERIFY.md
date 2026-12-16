# Download and SHA-256 verification

**No public download is available yet.** The private P4 candidate is named `ReLens-AI-v1.2.0-Portable-Windows-x64.zip`. A future publisher-approved release must provide the ZIP and its `.sha256` file from an authenticated channel, and must update this page if either byte changes. A checksum helps detect transfer errors or unexpected changes; it does not by itself authenticate a compromised publisher account.

Private P4 candidate SHA-256, for internal review only:

```text
d4bbf9b8c50f0a0fad19766711c1e15da22e9a6376ff95ddfb31e4afc3e12b45  ReLens-AI-v1.2.0-Portable-Windows-x64.zip
```

On Windows, after obtaining the publisher-approved archive, run:

```powershell
Get-FileHash -Algorithm SHA256 .\ReLens-AI-v1.2.0-Portable-Windows-x64.zip
```

Compare all 64 hexadecimal digits with the checksum published through the trusted release channel. If they differ, stop and obtain a fresh copy. Extract the **entire** ZIP, then launch `ReLens AI.exe` from the extracted `ReLens AI` folder. Do not run it inside the archive. Follow Windows and organizational security policy if an unsigned-app warning or block appears; do not disable protections.
