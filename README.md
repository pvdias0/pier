# PIER

Editor de projetos elétricos residenciais e comerciais, com verificação da NBR 5410 enquanto se desenha.

![Planta elétrica de uma casa de exemplo no PIER](planta.png)

## O que faz

- Desenha a planta com cômodos, tomadas, luzes, interruptores, quadro e eletrodutos
- Monta o quadro de cargas e o diagrama unifilar
- Gera a lista de materiais e o orçamento
- Exporta a prancha em PDF

## Uso da API do Mercado Livre

O PIER usa a API para consultar preços públicos de materiais elétricos, como cabos, disjuntores e tomadas, e ajudar a montar o orçamento do projeto.

- A integração só consulta preços: não publica nem altera anúncios e não faz compras
- Não acessa dados de compradores ou de vendas
- As credenciais ficam somente no servidor

A integração está pronta no código e aguarda a liberação da aplicação no Mercado Livre.

## Situação

Projeto de uso pessoal, em desenvolvimento. O aplicativo roda em rede privada e o código-fonte não é público. Esta página apresenta o projeto.
