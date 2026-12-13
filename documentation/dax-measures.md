# DAX Measures — Supply Chain Analytics

Catálogo extraído da definição efetivamente publicada em `_Medidas.tmdl` no ZIP atualizado. As fórmulas são transcritas do modelo, não propostas de substituição. A tabela `_Medidas` é desconectada das demais tabelas.

## Inventário

| Pasta | Medidas |
|---|---:|
| 00 - Data Quality | 19 |
| 01 - Financial Performance | 8 |
| 02 - Procurement | 14 |
| 03 - Supplier Performance | 13 |
| 04 - Delivery & Lead Time | 11 |
| 05 - Time Intelligence | 16 |
| 06 - Conditional Formatting | 3 |
| **Total** | **84** |

## Regras de negócio e contexto

- Total Spend e Purchase Orders excluem cancelados; não equivalem a desembolso realizado.
- Savings compara preço contratado com referência; inclui pedidos não cancelados.
- Taxas de conclusão e abertura usam pedidos não cancelados; cancelamento usa todos os pedidos.
- OTD considera entregas elegíveis; entrega antecipada conta como pontual.
- Backlog vencido utiliza data prevista anterior a 30/11/2026.
- ABC usa participação acumulada anterior à inclusão do fornecedor.
- YTD usa a data de corte e o último ano do contexto.
- A meta OTD implementada é 90%, com alerta a partir de 80%; trata-se de regra simulada.

## Catálogo de fórmulas

## 00 - Data Quality

### Total Records

Formato TMDL: `0`.

```dax
Total Records =
COUNTROWS(fCompras)
```

### Unique Orders

Formato TMDL: `#,0`.

```dax
Unique Orders =
DISTINCTCOUNT(fCompras[PedidoID])
```

### Duplicate Order IDs

Formato TMDL: `0`.

Dependências de medidas identificadas: `Total Records`, `Unique Orders`.

```dax
Duplicate Order IDs =
[Total Records] - [Unique Orders]
```

### Total Suppliers

Formato TMDL: `0`.

```dax
Total Suppliers =
COUNTROWS(dFornecedor)
```

### Total Items

Formato TMDL: `0`.

```dax
Total Items =
COUNTROWS(dItem)
```

### Total Units

Formato TMDL: `0`.

```dax
Total Units =
COUNTROWS(dUnidade)
```

### Invalid Quantities

Formato TMDL: `0`.

```dax
Invalid Quantities =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            fCompras[Quantidade] <= 0
        )
    ),
    0
)
```

### Invalid Order Values

Formato TMDL: `0`.

```dax
Invalid Order Values =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[ValorPedido]) ||
            fCompras[ValorPedido] < 0
        )
    ),
    0
)
```

### Invalid Supplier Keys

Formato TMDL: `0`.

```dax
Invalid Supplier Keys =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[FornecedorID]) ||
            ISBLANK(RELATED(dFornecedor[FornecedorID]))
        )
    ),
    0
)
```

### Invalid Item Keys

Formato TMDL: `0`.

```dax
Invalid Item Keys =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[ItemID]) ||
            ISBLANK(RELATED(dItem[ItemID]))
        )
    ),
    0
)
```

### Invalid Unit Keys

Formato TMDL: `0`.

```dax
Invalid Unit Keys =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[UnidadeID]) ||
            ISBLANK(RELATED(dUnidade[UnidadeID]))
        )
    ),
    0
)
```

### Order Value Mismatch

Formato TMDL: `0`.

```dax
Order Value Mismatch =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ABS(
                fCompras[ValorPedido] -
                ROUND(
                    fCompras[Quantidade] *
                    fCompras[PrecoUnitario],
                    2
                )
            ) > 0.01
        )
    ),
    0
)
```

### Invalid Delivery Dates

Formato TMDL: `0`.

Dependências de medidas identificadas: `Delivered Orders`, `Eligible Deliveries`.

```dax
Invalid Delivery Dates =
[Delivered Orders] - [Eligible Deliveries]
```

### Missing Order IDs

Formato TMDL: `0`.

```dax
Missing Order IDs =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[PedidoID])
        )
    ),
    0
)
```

### Invalid Unit Prices

Formato TMDL: `0`.

```dax
Invalid Unit Prices =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[PrecoUnitario]) ||
            fCompras[PrecoUnitario] <= 0
        )
    ),
    0
)
```

