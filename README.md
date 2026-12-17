# ReLens AI

**Beyond the Diff. Understand the Risk.**

ReLens AI is a free-to-use, closed-source Windows application for comparing HTTP responses supplied by an authorized manual tester. It records deterministic differences, groups related observations for review, and can optionally use local AI with exact passages from a bundled official-source knowledge index. Observations and model interpretations require human verification.

> **Release status:** v1.2.0 publication is being prepared. The download will become available after the ChromaDB native third-party notice record is completed and the final archive is verified.

[**Download ReLens AI for Windows x64**](https://github.com/Asaadoff/ReLens-AI/releases/tag/v1.2.0)

## Screenshots

The comparison below uses the application's built-in synthetic HSTS example. The overview shows only that synthetic session and the bundled local knowledge index.

![Synthetic HSTS response comparison](screenshots/synthetic-hsts-evidence.jpg)

![Overview with one synthetic comparison](screenshots/synthetic-overview.jpg)

## Features

- Compare pasted or imported response text without sending requests to the tested site.
- Inspect header, body, cookie and security-context differences, with normalization controls.
- Review deterministic evidence, conditional groups, AI interpretation, source support and human verification separately.
- Use optional local Ollama analysis and retrieval from 45 pinned OWASP and MITRE documents. Exact passages, provenance, rejected citations and missing support remain visible.
- Keep history and settings in a local profile. Raw response persistence is off by default.

## Architecture and stack

The portable executable starts a loopback-only server and serves its bundled browser interface. Comparison and grouping run locally. Optional AI uses installed Ollama models on the same computer. A bundled knowledge seed provides 615 existing embeddings; ReLens does not download sources or models on launch. It has no cloud AI API, telemetry or analytics.

The application packages Python 3.14, FastAPI, React, ChromaDB and local-model integration with PyInstaller. The program folder and writable `%LOCALAPPDATA%\ReLens AI` profile are separate.

## Requirements and installation

- Windows x64 and a modern browser. The candidate was tested on Windows 11 x64 on the build workstation. Windows 10 and independent clean-machine compatibility are unverified.
- The official [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) is required. Install it from Microsoft if missing.
- Download the ZIP and checksum from the [v1.2.0 release](https://github.com/Asaadoff/ReLens-AI/releases/tag/v1.2.0). Verify the [SHA-256](DOWNLOAD_VERIFY.md), extract the **complete** folder, then run `ReLens AI.exe` inside it. Do not launch from inside the ZIP.
- No Python, Node.js, Git, Codex, subscription or paid API is required. The executable is unsigned; follow your device's security policy if Windows displays a warning.

## Optional local AI and RAG

Deterministic comparison works without Ollama. For AI analysis and semantic retrieval, install [Ollama for Windows](https://ollama.com/download/windows) and deliberately install compatible `qwen3:8b` and `nomic-embed-text:latest` models. ReLens never pulls them automatically. Model files are large and are not in the ZIP. If a tag points to an incompatible digest, ReLens reports the mismatch instead of rebuilding the knowledge index. See the [user guide](USER_GUIDE_EN.md) for setup and offline behavior.

## Documentation

- [English user guide](USER_GUIDE_EN.md) and [Azerbaijani guide](USER_GUIDE_AZ.md)
- [Download and checksum verification](DOWNLOAD_VERIFY.md)
- [Privacy](PRIVACY.md) and [security and responsible use](SECURITY.md)
- [Release notes](RELEASE_NOTES.md) and [Windows acceptance checklist](INDEPENDENT_WINDOWS_ACCEPTANCE.md)
- [Application terms](LICENSE.md), [third-party notices](THIRD_PARTY_NOTICES.md) and [knowledge attribution](KNOWLEDGE_ATTRIBUTION.md)

ReLens AI is authored by **Umid Asadov**. Third-party components and knowledge sources retain their own licenses. The proprietary application source and development history are not part of this repository.


