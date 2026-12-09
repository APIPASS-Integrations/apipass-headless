# Submissao ao Muse Connector Platform — o que precisa ser feito

Para o Muse de consumo **sugerir/listar** o APIPASS Headless, a listagem depende da Meta. Nao e algo que o repositorio resolva sozinho.

## Quem e onde
- Quem submete: alguem da APIPASS com poder de representar a empresa (verificacao de negocio e termos) — a definir com o CTO.
- Onde: portal [platform.muse.ai](https://platform.muse.ai/) (o botao "Submit a connector" exige login), guia em [platform.muse.ai/docs](https://platform.muse.ai/docs). Programa irmao em preview: [Meta AI Connectors](http://dev.meta.ai/products/connectors).

## Dados a preparar (secoes 5.1 a 5.5 das Connector Guidelines)
| Item | Conteudo APIPASS |
|---|---|
| Visao geral | APIPASS Headless: operar a plataforma de integracao (fluxos, MCP Servers, logs, metricas) em linguagem natural |
| Negocio e termos | Razao social, site `apipass.com.br`, contato `suporte@apipass.com.br`, termos e privacidade |
| Tratamento de dados | Questionario: dados de fluxos/execucoes da conta do proprio usuario; tokens por usuario; sem armazenamento pela Meta |
| Endpoint e autenticacao | `https://elb.apipass.com.br/mcp` (HTTP). Login por Keycloak do realm da conta |
| Escopos / read-only | Definir; ha tools de escrita (`publish_flow`, `run_test_flow`, deletes) que devem ser "Sensitive write" |
| Conta de teste | Conta APIPASS de teste, **sem SMS/e-mail como verificacao**, para a revisao |
| Demo | Video/roteiro (ex.: criar um fluxo, ver logs) |

## Decisoes pendentes (CTO / plataforma)
1. **Modelo de autenticacao:** hoje o servidor autentica pela tool `apipass_login account_name=...` (Keycloak por conta, multi-realm). As diretrizes pedem OAuth ou API key. Precisa confirmar se o fluxo por tool e aceito ou se ha que expor OAuth (com `account_name`/realm) no nivel do MCP. **[hipotese]**
2. Suporte a MCP remoto no Muse de consumo e requisitos de OAuth (PKCE, metadata do cliente, redirect URIs): perguntar a Meta no processo de submissao.
3. Anotacao de tools Read / Write / Sensitive write: "coming soon" nas diretrizes; acompanhar.
4. Pedir a Meta o comportamento de sugestao automatica do conector na conversa (nao documentado).
