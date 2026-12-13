# Quality Assurance — Supply Chain Analytics

## Escopo e método

Auditoria estática do ZIP atualizado `supply-chain-analytics-main (1).zip` e recálculo independente dos quatro CSVs com Python/pandas. Não foi executado o motor DAX nem o Power BI Desktop nesta etapa. Os valores calculados são referências de regressão para comparação com os dashboards, não certificação de todos os contextos DAX.

## Qualidade dos dados

| Teste | Ocorrências |
|---|---:|
| PedidoID nulo | 0 |
| PedidoID duplicado | 0 |
| IDs duplicados nas dimensões | 0 |
| Chaves inválidas | 0 |
| Quantidade inválida | 0 |
| Preço unitário inválido | 0 |
| Preço referência inválido | 0 |
| Valor pedido divergente > 0,01 | 0 |
| Status inválido | 0 |
| Datas pedido/prevista inválidas | 0 |
| Inconsistência entrega/status | 0 |
| Entrega anterior ao pedido | 0 |
| Pedidos após corte | 0 |
| Entregas após corte | 0 |

## Indicadores recalculados

Data de referência: 30/11/2026. Valores financeiros em BRL; percentuais em escala 0–100; prazos em dias.

| Indicador | Python |
|---|---:|
| Total Records | 3000 |
| Unique Orders | 3000 |
| Purchase Orders | 2869 |
| Delivered Orders | 2710 |
| Open Orders | 159 |
| Cancelled Orders | 131 |
| Active Suppliers | 40 |
| Total Spend | 65.773.573,38 |
| Reference Spend | 66.782.165,78 |
| Savings | 1.008.592,40 |
| Savings % | 1,51 |
| Average Ticket | 22.925,61 |
| Backlog Value | 3.665.930,62 |
| Overdue Orders | 88 |
| Overdue Rate % | 55,35 |
| Overdue Value | 1.772.539,61 |
| Eligible Deliveries | 2710 |
| On-Time Orders | 931 |
| Late Orders | 1779 |
| On-Time Delivery % | 34,35 |
| Average Lead Time | 19,88 |
| Average Planned Lead Time | 16,39 |
| Average Delay Days | 6,62 |
| Top 5 Concentration % | 15,57 |
| Top 10 Concentration % | 29,69 |
| Spend YTD | 33.383.206,71 |
| Spend YTD LY | 29.553.727,91 |
| Spend YTD Growth % | 12,96 |
| Spend YTD Variance | 3.829.478,80 |
| Savings YTD | 515.781,20 |
| Purchase Orders YTD | 1420 |

## Revisão estrutural

- 84 medidas distribuídas em sete pastas; 19 medidas de Data Quality.
- 92 arquivos JSON examinados; 0 falhas de interpretação JSON.
- Seis relacionamentos definidos, quatro ativos e dois inativos.
- Quatro consultas Import parametrizadas por pDataPath.
- Arquivos de documentação fundamental e quatro imagens presentes.

## Situação das correções

| Item | Evidência na versão publicada |
|---|---|
| Seis novas medidas de qualidade | Presentes |
| Not Overdue Value | Formato BRL presente |
| Average Lead Time | Fórmula original, sem exigência de DataPrevista |
| Spend Moving Average 3M | Formato geral |
| OTD Color | Verde a partir de 90%; meta simulada definitiva escolhida pelo autor |
| pDataPath | Caminho local parametrizado; ajuste necessário ao reproduzir |

Decisão do autor: manter a meta simulada de OTD em 90%, a regra original de elegibilidade de Average Lead Time e o formato geral de Spend Moving Average 3M. Essas escolhas não são correções pendentes. A diferença de elegibilidade deve ser considerada se a base futura contiver datas previstas ausentes ou inválidas. Os testes funcionais permanecem pendentes.

## Testes finais no Power BI Desktop

- [ ] Reproduzir em outra pasta, alterando pDataPath e atualizando as quatro consultas.
- [ ] Comparar cartões com os valores recalculados.
- [ ] Confirmar as seis novas medidas de qualidade em zero.
- [ ] Testar Year 2025 e 2026, Business Unit e combinação de filtros.
- [ ] Verificar OTD sem entregas, Savings negativo e divisão por zero.
- [ ] Confirmar Pareto monotônico e final em 100% no contexto selecionado.
- [ ] Testar navegação, sincronização, Clear Filters e tooltips.
- [ ] Executar Performance Analyzer e registrar evidências.
- [ ] Exportar PDF e conferir dimensionamento das páginas.
- [ ] Verificar ausência de segredos e dados confidenciais antes do release.

A base é sintética. O ZIP não contém histórico Git; não foi realizada auditoria de commits anteriores nem execução do Power BI.

[ETL](power-query.md) · [DAX](dax-measures.md) · [Modelo](data-model.md)
