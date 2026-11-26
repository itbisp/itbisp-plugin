# ITBI SP para assistentes de IA

O valor real dos imóveis em 6 capitais (São Paulo, Rio de Janeiro, Belo Horizonte, Porto Alegre, Recife e Fortaleza): 2,96 milhões de transações registradas no ITBI das Prefeituras, por prédio, rua e bairro, e, em São Paulo, os imóveis à venda de 330+ imobiliárias. No Claude Code, no Codex, no ChatGPT, no Claude ou em qualquer cliente MCP. Resumos grátis e sem login; venda a venda com chave.

Servidor MCP: `https://itbisp.com/mcp` (Streamable HTTP; resumos sem autenticação, a tool `vendas` pede chave) · Página: https://itbisp.com/agentes

## Instalar

Claude Code:

```sh
claude plugin marketplace add itbisp/itbisp-plugin
claude plugin install itbisp@itbisp
```

Codex:

```sh
codex plugin marketplace add itbisp/itbisp-plugin
codex plugin add itbisp@itbisp
```

ChatGPT: Plugins → + → Add custom MCP server → `https://itbisp.com/mcp`, sem autenticação.
Claude (web e desktop): abra [Adicionar conector personalizado](https://claude.ai/new?modal=add-custom-connector#customize/connectors) e cole `https://itbisp.com/mcp`.
Outros clientes: `{"mcpServers": {"itbisp": {"url": "https://itbisp.com/mcp"}}}`

## Ferramentas

| Tool | Para quê |
|---|---|
| `cobertura` | Quais cidades estão na base, com período, vendas e o que é o valor em cada uma |
| `vendas_predio` | Quanto vale um imóvel num endereço: m², vendas, faixa e estimativa para a sua área |
| `vendas_rua` | Preço do m² numa rua, série por ano e os prédios com mais vendas |
| `vendas_bairro` | Preço do m² num bairro, variação em 12 meses e ruas |
| `ranking_bairros` | Bairros mais caros, mais baratos, que mais subiram ou caíram |
| `vendas` (com chave) | Cada venda, uma a uma: data, valor, área, m², unidade ou andar quando publicado |
| `buscar_imoveis` | Imóveis à venda em São Paulo, com o pedido em português |
| `para_voce` | Imóveis à venda ordenados pelo trajeto até o trabalho e a família |
| `ficha_imovel` | Todos os anúncios, fotos e histórico de um imóvel à venda |
| `comparaveis_imovel` | Se o preço pedido está bom |
| `comparaveis_endereco` | Anúncios parecidos ao redor de um endereço |
| `resumo_bairro` | Preços pedidos num bairro, por número de quartos |

As tools de vendas aceitam `cidade` (padrão `sao-paulo`; também `rio-de-janeiro`, `belo-horizonte`, `porto-alegre`, `recife`, `fortaleza`). São Paulo, Rio e BH publicam o valor declarado na compra; Porto Alegre, Recife e Fortaleza, a avaliação da Prefeitura. Os anúncios à venda são só de São Paulo.

## Venda a venda (tool `vendas`)

A chave grátis, em https://itbisp.com/agentes, traz 100 vendas. Depois, o plano Corretor: R$ 99/mês, até 1.000 vendas por dia. Quem assina usa o código de acesso (em Minha conta no itbisp.com) como chave. A chave (`itbk_…`) ou o código vai no cabeçalho `Authorization: Bearer` ou `X-API-Key`; sem ela, a `vendas` não aparece na lista de tools e os resumos seguem grátis.

```json
{"mcpServers": {"itbisp": {"url": "https://itbisp.com/mcp", "headers": {"Authorization": "Bearer itbk_..."}}}}
```

Cite "dados: itbisp.com". Até 30 chamadas por minuto sem chave, 60 com chave.

---

**English.** Brazil real estate for AI agents: 2.96M property transactions from city tax records (ITBI) in 6 state capitals (São Paulo, Rio de Janeiro, Belo Horizonte, Porto Alegre, Recife, Fortaleza), by building, street and district, plus homes for sale in São Paulo from 330+ agencies, as a remote MCP server at `https://itbisp.com/mcp`. Summaries are free with no key. The `vendas` tool returns sale-by-sale records: a free key from https://itbisp.com/agentes includes 100 sales, then the Corretor plan is R$ 99/month for up to 1,000 sales a day (subscribers use the access code from Minha conta on itbisp.com as the key). Install the plugin with the commands above or add the URL as a custom connector.
