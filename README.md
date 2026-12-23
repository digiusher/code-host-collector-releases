# DigiUsher Code Host Collector releases

The DigiUsher Code Host Collector runs in your CI. It reads the pull requests, commits, git notes
and CI data of the repository it runs in and sends them to DigiUsher. The Code hosts tab of the AI
coding connector in DigiUsher gives the setup for your CI system, with the version to pin.

This repository holds each release of the collector in two forms:

- The GitHub Action, `action.yml`. It takes no inputs and runs the collector image by digest. Pin
  it by the commit in the release notes, never by a tag or a branch.
- The binaries for Linux, amd64 and arm64, attached to each release, for a CI system that runs
  without Docker. The binary needs git 2.31 or newer on the `PATH`.

The image is `ghcr.io/digiusher/code-host-collector`. The notes of each release give its digest.

Releases use exact versions of the form `v<major>.<minor>.<patch>`. There is no `latest` tag.

## Verify a download

Each release has two binaries (`code-host-collector_linux_amd64` and
`code-host-collector_linux_arm64`), `checksums.txt` and `checksums.txt.sigstore.json`, the cosign
signature bundle of `checksums.txt`.

Check the signature with cosign v3 or later, then the checksum of the binary you downloaded:

```sh
cosign verify-blob \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/digiusher/code-host-collector/.github/workflows/build.yml@refs/tags/<tag>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  checksums.txt
sha256sum --check --ignore-missing checksums.txt
```

Check the signature of the image the same way, with the digest from the release notes:

```sh
cosign verify \
  --certificate-identity "https://github.com/digiusher/code-host-collector/.github/workflows/build.yml@refs/tags/<tag>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/digiusher/code-host-collector@sha256:<digest>
```

The signer is the build workflow of the collector's source repository, at the tag of the release.
