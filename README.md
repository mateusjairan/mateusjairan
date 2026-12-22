<table>
  <tr>
    <td width="320" valign="top">
      <img src="https://64.media.tumblr.com/fd2c2189d53fab92d17a29ce93aade75/acf33f34b877bdb7-11/s540x810/407e6cbdd9adc4251f547a7582840d5f046140cc.png" width="300" alt="Mateus Jairan">
    </td>
    <td valign="top">

<h1>Mateus Jairan Rodrigues</h1>

<strong>Engenharia e Análise de Dados</strong><br>
Fortaleza, Ceará — Brasil

<p>Pego os dados de venda do ERP, guardo em Parquet particionado, sirvo por API e deixo o dashboard de pé. A parte chata é manter isso idempotente amanhã de manhã.</p>

<a href="https://linkedin.com/in/mateusjairan"><img src="https://img.shields.io/badge/LinkedIn-mateusjairan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://mateusjairan.github.io/portifolio-jairan"><img src="https://img.shields.io/badge/Portf%C3%B3lio-site-111111?style=flat-square&logo=githubpages&logoColor=white" alt="Portfólio"></a>
<a href="mailto:mateusjairan@outlook.com"><img src="https://img.shields.io/badge/Email-mateusjairan@outlook.com-D14836?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>

</td>
  </tr>
</table>

---

### O que eu construo

Sistemas de dados em produção na SB Farma: rede farmacêutica, milhões de registros de venda e a decisão de preço de toda manhã.

#### Pricing Analytics
<sub>Python · FastAPI · DuckDB · Parquet · PostgreSQL · APScheduler · Docker · XGBoost</sub>

Cuida de vendas, projeção e comparador de preços. É o que está no ar hoje. Ingestão incremental do ERP para Parquet particionado por dia e loja a cada 5 minutos, com watermark, deduplicação, escrita atômica e lockfile (se um ciclo atrasa, o próximo espera). Todo dia o lake é reconciliado contra o ERP por contagem, valor e conjunto de IDs; partição divergente vai para quarentena e é reprocessada sozinha. O BI não toca no ERP: lê só a API, com agregação incremental no DuckDB e rotas de venda em 10–30 ms no cache quente.

A projeção de venda líquida combina Holt-Winters (sazonalidade de 7 dias, tendência amortecida, fatores de calendário) com XGBoost, 50/50, e intervalo de 95% por conformal prediction. Um backtest walk-forward de 452 dias levou o MAPE de 9,13% para 7,96%. Cache com TTL e invalidação explícita, mais snapshot de fallback: a UI não abre em branco nem se o banco cair.

#### PriceIntel
<sub>FastAPI · React 18 · TypeScript · Electron · PostgreSQL · Docker · Apache ECharts</sub>

Comparador de preço por EAN exato entre três redes, com mais de 5.000 produtos, economia potencial e ranking por categoria. O backend está em Clean Architecture de três camadas (API → Domain → Infrastructure), com Repository + Service, JWT multi-tenant com bcrypt, Pydantic v2 e Alembic. A paginação é no servidor e tem cache, para o dataset não estourar no browser. No front, TypeScript strict: TanStack Query para server state, Zustand para client state, Zod + React Hook Form na validação.

Também tem uma versão desktop em Electron com Python embutido: FastAPI em localhost, IPC via contextBridge, 11 scrapers assíncronos com rate limiter por farmácia e cache SQLite com TTL.

#### iFood Analytics
<sub>FastAPI · APScheduler · DuckDB · Parquet · Streamlit · OpenTelemetry</sub>

Ingestão idempotente do ERP para Parquet em partições Hive, com watermark, lockfile por PID e reconciliação do dia inteiro contra a fonte. A API lê o Parquet pelo DuckDB, sem passar pelo ERP, e expõe KPI, séries diária/semanal/mensal e ranking de produtos. O agendador fica no `lifespan` da aplicação: cron `*/5`, `max_instances=1` e janela de horário. Escrita atômica e traces com OpenTelemetry.

#### Coletor de dados iFood
<sub>Python · Camoufox · Playwright · curl_cffi</sub>

Três motores de extração, paginação por cursor e checkpoint incremental para retomar sem refazer a busca que já terminou. Rotação de identidade (perfil + fingerprint) e de IP, reset de rede via ADB e backoff progressivo contra 403/429. A resposta é classificada em desafio, bloqueio ou vazio real: bloqueio silencioso não vira produto inexistente. Métricas por requisição em JSONL (sucesso, bloqueios por mil, desafios, 429).

#### Pipeline de cupons fiscais
<sub>pandas · PostgreSQL · Parquet · FP-Growth · FastAPI</sub>

ETL em batches de 50 mil linhas, com query parametrizada, normalização e deduplicação em pandas, e export para CSV, Parquet ou Excel multi-aba. Uso FP-Growth para regras de associação e cross-selling; uma API FastAPI serve recomendação de produtos para sistemas internos.

#### SQL Builder Pro
<sub>Electron · JavaScript · Node.js</sub>

Motor de grafo que acha o caminho mais curto entre tabelas e monta os JOINs a partir do dicionário de dados. O app é Electron com context isolation, contextBridge e IPC seguro, ES Modules e estado por Pub/Sub.

### Como eu resolvo

| o que costuma quebrar | o que eu faço |
| --- | --- |
| lake e fonte divergindo em silêncio | reconciliação por contagem, valor e IDs; partição divergente vai para quarentena |
| carga duplicada ou rodando em paralelo | watermark, lockfile e escrita atômica |
| API lenta sobre dado bruto | agregação incremental, DuckDB e cache TTL |
| dashboard em branco quando a fonte cai | snapshot de fallback e modo degradado |
| modelo em que ninguém confia | backtest walk-forward, IC calibrado e relatório de assertividade |
| scraper tomando 403 | rotação de fingerprint/IP, backoff e classificação da resposta |

### Stack

**Dados**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![PyArrow](https://img.shields.io/badge/PyArrow-4B8BBE?style=flat-square&logo=apachearrow&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white)

**APIs e apps**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)

**Infra e visualização**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Formação

Tecnólogo em Análise e Desenvolvimento de Sistemas pela Faculdade CDL, concluído em 2026. Também tenho o curso de Desenvolvedor Full Stack da Digital College Brasil (200h), certificação em Machine Learning & Ciência de Dados e inglês técnico para leitura de documentação.

---

<sub>Aberto a oportunidades de <strong>Engenharia de Dados</strong> e <strong>Análise de Dados</strong> em Fortaleza/CE ou remoto.</sub>
