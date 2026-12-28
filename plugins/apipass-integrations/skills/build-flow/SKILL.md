---
name: build-flow
description: |
  Construir ou modificar fluxos de integracao na APIPASS. Use sempre que o usuario pedir para criar, construir ou alterar um fluxo — "construa um fluxo que...", "crie uma integracao para...", "automatize X", "modifique o fluxo que...".

  Ponto de entrada para TODA construcao/modificacao de fluxo. Carregue ANTES de chamar create_flow / save_flow_development.
disable-model-invocation: false
---

# Construir Fluxo na APIPASS

Siga este processo. Nao pule o planejamento. A fonte da verdade vive no workspace da APIPASS via ferramentas MCP — nunca edite JSON local.

> **Fluxo de Agente de IA?** Se o pedido envolve um agente de IA, RAG ou base de conhecimento (`.service.ai.AiAgent`, modelos LLM, memoria, tools, vector store, embeddings), a topologia e **hub-and-spoke** — diferente da cadeia linear deste guia. Carregue a skill `build-agent-flow` (ele reaproveita a mecanica compartilhada daqui). Uma chamada simples ao ChatGPT sem tools (`CHATGPT_CREATE_COMPLETION`) e um passo linear normal e fica neste guia.

## 0. Autenticacao
As ferramentas operam como o usuario autenticado (Keycloak). Se alguma retornar `status: "login_necessario"` com uma `authorizeUrl`, mostre a URL ao usuario, peca para autorizar no navegador e refaca a acao. O token renova sozinho.

## 1. Planejar (antes de qualquer chamada que escreve)
- Esclareca a intencao: gatilho (trigger), acoes envolvidas, tratamento de erro, casos de borda.
- Veja o contexto: `list_projects` e, se aplicavel, `list_flows(projectId)`.
- Ha etapas independentes entre si (ex. consultas a APIs diferentes)? Proponha caminhos paralelos (secao 2b, "Caminhos paralelos") e combine o que acontece se um deles falhar.
- Faca 2-3 perguntas de design numa unica mensagem. Confirme o plano antes de construir.

## 2. Pesquisar as acoes (catalogo)
Cada passo do fluxo e uma **acao** do catalogo. Para saber o `type` exato e o shape do `mappingAttributes`, delegue ao subagente `apipass-researcher` (se a sua ferramenta suportar subagentes) ou siga a skill `research-action`. Nunca invente nomes/valores de campo — descubra via `get_action_struct` ou lendo um fluxo existente com `get_flow_development`.

> Se uma das acoes for um Agente de IA (`.service.ai.AiAgent`) ou da familia de IA (modelos LLM, memoria, tools, vector store, embeddings, document loader/splitter), pare e use a skill `build-agent-flow` — a montagem desses passos e por `*RouteConfigId` (hub-and-spoke), nao por `nextSteps`.

## 2b. Padroes obrigatorios de estrutura de steps

Siga os padroes abaixo ao montar o array de steps. Nunca invente IDs, tipos ou imagens.

### IDs dos steps
- Trigger sempre: `id: "trigger"`
- Steps sequenciais: `id: "a0"`, `"a1"`, `"a2"`, etc.
- Step de fim sempre: `id: "a999"`
- Os contadores `lastGeneratedStepId`/`lastGeneratedLoopId` sao calculados pela API — nao envie

### Trigger scheduler
```json
{
  "id": "trigger",
  "trigger": true,
  "label": "Início",
  "image": "scheduler",
  "nodeSize": "small",
  "type": ".trigger.scheduler.TriggerScheduler",
  "cron": "0 8 * * 1-5",
  "zoneId": "America/Sao_Paulo",
  "concurrentExecutions": 1,
  "timeFormat": "dd/MM/yyyy HH:mm",
  "timestamp": false,
  "previousSteps": [],
  "nextSteps": [{ "id": "a0", "type": "...", "sourceUUID": "integration-step-uuid-sourceEndpoint-trigger", "targetUUID": "integration-step-uuid-targetEndpoint-a0" }]
}
```

### Trigger REST (webhook)
A imagem do trigger REST é **`"api"`** (NÃO `"rest"` — `"rest"` renderiza imagem quebrada).
```json
{
  "id": "trigger",
  "trigger": true,
  "label": "Início",
  "image": "api",
  "nodeSize": "small",
  "type": ".trigger.rest.RestTrigger",
  "path": "recebe-info",
  "methods": ["POST"],
  "mediaType": "application/json",
  "authProvider": "ENDPOINT",
  "idempotencyStrategy": "NONE",
  "headers": [],
  "params": [],
  "previousSteps": [],
  "nextSteps": [{ "id": "a0", "type": "...", "sourceUUID": "integration-step-uuid-sourceEndpoint-trigger", "targetUUID": "integration-step-uuid-targetEndpoint-a0" }]
}
```

**Validacao de payload e documentacao OpenAPI (JSON Schema):** use o campo `jsonSchema` com o schema serializado como **string** (com `\r\n`). NÃO use `requestBodySchema` — esse campo nao aparece na UI. O `jsonSchema` serve para **duas finalidades**: validar a requisicao E alimentar o Swagger publico gerado pela APIPASS. Exemplo:
```json
{
  "jsonSchema": "{\r\n  \"type\": \"object\",\r\n  \"properties\": {\r\n    \"strCodigoOuItem\": { \"type\": \"string\", \"example\": \"FILTRO\" },\r\n    \"tambemBuscarViaDescricaoItem\": { \"type\": \"boolean\", \"example\": true }\r\n  },\r\n  \"required\": [\"strCodigoOuItem\"],\r\n  \"example\": { \"strCodigoOuItem\": \"FILTRO\", \"tambemBuscarViaDescricaoItem\": true }\r\n}\r\n"
}
```

