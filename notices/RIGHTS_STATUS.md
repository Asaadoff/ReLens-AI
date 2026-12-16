# Redistribution status — private P5C candidate, publication on hold

ReLens AI application code remains intended as proprietary closed-source freeware. The owner has not finalized end-user terms or authorized publication. This document and adjacent notices do not grant a license to the application code. Third-party software and knowledge retain independent rights.

P5C has no app-local Microsoft VC, UCRT or API-set DLLs. It removes the last NumPy wheel Microsoft DLL by changing two NumPy extension import names to `MSVCP140.dll`; see `NUMPY_RUNTIME_PATCH.md`. An officially installed Microsoft Visual C++ Redistributable x64 is required. This package-only change passed private Windows 11 x64 checks, but independent-machine acceptance remains open.

The notices retain NumPy/OpenBLAS, Chroma, orjson, Python, frontend, OWASP and MITRE texts and source links. Chroma's native dependency notices and exact covered-source mapping still require closure. The proposed grant of any ReLens-held rights in derived OWASP material requires explicit owner approval; the original OWASP licenses remain independent. The draft proprietary terms are not effective.

**Do not publish or redistribute this candidate externally** until Chroma's remaining native obligations, owner terms, the OWASP adaptation grant and independent-machine acceptance are resolved. Keep all notices with a future released copy. The app is unsigned; do not disable Windows security protections to run it.
