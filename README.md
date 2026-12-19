# Dashboard Comercial Executivo | Power BI + Claude IA

Projeto prático desenvolvido durante o curso [Power BI + Claude — Dashboards com IA do Zero ao Avançado](https://www.udemy.com/course/power-bi-claude-dashboards-com-ia-do-zero-ao-avancado/).

O objetivo é demonstrar o planejamento e a construção de um dashboard executivo comercial interativo, com indicadores para apoiar gestores comerciais e diretoria no acompanhamento de vendas, vendedores e produtos.

O projeto reúne Power BI e Claude IA: o Claude foi utilizado como apoio na criação das métricas DAX aplicadas ao dashboard.

## O dashboard

O relatório foi organizado em três páginas, cada uma voltada a uma perspectiva do acompanhamento comercial.

### Visão Geral

Reúne indicadores gerais, evolução da receita por trimestre, participação dos canais de venda e quantidade de pedidos por status.

![Dashboard comercial — Visão Geral](Imagens/Tela%20Dashboard%201%20-%20Vis%C3%A3o%20Geral.jpg)

### Vendedores

Apresenta o desempenho dos vendedores em relação às metas, as comissões, as equipes e a receita por nível.

![Dashboard comercial — Vendedores](Imagens/Tela%20Dashboard%202%20-%20Vendedores.jpg)

### Produtos

Permite acompanhar a receita por produto, subcategoria e categoria, destacando os itens de maior participação.

![Dashboard comercial — Produtos](Imagens/Tela%20Dashboard%203%20-%20Produtos.jpg)

### Modelo de dados

O modelo relaciona as informações de vendas, produtos, vendedores e calendário.

![Modelo de dados](Imagens/Tela%20Modelo%20de%20Dados.jpg)

## Power BI + Claude IA

O Claude foi usado como apoio na criação das métricas DAX do projeto. Entre os indicadores do dashboard estão receita total, ticket médio, quantidade de pedidos, descontos, comissões e rankings de vendedores, equipes e produtos.

O uso da IA faz parte do processo de desenvolvimento do relatório, junto à preparação dos dados, à modelagem e à criação das páginas interativas no Power BI.

## Dados utilizados

O projeto trabalha com três planilhas:

- **Vendas:** 499 registros com data, vendedor, produto, quantidade, preço, desconto, canal e status do pedido.
- **Produtos:** informações de produtos, categorias, subcategorias, preços e custos.
- **Vendedores:** informações de equipe, gerente, estado, nível, meta anual e percentual de comissão.

O período analisado vai de janeiro de 2024 a dezembro de 2025, com acompanhamento mensal.

## Recursos utilizados

- Power BI Desktop
- Power Query
- DAX
- Claude IA
- Excel

## Estrutura do projeto

```text
├── Dados/
│   ├── dim_produtos.xlsx
│   ├── dim_vendedores.xlsx
│   └── fato_vendas.xlsx
├── Dashboard/
│   ├── Dashboard comercial.pbip
│   ├── Dashboard comercial.Report/
│   └── Dashboard comercial.SemanticModel/
├── Imagens/
│   ├── Recursos visuais/
│   ├── Tela Dashboard 1 - Visão Geral.jpg
│   ├── Tela Dashboard 2 - Vendedores.jpg
│   ├── Tela Dashboard 3 - Produtos.jpg
│   └── Tela Modelo de Dados.jpg
└── .gitignore
```

## Como abrir

Abra o arquivo `Dashboard/Dashboard comercial.pbip` no Power BI Desktop.

As consultas do modelo usam caminhos locais para os arquivos Excel. Ao abrir o projeto em outro computador, ajuste as origens no Power Query para apontar para os arquivos da pasta `Dados`.

---

Projeto de estudo desenvolvido como parte de um curso prático de Power BI com Claude IA.