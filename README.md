# GIL marketplace — unsigned preview

Prebuilt GIL plugin for **macOS Apple Silicon**, for Codex and Claude Desktop. No Node, npm, Cargo, Homebrew or separate Companion is needed.

Current prerelease **0.2.1-preview.35** for Apple Silicon and [Linux x86-64](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.35) with glibc 2.39 or later. Previous Mac build [preview.34](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.34).

## What changed

New projects start with Survey and Explore before planning. Self stores knowledge and memory inside the project. GIL flags potentially conflicting numbers and brings earlier verification gaps back into view. Check original evidence before revising a claim. The agent can still miss errors.

The preview exposes 36 tools. New image-report projects use format 13. Use a new folder and keep backups. Earlier previews cannot read the new records. Installation does not migrate projects. Plan and closing approval stay with the user.

General restore and Step revisit remain blocked. Closing still needs the user's approval. Windows is unchanged.

## Install or update

Follow [the installation instructions](https://github.com/hyun06000/gil/blob/main/distribution/codex/INSTALL.md), including existing registrations, direct Claude Desktop registration, old GIL hook removal and rollback boundaries. Use a fixed tag, never moving main. GitHub Source ZIP is not an installation archive.

```sh
codex plugin marketplace add https://github.com/hyun06000/gil-marketplace.git --ref v0.2.1-preview.35 --json
codex plugin add gil-companion-prototype@gil-preview-macos-arm64 --json
```

- [Installation archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.35/gil-codex-macos-arm64-0.2.1-preview.35.tar.gz): 5093062 bytes.
- SHA-256: `7bac0237704ec396588ebf48984ac398910d639a0099b8ad74e514231d33e403`.

Verify size, hash, safe archive paths and executable permissions before extracting into a new private version folder. Preserve license notices. No Apple Developer ID signing or notarization is provided. If macOS blocks execution, stop; never disable Gatekeeper or remove quarantine. Hashes verify bytes, not publisher identity.

Inspect existing registrations before replacement. Do not edit installed caches. GIL installs no Host hooks. Remove only old generated GIL hooks for the requested Host through the verified Core; preserve unrelated hooks and settings. Restart the app and use a new conversation. The actual registered executable must report `gil 0.2.1-preview.34`; the tool connection must report the same version.

Read gil_context before working on an existing project. Installation does not modify or migrate projects. To return to preview.34, preserve projects and this runtime, and use official Plugin commands or the previous direct Core path. Never delete .gil or restore world files to downgrade software. Exploration projects must continue with a supporting runtime.

## Linux x86-64

Use [the Linux archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.35/gil-linux-x64-0.2.1-preview.35.tar.gz) on glibc 2.39 or later. Verify SHA-256 `66bb9e1c7deb88d5872b978fae67bd81ad9692838614aa4fcb14172887502162` before extracting into a new folder. Follow [the Linux installation guide](https://github.com/hyun06000/gil/blob/main/distribution/linux/INSTALL-preview.md). The Linux package registers Codex for the current user.

## Verification and provenance

- Source [9c1149eed467b9791a3e8a6f26d34bceb3950f83](https://github.com/hyun06000/gil/commit/9c1149eed467b9791a3e8a6f26d34bceb3950f83) in [PR #378](https://github.com/hyun06000/gil/pull/378).
- [Mac checks](https://github.com/hyun06000/gil/actions/runs/50007242389) and [Linux checks](https://github.com/hyun06000/gil/actions/runs/50007237701).
- Source snapshot of 1320 files, `bdf9a2867a666f600200a8a6b5d4f98d7e9c05bd004018ac3b9f548be8c95437`.
- Core `033a0cdc729c56a3ebe17f37433e8723d847562e71c613f88945b485ce63a5b0`.
- Embedded Monitor `238c7c57c7f07d55aed4149494374ddff99b28cf3b1b1cb42a1b69db3e1e11c3`.
- Receipt `e3d80b3c178fd7320c9fd5449428e34ca4a2acb694c798baaab14d318189495a`.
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
