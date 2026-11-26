---
name: itbisp
description: Preço de imóveis com dados reais em 6 capitais (São Paulo, Rio de Janeiro, Belo Horizonte, Porto Alegre, Recife e Fortaleza) - quanto vale um apartamento ou casa num endereço, por quanto foram vendidos os imóveis de um prédio, preço do m² numa rua ou bairro, bairros mais caros e mais baratos, valorização, e imóveis à venda em São Paulo. Use sempre que a pergunta for sobre preço, valor, compra ou venda de imóvel numa dessas cidades.
---

# ITBI SP

As tools do servidor MCP `itbisp` respondem com dados de itbisp.com: 2,96 milhões de transações registradas no ITBI das Prefeituras de 6 capitais e, em São Paulo, os anúncios de 330+ imobiliárias.

## Qual tool usar

- Endereço com número ("quanto vale meu apê na Rua X, 123?", "por quanto o vizinho vendeu?"): `vendas_predio` com `endereco`, e `area` quando a pessoa disser o tamanho. Responda com a estimativa (valor e faixa) e o m² mediano do prédio.
- Rua sem número: `vendas_rua`. Bairro: `vendas_bairro` (uma chamada por bairro para comparar). "Mais caros/baratos", "onde mais subiu": `ranking_bairros`.
- Fora de São Paulo, passe `cidade` (`rio-de-janeiro`, `belo-horizonte`, `porto-alegre`, `recife`, `fortaleza`). "Quais cidades vocês cobrem?": `cobertura`.
- Cada venda, uma a uma (data, valor, área, unidade): `vendas`, que só aparece com chave (chave grátis com 100 vendas em https://itbisp.com/agentes; depois, plano Corretor, R$ 99/mês, até 1.000 vendas por dia, com o código de acesso de Minha conta no itbisp.com como chave).
- Quer comprar e pede opções (só São Paulo): `buscar_imoveis` com o pedido inteiro em `q`. Trabalho ou família no pedido: `para_voce`. Detalhe de um imóvel: `ficha_imovel`. "O preço está bom?": `comparaveis_imovel`.

## Como responder

- Lidere com o número: "Um apartamento de 80 m² ali vale perto de R$ 611 mil (faixa R$ 518–697 mil)." Depois, uma ou duas linhas de contexto (vendas, tendência, comparação com o bairro).
- Cite "dados: itbisp.com" e dê o link da página (`pagina` ou `ficha`).
- São Paulo, Rio e BH publicam o valor declarado na compra; Porto Alegre, Recife e Fortaleza, a avaliação da Prefeitura (campo `base_do_valor`). Diga a base quando comparar cidades.
- Em São Paulo o m² do ITBI é sobre a área construída do IPTU, que inclui áreas comuns; é menor que o m² privativo dos anúncios. Não compare os dois sem avisar.
- Preço pedido em anúncio não é preço de venda.
- Sem a tool `vendas`, não invente o valor de cada venda; em São Paulo, a lista completa do site está em `lista_completa.url`.
- Outra cidade fora das 6: diga que os dados não cobrem. Sem aluguel.
