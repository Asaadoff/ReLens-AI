<div align="center">

# ReLens AI

### Beyond the Diff. Understand the Risk.

**A local-first, AI-assisted HTTP response analysis workstation for security professionals.**

![Version](https://img.shields.io/badge/Version-1.2.0-2563EB?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-2563EB?style=flat-square)
![AI](https://img.shields.io/badge/AI-Local_Inference-16A34A?style=flat-square)
![License](https://img.shields.io/badge/License-Freeware-64748B?style=flat-square)

[![Download ReLens AI](https://img.shields.io/badge/Download-ReLens_AI_v1.2.0-2563EB?style=for-the-badge&logo=windows)](https://github.com/Asaadoff/ReLens-AI/releases/download/v1.2.0/ReLens-AI-v1.2.0-Portable-Windows-x64.zip)

[Release Notes](RELEASE_NOTES.md) · [Documentation](USER_GUIDE_EN.md) · [Privacy](PRIVACY.md)

</div>

---

## Security analysis deserves more than a diff.

Traditional comparison tools show **what changed**.

ReLens AI helps security professionals understand **why those changes may matter**.

Built to support authorized manual security assessments, ReLens AI combines deterministic HTTP response comparison, structured evidence, local artificial intelligence, and official security knowledge into a unified analysis workspace.

No cloud AI dependency. No subscription. No automated target requests.

Just your evidence, your machine, and your analysis.

## At a Glance

| Metric | Value |
|---|---:|
| Official knowledge source groups | 8 |
| Security knowledge documents | 45 |
| Knowledge embeddings | 615 |
| Passed tests in the last full regression suite | 185 |
| Supported interface languages | 3 |
| Portable download size | ~80 MB |
| Required paid APIs | 0 |

## Inside ReLens AI

![ReLens AI Workspace](screenshots/synthetic-overview.jpg)

*Application overview using synthetic data.*

### Evidence-first comparison

Analyze differences across HTTP headers, cookies, response bodies, status codes, and security context.

Deterministic evidence remains separate from AI-generated interpretations, allowing analysts to inspect the underlying observations independently.

### Local intelligence

Powered by Qwen3 8B through Ollama, ReLens AI provides optional AI-assisted interpretation without sending analysis data to a cloud AI service.

The analyst remains in control of the final security judgment.

### Grounded knowledge

A built-in Retrieval-Augmented Generation system connects analysis with pinned official security resources from OWASP and MITRE.

Source references, exact quotations, citation validation, and unsupported interpretations remain visible throughout the review process.

### Privacy by design

Analysis history and settings stay on your computer. Raw response persistence is disabled by default.

ReLens AI does not include telemetry, analytics, or automated requests to assessed systems.

### Professional workflow

A dedicated workspace brings comparison, evidence review, AI interpretation, knowledge exploration, history, and reporting together.

Available in English, Azerbaijani, and Russian.

## Evidence in Action

![HTTP Response Analysis](screenshots/synthetic-hsts-evidence.jpg)

*Deterministic evidence generated from a synthetic HTTP response comparison.*

ReLens AI distinguishes between:

- Observed differences
- Related security indicators
- AI-generated interpretations
- Verified source references
- Human verification

An observation is not automatically a confirmed vulnerability.

## Architecture

```mermaid
flowchart TD
    A[User-provided HTTP Responses] --> B[Deterministic Comparison]
    B --> C[Structured Evidence]
    C --> D[Local Analysis Workspace]
    C --> E[Optional Local AI]
    F[OWASP and MITRE Knowledge] --> G[Local RAG Engine]
    G --> E
    E --> H[Source and Citation Validation]
    H --> D
    D --> I[Human Review]
```

All core processing takes place locally.

## Technology Stack

| Layer | Technology |
|---|---|
| Application backend | Python · FastAPI |
| User interface | React · TypeScript |
| Local inference | Ollama · Qwen3 8B |
| Embedding model | Nomic Embed Text |
| Retrieval engine | ChromaDB |
| Local persistence | SQLite |
| Distribution | PyInstaller · Windows Portable |
| Knowledge sources | OWASP · MITRE CWE |

## Get Started

### 01 — Download

Download the latest portable Windows release.

[**Download ReLens AI v1.2.0**](https://github.com/Asaadoff/ReLens-AI/releases/download/v1.2.0/ReLens-AI-v1.2.0-Portable-Windows-x64.zip)

### 02 — Extract

Verify the archive using its published SHA-256 checksum and extract the complete folder.

### 03 — Launch

Open `ReLens AI.exe`.

The application starts its local service and opens the analysis workspace in your browser.

Install the official [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) if it is missing.

No separate Python, Node.js, Git, or development environment is required.

## Enable Local AI

ReLens AI's deterministic comparison engine works without AI.

For optional AI interpretation and semantic knowledge retrieval, install [Ollama](https://ollama.com/download/windows) and the compatible local models:

```bash
ollama pull qwen3:8b
ollama pull nomic-embed-text:latest
```

Model downloads are separate from the portable application. ReLens AI checks compatibility and does not silently download models or rebuild its knowledge index.

See the [user guide](USER_GUIDE_EN.md) for detailed setup instructions.

## Security & Transparency

ReLens AI is designed to assist security professionals, not replace their judgment.

- Loopback-only application server
- Local AI inference
- No telemetry or analytics
- Raw response persistence disabled by default
- Evidence and citation validation
- Human verification of security conclusions

**Responsible use:** Analyze only data from systems you are authorized to assess.

**Compatibility:** The application has been tested on the developer's Windows 11 x64 workstation. Windows 10 and independent clean-machine compatibility remain unverified. The executable is unsigned; follow your device's security policies.

## Documentation

| Resource | Description |
|---|---|
| [English User Guide](USER_GUIDE_EN.md) | Installation, configuration and usage |
| [Azərbaycan dilində təlimat](USER_GUIDE_AZ.md) | Quraşdırma və istifadə |
| [Download Verification](DOWNLOAD_VERIFY.md) | SHA-256 integrity verification |
| [Privacy Policy](PRIVACY.md) | Local data handling |
| [Security](SECURITY.md) | Security and responsible use |
| [Release Notes](RELEASE_NOTES.md) | Version information |
| [Third-Party Notices](THIRD_PARTY_NOTICES.md) | Dependency licenses |
| [Knowledge Attribution](KNOWLEDGE_ATTRIBUTION.md) | Official knowledge sources |

## License

ReLens AI is distributed as free-to-use, closed-source software under its [application terms](LICENSE.md).

Third-party components and knowledge materials retain their respective licenses.

## Author

**Umid Asadov**

Cybersecurity · Software Development · Artificial Intelligence

[GitHub](https://github.com/Asaadoff) · [LinkedIn](https://www.linkedin.com/in/umid-asadov/)

---

<div align="center">

**ReLens AI**

Evidence first. Intelligence second. Human judgment always.

Copyright © 2026 Umid Asadov.

</div>
