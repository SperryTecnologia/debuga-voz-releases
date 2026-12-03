[Português (Brasil)](../pt-br/configuration.md) · [Back to the README](../../README.md)

# Configuration examples

> [!IMPORTANT]
> **Draft.** The installer is not released yet. Commands and paths on this page show the planned procedure and will change before the first release. Do not run them.

The files in [examples/](../../examples/) show the kind of information a Debuga Voz installation needs. All data in them is fictitious:

- Addresses use the documentation ranges `192.0.2.0/24` and `198.51.100.0/24` (RFC 5737).
- Domains use `example.com` (RFC 2606).
- Phone numbers, extensions and names are invented.
- Secrets are written as `<CHANGE-ME>` and are never filled in.

The final file format is defined by the installer and will be documented with the first release.

## What a configuration covers

| Area | Examples of settings |
|---|---|
| Company | Name, time zone, business hours, holidays |
| Extensions | Number, name, device password (generated on the server) |
| Ring groups | Members, ring order (in sequence or all at once) |
| Fallback | Extension on duty, or a warning message |
| AI call answering | On or off for the whole phone system |
| Carrier | SIP trunk, after the carrier passes acceptance testing |

Never commit a real configuration to a public repository, including your own fork of this one.
