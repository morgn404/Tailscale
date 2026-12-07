# CI on GitHub Actions

The workflows in `.github/workflows/` check every push to `main` and every
pull request, and build the releases.

| Workflow | Runs on | What |
|---|---|---|
| `ci.yml` | pushes to `main`, pull requests | generated code is current, `go vet`, race tests on SQLite and PostgreSQL, the console's `web/dist` matches its sources, Terraform provider acceptance tests, Helm chart lint and render, the Windows installer builds, the `.deb` and `.rpm` packages build and install, upgrade and uninstall on Debian and Fedora, cross-compiling |
| `vuln.yml` | same, plus nightly at 03:00 UTC | `govulncheck` on both modules |
| `android.yml` | same | the Go core with gomobile and a debug APK ([Android app](../guides/android.md)), kept as a run artifact |
| `release.yml` | `v*` tags | archives, Windows installers, `.deb`/`.rpm` packages, the signed Android APK, an SBOM and signed checksums on GitHub Releases; multi-arch images on `ghcr.io/morgn404/whalescale` |

Tests run on Linux only. Any workflow but `release.yml` can also be started
by hand from the repository's **Actions** tab (**Run workflow** on
`vuln.yml` and `android.yml`, **Re-run** on any run).

## Secrets

Release builds need these, under the repository's **Settings → Secrets and
variables → Actions → New repository secret**. Pull requests from forks
never see them.

- **`RELEASE_SIGNING_KEY`** (required): the release key's private half, the
  one line in the file `go run ./internal/release/tool keygen -out FILE`
  wrote. `release.yml` signs `checksums.txt` with it
  (`checksums.txt.minisig`), and the tray's updater refuses releases without
  that signature, so a release without the secret fails rather than
  shipping unsigned. Its public half is `packaging/release-key.pub` and
  `internal/release.PublicKey`. Keep a copy somewhere safe, such as a
  password manager: if it's lost, a new key means a release whose tray can't
  update itself, so people install that one by hand.
- **`ANDROID_KEYSTORE`** and **`ANDROID_KEYSTORE_PASSWORD`**: the key the
  Android APK is signed with. Make it once with
  `keytool -genkeypair -keystore whalescale.jks -alias whalescale -keyalg EC -validity 10000`
  (JDK 17; it asks for a password, which is `ANDROID_KEYSTORE_PASSWORD`),
  then use the output of `base64 -w0 whalescale.jks` as `ANDROID_KEYSTORE`.
  Without them the release goes out without `whalescale-android.apk`, and
  its notes leave out the Android row. Keep the `.jks` file and its password
  somewhere safe: Android installs an update only if it's signed with the
  same key, so a new key means everyone uninstalls the app (losing its
  sign-in) and installs it again.

GitHub Releases and the `ghcr.io` images use the workflow's own
`GITHUB_TOKEN`, so they need no secret.

## Releasing

Push a tag: `git tag v1.2.3 && git push origin v1.2.3`. `release.yml` builds
the APK first (so the checksums cover it), then everything else, and
publishes the release with [packaging/release-notes.md](../../packaging/release-notes.md)
on top of GitHub's list of changes. The image job runs alongside and tags
`1.2.3`, `1.2`, `1` and `latest`.

## Notes

- **Caches:** the Android SDK and NDK (about 3 GB) and Gradle's downloads
  are kept with `actions/cache`, so only the first run downloads them.
  Downloads in `scripts/ci/` are retried (`scripts/ci/retry.sh`).
- **Images are public?** A new `ghcr.io` package starts private. After the
  first release, make it public under the package's settings on GitHub
  (**Package settings → Change visibility**), or `docker pull` needs a login.
