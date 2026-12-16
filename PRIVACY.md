# Privacy

ReLens AI runs locally. Its UI and API listen on loopback, and it has no application telemetry, analytics, account service or cloud AI fallback. It does not send requests to tested sites. Optional analysis calls the user's locally installed Ollama service; optional official-source updates require an explicit user action and network access.

Saved history, settings, AI jobs and a copied knowledge index live under `%LOCALAPPDATA%\ReLens AI`. Raw HTTP responses are **not stored by default**. Saved comparisons and derived evidence can still contain sensitive information; masking is best effort and cannot guarantee removal of every secret. Back up and delete this profile deliberately. The [user guides](USER_GUIDE_EN.md) explain the location and removal steps.

The portable ZIP contains a clean official-source seed, not the developer's history or personal profile. The user controls the local computer, Ollama installation, model files and any imported response data. No remote privacy policy or server-side retention statement is implied by this document.
