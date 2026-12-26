# CommanderTvis/fdroid

F-Droid repository for the Android client of tereditor (`CommanderTvis/tereditor`), served by GitHub Pages at <https://commandertvis.github.io/fdroid/repo>.

## Publishing

The workflow `.github/workflows/tereditor.yml` (daily 06:00 UTC or `workflow_dispatch`) downloads `tereditor-nightly.apk` from the rolling `nightly` release. When its checksum differs from `tereditor.pin` (or on a manual run), it builds the index with `fdroidserver`, checks it, deploys it to GitHub Pages and pushes the pin. The workflow is the only writer of `tereditor.pin`. APKs and the index are never committed; the repository holds only the latest build.

`config.yml` describes the repository, `metadata/` the app. `AllowedAPKSigningKeys` is the SHA-256 of `signing/android-cert.pem` in the source repository.

## Signing key

The index is signed with `keystore.p12` (alias `repo`), from the secrets `FDROID_KEYSTORE_BASE64` and `FDROID_KEYSTORE_PASS`. It is git-ignored and must be backed up: with a new key, every user has to remove and re-add the repository, and the fingerprint in `README.md` changes.

## Verification

- Lint the workflow: `uvx --from actionlint-py actionlint`
- Build the index locally without signing: put the APK in `repo/`, then `uvx --from fdroidserver==2.4.6 fdroid update --nosign`
