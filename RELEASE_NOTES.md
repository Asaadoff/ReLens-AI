# ReLens AI v1.2.0

ReLens AI v1.2.0 is a portable Windows x64 application for local, passive review of HTTP responses supplied by an authorized tester. It compares responses, organizes deterministic evidence and related review hypotheses, and offers optional local AI interpretation with exact official-source passages. Human verification remains separate.

## Install

1. Download `ReLens-AI-v1.2.0-Portable-Windows-x64.zip` and its SHA-256 file from this release.
2. Verify the [checksum](DOWNLOAD_VERIFY.md), then extract the entire ZIP.
3. Run `ReLens AI.exe` in the extracted `ReLens AI` folder.
4. If the Microsoft VC++ x64 runtime is missing, install the [official redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

The app includes its Python runtime and frontend. No Python, Node.js, Git, Codex, account, paid API or cloud AI service is needed.

## Optional AI

Comparison works without Ollama. For AI and semantic retrieval, separately install Ollama and compatible `qwen3:8b` and `nomic-embed-text:latest` models. ReLens does not pull them automatically. A model digest mismatch is reported rather than silently rebuilding the bundled 45-document, 615-vector knowledge seed.

## Windows compatibility and limitations

The extracted candidate passed local startup, native-load, NumPy, AI/RAG and profile checks on one Windows 11 x64 build workstation. The earlier full application verification passed 136 backend and 49 frontend tests. These are separate historical runs; they do not establish clean-machine or Windows 10 compatibility. The executable is unsigned. Follow Windows and organization security policy if it is blocked. No controlled release performance claim is made.

The program binds to loopback and stores its user profile under `%LOCALAPPDATA%\ReLens AI`. Raw response persistence is off by default, but masking is not exhaustive. The app does not contact pentest targets. AI output, citations, ranking and grouped observations are review aids, not confirmed vulnerabilities.

See the [user guide](USER_GUIDE_EN.md), [privacy information](PRIVACY.md), [security model](SECURITY.md), [third-party notices](THIRD_PARTY_NOTICES.md) and [knowledge attribution](KNOWLEDGE_ATTRIBUTION.md). Keep the complete extracted folder and notices together.
