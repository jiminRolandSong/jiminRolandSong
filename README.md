# Hi, I'm Jimin Song 👋

## Data Engineer | Analytics Engineer

I build cloud-native batch and streaming data pipelines that transform raw data into reliable, analytics-ready datasets.

My interests include modern data engineering, analytics engineering, cloud data platforms, and AI-powered analytics applications.

---

# 🛠 Tech Stack

### Languages
Python • SQL

### Data Engineering
Apache Airflow • dbt Core • Apache Kafka • PySpark

### Data Warehousing
Snowflake • BigQuery • PostgreSQL • Dimensional Modeling • Star Schema

### Cloud
AWS Lambda • Amazon S3 • EventBridge • ECR • IAM

### Developer Tools
Docker • Databricks • Git • Streamlit

---

# 🚀 Featured Projects

## GitHub Event Lakehouse

**Daily lakehouse pipeline on GH Archive: S3 + Apache Iceberg, Amazon Athena, dbt, MWAA Serverless, Claude API, and Streamlit — built to benchmark how table layout and query engines affect performance and cost.**

### Highlights

- Hourly ingestion from GH Archive to Amazon S3 with AWS Lambda and EventBridge Scheduler
- Medallion layers (bronze → silver → gold) as Iceberg tables, built daily by dbt-athena on MWAA Serverless
- Idempotent day-partition replace (no delete files), daily VACUUM, dbt tests on every run
- Infrastructure as code with Terraform; failure alerts and CloudWatch dashboard
- AI-generated daily trend briefing with Claude API; Streamlit dashboard reads exported files only
- Benchmark harness in progress: Athena vs DuckDB vs PostgreSQL across partitioning, compaction, and sorting (Snowflake baseline measured before migration)

**Tech Stack**

Amazon S3 • Apache Iceberg • Amazon Athena • AWS Glue • dbt Core • MWAA Serverless • Terraform • AWS Lambda • Claude API • Streamlit

**Repository**

https://github.com/jiminRolandSong/gh-archive-lakehouse

**Live Demo**

https://gh-archive-lakehouse.streamlit.app/

*Previous version (Snowflake + Airflow): [gh-archive-dbt](https://github.com/jiminRolandSong/gh-archive-dbt)*

---

## Yelp Streaming Analytics Pipeline

**Streaming analytics platform built with Apache Kafka, PySpark, Databricks, Delta Lake, BigQuery, and Streamlit.**

### Highlights

- Streamed Yelp Open Dataset events through Apache Kafka
- Processed large-scale review data using PySpark on Databricks
- Built a dimensional warehouse in BigQuery for analytics
- Delivered interactive dashboards with AI-powered business insights

**Tech Stack**

Apache Kafka • PySpark • Databricks • Delta Lake • BigQuery • Streamlit

**Repository**

https://github.com/jiminRolandSong/yelp-streaming-pipeline

**Live Demo**

https://yelpnjimin.streamlit.app/

---

## Financial Intelligence Pipeline

**Serverless financial analytics platform built on AWS, BigQuery, Claude API, and Streamlit.**

### Highlights

- Automated equity market data ingestion with AWS Lambda and EventBridge
- Cross-cloud analytics pipeline from Amazon S3 to BigQuery
- Idempotent MERGE-based warehouse loading
- AI-powered market insights generated with Claude API
- Interactive financial dashboard built with Streamlit

**Tech Stack**

AWS Lambda • Amazon S3 • EventBridge • BigQuery • Claude API • Streamlit

**Repository**

https://github.com/jiminRolandSong/financial-pipeline

**Live Demo**

https://financial-pipeline-jiminsong.streamlit.app/

---

# 🏆 Certification

- AWS Certified Solutions Architect – Associate

---

# 📚 Currently Learning

- Snowflake Performance Optimization
- Advanced dbt
- Apache Iceberg
- Apache Spark
- AWS Data Engineering

---

# 📫 Let's Connect

**LinkedIn**

https://linkedin.com/in/jimin-song-985240203

**Email**

aangava1117@gmail.com
