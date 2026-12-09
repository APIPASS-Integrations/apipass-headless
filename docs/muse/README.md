# APIPASS Headless no Muse (Meta)

Este guia cobre o **Muse Code** (CLI/SDK de desenvolvedor da Meta) e deixa registrado o caminho para o **Muse** de consumo (app/chat). Cada afirmacao esta marcada como **[confirmado]** (fonte oficial da Meta lida) ou **[hipotese]** (ainda nao validada).

## Muse Code (CLI)

### O que ja funciona [confirmado]
- O Muse Code le skills em `.claude/skills`, `.agents/skills` e `.codex/skills` ([Skills](https://meta-models.github.io/muse-code-sdk/next/guides/extend/skills/)) e instala marketplaces no formato do Claude (`.claude-plugin/marketplace.json`) a partir de `owner/repo` do GitHub ([Marketplaces](https://meta-models.github.io/muse-code-sdk/next/guides/plugins/concepts/marketplaces-and-updates/)).
- **Limitacao:** plugins no formato Claude/Codex so admitem servidores MCP **stdio**; um servidor com `url` e rejeitado e **bloqueia a instalacao do pacote** ([Compatibilidade](https://meta-models.github.io/muse-code-sdk/next/guides/plugins/concepts/compatibility/)). O `.mcp.json` da APIPASS e remoto (`url`), entao o plugin no formato Claude nao instalaria no Muse Code.
- **Solucao desta versao (0.22.0):** manifesto nativo `plugins/apipass-integrations/.muse-plugin/plugin.json`, que declara so as **skills** (tem precedencia sobre `.claude-plugin`, conforme a doc). Ele e gerado pelo `scripts/build.mjs`.
- O servidor MCP remoto e cadastrado a parte, em `settings.json` ([MCP servers](https://meta-models.github.io/muse-code-sdk/next/guides/extend/mcp-servers/)).

### Instalacao
1. Marketplace e plugin (skills):
   ```bash
   muse plugins marketplace add apipass-plugins APIPASS-Integrations/apipass-headless
   muse plugins install apipass-integrations@apipass-plugins
   ```
2. Servidor MCP: acrescente o conteudo de [`settings.example.json`](settings.example.json) ao `~/.config/muse/settings.json` (ou `$XDG_CONFIG_HOME/muse/settings.json`), mantendo `"schema_version": 1`.
3. Reinicie a sessao (editar o `settings.json` nao afeta um processo em execucao).
4. Login da APIPASS: peca "liste meus projetos na apipass" e rode `apipass_login account_name="SUA-CONTA"` (login via Keycloak, igual aos demais clientes).

### Pontos de atencao
- **Gate de confirmacao [hipotese]:** os hooks do plugin (`confirm-publish.js`) nao fazem parte do manifesto nativo. Nao validamos como configurar aprovacao por tool no Muse Code; ate la, aprove manualmente `publish_flow`, `unpublish_flow`, `run_test_flow`, `publish_mcp_server`, `unpublish_mcp_server`, `configure_mcp_server_auth`, `delete_dashboard` e `delete_widget`.
- **Subagentes:** o Muse Code nao publica definicoes de agentes de plugins Claude (doc de compatibilidade); as skills tratam subagentes como opcionais.
- **Validar antes de divulgar [hipotese]:** rodar `muse plugins validate plugins/apipass-integrations` e uma instalacao real (a doc diz que o validador e a referencia; nao havia Muse Code instalado nesta maquina). Se o manifesto nativo acusar campos, ajustar `scripts/build.mjs`.

## Muse de consumo (chat)

### Confirmado
- Existe o programa **Muse Connector Platform** ([anuncio](https://developers.meta.com/blog/meta-connect-recap/), [portal](https://platform.muse.ai/)): o desenvolvedor submete o conector, a Meta revisa requisitos funcionais, de seguranca e juridicos, faz teste ponta a ponta e, aprovado, "users will be able to find your connector in Muse". Ha tambem revisao editorial para destaque.
- As [Connector Guidelines](https://platform.muse.ai/docs) dizem que conectores aprovados sao descobriveis **pelo agente do Muse e em Settings > Connectors**.
- Requisitos citados: credenciais OAuth **ou** API key; opcao de permissao **somente leitura** quando ha OAuth; conta de teste sem SMS/e-mail como verificacao; demo; questionario de tratamento de dados.

### Hipotese / nao confirmado
- Que o Muse **sugira proativamente** instalar o conector quando o usuario diz "use a APIPASS". As diretrizes dizem apenas que o agente "descobre" conectores aprovados; nao ha, nas fontes oficiais lidas, garantia de sugestao automatica. Isso depende de listagem aprovada e do comportamento do Muse.
- Suporte do Muse de consumo a **MCP remoto** (transporte, PKCE, metadata do cliente OAuth). So aparece em blogs de terceiros; as diretrizes da Meta citam "API or MCP documentation", sem detalhar.
- **Custom Connectors** (usuario adiciona uma URL): citado na Central de Ajuda da Meta segundo resultado de busca; a pagina nao pode ser lida por conter so JavaScript.

### Depende da Meta / da APIPASS
A submissao do conector ao Muse Connector Platform e conduzida fora deste repositorio.

## Texto para a documentacao publica (GitBook)
A secao do Muse Code esta no repositorio de documentacao (APIPASS-Development/docs, PR 23), pagina [APIPASS Headless](https://docs.apipass.com.br/documentacao-apipass/guia-do-desenvolvedor/componentes-de-inteligencia-artificial/apipass-headless).
