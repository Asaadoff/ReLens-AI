# Versioned third-party source availability

The following links concern independently licensed components only. ReLens application source remains proprietary. No listed third-party component was modified by ReLens during PyInstaller packaging; PyInstaller copied installed wheel files. The links identify published source releases, not a reproducible-build attestation for every wheel.

| Shipped component | Source | License/notice |
| --- | --- | --- |
| certifi 2026.11.20 | [Official PyPI release](https://pypi.org/project/certifi/2026.11.20/) | Five corresponding source/license files are copied in `certifi-2026.11.20/`; MPL 2.0. |
| orjson 3.13.0 | [Official tagged source](https://github.com/ijl/orjson/releases/tag/3.13.0), [PyPI source archive](https://pypi.org/project/orjson/3.13.0/) | The shipped extension matches the official Windows wheel byte for byte. MPL 2.0, Apache 2.0 and MIT texts are in `../backend/orjson-3.13.0/`. Exact release hashes and recipient instructions are in `ORJSON_3_13_0_SOURCE_NOTICE.md`. Independent build attestation remains optional assurance. |
| ChromaDB 1.5.9 Rust bindings | [Official tagged source](https://github.com/chroma-core/chroma/tree/1.5.9), [Python binding manifest](https://github.com/chroma-core/chroma/blob/1.5.9/rust/python_bindings/Cargo.toml) | Apache 2.0 Chroma notice in `../backend/chromadb-1.5.9/`. The portable ZIP's `../chromadb-native-1.5.9/` conservatively covers all 729 SBOM-required native components with exact versioned source references, published notice texts and covered-source copies. |
| hnswlib 0.8.2 Git dependency | [Pinned Chroma fork commit](https://github.com/chroma-core/hnswlib/tree/6868102bde454dc761136e1994490133a6a026bb), [license](https://github.com/chroma-core/hnswlib/blob/6868102bde454dc761136e1994490133a6a026bb/LICENSE) | The pinned upstream fork carries Apache 2.0 even though the SBOM omits its license expression. Review against the exact linked code and any other file notices remains pending. |
| colored 3.1.1 | [Versioned crate](https://crates.io/crates/colored/3.1.1) | SBOM declares MPL 2.0; whether its code survives linking is unverified. |
| option-ext 0.2.0 | [Versioned crate](https://crates.io/crates/option-ext/0.2.0) | SBOM declares MPL 2.0; whether its code survives linking is unverified. |
| htmlescape 0.3.1 | [Versioned crate](https://crates.io/crates/htmlescape/0.3.1) | SBOM offers Apache 2.0, MIT or MPL 2.0; final license choice and linking are unverified. |

The [MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/) requires a recipient source-availability notice for covered code in executable form. [Mozilla's distribution FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) explains the conditions. The Chroma inventory deliberately includes uncertain graph members; it does not assert that every required SBOM component survived linking or that an independent byte-for-byte wheel build was performed. Keep this notice with the binaries.
