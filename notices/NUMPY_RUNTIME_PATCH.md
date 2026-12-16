# NumPy 2.5.5 Windows runtime import change — private candidate

The official NumPy 2.5.5 CPython 3.14 Windows wheel used `delvewheel` 1.11.2 to include a renamed copy of Microsoft's `MSVCP140.dll`. P5C does **not** redistribute that 575,056-byte DLL. A constrained PE import-name edit changes its name from `msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll` to `MSVCP140.dll` in exactly two NumPy extension files:

| NumPy extension | Original P5B SHA-256 | P5C SHA-256 |
| --- | --- | --- |
| `numpy/_core/_multiarray_umath.cp314-win_amd64.pyd` | `9ce47bc6e10314e94e5e8c07e11e16297a7b43d24d14c0a5c81d0c91649a9c2e` | `603601db54b57bc7745470e113a52f2d23719173d83ba38e1c2bcf30fae07c52` |
| `numpy/fft/_pocketfft_umath.cp314-win_amd64.pyd` | `5c8ceac911dd4bdac732613e30bdf3ccb94cd2c2a147e33797b0525639390af6` | `78b8bc2a4d89149eb160c09ea21f1a833cbd3fed96089ac74b86d6a1ea203143` |

The removed wheel DLL had SHA-256 `a4c2229bdc2a2a630acdc095b4d86008e5c3e3bc7773174354f3da4f5beb9cde` and file version 14.40.33810.0. The Windows 11 test workstation's official VC++ x64 Redistributable 14.52.37029 supplied `MSVCP140.dll` from System32. The P5C ZIP requires the official [Microsoft Visual C++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) to be installed externally. No Microsoft VC or UCRT DLL is distributed in the P5C ZIP.

NumPy's BSD license and its original wheel's full collected license tree, including OpenBLAS and LAPACK notices, remain in `backend/numpy-2.5.5/`. This file states the P5C modification; it does not suggest NumPy endorses the altered package. The PE imports, isolated NumPy core/linear algebra/FFT, app startup, local AI/RAG and exact extracted ZIP were tested on one workstation. Clean-machine behavior remains to be verified.
