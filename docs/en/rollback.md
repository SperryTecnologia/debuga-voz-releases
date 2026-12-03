[Português (Brasil)](../pt-br/rollback.md) · [Back to the README](../../README.md)

# Rolling back

> [!IMPORTANT]
> **Draft.** The installer is not released yet. Commands and paths on this page show the planned procedure and will change before the first release. Do not run them.

Every update is planned with a way back to the previous version. A rollback restores the previous release and the configuration saved before the update.

## When to roll back

- Internal calls between extensions stop working after an update.
- The phone system does not start.
- The release notes or Sperry Tecnologia advise it.

## Planned steps

1. Stop the update if it is still running, and write down what you saw.
2. Restore the previous release with the installer.
3. If the configuration is damaged, restore the backup made before the update.
4. Make test calls between extensions.
5. Tell Sperry Tecnologia what happened, through the support channel agreed in the proposal.

```sh
# Illustrative. The installer does not exist yet.
sudo ./debuga-voz-install.sh --rollback
```

A rollback is planned to keep the call history and the backup it used.
