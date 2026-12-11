# Overview

Summary: what lmcode-java-sample is, how it is laid out, and where to start reading.

A complete Java 21 host for the shared lmcode shop corpus. It is a host, not an interpreter: it loads schema-bound lmcode bytecode (DSLB v6) and exposes the shop API (Money, Items, Shop, Ledger) through the vendored Java SDK.

- `src/main/java/io/lmctl/sample/Shop.java`: domain objects and registry callbacks.
- `src/main/java/io/lmctl/sample/Main.java`: CLI protocol (exit codes 0 success, 2 usage, 3 load/run error, 4 application failure).
- `vendor/lmcode-java`: SDK vendored from lmctl-ai/lmcode-java, pinned by `sdk.lock`.
- `sample-suite`: canonical portable corpus (123 cases), pinned by `suite.lock`; canonical home is lmcode-cpp.
- `examples`, `scripts`: extra examples and sync/build helpers.
