# Third-party notices — private distribution draft

ReLens AI application code is intended to remain proprietary. Python packages, native components and the OWASP/MITRE knowledge material keep their independent rights. The draft application terms do not restrict those rights. This documentation-only repository carries `notices/` with the exact locally collected license texts from the P4 candidate; `notices/license_inventory.json` maps 65 backend and 19 frontend packages. The bundled ZIP itself also contains those files. Do not infer legal clearance merely from an inventory entry.

## Native and Python components

- CPython 3.14.3: `notices/runtime/CPython-3.14.3-LICENSE.txt`, including bundled-library notices.
- NumPy 2.5.5 and its shipped `numpy.libs/libscipy_openblas64_*.dll`: `notices/backend/numpy-2.5.5/licenses/LICENSE.txt` contains the NumPy BSD terms, OpenBLAS, LAPACK and statically linked GCC runtime exception notices. The NumPy wheel also contains additional per-file license texts under that directory. The exact wheel notice tree is retained, but final native compliance remains subject to review.
- ChromaDB 1.5.9: its Apache license is in `notices/backend/chromadb-1.5.9`. The binary's CycloneDX Rust SBOM is included beside the extension in the P4 ZIP. Its 771 declared components include 729 marked required, three required entries with MPL-2.0 among their license choices, and 18 required entries without a license expression. Linked-code and source-availability closure remain **unresolved**. [Pinned Chroma source](https://github.com/chroma-core/chroma/tree/1.5.9).
- certifi 2026.11.20: `notices/covered_source/certifi-2026.11.20` includes five source/license files matched byte for byte to the [official wheel and source release](https://pypi.org/project/certifi/2026.11.20/). Its MPL rights remain separate from ReLens.
- orjson 3.13.0: the packaged `.pyd` matches the [official Windows wheel](https://pypi.org/project/orjson/3.13.0/) byte for byte. The versioned official source archive is available there, but exact wheel build inputs, MPL file coverage and source-notice sufficiency remain to be confirmed. The installed three license texts are in `notices/backend/orjson-3.13.0`.
- OpenSSL 3.0.18 and Swagger UI 4.15.5: pinned license texts are in `notices/runtime` and `notices/frontend`. Other frontend and backend packages are listed with versions and full collected license paths in the inventory.
- Microsoft VC/UCRT files: the P4 ZIP includes Microsoft-signed `VCRUNTIME140*.dll`, `MSVCP140.dll`, `ucrtbase.dll`, and API-set shims. Build traces show many came from the Codex host application's private runtime, not a licensed ReLens Visual Studio REDIST directory. Redistribution provenance and eligibility remain **unresolved** under [Microsoft's terms](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files). Do not publish the P4 ZIP as cleared.

## Knowledge material

The [file and derived-document attribution](KNOWLEDGE_ATTRIBUTION.md) lists all 28 pinned official source files, 45 documents, URLs, revisions, SHA-256 hashes, group licenses and transformations. OWASP Top 10:2025 is cataloged under CC BY 3.0; WSTG, API Security, ASVS and Cheat Sheet selections use CC BY-SA 4.0. Official site notice ambiguity and the ShareAlike treatment of derived chunks, quotations and embeddings require final review. The two Creative Commons legal codes are in `notices/knowledge`.

The MITRE CWE 5.0 archive and 18 selected CWE documents retain MITRE's copyright, trademark and license notice. The official [CWE Terms of Use](https://cwe.mitre.org/about/termsofuse.html) and disclaimers are in `notices/knowledge/MITRE_CWE_TERMS_OF_USE.txt`. OWASP and MITRE do not endorse ReLens AI.

**Publication hold:** owner terms, Microsoft runtime provenance, Chroma/native linked licenses and covered-source access, and corpus adaptation/attribution review remain open. This document records evidence and outstanding work; it is not a final rights opinion.
