# Journalism Skills — Journalism & Newsroom Plugin

> **Developed by journalist and AI Engineering student, Marcio Bezerra.**

[Versão em Português (PT-BR)](README.md)

**Stop asking AI to "write an article" and getting generic, unsourced, hallucination-prone copy.**

**Journalism & Newsroom** turns Claude into a **high-precision editorial assistant**, purpose-built for newsroom workflows in Brazilian Portuguese. Instead of acting as an automatic text generator, it works as an **intelligent routing hub** organizing **12 specialized guides across 5 phases** — triggering only the exact methodology needed for each stage of your reporting.

## Why Use This Plugin in Your Newsroom?

- **Journalistic rigor first:** never invent numbers, sources, or quotes. Without a confirmed primary source, the system flags *"unverified"* and points out exactly what still needs reporting.
- **Real newsroom chaining:** a story doesn't end at the headline. The plugin connects stages automatically — from the Official Gazette to Transparency Portals, then to a FOIA/LAI request, source verification, headline, and final publication checklist.
- **Zero wasted context:** instead of loading generic rules all at once, it reads only the guide required for the current task, delivering briefs, tables, drafts, and reports ready to paste into your CMS.
- **Tailored to your outlet:** configure [`docs/en/outlet-context.md`](docs/en/outlet-context.md) once, and the plugin automatically respects your character limits, quotation rules, correction policy, and AI guidelines.

## The 5 Editorial Workflow Phases (12 Guides)

1. **Reporting:** Official Gazette (*Diário Oficial*), FOIA/LAI Request, and Interview Transcription.
2. **Data:** Transparency Portals, IBGE Data, and Electoral Data (TSE).
3. **Verification:** Claim Verification, Source Verification, and Image Verification.
4. **Writing:** Headline & Standfirst (*Título e linha fina*), Editorial Translation, **SEO, GEO & AEO** (optimization for search engines, generative AI, and answer engines), and **AI Text Humanization** (removing AI writing tics in pt-BR).
5. **Ethics & Publishing:** Publication Checklist (LGPD, right of reply, protected sources, and AI transparency).

## Get Started in Under 2 Minutes

- **claude.ai / Cowork:** go to **Customize > Plugins** and upload [`jornalismo-redacao.skill`](jornalismo-redacao.skill) (or add via marketplace).
- **Claude Code:** add the `MarcioBezerra18/Skills-para-Jornalismo` marketplace and install the `jornalismo-redacao` plugin.

Full step-by-step instructions in [`docs/en/how-to-install.md`](docs/en/how-to-install.md).

## Repository Structure

- [`jornalismo-redacao.skill`](jornalismo-redacao.skill) — Packaged plugin file ready to install in Claude.
- [`skills/`](skills/) — The 12 Markdown guides organized by editorial phase (in Portuguese).
- [`docs/en/outlet-context.md`](docs/en/outlet-context.md) — Configuration template for your newsroom's editorial rules (PT-BR: [`contexto-do-veiculo.md`](contexto-do-veiculo.md)).
- [`docs/en/user-guide.md`](docs/en/user-guide.md) — Full user guide covering phases, chaining workflows, and editorial rules (PT-BR: [`docs/guia-de-uso.md`](docs/guia-de-uso.md)).
- [`docs/guia-de-uso.pdf`](docs/guia-de-uso.pdf) — PDF version of the user guide (PT-BR).
- [`docs/en/how-to-install.md`](docs/en/how-to-install.md) — Step-by-step installation guide for claude.ai, Cowork, and Claude Code (PT-BR: [`docs/como-instalar.md`](docs/como-instalar.md)).
- [`LICENSE`](LICENSE) — MIT License.

## License

The plugin guides are derived from skills published under the **MIT** license by the *doubled* project (version 1.0.0), reorganized by workflow phase.
