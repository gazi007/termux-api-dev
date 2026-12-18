# AntiGem Dev — Termux:API companion

This repository builds the **Dev-only** Termux:API companion for the AntiGem
development app.

| Component | Android package |
|---|---|
| AntiGem Dev | `ai.antidev` |
| AntiGem Dev Termux:API companion | `ai.antidev.api` |
| Production AntiGem | `ai.antigem` |
| Production Termux:API companion | `ai.antigem.api` |

The production package IDs are deliberately not used by this project.

Source base: [antigem/termux-api](https://github.com/antigem/termux-api), commit `8f36fb6848cf7c5e17a75e2eb67c65871989d348`. The upstream license and notices are retained.

## Build

Build the debug APK with:

```sh
./gradlew :app:assembleDebug
```

The debug build uses Gradle's standard Android debug signing configuration
(`~/.android/debug.keystore`). The companion must be signed by the **same
certificate** as the installed `ai.antidev` app because Android protects the
shared UID and signature-level permissions. A different debug keystore will
not pair, even if the package names are correct.

If AntiGem Dev was built on another machine or by CI, use that build's matching
debug keystore to build this companion. Do not uninstall or replace an existing
Dev installation merely to work around a signing mismatch; first confirm the
matching signing key and make a data-preservation plan.

## Safety boundaries

- This repository targets only `ai.antidev.api`.
- It does not replace, uninstall, or modify `ai.antigem` or `ai.antigem.api`.
- No production signing key or release keystore is included.
- CI builds a debug artifact only; it does not publish a production release.
