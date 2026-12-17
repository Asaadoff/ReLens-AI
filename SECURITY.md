# Security and responsible use

Use ReLens AI only for authorized manual web testing. Paste or import HTTP responses yourself; the app does not probe targets or execute imported markup, scripts or commands. Keep evidence, AI interpretation, review priority and human verification separate. Exact citations support a general technical mechanism, not the truth of an application-specific vulnerability claim.

The API binds to `127.0.0.1` and checks local Host, Origin, Fetch Metadata and request size. Raw-response persistence is off by default. Local clients with access to the same computer and profile may still reach the loopback service; these checks are not user authentication. Treat imported text, generated reports and local backups as sensitive. Do not rely on masking or prompt-injection resistance as exhaustive controls.

The Windows executable is unsigned. Verify its SHA-256 and publisher release page before running and follow your organization's device policy. Do not disable SmartScreen, antivirus or other Windows protections. Independent clean-machine acceptance has not been completed; Windows 10 compatibility remains unverified.

Security reports should be sent privately to the publisher through a contact channel the owner will approve before publication. Do not post sensitive responses or proof-of-concept material in a public issue. No response-time or support guarantee has been established.
