# Third-party notices — private release candidate

The ReLens application code remains proprietary. The components below retain their separate licenses. Full locally available license texts are in this directory; `license_inventory.json` maps versions to those files. This conservative inventory includes embedded modules and frontend production dependencies, but also some build-environment packages absent from the ZIP; it is not proof that every listed package is shipped. The app-local top-level Microsoft VC/UCRT/API-set files collected from the host were removed in this candidate; the official VC++ x64 Redistributable is an external prerequisite. P5C removes the separately named NumPy wheel Microsoft DLL and changes two NumPy extension imports to use the official system Redistributable; see `NUMPY_RUNTIME_PATCH.md`. Native Rust component review also remains open; see `RIGHTS_STATUS.md`, `COVERED_SOURCE_STATUS.md` and `covered_source/SOURCE_AVAILABILITY.md`.

## Python and native packages

| Component | Version | Declared license | License files |
| --- | --- | --- | --- |
| annotated-doc | 0.0.7 | MIT | backend/annotated-doc-0.0.7/licenses/LICENSE |
| annotated-types | 0.8.0 | MIT | backend/annotated-types-0.8.0/licenses/LICENSE |
| anyio | 4.16.0 | MIT | backend/anyio-4.16.0/licenses/LICENSE |
| attrs | 26.1.0 | MIT | backend/attrs-26.1.0/licenses/LICENSE |
| bcrypt | 5.1.0 | Apache-2.0 | backend/bcrypt-5.1.0/licenses/LICENSE |
| beautifulsoup4 | 4.15.0 | MIT License | backend/beautifulsoup4-4.15.0/licenses/LICENSE |
| certifi | 2026.11.20 | MPL-2.0 | backend/certifi-2026.11.20/licenses/LICENSE |
| charset-normalizer | 3.5.3 | MIT | backend/charset-normalizer-3.5.3/licenses/LICENSE |
| chromadb | 1.5.9 | undetermined | backend/chromadb-1.5.9/licenses/LICENSE |
| click | 8.5.1 | BSD-3-Clause | backend/click-8.5.1/licenses/LICENSE.txt |
| defusedxml | 0.7.1 | PSFL | backend/defusedxml-0.7.1/LICENSE |
| fastapi | 0.165.1 | MIT | backend/fastapi-0.165.1/licenses/LICENSE |
| googleapis-common-protos | 1.76.0 | Apache-2.0 | backend/googleapis-common-protos-1.76.0/licenses/LICENSE |
| grpcio | 1.86.0 | Apache-2.0 | backend/grpcio-1.86.0/licenses/LICENSE |
| h11 | 0.16.0 | MIT | backend/h11-0.16.0/licenses/LICENSE.txt |
| httpcore | 1.0.9 | BSD-3-Clause | backend/httpcore-1.0.9/licenses/LICENSE.md |
| httptools | 0.9.0 | MIT | backend/httptools-0.9.0/licenses/LICENSE, backend/httptools-0.9.0/licenses/vendor/http-parser/LICENSE-MIT, backend/httptools-0.9.0/licenses/vendor/llhttp/LICENSE |
| httpx | 0.29.0 | BSD-3-Clause | backend/httpx-0.29.0/licenses/LICENSE.md |
| idna | 3.21 | BSD-3-Clause | backend/idna-3.21/licenses/LICENSE.md |
| importlib_resources | 7.1.0 | Apache-2.0 | backend/importlib_resources-7.1.0/licenses/LICENSE |
| jsonschema | 4.26.0 | MIT | backend/jsonschema-4.26.0/licenses/COPYING |
| jsonschema-specifications | 2025.9.1 | MIT | backend/jsonschema-specifications-2025.9.1/licenses/COPYING |
| markdown-it-py | 4.3.0 | undetermined | backend/markdown-it-py-4.3.0/licenses/LICENSE, backend/markdown-it-py-4.3.0/licenses/LICENSE.markdown-it |
| mdurl | 0.1.2 | undetermined | backend/mdurl-0.1.2/LICENSE |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | backend/numpy-2.5.5/licenses/LICENSE.txt, backend/numpy-2.5.5/licenses/numpy/_core/include/numpy/libdivide/LICENSE.txt, backend/numpy-2.5.5/licenses/numpy/_core/src/common/pythoncapi-compat/COPYING, backend/numpy-2.5.5/licenses/numpy/_core/src/highway/LICENSE, backend/numpy-2.5.5/licenses/numpy/_core/src/npysort/x86-simd-sort/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/_core/src/umath/svml/LICENSE, backend/numpy-2.5.5/licenses/numpy/fft/pocketfft/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/linalg/lapack_lite/LICENSE.txt, backend/numpy-2.5.5/licenses/numpy/ma/LICENSE, backend/numpy-2.5.5/licenses/numpy/random/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/distributions/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/mt19937/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/pcg64/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/philox/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/sfc64/LICENSE.md, backend/numpy-2.5.5/licenses/numpy/random/src/splitmix64/LICENSE.md |
| opentelemetry-api | 1.46.1 | Apache-2.0 | backend/opentelemetry-api-1.46.1/licenses/LICENSE |
| opentelemetry-exporter-otlp-common | 0.67b1 | Apache-2.0 | backend/opentelemetry-exporter-otlp-common-0.67b1/licenses/LICENSE |
| opentelemetry-exporter-otlp-proto-common | 1.46.1 | Apache-2.0 | backend/opentelemetry-exporter-otlp-proto-common-1.46.1/licenses/LICENSE |
| opentelemetry-exporter-otlp-proto-grpc | 1.46.1 | Apache-2.0 | backend/opentelemetry-exporter-otlp-proto-grpc-1.46.1/licenses/LICENSE |
| opentelemetry-proto | 1.46.1 | Apache-2.0 | backend/opentelemetry-proto-1.46.1/licenses/LICENSE |
| opentelemetry-sdk | 1.46.1 | Apache-2.0 | backend/opentelemetry-sdk-1.46.1/licenses/LICENSE |
| opentelemetry-semantic-conventions | 0.67b1 | Apache-2.0 | backend/opentelemetry-semantic-conventions-0.67b1/licenses/LICENSE |
| orjson | 3.13.0 | MPL-2.0 AND (Apache-2.0 OR MIT) | backend/orjson-3.13.0/licenses/LICENSE-APACHE, backend/orjson-3.13.0/licenses/LICENSE-MIT, backend/orjson-3.13.0/licenses/LICENSE-MPL-2.0 |
| overrides | 7.7.0 | Apache License, Version 2.0 | backend/overrides-7.7.0/LICENSE |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause | backend/packaging-26.4/licenses/LICENSE, backend/packaging-26.4/licenses/LICENSE.APACHE, backend/packaging-26.4/licenses/LICENSE.BSD |
| protobuf | 7.36.2 | 3-Clause BSD License | backend/protobuf-7.36.2/LICENSE |
| pybase64 | 1.5.2 | BSD-2-Clause | backend/pybase64-1.5.2/licenses/LICENSE, backend/pybase64-1.5.2/licenses/base64/LICENSE |
| pydantic | 2.14.4 | MIT | backend/pydantic-2.14.4/licenses/LICENSE |
| pydantic-settings | 2.16.4 | MIT | backend/pydantic-settings-2.16.4/licenses/LICENSE |
| pydantic_core | 2.50.5 | MIT | backend/pydantic_core-2.50.5/licenses/LICENSE |
| Pygments | 2.21.0 | BSD-2-Clause | backend/Pygments-2.21.0/licenses/LICENSE |
| pyinstaller | 6.22.3 | GPLv2-or-later with a special exception which allows to use PyInstaller to build and distribute non-free programs (including commercial ones) | backend/pyinstaller-6.22.3/licenses/COPYING.txt |
| PyPika | 0.51.1 | Apache License Version 2.0 | backend/PyPika-0.51.1/licenses/LICENSE.txt |
| pytest | 9.2.0 | MIT | backend/pytest-9.2.0/licenses/LICENSE |
| python-dotenv | 1.2.4 | BSD-3-Clause | backend/python-dotenv-1.2.4/licenses/LICENSE |
| python-multipart | 0.0.34 | Apache-2.0 | backend/python-multipart-0.0.34/licenses/LICENSE.txt |
| PyYAML | 6.0.4 | MIT | backend/PyYAML-6.0.4/licenses/LICENSE |
| referencing | 0.37.0 | MIT | backend/referencing-0.37.0/licenses/COPYING |
| requests | 2.34.2 | Apache-2.0 | backend/requests-2.34.2/licenses/LICENSE, backend/requests-2.34.2/licenses/NOTICE |
| rich | 15.0.0 | MIT | backend/rich-15.0.0/licenses/LICENSE |
| rpds-py | 2026.9.1 | MIT | backend/rpds-py-2026.9.1/licenses/LICENSE |
| setuptools | 84.2.1 | MIT | backend/setuptools-84.2.1/_vendor/autocommand-2.2.2.dist-info/LICENSE, backend/setuptools-84.2.1/_vendor/backports.tarfile-1.2.0.dist-info/LICENSE, backend/setuptools-84.2.1/_vendor/importlib_metadata-8.7.1.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/jaraco.text-4.0.0.dist-info/LICENSE, backend/setuptools-84.2.1/_vendor/jaraco_context-6.1.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/jaraco_functools-4.4.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/more_itertools-10.8.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/packaging-26.3.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/packaging-26.3.dist-info/licenses/LICENSE.APACHE, backend/setuptools-84.2.1/_vendor/packaging-26.3.dist-info/licenses/LICENSE.BSD, backend/setuptools-84.2.1/_vendor/platformdirs-4.4.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/tomli-2.4.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/_vendor/wheel-0.46.3.dist-info/licenses/LICENSE.txt, backend/setuptools-84.2.1/_vendor/zipp-3.23.0.dist-info/licenses/LICENSE, backend/setuptools-84.2.1/licenses/LICENSE |
| soupsieve | 4.1.4 | MIT | backend/soupsieve-4.1.4/licenses/LICENSE.md |
| SQLAlchemy | 2.1.10 | MIT | backend/SQLAlchemy-2.1.10/licenses/LICENSE |
| starlette | 1.10.0 | BSD-3-Clause | backend/starlette-1.10.0/licenses/LICENSE.md |
| swagger_ui_bundle | 1.1.0 | Apache-2.0 | backend/swagger_ui_bundle-1.1.0/LICENSE |
| tenacity | 9.2.1 | Apache-2.0 | backend/tenacity-9.2.1/licenses/LICENSE |
| typing-inspection | 0.4.5 | MIT | backend/typing-inspection-0.4.5/licenses/LICENSE |
| typing_extensions | 4.16.0 | PSF-2.0 | backend/typing_extensions-4.16.0/licenses/LICENSE |
| tzdata | 2026.6 | Apache-2.0 | backend/tzdata-2026.6/licenses/LICENSE, backend/tzdata-2026.6/licenses/licenses/LICENSE_APACHE |
| urllib3 | 2.8.0 | MIT | backend/urllib3-2.8.0/licenses/LICENSE.txt |
| uvicorn | 0.55.0 | BSD-3-Clause | backend/uvicorn-0.55.0/licenses/LICENSE.md |
| watchfiles | 1.3.0 | MIT | backend/watchfiles-1.3.0/licenses/LICENSE |
| websockets | 17.4 | BSD-3-Clause | backend/websockets-17.4/licenses/LICENSE |
| CPython | 3.14.3 | PSF and included-library notices | runtime/CPython-3.14.3-LICENSE.txt |

