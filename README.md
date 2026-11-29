# Bruno P. Brito

**Engenharia analítica, governança de dados e BI** — construo soluções analíticas que conectam dados, processos, modelos semânticos, qualidade, segurança e apoio à decisão.

Profissional generalista de Dados e IA, com foco em Engenharia Analítica, Governança de Dados, aplicações confiáveis de IA e soluções de apoio à decisão.

[English](README-en.md) · [LinkedIn](https://www.linkedin.com/in/brunopbrito) · [Email](mailto:contato@brunopbrito.com.br)

---

## O que faço

Transformo fontes operacionais heterogêneas em produtos analíticos governados. Meu trabalho cobre o caminho completo: integração de fontes, transformação, modelagem dimensional, modelos semânticos, controles de qualidade, segurança de acesso e dashboards para negócio e liderança.

Não trato BI como a camada final de uma stack de dados. Ele é uma camada de entrega de um processo maior, e as decisões por trás dele — separação de ambientes, segmentação de datasets, estratégia de atualização, acesso em nível de linha e qualidade de dados — concentram a maior parte do valor.

## Áreas de foco

- Engenharia analítica e engenharia de BI
- Modelagem dimensional, modelos semânticos e definição de métricas
- Governança de dados, qualidade de dados e segurança de acesso
- Pipelines analíticos e integração de múltiplas fontes
- Automação de processos operacionais
- Soluções de apoio à decisão e relatórios executivos
- Avaliação de modelos de IA e governança de IA (em desenvolvimento)

## Stack

**Analytics e BI**
Power BI, DAX, Power Query, modelos semânticos, esquema estrela, modelagem estrela/snowflake, RLS, dashboards executivos e operacionais

**Dados**
SQL, SQL Server, Power BI Data Flows, ETL, tratamento de dados, modelagem dimensional, integração de múltiplas fontes

**Automação e backend**
Power Automate, SharePoint, Python, Flask, Excel avançado, VBA

**IA e avaliação**
Conceitos de LLM, anotação e revisão de dados, avaliação de respostas de modelos, critérios de precisão factual e segurança, fundamentos de RLHF e RLAIF

**Em desenvolvimento**
dbt, DuckDB, orquestração, CI/CD para dados, observabilidade de pipelines

## Projetos em destaque

### Arquitetura Analítica para Governança de Segurança da Informação

Arquitetura ponta a ponta que substituiu a consolidação manual de relatórios de governança por coleta automatizada, modelo semântico em camadas e dashboards governados.

- Seis camadas, de 55 fontes de dados a 44 dashboards governados
- 49 fluxos de automação divididos por intenção: monitoramento, criação, atualização e exclusão
- 3 datasets independentes com 51 tabelas, segmentados por domínio, audiência e periodicidade
- Esquema estrela reorganizado por propósito, com novos fatos associados automaticamente
- Parâmetro único `Modo` alternando entre cargas DEV e PROD
- Row-Level Security como segunda barreira de acesso, complementando permissões da plataforma
- Verificações diárias de qualidade: pendências e linhas em branco tratadas antes de chegar ao dashboard
- Ganho medido: 420 horas por ano, cerca de 0,205 FTE

`Power Query` · `Power Automate` · `Power BI` · `DAX` · `SharePoint` · `RLS`

Repositório: https://github.com/bpb-bruno/is-governance-analytics/blob/main/README.pt-BR.md

### Diagnóstico Operacional

BI corporativo construído sobre milhões de registros, com foco em automação de indicadores críticos e análise operacional.

- SQL Server como origem e Power BI Data Flows na ingestão
- Modelo dimensional com inteligência de tempo
- KPIs de YTD, rolling year e mesma loja
- Otimização de performance em DAX e no modelo

`Power BI` · `DAX` · `SQL Server` · `Data Flows` · `Modelagem Dimensional`

Repositório: https://github.com/bpb-bruno/diagnostico-operacional

### Samaritano Finanças

Plataforma web para simulação de compra e venda de ativos financeiros, com foco em backend analítico e regras de negócio.

- Autenticação e persistência de dados
- Integração com API externa de preços
- Lógica financeira e controle de portfólio

`Python` · `Flask` · `SQLite` · `REST API`

Repositório: https://github.com/bpb-bruno/samaritano-financas

### Controle Financeiro Premium

Sistema financeiro em Excel tratado como plataforma, não como planilha.

- Automação por macros com VBA
- Projeções e lógica financeira
- Tratamento de erros e proteção de dados

`Excel` · `VBA` · `Lógica de Negócio`

Repositório: https://github.com/bpb-bruno/controle-financeiro-premium

## Em construção

Uma carteira enxuta que acrescenta engenharia e avaliação de IA sobre a base analítica, em vez de repetir dashboards:

- **DataTrust Pipeline** — ingestão, validação de schema e qualidade, linhagem, catálogo de métricas e dashboard de confiabilidade
- **PolicyLens** — assistente RAG sobre documentação fictícia de políticas, com resposta baseada em fontes e recusa quando não há evidência
- **TrustEval Lab** — laboratório de avaliação de aplicações com LLM: factualidade, groundedness, consistência, qualidade de recusa, latência e custo
- **ContractGuard** — análise de contratos de dados que identifica alterações incompatíveis de schema e os consumidores afetados

## Formação

- Especialização em **Engenharia de Software**
- Pós-graduação em **Economia**
- Graduação em **Análise e Desenvolvimento de Sistemas**
- **CS50 — Introduction to Computer Science** (Harvard / edX)

## Contato

- LinkedIn: [brunopbrito](https://www.linkedin.com/in/brunopbrito)
- Email: contato@brunopbrito.com.br

---
