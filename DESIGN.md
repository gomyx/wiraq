# wiraq design notes

These design notes explain why wiraq keeps its encode lint report sorted, small and free of runtime dependencies.

Covers encode lint for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
