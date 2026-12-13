# User Guide | Supply Chain Analytics

[Voltar ao projeto](../README.md)

## 1. Pré-requisitos

- Windows com Power BI Desktop compatível com PBIP, TMDL e PBIR.
- Git ou GitHub Desktop (opcional para download, recomendado para versionamento).
- Arquivos CSV da pasta `data/` e estrutura completa de `dashboard/`.

Não é necessário publicar o relatório no serviço Power BI para utilizá-lo localmente. O repositório contém a definição do projeto, não uma aplicação web interativa.

## 2. Obter e abrir o projeto

Clone o repositório ou utilize **Code > Download ZIP** no GitHub. Extraia todo o conteúdo em uma pasta local.

```bash
git clone https://github.com/rafaelsilva-data/supply-chain-analytics.git
```

Abra `dashboard/Supply Chain Analytics.pbip` no Power BI Desktop. Preserve as pastas `.Report` e `.SemanticModel` ao lado do arquivo PBIP. Não é suficiente baixar apenas o arquivo PBIP.

## 3. Configurar a fonte de dados

1. No Power BI Desktop, acesse **Transformar dados**.
2. No Editor do Power Query, selecione `pDataPath` ou utilize **Gerenciar parâmetros**.
3. Substitua o caminho original pelo caminho absoluto da pasta `data` na sua máquina. Exemplo: `C:\Projetos\supply-chain-analytics\data\`.
4. Preserve a barra invertida final, necessária para a concatenação dos nomes dos CSVs.
5. Confira as consultas `fCompras`, `dFornecedor`, `dItem` e `dUnidade`.
6. Selecione **Fechar e aplicar**, atualize o relatório e salve.

Se aparecer erro de fonte ao abrir o projeto, ajuste o parâmetro antes de atualizar. Os CSVs usam UTF-8, ponto e vírgula como delimitador e cultura pt-BR para valores decimais. Se a configuração regional causar erro, revise a tipagem no Power Query. Veja [Power Query & ETL](power-query.md).

## 4. Navegação e filtros

| Ícone | Página ou ação |
|---|---|
| Casa | Executive Overview |
| Gráfico | Spend Analytics |
| Pessoas | Supplier Performance |
| Funil com X | Limpar segmentações |

Na edição do Power BI Desktop, utilize Ctrl + clique nos botões de ação. A logo D20 identifica o projeto; o botão roxo destaca a página atual.

Use `Year` e `Business Unit` para selecionar o contexto desejado. Os filtros foram projetados para manter o contexto entre as páginas executivas. O botão de limpeza restaura as seleções das segmentações; não necessariamente elimina filtros fixos do relatório ou seleções de gráficos. Confira a sincronização após configurar o projeto.

## 5. Páginas executivas

### Executive Overview

![Executive Overview](../images/executive-overview.png)

Visão consolidada dos gastos, pedidos, economia, pontualidade, atrasos, tendência mensal e exposição do backlog. Comece por esta página para identificar desvios e direcionar a investigação.

### Spend Analytics

![Spend Analytics](../images/spend-analytics.png)

Analise gastos por ano, categoria e unidade, economia negociada e comparação acumulada YTD. Os cartões históricos abrangem o contexto selecionado; os indicadores YTD usam o ano de referência do contexto, limitado ao corte. Não interprete automaticamente ambos como o mesmo período.

### Supplier Performance

![Supplier Performance](../images/supplier-performance.png)

Utilize a curva de Pareto para entender concentração financeira, o ranking de menor pontualidade para investigar entregas e a tabela para cruzar dados financeiros e operacionais. A classe ABC não é uma nota de qualidade. A meta simulada de OTD é 90%.

## 6. Páginas técnicas e conferência inicial

As seis páginas ocultas são destinadas à validação: Data Quality, Financial Validation, Procurement Validation, Supplier Validation, Delivery Validation e Time Validation. Podem ser acessadas na edição do relatório.

Com filtros restaurados, confira:

| Indicador | Valor de referência |
|---|---:|
| Total Records | 3.000 |
| Purchase Orders | 2.869 |
| Total Spend | R$ 65.773.573,38 |
| Savings | R$ 1.008.592,40 |
| On-Time Delivery | 34,35% |
| Overdue Orders | 88 |

A referência completa e os testes locais estão em [Quality Assurance](quality-assurance.md). A data de análise é fixa em 30/11/2026, portanto atualizar os dados originais não deve avançar automaticamente a data de corte.

## 7. Solução de problemas

| Sintoma | Verificação sugerida |
|---|---|
| Arquivo CSV não encontrado | Caminho pDataPath e barra final |
| Erro de conversão decimal | Cultura pt-BR e delimitador dos CSVs |
| Relatório não abre | Versão do Desktop e estrutura PBIP completa |
| Botão não navega na edição | Ctrl + clique e propriedade Ação |
| Valores diferentes dos esperados | Segmentações, filtros e atualização |
| Alterações não aparecem no Git | Salvar PBIP, conferir Changes e realizar commit/push |

## 8. Manutenção e limites

Use Git para registrar alterações, mantendo arquivos locais de cache e configurações pessoais fora do versionamento conforme `.gitignore`. Não substitua a base sintética por dados confidenciais em um repositório público. Preserve as regras de negócio ou documente alterações junto às medidas DAX.

A reprodução e os testes de desempenho em outro ambiente devem ser registrados antes de declarar a release validada. Consulte [Data Model](data-model.md) e [DAX Measures](dax-measures.md).
