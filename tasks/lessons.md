# Lessons — patterns from corrections

Log every correction Yash gives as a reusable pattern. Newest first.

- **2026-07-17 — Deliver the phase in one pass.** The Claude Micro Phase 0 prompt had to be re-sent multiple times ("try again ×3") before a completed recon landed. Pattern: when a phase has a review gate, produce the complete gated artifact (findings + plan in `tasks/todo.md`), commit, and push in a single session — never stop mid-recon without pushing partial findings.
- **2026-07-17 — Verify CLI facts against the installed binary, not memory.** `--permission-prompt-tool` is absent from `claude --help` yet accepted by the binary and documented. Absence from help output is not absence of the flag; test with a deliberately bogus flag as a control before concluding anything.
