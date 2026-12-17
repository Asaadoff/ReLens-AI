# ChromaDB 1.5.9 native covered source — source availability notice

This notice concerns independently licensed code in ChromaDB's Windows Rust extension. It does not license ReLens AI application source.

The shipped extension and its CycloneDX SBOM match the files in the official `chromadb-1.5.9-cp39-abi3-win_amd64.whl` byte for byte. The official 1.5.9 source archive includes the Rust workspace, Python bindings and `Cargo.lock`. The following exact crate source archives have SHA-256 values matching that lockfile:

| Component | Source Code Form | SHA-256 | License |
| --- | --- | --- | --- |
| `colored` 3.1.1 | [Official crate archive](https://static.crates.io/crates/colored/colored-3.1.1.crate) | `faf9468729b8cbcea668e36183cb69d317348c2e08e994829fb56ebfdfbaac34` | MPL 2.0; exact `colored-3.1.1/LICENSE` accompanies this notice. |
| `option-ext` 0.2.0 | [Official crate archive](https://static.crates.io/crates/option-ext/option-ext-0.2.0.crate) | `04744f49eae99ab78e0d5c0b603ab218f515ea8cfe5a456d7629ad883a3b6e7d` | MPL 2.0; exact `option-ext-0.2.0/LICENSE.txt` accompanies this notice. |

The [ChromaDB 1.5.9 source archive](https://pypi.org/project/chromadb/1.5.9/) (SHA-256 `5c20e62a455c28bacac927f26116a73fd8e1799e0d908be8e8a4f02197a54731`) and [tag](https://github.com/chroma-core/chroma/tree/1.5.9) supply Chroma's Rust workspace source. The [pinned hnswlib fork](https://github.com/chroma-core/hnswlib/tree/6868102bde454dc761136e1994490133a6a026bb) supplies that Git dependency's source. ReLens did not edit these components. These links and exact MPL license texts must accompany any distribution that includes the extension, and covered source must remain available to recipients by reasonable means in a timely manner.

The SBOM also lists `htmlescape` 0.3.1 with an Apache 2.0 / MIT / MPL 2.0 alternative. Its [exact crate source](https://static.crates.io/crates/htmlescape/htmlescape-0.3.1.crate) has SHA-256 `e9025058dae765dee5070ec375f591e2ba14638c63feff74f13805a72e523163`. This distribution elects the Apache 2.0 alternative, using the accompanying Apache license text; it does not assert that `htmlescape` is MPL-covered.

The Chroma source archive and crate archives are source availability references, not a claim that the Windows wheel has been independently reproduced. MPL 2.0 requires covered source availability and recipient instructions for executable distribution; it does not require independent byte-for-byte build reproduction. The portable ZIP also contains exact `colored`, `option-ext` and `faer` source archive copies, and the conservative recipient notice inventory, in `../chromadb-native-1.5.9/`.


