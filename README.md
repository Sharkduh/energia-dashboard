# Energia Dashboard — Consumo, Temperatura e KPIs

Projeto de portfólio em análise de dados que combina coleta, limpeza, armazenamento em SQLite, análise exploratória, regressão linear e dashboard interativo para comparar padrões mensais de consumo de energia e temperatura.

> **Origem dos dados:** no fluxo atual, São Paulo usa dados de consumo da ANEEL quando a coleta retorna registros; Berlim e Nova York usam consumo simulado. A temperatura é buscada na API Open-Meteo. A coluna `Fonte_Consumo` registra a origem utilizada em cada linha.

## Problema

Comparar consumo de energia entre cidades exige alinhar consumo, temperatura, população e período em uma base consistente. Também é importante deixar claro quais séries são reais e quais foram simuladas para demonstração.

## Solução

1. **Coleta:** `scripts/01_download_data.py` busca temperatura na Open-Meteo, tenta baixar o consumo de São Paulo da ANEEL, gera o consumo simulado das demais cidades e salva o JSON bruto.
2. **Limpeza e carga:** `scripts/02_clean_transform_all.py` lê o JSON e carrega a tabela `energia_cidades` em um banco SQLite.
3. **Análise:** `src/analytics.py` calcula KPIs, tendências, relação consumo × temperatura, anomalias, sazonalidade e decomposição de série temporal.
4. **Modelo:** `src/models.py` treina uma regressão linear simples para relacionar temperatura e consumo e calcula métricas de erro no próprio conjunto analisado.
5. **Dashboard:** `app.py` apresenta filtros, KPIs e gráficos interativos em Streamlit e Plotly.

Os scripts numerados em `scripts/` também incluem limpezas por cidade, EDA e modelos separados para Berlim e Nova York, além de consultas em `scripts/sql_queries.sql`.

## Tecnologias

- Python, Pandas e NumPy
- Requests e API Open-Meteo
- SQLite e SQL
- Streamlit e Plotly
- scikit-learn
- statsmodels

## Estrutura do repositório

```text
energia-dashboard/
├── app.py                    # dashboard Streamlit
├── data/
│   └── processed/            # banco SQLite gerado pelo pipeline
├── scripts/
│   ├── 01_download_data.py
│   ├── 02_clean_transform_all.py
│   ├── 02_clean_transform_berlim.py
│   ├── 02_clean_transform_ny.py
│   ├── 03_eda_berlim.py
│   ├── 03_eda_comparativa.py
│   ├── 03_eda_ny.py
│   ├── 04_model_berlim.py
│   ├── 04_model_ny.py
│   └── sql_queries.sql
├── src/
│   ├── analytics.py          # KPIs, gráficos e anomalias
│   ├── data_loader.py        # leitura do SQLite
│   └── models.py             # regressão linear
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
```

Em ambiente Linux, prepare os dados e inicie o dashboard:

```bash
./run.sh
streamlit run app.py
```

O `run.sh` remove saídas anteriores em `data/processed`, `data/raw` e `plots/` antes de coletar e carregar os dados novamente. A etapa de coleta depende de acesso à internet para Open-Meteo e ANEEL.

## Limites da análise

- Berlim e Nova York não devem ser interpretadas como séries reais de consumo.
- Se a coleta da ANEEL não retornar dados para um mês de São Paulo, o script pode usar valor simulado e registra a fonte na base.
- A regressão é um exercício exploratório de relação entre temperatura e consumo, não um modelo operacional de previsão.

## Aprendizados

- Integração de dados de API, arquivo público e séries simuladas com registro de fonte.
- Limpeza e carga de dados analíticos em SQLite.
- Construção de KPIs e visualizações de sazonalidade, tendência e anomalias.
- Aplicação de regressão linear e decomposição de série temporal em contexto exploratório.
- Comunicação de resultados e limitações em dashboard interativo.

## Autor

Eduardo dos Santos Miranda — [LinkedIn](https://www.linkedin.com/in/eduardodossantosmiranda/) · [GitHub](https://github.com/Sharkduh)
