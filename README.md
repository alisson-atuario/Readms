
# asgra-ecosystem

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
  <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

Repositório central da ASGRA para infraestrutura de dados, analytics e automação de workflows,
seguindo padrões consolidados de engenharia de dados e ciência de dados.

---

## Visão Executiva

O **asgra-ecosystem** consolida os principais ativos analíticos da ASGRA em um único repositório,
promovendo padronização, escalabilidade, governança e reutilização de código.

Este repositório suporta:

- Processos automatizados de dados
- Projetos analíticos orientados ao negócio
- Modelos e análises reprodutíveis
- Governança e rastreabilidade técnica

---

## Visão Técnica

A arquitetura do projeto é baseada no **Cookiecutter Data Science (CCDS)** e organizada de forma
modular, separando claramente:

- Plataforma de dados (ETL/ELT)
- Orquestração de pipelines
- Bibliotecas reutilizáveis
- Projetos analíticos independentes

O repositório adota boas práticas de versionamento, padronização de código e isolamento de responsabilidades,
facilitando manutenção, evolução e colaboração entre equipes.

---

## Governança, Risco e Auditoria

Este repositório foi estruturado para:

- Garantir rastreabilidade de dados, código e modelos
- Facilitar auditorias técnicas e operacionais
- Assegurar reprodutibilidade de análises
- Promover segregação clara entre dados, lógica de negócio e execução

---

## Arquitetura do Repositório

```text
├── LICENSE            <- Licença open-source do projeto
├── Makefile           <- Comandos utilitários (ex.: make data, make train)
├── README.md          <- Documentação principal do repositório
├── data
│   ├── external       <- Dados de terceiros
│   ├── interim        <- Dados intermediários transformados
│   ├── processed      <- Dados finais e canônicos
│   └── raw            <- Dados brutos e imutáveis
│
├── data-platform      <- Camada central de dados (ETL/ELT)
│                          Fonte única da verdade para ingestão,
│                          transformação, validação e disponibilização
│
├── docs               <- Documentação técnica detalhada (mkdocs)
│
├── models             <- Modelos treinados e artefatos de predição
│
├── notebooks          <- Notebooks exploratórios e analíticos
│                          Padronizados por numeração e autor
│
├── orchestration      <- Orquestração e agendamento de workflows
│                          Execução de pipelines, cargas e validações
│
├── packages           <- Bibliotecas Python reutilizáveis
│                          Código compartilhado entre projetos
│
├── projects           <- Projetos analíticos por domínio de negócio
│                          Isolados, padronizados e independentes
│
├── pyproject.toml     <- Configuração do projeto e dependências
├── references         <- Materiais de apoio, dicionários e manuais
├── reports            <- Relatórios gerados (HTML, PDF, LaTeX)
│   └── figures        <- Gráficos e visualizações
├── requirements.txt   <- Dependências do ambiente
├── setup.cfg          <- Configurações de linting (flake8)
│
└── asgra_ecosystem    <- Código-fonte principal do projeto
    ├── __init__.py
    ├── config.py      <- Configurações globais
    ├── dataset.py     <- Ingestão e geração de dados
    ├── features.py    <- Engenharia de atributos
    ├── modeling
    │   ├── train.py   <- Treinamento de modelos
    │   └── predict.py <- Inferência e predições
    └── plots.py       <- Visualizações e gráficos
```