**`{{$.trigger.queryParams.*}}` NAO decodifica `+` como espaco.** Um `<form method="GET">` (ex. filtro de dashboard com `<select>`) codifica espacos em valores como `+` na query string — convencao classica de `application/x-www-form-urlencoded`. O `RestTrigger` da APIPASS decodifica `%XX` normalmente, mas **preserva o `+` literal** em vez de converte-lo para espaco. Um valor como `?cliente=Contoso+Seguros` chega em `queryParams.cliente` como a string `"Contoso+Seguros"`, nao `"Contoso Seguros"` — qualquer comparacao/filtro subsequente (`===`, `.indexOf(...)`) contra um valor com espaco real nunca da match, silenciosamente (sem erro, sem log). **Fix:** decodifique manualmente todo `queryParam` que possa conter espaco, ANTES de usar em filtro ou echo: `function decodePlus(v) { return (v || '').replace(/\+/g, ' '); }`. Vale para qualquer valor vindo de um `<select>`/`<input>` de formulario GET — nao so nomes de cliente, mas categorias/status com espaco no proprio nome (ex. `"Dúvida / Solicitação"`).

**`RestTrigger` pode exigir Authorization via `authIds[]` — mas isso quebra link clicavel.** E possivel setar `authProvider: "ENDPOINT"` + `authIds: ["<authId>"]` (array, nao o `authId` singular) apontando pra uma credencial `ENDPOINT`. Isso faz a plataforma validar o header `Authorization` da requisicao real contra o `token` guardado na credencial **antes mesmo do fluxo executar** — e uma protecao de verdade a nivel de plataforma (sem header → 401 automatico; com o token, cru ou `Bearer <token>` → 200), nao uma checagem manual dentro do fluxo. **Trade-off:** como exige um header HTTP customizado, **nao funciona com um link clicado direto no navegador** (browsers nao anexam `Authorization` numa navegacao simples) — serve so para chamada programatica (outro sistema/script). Se o caso de uso e um dashboard/relatorio que humanos abrem clicando num link, use protecao via query param (`?key=...`, checada dentro do proprio fluxo no `.StopV2Step` com `groups`/`TEXT_DOES_NOT_MATCH`) — mais fraca (chave na URL, sem log de acesso), mas e a que funciona pra esse caso. **Pergunte ao usuario antes de sugerir/implementar auth por header num RestTrigger** — so faz sentido se o consumidor for outro sistema, nao um humano clicando num link.

