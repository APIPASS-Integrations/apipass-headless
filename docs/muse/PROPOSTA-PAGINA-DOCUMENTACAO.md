# Proposta de texto — pagina APIPASS Headless (GitBook)

Proposta para acrescentar a pagina https://docs.apipass.com.br/documentacao-apipass/guia-do-desenvolvedor/componentes-de-inteligencia-artificial/apipass-headless (a doc fica no GitBook; este arquivo e so a proposta).

---

## Muse Code (Meta)

O APIPASS Headless tambem funciona no **Muse Code**, a ferramenta de desenvolvimento da Meta. As skills sao instaladas pelo marketplace; o servidor MCP e cadastrado nas configuracoes do Muse Code.

**1. Instale as skills**
```bash
muse plugins marketplace add apipass-plugins APIPASS-Integrations/apipass-headless
muse plugins install apipass-integrations@apipass-plugins
```

**2. Cadastre o servidor MCP** em `~/.config/muse/settings.json`:
```json
{
  "schema_version": 1,
  "mcpServers": {
    "apipass": { "type": "streamable-http", "url": "https://elb.apipass.com.br/mcp" }
  }
}
```

**3. Reinicie a sessao e faca login** com a sua conta: `apipass_login account_name="SUA-CONTA"`.

> Operacoes com efeito real (publicar, despublicar, testar, excluir) devem ser aprovadas manualmente no Muse Code.

## Muse (assistente da Meta)

A disponibilizacao do conector APIPASS Headless para usuarios do Muse esta em andamento, dependente da aprovacao da Meta no Muse Connector Platform. Quando aprovado, o conector podera ser encontrado em **Configuracoes > Conectores** do Muse. *(Remover este paragrafo se a aprovacao nao ocorrer; nao publicar antes.)*
