# GIL marketplace — unsigned preview

Prebuilt GIL for **macOS Apple Silicon**, for Codex and Claude Desktop. No Node, npm, Cargo, Homebrew or separate Companion is needed.

Current prerelease: **0.2.1-preview.33**. Previous build: [preview.32](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.32).

## What changed

Going back after a closed failure no longer waits for a person. The model declares it with `gil_revisit`; files it replaces are first kept under `.gil/revisit-preserved`, and the failure record, evidence and lessons stay. The Monitor shows the move, the changed files and the preserved place read-only, with no approval button. `gil_open` contracts and `gil_close` reports are JSON objects on the tool connection, and plan items name their `observation` and the major problem they belong to.

This is the explicit exploration-flow + visual-authoring + product-safety build, exposing 34 tools (`gil_revisit_apply` is gone). Storage formats stay 4–7 and existing Chains are not converted. Older approved-plan runtimes refuse exploration-marked records. Keep this runtime for exploration projects; replacing the Plugin with an older preview does not downgrade records.

General restore and Step revisit remain blocked. Closing still needs the user's approval. Windows is unchanged.

## Install or update

Follow [the installation instructions](https://github.com/hyun06000/gil/blob/main/distribution/codex/INSTALL.md), including existing registrations, direct Claude Desktop registration, old GIL hook removal and rollback boundaries. Use a fixed tag, never moving main. GitHub Source ZIP is not an installation archive.

```sh
codex plugin marketplace add https://github.com/hyun06000/gil-marketplace.git --ref v0.2.1-preview.33 --json
codex plugin add gil-companion-prototype@gil-preview-macos-arm64 --json
```

- [Installation archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.33/gil-codex-macos-arm64-0.2.1-preview.33.tar.gz): 4815761 bytes.
- SHA-256: `c3d5cf906b3a7d0ddaeb8383710c01cae8f70a926da8be1bfab045e5f3e69ee6`.

Verify size, hash, safe archive paths and executable permissions before extracting into a new private version folder. Preserve license notices. No Apple Developer ID signing or notarization is provided. If macOS blocks execution, stop; never disable Gatekeeper or remove quarantine. Hashes verify bytes, not publisher identity.

Inspect existing registrations before replacement. Do not edit installed caches. GIL installs no Host hooks. Remove only old generated GIL hooks for the requested Host through the verified Core; preserve unrelated hooks and settings. Restart the app and use a new conversation. The actual registered executable must report `gil 0.2.1-preview.33`; the tool connection must report the same version.

Read gil_context before working on an existing project. Installation does not modify or migrate projects. To return to preview.32, preserve projects and this runtime, and use official Plugin commands or the previous direct Core path. Never delete .gil or restore world files to downgrade software. Exploration projects must continue with a supporting runtime.

## Verification and provenance

- Source: `a92ecceb727628f9e4927dd2d49cb38ce3104eb7`, reviews [#346](https://github.com/hyun06000/gil/pull/346), [#347](https://github.com/hyun06000/gil/pull/347), [#348](https://github.com/hyun06000/gil/pull/348), [#349](https://github.com/hyun06000/gil/pull/349).
- [Candidate checks](https://github.com/hyun06000/gil/actions/runs/48730522398): selected-profile regression, native startup, 34 tools, new exploration contract, embedded Monitor and archive roundtrip.
- Source snapshot: 1282 files, `73003008ddee93d0b2a36abfc1f8de3666940abf6132eaefba4558d63ef69fc5`.
- Core: `fd426046a358a3055ac052ac4a99236a1e31509fb3dc2f2ea1b3bb73a6ecd731`.
- Embedded Monitor: `4dd882252d3ae9dc4bb12d492754806861efa99041367294ccb5c57de6b66a0f`.
- Receipt: `c96a78fdc32eb559e6fb5e83c86d46ff2ab98bf0fe8cd1287fde1eb8bd409e57`.
- Immutable [receipt](release.json) and [evidence](evidence) retain reviewed source-automation bytes and attribution.

Actual installation, model behavior, visible/fullscreen Monitor and fresh-Mac acceptance remain pending user field testing. Existing user installations and settings are unchanged. The original publishable:false field records build-time authority; separate publication approval is recorded in the pull request and release.

Every main change uses a pull request and required pinned-payload checks. Keep GitHub no-reply identities.

```sh
node --test checks/verify.test.mjs checks/history.test.mjs
node checks/verify.mjs
node checks/history.mjs
```

These are static integrity/history checks, not installation acceptance.
[Source](https://github.com/hyun06000/gil) · [Support](https://github.com/hyun06000/gil/blob/main/SUPPORT.md) · [Private security reporting](https://github.com/hyun06000/gil/security/advisories/new)
