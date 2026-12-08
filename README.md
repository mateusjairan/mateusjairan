<table>
  <tr>
    <td width="210" valign="top">
      <img src="https://64.media.tumblr.com/fd2c2189d53fab92d17a29ce93aade75/acf33f34b877bdb7-11/s540x810/407e6cbdd9adc4251f547a7582840d5f046140cc.png" width="190" alt="Mateus Jairan">
    </td>
    <td valign="top">

<h1>Mateus Jairan Rodrigues</h1>

<strong>Analista de Dados · Pricing &amp; Business Intelligence</strong><br>
Fortaleza, Ceará — Brasil

<p>Dados de ERP, cupom fiscal e mercado viram decisão: previsão de venda, elasticidade de preço, comparador de concorrência e dashboard que a gestão abre de manhã.</p>

<a href="https://linkedin.com/in/mateusjairan"><img src="https://img.shields.io/badge/LinkedIn-mateusjairan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://mateusjairan.github.io/portifolio-jairan"><img src="https://img.shields.io/badge/Portf%C3%B3lio-site-111111?style=flat-square&logo=githubpages&logoColor=white" alt="Portfólio"></a>
<a href="mailto:mateusjairan@outlook.com"><img src="https://img.shields.io/badge/Email-mateusjairan@outlook.com-D14836?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>

    </td>
  </tr>
</table>

---

### Em produção — SB Farma

Assistente de Pricing na rede, responsável pelas ferramentas internas de dados e BI que a gestão usa para decidir preço, sortimento e meta.

- **Previsão de venda líquida diária da rede** — Holt-Winters com sazonalidade semanal, tendência amortecida e fatores de calendário (feriado, pós-feriado, início e fim de mês). Backtest walk-forward de **452 dias** levou o MAPE de 9,13% para **7,96%**, com intervalo de 95% por sigma out-of-sample.
- **Dashboard executivo de 7 páginas e API FastAPI** rodando em produção: previsão do dia, projeção até o dia 31, assertividade previsto × realizado e acompanhamento da meta mensal, com cache TTL e snapshot de fallback.
- **Ingestão incremental ERP → datalake Parquet** particionado por dia e loja a cada 5 minutos — watermark, deduplicação, lockfile e reconciliação diária contra o ERP, com quarentena de partições divergentes. Consulta via DuckDB em **10–30 ms**.
- **Elasticidade preço–demanda por código de barras** e **cross-selling com FP-Growth** para simular o impacto de um ajuste no volume e orientar gôndola e campanha.
- **Orquestração em Prefect** sobre Docker Compose, com retries e alertas de falha — incluindo a migração de Airflow para Prefect em busca de menor overhead.

### Projetos

| Projeto | O que resolve | Stack |
| --- | --- | --- |
| **Pricing Analytics** — plataforma unificada | Vendas, projeção e comparador de preços numa API só. Projeção v2 com blend Holt-Winters + XGBoost e intervalo de confiança por conformal prediction. | `FastAPI` `DuckDB` `Parquet` `Streamlit` `PostgreSQL` |
| **PriceIntel** — inteligência de mercado | Comparador Drogasil × Pague Menos × SB Farma por EAN: **+5.000 produtos**, economia potencial por item e ranking por categoria. | `FastAPI` `React` `TypeScript` `ECharts` `Docker` |
| **iFood Analytics** | Vendas do iFood por loja com atualização a cada 5 minutos, API servindo Parquet via DuckDB e dashboard com auto-refresh. | `FastAPI` `APScheduler` `Streamlit` `OpenTelemetry` |
| **Coletor de dados iFood** | Extração resiliente com rotação de fingerprint e IP, checkpoint incremental e classificação de bloqueio × vazio real. | `Camoufox` `Playwright` `curl_cffi` |
| **Pipeline de cupons fiscais** | Mais de 20 relatórios automatizados: categorização de produtos, cross-selling, elasticidade e pré-vencidos. | `pandas` `SQL` `Excel` `Streamlit` |

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Formação

- **Tecnólogo em Análise e Desenvolvimento de Sistemas** — Faculdade CDL (2024–2026, concluído)
- **Desenvolvedor Full Stack** — Digital College Brasil (200h)
- **Machine Learning & Ciência de Dados** — certificação
- Português nativo · Inglês técnico (documentação e dados)

---

<sub>Aberto a oportunidades de <strong>Analista de Dados</strong> e <strong>Engenharia de Dados</strong> em Fortaleza/CE ou remoto.</sub>
