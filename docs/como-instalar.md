# Como instalar o plugin Jornalismo e Redação

Passo a passo para instalar plugins no Claude, com o nome deste plugin nos exemplos. Baseado na documentação oficial da Anthropic consultada em 10 de dezembro de 2026; os menus e comandos podem mudar, então confira as fontes no final.

## Antes de começar: de onde vem o plugin

Um plugin chega ao Claude por um de três caminhos: de um **marketplace** (um repositório Git que funciona como catálogo), da **sua organização** (catálogo definido pelo administrador) ou de um **arquivo enviado por você**.

**Por que isso importa:** o passo de instalação muda conforme a origem. Eu não sei de qual origem veio o seu exemplar do Jornalismo e Redação, então os exemplos abaixo usam espaços como `<nome-do-marketplace>`. Troque pelo dado que você recebeu de quem distribuiu o plugin (link de repositório, nome do catálogo ou arquivo).

## Opção 1: claude.ai (chat) e Cowork

1. Abra **Customize** na barra lateral e escolha **Plugins**.
2. Se o plugin estiver em um marketplace que ainda não aparece, use **Add > Add marketplace** e informe o endereço do repositório, no formato `https://github.com/dono/repositorio` ou no atalho `dono/repositorio`.
3. Procure o plugin na lista e instale.
4. Se você recebeu o plugin como arquivo, a mesma página de Plugins também aceita envio de arquivo. O rótulo exato do botão pode variar, então siga o que a tela mostrar.

**O que esperar depois de instalar:**

- O plugin fica salvo na sua conta, e suas skills ficam disponíveis no chat. Este plugin é formado basicamente por skills (guias), que funcionam no chat, no Chat do Claude Desktop e no Cowork.
- Recursos como *hooks* e *sub-agentes* só rodam no Cowork. Servidores MCP locais rodam no Cowork e no Claude Code, não no chat. Isso não afeta um plugin feito só de guias.
- Se a sua organização usa o plano Enterprise, o administrador pode ter restringido quais plugins podem ser instalados. Plugins marcados como obrigatórios pela organização são instalados automaticamente e não podem ser removidos.
- Em planos Free, Pro, Max e Ultra, o Claude pode conectar ou pedir login em conectores que venham junto com o plugin.

## Opção 2: Claude Code (terminal, VS Code, app desktop)

No Claude Code o plugin precisa estar em um marketplace que o Claude Code conheça. Basta adicionar o marketplace uma vez.

**Passo 1: adicionar o marketplace (só se ele não for o oficial da Anthropic)**

```text
/plugin marketplace add dono/repositorio
```

Para endereços fora do GitHub, escreva a URL completa com `https://` (ou use a forma `git@servidor:caminho` para SSH). Sem o prefixo, o Claude Code interpreta o texto como atalho do GitHub e rejeita.

**Passo 2: instalar o plugin**

```text
/plugin install jornalismo-redacao@<nome-do-marketplace>
```

O mesmo comando existe fora de uma sessão, direto no terminal:

```text
claude plugin install jornalismo-redacao@<nome-do-marketplace>
```

Por padrão a instalação vale para o seu usuário em todos os projetos. Para limitar a um repositório, acrescente `--scope project` (vale para quem trabalha naquele repositório) ou `--scope local`. Em scripts, onde ninguém responde a perguntas, use `--yes` para aceitar o aviso quando o marketplace pedir.

Você também pode abrir `/plugin`, ir à aba **Discover** e instalar pela interface. No VS Code, digite `/plugins` na caixa de prompt para abrir o gerenciador.

**Atenção:** plugins instalados pelo Claude Code ficam só naquela máquina e não são adicionados à sua conta no claude.ai. Se você quer o plugin nos dois lugares, instale nos dois.

## Depois de instalar: confirmar e usar

- **No chat ou no Cowork:** não precisa de comando. Descreva a tarefa, por exemplo "saiu este ato no Diário Oficial, o que dá para tirar daqui?", e a skill é acionada pelo contexto.
- **No Claude Code:** você pode chamar a skill pelo nome, no formato `/nome-do-plugin:nome-da-skill`.
- **Contexto do veículo:** o plugin consulta um arquivo com as regras da sua redação (limite de caracteres de título, uso de aspas, política de correção e de IA). Se ele estiver com os campos de exemplo, o plugin pergunta o essencial em vez de assumir. Preencher uma vez poupa perguntas repetidas.

## Atualizar, desativar e remover

- Para puxar a versão mais nova de um marketplace que você adicionou, use **Check for updates** na página de Plugins (no Claude Code, `/plugin marketplace update <nome-do-marketplace>`).
- Para ativar, desativar ou desinstalar, use a página de Plugins ou, no Claude Code, **+ > Plugins > Manage plugins**.

## Se algo der errado

| Sintoma | O que fazer |
| --- | --- |
| O plugin não aparece na lista | Atualize o marketplace e tente de novo; confira se o marketplace certo foi adicionado |
| "Plugin not found in the marketplace" | A cópia local está desatualizada: rode a atualização do marketplace e repita a instalação |
| URL recusada ao adicionar marketplace | Inclua `https://` no começo do endereço |
| Instalação bloqueada | Em plano Enterprise, o administrador pode ter restringido plugins: fale com ele |
| O plugin sumiu do claude.ai | Provavelmente foi instalado só pelo Claude Code, que não grava na conta |

## Segurança

Instale apenas plugins de fontes em que você confia. Um plugin pode incluir servidores MCP locais, que rodam no seu computador com as mesmas permissões de qualquer programa seu. Este plugin é feito de guias em texto, mas vale a regra para qualquer outro.

## Licença e origem do conteúdo

Os guias do plugin derivam de skills publicadas sob licença MIT pelo projeto *doubled* (versão 1.0.0), reorganizadas por fase de trabalho sem alterar o conteúdo.

## Fontes consultadas

- Plugins no claude.ai e no Cowork: https://claude.com/docs/plugins/overview
- Guia de plugins do Cowork: https://claude.com/docs/cowork/guide/plugins
- Instalar plugins no Claude Code: https://code.claude.com/docs/en/plugins/install
- Central de ajuda, uso de plugins: https://support.claude.com/en/articles/13837440-use-plugins-in-claude
