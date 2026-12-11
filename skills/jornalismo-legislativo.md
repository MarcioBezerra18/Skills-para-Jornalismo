---
name: jornalismo-legislativo
description: Apura projetos de lei, votações nominais, tramitação e despesas parlamentares na Câmara dos Deputados e no Senado Federal usando as APIs públicas de Dados Abertos (gratuitas e sem chave). Use em pautas sobre o Congresso Nacional, votações, emendas ou gastos de parlamentares.
license: MIT
---

# Jornalismo Legislativo (Câmara e Senado)

## Quando usar

Sempre que a pauta envolver projetos de lei (PL, PEC, PLP, MPV), votações nominais, composição de comissões, agenda do plenário ou despesas de parlamentares (CEAP / Cotão) no Congresso Nacional.

## Fontes oficiais gratuitas (sem chave de API)

- **Câmara dos Deputados (Dados Abertos v2):** `https://dadosabertos.camara.leg.br/api/v2`
  - Proposições: `/proposicoes?siglaTipo=PL&numero=...&ano=...`
  - Tramitações: `/proposicoes/{id}/tramitacoes`
  - Votações: `/proposicoes/{id}/votacoes` e `/votacoes/{id}/votos`
  - Deputados e despesas (CEAP): `/deputados/{id}/despesas?ano=...&mes=...`
- **Senado Federal (Dados Abertos):** `https://legis.senado.leg.br/dadosabertos`
  - Matérias legislativas: `/materia/{codigo}` ou `/materia/pesquisa/lista?sigla=PL&numero=...&ano=...`
  - Votações em plenário: `/votacaoComissao/materia/{codigo}` ou `/plenario/lista/votacao/{data}`
  - Senadores em exercício: `/senador/lista/atual`

## Procedimento

### 1. Identificar a proposição exata
Não confie apenas no apelido do projeto ("PL das Fake News", "PEC da Transição"). Confirme:
- **Casa de origem** (Câmara ou Senado), **sigla** (PL, PLP, PEC, MPV), **número** e **ano**.
- **Situação atual** e **última tramitação** (comissão, plenário, sanção, veto ou arquivamento).
- **Relator atual** e **autor(es) originais**.

### 2. Checar votações nominais e quórum
- Diferencie **votação simbólica** (sem registro nominal) de **votação nominal** (com registro individual de voto).
- Ao reportar placar, informe sempre: **Sim**, **Não**, **Abstenção**, **Obstrução** e **Ausentes** (quando aplicável para quórum qualificado, como PECs).
- Verifique se houve **destaques** ou **emendas** que alteraram o texto-base depois da votação principal.

### 3. Apurar despesas parlamentares (CEAP)
- Consulte os gastos por **fornecedor (CNPJ/CPF)**, **categoria** (passagens, divulgação, consultoria, combustível) e **valor líquido**.
- Nunca publique suspeita de irregularidade apenas pelo valor: cruze o CNPJ na **BrasilAPI** (`https://brasilapi.com.br/api/cnpj/v1/{cnpj}`) para checar atividade econômica (CNAE), quadro societário e data de abertura.
- Procure o gabinete do parlamentar para **direito de resposta** antes da publicação.

## Formato de saída

Entregue:
1. **Ficha da Proposição** (número, autor, relator, status atual, link oficial).
2. **Resumo em linguagem simples** (o que muda na prática se aprovado).
3. **Placar / Posicionamento** (se houver votação nominal).
4. **O que falta checar** (itens marcados como *não verificado* caso dependam de contato com assessoria ou fonte).