### Invalid Reference Prices

Formato TMDL: `0`.

```dax
Invalid Reference Prices =
COALESCE(
    COUNTROWS(
        FILTER(
            dItem,
            ISBLANK(dItem[PrecoReferencia]) ||
            dItem[PrecoReferencia] <= 0
        )
    ),
    0
)
```

### Invalid Order Status

Formato TMDL: `0`.

```dax
Invalid Order Status =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            NOT (
                fCompras[Status] IN {
                    "Entregue",
                    "Aberto",
                    "Cancelado"
                }
            )
        )
    ),
    0
)
```

### Invalid Order Dates

Formato TMDL: `0`.

```dax
Invalid Order Dates =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            ISBLANK(fCompras[DataPedido]) ||
            ISBLANK(fCompras[DataPrevista]) ||
            fCompras[DataPrevista] <
                fCompras[DataPedido]
        )
    ),
    0
)
```

### Delivery Status Mismatch

Formato TMDL: `0`.

```dax
Delivery Status Mismatch =
COALESCE(
    COUNTROWS(
        FILTER(
            fCompras,
            (
                fCompras[Status] = "Entregue" &&
                ISBLANK(fCompras[DataEntrega])
            ) ||
            (
                fCompras[Status] IN {
                    "Aberto",
                    "Cancelado"
                } &&
                NOT ISBLANK(fCompras[DataEntrega])
            )
        )
    ),
    0
)
```

## 01 - Financial Performance

### Total Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

```dax
Total Spend =
CALCULATE(
    SUM(fCompras[ValorPedido]),
    KEEPFILTERS(
        fCompras[Status] IN {"Entregue", "Aberto"}
    )
)
```

### Delivered Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

```dax
Delivered Spend =
CALCULATE(
    SUM(fCompras[ValorPedido]),
    KEEPFILTERS(fCompras[Status] = "Entregue")
)
```

### Open Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

```dax
Open Spend =
CALCULATE(
    SUM(fCompras[ValorPedido]),
    KEEPFILTERS(fCompras[Status] = "Aberto")
)
```

### Cancelled Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

```dax
Cancelled Spend =
CALCULATE(
    SUM(fCompras[ValorPedido]),
    KEEPFILTERS(fCompras[Status] = "Cancelado")
)
```

### Average Ticket

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Purchase Orders`, `Total Spend`.

```dax
Average Ticket =
DIVIDE(
    [Total Spend],
    [Purchase Orders]
)
```

### Reference Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

```dax
Reference Spend =
CALCULATE(
    SUMX(
        fCompras,
        fCompras[Quantidade] *
        RELATED(dItem[PrecoReferencia])
    ),
    KEEPFILTERS(
        fCompras[Status] IN {"Entregue", "Aberto"}
    )
)
```

### Savings

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Reference Spend`, `Total Spend`.

```dax
Savings =
[Reference Spend] - [Total Spend]
```

### Savings %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Reference Spend`, `Savings`.

```dax
Savings % =
DIVIDE(
    [Savings],
    [Reference Spend]
)
```

## 02 - Procurement

### Purchase Orders

Formato TMDL: `#,0`.

```dax
Purchase Orders =
CALCULATE(
    DISTINCTCOUNT(fCompras[PedidoID]),
    KEEPFILTERS(
        fCompras[Status] IN {"Entregue", "Aberto"}
    )
)
```

### Total Quantity

Formato TMDL: `0`.

```dax
Total Quantity =
CALCULATE(
    SUM(fCompras[Quantidade]),
    KEEPFILTERS(
        fCompras[Status] IN {"Entregue", "Aberto"}
    )
)
```

### Delivered Orders

Formato TMDL: `#,0`.

```dax
Delivered Orders =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(fCompras[PedidoID]),
        KEEPFILTERS(fCompras[Status] = "Entregue")
    ),
    0
)
```

### Open Orders

Formato TMDL: `0`.

```dax
Open Orders =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(fCompras[PedidoID]),
        KEEPFILTERS(fCompras[Status] = "Aberto")
    ),
    0
)
```

### Cancelled Orders

Formato TMDL: `0`.

```dax
Cancelled Orders =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(fCompras[PedidoID]),
        KEEPFILTERS(fCompras[Status] = "Cancelado")
    ),
    0
)
```

