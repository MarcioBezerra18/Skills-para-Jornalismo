# Plugin Jornalismo e Redação: guia de uso

Resumo do que o plugin faz, como ele organiza o trabalho e como acioná-lo. Atualizado em 10 de dezembro de 2026.

## O que o plugin faz

É uma **central de roteamento** para o trabalho jornalístico em português do Brasil. Não é um "gerador de matérias": ele organiza 12 guias de trabalho em cinco fases e decide qual guia usar agora e qual vem depois.

**Por que foi desenhado assim:** carregar os 12 guias de uma vez gastaria contexto e diluiria o que importa. Por isso só o guia que a tarefa pede é lido. Se o pedido for "revise só o título", abre-se apenas o guia de título e linha fina.

## As cinco fases e os 12 guias

### 1. Apuração

| Guia | Quando usar |
| --- | --- |
| Diário Oficial | Chegou um ato publicado no DOU, no diário estadual ou no municipal |
| Pedido de LAI | Falta um documento público, ou o órgão negou o pedido |
| Transcrição de entrevista | Há áudio ou transcrição a transformar em material de apuração |

**Exemplo prático:** sai no Diário Oficial do Estado uma dispensa de licitação. O guia ajuda a extrair o que o ato mostra (órgão, valor, fornecedor, fundamento legal). Onde houver buraco, como o contrato em si, ele indica um pedido de LAI.

### 2. Dados

| Guia | Quando usar |
| --- | --- |
| Portais de transparência | Gasto público, contrato, fornecedor, empenho, liquidação e pagamento |
| Dados do IBGE | Desemprego, inflação, renda, população, PIB |
| Dados eleitorais (TSE) | Candidatura, patrimônio, doadores, prestação de contas, votação |

**Exemplo prático:** o contrato foi *empenhado* por R$ 2 milhões, mas só R$ 800 mil foram *pagos*. Sem entender a diferença entre empenho, liquidação e pagamento, a manchete sai errada. O guia de transparência trata exatamente disso.

### 3. Verificação

| Guia | Quando usar |
| --- | --- |
| Verificação de claim | Discurso, post ou entrevista com várias afirmações para checar |
| Verificação de fonte | Site, estudo ou "instituto" desconhecido que se pretende citar |
| Verificação de imagem | Foto ou vídeo de origem incerta, ou que viralizou |

**Exemplo prático:** um "instituto de pesquisa" desconhecido divulga um número de desemprego. O guia de fonte ajuda a investigar quem está por trás, qual a metodologia e se o dado bate com o IBGE.

### 4. Redação

| Guia | Quando usar |
| --- | --- |
| Título e linha fina | Fechar uma matéria ou reescrever um título que não funciona |
| Tradução editorial | Aproveitar material de agência, estudo ou reportagem em outro idioma |

### 5. Ética e publicação

| Guia | Quando usar |
| --- | --- |
| Checklist de publicação | Última passada antes de publicar: LGPD, direito de resposta, fonte protegida, uso de IA declarado |

## O diferencial: o encadeamento

Matéria de verdade raramente cabe em um guia só, e a **ordem importa**, porque cada etapa produz o insumo da seguinte. Os encadeamentos prontos são:

- **Matéria a partir de Diário Oficial:** diário oficial → transparência (quem é o fornecedor e quanto foi pago de fato) → LAI para cada buraco → verificação de fonte, se entrar documento de terceiro → título → checklist.
- **Matéria com entrevista:** transcrição → checagem das afirmações factuais da fonte → título → checklist.
- **Checagem de discurso ou post:** verificação de claim → dado de IBGE, TSE ou transparência, conforme a natureza → checklist.
- **Conteúdo viral:** verificação de imagem → de quem divulgou → da alegação que acompanha a mídia.
- **Material estrangeiro:** tradução → conferência de números e citações contra o original → título → checklist.
- **Campanha ou candidato:** dados do TSE → transparência, se houver contrato público → título → checklist.

**Por que isso importa:** sem o encadeamento, é comum publicar um título forte em cima de um dado que ninguém conferiu. Ao final de cada etapa, o plugin indica **o próximo passo** e **o que ainda impede a publicação**.

## As 8 regras que valem em todos os guias

1. **Não inventar fonte, número nem citação.** O plugin estrutura o trabalho, mas não acessa documento nenhum por conta própria. Sem a fonte em mãos, o resultado correto é "não verificado". Modelos de linguagem produzem citações plausíveis e falsas, e uma citação falsa publicada custa muito mais que um "não consegui confirmar".
2. **Fonte primária antes da secundária.** Cada salto entre o dado original e a notícia perde recorte, data ou ressalva.
3. **Registrar data e recorte de todo dado.** Dado oficial é retificado e republicado, e número sem data de consulta não se reproduz.
4. **Aspas são literais.** Se só funciona reescrita, vira paráfrase atribuída.
5. **Separar o que o documento mostra do que falta para afirmar.** Elo faltando vira pedido de LAI, não acusação.
6. **Quem é acusado precisa ser procurado antes da publicação**, com data, canal e prazo registrados.
7. **Em relatórios, bloqueios vêm antes de ressalvas, e ressalvas antes de acertos.** Quem começa pelo que está certo faz o leitor parar antes do problema.
8. **Os guias são checagem editorial, não parecer jurídico.** Dúvida real sobre dado sensível, menor de idade, fonte protegida ou acusação grave vai para o editor, com apoio jurídico.

## Contexto do veículo

Título, linha fina, tradução e checklist dependem das regras da redação: limite de caracteres, uso de aspas, política de correção e política de IA. O plugin tem um arquivo próprio para isso (`contexto-do-veiculo.md`). Se ele estiver com os campos de exemplo, o plugin **pergunta o essencial em vez de assumir** e declara no resultado o que foi assumido. Regra assumida em silêncio vira erro impossível de rastrear depois.

**Dica prática:** preencher esse arquivo uma vez evita responder as mesmas perguntas a cada matéria.

## O que ele entrega

Todos os guias terminam em estruturas **prontas para colar na redação**: ficha, tabela, minuta ou relatório. Quando a tarefa encadeia vários guias, a entrega traz uma seção por etapa, na ordem do encadeamento.

## O que ele não faz

- Não acessa portais, o Diário Oficial ou o TSE sozinho. Trabalha com o que for trazido, ou com o que a busca na web encontrar quando estiver disponível.
- Não substitui parecer jurídico nem o olhar do editor.
- Não garante que algo é verdadeiro. Quando não dá para confirmar, o resultado é "não verificado".

## Como acioná-lo

Não é preciso dizer "jornalismo". Basta descrever a situação, por exemplo:

- "Saiu este extrato de contrato no Diário Oficial, o que dá para tirar daqui?"
- "Gravei uma entrevista de 40 minutos, transcreve e marca o que precisa ser checado."
- "Esse vídeo está circulando no WhatsApp, é real?"
- "Revisa esta matéria antes de eu publicar."

Para ver o fluxo na prática, basta colar um material real: um ato, uma transcrição ou um rascunho.
