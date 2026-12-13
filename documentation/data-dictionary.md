# Data Dictionary | Dicionário de dados

[Voltar ao projeto](../README.md) · [Contexto de negócio](business-context.md) · [Modelo dimensional](data-model.md)

## 1. Inventário e origem

Os dados são sintéticos, sem correspondência com operações de empresas reais. Os arquivos estão em [data/](../data/), no formato CSV UTF-8 com BOM, delimitador `;`, separador decimal vírgula e datas ISO `AAAA-MM-DD`. A localidade de importação é Português (Brasil).

| Arquivo | Tabela | Registros | Campos |
|---|---|---:|---:|
| [fato_compras.csv](../data/fato_compras.csv) | fCompras | 3.000 | 11 |
| [dim_fornecedor.csv](../data/dim_fornecedor.csv) | dFornecedor | 40 | 4 |
| [dim_item.csv](../data/dim_item.csv) | dItem | 120 | 4 |
| [dim_unidade.csv](../data/dim_unidade.csv) | dUnidade | 3 | 2 |

Período de emissão dos pedidos: janeiro/2025 a novembro/2026. Data de corte: 30/11/2026. A granularidade é um pedido de uma linha por registro.

## 2. fCompras — Tabela fato

| Campo | Tipo lógico | Chave | Regra de preenchimento / descrição |
|---|---|---|---|
| PedidoID | Inteiro | PK lógica | Obrigatório e único; identifica o pedido. |
| DataPedido | Data | FK temporal | Obrigatória; data de emissão. |
| FornecedorID | Inteiro | FK | Obrigatório; referência a dFornecedor. |
| ItemID | Inteiro | FK | Obrigatório; referência a dItem. |
| UnidadeID | Inteiro | FK | Obrigatório; referência a dUnidade. |
| Quantidade | Inteiro | — | Obrigatória, maior que zero; quantidade adquirida. |
| PrecoUnitario | Decimal | — | Obrigatório, maior que zero; preço contratado por unidade, BRL. |
| ValorPedido | Decimal | — | Obrigatório; quantidade × preço unitário, BRL. |
| DataPrevista | Data | FK temporal | Obrigatória; previsão não anterior à emissão. |
| DataEntrega | Data | FK temporal | Obrigatória para entregues; vazia para abertos e cancelados; não anterior à emissão. |
| Status | Texto | — | Obrigatório; Entregue, Aberto ou Cancelado. |

PK lógica identifica a unicidade da base; não pressupõe restrição física de chave primária no Power BI. FK identifica a referência de negócio.

## 3. dFornecedor — Dimensão de fornecedores

| Campo | Tipo lógico | Chave | Regra / descrição |
|---|---|---|---|
| FornecedorID | Inteiro | PK lógica | Obrigatório e único. |
| Fornecedor | Texto | — | Nome fictício do fornecedor. |
| UF | Texto | — | Sigla de unidade federativa. |
| PrazoPadraoDias | Inteiro | — | Prazo padrão de fornecimento, em dias. |

## 4. dItem — Dimensão de materiais

| Campo | Tipo lógico | Chave | Regra / descrição |
|---|---|---|---|
| ItemID | Inteiro | PK lógica | Obrigatório e único. |
| Item | Texto | — | Identificação fictícia do material. |
| Categoria | Texto | — | EPI, Escritório, Mecânica, Informática, Elétrica ou MRO. |
| PrecoReferencia | Decimal | — | Preço unitário de referência em BRL, maior que zero; base para Savings. |

## 5. dUnidade — Dimensão de unidades operacionais

| Campo | Tipo lógico | Chave | Regra / descrição |
|---|---|---|---|
| UnidadeID | Inteiro | PK lógica | Obrigatório e único. |
| Unidade | Texto | — | Nome da unidade operacional. |

| UnidadeID | Unidade |
|---:|---|
| 1 | Unidade Norte |
| 2 | Unidade Sul |
| 3 | Unidade Centro |

## 6. dCalendario — Dimensão calculada

Gerada em DAX, não proveniente de CSV. Uma linha por dia, desde o início do ano da menor DataPedido até o fim do ano da maior data entre pedido, previsão e entrega.

| Campo | Tipo lógico | Descrição |
|---|---|---|
| Data | Data | Chave temporal única. |
| Ano | Inteiro | Ano civil. |
| MesNumero | Inteiro | Número do mês; coluna técnica oculta. |
| Mes | Texto | Nome do mês em português. |
| MesAbrev | Texto | Mês abreviado, ordenado por MesNumero. |
| AnoMes | Texto | Mês e ano, ordenado por AnoMesOrdem. |
| AnoMesOrdem | Inteiro | AAAAMM; coluna técnica oculta. |
| Trimestre | Texto | T1 a T4. |
| AnoTrimestre | Texto | Ano e trimestre. |
| Semestre | Texto | S1 ou S2. |
| Dia | Inteiro | Dia do mês. |
| DiaSemanaNumero | Inteiro | Segunda = 1, domingo = 7; coluna oculta. |
| DiaSemana | Texto | Nome do dia da semana. |
| DiaUtil | Texto | Sim para segunda a sexta; não considera feriados. |
| InicioMes | Data | Primeiro dia do mês. |
| FimMes | Data | Último dia do mês. |

## 7. _Medidas — Tabela técnica

Tabela destinada às medidas DAX, sem relacionamento com as demais tabelas. A coluna Auxiliar permanece oculta. As medidas são organizadas por qualidade, finanças, procurement, fornecedores, entregas, inteligência temporal e formatação condicional.

## 8. Regras de qualidade

- Identificadores obrigatórios e únicos na granularidade definida.
- Integridade referencial das três dimensões de origem.
- Quantidades e preços positivos; conciliação de ValorPedido com quantidade × preço unitário, tolerância de R$ 0,01 na auditoria anterior.
- Status dentro do domínio permitido; datas de entrega coerentes com status e emissão.
- Nenhum pedido ou entrega efetiva posterior à data de corte na base auditada; previsões futuras são permitidas.
- Datas de entrega ausentes são esperadas para pedidos abertos e cancelados.

## 9. Tipos físicos e observações

No snapshot TMDL examinado, inteiros são `int64`, textos são `string`, datas da fato são `dateTime` com semântica de data, e valores decimais são `double`. Os tipos da dimensão calculada são inferidos pelo DAX. A descrição acima utiliza tipos lógicos, independentemente do formato visual. Preços unitários não devem ser somados como indicador de negócio.

As regras descrevem o contrato de dados esperado. A auditoria estática não substitui a execução dos testes no modelo atualizado.

**Autor:** Rafael Silva.
