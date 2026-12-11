# Fork guide

This repository is a fork of [kunkka19xx/look](https://github.com/kunkka19xx/look). `main` carries the fork's changes on top of upstream and publishes its own macOS releases. Everything else about building, testing and contributing is in [DEVELOPMENT.md](DEVELOPMENT.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Branches and upstream

- `main` diverges from upstream, so GitHub's fork sync cannot fast-forward it. Bring upstream in with a merge commit (`git fetch https://github.com/kunkka19xx/look.git main` then `git merge FETCH_HEAD`). Never rebase or force-push `main`.
- This file exists only in the fork. Send changes upstream from a branch cut from upstream `main` that contains the change alone, without this file, and open the pull request against `kunkka19xx/look`.
- GitHub Actions are disabled on the fork. The upstream workflows release on every `v*` tag, and they would attach unsigned builds with the same asset names as the manual release below.

## Releasing

Releases are built and published by hand on an Apple silicon Mac. Only the arm64 macOS asset is published.

1. Pick the version `<upstream version>.<fork build>`, for example `0.7.6.1` for the first fork build on top of upstream 0.7.6. Keep it numeric: the build stamps it into the app bundle's version fields, and the in-app update checker compares versions numerically, so it still reports a newer upstream release.
2. Build from a clean checkout of the commit being released. The script needs the Rust nightly toolchain (`rustup toolchain install nightly --profile minimal`):
   ```bash
   ./scripts/build-release.sh <version>
   ```
   It writes `dist/Look-<version>-macOS.zip` and `dist/Look-<version>-manifest.txt`. The app it packs is `.build/release-macos/DerivedData/Build/Products/Release/Look.app`.
3. Sign and notarize that app with the `/apple-notarize-app` skill. Only the user can invoke it, so ask them to run it on the built app. It signs with hardened runtime and must keep the entitlements from `apps/macos/look-app/Look.entitlements` (sign with `--entitlements`), because a re-sign drops them and Look then loses Apple Events, Calendar and Contacts access without a prompt. It produces a stapled, notarized zip.
4. Replace `dist/Look-<version>-macOS.zip` with the stapled zip and rewrite the manifest's `sha256=` line to match it.
5. Tag the released commit and publish:
   ```bash
   git tag v<version> <commit> && git push origin v<version>
   gh release create v<version> --repo alexgorbatchev/look --verify-tag \
     --title "Look <version>" --notes-file <notes> \
     dist/Look-<version>-macOS.zip dist/Look-<version>-manifest.txt
   ```
   Write the notes as a `## Summary` of what the fork adds over the upstream version it is built on.
6. Download the published zip into an empty directory, check its SHA-256 against the manifest, and run `xcrun stapler validate` and `spctl --assess --type execute` on the extracted app.

### Keep personal details out

This repository and its releases are public. Keep the signer's identity and machine out of everything you publish: files, commit messages, tags, release notes, pull requests and comments.

- Never write the Apple ID, team ID, signing identity name or certificate fingerprint, notary keychain profile, app-specific password, or any credential source.
- Never write usernames, home directories, absolute local paths, hostnames, or the names of other machines and private repositories.
- Do not attach or paste notarization logs, submission IDs, or `codesign`/`spctl` output. Say only that the build is signed, notarized and stapled.
- The Developer ID signature inside the published app names its signer. That is how Gatekeeper works and is expected; do not repeat it in text.
