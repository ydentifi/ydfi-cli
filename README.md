# ydfi

Ydentifi provides infrastructure for authorization of exact actions and
multi-factor authentication, on a self-hosted deployment.

`ydfi` is the command-line tool a Ydentifi deployment is operated with. It
stands a deployment up, reads its certificates, generates its encryption key,
installs its license, issues enrollment invites and administers a running
server.

This repository holds the releases of `ydfi`. Its source code is not
published.

Release 1.0.1 deploys the Ydentifi server release 1.0.1:
the image `docker.io/ydentifi/ydentifi-server@sha256:7698b08368beec0e5928047d23602f625091b0339afbf56ca8850e9cfd4b6d55`, pinned by digest. `ydfi --version` names the
server image a `ydfi` deploys.

## Download

Release 1.0.1 is published at
https://github.com/ydentifi/ydfi-cli/releases/tag/v1.0.1. It holds one archive
for each platform, and each archive holds the executable `ydfi` and, beside
it, `THIRD_PARTY_NOTICES.md`, the notices of the third-party components
compiled into `ydfi`:

- macOS on Intel (amd64): `ydfi-1.0.1-darwin-amd64.tar.gz`
- macOS on Apple silicon (arm64): `ydfi-1.0.1-darwin-arm64.tar.gz`
- Linux on x86-64 (amd64): `ydfi-1.0.1-linux-amd64.tar.gz`
- Linux on ARM64 (arm64): `ydfi-1.0.1-linux-arm64.tar.gz`

Beside the archives are `SHA256SUMS`, the SHA-256 of each archive;
`SHA256SUMS.sig`, the OpenSSH signature of `SHA256SUMS` by Ydentifi; and
`ydfi-1.0.1.signature.json`, Ydentifi's full signature of the archives,
which `ydfi` itself checks.

An archive is downloaded together with the two files that verify it; for
Linux on x86-64:

```sh
base=https://github.com/ydentifi/ydfi-cli/releases/download/v1.0.1
curl -fsSLO "$base/ydfi-1.0.1-linux-amd64.tar.gz"
curl -fsSLO "$base/SHA256SUMS"
curl -fsSLO "$base/SHA256SUMS.sig"
```

## Verify

`SHA256SUMS` is checked first, against Ydentifi's signing key, with the
`ssh-keygen` of OpenSSH 8.1 or later. macOS includes it, as do Ubuntu 20.04,
Debian 11, RHEL 9 and their later releases. The key is given in an
allowed-signers file:

```sh
cat > allowed_signers <<'EOF'
ydentifi namespaces="ydentifi-cli" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBKYyM3df/K3fHs1Qcj4TK7QjHvF1H4CzuPhs9nyfW/e
EOF
ssh-keygen -Y verify -f allowed_signers -I ydentifi -n ydentifi-cli -s SHA256SUMS.sig < SHA256SUMS
```

A `SHA256SUMS` that Ydentifi signed gives `Good "ydentifi-cli" signature for
ydentifi`. The archive is then checked against `SHA256SUMS`:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

An archive that matches gives its name followed by `OK`. On Linux,
`sha256sum -c SHA256SUMS --ignore-missing` makes the same check. An archive
that fails either check is neither unpacked nor run.

Once `ydfi` runs, a later release is checked with `ydfi` itself, against the
release's full signature:
`ydfi verify cli <archive> --signature ydfi-<version>.signature.json`.

## Run

```sh
tar -xzf ydfi-1.0.1-linux-amd64.tar.gz
./ydfi --help
```

`ydfi --help` lists the command groups, and `--help` on any command gives its
own commands and flags. The documentation is at https://ydentifi.io/docs/cli.

## License

`ydfi` is licensed under the terms in [LICENSE](LICENSE). The third-party
components compiled into it are listed, with their licenses, in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
