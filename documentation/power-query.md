# Power Query & ETL — Supply Chain Analytics

## Arquitetura

Quatro consultas M em modo Import alimentam as tabelas de origem. O calendário é calculado no modelo e não é uma quinta fonte CSV.

```mermaid
flowchart LR
    A[Arquivos CSV] --> B[File.Contents]
    P[pDataPath] --> B
    B --> C[Csv.Document]
    C --> D[PromoteHeaders]
    D --> E[TransformColumnTypes]
    E --> F[Modelo semântico]
    F --> G[DAX e relatórios]
```

| Consulta | Arquivo | Colunas |
|---|---|---:|
| fCompras | fato_compras.csv | 11 |
| dFornecedor | dim_fornecedor.csv | 4 |
| dItem | dim_item.csv | 4 |
| dUnidade | dim_unidade.csv | 2 |

## Parâmetro de origem

O parâmetro é obrigatório, textual e centraliza o diretório. A barra final é necessária porque as consultas concatenam o nome do arquivo diretamente. Expressão publicada:

```powerquery
let
    Fonte = "C:\Portifolio\supply-chain-analytics\data\" meta [IsParameterQuery = true, IsParameterQueryRequired = true, Type = type text]
in
    Fonte
```

## Consultas M publicadas

### fCompras

```powerquery
let
  Origem = Csv.Document(File.Contents(pDataPath & "fato_compras.csv"), [Delimiter = ";", Columns = 11, Encoding = 65001]),
  #"Cabeçalhos promovidos" = Table.PromoteHeaders(Origem, [PromoteAllScalars = true]),
  #"Tipo de coluna alterado" = Table.TransformColumnTypes(#"Cabeçalhos promovidos", {{"PedidoID", Int64.Type}, {"DataPedido", type date}, {"FornecedorID", Int64.Type}, {"ItemID", Int64.Type}, {"UnidadeID", Int64.Type}, {"Quantidade", Int64.Type}, {"PrecoUnitario", type number}, {"ValorPedido", type number}, {"DataPrevista", type date}, {"DataEntrega", type date}, {"Status", type text}})
in
  #"Tipo de coluna alterado"
```

### dFornecedor

```powerquery
let
  Origem = Csv.Document(File.Contents(pDataPath&"dim_fornecedor.csv"), [Delimiter = ";", Columns = 4, Encoding = 65001]),
  #"Cabeçalhos promovidos" = Table.PromoteHeaders(Origem, [PromoteAllScalars = true]),
  #"Tipo de coluna alterado" = Table.TransformColumnTypes(#"Cabeçalhos promovidos", {{"FornecedorID", Int64.Type}, {"Fornecedor", type text}, {"UF", type text}, {"PrazoPadraoDias", Int64.Type}})
in
  #"Tipo de coluna alterado"
```

### dItem

```powerquery
let
  Origem = Csv.Document(File.Contents(pDataPath&"dim_item.csv"), [Delimiter = ";", Columns = 4, Encoding = 65001]),
  #"Cabeçalhos promovidos" = Table.PromoteHeaders(Origem, [PromoteAllScalars = true]),
  #"Tipo de coluna alterado" = Table.TransformColumnTypes(#"Cabeçalhos promovidos", {{"ItemID", Int64.Type}, {"Item", type text}, {"Categoria", type text}, {"PrecoReferencia", type number}})
in
  #"Tipo de coluna alterado"
```

### dUnidade

```powerquery
let
  Origem = Csv.Document(File.Contents(pDataPath&"dim_unidade.csv"), [Delimiter = ";", Columns = 2, Encoding = 65001]),
  #"Cabeçalhos promovidos" = Table.PromoteHeaders(Origem, [PromoteAllScalars = true]),
  #"Tipo de coluna alterado" = Table.TransformColumnTypes(#"Cabeçalhos promovidos", {{"UnidadeID", Int64.Type}, {"Unidade", type text}})
in
  #"Tipo de coluna alterado"
```

## Transformações e decisões

1. Extração com `File.Contents` e leitura CSV delimitada por ponto e vírgula, UTF-8 (65001).
2. Promoção da primeira linha a cabeçalho.
3. Tipagem explícita de IDs e quantidades como inteiros, datas como date, valores como number e descrições como text.
4. Carga Import no modelo dimensional. Não há etapas explícitas de remoção de duplicados, imputação ou filtragem de linhas nas consultas publicadas; os controles são realizados na auditoria e nas medidas de qualidade.

O modelo declara `culture` e `sourceQueryCulture` como `pt-BR`. As chamadas `Table.TransformColumnTypes` não passam cultura explicitamente. Para maior robustez em futuras versões, considerar o terceiro argumento `"pt-BR"`. A implementação atual usa `type number` para valores monetários; decimal fixo é uma melhoria opcional, não uma característica implementada.

## Reprodução em outro ambiente

1. Baixe ou clone o repositório.
2. Abra `dashboard/Supply Chain Analytics.pbip` em Power BI Desktop compatível com PBIP/TMDL/PBIR.
3. Abra Transformar dados e altere `pDataPath` para o diretório absoluto local `data`, com barra final.
4. Confira as quatro consultas, feche e aplique, e atualize o relatório.
5. Verifique os totais de referência na [auditoria](quality-assurance.md).

O caminho entre relatório e modelo é relativo; o caminho das fontes CSV é parametrizado, mas não automaticamente relativo. A execução em outro computador ainda precisa ser comprovada.

[Contexto](business-context.md) · [Dicionário](data-dictionary.md) · [Modelo](data-model.md) · [DAX](dax-measures.md)
