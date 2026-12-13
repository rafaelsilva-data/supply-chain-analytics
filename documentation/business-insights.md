# Business Insights | Supply Chain Analytics

[Voltar ao projeto](../README.md)

## 1. Resumo executivo

O estudo simula uma operação de suprimentos com três unidades, 40 fornecedores, 120 materiais e 3.000 pedidos registrados entre 2025 e novembro de 2026. A data de referência é 30/11/2026. Os dados são integralmente sintéticos: os resultados e recomendações não representam uma empresa real.

A principal oportunidade identificada é a eficiência logística. A economia líquida frente aos preços de referência é positiva, mas apenas 34,35% das entregas elegíveis ocorrem no prazo. O desempenho comercial deve ser analisado em conjunto com a confiabilidade do fornecimento.

![Executive Overview](../images/executive-overview.png)

## 2. Desempenho financeiro

| Indicador | Resultado |
|---|---:|
| Total Spend | R$ 65.773.573,38 |
| Reference Spend | R$ 66.782.165,78 |
| Negotiated Savings | R$ 1.008.592,40 |
| Savings % | 1,51% |
| Average Ticket | R$ 22.925,61 |
| Spend YTD — jan–nov/2026 | R$ 33.383.206,71 |
| Spend YTD LY — jan–nov/2025 | R$ 29.553.727,91 |
| Variação YTD | R$ 3.829.478,80 (+12,96%) |

O Total Spend representa pedidos não cancelados, incluindo pedidos em aberto; não equivale a desembolso realizado. Savings corresponde à diferença líquida entre preço de referência e contratado, não a economia realizada em caixa.

![Spend Analytics](../images/spend-analytics.png)

EPI e Escritório são as categorias de maior gasto, juntas representando aproximadamente 39,5% do total, com base nos rótulos arredondados do dashboard. Recomenda-se priorizar essas categorias em revisões de preço e contratos, sem presumir que maior gasto implica maior potencial de economia.

O crescimento YTD de 12,96% compara os mesmos onze meses de cada ano. Para explicar suas causas, seria necessário decompor variações de quantidade, preço e mix; o crescimento isolado não prova perda de eficiência.

## 3. Procurement e exposição do backlog

| Indicador | Resultado |
|---|---:|
| Pedidos não cancelados | 2.869 |
| Entregues | 2.710 |
| Abertos | 159 |
| Cancelados | 131 |
| Abertos vencidos | 88 |
| Overdue Rate | 55,35% |
| Backlog Value | R$ 3.665.930,62 |
| Overdue Value | R$ 1.772.539,61 |

Aproximadamente 48,35% do valor em aberto está vencido. A taxa de 55,35% representa quantidade de pedidos vencidos sobre abertos, e não participação monetária. Recomenda-se priorizar a cobrança de pedidos vencidos segundo valor, prazo e criticidade, sendo esta última uma informação a incorporar em uma aplicação real.

## 4. Desempenho dos fornecedores

![Supplier Performance](../images/supplier-performance.png)

| Indicador | Resultado |
|---|---:|
| Fornecedores ativos | 40 |
| Concentração Top 5 | 15,57% |
| Concentração Top 10 | 29,69% |
| Entregas elegíveis | 2.710 |
| Entregas no prazo | 931 |
| Entregas atrasadas | 1.779 |
| OTD | 34,35% |
| Lead Time médio | 19,88 dias |
| Lead Time planejado médio | 16,39 dias |
| Atraso médio dos atrasados | 6,62 dias |

A concentração relativamente pulverizada indica que a avaliação não deve se limitar aos cinco maiores fornecedores. A classificação ABC identifica relevância financeira, não risco ou qualidade.

O Fornecedor 07 é um exemplo de conflito entre resultados comerciais e logísticos: segundo maior gasto (R$ 2,06 milhões), economia positiva de aproximadamente R$ 55,84 mil e OTD de 29,63%. Recomenda-se investigar as causas de atraso antes de renegociar condições ou alterar o fornecimento.

A meta simulada de OTD é 90%, definida pelo autor. A distância para a meta é de 55,65 pontos percentuais. As faixas de monitoramento são: abaixo de 80% crítico; de 80% a menos de 90% atenção; a partir de 90% adequado; sem dados, neutro.

## 5. Plano de ação proposto

| Prioridade | Ação | Indicadores de acompanhamento |
|---|---|---|
| Alta | Revisar pedidos vencidos e definir responsáveis pela cobrança | Overdue Orders, Overdue Value |
| Alta | Investigar fornecedores com menor OTD, considerando volume e criticidade | OTD, Eligible Deliveries, Average Delay Days |
| Média | Revisar prazos contratados e capacidade de entrega | Average Lead Time, Average Planned Lead Time |
| Média | Analisar categorias com maior gasto e oportunidades de negociação | Total Spend, Savings % |
| Média | Decompor crescimento anual por preço, quantidade e mix | Spend YTD Growth %, Savings |

As ações são hipóteses gerenciais para o cenário fictício, não resultados de iniciativas implementadas. Não há estimativa comprovada de redução de custos ou melhoria de OTD.

## 6. Limitações e próximos estudos

- Não há informações sobre estoque, criticidade, qualidade física, entregas parciais, condições de pagamento ou frete.
- OTD mede pontualidade, não OTIF; não existe validação de quantidade integral entregue.
- A comparação temporal utiliza uma data de corte fixa e o relacionamento ativo por DataPedido, salvo medidas com outro papel de data explícito.
- Lead Time real e planejado possuem critérios de elegibilidade distintos na implementação mantida. Na base auditada, a diferença não alterou os resultados apresentados.
- A média móvel de três meses mantém o formato numérico geral por decisão do autor.

Os valores de referência foram conciliados com os CSVs em auditoria independente. Consulte [Quality Assurance](quality-assurance.md), [DAX Measures](dax-measures.md) e [Business Context](business-context.md).
