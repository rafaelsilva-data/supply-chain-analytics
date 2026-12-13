# Data Model | Modelo dimensional

[Voltar ao projeto](../README.md) · [Contexto de negócio](business-context.md) · [Dicionário de dados](data-dictionary.md)

## 1. Arquitetura

O modelo semântico adota Star Schema em modo Import. A tabela fato fCompras concentra os registros transacionais e as dimensões oferecem contexto para análise por fornecedor, material, unidade e período. A granularidade é um pedido de uma linha por registro.

![Modelo semântico](../images/semantic-model.png)

## 2. Fluxo de dados

```mermaid
flowchart TD
    A[Quatro arquivos CSV] --> B[Power Query / ETL]
    P[pDataPath] --> B
    B --> C[Modelo semântico - Star Schema]
    C --> D[Medidas DAX]
    D --> E[Relatório Power BI]
    E --> F[Executive Overview]
    E --> G[Spend Analytics]
    E --> H[Supplier Performance]
```

O projeto é versionado em Git/GitHub no formato PBIP, com definições TMDL do modelo e PBIR do relatório. O versionamento é transversal ao fluxo, e não uma transformação dos dados.

## 3. Tabelas do modelo

| Tabela | Papel | Origem |
|---|---|---|
| fCompras | Fato transacional | fato_compras.csv |
| dFornecedor | Dimensão de fornecedor | dim_fornecedor.csv |
| dItem | Dimensão de material | dim_item.csv |
| dUnidade | Dimensão de unidade | dim_unidade.csv |
| dCalendario | Dimensão temporal | Tabela calculada em DAX |
| _Medidas | Organização de medidas | Tabela técnica desconectada |

```mermaid
flowchart TD
    F[dFornecedor] -->|1:N ativo| C[fCompras]
    I[dItem] -->|1:N ativo| C
    U[dUnidade] -->|1:N ativo| C
    D[dCalendario] -->|1:N DataPedido ativo| C
    D -.->|DataPrevista inativo| C
    D -.->|DataEntrega inativo| C
    M[_Medidas - desconectada]
```

As setas representam a direção de propagação dos filtros, das dimensões para a fato. As linhas pontilhadas representam relacionamentos inativos.

## 4. Relacionamentos

| Dimensão (lado 1) | Fato (lado N) | Estado | Filtro |
|---|---|---|---|
| dFornecedor[FornecedorID] | fCompras[FornecedorID] | Ativo | Unidirecional |
| dItem[ItemID] | fCompras[ItemID] | Ativo | Unidirecional |
| dUnidade[UnidadeID] | fCompras[UnidadeID] | Ativo | Unidirecional |
| dCalendario[Data] | fCompras[DataPedido] | Ativo | Unidirecional |
| dCalendario[Data] | fCompras[DataPrevista] | Inativo | Unidirecional |
| dCalendario[Data] | fCompras[DataEntrega] | Inativo | Unidirecional |

São quatro relacionamentos ativos e dois inativos. A configuração reduz ambiguidades de filtragem e permite utilizar diferentes papéis da dimensão temporal conforme a necessidade analítica.

## 5. Inteligência temporal

O calendário é contínuo e cobre anos completos, considerando o início do ano da menor DataPedido e o final do ano da maior data entre pedido, previsão e entrega. Data é a chave temporal. A data/hora automática foi desabilitada.

Por padrão, filtros de ano e mês analisam a data de emissão do pedido. Medidas específicas podem ativar o relacionamento de entrega ou previsão com USERELATIONSHIP. Exemplo ilustrativo de aplicação:

```dax
Delivered Orders by Delivery Date =
CALCULATE(
    [Delivered Orders],
    USERELATIONSHIP(dCalendario[Data], fCompras[DataEntrega])
)
```

A data de referência de 30/11/2026 é uma regra de análise e não deve ser confundida com o último dia da dimensão calendário. Comparações YTD devem usar períodos equivalentes.

## 6. Organização e governança

- Chaves técnicas de fornecedor, item e unidade são ocultadas para reduzir poluição no painel de campos.
- MesAbrev é ordenado por MesNumero; AnoMes por AnoMesOrdem.
- A tabela _Medidas é desconectada, com coluna Auxiliar oculta.
- Medidas são agrupadas em pastas de exibição de 00 - Data Quality a 06 - Conditional Formatting.
- Agregações financeiras devem utilizar medidas explícitas que preservem as regras de negócio; somas de preços unitários não são indicadores válidos.

## 7. Estrutura física e portabilidade

```text
dashboard/
├── Supply Chain Analytics.pbip
├── Supply Chain Analytics.Report/
│   ├── definition.pbir
│   └── definition/
└── Supply Chain Analytics.SemanticModel/
    └── definition/
        ├── model.tmdl
        ├── relationships.tmdl
        └── tables/
```

Os CSVs são importados por consultas M parametrizadas com pDataPath. Para reproduzir em outro computador, ajustar o parâmetro para a pasta data local (incluindo separador final), aplicar as alterações e atualizar o modelo. O arquivo PBIP deve permanecer junto às pastas de relatório e modelo.

## 8. Validação e limitações

A revisão estática anterior confirmou a estrutura dimensional e a coerência dos relacionamentos. A auditoria dos CSVs conciliou as principais métricas financeiras e operacionais. A execução do modelo corrigido, testes de filtros, desempenho e reprodução em outra pasta são verificações distintas e devem ser confirmadas antes da release.

O modelo representa um cenário simplificado de pedidos de uma linha. Uma aplicação real com múltiplos itens por pedido, entregas parciais ou histórico de preços exigiria revisão da granularidade e das regras de cálculo.

**Autor:** Rafael Silva.
