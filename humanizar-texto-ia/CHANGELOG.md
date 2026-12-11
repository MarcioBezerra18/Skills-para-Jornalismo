# Changelog

## 1.2.0 — 2026-12-10
- Revisão motivada pelo Search Console (28 dias até 08/12/2026: 3.082 impressões, 162 cliques, **CTR de antes 5,26%**, **posição de antes 4,9**). Foco: CTR. A revisão 1.1.0 (03/12) subiu o CTR de 5,14% e a posição de 5,3; esta mira as buscas por "humanizer" que ainda não clicam.
- Buscas de 90 dias com impressão e sem clique que motivaram a revisão: "humanizador skill claude" (24), "humanizer claude" (21), "blader humanizer claude" (19), "humanizer pt br skill claude" (15) e "humanizer pt br skill" (13), "como instalar o humanizer no claude" (3), "comando claude para humanizar" (2) e buscas de "código para humanizar ChatGPT".
- Nova seção "Como a skill é chamada": comando `/humanizar-texto-ia` no Claude Code, pedido em linguagem natural no Claude.ai e na API, e pergunta pelo texto quando a skill é chamada sem ele.
- Decalque "espero que este e-mail o encontre bem" incluído na lista de português do Brasil. Gatilhos da `description` ampliados (humanizador, "humanizer claude", chamada por `/humanizar-texto-ia`), com a lista de exemplos enxugada para caber em 1.024 caracteres.
- Novo caso de teste (eval 7): e-mail ao cliente enviado com o comando, com decalques do inglês e datas a preservar. Os 6 evals anteriores foram simulados de novo e continuam atendidos.
- Página: `seo.title` e `seo.description` reescritos com "humanizer", "Claude" e a origem (blader); instalação com o comando no Claude Code; pergunta frequente nova sobre ChatGPT; perguntas sobre o humanizer do blader e a instalação unidas; texto enxugado para ficar dentro de 1.200 palavras.
- Fonte conferida em 10/12/2026: sem commits novos no SKILL.md desde a versão usada (3e5f816).

## 1.1.0 — 2026-12-03
- Revisão motivada pelo Search Console (28 dias até 01/12/2026: 972 impressões, 50 cliques, **CTR de antes 5,14%**, **posição de antes 5,3**). Foco: CTR.
- Buscas com impressão sem clique que motivaram a revisão: "humanizer pt br skill claude" e variações (cerca de 25 impressões), "skill para humanizar textos claude" (14), "humanizador skill claude" (11), "como fazer o claude escrever como humano" (8) e "skill claude escrita humanizada" (7).
- Novo **modo escrita**: texto novo que já precisa sair sem cara de IA, com perguntas sobre os fatos, conferência do próprio rascunho e aviso do que ficou genérico. Gatilhos da `description` ampliados ("escrever como humano", "escrita humanizada", "humanizer em português").
- Novo caso de teste (eval 6) para o modo escrita. Os 5 evals anteriores foram simulados de novo e continuam atendidos.
- Página: `seo.title` e `seo.description` reescritos com "skill", "Claude" e "humanizer pt-BR"; duas perguntas frequentes novas (escrever como humano desde o começo; versão em português do humanizer); texto enxugado para ficar dentro de 1.200 palavras.
- Fonte conferida em 03/12/2026: sem commits novos no SKILL.md desde a versão usada (3e5f816).

## 1.0.0 — 2026-11-26
- Primeira versão, escrita para o português do Brasil a partir de [blader/humanizer](https://github.com/blader/humanizer) (versão 4.0.0 do original, commit 3e5f816 de 19/11/2026).
- Catálogo de 26 vícios reescrito com exemplos brasileiros: gerúndio decorativo, títulos com iniciais maiúsculas, decalques do inglês, fecho moral de post de LinkedIn, "vale ressaltar", "no cenário atual" e resíduos de chat em português.
