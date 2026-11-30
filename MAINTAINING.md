# Maintaining public-commander

TLDR: the public home of Commander releases. The source is private; this repo only builds and
publishes.

- **Releases:** `.github/workflows/release.yml` (workflow_dispatch with `tag`) checks out the
  private source at that tag (secret `SOURCE_TOKEN`, read-only), runs fmt/clippy/tests, builds
  5 targets (Windows x64/arm64, Linux x64, macOS x64/arm64) and publishes binaries and
  installers (.exe, .msi, .deb, .rpm, .AppImage, .dmg) plus LICENSE.txt and
  THIRD-PARTY-NOTICES.txt. Installers contain the app only.
- **Plugins** are not built here: they live and release at github.com/tantanu1/commander-plugins,
  and the signed registry is github.com/tantanu1/commander-plugin-registry.
- **Flow per release:** the source repo bumps its version and pushes tag `vX.Y.Z`, then
  `gh workflow run release -R tantanu1/public-commander -f tag=vX.Y.Z`. A failed tag is left as
  is; the fix ships as the next patch.
- **Security:** no pull_request triggers (secrets must never reach fork code); no Actions cache
  (it could leak build output of the private source); actions pinned by commit SHA.
- **The update check** in Commander reads this repo's latest release, so keep the newest
  release marked Latest.
