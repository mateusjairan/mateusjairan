</head>
<body><div class="wrap"><h1>Mateus Jairan Rodrigues</h1>
<p><strong>Engenharia de Dados</strong> · Fortaleza, Ceará</p>
<p><a href="https://linkedin.com/in/mateusjairan">LinkedIn</a> · <a href="mailto:mateusjairan@outlook.com">E-mail</a> · <a href="https://mateusjairan.github.io/portifolio-jairan">Portfólio</a></p>
<p>Na SB Farma opero o pipeline que leva as vendas do ERP a um lake em Parquet e serve a base analítica da rede por API: 30,6 milhões de linhas de venda, 47,8 mil SKUs. Entrei como estagiário automatizando a consolidação diária de estoque; hoje respondo pela ingestão incremental, pela reconciliação contra a fonte e pelo serving usado pelo BI.</p>
<hr />
<h2>Em produção</h2>
<h3>SB Farma — vendas, projeção de venda e comparador de preços</h3>
<p><code>Python · FastAPI · DuckDB · Parquet · PostgreSQL · Prefect · Docker · XGBoost</code> · código proprietário</p>
<p>Plataforma que unifica vendas, projeção e comparador de preços em uma API FastAPI consumida pelo BI em Streamlit. O lake é particionado por dia e loja, ingerido do ERP a cada 5 minutos e reconciliado diariamente contra a origem.</p>
<ul>
<li><strong>Ingestão</strong> — incremental, com watermark, deduplicação, escrita atômica e lockfile. Um ciclo não sobrepõe o outro.</li>
<li><strong>Reconciliação</strong> — comparação por contagem, valor e conjunto de IDs; partição divergente vai para quarentena e é reprocessada automaticamente.</li>
<li><strong>Serving</strong> — agregações incrementais no DuckDB; rotas de venda em 10–30 ms com cache quente. O BI consome a API e não acessa o ERP.</li>
<li><strong>Projeção</strong> — venda líquida por Holt-Winters (sazonalidade de 7 dias, tendência amortecida, fatores de calendário) combinada 50/50 com XGBoost, intervalo de 95% por conformal prediction. Backtest walk-forward de 452 dias: MAPE de 9,13% para 7,96%.</li>
<li><strong>Disponibilidade</strong> — cache TTL com invalidação explícita e snapshot de fallback para quando o banco não responde.</li>
</ul>
<h3>Radar de Preço CE — comparador de preços de supermercado</h3>
<p><code>TypeScript · Cloudflare Workers · Hono · React (Vite) · Vitest · GitHub Actions</code> · <a href="https://menor-preco-atacados.mateusjairan.workers.dev">no ar</a> · <a href="https://github.com/mateusjairan/menor_preco_atacados">código</a></p>
<p>Sete redes do Ceará ordenadas por preço por litro, quilo ou unidade, com comparação pelo conteúdo total da embalagem.</p>
<ul>
<li>Quatro adapters de plataforma (VTEX, Instabuy, Mateus Mais, VipCommerce) coletam em paralelo, com falha isolada por fonte.</li>
<li>Multipacks normalizados (6×350 ml, leve 12 pague 11, 2×2 L) e casamento entre redes por EAN exato, com fallback fuzzy que não cruza tamanho.</li>
<li>Cache de 5 minutos com ETag/304, single-flight, rate limit de entrada por cliente e de saída de 2 req/s por rede, logs em JSON.</li>
<li>Testes offline em Vitest, smoke test do Worker, Biome, typecheck e deploy por GitHub Actions com Wrangler.</li>
</ul>
<h3>PriceIntel — comparador de preços por EAN</h3>
<p><code>FastAPI · React 18 · TypeScript · Electron · PostgreSQL · Docker · Apache ECharts</code></p>
<p>Comparação entre três redes por EAN exato, com mais de 5.000 produtos, cálculo de economia potencial e ranking por categoria.</p>
<ul>
<li>Backend em Clean Architecture, três camadas (API → Domain → Infrastructure), com Repository, Service e injeção de dependência; JWT multi-tenant com bcrypt, Pydantic v2 e migrations Alembic.</li>
<li>Paginação e cache no servidor.</li>
<li>Front em TypeScript strict: TanStack Query, Zustand, Zod e React Hook Form.</li>
<li>Desktop em Electron com Python embutido: FastAPI em localhost, IPC por <code>contextBridge</code>, 11 scrapers assíncronos com rate limiter por farmácia e cache SQLite com TTL.</li>
</ul>
<h2>Outros projetos</h2>
<ul>
<li><strong>iFood Analytics</strong> (<code>FastAPI · APScheduler · DuckDB · Parquet · OpenTelemetry</code>) — ingestão idempotente do ERP para Parquet em partições Hive, com watermark, lockfile por PID e reconciliação diária; API de KPI, séries e ranking lendo o Parquet pelo DuckDB; agendador no <code>lifespan</code> (<code>*/5</code>, <code>max_instances=1</code>) e traces OpenTelemetry.</li>
<li><strong>Coletor de dados iFood</strong> (<code>Python · Camoufox · Playwright · curl_cffi</code>) — três motores de extração com paginação por cursor e checkpoint incremental; rotação de perfil, fingerprint e IP, reset de rede via ADB e backoff progressivo contra 403/429. A resposta é classificada em desafio, bloqueio ou vazio real; cada requisição gera métricas em JSONL.</li>
<li><strong>Pipeline de cupons fiscais</strong> (<code>pandas · PostgreSQL · Parquet · FP-Growth · FastAPI</code>) — ETL em lotes de 50 mil linhas com query parametrizada, normalização e deduplicação, export para CSV, Parquet ou Excel multi-aba; regras de associação com FP-Growth e API de recomendação para sistemas internos.</li>
<li><strong>SQL Builder Pro</strong> (<code>Electron · JavaScript · Node.js</code>) — motor de grafo que calcula o caminho mais curto entre tabelas e monta os <code>JOINs</code> a partir do dicionário de dados; Electron com context isolation, <code>contextBridge</code> e IPC seguro, ES Modules e estado por Pub/Sub.</li>
</ul>
<h2>Stack</h2>
<table>
<thead>
<tr>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Dados</strong></td>
<td>Python · pandas · PyArrow · DuckDB · Parquet · SQL · PostgreSQL · SQLite · Alembic</td>
</tr>
<tr>
<td><strong>Orquestração e infra</strong></td>
<td>Prefect · Apache Airflow · APScheduler · Docker Compose · GitHub Actions · Linux</td>
</tr>
<tr>
<td><strong>APIs e visualização</strong></td>
<td>FastAPI · Pydantic · Streamlit · Plotly · Power BI</td>
</tr>
<tr>
<td><strong>Frontend e desktop</strong></td>
<td>React · TypeScript · Electron · Vite</td>
</tr>
<tr>
<td><strong>Coleta</strong></td>
<td>Playwright · Camoufox · curl_cffi</td>
</tr>
<tr>
<td><strong>Qualidade</strong></td>
<td>pytest · Vitest · Ruff · Biome · Git</td>
</tr>
</tbody>
</table>
<h2>Formação</h2>
<p>Tecnólogo em Análise e Desenvolvimento de Sistemas — Faculdade CDL (2024–2026). Desenvolvedor Full Stack (200h) — Digital College Brasil. Certificação em Machine Learning &amp; Ciência de Dados; Google Data Analytics em andamento. Inglês técnico para documentação, logs e especificações.</p>
<hr />
<p><sub>mateusjairan@outlook.com · aberto a posições em engenharia e análise de dados, em Fortaleza/CE ou remoto.</sub></p></div></body></html>
