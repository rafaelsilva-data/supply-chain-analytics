# Business Context | Contexto de negócio

[Voltar ao projeto](../README.md) · [Dicionário de dados](data-dictionary.md) · [Modelo dimensional](data-model.md)

## 1. Visão geral

Supply Chain Analytics é um projeto de Business Intelligence de ponta a ponta voltado à inteligência de compras e suprimentos. A solução consolida informações financeiras e operacionais para apoiar decisões sobre gastos, fornecedores, prazos e pedidos em aberto.

O cenário é fictício e utiliza exclusivamente dados sintéticos para fins educacionais e de portfólio. Não representa a MRN nem qualquer empresa real.

## 2. Problema de negócio

Uma gestão de suprimentos precisa identificar onde os recursos estão comprometidos, quais fornecedores concentram os gastos, quais entregas não cumprem os prazos e quais pedidos em aberto apresentam exposição financeira. Indicadores isolados dificultam a interpretação conjunta dessas dimensões.

## 3. Objetivos

| Objetivo | Pergunta de negócio |
|---|---|
| Monitorar gastos | Quanto foi contratado e como o gasto evolui ao longo do tempo? |
| Avaliar economia | Qual a diferença entre o preço de referência e o preço contratado? |
| Avaliar fornecedores | Quais fornecedores concentram o volume financeiro e como se comportam nas entregas? |
| Monitorar prazos | Qual a pontualidade e o tempo médio de entrega? |
| Gerenciar backlog | Quantos pedidos estão abertos ou vencidos e qual seu valor? |
| Apoiar decisões | Quais categorias, unidades e fornecedores merecem investigação prioritária? |

## 4. Escopo e público-alvo

A solução simula o acompanhamento de compras por gestores de suprimentos, analistas de dados e lideranças operacionais. A base contém 3.000 pedidos de uma linha cada, 40 fornecedores, 120 materiais e três unidades operacionais, com pedidos entre janeiro de 2025 e novembro de 2026. A data de referência é 30/11/2026.

O escopo contempla pedidos de compra, análise de gastos, economia negociada, concentração financeira e desempenho de entrega. Não contempla pagamentos efetivos, estoque, previsão de demanda, qualidade física dos materiais, contratos completos ou avaliação de risco baseada em criticidade de materiais.

## 5. Regras de negócio essenciais

| Indicador | Definição |
|---|---|
| Total Spend | Valor dos pedidos entregues e abertos; exclui cancelados. Não equivale a desembolso realizado. |
| Purchase Orders | Quantidade de pedidos não cancelados. |
| Average Ticket | Total Spend dividido por Purchase Orders. |
| Negotiated Savings | Valor de referência menos valor contratado dos pedidos não cancelados. Não implica economia já realizada. |
| Savings % | Savings dividido pelo valor de referência. |
| On-Time Delivery | Entregas elegíveis realizadas até a data prevista, divididas pelas entregas elegíveis. |
| Lead Time | Tempo entre emissão e entrega, em dias corridos. |
| Backlog | Pedidos em aberto e seu valor contratado. |
| Overdue Orders | Pedidos em aberto cuja previsão é anterior à data de referência. |
| Supplier Concentration | Participação dos maiores fornecedores nos gastos do contexto analisado. |
| YTD Growth | Variação dos gastos acumulados frente ao período equivalente do ano anterior. |

As taxas devem respeitar seus denominadores específicos. As análises temporais YTD não devem ser confundidas com os totais históricos.

## 6. Estrutura da solução

| Página | Finalidade |
|---|---|
| Executive Overview | Acompanhamento executivo de gastos, pedidos, entregas e backlog. |
| Spend Analytics | Análise financeira por período, categoria e unidade, incluindo economia e comparação YTD. |
| Supplier Performance | Pareto, classificação ABC, pontualidade e scorecard de fornecedores. |

![Executive Overview](../images/executive-overview.png)

## 7. Metodologia

1. Estruturação de dados sintéticos em CSV.
2. Importação e transformação com Power Query (M), usando parâmetro de caminho.
3. Modelagem dimensional em Star Schema.
4. Desenvolvimento de medidas DAX e indicadores temporais.
5. Construção de dashboards com navegação e segmentações.
6. Validação dos indicadores e conciliação independente dos dados de origem.
7. Documentação e versionamento com PBIP, TMDL, PBIR, Git e GitHub.

## 8. Limitações e interpretação

Os resultados descrevem apenas o cenário simulado. Concentração financeira não equivale a risco de fornecimento; economia negociada não comprova economia realizada. A análise de pontualidade não substitui uma avaliação de qualidade, criticidade ou capacidade do fornecedor. Recomendações devem ser entendidas como hipóteses de decisão para investigação.

## 9. Referências internas

- [Base de dados](../data/README.md)
- [Dicionário de dados](data-dictionary.md)
- [Modelo dimensional](data-model.md)

**Autor:** Rafael Silva — Data Analytics & Business Intelligence.
