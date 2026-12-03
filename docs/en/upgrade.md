[Português (Brasil)](../pt-br/upgrade.md) · [Back to the README](../../README.md)

# Updating

> [!IMPORTANT]
> **Draft.** The installer is not released yet. Commands and paths on this page show the planned procedure and will change before the first release. Do not run them.

Updates are applied by the customer on their own server. Sperry Tecnologia delivers the versions and guides the update, as agreed in the proposal.

## Planned steps

1. Read the release notes in [CHANGELOG.md](../../CHANGELOG.md). Look for steps marked **Action required**.
2. Make a backup of the server, as described for your installation. Keep it outside the server.
3. Download and verify the new release. See [Verifying packages](verify.md).
4. Apply the update at an agreed time, outside business hours.
5. Make test calls: extension to extension, and, where enabled, AI call answering.
6. If anything fails, follow [Rolling back](rollback.md).

```sh
# Illustrative. The installer does not exist yet.
sudo ./debuga-voz-install.sh --upgrade
```

## Version numbers

Releases will follow semantic versioning: `MAJOR.MINOR.PATCH`. A change in `MAJOR` may require manual steps, which the release notes will list.
