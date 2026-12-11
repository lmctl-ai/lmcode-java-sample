# Build and test

Summary: prerequisites and commands to build and verify the sample.

- Prerequisites: JDK 21, Maven, Python 3, Node >= 24.15, Bash, and an lmscript that writes v6 bytecode (`@lmctl-ai/lmctl` 0.2.444 or newer, or a development build).
- `LMSCRIPT_BIN=/path/to/lmscript ./test.sh` runs the full gate (`test.lms`): lock checks, signature audit, 123 sample cases, compiler type-check, negative controls.
- `./build.sh` builds `target/lmcode-java-sample.jar` and `build/lmcode-java-sample`.
- `python3 scripts/sync.py check` verifies `sdk.lock` and `suite.lock`; `scripts/sync-sdk.sh` and `scripts/sync-suite.sh` refresh vendored content from clean reviewed upstream commits.
- `RUN_NATIVE=1 ./test.sh` additionally builds a GraalVM native binary (needs `native-image`).
