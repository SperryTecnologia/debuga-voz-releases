[Português (Brasil)](../pt-br/verify.md) · [Back to the README](../../README.md)

# Verifying packages

> [!IMPORTANT]
> **Draft.** The installer is not released yet. Commands and paths on this page show the planned procedure and will change before the first release. Do not run them.

Each release will publish a `SHA256SUMS` file with the SHA-256 checksum of every file in the release, and a `SHA256SUMS.asc` file with an OpenPGP signature made with the Debuga Voz release key.

You check two things:

1. The signature proves that `SHA256SUMS` was made by Sperry Tecnologia.
2. The checksums prove that the files you downloaded are the ones in `SHA256SUMS`.

## The release key

- Public key: [keys/](../../keys/)
- Fingerprint: to be published with the first release, in three places: this repository, the customer portal and the Debuga Voz site. Install only if the three match.

## Planned commands

```sh
gpg --import keys/debuga-voz-release.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

`gpg --verify` must report a good signature from the release key. `sha256sum` must report `OK` for every file you downloaded. If either fails, do not install, and report it as described in [SECURITY.md](../../SECURITY.md).

## If the key changes

A new key is announced in [CHANGELOG.md](../../CHANGELOG.md), signed with the old key, before it is used. A key that appears without that notice must not be trusted.