### Order Completion Rate

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Delivered Orders`, `Purchase Orders`.

```dax
Order Completion Rate =
DIVIDE(
    [Delivered Orders],
    [Purchase Orders]
)
```

### Cancellation Rate

Formato TMDL: `#,0.00%;-#,0.00%;#,0.00%`.

Dependências de medidas identificadas: `Cancelled Orders`, `Unique Orders`.

```dax
Cancellation Rate =
DIVIDE(
    [Cancelled Orders],
    [Unique Orders]
)
```

### Open Order Rate

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Open Orders`, `Purchase Orders`.

```dax
Open Order Rate =
DIVIDE(
    [Open Orders],
    [Purchase Orders]
)
```

### Backlog Value

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Open Spend`.

```dax
Backlog Value =
[Open Spend]
```

### Average Quantity per Order

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `Purchase Orders`, `Total Quantity`.

```dax
Average Quantity per Order =
DIVIDE(
    [Total Quantity],
    [Purchase Orders]
)
```

### Overdue Orders

Formato TMDL: `0`.

Dependências de medidas identificadas: `Analysis Date`.

```dax
Overdue Orders =
VAR ReferenceDate = [Analysis Date]
RETURN
    COALESCE(
        CALCULATE(
            DISTINCTCOUNT(fCompras[PedidoID]),
            KEEPFILTERS(fCompras[Status] = "Aberto"),
            KEEPFILTERS(
                FILTER(
                    fCompras,
                    NOT ISBLANK(fCompras[DataPrevista]) &&
                    fCompras[DataPrevista] < ReferenceDate &&
                    fCompras[DataPedido] <= ReferenceDate
                )
            )
        ),
        0
    )
```

### Overdue Value

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`.

```dax
Overdue Value =
VAR ReferenceDate = [Analysis Date]
RETURN
    COALESCE(
        CALCULATE(
            SUM(fCompras[ValorPedido]),
            KEEPFILTERS(fCompras[Status] = "Aberto"),
            KEEPFILTERS(
                FILTER(
                    fCompras,
                    NOT ISBLANK(fCompras[DataPrevista]) &&
                    fCompras[DataPrevista] < ReferenceDate &&
                    fCompras[DataPedido] <= ReferenceDate
                )
            )
        ),
        0
    )
```

### Overdue Rate

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Open Orders`, `Overdue Orders`.

```dax
Overdue Rate =
DIVIDE(
    [Overdue Orders],
    [Open Orders]
)
```

### Not Overdue Value

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Backlog Value`, `Overdue Value`.

```dax
Not Overdue Value =
[Backlog Value] - [Overdue Value]
```

## 03 - Supplier Performance

### Active Suppliers

Formato TMDL: `0`.

```dax
Active Suppliers =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(fCompras[FornecedorID]),
        KEEPFILTERS(
            fCompras[Status] IN {"Entregue", "Aberto"}
        )
    ),
    0
)
```

### Supplier Activity Rate

Formato TMDL: `#,0.00%;-#,0.00%;#,0.00%`.

Dependências de medidas identificadas: `Active Suppliers`, `Total Suppliers`.

```dax
Supplier Activity Rate =
DIVIDE(
    [Active Suppliers],
    [Total Suppliers]
)
```

### Average Spend per Supplier

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Active Suppliers`, `Total Spend`.

```dax
Average Spend per Supplier =
DIVIDE(
    [Total Spend],
    [Active Suppliers]
)
```

### Selected Supplier Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Total Spend`.

```dax
Selected Supplier Spend =
CALCULATE(
    [Total Spend],
    ALLSELECTED(dFornecedor)
)
```

### Supplier Spend %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Selected Supplier Spend`, `Total Spend`.

```dax
Supplier Spend % =
DIVIDE(
    [Total Spend],
    [Selected Supplier Spend]
)
```

### Supplier Spend Rank

Formato TMDL: `0`.

Dependências de medidas identificadas: `Total Spend`.

```dax
Supplier Spend Rank =
VAR CurrentSpend =
    [Total Spend]

VAR SupplierBase =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES(dFornecedor[FornecedorID]),
            "@Spend", [Total Spend]
        ),
        ALLSELECTED(dFornecedor)
    )

VAR ActiveBase =
    FILTER(
        SupplierBase,
        [@Spend] > 0
    )

RETURN
    IF(
        HASONEVALUE(dFornecedor[FornecedorID]) &&
        CurrentSpend > 0,
        RANKX(
            ActiveBase,
            [@Spend],
            CurrentSpend,
            DESC,
            DENSE
        )
    )
```

