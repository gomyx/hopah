# hopah design notes

These design notes explain why hopah keeps its alpn list report sorted, small and free of runtime dependencies.

Covers alpn list for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Intermediate certificates must be sent by the server; clients rarely fetch them, so this case is handled explicitly.
