# Skills para Jornalismo — Plugin Jornalismo e Redação

> **Desenvolvido pelo jornalista e estudante de Engenharia de IA, Marcio Bezerra.**

[English Version (EN)](README.en.md)

**Pare de pedir para a IA "escrever uma matéria" e receber texto genérico, sem fonte e cheio de alucinações.**

O **Jornalismo e Redação** transforma o Claude em um **assistente editorial de alta precisão**, desenhado especificamente para a rotina das redações em português do Brasil. Em vez de um gerador automático de textos, ele funciona como uma **central inteligente de roteamento** que organiza **17 guias especializados em 5 fases** — acionando apenas a metodologia certa para cada etapa da sua apuração.

## Por que usar este plugin na sua redação?

- **Rigor jornalístico acima de tudo:** nada de inventar números, fontes ou declarações. Se não há fonte primária confirmada, o sistema sinaliza *"não verificado"* e aponta exatamente o que falta apurar.
- **Encadeamento real de redação:** uma pauta não termina no título. O plugin conecta etapas automaticamente — do Diário Oficial ao Portal da Transparência, daí para um pedido de LAI, checagem de fontes, título e checklist final de publicação.
- **Zero desperdício de contexto:** em vez de carregar regras genéricas de uma vez, ele lê apenas o guia necessário para a tarefa do momento, entregando fichas, tabelas, minutas e relatórios prontos para colar no seu CMS.
- **A cara do seu veículo:** configure uma única vez o arquivo [`contexto-do-veiculo.md`](contexto-do-veiculo.md) e o plugin passa a respeitar os limites de caracteres, uso de aspas, política de correção e diretrizes de IA da sua redação.

## O que vem no pacote completo

Ao instalar este repositório como marketplace no Claude, **todas as habilidades são instaladas de uma vez** (sem precisar descobrir ou baixar nada separado):

1. **Skills Principais de Jornalismo e Redação (5 Fases / 17 Guias):**
   - **Apuração:** Diário Oficial, Pedido de LAI, Transcrição de entrevista, **Jornalismo Legislativo (Câmara e Senado)** e **Jornalismo Judiciário (DataJud, STF e STJ)**.
   - **Dados:** Portais de transparência, Dados do IBGE e Dados eleitorais (TSE).
   - **Verificação:** Verificação de claim, Verificação de fonte e Verificação de imagem.
   - **Redação e Distribuição:** Título e linha fina, Tradução editorial, **SEO, GEO e AEO** (otimização para buscadores, IA generativa e motores de resposta) e **Distribuição e Redes Sociais** (newsletter, X/Bluesky, Instagram e LinkedIn).
   - **Ética e publicação:** Checklist de publicação (LGPD, direito de resposta, fonte protegida e transparência no uso de IA) e **Política e Uso Responsável de IA (AJOR)**.
2. **Grupo de Humanização de Textos de IA ([`skills/humanizar-texto-ia/`](skills/humanizar-texto-ia/)):**
   - Guia completo para remover vícios de linguagem de IA em português do Brasil ([`skills/humanizar-texto-ia.md`](skills/humanizar-texto-ia.md)), acompanhado de dicionário de vícios (`references/vicios-ia-pt-br.md`), exemplos práticos e testes (`evals/`).

## Comece em menos de 2 minutos (Instalação Única)

- **Claude Code (instala tudo de uma vez):** adicione o marketplace `https://github.com/MarcioBezerra18/Skills-para-Jornalismo` e instale o plugin `jornalismo-redacao`.
- **claude.ai / Cowork:** acesse **Customize > Plugins**, clique em **Add > Add marketplace** e informe `https://github.com/MarcioBezerra18/Skills-para-Jornalismo` (ou envie o arquivo [`jornalismo-redacao.skill`](jornalismo-redacao.skill)).

Passo a passo completo em [`docs/como-instalar.md`](docs/como-instalar.md).

## Estrutura do Repositório

- [`jornalismo-redacao.skill`](jornalismo-redacao.skill) — Arquivo do plugin pronto para instalação no Claude.
- [`skills/`](skills/) — Os 12 guias em Markdown organizados por fase editorial.
- [`contexto-do-veiculo.md`](contexto-do-veiculo.md) — Modelo de configuração para as regras da sua redação.
- [`docs/guia-de-uso.md`](docs/guia-de-uso.md) — Guia completo de uso, fases, encadeamentos e regras editoriais.
- [`docs/guia-de-uso.pdf`](docs/guia-de-uso.pdf) — Versão em PDF do guia de uso.
- [`docs/como-instalar.md`](docs/como-instalar.md) — Passo a passo para instalar o plugin no claude.ai, Cowork e Claude Code.
- [`LICENSE`](LICENSE) — Licença MIT do projeto.

## Licença e Créditos

- Os guias principais do plugin derivam de skills publicadas sob licença **MIT** pelo projeto *doubled* (versão 1.0.0), reorganizadas por fase de trabalho.
- A skill de humanização de textos ([`skills/humanizar-texto-ia/`](skills/humanizar-texto-ia/)) foi incorporada sob licença **MIT** a partir de [VVerner — Humanizar texto escrito por IA](https://vverner.com/skills/humanizar-texto-ia/) (baseada em `blader/humanizer`).
- A skill de política e uso responsável de IA ([`skills/politica-de-ia-ajor.md`](skills/politica-de-ia-ajor.md)) tem como referência o *Guia de inteligência artificial para organizações jornalísticas (AJOR, V2)*.
