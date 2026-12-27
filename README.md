# GIL marketplace — unsigned preview

Prebuilt GIL plugin for **macOS Apple Silicon**, for Codex and Claude Desktop. No Node, npm, Cargo, Homebrew or separate Companion is needed.

Current prerelease **0.2.1-preview.37** for Apple Silicon and [Linux x86-64](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.37) with glibc 2.39 or later. Previous Mac build [preview.35](https://github.com/hyun06000/gil-marketplace/releases/tag/v0.2.1-preview.35).

## What changed

Self carries key evidence, competing explanations and unresolved goals into the next cycle. You can trace decisions back to their sources. Check original evidence before revising a claim. The agent can still miss errors.

The preview exposes 36 tools. New image-report projects use format 13. Use a new folder and keep backups. Builds without format 13 support cannot read these records. Installation does not migrate projects. Plan and closing approval stay with the user.

Windows is distributed separately through the Microsoft Store.

## Install or update

Follow [the installation instructions](https://github.com/hyun06000/gil/blob/main/distribution/codex/INSTALL.md), including existing registrations, direct Claude Desktop registration, old GIL hook removal and rollback boundaries. Use a fixed tag, never moving main. GitHub Source ZIP is not an installation archive.

```sh
codex plugin marketplace add https://github.com/hyun06000/gil-marketplace.git --ref v0.2.1-preview.37 --json
codex plugin add gil-companion-prototype@gil-preview-macos-arm64 --json
```

- [Installation archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.37/gil-codex-macos-arm64-0.2.1-preview.37.tar.gz): 5179523 bytes.
- SHA-256: `f5043c2c0e6e5059dca5b90abd61f62677613fa771223ec7966adad9307bb5b8`.

Verify size, hash, safe archive paths and executable permissions before extracting into a new private version folder. Preserve license notices. No Apple Developer ID signing or notarization is provided. If macOS blocks execution, stop; never disable Gatekeeper or remove quarantine. Hashes verify bytes, not publisher identity.

Inspect existing registrations before replacement. Do not edit installed caches. GIL installs no Host hooks. Remove only old generated GIL hooks for the requested Host through the verified Core; preserve unrelated hooks and settings. Restart the app and use a new conversation. The actual registered executable must report `gil 0.2.1-preview.37`; the tool connection must report the same version.

Read gil_context before working on an existing project. Installation does not modify or migrate projects. To return to preview.35, preserve projects and this runtime, and use official Plugin commands or the previous direct Core path. Never delete .gil or restore world files to downgrade software. Exploration projects must continue with a supporting runtime.

## Linux x86-64

Use [the Linux archive](https://github.com/hyun06000/gil-marketplace/releases/download/v0.2.1-preview.37/gil-linux-x64-0.2.1-preview.37.tar.gz) on glibc 2.39 or later. Verify SHA-256 `39adc35a60cea1cb20460d8f8b58591fe61c9ac5f45ee8fa1ab3b4a3016c0599` before extracting into a new folder. Follow [the Linux installation guide](https://github.com/hyun06000/gil/blob/main/distribution/linux/INSTALL-preview.md). The Linux package registers Codex for the current user.

## Verification and provenance

- [Source commit 460f0c8979b80cdf63de2c91d7a69c880071fe54](https://github.com/hyun06000/gil/commit/460f0c8979b80cdf63de2c91d7a69c880071fe54) built on [#382](https://github.com/hyun06000/gil/pull/382).
- [Mac checks](https://github.com/hyun06000/gil/actions/runs/52110214132) and [Linux checks](https://github.com/hyun06000/gil/actions/runs/52110212370).
- Source snapshot of 1322 files, `1f07621757600ec08fb25a49c7bc8b8ce6468473123c3ba65bbbc32cd4cd2aa2`.
- Mac Core `412787b627fdc3e454e8332ccc436b2392a329d4d1eb7f2cbf9cebe95426e9cf`.
- Linux Core `9e93cd8a64cef010f8d232b78d205fc924911ffd2bd9146245260650fb370383`.
- Embedded Monitor `238c7c57c7f07d55aed4149494374ddff99b28cf3b1b1cb42a1b69db3e1e11c3`.
- Mac receipt `1111ec24a91f30e3d4857b12e563304e7933358218a754eb6c85347ffdce02a8`.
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
