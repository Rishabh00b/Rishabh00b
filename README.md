<div align="center">

<img src="./banner.svg" width="100%" alt="Rishabh Kumar Singh — Data Engineer"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=2E86C1&center=true&vCenter=true&width=800&lines=Data+Engineer+%7C+AWS+Certified;Apache+Airflow+Open+Source+Contributor;Batch+%26+Streaming+Data+Platforms;Kafka+%C2%B7+Spark+%C2%B7+Iceberg+%C2%B7+Snowflake;Building+Reliable+Data+Systems+at+Scale" alt="Typing SVG"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/Rishabh0b)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Rishabh_0b)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Rishabh00b@gmail.com)
![Profile Views](https://komarev.com/ghpvc/?username=Rishabh00b&color=2E86C1&style=for-the-badge&label=PROFILE+VIEWS)

[![AWS Certified](https://img.shields.io/badge/AWS-Certified%20Data%20Engineer-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/certification/certified-data-engineer-associate/)
[![Airflow Contributor](https://img.shields.io/badge/Apache%20Airflow-Open%20Source%20Contributor-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b)
![Open to Work](https://img.shields.io/badge/Open%20to-Internships-2EA043?style=flat-square)

</div>

---

## 👨‍💻 About Me

I'm **Rishabh Kumar Singh**, a data engineering student passionate about building reliable, scalable and observable data platforms.

My work focuses on real-time streaming systems, batch data pipelines, cloud data warehouses, lakehouse architectures and AI-powered analytics.

```yaml
name: Rishabh Kumar Singh
role: Data Engineer | Open Source Contributor
education: B.Tech CSE (AI), KIET Group of Institutions
graduation: 2028
location: Delhi, India

certifications:
  - AWS Certified Data Engineer – Associate
  - AWS Certified Cloud Practitioner

interests:
  - Distributed Data Systems
  - Real-Time Streaming & Change Data Capture
  - Data Warehousing & Lakehouse Architecture
  - Cloud Infrastructure & Data Orchestration
  - AI-Augmented Analytics

currently_exploring:
  - Distributed Systems Design
  - Streaming Performance Optimization
  - Advanced Data Platform Observability

available_for: Data Engineering / Analytics / Cloud Internships
```

---

## 🌐 Open Source — Apache Airflow

<div align="center">

[![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Contributor-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://github.com/apache/airflow)

[![Merged PRs](https://img.shields.io/github/issues-search?query=repo%3Aapache%2Fairflow%20is%3Apr%20is%3Amerged%20author%3ARishabh00b&label=Merged%20PRs&color=2EA043&style=for-the-badge&logo=github&logoColor=white&cacheSeconds=3600)](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b+is%3Amerged)
[![Open PRs](https://img.shields.io/github/issues-search?query=repo%3Aapache%2Fairflow%20is%3Apr%20is%3Aopen%20author%3ARishabh00b&label=Open%20PRs&color=017CEE&style=for-the-badge&logo=github&logoColor=white&cacheSeconds=3600)](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b+is%3Aopen)

</div>

I contribute to [Apache Airflow](https://github.com/apache/airflow), the open-source platform for developing, scheduling and monitoring workflows.

Contributing upstream allows me to work with an established engineering community, understand production-grade codebases, participate in code reviews and improve the orchestration tools I use in my own data platforms.

| Contribution | Explore |
|:--|:--|
| Merged pull requests | [View merged contributions](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b+is%3Amerged) |
| Active pull requests | [View open contributions](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b+is%3Aopen) |
| Contribution history | [View all pull requests](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b) |

---

## 🏆 Engineering Highlights

| Achievement | Details |
|:--|:--|
| 🌐 Open Source | Contributor to Apache Airflow |
| ☁️ Cloud Certifications | AWS Data Engineer – Associate & Cloud Practitioner |
| ⚡ Streaming Engineering | 18,000 synthetic payments reconciled in a sustained 180-second benchmark |
| 📦 Batch Data Engineering | 10M+ orders, 23M+ order items and 300K+ reviews |
| 🤖 Machine Learning | Historical fraud analysis on 6.36M synthetic transactions |
| 🥇 Leadership | 1st Prize at InnoTech Tech Fest — ZeroMile |
| 🧪 Industry Experience | Software QA Engineering intern at FabHotels |

---

## 🚀 Featured Projects

### 01 — Sentinel: Payment Intelligence & Streaming Lakehouse

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Rishabh00b/sentinel-data-platform)
[![Release](https://img.shields.io/badge/Release-v1.0.0-2EA043?style=flat-square)](https://github.com/Rishabh00b/sentinel-data-platform/releases/tag/v1.0.0)

**Real-Time Streaming · Change Data Capture · Lakehouse · Payment Intelligence**

A production-style data engineering platform that transforms synthetic payment transactions into near-real-time analytics using event-driven architecture, fault-tolerant streaming and a medallion lakehouse.

**Technology Stack**

`Python` `FastAPI` `PostgreSQL` `Debezium` `Apache Kafka` `Apache Spark` `Apache Iceberg` `ClickHouse` `Docker` `Streamlit`

#### System Architecture

```mermaid
flowchart LR
    A[Payment Generator] --> B[FastAPI]
    B --> C[(PostgreSQL)]
    C --> D[Debezium CDC]
    D --> E[Apache Kafka]
    E --> F[Spark Streaming]

    subgraph Lakehouse[Apache Iceberg Lakehouse]
        G[Bronze] --> H[Silver]
        H --> I[Gold]
    end

    F --> G
    F -->|Canonical Payments| J[(ClickHouse)]
    F -.->|Invalid Events| K[Dead Letter Topic]

    J --> L[Analytics API]
    L --> M[Streamlit]

    N[Historical PaySim] --> O[Offline Fraud ML]
    O -.-> M

    classDef source fill:#E3F2FD,stroke:#1976D2,color:#102A43;
    classDef streaming fill:#FFF3E0,stroke:#EF6C00,color:#5D4037;
    classDef storage fill:#E8F5E9,stroke:#2E7D32,color:#1B4332;
    classDef serving fill:#EDE7F6,stroke:#673AB7,color:#311B92;

    class A,B,C source;
    class D,E,F,K streaming;
    class G,H,I,J storage;
    class L,M,N,O serving;
```

#### Engineering Capabilities

| Component | Implementation |
|:--|:--|
| Data Ingestion | FastAPI, transactional PostgreSQL writes and UUID-based idempotency |
| CDC | Debezium captures PostgreSQL ledger changes and publishes them to Kafka |
| Stream Processing | Spark Structured Streaming with persistent checkpoints and microbatch processing |
| Lakehouse | Iceberg Bronze, Silver and Gold tables for raw evidence, canonical records and aggregates |
| Data Reliability | Deduplication, dead letter routing, replay recovery and exact monetary reconciliation |
| Analytics | ClickHouse analytical serving and six Streamlit dashboard views |
| Historical ML | Logistic Regression, Random Forest and XGBoost on 6.36M synthetic PaySim transactions |
| Observability | Operational metrics, Spark timings, Kafka lag sampling and optional Prometheus/Grafana |

#### Verified Performance

| Metric | Windows / WSL2 Benchmark |
|:--|--:|
| Payments reconciled | **18,000 / 18,000** |
| Sustained ingestion | **99.93 payments/sec** |
| Analytical visibility throughput | **96.04 payments/sec** |
| P95 API latency | 271.16 ms |
| P95 analytical visibility | 14.86 sec |
| Application tests | 15 passed |

These measurements describe a controlled synthetic workload, not a maximum-capacity or production benchmark.

[**Explore Sentinel →**](https://github.com/Rishabh00b/sentinel-data-platform)

---

### 02 — Zomato: End-to-End Data Engineering & AI Platform

[![Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Rishabh00b/zomato-end-to-end-data-engineering)

**Batch Processing · Cloud Data Warehouse · Medallion Architecture · Generative AI**

An end-to-end batch data platform that transforms raw food-delivery datasets into structured analytics and AI-powered applications.

**Technology Stack**

`Python` `AWS S3` `Snowflake` `dbt` `Apache Airflow` `Docker` `OpenAI` `Streamlit`

#### System Architecture

```mermaid
flowchart LR
    A[Raw CSV Datasets] --> B[(AWS S3)]
    B --> C[Snowflake RAW<br/>Bronze]
    C --> D[dbt Staging<br/>Silver]
    D --> E[dbt Marts<br/>Gold]

    E --> F[AI Enrichment]
    E --> G[RAG]
    E --> H[Text-to-SQL]

    F --> I[Streamlit]
    G --> I
    H --> I

    J[Apache Airflow] -.-> C
    J -.-> D
    J -.-> E
    J -.-> F

    classDef source fill:#E3F2FD,stroke:#1976D2,color:#102A43;
    classDef bronze fill:#FBE9E7,stroke:#A0522D,color:#5D4037;
    classDef silver fill:#ECEFF1,stroke:#78909C,color:#263238;
    classDef gold fill:#FFF8E1,stroke:#D4A017,color:#5D4037;
    classDef ai fill:#EDE7F6,stroke:#673AB7,color:#311B92;

    class A,B source;
    class C bronze;
    class D silver;
    class E gold;
    class F,G,H,I,J ai;
```

#### Engineering Capabilities

| Component | Implementation |
|:--|:--|
| Data Lake | Amazon S3 with seven source datasets |
| Data Warehouse | Snowflake with Bronze, Silver and Gold layers |
| Transformation | 15+ dbt models, incremental MERGE and SCD Type 2 snapshots |
| Data Quality | Automated dbt tests across transformation layers |
| Orchestration | Dockerized daily Apache Airflow DAG |
| AI Integration | LLM enrichment, RAG review chat and SELECT-only Text-to-SQL |
| Analytics | Interactive Streamlit business intelligence application |

#### Dataset Scale

| Dataset | Volume |
|:--|--:|
| Orders | **10M+** |
| Order items | **23M+** |
| Reviews | **300K+** |
| Raw dataset size | ~2.3 GB |

[**Explore Zomato Data Platform →**](https://github.com/Rishabh00b/zomato-end-to-end-data-engineering)

---

## 🛠️ Technical Arsenal

<div align="center">

### Data Engineering & Streaming

![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-1976D2?style=for-the-badge)
![Debezium](https://img.shields.io/badge/Debezium-DC382D?style=for-the-badge)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)

### Databases & Warehousing

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Cloud & Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![EC2](https://img.shields.io/badge/Amazon%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![AWS Glue](https://img.shields.io/badge/AWS%20Glue-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### Programming & Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

### AI, Machine Learning & Analytics

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-6E56CF?style=for-the-badge)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

### Monitoring & Developer Tools

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)

</div>

---

## 🏅 Certifications

| Certification | Issuer | Level |
|:--|:--|:--:|
| **AWS Certified Data Engineer – Associate (DEA-C01)** | Amazon Web Services | Associate |
| **AWS Certified Cloud Practitioner (CLF-C02)** | Amazon Web Services | Foundational |
| Data Analytics Job Simulation | Deloitte × Forage | Simulation |
| Machine Learning Foundations | AWS Academy | Foundational |
| AI for Everyone | DeepLearning.AI | Foundational |

---

## 🧩 Other Projects

| Project | Technologies | Description |
|:--|:--|:--|
| **Sales Data Analysis Dashboard** | Python, SQL, Pandas, Power BI | ETL pipeline and interactive dashboards for sales KPIs, revenue trends and regional performance. |
| **Teacher Data Management System** | Java, Spring Boot, MySQL | REST APIs with normalized relational database design and optimized queries. |
| **[ZeroMile](https://github.com/kastwaru/ZeroMile)** | Logistics, Team Leadership | Award-winning logistics marketplace concept connecting shippers with returning trucks to reduce empty trips. |

---

## 🗺️ Engineering Roadmap

- [x] Cloud data warehousing with AWS and Snowflake
- [x] Medallion architecture with dbt and Apache Airflow
- [x] AWS Certified Data Engineer – Associate
- [x] Open-source contributions to Apache Airflow
- [x] LLM enrichment, RAG and Text-to-SQL
- [x] PostgreSQL CDC with Debezium and Kafka
- [x] Spark Structured Streaming and Apache Iceberg
- [x] Analytical serving with ClickHouse
- [x] Streaming benchmarks and failure-recovery experiments
- [ ] Advanced distributed systems design
- [ ] Kubernetes-based data infrastructure
- [ ] Advanced streaming optimization and observability
- [ ] Deeper contributions to open-source data infrastructure

---

## 📊 GitHub Analytics

<div align="center">

[![Followers](https://img.shields.io/github/followers/Rishabh00b?style=for-the-badge&logo=github&color=2E86C1&labelColor=0D1117)](https://github.com/Rishabh00b?tab=followers)
[![Stars](https://img.shields.io/github/stars/Rishabh00b?style=for-the-badge&logo=github&color=8E44AD&labelColor=0D1117)](https://github.com/Rishabh00b?tab=repositories)
[![Airflow PRs](https://img.shields.io/github/issues-search?query=repo%3Aapache%2Fairflow%20is%3Apr%20is%3Amerged%20author%3ARishabh00b&label=Airflow%20Merged%20PRs&color=017CEE&style=for-the-badge&logo=apacheairflow&logoColor=white&labelColor=0D1117&cacheSeconds=3600)](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3ARishabh00b+is%3Amerged)

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Rishabh00b&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak Statistics"/>

</div>

---

## 📬 Let's Connect

<div align="center">

**Open to Data Engineering, Data Analytics and Cloud Engineering internships.**

I'm always interested in collaborating on open-source software, distributed data systems, cloud platforms and challenging engineering problems.

[![LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/Rishabh0b)
[![Email](https://img.shields.io/badge/Email%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Rishabh00b@gmail.com)
[![X](https://img.shields.io/badge/Follow%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Rishabh_0b)

<br/>

*"Turning raw, messy data into reliable systems that people can trust."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8E44AD,100:2E86C1&height=100&section=footer" width="100%"/>

</div>