### Top 5 Supplier Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Total Spend`.

```dax
Top 5 Supplier Spend =
VAR SupplierBase =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES(dFornecedor[FornecedorID]),
            "@Spend", [Total Spend]
        ),
        ALLSELECTED(dFornecedor)
    )

VAR TopSuppliers =
    TOPN(
        5,
        FILTER(SupplierBase, [@Spend] > 0),
        [@Spend], DESC,
        dFornecedor[FornecedorID], ASC
    )

RETURN
    SUMX(
        TopSuppliers,
        [@Spend]
    )
```

### Top 5 Supplier Concentration

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Selected Supplier Spend`, `Top 5 Supplier Spend`.

```dax
Top 5 Supplier Concentration =
DIVIDE(
    [Top 5 Supplier Spend],
    [Selected Supplier Spend]
)
```

### Top 10 Supplier Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Total Spend`.

```dax
Top 10 Supplier Spend =
VAR SupplierBase =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES(dFornecedor[FornecedorID]),
            "@Spend", [Total Spend]
        ),
        ALLSELECTED(dFornecedor)
    )

VAR TopSuppliers =
    TOPN(
        10,
        FILTER(SupplierBase, [@Spend] > 0),
        [@Spend], DESC,
        dFornecedor[FornecedorID], ASC
    )

RETURN
    SUMX(
        TopSuppliers,
        [@Spend]
    )
```

### Top 10 Supplier Concentration

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Selected Supplier Spend`, `Top 10 Supplier Spend`.

```dax
Top 10 Supplier Concentration =
DIVIDE(
    [Top 10 Supplier Spend],
    [Selected Supplier Spend]
)
```

### Cumulative Supplier Spend

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Total Spend`.

```dax
Cumulative Supplier Spend =
VAR CurrentSpend =
    [Total Spend]

VAR CurrentSupplier =
    SELECTEDVALUE(dFornecedor[FornecedorID])

VAR SupplierBase =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES(dFornecedor[FornecedorID]),
            "@Spend", [Total Spend]
        ),
        ALLSELECTED(dFornecedor)
    )

RETURN
    IF(
        HASONEVALUE(dFornecedor[FornecedorID]) &&
        CurrentSpend > 0,
        SUMX(
            FILTER(
                SupplierBase,
                [@Spend] > CurrentSpend ||
                (
                    [@Spend] = CurrentSpend &&
                    dFornecedor[FornecedorID] <= CurrentSupplier
                )
            ),
            [@Spend]
        )
    )
```

### Cumulative Supplier Spend %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Cumulative Supplier Spend`, `Selected Supplier Spend`.

```dax
Cumulative Supplier Spend % =
DIVIDE(
    [Cumulative Supplier Spend],
    [Selected Supplier Spend]
)
```

### Supplier ABC Class

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `Cumulative Supplier Spend`, `Selected Supplier Spend`, `Total Spend`.

```dax
Supplier ABC Class =
VAR CumulativeBefore =
    DIVIDE(
        [Cumulative Supplier Spend] - [Total Spend],
        [Selected Supplier Spend]
    )

RETURN
    IF(
        HASONEVALUE(dFornecedor[FornecedorID]) &&
        [Total Spend] > 0,
        SWITCH(
            TRUE(),
            CumulativeBefore < 0.80, "A",
            CumulativeBefore < 0.95, "B",
            "C"
        )
    )
```

## 04 - Delivery & Lead Time

### Eligible Deliveries

Formato TMDL: `#,0`.

```dax
Eligible Deliveries =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(fCompras[PedidoID]),
        KEEPFILTERS(fCompras[Status] = "Entregue"),
        KEEPFILTERS(
            FILTER(
                fCompras,
                NOT ISBLANK(fCompras[DataPedido]) &&
                NOT ISBLANK(fCompras[DataEntrega]) &&
                NOT ISBLANK(fCompras[DataPrevista]) &&
                fCompras[DataEntrega] >= fCompras[DataPedido] &&
                fCompras[DataPrevista] >= fCompras[DataPedido]
            )
        )
    ),
    0
)
```

