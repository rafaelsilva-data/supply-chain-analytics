<p align="center">
  <img src="assets/icons/logo-d20.svg" width="78" alt="D20 logo">
</p>

<h1 align="center">SUPPLY CHAIN ANALYTICS</h1>

<p align="center">
  <strong>Procurement Performance Dashboard</strong>
</p>

<p align="center">
  Business Intelligence · Spend Analytics · Supplier Performance
</p>

<p align="center">
  <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black">
  <img alt="DAX" src="https://img.shields.io/badge/DAX-7C3AED?style=flat-square">
  <img alt="Power Query" src="https://img.shields.io/badge/Power_Query-107C41?style=flat-square">
  <img alt="PBIP" src="https://img.shields.io/badge/PBIP-TMDL%20%2F%20PBIR-5B21B6?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/Status-Stable-16A34A?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/Version-v1.0.0-7C3AED?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square">
</p>

## 01. Visão geral | Project Overview

Projeto autoral de Business Intelligence de ponta a ponta, desenvolvido para apoiar a gestão estratégica de compras e suprimentos. A solução integra engenharia de dados, modelagem dimensional, indicadores DAX, visualização interativa e controle de versão para monitorar gastos, economia negociada, desempenho de fornecedores e eficiência logística.

**Cenário inteiramente sintético**, destinado à demonstração de competências profissionais. Nenhum resultado representa uma operação empresarial real. Data de referência: **30/11/2026**.

![Executive Overview](images/executive-overview.png)

## 02. Problema de negócio | Business Problem

Como consolidar informações de compras para identificar oportunidades financeiras e problemas de entrega, conciliando desempenho comercial e operacional em uma única solução analítica?

O projeto responde a questões sobre concentração de gastos, evolução temporal, exposição de pedidos vencidos, economia frente aos preços de referência e pontualidade dos fornecedores.

## 03. Resultados | Key Findings

| Indicador | Resultado |
|---|---:|
| Total Spend | R$ 65,77 milhões |
| Purchase Orders | 2.869 |
| Negotiated Savings | R$ 1,01 milhão |
| Savings % | 1,51% |
| On-Time Delivery | 34,35% |
| Overdue Orders | 88 |
| Backlog Value | R$ 3,67 milhões |
| Spend YTD Growth | +12,96% |

A pontualidade é a principal oportunidade do cenário: 65,65% das entregas elegíveis ocorreram após o prazo, enquanto 55,35% dos pedidos em aberto estavam vencidos. A meta simulada de OTD é 90%. O Fornecedor 07 combina relevância financeira e economia positiva com baixa pontualidade, demonstrando a necessidade de avaliar fornecedores além do preço.

O Total Spend considera pedidos não cancelados; Savings é a diferença líquida frente ao preço de referência. O crescimento YTD compara janeiro a novembro de 2026 com o mesmo período de 2025. Consulte o [estudo de caso completo](documentation/business-insights.md).

## 04. Dashboards | Report Pages

### Executive Overview

Visão estratégica de KPIs, tendência mensal, principais fornecedores, status dos pedidos e exposição financeira do backlog. Prévia no início deste README.

### Spend Analytics

Análise financeira por ano, categoria e unidade, economia negociada e comparação YTD.

![Spend Analytics](images/spend-analytics.png)

### Supplier Performance

Curva de Pareto, classificação ABC, ranking de pontualidade e scorecard de fornecedores com formatação condicional.

![Supplier Performance](images/supplier-performance.png)

As três páginas executivas compartilham identidade Purple Graphite, navegação lateral personalizada e filtros de ano e unidade. Seis páginas técnicas ocultas apoiam a validação.

## 05. Arquitetura | Data Architecture

```mermaid
flowchart LR
    A[4 CSVs] --> B[Power Query / M]
    P[pDataPath] --> B
    B --> C[Star Schema / TMDL]
    C --> D[84 medidas DAX]
    D --> E[Power BI / PBIR]
    A --> F[Validação independente Python]
    F -. Conciliação .-> D
```

A base contém 3.000 pedidos, 40 fornecedores, 120 materiais e três unidades. O modelo possui uma tabela fato, quatro dimensões (incluindo calendário) e uma tabela de medidas desconectada. O relacionamento temporal ativo utiliza DataPedido; DataPrevista e DataEntrega possuem relacionamentos inativos.

![Semantic Model](images/semantic-model.png)

| Tecnologia | Aplicação |
|---|---|
| Power Query / M | Extração, tipagem e parametrização de fontes |
| DAX | KPIs, inteligência temporal, Pareto, ABC e formatação condicional |
| Power BI Desktop | Modelo semântico, visualização e navegação |
| PBIP, TMDL, PBIR | Definições versionáveis do projeto |
| Python / pandas | Recálculo independente dos indicadores durante a auditoria |
| Git / GitHub | Controle de versão e documentação |

## 06. Qualidade | Quality Assurance

A auditoria estática do projeto e o recálculo independente dos CSVs confirmaram os principais indicadores financeiros e operacionais. Os 14 testes de integridade registrados não identificaram inconsistências. O catálogo contém 84 medidas DAX, incluindo 19 de qualidade de dados.

Os testes locais de reprodução, interatividade e desempenho permanecem como verificações finais antes da release. Consulte [Quality Assurance](documentation/quality-assurance.md) para evidências, metodologia e limites da auditoria. A meta de 90% de OTD, a elegibilidade original do Lead Time e o formato geral da média móvel são decisões mantidas pelo autor.

## 07. Como executar | Getting Started

1. Clone o repositório ou baixe o ZIP completo.
2. Abra `dashboard/Supply Chain Analytics.pbip` em Power BI Desktop compatível com PBIP/TMDL/PBIR.
3. Em Transformar dados, ajuste `pDataPath` para a pasta `data` local, com barra invertida final.
4. Feche e aplique, atualize o relatório e confira os indicadores de referência.

```bash
git clone https://github.com/rafaelsilva-data/supply-chain-analytics.git
```

Veja o [manual de utilização](documentation/user-guide.md) para detalhes. As imagens são prévias estáticas; para interação utilize o projeto Power BI.

## 08. Documentação | Documentation

| Documento | Conteúdo |
|---|---|
| [Business Context](documentation/business-context.md) | Problema, objetivos e escopo |
| [Data Dictionary](documentation/data-dictionary.md) | Campos, tipos e regras |
| [Data Model](documentation/data-model.md) | Arquitetura e relacionamentos |
| [Power Query & ETL](documentation/power-query.md) | Consultas M e parametrização |
| [DAX Measures](documentation/dax-measures.md) | Catálogo de medidas e lógica |
| [Quality Assurance](documentation/quality-assurance.md) | Auditoria e testes |
| [Business Insights](documentation/business-insights.md) | Estudo de caso e recomendações |
| [User Guide](documentation/user-guide.md) | Reprodução e utilização |

## 09. Estrutura | Repository Structure

```text
supply-chain-analytics/
├── assets/          # Identidade, ícones SVG e temas
├── dashboard/       # PBIP, relatório PBIR e modelo TMDL
├── data/            # CSVs sintéticos
├── documentation/   # Oito documentos técnicos e de negócio
├── images/          # Prévia dos dashboards e modelo
└── README.md
```

## 10. Autor | Author

**Rafael Silva** — Data Analytics & Business Intelligence

[LinkedIn](https://www.linkedin.com/in/rafaelsilva-data/) · [GitHub](https://github.com/rafaelsilva-data)

Projeto de portfólio independente. A licença e a release definitiva ainda serão definidas pelo autor.
