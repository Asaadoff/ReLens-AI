# Third-party notices — v1.2.0

The recipient notice set is in [notices](notices/THIRD_PARTY_NOTICES.md). It carries the collected license texts and versioned source locations for the actual private ZIP. The inventory may include build-environment packages absent from the ZIP; it is not a shipped-code SBOM.

The portable ZIP has no app-local Microsoft VC/UCRT DLLs. The two modified NumPy 2.5.5 extensions use the official system VC++ x64 Redistributable; see the [NumPy patch notice](notices/NUMPY_RUNTIME_PATCH.md). NumPy/OpenBLAS/LAPACK notices remain included. [orjson 3.13.0 source availability](notices/covered_source/ORJSON_3_13_0_SOURCE_NOTICE.md) identifies exact official wheel and source hashes and preserves MPL/Apache/MIT texts. The [Chroma source record](notices/covered_source/CHROMADB_1_5_9_SOURCE_NOTICE.md) identifies covered source; its conservative native dependency notice bundle is included in the portable ZIP under `ReLens AI/notices/chromadb-native-1.5.9/`.

[Knowledge attribution](KNOWLEDGE_ATTRIBUTION.md) identifies all 28 original files and 45 derived documents. The [proposed ReLens-held adaptation grant](notices/knowledge/DERIVED_MATERIAL_TERMS.md) is approved under CC BY-SA 4.0. Original OWASP and MITRE rights remain separate from proprietary application rights. The application freeware terms are in [LICENSE.md](LICENSE.md).

Keep the complete `notices/` directory with every shared copy. The notice inventory preserves published component texts and records upstream packages that contain no copyright/NOTICE file; it does not invent missing upstream notices.