### Average Lead Time

Formato TMDL: `0.00`.

```dax
Average Lead Time =
CALCULATE(
    AVERAGEX(
        FILTER(
            fCompras,
            NOT ISBLANK(fCompras[DataPedido]) &&
            NOT ISBLANK(fCompras[DataEntrega]) &&
            fCompras[DataEntrega] >= fCompras[DataPedido]
        ),
        DATEDIFF(
            fCompras[DataPedido],
            fCompras[DataEntrega],
            DAY
        )
    ),
    KEEPFILTERS(fCompras[Status] = "Entregue")
)
```

### Average Planned Lead Time

Formato TMDL: `0.00`.

```dax
Average Planned Lead Time =
CALCULATE(
    AVERAGEX(
        FILTER(
            fCompras,
            NOT ISBLANK(fCompras[DataPedido]) &&
            NOT ISBLANK(fCompras[DataEntrega]) &&
            NOT ISBLANK(fCompras[DataPrevista]) &&
            fCompras[DataEntrega] >= fCompras[DataPedido] &&
            fCompras[DataPrevista] >= fCompras[DataPedido]
        ),
        DATEDIFF(
            fCompras[DataPedido],
            fCompras[DataPrevista],
            DAY
        )
    ),
    KEEPFILTERS(fCompras[Status] = "Entregue")
)
```

### Average Lead Time Variance

Formato TMDL: `0.00`.

```dax
Average Lead Time Variance =
CALCULATE(
    AVERAGEX(
        FILTER(
            fCompras,
            NOT ISBLANK(fCompras[DataPedido]) &&
            NOT ISBLANK(fCompras[DataEntrega]) &&
            NOT ISBLANK(fCompras[DataPrevista]) &&
            fCompras[DataEntrega] >= fCompras[DataPedido] &&
            fCompras[DataPrevista] >= fCompras[DataPedido]
        ),
        DATEDIFF(
            fCompras[DataPrevista],
            fCompras[DataEntrega],
            DAY
        )
    ),
    KEEPFILTERS(fCompras[Status] = "Entregue")
)
```

### On-Time Orders

Formato TMDL: `0`.

Dependências de medidas identificadas: `Eligible Deliveries`.

```dax
On-Time Orders =
COALESCE(
    CALCULATE(
        [Eligible Deliveries],
        KEEPFILTERS(
            fCompras[DataEntrega] <= fCompras[DataPrevista]
        )
    ),
    0
)
```

### Late Orders

Formato TMDL: `0`.

Dependências de medidas identificadas: `Eligible Deliveries`.

```dax
Late Orders =
COALESCE(
    CALCULATE(
        [Eligible Deliveries],
        KEEPFILTERS(
            fCompras[DataEntrega] > fCompras[DataPrevista]
        )
    ),
    0
)
```

### Early Orders

Formato TMDL: `0`.

Dependências de medidas identificadas: `Eligible Deliveries`.

```dax
Early Orders =
COALESCE(
    CALCULATE(
        [Eligible Deliveries],
        KEEPFILTERS(
            fCompras[DataEntrega] < fCompras[DataPrevista]
        )
    ),
    0
)
```

### On-Time Delivery %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Eligible Deliveries`, `On-Time Orders`.

```dax
On-Time Delivery % =
DIVIDE(
    [On-Time Orders],
    [Eligible Deliveries]
)
```

### Late Delivery %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Eligible Deliveries`, `Late Orders`.

```dax
Late Delivery % =
DIVIDE(
    [Late Orders],
    [Eligible Deliveries]
)
```

### Average Delay Days

Formato TMDL: `0.00`.

```dax
Average Delay Days =
CALCULATE(
    AVERAGEX(
        FILTER(
            fCompras,
            NOT ISBLANK(fCompras[DataPedido]) &&
            NOT ISBLANK(fCompras[DataEntrega]) &&
            NOT ISBLANK(fCompras[DataPrevista]) &&
            fCompras[DataPrevista] >= fCompras[DataPedido] &&
            fCompras[DataEntrega] > fCompras[DataPrevista]
        ),
        DATEDIFF(
            fCompras[DataPrevista],
            fCompras[DataEntrega],
            DAY
        )
    ),
    KEEPFILTERS(fCompras[Status] = "Entregue")
)
```

