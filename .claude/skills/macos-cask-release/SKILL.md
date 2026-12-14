---
name: macos-cask-release
description: Use when building, signing, notarizing, validating, publishing, or tap-rendering macOS Homebrew Cask DMG releases for this Swift project, including Apple Developer ID signing, scripts/build-homebrew-cask-release.sh, scripts/render-homebrew-cask.sh, and release:homebrew-cask-local.
---

## Required Email Privacy Check

Follow the **Git Email Privacy Gate** in the repository-root `AGENTS.md` before
any commit, tag, or push in this workflow, including delegated operations and
release/tap checkouts. Recheck the final staged snapshot and commit message,
verify raw author/committer/tagger metadata, and scan every outgoing ref's history
before pushing. A private-address match or incomplete check blocks the Git
operation; automatic/non-blocking workflow steps do not waive this gate.

# macOS Cask Release

Use this skill for Cask releases installed with:

```bash
brew tap user/tap
brew install --cask s3-gateway
```

Use `.claude/skills/homebrew-release/SKILL.md` for unsigned Formula tarballs.

## Credential Policy

- Keep Apple certificate material local.
- Never print, paste, commit, or summarize Apple passwords, app-specific
  passwords, private keys, `.p12` contents, or password-manager secret values.
- It is safe to mention secret key names such as `APPLE_SIGNING_IDENTITY`,
  `APPLE_ID`, `APPLE_PASSWORD`, and `APPLE_TEAM_ID`.
- Prefer `kinko exec --env ...` for commands that need secrets.

Required environment variables for real builds:

- `APPLE_SIGNING_IDENTITY`
- `APPLE_ID`
- `APPLE_PASSWORD`
- `APPLE_TEAM_ID`

## Local Workflow

Check version alignment:

```bash
version="$(tr -d '[:space:]' < VERSION)"
swift run s3-gateway --version | tail -n 1 | grep -Fx "$version"
```

Check the release plan:

```bash
mise run build:homebrew-cask -- --dry-run darwin-arm64 darwin-x64
```

Build signed, notarized, and stapled DMGs:

```bash
kinko exec --env APPLE_SIGNING_IDENTITY,APPLE_ID,APPLE_PASSWORD,APPLE_TEAM_ID -- \
  mise run build:homebrew-cask -- darwin-arm64 darwin-x64
```

Expected outputs:

```text
dist/homebrew-cask/s3-gateway-<version>-darwin-arm64.dmg
dist/homebrew-cask/s3-gateway-<version>-darwin-x64.dmg
```

Validate:

```bash
version="$(tr -d '[:space:]' < VERSION)"
/Applications/Xcode.app/Contents/Developer/usr/bin/stapler validate "dist/homebrew-cask/s3-gateway-${version}-darwin-arm64.dmg"
/Applications/Xcode.app/Contents/Developer/usr/bin/stapler validate "dist/homebrew-cask/s3-gateway-${version}-darwin-x64.dmg"
spctl --assess --type open --context context:primary-signature --verbose=4 "dist/homebrew-cask/s3-gateway-${version}-darwin-arm64.dmg"
spctl --assess --type open --context context:primary-signature --verbose=4 "dist/homebrew-cask/s3-gateway-${version}-darwin-x64.dmg"
```

## Inner `.app` Bundle Stapling and Gatekeeper Notes

- **If the DMG packages a `.app` bundle**: Notarize and staple the `.app` bundle directly (`ditto -c -k --keepParent` -> `notarytool submit --wait` -> `stapler staple <App>.app`) **before** creating, signing, notarizing, and stapling the `.dmg`. Homebrew Cask copies the `.app` out of the `.dmg` and discards the `.dmg`; an unstapled `.app` can be rejected on other Macs as `Unnotarized Developer ID`. Validate the mounted inner `.app` with `stapler validate`, `spctl --assess --type execute --verbose=4`, and `syspolicy_check distribution`.
- **Standalone macOS Formula binaries**: When distributing macOS Mach-O binaries via a Homebrew Formula `.tar.gz`, sign them with Developer ID (`--options runtime --timestamp`) and notarize a temporary zip via `notarytool submit --wait` before archiving, otherwise macOS Gatekeeper flags them on other Macs.
- **Cached Gatekeeper rejection (`syspolicyd`)**: If a Mac previously attempted to launch an unstapled or unnotarized build, `syspolicyd` may reuse that cached rejection on an in-place upgrade. Replacing the installed `.app` with a fresh copy from the notarized `.dmg` (or `brew uninstall --cask` followed by a fresh install) clears the cached verdict.

## Tagged Release

For a pushed `v<version>` tag:

```bash
kinko exec --env APPLE_SIGNING_IDENTITY,APPLE_ID,APPLE_PASSWORD,APPLE_TEAM_ID -- \
  mise run release:homebrew-cask-local -- v<version>
```

The wrapper checks the local and remote tag, verifies `VERSION`, uploads both
DMGs to `user/repo`, and renders
`../homebrew-tap/Casks/s3-gateway.rb`.

After reviewing the rendered tap Cask:

```bash
cd ../homebrew-tap
git add Casks/s3-gateway.rb README.md
git diff --staged --stat
git commit -m "chore: release s3-gateway <version>"
git push origin main
```

## Tap Verification

```bash
brew fetch --cask user/tap/s3-gateway
HOMEBREW_NO_GITHUB_API=1 brew audit --cask user/tap/s3-gateway
```

If `brew audit --online` fails with local GitHub credential errors, use
`HOMEBREW_NO_GITHUB_API=1` and report that online audit was blocked by local
credentials, not the Cask syntax.

## Tap API Metadata Gate

After pushing the tap Cask, require the tap's `update-api-metadata.yml`
workflow to succeed for that commit. Derive the GitHub tap repository from
`user/tap`, wait for the matching workflow run, then
verify `api/cask/s3-gateway.json` from GitHub
Raw. The JSON release is incomplete unless `.version` equals the release
version and `.ruby_source_checksum.sha256` equals the SHA-256 of the committed
Cask Ruby file.
