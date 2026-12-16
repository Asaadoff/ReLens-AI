# Independent Windows acceptance checklist — owner execution

Run on an existing clean Windows x64 computer, VM or isolated account. Do not install virtualization software or disable security protections for this test. Use synthetic, inert HTTP response text only. Record OS edition/build, CPU/RAM, user privilege, date, archive hash, and any existing VC runtime or Ollama installation.

1. Obtain the candidate through the intended channel. Record whether SmartScreen, Smart App Control, Defender or organization policy warns or blocks it. Follow policy; do not bypass protection merely to pass the test.
2. Confirm no Python, Node.js, Git or developer tools are required on `PATH`. Record whether the official Microsoft Visual C++ Redistributable 2015–2022 x64 is installed and its version; if missing, obtain it only from Microsoft under normal device policy. Verify the ZIP SHA-256. Extract the entire folder to a writable location with a space in its path, and launch as a standard user without elevation.
3. With Ollama absent or stopped and Internet unavailable for the test, open the local UI. Compare two synthetic HTTP responses. Confirm deterministic evidence and warnings appear, AI reports unavailable, raw retention defaults off, and no target/cloud connection is attempted.
4. Check first-run `%LOCALAPPDATA%\ReLens AI` creation: new empty history and 45 documents/615 vectors. Restart and confirm the same profile and settings are retained without a rebuild. Verify Stop and exit closes only ReLens; unrelated browser and Ollama processes remain.
5. If optional local AI is desired, deliberately install Ollama and compatible Qwen/Nomic models through their official channels. Record versions/digests and download sizes. Retry AI; run a synthetic analysis and inspect exact source passages and rejection warnings. Repeat with Internet disconnected where feasible.
6. Test a duplicate launch, occupied port 8000, and relocation of the complete program folder. Confirm separate writable profile, owned shutdown and no nonlocal listener.
7. Back up the stopped disposable profile. Test an approved future-version upgrade and rollback only when a later candidate exists. Preserve the backup and record any migration or incompatibility failure.

Record PASS, FAIL or NOT RUN for each step with screenshots or logs that contain no secrets. Do not claim Windows 10 or clean-machine support from this checklist until it has been executed and reviewed.