### Delivered Orders by Delivery Date

Formato TMDL: `0`.

Dependências de medidas identificadas: `Delivered Orders`.

```dax
Delivered Orders by Delivery Date =
CALCULATE(
    [Delivered Orders],
    USERELATIONSHIP(
        dCalendario[Data],
        fCompras[DataEntrega]
    )
)
```

## 05 - Time Intelligence

### Analysis Date

Formato TMDL: `Short Date`.

```dax
Analysis Date =
DATE(2026, 11, 30)
```

### Spend Period

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend Period =
VAR Cutoff = [Analysis Date]
RETURN
    CALCULATE(
        [Total Spend],
        KEEPFILTERS(
            dCalendario[Data] <= Cutoff
        )
    )
```

### Spend PM

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend PM =
VAR Cutoff = [Analysis Date]
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff,
        CALCULATE(
            [Total Spend],
            DATEADD(
                dCalendario[Data],
                -1,
                MONTH
            )
        )
    )
```

### Spend MoM

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Spend PM`, `Spend Period`.

```dax
Spend MoM =
VAR CurrentSpend = [Spend Period]
VAR PreviousSpend = [Spend PM]
RETURN
    IF(
        NOT ISBLANK(CurrentSpend) &&
        NOT ISBLANK(PreviousSpend),
        CurrentSpend - PreviousSpend
    )
```

### Spend MoM %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Spend MoM`, `Spend PM`.

```dax
Spend MoM % =
DIVIDE(
    [Spend MoM],
    [Spend PM]
)
```

### Spend LY

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend LY =
VAR Cutoff = [Analysis Date]
VAR CurrentDates =
    FILTER(
        VALUES(dCalendario[Data]),
        dCalendario[Data] <= Cutoff
    )
RETURN
    IF(
        NOT ISEMPTY(CurrentDates),
        CALCULATE(
            [Total Spend],
            REMOVEFILTERS(dCalendario),
            SAMEPERIODLASTYEAR(CurrentDates)
        )
    )
```

### Spend YoY

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Spend LY`, `Spend Period`.

```dax
Spend YoY =
VAR CurrentSpend = [Spend Period]
VAR PreviousSpend = [Spend LY]
RETURN
    IF(
        NOT ISBLANK(CurrentSpend) &&
        NOT ISBLANK(PreviousSpend),
        CurrentSpend - PreviousSpend
    )
```

### Spend YoY %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Spend LY`, `Spend YoY`.

```dax
Spend YoY % =
DIVIDE(
    [Spend YoY],
    [Spend LY]
)
```

### Spend YTD

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend YTD =
VAR Cutoff = [Analysis Date]
VAR EndDate =
    MIN(
        MAX(dCalendario[Data]),
        Cutoff
    )
VAR StartDate =
    DATE(YEAR(EndDate), 1, 1)
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff,
        CALCULATE(
            [Total Spend],
            REMOVEFILTERS(dCalendario),
            DATESBETWEEN(
                dCalendario[Data],
                StartDate,
                EndDate
            )
        )
    )
```

### Spend YTD LY

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend YTD LY =
VAR Cutoff = [Analysis Date]
VAR EndDate =
    MIN(
        MAX(dCalendario[Data]),
        Cutoff
    )
VAR EndDateLY =
    EDATE(EndDate, -12)
VAR StartDateLY =
    DATE(YEAR(EndDateLY), 1, 1)
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff,
        CALCULATE(
            [Total Spend],
            REMOVEFILTERS(dCalendario),
            DATESBETWEEN(
                dCalendario[Data],
                StartDateLY,
                EndDateLY
            )
        )
    )
```

### Spend YTD Growth %

Formato TMDL: `0.00%;-0.00%;0.00%`.

Dependências de medidas identificadas: `Spend YTD`, `Spend YTD LY`.

```dax
Spend YTD Growth % =
VAR CurrentYTD = [Spend YTD]
VAR PreviousYTD = [Spend YTD LY]
RETURN
    IF(
        NOT ISBLANK(CurrentYTD) &&
        NOT ISBLANK(PreviousYTD),
        DIVIDE(
            CurrentYTD - PreviousYTD,
            PreviousYTD
        )
    )
```

