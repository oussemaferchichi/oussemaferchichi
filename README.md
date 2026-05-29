# Cloud Data & AI Engineer | Azure & Databricks Ecosystem

Production-focused software engineer specializing in building high-throughput data lakehouses, distributed processing pipelines, and production-grade agentic AI systems. Experienced in designing resilient cloud architectures, implementing strict DataOps/MLOps practices, and optimizing query and model latency.

---

### 💻 Core Competencies & Infrastructure Stack

```
 Cloud Platforms   ➔  Microsoft Azure (Synapse, Data Factory, Event Hubs, Key Vault)
 Data Lakehouses   ➔  Azure Databricks, Apache Spark, Delta Lake (Medallion Architecture)
 AI & Agentic Ops  ➔  LangGraph, LangChain, LlamaIndex, Qdrant Vector DB, Azure OpenAI
 DataOps / MLOps   ➔  dbt Core, Terraform (IaC), Docker & Docker Compose, GitHub Actions
 Analytics Core    ➔  Advanced SQL, Python (PySpark, pandas, scikit-learn), Power BI (DAX)
```

---

### 🏆 Credentials & Certifications

```
[DP-203]  Microsoft Certified: Azure Data Engineer Associate
[ADB-SP]  Databricks Certified: Associate Developer for Apache Spark
[AI-102]  Microsoft Certified: Azure AI Engineer Associate
[DP-900]  Microsoft Certified: Azure Data Fundamentals
```

---

### 🛠️ Production-Grade Systems & Portfolios

#### 🖥️ Enterprise RAG Engine & LLMOps Pipeline
*A robust, containerized document intelligence pipeline designed for low-latency semantic retrieval and automatic drift evaluation.*
```
                           [Ingestion Flow]
Document Input ➔ FastAPI Parser ➔ Qdrant DB ➔ Cohere Reranking ➔ Azure OpenAI ➔ Ragas Evaluation
```
* **Production Focus**: Implemented hybrid search (BM25 lexical + dense vectors) and reranking to reduce token context payload by 40% while maintaining 92% answer faithfulness.
* **Ops & Validation**: Integrated automated evaluation loops via `Ragas` to trigger alerts on response drift. Metrics exposed via Prometheus and visualized on Grafana.
* **Tooling**: FastAPI, Qdrant, LangChain, Ragas, Cohere, Docker, Prometheus, Python.
* **Code Repository**: [`[Enterprise-RAG-Engine]`](https://github.com/yourusername/enterprise-rag-engine)

#### ⚡ Real-Time Medallion Lakehouse Pipeline
*A high-throughput streaming architecture processing simulated transactional clickstreams from event streaming to analytical dashboards.*
```
                           [Medallion Flow]
Raw JSON Logs ➔ Azure Event Hubs ➔ Spark Structured Streaming ➔ Delta Lake (Bronze/Silver/Gold) ➔ dbt ➔ Power BI
```
* **Production Focus**: Constructed a self-healing streaming pipeline in Azure Databricks with schema enforcement and evolution rules. Configured Z-Ordering and partitioning on Delta tables, reducing downstream BI query execution times by 55%.
* **Ops & Validation**: Implemented continuous data-quality testing using `dbt test` within a GitHub Actions CI/CD pipeline, preventing corrupt records from entering the Gold schema.
* **Tooling**: Azure Databricks, Apache Spark, Delta Lake, Azure Event Hubs, dbt Core, Terraform, GitHub Actions.
* **Code Repository**: [`[Lakehouse-Streaming-Pipeline]`](https://github.com/yourusername/lakehouse-streaming-pipeline)

#### 🤖 Autonomous Collaborative Multi-Agent Platform
*A state-driven multi-agent execution framework coordinating parallel web research, SQL synthesis, and human-in-the-loop validation.*
```
                           [Orchestration Flow]
User Prompts ➔ LangGraph Supervisor ➔ Specialized Workers (SQL / Research) ➔ Human Approval Gate ➔ DB Action
```
* **Production Focus**: Engineered state-machine orchestration using `LangGraph` to manage long-running tasks. Built state persistence via Redis and enabled live token streaming to client frontends.
* **Ops & Validation**: Incorporated strict human-in-the-loop approval nodes to prevent unauthorized database executions, ensuring secure enterprise boundaries.
* **Tooling**: LangGraph, FastAPI, WebSockets, Redis, Streamlit, PostgreSQL.
* **Code Repository**: [`[Multi-Agent-Operations]`](https://github.com/yourusername/multi-agent-operations)

---

### 🌐 System Engineering Parameters
* **Quality Assurance**: 100% of pipeline codes run through unit testing pipelines (`pytest`) and database constraints validation (`dbt test`).
* **IaC & Deployment**: Zero manual infrastructure setups. Environment deployments are fully defined using Terraform and containerized via multi-stage Docker builds.
* **Language Validation**: English (C1 - Full Professional Proficiency) | French (B2 - Professional Working Proficiency) | Korean (Conversational Comprehension)

---

### 📫 Contact & Relocation Meta
* **Availability**: Open to European PFE internships (starting Feb/Mar 2027) and Graduate Roles.
* **Relocation**: Fully prepared for relocation (Netherlands 🇳🇱 / Belgium 🇧🇪 / France 🇫🇷). *Netherlands visa pathway requires no blocked account (handled via IND recognized sponsorship).*
* **LinkedIn**: [/in/ooussamafferchichi/](https://www.linkedin.com/in/ooussamafferchichi/) | **Email**: [oussemagd4@gmail.com](mailto:oussemagd4@gmail.com)
