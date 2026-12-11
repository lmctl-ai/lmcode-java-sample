# Status and next

Summary: current state and rules for changing it.

- Status: tracks the v6 bytecode format; v5 files are refused at load. CI runs the full suite on a platform matrix and release builds publish binaries.
- Never edit `vendor/` or `sample-suite/` by hand; change upstream (lmcode-java, lmcode-cpp) and sync.
- Next: follow upstream suite and SDK updates, keeping the locks green.