### Trigger MCP Tool (ferramenta de agente de IA)
Use quando o fluxo vai ser **ferramenta de um MCP Server** (um agente de IA chama o fluxo). So fluxos com este trigger podem ser vinculados a um servidor — a montagem do servidor fica na skill `build-mcp-server`. A imagem e **`"mcp_tool"`**.
```json
{
  "id": "trigger",
  "trigger": true,
  "label": "Início",
  "image": "mcp_tool",
  "nodeSize": "small",
  "type": ".trigger.mcp.McpToolTrigger",
  "description": "Consulta o saldo em estoque de um produto pelo SKU",
  "readOnlyHint": true,
  "destructiveHint": false,
  "idempotentHint": true,
  "openWorldHint": false,
  "inputSchema": "{\n  \"type\": \"object\",\n  \"properties\": {\n    \"sku\": { \"type\": \"string\", \"description\": \"SKU do produto\" }\n  },\n  \"required\": [\"sku\"]\n}",
  "previousSteps": [],
  "nextSteps": [{ "id": "a0", "type": "...", "sourceUUID": "integration-step-uuid-sourceEndpoint-trigger", "targetUUID": "integration-step-uuid-targetEndpoint-a0" }]
}
```
- **`inputSchema`** (obrigatorio) — JSON Schema dos argumentos da ferramenta, como **string** (o editor grava o texto digitado; objeto tambem e aceito). A raiz precisa ser `"type": "object"`; sem `$schema` vale o draft 2020-12 (tambem aceita 2019-09 e draft-07). O `save_flow_development` recusa schema invalido. Ferramenta sem argumentos: `{"type":"object","properties":{}}`. E o contrato que o agente usa para montar a chamada: descreva cada propriedade (`description`) e marque as obrigatorias.
- **Anotacoes** (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) — dizem ao agente o risco de chamar a ferramenta. Sem valor, o runtime assume o pior caso: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: true`. Uma consulta pura deve declarar `readOnlyHint: true` e `destructiveHint: false`.
- **`description`** (opcional) — so documenta o fluxo para quem monta o servidor; **nao** vai para o agente. O texto que o agente ve e o `title`/`description` do vinculo com o servidor (skill `build-mcp-server`).
- **Argumentos:** chegam em **`{{$.trigger.body.<campo>}}`** (no NodeJS, `$.trigger.body.<campo>`) — **nao** em `$.trigger.<campo>`, que resolve vazio sem erro. Ja vem validados contra o `inputSchema`: argumento obrigatorio ausente e recusado antes de o fluxo rodar. O trigger tambem expoe quem chamou em `$.trigger.caller`: `server` (`id` = Server ID, `name`, `environmentName`), `tool` (o `name` do vinculo), `credential` (`type`, `id`) e `user`.
- **Resposta (step de fim):** o agente recebe o `body` da resposta escolhida do stop v2. Nesse trigger o **`responseData.status` e `SUCCESS` ou `ERROR`, nunca um codigo HTTP** (igual ao Child Flow). Qualquer valor diferente de `SUCCESS` — inclusive `"200"` — chega ao agente como **erro da ferramenta** (`isError`), mesmo com todos os steps `OK`. Monte uma resposta `default` com `status: "SUCCESS"` para o caminho feliz e as de erro com `status: "ERROR"` e `groups`. Execucao com erro, parada ou resposta `ERROR` chegam ao agente com o id da execucao e o `body` da resposta.
```json
"responses": [
  { "description": "Default", "default": true, "groups": [],
    "responseData": { "status": "SUCCESS", "contentType": "application/json", "headers": [], "body": "{{$.a0.body}}" } },
  { "description": "Erro",
    "responseData": { "status": "ERROR", "contentType": "application/json", "headers": [], "body": "{{$.a0.body}}" },
    "groups": [ { "rules": [ { "input": "{{$.flowExecution.status}}", "condition": "TEXT_DOES_NOT_MATCH", "expected": "OK" } ] } ] }
]
```
- **Tempo de espera:** a chamada espera o fluxo terminar ate um limite da plataforma (igual para todas as ferramentas); se estourar, o agente recebe erro com o id da execucao e o fluxo **continua** rodando. Mantenha o fluxo curto — processamento longo deve ir para fila (AMS) ou subfluxo assincrono.
- **Trocar o trigger** de um fluxo que ja e ferramenta (ou arquivar o fluxo) desfaz o vinculo com os servidores e descarta o nome da ferramenta — confira antes com `list_flow_mcp_servers(flowId)`.

### Loop — use SEMPRE o v3 (`LoopCanvas`)
O único tipo de loop válido é **`.utility.loop.LoopCanvas`** (image `"loop"`). Os tipos
`.utility.loop.LoopUtility` e `.utility.loop.LoopUtilityV2` foram **descontinuados** — nunca os use.

O `LoopCanvas` carrega o corpo do loop em `loopSteps` (NÃO em steps de topo). Início/fim do corpo são
`.StartLoop` (`l1StartLoop`) e `.StopLoop` (`l1999`); os passos do corpo usam ids `l1a0`, `l1a1`, … e
o contador de loops é calculado pela API a partir dos ids `l<n>`.

**Campos obrigatórios do loop — `loopType` E `source` (não só `valid`):**
- `loopType: "EACH_ITEM"` — **sem esse campo, a UI pode ATÉ mostrar "Item de Array" no dropdown "Tipo de Loop" (valor de exibição/default), mas a configuração real não fica persistida e a execução roda indefinidamente** (nunca termina o loop). Sempre setar explicitamente.
- `source: "{{$.aN.body}}"` — o array a iterar. **É esse campo que a UI lê para o campo "Origem"** quando `loopType` está configurado — não `valid`. Se só `valid` for preenchido (sem `loopType`), o campo "Origem" aparece vazio na UI mesmo com o step salvo.
- `valid: "{{$.aN.body}}"` (mesmo valor de `source`) — mantenha os dois preenchidos com o mesmo array; fluxos de referência reais têm ambos os campos, redundantes.
- Cada step dentro de `loopSteps` (incluindo `l1StartLoop` e `l1999`) também precisa de `previousSteps` (ver seção "Conexões entre steps" abaixo) e de `positionX`/`positionY` — sem isso, o sub-canvas do loop não renderiza os nós ao abrir o step na UI (mesmo bug do canvas principal, mas dentro do loop).

```json
{
  "id": "l1",
  "label": "Loop",
  "type": ".utility.loop.LoopCanvas",
  "image": "loop",
  "loopType": "EACH_ITEM",
  "source": "{{$.a3.body}}",
  "valid": "{{$.a3.body}}",
  "nextSteps": [{ "id": "a4", "type": "...", "sourceUUID": "integration-step-uuid-sourceEndpoint-l1", "targetUUID": "integration-step-uuid-targetEndpoint-a4" }],
  "loopSteps": [
    { "id": "l1StartLoop", "type": ".StartLoop", "image": "start", "label": "Início", "previousSteps": [], "positionX": 8043, "positionY": 8718,
      "nextSteps": [{ "id": "l1a0", "type": "...", "sourceUUID": "integration-step-uuid-sourceEndpoint-l1StartLoop", "targetUUID": "integration-step-uuid-targetEndpoint-l1a0" }] },
    { "id": "l1a0", "type": "...", "label": "...", "previousSteps": [{ "id": "l1StartLoop", "type": ".StartLoop", "label": "Início", "image": "start", "output": null }], "positionX": 8253, "positionY": 8718,
      "nextSteps": [{ "id": "l1999", "type": ".StopLoop", "state": "LINKED", "sourceUUID": "integration-step-uuid-sourceEndpoint-l1a0", "targetUUID": "integration-step-uuid-targetEndpoint-l1999" }] },
    { "id": "l1999", "type": ".StopLoop", "image": "stop", "label": "Fim", "previousSteps": [{ "id": "l1a0", "type": "...", "label": "...", "image": "...", "output": null }], "positionX": 8463, "positionY": 8718, "nextSteps": [] }
  ]
}
```

**Modo de repetição fixa (`loopType: "TIMES"`) — alternativa ao `EACH_ITEM`.** Quando o loop não
itera um array mas um número fixo de vezes ("Tipo de Loop: Repetição" na UI, configurado no
próprio step `.StartLoop`/"Início" do corpo, mas persistido nestes campos do `LoopCanvas` pai),
os campos mudam:
- `loopType: "TIMES"` (em vez de `"EACH_ITEM"`).
- `numberOfTimes: <N>` no lugar de `source`/`valid` — não há array a iterar, então não existe
  item atual exposto via `.data` nesse modo.
- `failOnError: false` no próprio `LoopCanvas` — confirmado em fluxo real publicado
  (`{"loopType":"TIMES","numberOfTimes":2,"failOnError":false}`): um erro dentro do corpo numa
  iteração não aborta automaticamente o loop inteiro.
- **A contagem de repetições é responsabilidade do próprio step de Loop** — não é necessário
  montar um Switch checando um índice de iteração só para limitar quantas vezes o corpo roda.
  Use esse modo para padrões de retry (tentar uma chamada; se falhar, tentar de novo até N
  vezes) sem simular um contador manualmente.
- Para sair do loop antes de esgotar as repetições configuradas (ex.: retry teve sucesso já na
  1ª tentativa), use `.utility.loop.BreakLoop` dentro de `loopSteps` — encerra o loop
  imediatamente e a execução segue para o `nextSteps` do próprio `LoopCanvas`, **sem passar
  pelo `.StopLoop` interno do corpo** (confirmado em fluxo real: o `nextSteps` de um
  `BreakLoop` fica vazio/implícito — ele não se liga a nenhum outro step dentro do loop, é um
  "salto" direto para fora). Para apenas avançar para a próxima iteração sem terminar o loop
  (deixar a iteração atual acabar sem break), simplesmente não chame `BreakLoop` nela — existe
  também `.utility.loop.ContinueLoop` (mesmo grupo/imagem) para isso.
- `get_flow_development` em fluxos com Loop grande (muitos steps de fallback dentro do corpo)
  pode truncar a resposta antes de alcançar os campos `loopType`/`numberOfTimes` do
  `LoopCanvas` pai — eles ficam depois do array `loopSteps` fechar no JSON, que pode ser grande
  o bastante para nunca ser alcançado pelo limite de tamanho da resposta. Não há alternativa
  via API para contornar isso; se precisar desse valor e a resposta truncar, pergunte
  diretamente a quem configurou o loop na UI em vez de insistir em rebuscar.

### Tipos fixos canonicos (NUNCA invente o `type`)
Esses steps "fixos" existem no catalogo (`list_actions`) — mas atencao ao **grupo**, que NAO bate com o rotulo visual. Filtrar pelo nome errado faz o catalogo parecer vazio e leva a inventar um `type` que o engine aceita no save mas a **UI nao abre**. Os types corretos:

| Step | `type` correto | grupo no catalogo | `image` |
|------|----------------|-------------------|---------|
| Switch / condicional | `.utility.switchutility.SwitchUtility` | `switchutility` | `switch` |
| Tratar erro | `.utility.error.ErrorHandler` | `error` | `error-route` |
| Loop (v3) | `.utility.loop.LoopCanvas` | `loop` | `loop` |
| Inicio/Fim do loop | `.StartLoop` / `.StopLoop` | `loop` | `start` / `stop` |
| Parar loop (break) | `.utility.loop.BreakLoop` | `loop` | `break-loop` |
| Continuar loop (continue) | `.utility.loop.ContinueLoop` | `loop` | (mesmo grupo `loop`) |
| Fim do fluxo | `.StopV2Step` | `stop` | `stop` |

NUNCA use `.conditional.SwitchV2`, `.errorhandler.ErrorHandler`, `.utility.loop.LoopUtility(V2)` — sao inventados/descontinuados e quebram o designer.

**Estrutura do Switch (`SwitchUtility`):** os ramos NAO-default ficam em `cases[]`; cada case tem `label`, `targetStepId`, `targetStepType` e `groups[].rules[]` (`{input, condition, expected?}`). O ramo default vai em `defaultStepId`/`defaultStepType`, e `default` recebe o LABEL do ramo default. Condicoes: `INPUT_IS_NULL`, `INPUT_IS_NOT_NULL`, `ARRAY_IS_NOT_EMPTY`, `TEXT_MATCHES`, `TEXT_DOES_NOT_MATCH`, `NUMBER_DOES_NOT_MATCH` (com `expected`). `nextSteps` lista os dois alvos (sem `state`).
```json
{
  "id": "a7", "label": "Tem anexo?", "type": ".utility.switchutility.SwitchUtility", "image": "switch",
  "default": "Sem anexo",
  "cases": [ { "label": "Tem anexo", "targetStepId": "a8", "targetStepType": ".service.http.HttpRequest",
    "groups": [ { "rules": [ { "input": "{{$.a6.body}}", "condition": "ARRAY_IS_NOT_EMPTY" } ] } ] } ],
  "defaultStepId": "a10", "defaultStepType": ".service.http.HttpRequest",
  "nextSteps": [ { "id": "a8", "type": "...", "sourceUUID": "...sourceEndpoint-a7", "targetUUID": "...targetEndpoint-a8" },
                 { "id": "a10", "type": "...", "sourceUUID": "...sourceEndpoint-a7", "targetUUID": "...targetEndpoint-a10" } ]
}
```

**Switch após HTTP — detectar erro por status code:** use `$.aN.headers.responseStatusCode` com `NUMBER_DOES_NOT_MATCH "200"` para rotear o case de erro; o caminho de sucesso fica como `default`. NÃO use `INPUT_IS_NOT_NULL` no body como proxy — o body pode estar preenchido mesmo em respostas de erro.

Quando o destino do case de erro é um ERROR_ROUTE, adicione `coreRouteType: "ERROR_ROUTE"` no nextStep correspondente e `defaultStepCoreRouteType: "ERROR_ROUTE"` no switch (se o default for o ERROR_ROUTE). Exemplo:
```json
{
  "id": "a2", "label": "Sucesso?", "type": ".utility.switchutility.SwitchUtility", "image": "switch",
  "default": "Sucesso",
  "cases": [ { "label": "Erro", "targetStepId": "a3", "targetStepType": ".service.actions.Action",
    "coreRouteType": "ERROR_ROUTE",
    "groups": [ { "rules": [ { "input": "{{$.a1.headers.responseStatusCode}}", "condition": "NUMBER_DOES_NOT_MATCH", "expected": "200" } ] } ] } ],
  "defaultStepId": "a999", "defaultStepType": ".StopV2Step",
  "nextSteps": [
    { "id": "a3", "type": ".service.actions.Action", "coreRouteType": "ERROR_ROUTE", "sourceUUID": "...sourceEndpoint-a2", "targetUUID": "...targetEndpoint-a3" },
    { "id": "a999", "type": ".StopV2Step", "sourceUUID": "...sourceEndpoint-a2", "targetUUID": "...targetEndpoint-a999" }
  ]
}
```

**ERROR_ROUTE como destino de Switch:** use o componente ERROR_ROUTE (NÃO um NodeJS) para tratar o erro e encaminhar ao stop. O output do ERROR_ROUTE é acessado via `$.aN.message` (não `.body`).
```json
{
  "id": "a3", "label": "Tratar Erro", "type": ".service.actions.Action",
  "actionId": "ERROR_ROUTE", "coreRouteType": "ERROR_ROUTE",
  "image": "https://s3.amazonaws.com/flow-manager-api-prd/actions/logo/ERROR_ROUTE.png",
  "additionalConfiguration": true, "failOnError": true,
  "inputData": { "errorMessage": "{{$.a1.body}}" },
  "nextSteps": [{ "id": "a999", "type": ".StopV2Step", "sourceUUID": "...sourceEndpoint-a3", "targetUUID": "...targetEndpoint-a999" }]
}
```
No stop, referencie o erro via `{{$.a3.message}}` (não `.body`).

### Step de fim
```json
{
  "id": "a999",
  "type": ".StopV2Step",
  "image": "stop",
  "label": "Fim",
  "nodeSize": "small",
  "responses": [{ "description": "Default", "default": true, "groups": [], "responseData": { "status": "200", "contentType": "application/json", "headers": [], "body": "" } }],
  "nextSteps": [],
  "previousSteps": [{ "id": "aX", "type": "...", "label": "...", "image": "...", "output": null }]
}
```
**`responses` e obrigatorio em qualquer fluxo, inclusive com trigger scheduler.** O save e o `create_version` aceitam o Fim sem ele, mas o `publish_flow` falha com HTTP 400 (`reading 'map'`).

**Content-Type real da resposta ignora o campo `responseData.contentType`.** Mesmo padrao do `bearerToken`/`contentType` de nivel raiz do `.service.http.HttpRequest` (ver secao "Step HTTP" abaixo): setar `responseData.contentType: "text/html"` (ou qualquer valor diferente de `application/json`) e aceito no `save_flow_development`, mas a resposta HTTP real sempre volta com `Content-Type: application/json`, independente do valor configurado. **Fix confirmado:** adicione em `responseData.headers` um item `{"label": "Content-Type", "value": "text/html; charset=utf-8"}` — isso sim reflete no header real (confirmado via `fetch(...).headers.get('content-type')` num navegador real contra o endpoint publicado). Mantenha `contentType` preenchido tambem por compatibilidade de schema, mas nunca confie nele isoladamente. Necessario sempre que o Stop precisar servir HTML/CSV/texto puro (ex. um dashboard "server-rendered" pela propria APIPASS) em vez do JSON padrao.

**Fluxos com RestTrigger: sempre preencha `responses[]` com o campo `oas`.**
Alem de obrigatorio para publicar (ver acima), em fluxo REST o sub-objeto `oas` em cada resposta alimenta o Swagger publico da APIPASS.
- Uma entrada com `"default": true` e `"groups": []` (caminho feliz, fallback).
- Entradas adicionais para cada codigo de erro com `groups` definindo a condicao de ativacao.
- `oas.jsonSchema` e sempre uma **string** JSON serializada (nunca objeto).

Ver shape completo e exemplos na skill `apipass-patterns` (secao "Documentacao OpenAPI (OAS)").

### Caminhos paralelos (ramificacao e juncao)
Nao existe um step "paralelo". **Qualquer step que nao seja Switch, com duas ou mais saidas em `nextSteps`, executa todas ao mesmo tempo** (inclusive o trigger). Por isso:
- **Use de proposito** quando as etapas sao independentes (ex. consultar duas APIs): o tempo total fica perto do caminho mais lento, nao da soma. Se uma etapa precisa do resultado da outra, mantenha em sequencia.
- **Nunca deixe uma segunda saida por acaso.** Ao inserir um step entre dois outros, troque a ligacao antiga; nao some a nova a ela.

Nao contam como caminho paralelo: a ligacao para um `.utility.error.ErrorHandler` (so roda em falha), as saidas de um Switch (ele escolhe uma so) e ligacoes com `"state": "UNLINKED"`.

```json
[
  { "id": "a0", "label": "Preparar consulta", "type": ".utility.nodejs.NodeJSUtility", "image": "nodejs",
    "parallelFailureMode": "STOP_ON_ERROR", "positionX": 8400, "positionY": 8718,
    "nextSteps": [
      { "id": "a1", "type": ".service.http.HttpRequest", "state": "LINKED", "sourceUUID": "integration-step-uuid-sourceEndpoint-a0", "targetUUID": "integration-step-uuid-targetEndpoint-a1" },
      { "id": "a2", "type": ".service.http.HttpRequest", "state": "LINKED", "sourceUUID": "integration-step-uuid-sourceEndpoint-a0", "targetUUID": "integration-step-uuid-targetEndpoint-a2" }
    ] },
  { "id": "a1", "label": "Consultar cliente", "type": ".service.http.HttpRequest", "image": "http", "positionX": 8610, "positionY": 8603,
    "nextSteps": [{ "id": "a3", "type": ".utility.nodejs.NodeJSUtility", "state": "LINKED", "sourceUUID": "integration-step-uuid-sourceEndpoint-a1", "targetUUID": "integration-step-uuid-targetEndpoint-a3" }] },
  { "id": "a2", "label": "Consultar estoque", "type": ".service.http.HttpRequest", "image": "http", "positionX": 8610, "positionY": 8833,
    "nextSteps": [{ "id": "a3", "type": ".utility.nodejs.NodeJSUtility", "state": "LINKED", "sourceUUID": "integration-step-uuid-sourceEndpoint-a2", "targetUUID": "integration-step-uuid-targetEndpoint-a3" }] },
  { "id": "a3", "label": "Juntar resultados", "type": ".utility.nodejs.NodeJSUtility", "image": "nodejs", "positionX": 8820, "positionY": 8718,
    "code": "$export(null, { cliente: $.a1.body, estoque: $.a2.body })" }
]
```
(campos comuns, `previousSteps` e a saida do `a3` omitidos; o `previousSteps` do `a3` lista `a1` **e** `a2`)

- **Juncao (`a3`):** e o primeiro step por onde **todos** os caminhos passam obrigatoriamente. A plataforma calcula sozinha a partir das ligacoes — nao envie nenhum campo de juncao. Ela roda **uma vez**, depois que todos terminam, e enxerga a saida de cada caminho (`{{$.a1...}}`, `{{$.a2...}}`). Um step que um Switch pode pular nao e juncao.
- **Sem juncao:** ligue o ultimo step de cada caminho ao `a999`. O Fim roda uma vez, depois de todos, e tambem enxerga as saidas.
- **Dados:** cada caminho recebe uma copia do que existia ate a ramificacao. Um caminho **nao** enxerga a saida do outro; referencias cruzadas so a partir da juncao.
- **`parallelFailureMode`** vai no topo do **step de ramificacao** e vale para todos os caminhos dele:

| Valor | Quando um caminho falha |
|---|---|
| `STOP_ON_ERROR` (padrao, tambem quando ausente) | O fluxo falha na hora. O step que ja rodava em outro caminho termina, mas nenhum seguinte comeca |
| `WAIT_ALL` | Os outros caminhos vao ate o fim, e so entao a falha e tratada |

  **Nos dois modos, se um caminho falhou a juncao NAO roda**: o fluxo vai para o `ErrorHandler` ligado ao step de ramificacao ou, sem ele, direto para o Fim. Com ou sem `ErrorHandler`, a execucao termina com status `ERROR`. A partir desse ErrorHandler, `{{$.parallelFailedBranches.stepIds}}` traz o id do primeiro step de cada caminho que falhou (ex. `["a1"]`). Use essa forma `{{...}}` nos campos dos steps ou no Fim: dentro do `code` de um NodeJS, `$.parallelFailedBranches` chega vazio.
- **Para juntar mesmo com erro:** `failOnError: false` no step que pode falhar, ou um `ErrorHandler` ligado a ele. O caminho conta como concluido e a juncao roda — entao valide o resultado de cada caminho nela (ex. `responseStatusCode`) antes de usar.
- **Escolha do modo:** `STOP_ON_ERROR` para leituras, em que nao vale esperar o resto. Se os caminhos **gravam** dados, prefira `WAIT_ALL`: nada e desfeito nos outros caminhos, e com `STOP_ON_ERROR` eles podem parar no meio.

**Nao faca:**
- Ligar a ramificacao a outro step **e** direto ao `a999` (ou direto a juncao). O destino roda uma vez a mais, e num fluxo REST a resposta pode sair antes de o trabalho terminar.
- Fazer um caminho desembocar no meio de outro da mesma ramificacao: os steps em comum podem rodar mais de uma vez.
- Ligar um step de erro comum (ex. a acao `ERROR_ROUTE`) como segunda saida. Ele roda **sempre**, e a execucao termina com erro mesmo com tudo certo. Use `.utility.error.ErrorHandler` ou um Switch.
- Ramificar direto do `.StartLoop`: a juncao do corpo roda **uma vez por caminho**, em vez de uma so (se ela grava, grava em dobro). Ponha um step antes e ramifique dele.

**Dentro de um loop**, ramificando de um step do corpo, valem as mesmas regras; sem juncao, os caminhos terminam no `.StopLoop`. Um `BreakLoop` num dos caminhos encerra o loop naquela iteracao, mas so depois que os outros caminhos terminam. `ContinueLoop` dentro de um caminho paralelo nao foi validado: evite.

A execucao paralela e habilitada por conta. Para confirmar que rodou em paralelo, veja em `list_step_execution_logs` se os horarios dos caminhos se sobrepoem (os steps de dentro de um loop nao aparecem ali; compare o `summary.totalRequests` de `get_flow_execution_log` com o esperado); se um caminho nem aparece, peca ao usuario para falar com o time APIPASS.

### Conexoes entre steps
- `nextSteps[].sourceUUID`: `"integration-step-uuid-sourceEndpoint-{id-origem}"`
- `nextSteps[].targetUUID`: `"integration-step-uuid-targetEndpoint-{id-destino}"`
- Mais de um item em `nextSteps` = caminhos paralelos (exceto Switch e `ErrorHandler`) — ver a secao acima
- Cada step tem `previousSteps` listando quem chega nele: `{ id, type, label, image, output: null }`

### Posicoes (layout horizontal, incremento de 210)
**TODO step PRECISA de `positionX`/`positionY`.** `save_flow_development` REESCREVE o fluxo inteiro: qualquer step (ou filho de `loopSteps`) salvo sem posicao volta para `(0,0)` e os nos ficam empilhados na origem no designer. Ao editar um fluxo existente, **preserve as posicoes** que vieram do `get_flow_development`; ao criar, atribua-as.
- trigger: `positionX: 8190, positionY: 8718`
- a0: `positionX: 8400, positionY: 8718`
- a1: `positionX: 8610, positionY: 8718`
- a2: `positionX: 8820, positionY: 8718`
- a999: positionX do ultimo step regular + 210
- **Caminhos paralelos**: mesmo `positionX`, `positionY` espacado de 230 em torno da linha principal (2 caminhos: `8603` e `8833`; 3: `8488`, `8718`, `8948`). A juncao volta para `8718`.
- **Loop (`LoopCanvas`)**: os steps dentro de `loopSteps` usam um espaco de coordenadas PROPRIO do canvas do loop (recomece em ~`8000`, ex. `l1StartLoop: 8043,8718`, incrementando 210), independente das posicoes do canvas principal.

### Acesso a saida de steps — nao existe um `.body` universal
Cada tipo de step define seu proprio shape de saida — `.body` NAO e sintaxe obrigatoria de interpolacao, e sim um campo que existe (ou nao) dependendo do formato nativo daquele step:

- **HTTP** (`.service.http.HttpRequest`) e **NodeJS** (`.utility.nodejs.NodeJSUtility`, que roda sobre um mecanismo HTTP por baixo) encapsulam o resultado em `.body` (+ `.headers`). O que um NodeJS exporta com `$export(null, {...})` vai para dentro desse `body`.
  - `{{$.a0.body.campo}}` — acessa `campo` exportado pelo NodeJS a0, ou campo do corpo de resposta HTTP do step a0.
- **Actions de catalogo com shape proprio** (ex. `SQL_QUERY`) NAO usam `.body`. `SQL_QUERY` expoe `.result` (array, para SELECT) e `.rowCount`/`.updateCount` (para INSERT/UPDATE) diretamente no nivel do step.
  - `{{$.a0.result}}` — array de linhas de um SELECT no step a0.
  - `{{$.a0.updateCount}}` — linhas afetadas por um UPDATE/INSERT no step a0.
- **Item atual dentro de um `LoopCanvas`** e exposto em `.data` no nivel daquele loop, tambem sem `.body`.
  - `{{$.l1.data.campo}}` (ou, em codigo NodeJS dentro do loop: `$.l1.data.campo`) — campo do item da iteracao atual do loop l1.

Isso vale tanto dentro de codigo NodeJS quanto em interpolacoes mustache (`{{...}}`). **Nunca assuma `.body` por padrao** — confirme o shape real do step lendo `get_action_struct` (para actions de catalogo) ou um fluxo real existente com `get_flow_development` antes de montar a interpolacao.

Isso vale dentro de codigo NodeJS (`$.a0.body.campo`) e dentro de interpolacoes (`"{{$.a0.body.campo}}"`).

### AMS e AOS — filas assincronas e Object Store
Para consumir/publicar mensagens via fila (AMS) ou persistir dados no MongoDB nativo da APIPASS (AOS), ver a skill `apipass-patterns` (secoes "AMS — Apipass Message System" e "AOS — Apipass Object Store") — shapes completos do trigger `TriggerAMSConsumeMessage`, do step `AMS_SEND_MESSAGE`, de `AOS_FIND_ONE_BY_QUERY`/`AOS_UPDATE`/`AOS_INSERT`/`AOS_DELETE` e do NodeJS helper de `$set`.

**`deleteStrategy` do trigger AMS — valores exatos:** `"IMMEDIATELY"` ou `"ON_FLOW_SUCCESS"` (NAO `"ON_SUCCESS"` — esse valor parece plausivel mas nao existe; o engine aceita no save sem erro, mas a UI nao reconhece o valor ao abrir o step: o dropdown "Estrategia de remocao da mensagem" aparece vazio e, por consequencia, o campo dependente `defaultVisibilityTimeout` (numero, em segundos) tambem aparece vazio mesmo que ja esteja salvo. Sintoma identico ao bug do `loopType`/`source` do Loop — confira sempre o valor exato reabrindo o step na UI apos o save.

### Step NodeJS
- `type: ".utility.nodejs.NodeJSUtility"`, `image: "nodejs"`
- **O codigo-fonte vai no campo `code`, NUNCA em `rawData`** (esse e o campo do body do `.service.http.HttpRequest`, secao abaixo). Usar `rawData` por engano NAO da erro no `save_flow_development` — o step e aceito normalmente — mas a execucao real trava e expira em ~2 minutos (`"Execution timeout"`), como se `$export` nunca tivesse sido chamado. Sintoma silencioso e caro de debugar; se um NodeJS trava sem log de erro, confira esse campo primeiro.
- Exportar resultado: `$export(null, { campo: valor })`
- `usedSteps` e **derivado automaticamente pelo engine** a partir das referencias (`$.a0`, `$.trigger`, etc.) encontradas dentro do `code`, no momento do `save_flow_development`/`create_version` — nao precisa (e nao da para) preencher manualmente; qualquer valor enviado e substituido pelo que o engine detectar no proprio codigo.

### Step HTTP
- `type: ".service.http.HttpRequest"`, `image: "http"`
- Campos no nivel raiz: `url`, `method`, `rawData`, `bearerToken`, `contentType`, `headers: []`, `params: []`, `async: false`
- Interpolacao no rawData: `"{{$.a0.body.campo}}"`

**`bearerToken`/`contentType` de nivel raiz NAO sao aplicados de fato a requisicao (confirmado empiricamente com teste de eco via httpbin.org).** Mesmo preenchidos, o header `Authorization` nao e enviado e o `Content-Type` real da chamada e sempre `text/plain`, nunca o valor configurado. Esses campos existem no `stepSkeleton` (copie-os por compatibilidade de schema), mas nao confie neles para autenticacao ou content-type — configure via `headers` (abaixo).

**`Authorization` e `Content-Type` so funcionam via o array `headers`, e cada item usa `label`/`value` — NUNCA `key`/`value`.** Um header montado com `key` em vez de `label` e aceito silenciosamente pelo `save_flow_development` e pela execucao (sem erro, sem log), mas o header nunca e enviado. Exemplo completo, incluindo o token OAuth de uma autorizacao referenciada no proprio step via `authId`/`authProvider` (sintaxe de interpolacao sem o id embutido — ver a skill `apipass-actions`):
```json
"headers": [
  { "label": "Content-Type", "value": "application/json" },
  { "label": "Authorization", "value": "Bearer {{$.authorization.access_token}}" }
]
```

### Step de acao do catalogo (WhatsApp, Outlook, etc.)
- `type: ".service.actions.Action"`
- `actionId`: ID da acao (ex: `"WHATSAPP_SEND_TEXT_MESSAGE"`)
- `authorization`: nome do grupo (ex: `"WHATSAPP"`)
- `image`: URL S3 obtida via `list_actions(group)` → campo `logoFileUrl`
- `additionalConfiguration: true`
- Campos da acao em `inputData: {...}`
- Interpolacao: `"{{$.a2.body.campo}}"`

### Campos comuns a todos os steps
```json
{
  "authProvider": "",
  "authId": "",
  "doc": "",
  "timeout": "",
  "httpProtocolVersion": "",
  "rawData": "",
  "failOnError": false,
  "logEnabled": true,
  "valid": true,
  "mappingAttributes": {},
  "mappingAttributesRootArray": {},
  "trigger": false
}
```
- **`trigger` e booleano**: `true` so no step `trigger`, `false` (ou ausente) nos demais. Nunca `0`/`1` — o `save_flow_development` recusa. Ao editar um fluxo antigo salvo com `trigger: 0`, troque por `false`.
- **`positionX`/`positionY` sao numeros** (ex. `8190`), nunca string.
- Obrigatorios em todo step: `id`, `label`, `type`, `image`, `valid`, `positionX`, `positionY`. Os demais acima sao opcionais — fluxos montados na interface nao os trazem em todo step, e o save aceita de volta o que `get_flow_development` devolveu.

## 2c. Autorizacoes (credenciais) — referencie, nunca embuta
**Principio central da plataforma: um step NUNCA carrega credenciais/segredos embutidos. Ele referencia uma autorizacao ja cadastrada pelos campos `authId` + `authProvider`.**

- Descubra as credenciais disponiveis com `list_authorizations` (filtre por `provider` e/ou `projectId`). O `id` retornado vai em `authId`; o `provider` vai em `authProvider`.
- Para acoes do catalogo (`.service.actions.Action`), o `authProvider`/`authId` casam com o grupo/provider da acao (ex. `WHATSAPP`). Para HTTP que precise de credencial, use `authId` da autorizacao adequada em vez de colar token no step.
- Precisa usar um valor da credencial dentro do step (header/param)? Use `get_authorization_interpolation_fields(id)` para descobrir os campos disponiveis (ex. `access_token`), mas interpole **sem o id no caminho**: `{{$.authorization.access_token}}` — nunca `{{$.authorization.<authId>.access_token}}` (forma com id embutido, ERRADA, nao resolve). O `authId`/`authProvider` no topo do PROPRIO step ja escopa qual autorizacao esta em uso; nunca cole o segredo.
- Antes de trocar/remover uma credencial, veja o impacto com `list_flows_using_authorization(authId)`.
- Se nao houver autorizacao para o provider, ou houver ambiguidade, PERGUNTE ao usuario (ou peca para cadastrar) — nao invente `authId` nem embuta credencial.

Ferramentas: `list_authorizations`, `get_authorization`, `get_authorization_interpolation_fields`, `list_flows_using_authorization`.

## 2b. Verifique o catalogo antes de salvar (gap de catalogo)
Ao reconstruir ou **portar** um fluxo para OUTRA conta, lembre que custom actions (`actionId`), credenciais (`authId`) e variaveis de environment (`{{$.stage.X}}`) sao **por conta** e podem nao existir no destino. Antes do `save_flow_development`:
- Confirme cada `actionId` de connector/custom via `list_custom_actions` / `list_actions`.
- Liste as variaveis de environment que o fluxo espera (`{{$.stage.*}}`).
- Se algo faltar: mapeie para um equivalente do catalogo da conta destino ou **sinalize ao usuario** — NUNCA invente o id. Itens nao portaveis viram pendencia explicita (credencial, environment var, custom action especifica).

## 3. Construir incrementalmente
1. `create_project` (se necessario) — exige `confirm: true`.
2. `create_flow(name, projectId)` — exige `confirm: true`. Guarde o `flowId`.
3. Monte o array de `steps` seguindo os padroes da secao 2b.
4. `save_flow_development(id, steps, confirm: true)`.

## 4. Validacao (automatica no save)
O `save_flow_development` valida ANTES de enviar e bloqueia em caso de erro (ids duplicados, `id`/`type` vazios). Corrija os erros listados e tente de novo. Campos obrigatorios com default seguro sao preenchidos automaticamente — confira os avisos.

## 4a. Metricas antes de versionar (opcional)
Antes de criar a versao, pare e avalie se o fluxo tem eventos de negocio que merecem observabilidade propria — algo que as metricas built-in automaticas (`flow_executed`, `flow_success`, `flow_errors`, `flow_duration_milliseconds`, etc.) nao capturam (ex.: quantos pedidos foram sincronizados, o valor de uma transacao, o tamanho de uma fila interna). Esses casos sao candidatos aos 5 conectores de metrica customizavel (`COUNT`/`RATE`/`GAUGE`/`HISTOGRAM`/`SET`, skill `apipass-patterns` secao "Metricas customizadas"). Em vez de descobrir manualmente cada candidato, rode a skill `suggest-metrics` apontando para este fluxo — ela devolve sugestoes de metrica (tipo, `value`, tags, apos qual step inserir e a pergunta de negocio que responde) que voce aplica com `save_flow_development` mediante confirmacao do usuario. Opcional e nao bloqueia o `create_version`/`publish_flow` a seguir.

## 4b. Versionar e publicar (cadeia)
A publicacao depende de uma versao, e a versao depende do save. Ordem:
1. `save_flow_development(...)` — grava os steps.
2. `create_version(flowId, comment?, confirm: true)` — cria o snapshot (versao).
3. `publish_flow(environmentId, historyId, confirm: true)` — publica a versao no environment (use `list_environments` / `get_published_environments_for_flow` para achar os ids).
Para testar: `run_test_flow(flowId, environmentId, payload, confirm: true)`. Ele roda a versao **publicada** no environment, nao o rascunho: publique antes num environment de teste e repita a cadeia a cada edicao. Todas essas operacoes tem efeito real — confirme com o usuario.

Fluxo com trigger MCP Tool: depois de publicado, vincule-o a um MCP Server e publique o servidor (skill `build-mcp-server`). A ferramenta so aparece para o agente nos environments onde o fluxo esta publicado. Antes de **despublicar** um fluxo, confira com `list_flow_mcp_servers(flowId)` se ele e ferramenta de algum servidor publicado e avise o usuario: os agentes perdem a ferramenta na hora.

## 5. Investigar execucoes
Apos publicar/rodar, analise logs (ver a skill `apipass-gotchas`): `list_flow_execution_logs` -> `get_flow_execution_log` -> `list_step_execution_logs` -> `read_step_payload`.

## Principios
- Descubra tecnicamente, esclareca estrategicamente.
- Nunca adivinhe valores de `mappingAttributes` — pesquise ou pergunte.
- Autenticacao SEMPRE por autorizacao: preencha `authId`/`authProvider` a partir de `list_authorizations`. Nunca embuta credenciais/segredos/tokens direto no step.
- Nunca invente IDs, tipos ou imagens de steps — siga os padroes da secao 2b.
- Nao existe um `.body` universal — o shape de saida varia por tipo de step (ver secao "Acesso a saida de steps"). Confirme sempre via `get_action_struct`/`get_flow_development` antes de assumir `.body`.
- Operacoes com efeito colateral (`create_*`, `save_flow_development`, `publish_flow`, `delete_*`) exigem `confirm: true` E confirmacao do usuario.
- Nao envie `lastGeneratedStepId`/`lastGeneratedLoopId`: a API calcula (ver patterns).

## Skills relacionadas
- skill `build-agent-flow` — construir fluxos de Agente de IA / RAG (topologia hub-and-spoke)
- skill `build-mcp-server` — expor fluxos com trigger MCP Tool como ferramentas de um MCP Server
- skill `apipass-agent-actions` — anatomia das acoes de IA e do agente
- skill `research-action` — pesquisar uma acao do catalogo
- skill `create-action` — criar uma custom action a partir de doc de API
- skill `apipass-actions` — anatomia do FlowStep e catalogo
- skill `apipass-patterns` — estrutura do fluxo, contadores, publicacao, metricas customizadas
- skill `apipass-gotchas` — erros comuns e debug de execucao
- skill `set-account` — definir a conta/realm
- skill `suggest-metrics` — sugerir metricas customizadas de negocio para o fluxo
- skill `build-dashboard` — montar uma dashboard do Monitor com as metricas do fluxo
