<h1 align="center">Cleberson Flores</h1>

<p align="center">
  <strong>Engenheiro de Plataformas de Dados e IA</strong><br>
  Blumenau, SC — Brasil
</p>

<p align="center">
  <a href="https://clebersonflores.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-0B5FFF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfólio"></a>
  <a href="https://linkedin.com/in/clebersonflores"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:clebersonflores@hotmail.com"><img src="https://img.shields.io/badge/E--mail-2D3748?style=for-the-badge&logo=maildotru&logoColor=white" alt="E-mail"></a>
</p>

---

Construo a plataforma inteira: a consulta que lê a origem, o pipeline que a sustenta e a aplicação que entrega o resultado.

Começo pelo que quase ninguém olha — o plano que o otimizador escolheu, o índice que ele ignorou, a coluna que mente — e termino na aplicação que alguém abre para decidir. Hoje atuo em **desenvolvimento**: automações, agentes de IA e plataformas web que substituem relatórios e painéis por produto.

Quando resolvo um problema desses, o trabalho só termina quando vira **documentação técnica**: o padrão escrito que impede o time inteiro de refazer o mesmo diagnóstico.

Antes dos dados, passei 5 anos à frente de um negócio próprio nos Estados Unidos. Aprendi a ler margem, custo e conversão antes de aprender a modelá-los em DAX — e isso mudou o tipo de pergunta que faço quando alguém me entrega um dataset.

**Agora:** Bacharelado em Ciência da Computação (FAM) · fora da faculdade, aprofundando engenharia de agentes de LLM — Google ADK, avaliação estilo SWE-bench, modelos abertos e servidores MCP.

---

## Em que trabalho

| | |
|---|---|
| **Plataformas & Backend** | Node.js · Fastify · FastAPI · HTML/CSS/JS sem build · Playwright · agendamento e jobs · geração de PDF |
| **Performance de dados** | `EXPLAIN` e plano de execução · índices compostos · hints de junção · materialização e CTE · collation · migração entre motores |
| **Engenharia de Dados** | Arquitetura Medallion · ETL/ELT em blocos · Parquet/Arrow · pipelines idempotentes · integração de APIs REST |
| **IA & LLMs** | Agentes autônomos · RAG e fine-tuning · Claude / OpenAI / Gemini / Ollama · servidores MCP próprios no fluxo de dev |
| **BI & Modelagem** | Power BI (DAX, Power Query M) · star schema Kimball · modelos híbridos live + histórico · RLS |
| **Linguagens** | Python (pandas, pyarrow, FastAPI, NumPy, Plotly) · SQL (MySQL, PostgreSQL, SQL Server) · Java (Spring Boot) |
| **Cloud** | AWS (EC2, Lambda, S3, RDS/Aurora, DynamoDB, VPC, IAM, CloudWatch) · Oracle Cloud (Linux 24/7) · Docker |
| **Automação** | WhatsApp Business API · RPA · Power Automate |

---

## Projetos em destaque

