# Energia Dashboard — Análise de Consumo de Energia

Projeto de análise de padrões de consumo de energia elétrica com Python, combinando scripts de coleta, limpeza, EDA e modelagem para Berlim e Nova York com um dashboard interativo em Streamlit.

> Os dados utilizados são simulados/sintéticos, gerados para fins de estudo e demonstração das técnicas de análise.

## Problema

Entender como o consumo de energia varia entre cidades e ao longo do tempo — e como ele se relaciona com a temperatura — exige consolidar, limpar e explorar os dados de forma reproduzível, comunicando os padrões em visualizações claras.

## Solução

O repositório organiza o trabalho em duas frentes complementares:

1. **Scripts de análise** (`scripts/`): download/simulação dos dados, limpeza e transformação por cidade, análise exploratória comparativa, modelos de regressão e consultas SQL (`sql_queries.sql`).
2. **Módulos reutilizáveis** (`src/`): geração de dados sintéticos, funções de análise e detecção de anomalias.
3. **Dashboard** (`app.py`): aplicação Streamlit com filtros por cidade e período, KPIs de consumo, gráficos Plotly e download dos dados filtrados em CSV.

## Tecnologias

- Python, Pandas e NumPy
- Streamlit e Plotly (dashboard e gráficos interativos)
- SQL (consultas em `scripts/sql_queries.sql`)
- Scripts shell (`run.sh`) para execução do fluxo de análise

## Estrutura do repositório

```text
energia-dashboard/
├── app.py              # dashboard Streamlit
├── data/processed/     # dados processados
├── scripts/            # download, limpeza, EDA, modelos e SQL
├── src/                # geração de dados, análise e anomalias
├── requirements.txt
└── run.sh
```

## Como executar

```bash
git clone https://github.com/Sharkduh/energia-dashboard.git
cd energia-dashboard
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Os scripts em `scripts/` podem ser executados individualmente na ordem numérica dos arquivos, e o `run.sh` reúne o fluxo de análise em ambiente Linux.

## Aprendizados

- Limpeza e padronização de dados de consumo e temperatura para cidades com perfis distintos.
- Análise exploratória de sazonalidade e da relação entre consumo e temperatura.
- Detecção de anomalias e construção de KPIs para leitura rápida dos padrões.
- Comunicação dos resultados em dashboard interativo com Streamlit e Plotly.

## Autor

Eduardo dos Santos Miranda — [LinkedIn](https://www.linkedin.com/in/eduardodossantosmiranda/) · [GitHub](https://github.com/Sharkduh)
