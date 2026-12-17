# Download and SHA-256 verification

The v1.2.0 binary upload is pending completion of ChromaDB native third-party notices. When released, obtain both `ReLens-AI-v1.2.0-Portable-Windows-x64.zip` and `ReLens-AI-v1.2.0-Portable-Windows-x64.zip.sha256` from the [GitHub release](https://github.com/Asaadoff/ReLens-AI/releases/tag/v1.2.0). The checksum file will be generated from the exact final archive after all recipient notices are included.

On Windows, run:

```powershell
Get-FileHash -Algorithm SHA256 .\ReLens-AI-v1.2.0-Portable-Windows-x64.zip
```

Compare all 64 hexadecimal digits with the release checksum. If they differ, stop and download a fresh copy. A matching checksum detects a changed transfer; verify that you are using the publisher's actual release page as well.

Extract the **entire** ZIP and run `ReLens AI.exe` from the extracted `ReLens AI` folder. Do not run it inside the ZIP. Install the official [Microsoft VC++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) if missing. The unsigned application may trigger Windows or organization security checks; follow your device policy and do not disable protections.
