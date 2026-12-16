# ReLens AI 1.2.0 — portable Windows guide (private release candidate)

ReLens AI compares HTTP responses that **you paste or import** for authorized manual testing. It groups deterministic differences for review and can optionally use locally installed Ollama models and an included official-source knowledge index for AI interpretation. An observation or AI suggestion is not proof of a vulnerability; verify findings yourself. The application does not request a target website.

## Requirements and start

- Windows x64 with a modern browser. This candidate was tested on Windows 11 x64; Windows 10 and clean-machine compatibility remain unverified. A standard user account sufficed on the test workstation.
- The [Microsoft Visual C++ Redistributable 2015–2022 x64](https://aka.ms/vc14/vc_redist.x64.exe) must already be installed. This ZIP does not include its system runtime DLLs. Obtain it from Microsoft if missing; do not use an unofficial DLL download site. The ZIP still needs no separate Python or Node.js installation.
- Extract the entire ZIP with File Explorer's **Extract All**. Keep `ReLens AI.exe`, its companion files and `resources` together. Double-click `ReLens AI.exe` inside the extracted `ReLens AI` folder. Do not run it from inside the ZIP.
- No separate Python or Node.js installation is required. The application is unsigned. Windows may warn or block an unfamiliar app; verify the archive checksum and source with the publisher, and follow your organization's security policy. Do not disable Windows security or antivirus to run it.
- The small control window displays the local address. **Open again** opens that address in the default browser; **Copy address** copies it. **Stop and exit** shuts down this instance. Closing only the browser tab does not stop the local app.

## Local AI and offline use

Comparison and history work without Ollama. AI analysis and semantic retrieval need the separate, locally installed Ollama application and the compatible `qwen3:8b` and `nomic-embed-text:latest` models. ReLens AI does not install Ollama, pull models, send content to a cloud AI service or require an API key. If you already have compatible models, start Ollama and use **Retry AI** in the control window.

For first-time optional setup, obtain Ollama from [its official Windows download page](https://ollama.com/download/windows), review its installer and system requirements, then deliberately install the two named models through Ollama. For example, in a terminal with Ollama installed, run `ollama pull qwen3:8b` and `ollama pull nomic-embed-text:latest` only if you want the downloads. These model files are large and remain outside the ReLens ZIP. A newer tag may have a different digest; the app reports a compatibility mismatch rather than silently replacing the knowledge index. AI speed and memory use depend on the local computer.

After the app and optional models are present, deterministic comparison works without Internet. With Ollama running locally and compatible models installed, AI can also work offline. Explicit knowledge-source updates or new model pulls require Internet and your action. The application does not contact a test target or use external inference or analytics. Do not paste secrets you cannot safely keep on the local computer; masking is best effort, not exhaustive.

## Data, updates and removal

The program folder is separate from your writable profile at `%LOCALAPPDATA%\ReLens AI`. The profile holds `history\relens.sqlite3`, `knowledge\v1`, and local runtime files. Raw responses are **not retained by default**. Settings, saved comparisons and AI jobs remain in your profile until you remove them.

To back up, use **Stop and exit**, wait for the process to end, then copy the complete `%LOCALAPPDATA%\ReLens AI` folder to a secure location. Treat the backup as sensitive. To update, stop the app, keep that profile backup, extract the new complete archive into a **different** folder, and launch the new executable. Do not merge program folders or overwrite the profile by hand. If an update fails, stop it and reopen the previous program folder with the untouched profile. ReLens AI does not automatically migrate or roll back a damaged profile; seek help before changing its files.

To uninstall, stop the app and delete its extracted program folder. That leaves your profile so your history is not lost. You may separately delete `%LOCALAPPDATA%\ReLens AI` if you intentionally want to erase local history, settings and knowledge. If you installed Ollama or models for other uses, manage those separately.

## Troubleshooting

- **Already using this profile:** switch to the existing ReLens window, or stop that instance before starting another.
- **Ollama unavailable or stopped:** deterministic comparison still works. Start your installed Ollama and choose **Retry AI**.
- **Model missing or incompatible:** check the two model names and the digest status shown by ReLens. A changed model requires a compatible future seed/build; no automatic pull or re-embedding occurs.
- **Seed or profile incomplete/corrupt:** keep a backup and contact the publisher. The app refuses to replace existing knowledge or history silently.
- **Browser does not open:** copy the address from the control window into your browser. The server listens only on `127.0.0.1`, and may choose another local port if 8000 is occupied.
- **Windows blocks the executable:** verify provenance and checksum with the publisher and follow device policy. Signing and clean-machine acceptance are pending for this private candidate.

Use only response data from systems you are authorized to assess. Review deterministic evidence, source passages, rejection warnings and AI interpretation separately. Human verification remains your responsibility.
