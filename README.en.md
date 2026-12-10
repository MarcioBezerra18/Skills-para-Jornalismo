# Journalism Skills — Journalism & Newsroom Plugin

> **Developed by journalist and AI Engineering student, Marcio Bezerra.**

[Versão em Português (PT-BR)](README.md)

A **routing hub** for journalistic work in Brazilian Portuguese. Instead of acting as an "article generator," this plugin organizes **12 workflow guides across five phases** and decides which guide to use at each stage of the editorial process.

## Repository Structure

- [`jornalismo-redacao.skill`](jornalismo-redacao.skill) — Packaged plugin file ready to install in Claude.
- [`skills/`](skills/) — The 12 Markdown guides organized by editorial phase (in Portuguese).
- [`docs/en/outlet-context.md`](docs/en/outlet-context.md) — Configuration template for your newsroom's editorial rules (PT-BR: [`contexto-do-veiculo.md`](contexto-do-veiculo.md)).
- [`docs/en/user-guide.md`](docs/en/user-guide.md) — Full user guide covering phases, chaining workflows, and editorial rules (PT-BR: [`docs/guia-de-uso.md`](docs/guia-de-uso.md)).
- [`docs/guia-de-uso.pdf`](docs/guia-de-uso.pdf) — PDF version of the user guide (PT-BR).
- [`docs/en/how-to-install.md`](docs/en/how-to-install.md) — Step-by-step installation guide for claude.ai, Cowork, and Claude Code (PT-BR: [`docs/como-instalar.md`](docs/como-instalar.md)).
- [`LICENSE`](LICENSE) — MIT License.

## The 5 Phases and 12 Guides

1. **Reporting:** Official Gazette (*Diário Oficial*), FOIA/LAI Request, Interview Transcription.
2. **Data:** Transparency Portals, IBGE Data, Electoral Data (TSE).
3. **Verification:** Claim Verification, Source Verification, Image Verification.
4. **Writing:** Headline & Standfirst (*Título e linha fina*), Editorial Translation.
5. **Ethics & Publishing:** Publication Checklist (LGPD, right of reply, protected sources, AI disclosure).

## How to Install

See the detailed guide in [`docs/en/how-to-install.md`](docs/en/how-to-install.md).

Quick summary:
- **claude.ai / Cowork:** Go to **Customize > Plugins** and upload `jornalismo-redacao.skill` (or add via marketplace).
- **Claude Code:** Add the marketplace and install the `jornalismo-redacao` plugin.

## License

The plugin guides are derived from skills published under the **MIT** license by the *doubled* project (version 1.0.0), reorganized by workflow phase.
