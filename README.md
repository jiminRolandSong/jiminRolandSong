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

**Daily lakehouse pipeline on GH Archive (S3 + Apache Iceberg, Athena, dbt, MWAA Serverless) and a benchmark that changes one thing at a time (table layout or query engine) and explains each result from execution plans and file layout.**

### Results

One day = 3.9M rows, one week = 27.9M rows / 795 MB; both fit in memory on the test machine.

- **Partitioning:** without day partitions, a one-day Athena query on the week table scanned 26.6 MB → 262.6 MB (about 10× the cost) while run time barely moved (2.16 s → 2.38 s)
- **Column pruning:** reading 2 of 7 columns cut Athena's scan from 116.6 MB to 13.9 MB, the compressed size of those two columns
- **PostgreSQL:** a B-tree index made a full-week aggregation slower, not faster (cold 35.9 s → 211.5 s): the plan walked the whole index and fetched every row from the heap in index order
- **Engines:** DuckDB on one EC2 was fastest in all 32 query cells at this size; on the full 795 MB scan Athena was within 1.7×, and an always-on EC2 is cheaper than Athena only above 57–4,343 runs per hour depending on the query
- **Trustworthy numbers:** frozen queries, cross-engine result-hash checks, shuffled cold/warm runs, and a reproducibility check whose failures (48 of 100 cells) are reported, not hidden

### Pipeline

- Hourly ingestion from GH Archive to Amazon S3 with AWS Lambda and EventBridge Scheduler
- Bronze → silver → gold Iceberg tables built daily by dbt-athena on MWAA Serverless, with idempotent day-partition replace and dbt tests on every run
- Terraform for all AWS resources, failure alerts and runbooks; about $10 a month to run
- Daily AI trend briefing with Claude API; Streamlit dashboard

**Tech Stack**

Amazon S3 • Apache Iceberg • Amazon Athena • AWS Glue • DuckDB • PostgreSQL • dbt Core • MWAA Serverless • Terraform • AWS Lambda • Claude API • Streamlit

**Repository**

https://github.com/jiminRolandSong/gh-archive-lakehouse

**Live Demo**

https://gh-archive-lakehouse.streamlit.app/

*Previous version (Snowflake + Airflow, archived): [gh-archive-dbt](https://github.com/jiminRolandSong/gh-archive-dbt)*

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