Estudos de caso completos — problema, arquitetura, decisões técnicas e resultado — estão no **[portfólio](https://clebersonflores.github.io/portfolio/)**.

**Migração entre motores de banco e reescrita de consultas** — MySQL 8 · MariaDB · SQL · EXPLAIN
Migração de bases de produção entre motores de arquiteturas diferentes. Diagnostiquei cinco causas distintas de falha e lentidão — variável de sessão exclusiva de um dos motores, subconsulta agrupando tabela de dezenas de milhões de linhas, plano partindo do índice de menor seletividade, CTE com função de janela sem recorte e mistura de collation em concatenação. A consulta mais pesada caiu de quase três minutos para menos de quatro segundos; quinze modelos reescritos e o padrão de escrita documentado para o time.

**Substituição de relatórios de BI por aplicação web** — Node.js · Fastify · SQL · Playwright
Troquei uma rotina de relatórios que dependia de arquivos de BI quase idênticos e edição manual a cada ciclo por uma aplicação que lê o banco em transação somente leitura, congela o fechamento em JSON, gera o PDF e envia sozinha. Antes da virada, quase duas mil comparações indicador por indicador contra o processo anterior, com cada divergência documentada e explicada.

**Agente autônomo de negociação em WhatsApp** — WhatsApp Business API · Python · Agentes LLM
Automatiza a jornada de negociação ponta a ponta: consulta o sistema de origem, simula proposta e emite o documento de pagamento sem intervenção humana. O modelo nunca inventa valor — só chama a função que consulta a regra. Aprovado para produção.

**Qualidade do parque de rotas de telefonia** — Power BI · DAX · SQL Server · PBIP/TMDL
15,8 milhões de chamadas modeladas para responder se uma rota vai bem ou mal, num domínio sem nenhuma documentação. O ranking de fornecedor pela média do parque se inverte quando a comparação é feita dentro do mesmo lote de mailing — 175 lotes pareados separaram 5x de diferença de entrega entre operadoras que a média mostrava como equivalentes.

**API de monitoramento de tribunais** — FastAPI · curl-cffi · Oracle Cloud
Monitora a disponibilidade de 27 tribunais em tempo real, com impersonação de TLS para contornar bloqueios de WAF e captura automática de certidões de indisponibilidade.

**Modelo híbrido para base de alto volume** — Power BI · Python · Parquet · SQL
Consultas inviáveis em tabelas de dezenas de milhões de linhas viraram leitura de segundos: pipeline pandas/pyarrow gerando Parquet com compressão zstd, star schema híbrido (banco ao vivo + histórico em Parquet) e 96+ medidas DAX.

---

## Competições

**Google — The Gemma 4 Developer Agent** (Kaggle, dez/2026) — 🥈 **medalha de prata, 70º de 7.139 times**

[Certificado verificável no Kaggle](https://www.kaggle.com/certification/competitions/clebersonflores/gemma-4-developer-agent)

Agente autônomo que corrige issues reais de repositórios Python, no estilo SWE-bench, usando apenas o `gemma-4-31b-it` quantizado. Submissão declarativa em **Google ADK** — agente, prompt, ferramentas e orçamento — avaliada pela porcentagem de tarefas cujos testes escondidos passam, em ~120 repositórios privados, dentro de 12 horas no total. Sem GPU própria e com uma submissão por dia.

O que decidiu o resultado foi engenharia, não prompt:

- **agente único como linha de base medida**, antes de partir para arquitetura multiagente;
- **LoRA descartado** — no vLLM da avaliação o adaptador carrega, mas vem zerado;
- **busca por embedding fora do conjunto de ferramentas**, por devolver vizinhança ruim;
- **orçamento calibrado** em 4 min e 40 chamadas de ferramenta por tarefa, para as ~120 caberem nas 12 h — estourar o limite não é nota baixa, é submissão inválida;
- **avaliação local sobre amostra fixa com semente**, restrita às **71 de 129** tarefas públicas que o ambiente consegue de fato avaliar (verificadas aplicando a correção oficial e rodando os testes). Medir o agente numa tarefa que nem a correção oficial resolve mede o ambiente, não o agente.

`Google ADK` · `Gemma 4` · `SWE-bench` · `vLLM` · `Quantização` · `Avaliação de agentes`

---

## Certificações

`AWS Cloud Practitioner Essentials` · `Building Customized LLMs with OpenAI (Columbia)` · `AI/BI for Data Analysts (Databricks)` · `Google Data Analytics` · `Google AI Professional` · `CS50x (Harvard)` · `GitHub Foundations` · `Power BI para Gestão (ENAP)`

---

<details>
<summary><strong>🇺🇸 English version</strong></summary>

<br>

**Data & AI Platform Engineer** — Blumenau, Brazil

I build the whole platform: the query that reads the source, the pipeline that holds it up and the application that delivers the result.

I start where almost nobody looks — the plan the optimizer chose, the index it ignored, the column that lies — and finish at the application someone opens to make a decision. Today I work in **development**: automations, AI agents and web platforms that replace reports and dashboards with product.

When I solve a problem like that, the work is only finished once it becomes **technical documentation**: the written standard that stops the whole team from redoing the same diagnosis.

Before data, I spent 5 years running my own business in the United States. I learned to read margin, cost and conversion before I learned to model them in DAX — and that changed the kind of question I ask when someone hands me a dataset.

**Currently:** BSc in Computer Science (FAM) · outside university, going deeper into LLM agent engineering — Google ADK, SWE-bench-style evaluation, open models and MCP servers.

### What I work with

| | |
|---|---|
| **Platforms & Backend** | Node.js · Fastify · FastAPI · build-less HTML/CSS/JS · Playwright · scheduling & jobs · PDF generation |
| **Data performance** | `EXPLAIN` and execution plans · composite indexes · join hints · materialization & CTEs · collation · cross-engine migration |
| **Data Engineering** | Medallion architecture · chunked ETL/ELT · Parquet/Arrow · idempotent pipelines · REST API integration |
| **AI & LLMs** | Autonomous agents · RAG and fine-tuning · Claude / OpenAI / Gemini / Ollama · custom MCP servers in the dev workflow |
| **BI & Modeling** | Power BI (DAX, Power Query M) · Kimball star schema · hybrid live + historical models · RLS |
| **Languages** | Python (pandas, pyarrow, FastAPI, NumPy, Plotly) · SQL (MySQL, PostgreSQL, SQL Server) · Java (Spring Boot) |
| **Cloud** | AWS (EC2, Lambda, S3, RDS/Aurora, DynamoDB, VPC, IAM, CloudWatch) · Oracle Cloud (Linux 24/7) · Docker |
| **Automation** | WhatsApp Business API · RPA · Power Automate |

### Competitions

**Google — The Gemma 4 Developer Agent** (Kaggle, Dec 2026) — 🥈 **silver medal, 70th of 7,139 teams**

[Verifiable certificate on Kaggle](https://www.kaggle.com/certification/competitions/clebersonflores/gemma-4-developer-agent)

An autonomous agent that fixes real issues in Python repositories, SWE-bench style, using only the quantized `gemma-4-31b-it`. Declarative submission in **Google ADK** — agent, prompt, tools and budget — scored on the share of tasks whose hidden tests pass, across ~120 private repositories, inside a 12-hour total budget. No GPU of my own, one submission per day.

What decided the outcome was engineering, not prompting:

- **a single agent as a measured baseline**, before moving to multi-agent architecture;
- **LoRA dropped** — in the evaluation vLLM the adapter loads but comes back zeroed;
- **embedding search left out of the toolset**, for returning poor neighbourhoods;
- **budget calibrated** at 4 min and 40 tool calls per task, so all ~120 fit inside the 12 h — blowing the limit is not a low score, it is an invalid submission;
- **local evaluation on a fixed seeded sample**, restricted to the **71 of 129** public tasks the environment can actually evaluate (verified by applying the official patch and running the tests). Measuring an agent on a task where even the official patch fails measures the environment, not the agent.

### Featured projects

Full case studies — problem, architecture, technical decisions and outcome — live in the **[portfolio](https://clebersonflores.github.io/portfolio/)**.

**Cross-engine database migration and query rewrite** — MySQL 8 · MariaDB · SQL · EXPLAIN
Production databases migrated across engines with different architectures. I diagnosed five distinct causes of failure and slowness — an engine-specific session variable, a subquery grouping a table with tens of millions of rows, a plan starting from the least selective index, an unbounded window-function CTE and mixed collation in concatenation. The heaviest query dropped from almost three minutes to under four seconds; fifteen models rewritten and the writing standard documented for the team.

**Replacing BI reports with a web application** — Node.js · Fastify · SQL · Playwright
I replaced a reporting routine that relied on near-identical BI files and manual editing every cycle with an application that reads the database in a read-only transaction, freezes the closing as JSON, generates the PDF and sends it on its own. Before the switch, almost two thousand indicator-by-indicator comparisons against the previous process, each divergence documented and explained.

**Autonomous negotiation agent on WhatsApp** — WhatsApp Business API · Python · LLM agents
End-to-end automation of the negotiation journey: source-system lookup, settlement simulation and payment-document issuance with no human in the loop. The model never invents a figure — it only calls the function that queries the rule. Approved for production.

**Telephony route quality** — Power BI · DAX · SQL Server · PBIP/TMDL
15.8 million calls modeled to answer whether a route performs well or badly, in a domain with no documentation at all. Carrier rankings based on the fleet average invert once the comparison is made within the same mailing batch — 175 paired batches separated a 5x delivery gap between carriers the average showed as equivalent.

**Court status monitor API** — FastAPI · curl-cffi · Oracle Cloud
Real-time availability monitoring for 27 courts, using TLS impersonation to bypass WAF blocks and automatically capturing unavailability certificates.

**Hybrid model for a high-volume database** — Power BI · Python · Parquet · SQL
Queries that were unfeasible on tables with tens of millions of rows now read in seconds: a pandas/pyarrow pipeline writing zstd-compressed Parquet, a hybrid star schema (live database + Parquet history) and 96+ DAX measures.

</details>

---

<p align="center">
  <sub>Aberto a conversas sobre engenharia de dados, plataformas e IA aplicada a produto.</sub>
</p>
