<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/debuga-voz-hero-compact-en.svg" />
    <img src="assets/debuga-voz-hero-en.svg" alt="Debuga Voz: business phone system with an AI voice attendant that answers, identifies who is calling and routes the call. Coming soon." width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="#the-product"><b>Product</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#progress"><b>Progress</b></a> ·
  <a href="#documentation"><b>Docs</b></a> ·
  <a href="https://voz.debuga.ai"><b>voz.debuga.ai</b></a>
  <br />
  English · <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

> [!NOTE]
> **Coming soon.** Debuga Voz is not released yet. This page shows the complete product and, in [Progress](#progress), exactly what already works today. We update it as each part is proven.

## The product

**A phone system for the whole company.**<br />
Extensions, ring groups, business hours with holidays, and a fallback when nobody answers.

**An AI voice attendant, if you want one.**<br />
It answers in Portuguese, identifies who is calling (a company, an office or a person) and routes the call to the right extension. You choose: the AI answers first, or calls go straight to the extensions.

**Your server, your network.**<br />
Debuga Voz runs on your own Ubuntu server or virtual machine. Your configuration and your call data stay with you.

**Safe by default.**<br />
Outbound calls are blocked by default. Calls are not recorded or transcribed.

**Releases you can verify.**<br />
Every release will ship with SHA-256 checksums signed by Sperry Tecnologia, so you can prove that what you install is what we published.

## Download

<img src="assets/status/development-en.svg" height="22" align="absmiddle" alt="In development:" /> **Coming soon.** The first release will be published here, under **Releases**, when every item in [Progress](#progress) is done, including calls from a real carrier. Nothing half-finished will be published as a release.

Get notified:

- **On GitHub:** click **Watch** → **Custom** → **Releases** at the top of this page.
- **By email:** register your interest at [debuga.ai](https://debuga.ai).
- **For companies:** request a [technical assessment](https://voz.debuga.ai/#formulario), or try the [simulator](https://voz.debuga.ai/#simulador) in your browser.

## Progress

Updated in December 2026. Each item carries its real stage.

- [x] Extensions, internal calls and two-way audio. **Proven in pilot.**
- [x] AI voice attendant that answers, identifies who is calling and routes the call to an extension. **Proven in our internal pilot.**
- [ ] Ring groups, business hours and holidays, fallback when nobody answers. **In the lab.**
- [ ] Inbound calls from a real carrier (SIP trunk). **In validation.**
- [ ] Routing calls to mobile phones and other channels. **Planned.**
- [ ] Installer, signed packages, update and rollback. **In development.**
- [ ] Acceptance testing of the complete release. **Planned.**

Every feature and its stage: [Debuga Voz: features and stages](https://github.com/SperryTecnologia/debuga-ecosystem/blob/main/docs/en/debuga-voz.md). What changed and when: [CHANGELOG.md](CHANGELOG.md). Labels: [Status labels](https://github.com/SperryTecnologia/debuga-ecosystem/blob/main/docs/en/status-labels.md).

## Documentation

The guides are drafts. They show how installation will work, and they will be finished with the first release.

| You want to | Read |
|---|---|
| Install Debuga Voz on your own Ubuntu server | [Installation](docs/en/install.md) |
| Move to a newer version | [Updating](docs/en/upgrade.md) |
| Go back to the previous version | [Rolling back](docs/en/rollback.md) |
| Check that a package really comes from Sperry Tecnologia | [Verifying packages](docs/en/verify.md) |
| See a configuration without real data | [Configuration examples](docs/en/configuration.md) |
| Know what is public, what is in the customer portal and what is never published | [Public repository and portal](docs/en/portal.md) |
| Report a vulnerability | [SECURITY.md](SECURITY.md) |

## Source code and license

Debuga Voz is proprietary software, and its source code is private. This repository publishes what you need to install, update, roll back and verify it. It never holds product code, AI configuration, credentials or customer data.

The documents here are public documentation of Sperry Tecnologia, all rights reserved. The terms of use of the releases will be published with the first release.

<p align="center">
  <sub>Debuga™ is a brand of <a href="https://github.com/SperryTecnologia">Sperry Tecnologia</a> · Porto Alegre, Brazil · <a href="https://www.sperrytecnologia.com.br">sperrytecnologia.com.br</a></sub>
</p>
