# ReLens AI 1.2.0 portable candidate

P5C private packaging revision: two NumPy 2.5.5 extension import names now use the official system VC++ x64 Redistributable, and the vendored Microsoft DLL is absent. Exact source-availability notices for orjson and the proposed OWASP adaptation grant are included. The ZIP passed archive, native-load, NumPy, local AI/RAG and profile-focused checks on the build workstation. Chroma native notices, owner decisions and independent-machine acceptance still block publication.

P5B private packaging revision: removed host-collected top-level Microsoft VC/UCRT/API-set files and documented the official VC++ x64 Redistributable as an external prerequisite. The production app and sealed 45-document/615-vector seed were preserved. Added exact source-availability links and separate OWASP derived-material terms. The private ZIP was regenerated and verified; publication remains blocked by unresolved native rights, owner terms and independent-machine acceptance.

**Status: private publication draft.** The P4 ZIP was tested on Windows 11 x64 on the build workstation. Its PyInstaller one-directory runtime packages the production UI and a clean knowledge seed with 45 official documents and 615 embeddings. A writable `%LOCALAPPDATA%\ReLens AI` profile keeps user history separate from the program folder.

Deterministic comparison works without Ollama. Optional AI/RAG uses compatible installed `qwen3:8b` and `nomic-embed-text:latest` models through local Ollama. The application does not install or download those models automatically. Existing model digests can change under the same tag; the seed checks compatibility and refuses silent re-embedding.

The private P4 regression gate passed 136 backend and 49 frontend tests, plus typecheck, lint and production build. Its extracted ZIP passed local startup, AI/RAG, missing-resource, profile, relocation and security checks. Those results are from one workstation and do not establish clean-machine, Windows 10, physically disconnected or future-version upgrade compatibility. No controlled performance benchmark is claimed.

Publication is pending final terms, native runtime and covered-source rights, corpus attribution review and independent-machine acceptance. No public GitHub release exists.
