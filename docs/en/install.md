[Português (Brasil)](../pt-br/install.md) · [Back to the README](../../README.md)

# Installation

> [!IMPORTANT]
> **Draft.** The installer is not released yet. Commands and paths on this page show the planned procedure and will change before the first release. Do not run them.

Debuga Voz runs on your own Ubuntu server or virtual machine. There will be two ways to install it:

- **Lab and study.** Anyone downloads the release from this repository and installs it on a test server, following this guide.
- **Company deployment (Debuga Voz Local).** Installed in the company network after a technical assessment by Sperry Tecnologia, with support as agreed in the proposal.

## Before you start

- A dedicated Ubuntu server or virtual machine. Supported versions and sizing: to be published with the first release.
- Administrator access (`sudo`) on that server.
- The release key fingerprint, checked as described in [Verifying packages](verify.md).

## Planned steps

1. Download the installer and the `SHA256SUMS` and `SHA256SUMS.asc` files of the release.
2. Verify the signature and the checksums. See [Verifying packages](verify.md).
3. Run the installer. Company deployments also enter the access code issued in the customer portal.
4. Fill in the configuration. See [Configuration examples](configuration.md).
5. Make test calls between extensions before connecting any carrier.

```sh
# Illustrative. The installer does not exist yet.
sha256sum --check --ignore-missing SHA256SUMS
sudo ./debuga-voz-install.sh
```

## What the installer will not do

- It will not send your configuration, call data or credentials to the public repository.
- It will not open outbound calling. Outbound calls are blocked by default.
- It will not record or transcribe calls. Debuga Voz does not record audio or keep transcripts today.
