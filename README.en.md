# Journalism Skills — Journalism & Newsroom Plugin

> **Developed by journalist and AI Engineering student, Marcio Bezerra.**

[Versão em Português (PT-BR)](README.md)

**Stop asking AI to "write an article" and getting generic, unsourced, hallucination-prone copy.**

**Journalism & Newsroom** turns Claude into a **high-precision editorial assistant**, purpose-built for newsroom workflows in Brazilian Portuguese. Instead of acting as an automatic text generator, it works as an **intelligent routing hub** organizing **17 specialized guides across 5 phases** — triggering only the exact methodology needed for each stage of your reporting.

## Why Use This Plugin in Your Newsroom?

- **Journalistic rigor first:** never invent numbers, sources, or quotes. Without a confirmed primary source, the system flags *"unverified"* and points out exactly what still needs reporting.
- **Real newsroom chaining:** a story doesn't end at the headline. The plugin connects stages automatically — from the Official Gazette to Transparency Portals, then to a FOIA/LAI request, source verification, headline, and final publication checklist.
- **Zero wasted context:** instead of loading generic rules all at once, it reads only the guide required for the current task, delivering briefs, tables, drafts, and reports ready to paste into your CMS.
- **Tailored to your outlet:** configure [`docs/en/outlet-context.md`](docs/en/outlet-context.md) once, and the plugin automatically respects your character limits, quotation rules, correction policy, and AI guidelines.

## What's Included in the Complete Package

When you install this repository as a marketplace in Claude, **all skills are installed at once** (no need to hunt for or download anything separately):

1. **Core Journalism & Newsroom Skills (5 Phases / 17 Guides):**
   - **Reporting:** Official Gazette (*Diário Oficial*), FOIA/LAI Request, Interview Transcription, **Legislative Reporting (Chamber & Senate)**, and **Judiciary Reporting (DataJud, STF & STJ)**.
   - **Data:** Transparency Portals, IBGE Data, and Electoral Data (TSE).
   - **Verification:** Claim Verification, Source Verification, and Image Verification.
   - **Writing & Distribution:** Headline & Standfirst (*Título e linha fina*), Editorial Translation, **SEO, GEO & AEO** (optimization for search engines, generative AI, and answer engines), and **Distribution & Social Media** (newsletter, X/Bluesky, Instagram, and LinkedIn).
   - **Ethics & Publishing:** Publication Checklist (LGPD, right of reply, protected sources, and AI transparency) and **Newsroom AI Policy & Responsible Use (AJOR)**.
2. **AI Text Humanization Suite ([`skills/humanizar-texto-ia/`](skills/humanizar-texto-ia/)):**
   - Complete guide to removing AI writing tics in Brazilian Portuguese ([`skills/humanizar-texto-ia.md`](skills/humanizar-texto-ia.md)), complete with an AI-tics dictionary (`references/vicios-ia-pt-br.md`), practical examples, and evals (`evals/`).

## Get Started in Under 2 Minutes (Single Installation)

- **Claude Code (installs everything at once):** add the `https://github.com/MarcioBezerra18/Skills-para-Jornalismo` marketplace and install the `jornalismo-redacao` plugin.
- **claude.ai / Cowork:** go to **Customize > Plugins**, click **Add > Add marketplace**, and enter `https://github.com/MarcioBezerra18/Skills-para-Jornalismo` (or upload [`jornalismo-redacao.skill`](jornalismo-redacao.skill)).

Full step-by-step instructions in [`docs/en/how-to-install.md`](docs/en/how-to-install.md).

## Repository Structure

- [`jornalismo-redacao.skill`](jornalismo-redacao.skill) — Packaged plugin file ready to install in Claude.
- [`skills/`](skills/) — The 17 Markdown guides organized by editorial phase (in Portuguese).
- [`docs/en/outlet-context.md`](docs/en/outlet-context.md) — Configuration template for your newsroom's editorial rules (PT-BR: [`contexto-do-veiculo.md`](contexto-do-veiculo.md)).
- [`docs/en/user-guide.md`](docs/en/user-guide.md) — Full user guide covering phases, chaining workflows, and editorial rules (PT-BR: [`docs/guia-de-uso.md`](docs/guia-de-uso.md)).
- [`docs/guia-de-uso.pdf`](docs/guia-de-uso.pdf) — PDF version of the user guide (PT-BR).
- [`docs/en/how-to-install.md`](docs/en/how-to-install.md) — Step-by-step installation guide for claude.ai, Cowork, and Claude Code (PT-BR: [`docs/como-instalar.md`](docs/como-instalar.md)).
- [`LICENSE`](LICENSE) — MIT License.

## License & Credits

- The core plugin guides are derived from skills published under the **MIT** license by the *doubled* project (version 1.0.0), reorganized by workflow phase.
- The AI text humanization skill ([`skills/humanizar-texto-ia/`](skills/humanizar-texto-ia/)) was incorporated under the **MIT** license from [VVerner — Humanizar texto escrito por IA](https://vverner.com/skills/humanizar-texto-ia/) (based on `blader/humanizer`).
- The newsroom AI policy skill ([`skills/politica-de-ia-ajor.md`](skills/politica-de-ia-ajor.md)) is based on the *Guia de inteligência artificial para organizações jornalísticas (AJOR, V2)*.
