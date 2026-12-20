<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3B2E,60:0D4133,100:12503F&height=220&section=header&text=Yury%20Nitochkin&fontSize=55&fontColor=FFFFFF&fontAlignY=38&desc=Data%20Engineer%20%7C%20AWS%2C%20GCP%2C%20Cloud%20Computing%2C%20ETL%2FELT%2C%20Streaming%2C%20CDC&descAlignY=60&descSize=16&animation=fadeIn" width="100%" />
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/yury-nitochkin/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge" alt="LinkedIn"/>
  </a>
  <a href="https://datastudio.google.com/reporting/3590c20a-ec1b-4c0e-8315-dc75928a8195/page/b9RFG">
    <img src="https://img.shields.io/badge/Live-Dashboard-brightgreen?style=for-the-badge&logo=google&logoColor=white" alt="Live Dashboard"/>
  </a>
  <a href="mailto:tersky1992@gmail.com">
    <img src="https://img.shields.io/badge/Email-tersky1992@gmail.com-D14836?logo=gmail&logoColor=white&style=for-the-badge" alt="Email"/>
  </a>
</div>

<br/>

### Overview

Hi there, I am Yury Nitochkin and I am data engineer with **6 years of experience** in data systems, including **3+ years building high-load analytical data warehouses and ETL/ELT pipelines**.

* **Production DWH & Orchestration:** Designing scalable data marts in **ClickHouse** and **PostgreSQL**, query optimization, and end-to-end pipeline orchestration in **Apache Airflow**.
* **Cloud & Streaming Architecture:** Engineering fault-tolerant CDC, Kappa streaming, and Lakehouse platforms across **GCP** and **AWS** with strict FinOps discipline (\$0/mo serverless & free-tier topologies) and passwordless IAM/OIDC authentication.

---

### Technical Stack

* **DWH & Lakehouse:** 

![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?logo=clickhouse&logoColor=black&style=for-the-badge)  ![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white&style=for-the-badge)  ![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD8?style=for-the-badge) ![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-FF3621?style=for-the-badge) ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white&style=for-the-badge) ![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?logo=googlebigquery&logoColor=white&style=for-the-badge) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge) ![AWS Athena](https://img.shields.io/badge/AWS_Athena-8C4FFF?logo=amazonathena&logoColor=white&style=for-the-badge)
* **Streaming & CDC:** 

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?logo=apachekafka&logoColor=white&style=for-the-badge) ![Apache Flink](https://img.shields.io/badge/Apache_Flink-E6526F?logo=apacheflink&logoColor=white&style=for-the-badge) ![PostgreSQL Logical Replication](https://img.shields.io/badge/PostgreSQL_CDC-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
* **Orchestration & ELT:** 

![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?logo=apacheairflow&logoColor=white&style=for-the-badge) ![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white&style=for-the-badge) ![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white&style=for-the-badge) ![Auto Loader](https://img.shields.io/badge/Auto_Loader-FF3621?style=for-the-badge)
* **Languages:** 

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white&style=for-the-badge) ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge) ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white&style=for-the-badge) ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white&style=for-the-badge)
* **Cloud, IaC & DevOps:** 

![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white&style=for-the-badge) ![AWS](https://img.shields.io/badge/AWS-FF9900?logo=amazonwebservices&logoColor=white&style=for-the-badge) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge) ![Workload Identity / STS](https://img.shields.io/badge/Workload_Identity_/_STS-4285F4?style=for-the-badge)

---

### Flagship Architecture: 24/7 Cloud CDC Lakehouse (\$0/mo FinOps)

```text
[PostgreSQL WAL] ──▶ [Go CDC Consumer (~12MB RAM)] ──▶ [Databricks Unity Catalog Volume]
                                                                      │
[Looker Studio]  ◀── [BigQuery (Keyless Reverse ETL)] ◀── [Delta Medallion: Bronze/Silver/Gold]
```

> **Live Production Demo:** [Open Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/3590c20a-ec1b-4c0e-8315-dc75928a8195/page/b9RFG)

---

### Selected Engineering Projects

#### 01. [Real-Time E2E Cloud CDC Lakehouse](https://github.com/YuryNitochkin/cdc-lakehouse-go-databricks-gcp)
`Go` `PostgreSQL WAL` `Databricks` `BigQuery` `GCP Terraform` `Looker Studio`
* Provisioned 100% via Terraform on GCP Always Free Tier (`e2-micro`), operating 24/7 at **$0.00/mo**.
* Built a custom Go logical replication consumer (`pglogrepl`, ~12 MB RSS memory) streaming row-level `INSERT`/`UPDATE`/`DELETE` events with LSN checkpointing.
* Implemented Medallion layers in Databricks (`Auto Loader`, idempotent `MERGE INTO` with soft deletes) and keyless Reverse ETL via GCE Workload Identity into BigQuery.

#### 02. [Real-Time Wikimedia Kappa Streaming Pipeline](https://github.com/YuryNitochkin/realtime-wikimedia-kafka-flink-snowflake)
`Apache Kafka` `Apache Flink (Java 11)` `Snowflake` `AWS IAM WIF & STS` `Docker`
* Architected a Kappa streaming pipeline ingesting live Wikimedia EventStreams into Apache Kafka (KRaft mode).
* Developed a stateful Java Flink job featuring 10-second Tumbling Event-Time Windows, watermarks, incremental aggregation, checkpointing, and batched JDBC sinks.
* Eliminated static credentials using Snowflake Workload Identity Federation (WIF) and temporary AWS STS tokens generated via Lambda.

#### 03. [AWS-Native Weather ETL & Zero-Secret Deployment](https://github.com/YuryNitochkin/aws-native-weather-etl-pipeline)
`Apache Airflow` `Kafka` `AWS S3` `Glue` `Athena` `dbt` `AWS SSM & STS`
* Built an S3 Data Lake pipeline cataloged via AWS Glue and modeled with `dbt-athena`.
* Orchestrated Airflow workflows using AWS SSM `RunCommand` (zero open SSH ports) and automated deployment via ephemeral AWS Lambda STS credentials.

#### 04. [Real-Time Crypto Market Analytics Pipeline](https://github.com/YuryNitochkin/realtime-crypto-etl-kafka-clickhouse-dbt)
`Python (asyncio)` `Apache Kafka` `ClickHouse` `dbt` `Rill BI` `Docker`
* Engineered an async WebSocket producer streaming live trades into Kafka with manual offset commits (At-Least-Once semantics) and micro-batch ingestion into ClickHouse (`MergeTree` + 7-day TTL).
* Built incremental financial models in dbt (`ReplacingMergeTree`, `Decimal64`) paired with BI-as-code dashboards in Rill.
