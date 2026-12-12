# AGENTS.md

Java 21 shop sample host for the shared lmcode corpus, with the SDK (`io.lmctl.lmcode`) vendored from lmctl-ai/lmcode-java under `vendor/`. Entry points: `src/main/java/io/lmctl/sample/Shop.java` (domain and bindings) and `Main.java` (CLI protocol).

## Relationships

```repo-map
repo: lmctl-ai/lmcode-java-sample
depends_on: lmctl-ai/lmcode-cpp, lmctl-ai/lmcode-java
```

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first; it is the durable project memory (purpose, decisions, build/test, gotchas, status).
- Then read [README.md](README.md) for the usage overview and the entry points named there.

## Build and test

Tests are driven by lmscript: `./test.sh` runs `test.lms` through the compiler named by `LMSCRIPT_BIN` (default `lmscript` on PATH; install with `npm install -g @lmctl-ai/lmctl` or point at a mono-main build when the pins require it). Needs JDK 21, Maven, Python 3 and Node >= 24.15. `./build.sh` builds `target/lmcode-java-sample.jar`; `python3 scripts/sync.py check` rejects lock drift; `RUN_NATIVE=1 ./test.sh` also builds a GraalVM native binary.

## Rules for agents

- Pinned and vendored content (`*.lock` files, `std/`, `sample-suite/`, `vendor/`, conformance vectors) is canonical elsewhere. Do not hand-edit it; update it through the repo's sync scripts and check the lock afterwards.
- The bytecode format is DSLB v6 only; older versions are refused on purpose.
- Do not edit CI workflows (`.github/workflows/`) as a side effect of other work.
- Never commit secrets, tokens or transcripts. Keep durable-memory Markdown only, one h1 per file, no emoji.
- Keep changes small and update the matching durable-memory chapter when behavior or status changes.