### Spend Rolling 3M

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Total Spend`.

```dax
Spend Rolling 3M =
VAR Cutoff = [Analysis Date]
VAR EndDate =
    MIN(
        MAX(dCalendario[Data]),
        Cutoff
    )
VAR StartDate =
    EOMONTH(EndDate, -3) + 1
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff &&
        StartDate >= DATE(2025, 1, 1),
        CALCULATE(
            [Total Spend],
            REMOVEFILTERS(dCalendario),
            DATESBETWEEN(
                dCalendario[Data],
                StartDate,
                EndDate
            )
        )
    )
```

### Spend Moving Average 3M

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `Spend Rolling 3M`.

```dax
Spend Moving Average 3M =
DIVIDE(
    [Spend Rolling 3M],
    3
)
```

### Savings YTD

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Analysis Date`, `Savings`.

```dax
Savings YTD =
VAR Cutoff = [Analysis Date]
VAR EndDate =
    MIN(
        MAX(dCalendario[Data]),
        Cutoff
    )
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff,
        CALCULATE(
            [Savings],
            REMOVEFILTERS(dCalendario),
            DATESBETWEEN(
                dCalendario[Data],
                DATE(YEAR(EndDate), 1, 1),
                EndDate
            )
        )
    )
```

### Purchase Orders YTD

Formato TMDL: `#,0`.

Dependências de medidas identificadas: `Analysis Date`, `Purchase Orders`.

```dax
Purchase Orders YTD =
VAR Cutoff = [Analysis Date]
VAR EndDate =
    MIN(
        MAX(dCalendario[Data]),
        Cutoff
    )
RETURN
    IF(
        MIN(dCalendario[Data]) <= Cutoff,
        CALCULATE(
            [Purchase Orders],
            REMOVEFILTERS(dCalendario),
            DATESBETWEEN(
                dCalendario[Data],
                DATE(YEAR(EndDate), 1, 1),
                EndDate
            )
        )
    )
```

### Spend YTD Variance

Formato TMDL: `"R$"\ #,0.00;-"R$"\ #,0.00;"R$"\ #,0.00`.

Dependências de medidas identificadas: `Spend YTD`, `Spend YTD LY`.

```dax
Spend YTD Variance =
VAR CurrentYTD = [Spend YTD]
VAR PreviousYTD = [Spend YTD LY]
RETURN
    IF(
        NOT ISBLANK(CurrentYTD) &&
        NOT ISBLANK(PreviousYTD),
        CurrentYTD - PreviousYTD
    )
```

## 06 - Conditional Formatting

### Supplier ABC Color

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `Supplier ABC Class`.

```dax
Supplier ABC Color =
SWITCH(
    [Supplier ABC Class],
    "A", "#A78BFA",
    "B", "#60A5FA",
    "C", "#94A3B8",
    "#CBD5E1"
)
```

### Savings Color

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `Savings`.

```dax
Savings Color =
VAR _Savings = [Savings]

RETURN
    SWITCH(
        TRUE(),
        ISBLANK(_Savings), "#CBD5E1",
        _Savings < 0, "#FB7185",
        _Savings > 0, "#34D399",
        "#CBD5E1"
    )
```

### On-Time Delivery Color

Formato TMDL: `Não definido explicitamente`.

Dependências de medidas identificadas: `On-Time Delivery %`.

```dax
On-Time Delivery Color =
VAR _OTD = [On-Time Delivery %]

RETURN
    SWITCH(
        TRUE(),
        ISBLANK(_OTD), "#CBD5E1",
        _OTD < 0.80, "#FB7185",
        _OTD < 0.90, "#FBBF24",
        _OTD >= 0.90, "#34D399",
        "#CBD5E1"
    )
```

## Pontos de revisão

- `Average Lead Time` não exige DataPrevista válida, diferentemente da população de Eligible Deliveries. A diferença não afeta a base atual, mas deve ser considerada em futuras cargas.
- `Spend Moving Average 3M` não tem formato monetário explícito.
- A meta OTD no código é 90%, e não os 95% sugeridos anteriormente.
- `Not Overdue Value` já possui formato monetário BRL.
- As medidas de tempo precisam de testes em períodos descontínuos e meses parciais.

[Modelo dimensional](data-model.md) · [Auditoria](quality-assurance.md) · [ETL](power-query.md)