## Frontend packages and generated CSS

| Component | Version | Declared license | License files |
| --- | --- | --- | --- |
| @codemirror/commands | 6.11.2 | MIT | frontend/@codemirror__commands-6.11.2/LICENSE |
| @codemirror/language | 6.13.1 | MIT | frontend/@codemirror__language-6.13.1/LICENSE |
| @codemirror/legacy-modes | 6.5.5 | MIT | frontend/@codemirror__legacy-modes-6.5.5/LICENSE |
| @codemirror/search | 6.7.3 | MIT | frontend/@codemirror__search-6.7.3/LICENSE |
| @codemirror/state | 6.7.6 | MIT | frontend/@codemirror__state-6.7.6/LICENSE |
| @codemirror/streamparser | 6.0.0 | MIT | frontend/@codemirror__streamparser-6.0.0/LICENSE |
| @codemirror/view | 6.44.2 | MIT | frontend/@codemirror__view-6.44.2/LICENSE |
| @lezer/common | 1.5.7 | MIT | frontend/@lezer__common-1.5.7/LICENSE |
| @lezer/highlight | 1.2.5 | MIT | frontend/@lezer__highlight-1.2.5/LICENSE |
| @lezer/lr | 1.4.13 | MIT | frontend/@lezer__lr-1.4.13/LICENSE |
| @marijn/find-cluster-break | 1.0.4 | MIT | frontend/@marijn__find-cluster-break-1.0.4/LICENSE |
| crelt | 1.0.7 | MIT | frontend/crelt-1.0.7/LICENSE |
| lucide-react | 1.87.0 | ISC | frontend/lucide-react-1.87.0/LICENSE |
| react | 19.3.1 | MIT | frontend/react-19.3.1/LICENSE |
| react-dom | 19.3.1 | MIT | frontend/react-dom-19.3.1/LICENSE |
| scheduler | 0.28.0 | MIT | frontend/scheduler-0.28.0/LICENSE |
| style-mod | 4.1.5 | MIT | frontend/style-mod-4.1.5/LICENSE |
| tailwindcss | 4.3.5 | MIT | frontend/tailwindcss-4.3.5/LICENSE |
| w3c-keyname | 2.2.8 | MIT | frontend/w3c-keyname-2.2.8/LICENSE |

The separately bundled Swagger UI 4.15.5 assets carry the pinned upstream Apache-2.0 license in `frontend/Swagger-UI-4.15.5-LICENSE.txt`. OpenSSL 3.0.18's pinned Apache-2.0 license is in `runtime/OpenSSL-3.0.18-LICENSE.txt`. `runtime/CPython-3.14.3-LICENSE.txt` contains the Python distribution terms and included-library notices. NumPy 2.5.5's complete shipped wheel license tree, including OpenBLAS BSD, LAPACK and GCC runtime exception notices, is in `backend/numpy-2.5.5/`. Official OWASP/MITRE terms, full attribution and derived-material treatment are in `knowledge/`. Remaining native rights are identified above; no public redistribution clearance is claimed.
