# Changelog — apipass-integrations

## 0.23.1
### Corrigido
Ajustes depois de montar e executar fluxos paralelos de ponta a ponta pelo servidor MCP:
- `build-flow`: o exemplo do step de fim passa a trazer `responses`, obrigatorio para publicar com qualquer trigger; `run_test_flow` roda a versao publicada, nao o rascunho; a falha de um caminho termina a execucao com status `ERROR` mesmo com `ErrorHandler`; `{{$.parallelFailedBranches.stepIds}}` so funciona em campos com interpolacao, nao no `code` de um NodeJS.
- `build-flow`: `BreakLoop` dentro de um caminho paralelo foi validado (encerra o loop depois que os outros caminhos terminam). `ContinueLoop` segue sem validacao.
- `review-flow`: PAR9 (ramificar direto do inicio do loop) passa a critico, porque a juncao roda uma vez por caminho.
- `apipass-gotchas`: tres sintomas novos de caminhos paralelos.

## 0.23.0
### Adicionado
- **Execucao paralela de steps** — um step que nao e Switch, com duas ou mais saidas, roda todas ao mesmo tempo. As skills passam a montar, revisar e depurar esse caso:
  - `build-flow`: secao "Caminhos paralelos (ramificacao e juncao)" com o shape, a juncao calculada pela plataforma, os dados de cada caminho, `parallelFailureMode` (`STOP_ON_ERROR`/`WAIT_ALL`), o que evitar e as posicoes no canvas.
  - `review-flow`: regras PAR1 a PAR10 (step de erro ligado como saida comum, ligacao extra para o Fim, ligacao que o canvas nao desenha, leitura de caminho irmao, escrita em paralelo, chamadas independentes em sequencia) e os falsos positivos.
  - `apipass-gotchas`: tabela "Caminhos paralelos" com sintoma, causa e correcao.
  - `apipass-patterns`: chamadas HTTP independentes em paralelo com o Switch consolidado na juncao, e quando usar paralelo, subfluxo, loop ou fila.
### Alterado
- `apipass-actions`: deixa explicito que so o `ErrorHandler` e desvio de erro; `suggest-metrics`: inserir a metrica sem criar uma segunda saida; `diff-versions`: compara `parallelFailureMode` e destaca mudancas no numero de saidas.
### Pendente
- Regras conferidas na documentacao publica e na implementacao da plataforma; falta validar a montagem de ponta a ponta pelo servidor MCP.

## 0.22.0
### Adicionado
- **Suporte ao Muse Code (Meta)**. O Muse Code le o formato do Claude, mas em plugins so admite servidores MCP stdio e rejeita (bloqueando a instalacao) o `.mcp.json` remoto da APIPASS. Novo manifesto nativo `plugins/apipass-integrations/.muse-plugin/plugin.json`, gerado pelo `scripts/build.mjs` (versao e lista de skills sincronizadas; validado pelo `--check` no CI), que declara so as skills. O servidor MCP e cadastrado a parte em `settings.json`.
- **`docs/muse/`**: guia (com cada afirmacao marcada como confirmada ou hipotese, com fontes), `settings.example.json` (o texto da pagina do GitBook foi para o repositorio de documentacao). README ganha a linha do Muse Code e a secao de instalacao.
### Pendente
- Sugestao do conector dentro do chat do Muse depende de listagem aprovada pela Meta no Muse Connector Platform. Manifesto nativo ainda nao validado com `muse plugins validate`.

## 0.21.2
### Corrigido
- **Gotcha: XML/SOAP exportado como string pura pelo NodeJS vira objeto** (`apipass-gotchas`) — `$export(null, xmlString)` faz a plataforma converter o XML em objeto (perde prefixos e namespaces) e o HTTP step seguinte envia o objeto, nao o XML; o destino (ex. SAP via SOAP) responde erro de processamento mesmo com o mesmo payload funcionando no SoapUI. Correcao: exportar `{ envelope }` e usar `{{$.aN.body.envelope}}` no `rawData`. Inclui como confirmar a causa (NodeJS temporario com `fetch` mostrando `typeof` e a resposta bruta). Confirmado ao vivo num fluxo de producao (SAP/Dpaschoal, 02/12/2026).

