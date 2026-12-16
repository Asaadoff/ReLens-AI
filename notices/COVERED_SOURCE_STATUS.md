# Covered-source status — private candidate

The ReLens application source is proprietary. Third-party source rights are separate. `covered_source/SOURCE_AVAILABILITY.md` gives exact versioned upstream links and the remaining correspondence limits.

`certifi` 2026.11.20's five shipped files were checked byte for byte against its official wheel and source release; local copies are provided. `orjson` 3.13.0's shipped extension matches its official Windows wheel byte for byte. `covered_source/ORJSON_3_13_0_SOURCE_NOTICE.md` supplies exact wheel and source-archive hashes, versioned source availability and MPL/Apache/MIT texts. An independent reproducible-build attestation is optional additional assurance, not an MPL condition.

ChromaDB 1.5.9's native Rust extension declares 729 required SBOM components, including MPL-covered `colored` 3.1.1 and `option-ext` 0.2.0, a multiple-license `htmlescape` 0.3.1 and 18 without expressions. The official Chroma tag, hnswlib Git commit and versioned crates are linked, but exact linked-code, license choice, copyright notices and corresponding-source checks remain incomplete. Do not claim this native component is cleared for external redistribution.

The [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) explains executable-form source notices. A source link is useful only when it identifies the corresponding available covered source and all required notices are preserved.
