# GIL marketplace — unsigned preview

Prebuilt GIL for **macOS Apple Silicon**, for Codex and Claude Desktop. No Node, npm, Cargo, Homebrew or separate Companion is needed.

Current prerelease: **0.2.1-preview.34**. Previous build: [preview.33](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.33).

## What changed

After a failed Step-level Outcome, the reflection can now keep the world and go forward: with `carry_forward` the files the failed Verify left stay, and a new Hypothesis opens on them. Going back with `gil_revisit` still works as in preview.33, without waiting for a person; Cycle- and Chain-level going back are unchanged.

A new project can begin with a Survey (ask the user what they know of the given data and code) and an Explore (read and run the world) before the Interview, only when the user asks for it (`gil_start` with `begin_with: survey`). Without it a project starts with an Interview as before. The Monitor draws Survey and Explore as distinct boundaries, and its "to the approval screen" button now selects the node waiting for approval before opening the panel. In a later proposal of an approved plan, scope and items may be left out and are kept as approved.

This is the explicit exploration-flow + world-cycles + visual-authoring + product-safety build, exposing the same 34 tools as preview.33 (`gil_start` gains the optional `begin_with`). Storage formats stay 4–7 and existing Chains are not converted. Older approved-plan runtimes refuse exploration-marked records, and preview.33 may refuse records that carried a failure forward or began with a Survey (not pair-tested). Keep this runtime for such projects; replacing the Plugin with an older preview does not downgrade records.

General restore and Step revisit remain blocked. Closing still needs the user's approval. Windows is unchanged.

## Install or update

Follow [the installation instructions](https://github.com/hyun06000/gil/blob/main/distribution/codex/INSTALL.md), including existing registrations, direct Claude Desktop registration, old GIL hook removal and rollback boundaries. Use a fixed tag, never moving main. GitHub Source ZIP is not an installation archive.

```sh
codex plugin marketplace add https://github.com/hyun06000/gil-marketplace.git --ref v0.2.1-preview.34 --json
codex plugin add gil-companion-prototype@gil-preview-macos-arm64 --json
```

- [Installation archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.34/gil-codex-macos-arm64-0.2.1-preview.34.tar.gz): 4609067 bytes.
- SHA-256: `297529a2bc854d0bb36863355084e9e91bfbfa74b5888030c5c52e23381c5c0b`.

Verify size, hash, safe archive paths and executable permissions before extracting into a new private version folder. Preserve license notices. No Apple Developer ID signing or notarization is provided. If macOS blocks execution, stop; never disable Gatekeeper or remove quarantine. Hashes verify bytes, not publisher identity.

Inspect existing registrations before replacement. Do not edit installed caches. GIL installs no Host hooks. Remove only old generated GIL hooks for the requested Host through the verified Core; preserve unrelated hooks and settings. Restart the app and use a new conversation. The actual registered executable must report `gil 0.2.1-preview.34`; the tool connection must report the same version.

Read gil_context before working on an existing project. Installation does not modify or migrate projects. To return to preview.33, preserve projects and this runtime, and use official Plugin commands or the previous direct Core path. Never delete .gil or restore world files to downgrade software. Exploration projects must continue with a supporting runtime.

## Verification and provenance

- Source: `cca60f41112d44a0cf8cf43918bca19b9a518ef5`, reviews [#359](https://github.com/hyun06000/gil/pull/359), [#360](https://github.com/hyun06000/gil/pull/360), [#366](https://github.com/hyun06000/gil/pull/366), [#367](https://github.com/hyun06000/gil/pull/367), [#368](https://github.com/hyun06000/gil/pull/368), [#369](https://github.com/hyun06000/gil/pull/369).
- [Candidate checks](https://github.com/hyun06000/gil/actions/runs/49084255616): selected-profile regression, native startup, 34 tools, new exploration contract, embedded Monitor and archive roundtrip.
- Source snapshot: 1294 files, `734ae9a8cbbd96e7353bef6e1d795ff9603de2ab4c90a7ccec297bef33747a82`.
- Core: `154734e6342d6c4e10b93660284821627866393b7cc647e8e54dcbc8ae933d4b`.
- Embedded Monitor: `7ad9dea43fe54a87ed9461e170264f1089004d95b75c313644335cbe4196a204`.
- Receipt: `e140f6ba039b7658e5cd962f6b3a7bec1c55519f02f91a991107ee75c25c243b`.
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
