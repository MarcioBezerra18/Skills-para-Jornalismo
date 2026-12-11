---
name: jornalismo-judiciario
description: Traduz juridiquês para linguagem acessível, estrutura leitura de acórdãos e decisões judiciais e orienta consultas no DataJud (CNJ), STF e STJ. Use em pautas sobre processos, decisões de tribunais, recursos ou termos jurídicos.
license: MIT
---

# Jornalismo Judiciário (DataJud, STF, STJ e Acórdãos)

## Quando usar

Sempre que a matéria envolver decisões judiciais, acórdãos, votos de ministros/desembargadores, consultas processuais ou termos técnicos do Direito que precisem ser explicados ao leitor sem perder precisão jurídica.

## Fontes oficiais gratuitas

- **DataJud (API Pública do CNJ):** `https://api-publica.datajud.cnj.jus.br` (consulta metadados processuais de tribunais brasileiros; requer chave pública gratuita do CNJ).
- **STF (Supremo Tribunal Federal):** Portal de jurisprudência e acompanhamento processual (`portal.stf.jus.br`).
- **STJ (Superior Tribunal de Justiça):** Pesquisa de jurisprudência e repetitivos (`processo.stj.jus.br`).

## Procedimento

### 1. Identificar o processo e a fase exata
- Confirme **número único CNJ** (`NNNNNNN-DD.AAAA.J.TR.OOOO`), **tribunal**, **relator** e **classe processual** (ADI, ADPF, RE, HC, Ação Civil Pública etc.).
- Nunca trate **decisão liminar** (provisória) como **decisão definitiva** (trânsito em julgado).
- Diferencie **decisão monocrática** (de um só magistrado) de **acórdão** (decisão colegiada de turma ou plenário).

### 2. Ler acórdãos e votos sem cair em armadilhas
- Localize sempre: **Ementa** (resumo oficial), **Relatório** (histórico do caso), **Voto do Relator** e **Dispositivo** (o que foi efetivamente decidido ao final).
- Verifique se houve **modulação de efeitos** (a decisão vale só para o futuro ou retroage?) e **repercussão geral** / **recurso repetitivo** (vale para todos os casos semelhantes?).
- Cheque se há **votos divergentes** ou **pedido de vista** que suspendeu o julgamento.

### 3. Traduzir "juridiquês" com precisão
- Substitua jargões por equivalentes claros mantendo o sentido jurídico:
  - *Trânsito em julgado* -> decisão definitiva, da qual não cabe mais recurso.
  - *Liminar* -> decisão provisória e urgente, tomada antes do julgamento final.
  - *Agravo / Embargos* -> tipo de recurso contra decisão anterior (especifique o objetivo).
  - *Réu / Investigado / Indiciado / Condenado* -> nunca misture os termos; use apenas o status processual confirmado nos autos.

## Formato de saída

Entregue:
1. **Ficha do Processo** (número, tribunal, relator, fase atual, cabe recurso?).
2. **O que foi decidido (em português claro)** — sem juridiquês.
3. **Impacto prático** (quem é afetado e a partir de quando).
4. **Pontos de atenção / Não verificado** (o que depende de consulta aos autos completos ou manifestação das partes).
