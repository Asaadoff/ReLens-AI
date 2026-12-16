# ReLens AI 1.2.0 — Windows portable distribution (publication pending)

ReLens AI is a local tool for comparing HTTP responses supplied by an authorized tester. It presents deterministic differences and optional local AI interpretation with inspectable citations. It does not contact the tested site. An observation or AI suggestion is not proof of a vulnerability.

**This repository is a private distribution draft. No public download or license grant is available yet.** The proprietary development repository is separate and is not included here. The publisher is Umid Asadov. Publication, redistribution terms and third-party clearance are pending owner review.

The private Windows x64 ZIP contains `ReLens AI.exe`, its companion files, the verified 45-document/615-vector official-source seed and notices. It needs no end-user Python, Node.js or Git. The official Microsoft Visual C++ Redistributable 2015–2022 x64 is an external prerequisite. Deterministic comparison works without Ollama; optional AI requires a compatible local Ollama installation and the specified Qwen and Nomic models. Windows 11 x64 was tested on the build workstation; clean Windows and Windows 10 acceptance remain open.

- [English user guide](USER_GUIDE_EN.md) · [Azərbaycan dilində bələdçi](USER_GUIDE_AZ.md)
- [Download and SHA-256 verification](DOWNLOAD_VERIFY.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md) and [knowledge attribution](KNOWLEDGE_ATTRIBUTION.md)
- [Privacy](PRIVACY.md) · [Security and responsible use](SECURITY.md) · [Release notes](RELEASE_NOTES.md)
- [Draft owner license](DRAFT_LICENSE_FOR_OWNER_REVIEW.md), **not effective terms**

No executable or release asset is attached to this draft repository. Do not publish it while the publication blockers in the private P5A readiness report remain open.
