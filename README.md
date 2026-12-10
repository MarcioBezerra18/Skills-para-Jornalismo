# Skills para Jornalismo — Plugin Jornalismo e Redação

> **Desenvolvido pelo jornalista e estudante de Engenharia de IA, Marcio Bezerra.**

[English Version (EN)](README.en.md)

Central de roteamento para o trabalho jornalístico em português do Brasil. Em vez de funcionar como um "gerador de matérias", o plugin organiza **12 guias de trabalho em cinco fases** e decide qual guia usar em cada etapa do fluxo editorial.

## Estrutura do Repositório

- [`jornalismo-redacao.skill`](jornalismo-redacao.skill) — Arquivo do plugin pronto para instalação no Claude.
- [`skills/`](skills/) — Os 12 guias em Markdown organizados por fase editorial.
- [`contexto-do-veiculo.md`](contexto-do-veiculo.md) — Modelo de configuração para as regras da sua redação.
- [`docs/guia-de-uso.md`](docs/guia-de-uso.md) — Guia completo de uso, fases, encadeamentos e regras editoriais.
- [`docs/guia-de-uso.pdf`](docs/guia-de-uso.pdf) — Versão em PDF do guia de uso.
- [`docs/como-instalar.md`](docs/como-instalar.md) — Passo a passo para instalar o plugin no claude.ai, Cowork e Claude Code.
- [`LICENSE`](LICENSE) — Licença MIT do projeto.

## As 5 Fases e os 12 Guias

1. **Apuração:** Diário Oficial, Pedido de LAI, Transcrição de entrevista.
2. **Dados:** Portais de transparência, Dados do IBGE, Dados eleitorais (TSE).
3. **Verificação:** Verificação de claim, Verificação de fonte, Verificação de imagem.
4. **Redação:** Título e linha fina, Tradução editorial.
5. **Ética e publicação:** Checklist de publicação (LGPD, direito de resposta, fonte protegida, uso de IA declarado).

## Como Instalar

Consulte o guia detalhado em [`docs/como-instalar.md`](docs/como-instalar.md).

Resumo rápido:
- **claude.ai / Cowork:** Acesse **Customize > Plugins** e envie o arquivo `jornalismo-redacao.skill` (ou adicione via marketplace).
- **Claude Code:** Adicione o marketplace e instale o plugin `jornalismo-redacao`.

## Licença

Os guias do plugin derivam de skills publicadas sob licença **MIT** pelo projeto *doubled* (versão 1.0.0), reorganizadas por fase de trabalho.
