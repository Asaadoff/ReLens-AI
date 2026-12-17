# Redistribution status — v1.2.0 preparation

ReLens AI application code remains intended as proprietary closed-source freeware. The publisher has approved the application freeware terms in LICENSE.md and the limited OWASP-derived material grant. Third-party software and knowledge retain independent rights.

P5C has no app-local Microsoft VC, UCRT or API-set DLLs. It removes the last NumPy wheel Microsoft DLL by changing two NumPy extension import names to `MSVCP140.dll`; see `NUMPY_RUNTIME_PATCH.md`. An officially installed Microsoft Visual C++ Redistributable x64 is required. This package-only change passed private Windows 11 x64 checks, but independent-machine acceptance remains open.

The notices retain NumPy/OpenBLAS, Chroma, orjson, Python, frontend, OWASP and MITRE texts and source links. Chroma's native dependency notices and exact covered-source mapping still require closure. The ReLens-held OWASP adaptation grant is effective under the separate derived-material terms; original OWASP licenses remain independent.

**Do not upload the binary** until Chroma's remaining native notice obligations are resolved. Keep all notices with a future released copy. The app is unsigned; do not disable Windows security protections to run it.