## 0.21.1
### Corrigido
- **Nomes de metrica documentados com sufixo `_total` indevido** (`apipass-patterns`, `build-dashboard`, `suggest-metrics`, `build-flow`, agentes `apipass-metrics-advisor`/`apipass-widget-builder`) — as metricas built-in (`flow_executed`, `flow_success`, `flow_errors`, `flow_throughput`) e as customizadas COUNT/RATE (`flow_custom_<nome>`) e HISTOGRAM (`flow_custom_<nome>_bucket`/`_sum`/`_count`) **nao levam** o sufixo `_total` que o Counter do Micrometer registra internamente — o catalogo (`list_metric_options`) e as queries do Monitor usam o nome ja sem esse sufixo. Confirmado testando ao vivo no Monitor (consulta a `flow_executed` retorna dado; a `flow_executed_total` nao retorna nada). O fix anterior do CONSOLE-2054 (review do PR #31) tinha adicionado esse sufixo com base no codigo-fonte do `core-route`, sem validar contra o comportamento real do catalogo/consulta.

## 0.21.0
### Adicionado
- **Skills `suggest-metrics`, `build-dashboard` e `analyze-dashboard`** (CONSOLE-2054) — o ciclo completo de observabilidade de negocio sobre a aba Monitor, usando as tools de dashboards/widgets do servidor MCP 0.13.1:
  - `suggest-metrics`: analisa um fluxo OU todos os fluxos de um projeto e propoe metricas customizadas (COUNT/RATE/GAUGE/HISTOGRAM/SET) — tipo, `value`, tags, apos qual step inserir e a pergunta de negocio que cada uma responde. Consolida as sugestoes de todos os fluxos antes de aplicar, aplica via `save_flow_development` so com confirmacao explicita por metrica, e oferece montar a dashboard ao final (handoff para `build-dashboard`). Usa o subagente `apipass-metrics-advisor` (um por fluxo) quando a ferramenta suporta subagentes.
  - `build-dashboard`: entrevista objetivo, escopo (conta/projeto/fluxo/environment) e periodo, descobre as metricas disponiveis com `list_metric_options`, cria a dashboard com as variaveis certas pro escopo (`create_dashboard`) e os widgets planejados e aprovados pelo usuario, cada um validado com `preview_widget_query`/`run_widget_query` antes de `create_widget` (subagente `apipass-widget-builder`, um por widget), ajusta o layout no fim com `update_widgets_layout` e devolve o link do Monitor.
  - `analyze-dashboard`: roda `run_dashboard_queries` com `compareWithPrevious` (periodo atual x anterior) e gera um relatorio de negocio — KPIs, tendencias, anomalias, erro x volume, latencia p95, riscos, recomendacoes e metricas que faltam. Usa o subagente `apipass-widget-analyst` por widget quando a dashboard tem muitos. Documenta a limitacao de `compareWithPrevious` em presets "ate agora" (`today`, `last7d`, etc.) — o periodo anterior nao cobre o mesmo trecho; prefira presets fechados (`yesterday`, `lastWeek`, `lastMonth`).
- **Secao "Metricas customizadas — COUNT, RATE, GAUGE, HISTOGRAM, SET" na skill `apipass-patterns`**: os 5 conectores de metrica de negocio, o shape do step (`tags[]` usa `key`/`value`, diferente dos `headers` do step HTTP que usam `label`/`value`), a convencao de nome (`metricName` -> `flow_custom_<metricName>` no Prometheus, nunca renomear em producao), tags de baixa cardinalidade, as tags reservadas descartadas em silencio (`account_id`, `flow_id`, `step_id`, `le`, etc.) e o aviso para nao duplicar as metricas built-in (`flow_executed_total`, `flow_duration_milliseconds`, etc.).
- **`build-flow`** ganha um passo opcional (secao "4a. Metricas antes de versionar") sugerindo rodar `suggest-metrics` antes do `create_version`; **`review-flow`** ganha a regra S9 (fluxo com evento de negocio claro mas sem nenhuma metrica `flow_custom_*`) apontando para a mesma skill.
- **Tres novos agentes**: `apipass-metrics-advisor` (sugere metricas de um fluxo, nunca aplica), `apipass-widget-builder` (monta, valida e cria um widget) e `apipass-widget-analyst` (le-o resumo de um widget ja executado e devolve o achado de negocio) — seguem o mesmo padrao de `apipass-researcher`/`apipass-action-author`.
- **Gate de confirmacao** para `delete_dashboard` e `delete_widget` (irreversiveis): hook `confirm-publish.js` (Claude, Copilot, Cursor) e `approval_mode: "prompt"` (Codex), com casos no `validate.yml`.

## 0.20.2
### Corrigido
- **Trigger MCP Tool: argumentos e status da resposta** (`build-flow`, `build-mcp-server`), confirmados num teste de ponta a ponta em producao. Os argumentos chegam em `{{$.trigger.body.<campo>}}` (nao em `$.trigger.<campo>`, que resolve vazio sem erro), e o trigger expoe quem chamou em `$.trigger.caller`. No stop v2 desse trigger o `responseData.status` e `SUCCESS`/`ERROR`, nunca codigo HTTP: com `"200"` toda chamada chegava ao agente como erro, mesmo com todos os steps `OK`. A `build-flow` ganha o exemplo de `responses` com `SUCCESS`/`ERROR`, e a `build-mcp-server` uma secao de como depurar uma chamada que falha.

## 0.20.1
### Corrigido
- **`trigger` dos steps e booleano, nao numero** (`build-flow`, `apipass-patterns`). A lista de campos comuns ensinava `"trigger": 0`; o editor e o core-route usam booleano (`true` so no step `trigger`). O servidor MCP 0.13.1 passa a recusar `trigger` numerico no `save_flow_development`, entao fluxos antigos salvos com `trigger: 0` precisam de `false` no proximo save. A `build-flow` tambem explicita que `positionX`/`positionY` sao numeros e quais campos sao obrigatorios em todo step.

## 0.20.0
### Adicionado
- **Skill `build-mcp-server`** (CONSOLE-2100): cria um MCP Server num projeto, vincula fluxos de trigger MCP Tool como ferramentas (`name`/`title`/`description` no vinculo), publica por environment, devolve a URL de cada um e configura a autenticacao opcional. Lista as mudancas que quebram agentes ja configurados (Server ID, `name` da ferramenta, despublicar, remover ferramenta, trocar o trigger do fluxo) e manda avisar antes, ja que com o servidor publicado toda alteracao vai na hora para os environments marcados. Usa as tools de MCP Server do servidor MCP 0.13.0.
- **Trigger MCP Tool na skill `build-flow`**: shape do step (`.trigger.mcp.McpToolTrigger`, imagem `mcp_tool`), `inputSchema` como string com raiz `object`, anotacoes com os defaults do runtime, `description` que so documenta o fluxo, argumentos em `{{$.trigger.*}}`, resposta pelo stop e o limite de espera da chamada. Antes de despublicar um fluxo, conferir com `list_flow_mcp_servers` se ele e ferramenta de algum servidor.
- **Secao "MCP Servers" na skill `apipass-patterns`**: Server ID x `mcpServerId`, onde mora cada atributo, disponibilidade dinamica por environment, publicacao sem rascunho e `revision`.
- **Gate de confirmacao** para `publish_mcp_server`, `unpublish_mcp_server` e `configure_mcp_server_auth`: hook `confirm-publish.js` (Claude, Copilot, Cursor), `approval_mode: "prompt"` (Codex) e casos no `validate.yml`.

## 0.19.1
### Alterado
- **Skills nao orientam mais o envio de `lastGeneratedStepId`/`lastGeneratedLoopId`** em `save_flow_development` (`apipass-patterns`, `apipass-gotchas`, `apipass-actions`, `build-flow`, `review-flow`). Os contadores passaram a ser calculados pela API a partir dos ids dos steps (CONSOLE-1813) e o servidor MCP deixou de aceita-los/valida-los; a regra de ids (`a<n>`, `l<n>`, `l<n>a<n>`; `trigger` e `a999` fixos, fora da conta) segue documentada. `save_flow_development` tambem deixou de receber `logEnabled` (flag de fluxo sem uso; o log e por step e segue documentado). A regra C3 do `review-flow` foi removida e a C2 virou checagem do padrao de ids.

## 0.19.0
### Adicionado
- **Suporte multi-ferramenta: Codex, GitHub Copilot (CLI e VS Code) e Cursor**, alem do Claude Code. A fonte continua unica em `plugins/apipass-integrations/` (skills no padrao aberto Agent Skills + servidor MCP hospedado); cada ferramenta ganhou so o seu manifesto:
  - Codex: `plugins/apipass-integrations/.codex-plugin/plugin.json` (o marketplace `.claude-plugin/marketplace.json` ja e lido pelo Codex).
  - Cursor: `plugins/apipass-integrations/.cursor-plugin/plugin.json` + `.cursor-plugin/marketplace.json` na raiz.
  - Copilot: le o formato do Claude direto; `.github/plugin/marketplace.json` gerado como espelho.
- **Gate de confirmacao equivalente em todas as ferramentas** para `publish_flow`, `unpublish_flow` e `run_test_flow`: hook `ask` (Claude/Copilot), `beforeMCPExecution` com `permission: ask` (Cursor) e `approval_mode: "prompt"` (Codex).
- **`scripts/build.mjs`**: sincroniza a versao em todos os manifestos e valida as skills (nome = diretorio, descricao <= 1024, sem referencias exclusivas do Claude). Workflow `validate.yml` roda o `--check` em todo PR.
### Alterado
- **Skills neutras de ferramenta:** referencias `/apipass-integrations:<skill>` viraram "skill `<skill>`"; subagentes, `AskUserQuestion`, `anthropic-skills:docx` e `$ARGUMENTS` agora sao citados como opcionais/exemplos do Claude, com alternativa para as demais ferramentas. Comportamento no Claude Code inalterado.
- **Hook `confirm-publish.js`** agora filtra o nome da tool internamente (algumas ferramentas, como o VS Code, ignoram o `matcher`) e aceita o formato do Cursor (`--cursor`). O `matcher` do `hooks.json` ficou agnostico ao prefixo do nome da tool MCP.

## 0.18.3
### Adicionado
- **Diagramas C4 (Contexto/Container) na skill `document-flows`, secao 7.4.** Ate aqui a skill so cobria diagramas de sequencia (7.1-7.3); documentado o pipeline pra gerar diagrama de arquitetura no mesmo `.docx` (SVG proprio -> PNG via `@resvg/resvg-js` -> `ImageRun`, sem Mermaid/Draw.io), com convencao fixa de cores (acionador azul, origem verde escuro, APIPASS caixa branca com borda oliva, destino verde claro) e a tecnica de "bracket" horizontal pra nao poluir o diagrama quando ha N subfluxos quase identicos apontando pros mesmos sistemas externos. Nova pergunta de input na secao 1 ("incluir diagrama C4?"). Construido gerando a doc do projeto "Vale" (exportacao SoftExpert BI -> SFTP).
- **Padrao "RunChildFlow — orquestrador + subfluxos" em `apipass-patterns`**, com o shape de `SwitchUtility` + `RunChildFlowUtility` (`async: true`) dentro de um `LoopCanvas`, e principalmente o **criterio de decisao entre subfluxo DEDICADO por item (1 flowId por item, isolamento total de fila/historico) vs. subfluxo GENERICO reaproveitado (1 flowId parametrizado)** — tabela comparativa + regra pratica de quando perguntar ao usuario em vez de assumir. Motivado por uma correcao ao vivo do cliente no projeto "Vale": a arquitetura generica foi montada por padrao e teve que ser refeita como dedicada porque o requisito real era isolamento de falha por arquivo, algo que nao estava explicito no pedido inicial.
### Corrigido
- **`RunChildFlowUtility` pode parar de disparar um `flowId` especifico (sync trava, async nao deixa rastro) por estado corrompido na plataforma**, mesmo com config identica a um clone que funciona e o mesmo flow rodando OK via `run_test_flow` direto. Nova linha na tabela de `apipass-gotchas`, com referencia cruzada em `apipass-patterns`. Observado apos um historico pesado de `stop_execution`/republicacoes no mesmo flow; resolvido recriando o flow com `flowId` novo.
- **Idempotencia em acao de catalogo (`idempotencyStrategy`/`idempotencyTtl`) nao ativa sem o array `resources: ["IDEMPOTENCY"]`** no nivel superior do step — o save aceita sem erro, mas a dedup simplesmente nao acontece. Nova linha em `apipass-gotchas`.
- **`FTP_UPLOAD_FILE` trava silenciosamente (sem erro, sem respeitar timeout) em upload de arquivo grande pra um servidor SFTP especifico** — causa raiz era a cifra default da credencial, nao tamanho de arquivo nem timeout. Fix: habilitar `enableAESGCMSupport` (AES-256 GCM) na credencial FTP antes de escalar pra plataforma. Nova linha em `apipass-gotchas`.

## 0.18.2
### Corrigido
- **`coreRouteType` com valor errado-mas-plausivel (sufixo `_UTILITY`) trava a execucao indefinidamente sem erro, em steps `.service.actions.Action` de Data Store.** Diferente do campo ausente (falha rapido com "Method and URL are required"), um valor plausivel como `PROJECT_STORE_GET_UTILITY` (copiado do label i18n `ACTIONS.DATA_STORE.PROJECT_STORE_GET_UTILITY`) faz o engine tentar resolver uma rota inexistente e ficar `RUNNING` para sempre. O `coreRouteType` correto e o actionId puro, sem sufixo (`PROJECT_STORE_GET`) — confirme sempre com `get_action(groupId, id)`. Reproduzido de forma consistente em PROJECT_STORE_GET/SET e ACCOUNT_STORE_GET/SET. Documentado em `apipass-patterns` e `apipass-gotchas`.
- **Escopo de persistencia dos 4 niveis de Data Store documentado em `apipass-patterns`.** `MEMORY_STORE` e efemero e NAO sobrevive entre execucoes (confirmado empiricamente); `PROJECT_STORE` persiste por projeto (confirmado incrementando um contador em 3 execucoes seguidas); `ACCOUNT_STORE` presumido persistente por conta; `FLOW_STORE` nao validado neste projeto.
### Adicionado
- **Padrao de consolidar validacao de multiplas chamadas HTTP sequenciais num unico Switch**, em `apipass-patterns` — AND de todas as condicoes no case de sucesso, em vez de um Switch por chamada.

## 0.18.1
### Corrigido
Quatro armadilhas de plataforma descobertas construindo o projeto "Dashboard de CS via Movidesk" (fluxos server-rendered com `RestTrigger` publico + `NodeJSUtility` + `.StopV2Step`), documentadas em `build-flow` e replicadas como linhas de busca rapida em `apipass-gotchas`:
- **`.utility.nodejs.NodeJSUtility` usa o campo `code`, nunca `rawData`** (esse e o campo do body do `.service.http.HttpRequest`). Usar `rawData` por engano nao da erro no save — o step trava silenciosamente e expira em ~2min na execucao real. Bonus: `usedSteps` e derivado automaticamente pelo engine a partir do `code`, nao precisa (e nao da para) preencher manualmente.
- **`.StopV2Step.responses[].responseData.contentType` e ignorado pela resposta HTTP real** — sempre volta `application/json` independente do valor configurado. Fix: setar `responseData.headers` com `{"label": "Content-Type", "value": "..."}`. Necessario sempre que o Stop precisa servir HTML/CSV/texto puro (dashboards "server-rendered" pela propria APIPASS).
- **`{{$.trigger.queryParams.*}}` nao decodifica `+` como espaco.** Formularios `GET` (ex. filtro com `<select>`) codificam espaco como `+` na query string — convencao classica de `application/x-www-form-urlencoded` — mas o `RestTrigger` preserva o `+` literal. Um filtro de cliente/categoria com espaco no valor (`?cliente=Contoso+Seguros`) nunca dava match e retornava "0 resultados" silenciosamente. Fix: decodificar manualmente com `.replace(/\+/g, ' ')` antes de comparar.
- **`RestTrigger` com `authProvider: "ENDPOINT"` + `authIds[]` protege de verdade, mas quebra link clicavel no navegador** (browsers nao anexam `Authorization` numa navegacao simples). Documentado o trade-off: usar `authIds[]` so para consumidor programatico; para dashboard/relatorio que humanos abrem clicando, usar protecao por query param (`?key=...`) checada no proprio `.StopV2Step`.

## 0.18.0
### Adicionado
- **Regra para resolver `account_name` a partir de um link de dashboard, na skill `set-account`.** Documentado que em qualquer link `https://{account_name}.app.apipass.com.br/...` (dashboard, executions, flow/setup, etc.) o `account_name` e o subdominio antes de `.app.apipass.com.br` -- deve ser extraido direto e usado no `apipass_login`, sem perguntar ao usuario. Distinto do link de SSO/Keycloak (`https://sso.apipass.com.br/keycloak/realms/{realm}/...`), onde o realm ja vem explicito na URL.

## 0.17.1
### Corrigido
- **`jsonSchema` solto em `responses[]` do StopV2Step e aceito mas ignorado pelo gerador de OAS.** Confirmado construindo os fluxos master da integracao LH<>CELK (conta TOPMED): um `jsonSchema` colocado como irmao de `responseData`/`groups`/`description` (fora do objeto `oas`) passa por `save_flow_development`/`create_version`/`publish_flow` sem nenhum erro, mas `generate_oas_documentation` ignora o campo -- o response gerado fica sem `content`/`schema`. O shape correto, confirmado lendo um fluxo real de outra conta com OAS de response funcionando, e aninhar dentro de `oas`: `{ "oas": { "mediaType": "application/json", "headers": [], "jsonSchema": "<string>" } }` -- ja documentado em `apipass-patterns`, mas sem o alerta sobre a variante incorreta. Nova linha na tabela de armadilhas de `apipass-gotchas` e aviso adicionado em `apipass-patterns`.

## 0.17.0
### Adicionado
- **Login/auth: agente faz poll de `apipass_auth_status` automaticamente em vez de esperar o usuario confirmar.** Antes, apos `apipass_login` retornar a `authorizeUrl`, o agente ficava bloqueado esperando o usuario avisar ("go", "tenta de novo") apos autorizar no navegador — nao havia sinal automatico de conclusao. Documentado nas skills `apipass-gotchas` (linha `login_necessario` na tabela de armadilhas) e `set-account` (passo 3 do fluxo de login): o agente deve consultar `apipass_auth_status` sozinho, a cada poucos segundos, ate `authenticated: true` (ou timeout de alguns minutos), e so entao prosseguir com a acao original — sem exigir confirmacao manual do usuario. Validado empiricamente: `expiresInSeconds` sobe para o valor cheio apos a autorizacao no navegador, confirmando a emissao de um token novo.

## 0.16.5
### Corrigido
- **Headers de `.service.http.HttpRequest` usam `label`/`value`, nao `key`/`value` -- e sao descartados silenciosamente se o nome do campo estiver errado.** Confirmado com fluxo real do catalogo (`Consulta Cliente - Sistema A`): um header montado como `{"key": "...", "value": "..."}` e aceito sem erro pelo `save_flow_development` e pela execucao, mas nunca e enviado. Alem disso, os campos de nivel raiz `bearerToken` e `contentType` do stepSkeleton NAO sao aplicados de fato a requisicao (teste de eco via httpbin.org): o header Authorization nunca chega e o Content-Type real e sempre text/plain. A unica forma funcional e configurar Authorization/Content-Type manualmente no array `headers` com `label`/`value`. Documentado em `build-flow` (secao "Step HTTP", com exemplo completo de header OAuth), `apipass-actions` (nota no exemplo de HttpRequest) e duas novas linhas na tabela de armadilhas de `apipass-gotchas`. Confirmado empiricamente construindo o fluxo "Sincronizacao de Leads: PostgreSQL para Pipedrive" (conta demonstracao, flowId 7c88215c-b2e9-4351-abdf-eded94f46be4).

## 0.16.4
### Corrigido
- **Removida a afirmacao de que existe um `.body` universal para toda saida de step, nas skills `apipass-actions`, `build-flow` e `apipass-agent-actions`.** Cada tipo de step tem seu proprio shape de saida: steps baseados em HTTP (**HTTP** e **NodeJS**, que roda sobre um mecanismo HTTP por baixo) encapsulam o resultado em `.body`/`.headers`; mas actions de catalogo com shape proprio nao usam `.body` -- ex. `SQL_QUERY` expoe `.result`/`.rowCount`/`.updateCount` diretamente, e o item atual dentro de um `LoopCanvas` e exposto em `.data` (`{{$.l1.data.campo}}`). Confirmado empiricamente em fluxos reais da conta demonstracao: `{{$.a0.updateCount}}` (SQL_QUERY de INSERT), `$.l0.data` (item de loop em NodeJS) e `{{$.a0.result}}`/`$.l1.data.campo` (SELECT usado como source de LoopCanvas, execucao de teste com 8 registros). Sempre confirmar o shape real via `get_action_struct` ou `get_flow_development` em vez de assumir `.body` por padrao.
- **Corrigida a mesma imprecisao para as acoes de IA satelites, em `apipass-agent-actions` e `build-agent-flow`.** Satelites do agente (modelo, memoria, embedding, document loader, splitter) se ligam ao hub via `*RouteConfigId`, fora da cadeia `nextSteps` -- eles nao geram saida referenciada por interpolacao em outros steps, entao a afirmacao anterior de que "seguem `.body`" nao se aplica. A unica acao de IA fora do agente com saida usada downstream e o `CHATGPT_CREATE_COMPLETION` (completion simples, nao-agentica): esse sim e um step HTTP por baixo e usa `.body` normalmente.

## 0.16.3
### Corrigido
- **Sintaxe de interpolacao do token OAuth em step HTTP generico (`.service.http.HttpRequest`) com `authId`/`authProvider` no proprio step.** Confirmado empiricamente (fluxo "Sincronizacao de Leads - PostgreSQL para Pipedrive", conta demonstracao) que o campo correto e `{{$.authorization.access_token}}` -- **sem** o id da autorizacao no caminho. A forma antes sugerida implicitamente, `{{$.authorization.<authId>.access_token}}`, nao resolve: o `authId`/`authProvider` no topo do step ja escopa qual autorizacao esta em uso, e `{{$.authorization.<campo>}}` acessa os campos dessa autorizacao ja escopada (os mesmos listados por `get_authorization_interpolation_fields(authId)`). Atualizado nas skills `apipass-actions` (secao "Autorizacoes"), `build-flow` (secao 2c) e `apipass-gotchas` (nova linha na tabela de armadilhas de construcao de fluxo).

## 0.16.2
### Adicionado
- **`apipass-gotchas`: `save_flow_development` pode apagar edicao manual feita na UI.** Documentado que `save_flow_development` reenvia o array de steps inteiro (nao e um patch/diff) — se o payload for montado a partir de uma leitura antiga (de antes de um ajuste manual do usuario no canvas), o save sobrescreve e apaga essa mudanca sem aviso. Correcao: sempre rodar `get_flow_development` de novo imediatamente antes de montar o payload de uma edicao.
- **`apipass-gotchas`: nova secao "Environments e variaveis de stage".** Armadilhas documentadas, aprendidas construindo a integracao VNDA <> Opinioes Verificadas (cliente KURMYHOME): nome de stage precisa ser snake_case (`STAGE002` se tiver hifen); e uma variavel nova so aparece no environment depois de cadastrada a nivel de conta com `create_variable_definition` (antes so era possivel preencher valor de variaveis ja cadastradas, pela interface web).

## 0.16.1
### Adicionado
- **`apipass-gotchas`: secao "Fuso horario dos timestamps"** no fluxo de debug de execucao. Documenta que `startTime`/`finishTime` das tools de log vem em UTC, enquanto a UI da plataforma exibe no fuso local da conta — orienta converter antes de reportar horarios ao usuario.
- **`apipass-gotchas`: secao "Evidencia junto da conclusao"** no fluxo de debug de execucao. Reforca o padrao de comparacao erro vs. sucesso: ao concluir causa raiz, anexar o `read_step_payload` comparativo (request identico, resultado diferente) junto do veredito, em vez de so afirmar a conclusao em prosa.

### Corrigido
- **Campos obrigatorios do Loop (`loopType`/`source`) na skill `build-flow`.** Documentado que o `.utility.loop.LoopCanvas` precisa de `loopType: "EACH_ITEM"` E `source: "{{$.aN.body}}"` explicitos — sem `loopType`, a UI pode mostrar "Item de Array" como valor de exibicao no dropdown "Tipo de Loop", mas a configuracao real nao fica persistida e a execucao roda indefinidamente (nunca termina o loop). O campo "Origem" da UI le de `source`, nao de `valid` — manter os dois preenchidos com o mesmo array (fluxos de referencia reais tem ambos, redundantes). Cada step dentro de `loopSteps` (incluindo `l1StartLoop`/`l1999`) tambem precisa de `previousSteps` e `positionX`/`positionY` — sem isso o sub-canvas do loop nao renderiza os nos ao abrir o step na UI (mesmo bug do canvas principal, mas dentro do loop).
- **Valor exato de `deleteStrategy` no trigger AMS nas skills `apipass-patterns` e `build-flow`.** O valor correto para retry automatico e `"ON_FLOW_SUCCESS"` — **nao `"ON_SUCCESS"`**, que constava anteriormente na skill `apipass-patterns` (valor plausivel mas inexistente). O engine aceita `"ON_SUCCESS"` no `save_flow_development` sem erro, mas a UI nao reconhece o valor ao reabrir o step: o dropdown "Estrategia de remocao da mensagem" aparece vazio e o campo dependente `defaultVisibilityTimeout` (numero, em segundos) tambem aparece vazio mesmo ja salvo. Sintoma identico ao bug do Loop acima — sempre confirmar valores de enum reabrindo o step na UI apos o save. Documentado tambem que `defaultVisibilityTimeout` deve cobrir o tempo maximo de execucao do fluxo, independente do delay de entrega da fila (que atua so na primeira entrega da mensagem).

## 0.16.0
### Adicionado
- **Padrao de diagramas de sequencia SVG->PNG na skill `document-flows`.** A secao 7 foi reescrita com o padrao validado em producao (projeto BMES — Nuvemshop <> Opinoes Verificadas):
  - Pacote correto para Windows: `@resvg/resvg-js` (substitui `sharp`, que e problematico no Windows). Configuracao obrigatoria: `font: { loadSystemFonts: true }` — sem essa flag o resvg nao encontra fontes e renderiza texto invisivel, quebrando o diagrama visualmente.
  - Regra de execucao: o script `.js` deve rodar do mesmo diretorio que contem `node_modules/`; rodar de outro diretorio causa MODULE_NOT_FOUND.
  - Shape do SVG gerado manualmente (swimlane): participantes com caixas azuis, linhas de vida tracejadas, setas horizontais com texto acima, self-messages como loop retangular com texto em italico, faixas de separador (loop/grupo) em azul claro.
  - Alturas dinamicas por tipo de mensagem: seta normal=44px, self-message=44px, separador=36px — calculadas antes de renderizar para o SVG ter altura exata e nao cortar o conteudo.
  - Conversao DXA->pixels para `ImageRun`: `dxaToPx(dxa) = Math.round(dxa * 96 / 1440)`. Dimensoes calculadas mantendo proporcao do SVG em relacao a largura util da pagina (9071 DXA para A4 ABNT).
  - Removida a referencia errada ao pacote `sharp` que constava na secao anterior.

## 0.15.0
### Adicionado
- **Regra critica de `coreRouteType` em links `nextSteps` para actions.** Documentado que ao apontar um `nextSteps` para um step do tipo `.service.actions.Action` (MEMORY_STORE_SET/GET, PROJECT_STORE_SET/GET, LOGGER, AMS_SEND_MESSAGE, AOS_*, etc.), o objeto de link deve incluir `"coreRouteType"` com o mesmo valor do step de destino — sem esse campo o engine nao consegue resolver a URL do microsservico e a execucao falha com "Method and URL are required, check your flow configuration.", mesmo que o step de destino esteja configurado corretamente. `save_flow_development` e `publish_flow` aceitam o specflow sem reclamar; o erro so aparece em execucao.
  - `apipass-gotchas`: nova linha na tabela "Construcao de fluxo" com sintoma, causa e correcao.
  - `apipass-patterns`: nova secao "Regra critica — `nextSteps` para steps de acao" com shape correto do link e aviso sobre comportamento silencioso no save/publish.

## 0.14.0
### Adicionado
- **Padroes de AMS (filas assincronas) e AOS (Object Store) na skill `apipass-patterns`.** Nova secao AMS: trigger `TriggerAMSConsumeMessage`, step `AMS_SEND_MESSAGE`, convencao de nome de fila com `{{$.stage.name}}-`, `deleteStrategy`, acesso ao payload no subfluxo consumidor. Nova secao AOS: autorizacao `APIPASS_OBJECT_STORE`, convencao database/colecao, shapes completos de `AOS_FIND_ONE_BY_QUERY`/`AOS_UPDATE`/`AOS_INSERT`/`AOS_DELETE`, padrao CRUD GET/POST/PATCH, NodeJS para query `$set`. Skill `build-flow` ganhou uma referencia curta a essas secoes (sem duplicar o conteudo).
- **Regras de review para AMS e AOS na skill `review-flow`.** Secao 4e-bis: 7 regras AMS (AMS1-AMS7) — fila hardcoded, `failOnError`, master nao retorna imediatamente, `deleteStrategy`, idempotencia, fila divergente, ausencia de idCorrelacao. Secao 4f-bis: 8 regras AOS (AOS1-AOS8) — database hardcoded, `authProvider` ausente, filter vazio em UPDATE/DELETE, query inline, INSERT sem `_id` customizado, escritas sem verificacao de erro, colecao com sufixo de ambiente, GET sem verificacao de documento nulo.

## 0.13.0
### Mudancas
- **Renderizacao do canvas de Agente de IA (`endpointDefinitions`).** Skills `build-agent-flow` e `apipass-agent-actions`: documentado que os campos `*RouteConfigId` fazem o fluxo EXECUTAR, mas o designer so DESENHA as arestas hub-and-spoke se cada no tiver `endpointDefinitions` (hub/ingestor com `bottomEndpoints`; satelites com `targetPosition: "Top"`). Inclui exemplo JSON completo da cadeia de ingestao (ingestor/loader/embedding/splitter) com os endpoints canonicos. Antes a ausencia desses metadados gerava canvas quebrado / agente "sem modelo" mesmo com a execucao funcionando.
- **`label` de porta deve ser chave i18n real ou texto literal** — chave inexistente (ex. `VECTOR_STORE.EMBEDDING`) aparece crua no canvas; use `AI_AGENT.MODEL`/`.MEMORY`/`.TOOLS`, `DOCUMENT_LOADER.TEXT_SPLITTER`, ou literal (`"Embedding"`).
- **Splitter obrigatorio.** `build-agent-flow`/`apipass-agent-actions`: todo `FILE_DOCUMENT_LOADER`/`URL_DOCUMENT_LOADER` exige um `DOCUMENT_SPLITTER_*` ligado via `documentSplitterRouteConfigId` (antes tratado como opcional). Documentado tambem o padrao de ingerir TEXTO PURO via `WRITE_FILE` + loader `TEXT`.
- **Descoberta de fluxos no `apipass-researcher`.** Agente ganhou as tools `list_projects` e `list_flows` (antes so tinha `get_flow_development`, que exige um flowId conhecido) e orientacao para ler um fluxo real ao montar acoes de IA — `list_actions` pode truncar e ignorar o filtro `group`, escondendo os grupos `AI`/`VECTOR_STORE`/`CHAT_MEMORY`. Evita concluir que um campo "nao existe" por ausencia no catalogo.
- **Gotchas de teste/execucao.** Skill `apipass-gotchas`: `run_test_flow` so roda a versao PUBLICADA e retorna vazio (cicle save → version → publish → test); payload de TEST chega em `$.trigger` (nao `$.trigger.body`) — recomendado NodeJS normalizador como 1o passo; erro transitorio do Atlas Search Index (`code 125`) passa no retry; render por `endpointDefinitions` e splitter obrigatorio.
- Caveat de subagentes: descoberta dependente de MCP fica na thread principal — Explore/researcher rodam em sessao de auth separada e caem em `login_necessario` (token nao compartilhado).

## 0.11.2
### Mudancas (breaking)
- **Nomenclatura "stage" -> "environment" tambem nos nomes de tool e parametros** (acompanha o servidor MCP 0.11.0). Skills, hook de confirmacao e docs atualizados para `list_environments`, `get_published_environments_for_flow` e o parametro `environmentId` (antes `stageId`) em `publish_flow`, `unpublish_flow`, `create_test_flow`, `run_test_flow`, `get_execution_summary` e nas tools de environment/OpenAPI. Os endpoints HTTP e as chaves do backend seguem com `stage`/`stageId` (contrato inalterado). O hook `confirm-publish.js` le `environmentId` (com fallback para `stageId`).

## 0.11.1
### Mudancas
- **Terminologia "stage" -> "environment"** nos textos das skills, do hook de confirmacao e da documentacao (`apipass-patterns`, `build-flow`, `review-flow`, `confirm-publish.js`, README, PLANO-FASE-1). Os contratos da API permanecem intactos — campos (`stageId`), tokens de runtime (`{{$.stage.*}}`), endpoints (`/stage`) e nomes de tools (`list_stages`, `get_published_stages_for_flow`) nao mudaram. Alinha o vocabulario com a futura renomeacao na UI.
- Sincronizada a versao do plugin em `marketplace.json` (estava defasada em 0.10.0) com `plugin.json`.

## 0.11.0
### Adicionado
- **Documentacao OpenAPI (OAS) em fluxos com RestTrigger.** Skill `apipass-patterns`: nova secao "Documentacao OpenAPI (OAS)" com o shape completo de `responses[].oas` no StopV2Step (`mediaType`, `jsonSchema` como string, `headers`), exemplo com 3 respostas (201/400/422) e regras de condicao (`INPUT_IS_NOT_NULL` para validacao, `TEXT_DOES_NOT_MATCH "OK"` no `flowExecution.status` para erros de processamento). Skill `build-flow`: secao RestTrigger atualizada para deixar claro que `jsonSchema` alimenta tanto a validacao quanto o Swagger publico; secao "Step de fim" agora documenta a obrigatoriedade do campo `oas` em fluxos REST e remete a `apipass-patterns` para o shape completo.

## 0.7.0
### Adicionado
- **Gate de confirmacao antes de publicar/executar em qualquer stage.** Novo hook `PreToolUse` (`hooks/hooks.json` + `hooks/confirm-publish.js`) que intercepta `publish_flow`, `unpublish_flow` e `run_test_flow` e SEMPRE forca um prompt de confirmacao do usuario (`permissionDecision: "ask"`), independentemente de allowlist/permissoes. A razao do prompt nomeia a operacao e o alvo (fluxo/stage/versao). Enforcement no nivel do harness, nao dependente do modelo.

## 0.5.2
### Corrigido
- Status dos logs de execucao unificado para `OK`/`ERROR` (antes o swagger de observability emitia `COMPLETED`/`FAILED`, inconsistente com o status de step). Skill `apipass-gotchas`: o passo de debug agora filtra erros com `status: "ERROR"` e documenta o enum `RUNNING | OK | ERROR | STOPPED` (OK = sucesso, ERROR = erro) para log de fluxo e de step. Requer servidor MCP com o client regenerado.

## 0.5.1
### Mudancas
- Skill `apipass-gotchas`: secao "Leitura de fluxos grandes" atualizada com o caso de **loops** — em servidores MCP < 0.5.1 o slim nao limpava `previousSteps` dentro de `loopSteps`, fazendo um unico `LoopCanvas` estourar ~60k chars mesmo com `pageSize` baixo; documenta o workaround e que a partir do servidor 0.5.1 o slim e recursivo.
- Skill `build-flow`: adicionados exemplos de **trigger REST** (`image: "api"` — `"rest"` renderiza icone quebrado) e de **loop** com a regra de usar SEMPRE o v3 `.utility.loop.LoopCanvas` (`loopSteps` + `.StartLoop`/`.StopLoop`); `.utility.loop.LoopUtility`/`LoopUtilityV2` estao descontinuados.
- Skill `build-flow`: secao "Posicoes" reforca que `save_flow_development` REESCREVE o fluxo e que todo step (e filho de `loopSteps`) sem `positionX`/`positionY` volta para `(0,0)` — ao editar, preservar as posicoes do `get_flow_development`; `loopSteps` usam espaco de coordenadas proprio.
- Skill `build-flow`: nova secao "Tipos fixos canonicos" — tabela com o `type`/grupo/`image` corretos de Switch (`.utility.switchutility.SwitchUtility`, grupo `switchutility`), ErrorHandler (`.utility.error.ErrorHandler`, grupo `error`), Loop/Stop, + exemplo de estrutura do Switch (`cases`/`defaultStepId`/condicoes). Evita inventar `.conditional.SwitchV2`/`.errorhandler.ErrorHandler` (aceitos no save, mas a UI nao abre).

## 0.4.1
### Mudancas
- Skill `build-flow` atualizada com os padroes obrigatorios de estrutura de steps (IDs trigger/a0..aN/a999, trigger scheduler, step de fim, conexoes/UUIDs, posicoes, regra universal do `.body` para saida de steps, shapes de NodeJS/HTTP/acao do catalogo e campos obrigatorios).

## 0.4.0
### Adicionado
- **Consumo/uso (observability)**: `get_execution_summary` (serie temporal: daily/hourly/monthly/flow, com stageId/order/sortBy) e novo `get_usage_summary` (agregado da conta: total/average/flow-engine-usage, com accountId). Skill `apipass-usage` para analise de consumo.

## 0.3.0
### Mudancas
- **Servidor MCP multi-usuario (hospedavel).** Sessoes por conexao (Mcp-Session-Id), token por sessao em memoria (interface pronta para Redis), e refresh single-flight por sessao.
- **Login por usuario:** `apipass_login(account_name)` resolve o realm de cada um; sem token, as ferramentas instruem o login (nao auto-logam pois o realm depende do account_name).
- **Callback OAuth publico** (`/oauth/callback` no proprio servidor, derivado de `OAUTH_PUBLIC_BASE_URL`) — substitui o loopback localhost; registrar como redirect_uri no Keycloak por realm.
- Pagina de callback com botao "Voltar ao Claude".
- Skill `set-account` reescrita para o fluxo de login por sessao.

## 0.3.0
### Adicionado
- **Skill `document-flows`** — gerador de documentacao de integracoes (Word/PDF) a partir dos fluxos de um projeto APIPASS. Le os fluxos direto da APIPASS via MCP (`list_projects` -> `list_flows` -> `export_flow_json`/`get_flow_development`), filtra rascunhos/legados, extrai acionamento/etapas/infos tecnicas (filas AMS, collections MongoDB, APIs externas) e descricoes dos comentarios `//` no codigo dos steps, e monta o documento (capa parametrizada pelo cliente -> visao geral -> secao por fluxo -> tratamento de erros) delegando a montagem do `.docx` a skill `anthropic-skills:docx`. Diagramas de sequencia opcionais. Substitui o procedimento manual antigo (scripts `mdlz-engine.js`/`gerar-diagramas.py`/`inject-diagramas.py`), tornando-o reproduzivel.

## 0.2.2
### Mudancas
- **Modelo de colocacao por `source`** (em vez de shapes hardcoded): a descoberta do NIVEL dos campos passa a seguir o `source` da acao. `fixed` → campos no topo do step, montados a partir do **`stepSkeleton`** que o `list_actions` agora entrega (requer `apipass-mcp-server` >= 0.2.2). `catalog` (`.service.actions.Action`/`.CustomAction`) → config em `inputData`, schema via `get_action_struct`. `mappingAttributes` fica `{}` nos dois casos.
- **`apipass-actions`**: tabela do modelo `source` → nivel → como obter; corrigida a afirmacao antiga de que os campos iam "dentro de `mappingAttributes`".
- **`apipass-researcher`**: passa a usar o `stepSkeleton`/`inputData` conforme o `source`, sem exigir `flowId` nem marcar incognita de nivel. Le um fluxo real so para campos estruturais (responses/cases/loopSteps) ou divergencia. Elimina o round-trip de `get_flow_development` para praticamente todas as acoes, nao so 3.
- **`apipass-gotchas`**: regra de colocacao reescrita em torno de `fixed` (topo/stepSkeleton) vs `catalog` (`inputData`).

## 0.2.0
### Adicionado
- **Publicacao de fluxo**: `publish_flow` / `unpublish_flow` + leituras `list_stages`, `get_published_stages_for_flow` (descobrir stageId/historyId).
- **Versionamento**: `create_version` (snapshot, pre-requisito de publicar) + `list_flow_versions`, `get_version`.
- **Teste de fluxo**: `run_test_flow` (executa com payload no stage), `create_test_flow`, `list_test_flows`.
- **Re-execucao e parada (Fase 2)**: `retry_execution_new/replace`, `batch_retry_new/replace`, `*_by_filter`, `stop_execution`, `get_batch_retry_queue_stats`.
- **Catalogo completo de acoes**: `list_actions` mescla catalogo do banco (API) + acoes fixas do codigo, com `fields` (struct) extraido das classes, `groupLabel` (i18n) e filtros `group`/`kind`. Dedupe contra o repo `actions` (connectors que ja retornam via API).
- **Login OAuth nao-bloqueante**: `apipass_login`, `apipass_auth_status`, `apipass_logout`; qualquer tool sem token devolve a URL de login na hora. Tela de callback estilizada.
- **Validacao estrutural** no `save_flow_development` (ids unicos, contadores, campos obrigatorios) com normalizacao de defaults.
- **Compactacao** de respostas verbosas (catalogo/logs).

### Mudancas
- Skills renomeadas para o vocabulario APIPASS: `build-flow`, `research-action`, `apipass-actions`, `set-account` (+ `apipass-patterns`, `apipass-gotchas`).
- Operacoes com efeito colateral exigem `confirm: true` e confirmacao do usuario.

## 0.1.0
- Versao inicial: scaffold do marketplace/plugin, servidor MCP (OAuth2+PKCE via Keycloak atras do API Gateway), ferramentas de catalogo, projetos, construcao de fluxo e leitura de logs.
