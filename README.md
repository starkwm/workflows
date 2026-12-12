# workflows

Shared GitHub Actions workflows and release scripts for Stark repositories.

This repository has no release tags; callers pin reusable workflows to a commit SHA.

## Workflows

### Lint and test

[.github/workflows/lint-and-test.yml](.github/workflows/lint-and-test.yml) runs `make lint` and `make test` on `xcode-27`.

```yaml
jobs:
  lint-and-test:
    uses: starkwm/workflows/.github/workflows/lint-and-test.yml@<commit-sha>
```

### Release Homebrew bottle

[.github/workflows/release-bottle.yml](.github/workflows/release-bottle.yml) validates a `vX.Y.Z` tag (`make lint`, `make test`, and `--version` output), builds and pours a Homebrew bottle on `xcode-27`, publishes a GitHub prerelease (`--latest=false`), and opens a formula update pull request against [starkwm/homebrew-formulae](https://github.com/starkwm/homebrew-formulae).

Prerequisites for calling repositories:

- `Makefile` with `lint` and `test` targets, and a SwiftPM executable matching the repository name.
- An existing formula in `starkwm/homebrew-formulae` matching `formula-name` (or the repository name).
- Semver tags in `vX.Y.Z` format; annotated tag messages are used as the release notes, falling back to generated notes from the previous tag.
- Releases are published as prereleases. If `HOMEBREW_TAP_APP_CLIENT_ID` is not set, the tap PR job is skipped and the tested formula remains available in the workflow artifact.

Inputs:

- `version-prefix` (required): expected executable `--version` output before the space and version tag (for example, `swm version`).
- `formula-name` (optional): Homebrew formula name; defaults to the calling repository name.

Secrets and variables:

- `vars.HOMEBREW_TAP_APP_CLIENT_ID` (optional): GitHub App client ID used to open tap PRs. When unset, the tap PR job is skipped.
- `secrets.HOMEBREW_TAP_APP_PRIVATE_KEY` (optional): GitHub App private key for updating `starkwm/homebrew-formulae`.

```yaml
jobs:
  release:
    permissions:
      contents: write
    uses: starkwm/workflows/.github/workflows/release-bottle.yml@<commit-sha>
    with:
      version-prefix: swm version
    secrets:
      HOMEBREW_TAP_APP_PRIVATE_KEY: ${{ secrets.HOMEBREW_TAP_APP_PRIVATE_KEY }}
```

## Scripts

- [build-release-bottle.sh](scripts/build-release-bottle.sh): builds and pours the release bottle and generates the updated formula.
- [publish-release.sh](scripts/publish-release.sh): uploads the verified bottle and publishes the GitHub prerelease.
- [open-tap-pr.sh](scripts/open-tap-pr.sh): commits the updated formula and opens a pull request in `starkwm/homebrew-formulae`.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
