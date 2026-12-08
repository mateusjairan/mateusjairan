<table>
  <tr>
    <td width="320" valign="top">
      <img src="https://64.media.tumblr.com/fd2c2189d53fab92d17a29ce93aade75/acf33f34b877bdb7-11/s540x810/407e6cbdd9adc4251f547a7582840d5f046140cc.png" width="300" alt="Mateus Jairan">
    </td>
    <td valign="top">

<h1>Mateus Jairan Rodrigues</h1>

<strong>Engenharia e Análise de Dados</strong><br>
Fortaleza, Ceará — Brasil

<p>Construo o caminho do dado: do ERP ao Parquet, do Parquet à decisão. Pipelines idempotentes, datalake particionado, API que responde em milissegundos e dashboard que ninguém precisa pedir para abrir.</p>

<a href="https://linkedin.com/in/mateusjairan"><img src="https://img.shields.io/badge/LinkedIn-mateusjairan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://mateusjairan.github.io/portifolio-jairan"><img src="https://img.shields.io/badge/Portf%C3%B3lio-site-111111?style=flat-square&logo=githubpages&logoColor=white" alt="Portfólio"></a>
<a href="mailto:mateusjairan@outlook.com"><img src="https://img.shields.io/badge/Email-mateusjairan@outlook.com-D14836?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>

    </td>
  </tr>
</table>

---

### O que eu construo

Sistemas de dados em produção na SB Farma — rede farmacêutica, milhões de registros de venda, decisão de preço acontecendo toda manhã.

#### Pricing Analytics — vendas, projeção e comparador de preços
<code>Python · FastAPI · DuckDB · Parquet · PostgreSQL · APScheduler · Docker · XGBoost</code>

- **Ingestão incremental ERP → datalake Parquet** particionado por dia e loja a cada 5 min: watermark, deduplicação, escrita atômica e lockfile. Ciclo idempotente, sem execução concorrente.
- **Reconciliação diária Parquet ↔ ERP** por contagem, valor e conjunto de IDs. Partição divergente vai para quarentena e é reprocessada automaticamente — o lake não acumula erro silencioso.
- **Serving via DuckDB**: agregações atualizadas incrementalmente, rotas de venda em **10–30 ms** com cache quente. O BI consome só a API; nunca toca o ERP.
- **Projeção de venda líquida**: Holt-Winters (sazonalidade 7d, tendência amortecida, fatores de calendário) em blend 50/50 com XGBoost, intervalo de 95% por conformal prediction. Backtest walk-forward de **452 dias** levou o MAPE de 9,13% para **7,96%**.
- **Resiliência**: cache TTL com invalidação explícita e snapshot de fallback — a UI nunca abre em branco, nem com o banco fora.

#### PriceIntel — plataforma de inteligência de mercado
<code>FastAPI · React 18 · TypeScript · Electron · PostgreSQL · Docker · Apache ECharts</code>

- **Backend em Clean Architecture 3-Layer** (API → Domain → Infrastructure), com Repository + Service Layer, injeção de dependências, JWT multi-tenant com bcrypt, Pydantic v2 e migrations Alembic.
- **Comparador por EAN exato** de três redes, **+5.000 produtos**, com economia potencial e ranking por categoria. Paginação server-side e cache para não estourar o dataset no browser.
- **App desktop (Electron + Python embutido)**: FastAPI em localhost, IPC via `contextBridge`, 11 scrapers assíncronos, rate limiter por farmácia e cache SQLite com TTL.
- Front em TypeScript strict: TanStack Query para server state, Zustand para client state, Zod + React Hook Form na validação.

#### iFood Analytics — pipeline incremental com serving em milissegundos
<code>FastAPI · APScheduler · DuckDB · Parquet · Streamlit · OpenTelemetry</code>

- Ingestão idempotente do ERP para Parquet particionado em Hive, com watermark, lockfile por PID e **reconciliação do dia inteiro** contra a fonte.
- API servindo o Parquet via DuckDB (sem tocar o ERP) com endpoints de KPI, séries diária/semanal/mensal e ranking de produtos.
- Agendador no `lifespan` da API: cron `*/5`, `max_instances=1`, janela de horário — sem sobreposição de execução.
- Escrita atômica e observabilidade com OpenTelemetry (traces FastAPI/HTTP).

#### Coletor de dados iFood — extração resiliente
<code>Python · Camoufox · Playwright · curl_cffi</code>

- Três motores de extração com paginação por cursor e **checkpoint incremental**: retoma sem refazer busca concluída.
- Rotação de identidade (perfil + fingerprint), rotação de IP, reset de rede via ADB e backoff progressivo contra 403/429.
- **Classificação de resposta**: desafio, bloqueio ou vazio real — para não confundir bloqueio silencioso com produto inexistente.
- Métricas por requisição em JSONL: taxa de sucesso, bloqueios por mil, desafios, 429.

#### Pipeline de cupons fiscais — ETL analítico
<code>pandas · PostgreSQL · Parquet · FP-Growth · FastAPI</code>

- Extração em batches de 50k linhas com queries parametrizadas, normalização e deduplicação em pandas, export para CSV/Parquet/Excel multi-aba.
- Regras de associação (FP-Growth) para cross-selling, com API FastAPI servindo recomendação de produtos a sistemas internos.

#### SQL Builder Pro — geração visual de queries
<code>Electron · JavaScript · Node.js · Graph Engine</code>

- Motor de grafo que calcula o **caminho mais curto entre tabelas** e gera os `JOINs` automaticamente a partir do dicionário de dados.
- Electron com context isolation, `contextBridge` e IPC seguro; arquitetura modular em ES Modules com state management Pub/Sub.

### Como eu resolvo

| O problema | A solução que eu aplico |
| --- | --- |
| Fonte e lake divergindo em silêncio | Reconciliação por contagem, valor e IDs + quarentena de partição |
| Carga duplicada ou concorrente | Watermark, lockfile e escrita atômica |
| API lenta sobre dado bruto | Agregação incremental + DuckDB + cache TTL |
| Dashboard quebrado quando a fonte cai | Snapshot de fallback e modo degradado |
| Modelo que ninguém confia | Backtest walk-forward, IC calibrado e relatório de assertividade |
| Scraper morto no 403 | Rotação de fingerprint/IP, backoff e classificação de bloqueio |

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PyArrow](https://img.shields.io/badge/PyArrow-4B8BBE?style=flat-square&logo=apachearrow&logoColor=white)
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
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Formação

- **Tecnólogo em Análise e Desenvolvimento de Sistemas** — Faculdade CDL (2024–2026, concluído)
- **Desenvolvedor Full Stack** — Digital College Brasil (200h)
- **Machine Learning & Ciência de Dados** — certificação
- Português nativo · Inglês técnico (documentação e dados)

---

<sub>Aberto a oportunidades de <strong>Engenharia de Dados</strong> e <strong>Análise de Dados</strong> em Fortaleza/CE ou remoto.</sub>
