# Hi, I'm Jimin Song 👋

## Data Engineer | Analytics Engineer

I build cloud-native batch and streaming data pipelines that transform raw data into reliable, analytics-ready datasets.

My interests include modern data engineering, analytics engineering, cloud data platforms, and AI-powered analytics applications.

---

# 🛠 Tech Stack

### Languages
Python • SQL

### Data Engineering
Apache Airflow • dbt Core • Apache Kafka • PySpark • Apache Iceberg

### Data Warehousing
Snowflake • BigQuery • Amazon Athena • DuckDB • PostgreSQL • Dimensional Modeling • Star Schema

### Cloud
AWS Lambda • Amazon S3 • EventBridge • ECR • IAM

### Developer Tools
Terraform • Docker • Databricks • Git • Streamlit

---

# 🚀 Featured Projects

## GitHub Event Lakehouse

**[Live dashboard](https://gh-archive-lakehouse.streamlit.app/)** • **[Repository](https://github.com/jiminRolandSong/gh-archive-lakehouse)**

**A daily lakehouse pipeline on GitHub event data (S3 + Apache Iceberg), and a benchmark that changes one thing at a time, table layout or query engine, and explains why each result differs.**

### Results

Measured on one day (3.9M rows), one week (27.9M rows) and one month (118.8M rows, 3.5 GB as Parquet).

- **Sorting:** sorting by `repo_id` made a one-repo lookup about 29× faster (1.56 s → 0.05 s), because DuckDB could skip all but 7 row groups
- **Partitioning:** without day partitions, a one-day Athena query took about the same time but scanned 10× the data (26.6 MB → 262.6 MB), so it cost 10× more
- **PostgreSQL:** the same small BRIN index made a one-day query 5× faster on a month of data (cold) but 1.8× slower on a week (warm), because the planner dropped its parallel plan
- **Engines:** up to a week, DuckDB on one EC2 was fastest in 31 of 32 cells. At one month, Athena was 1.8–3.3× faster on the heavy queries (cold)
- **Trustworthy numbers:** queries are frozen, every engine must return the same answer, and the rules and predictions were written down before measuring. 18 of 184 cells failed the reproducibility check, and they are marked in the reports

### Pipeline

- Hourly ingestion to Amazon S3 with AWS Lambda and EventBridge Scheduler
- Bronze → silver → gold Iceberg tables built daily by dbt on MWAA Serverless; re-running a day gives the same result
- All AWS resources in Terraform, with failure alerts and runbooks, for about $10 a month
- Daily AI trend summary with Claude API

**Tech Stack**

Amazon S3 • Apache Iceberg • Amazon Athena • AWS Glue • DuckDB • PostgreSQL • dbt Core • MWAA Serverless • Terraform • AWS Lambda • Claude API • Streamlit

*Previous version (Snowflake + Airflow, archived): [gh-archive-dbt](https://github.com/jiminRolandSong/gh-archive-dbt)*

---

## Yelp Streaming Analytics Pipeline

**[Live dashboard](https://yelpnjimin.streamlit.app/)** • **[Repository](https://github.com/jiminRolandSong/yelp-streaming-pipeline)**

**Streaming analytics platform built with Apache Kafka, PySpark, Databricks, Delta Lake, BigQuery, and Streamlit.**

### Highlights

- Streamed Yelp Open Dataset events through Apache Kafka
- Processed large-scale review data using PySpark on Databricks
- Built a dimensional warehouse in BigQuery for analytics
- Delivered interactive dashboards with AI-powered business insights

**Tech Stack**

Apache Kafka • PySpark • Databricks • Delta Lake • BigQuery • Streamlit

---

## Financial Intelligence Pipeline

**[Live dashboard](https://financial-pipeline-jiminsong.streamlit.app/)** • **[Repository](https://github.com/jiminRolandSong/financial-pipeline)**

**Serverless financial analytics platform built on AWS, BigQuery, Claude API, and Streamlit.**

### Highlights

- Automated equity market data ingestion with AWS Lambda and EventBridge
- Cross-cloud analytics pipeline from Amazon S3 to BigQuery
- Idempotent MERGE-based warehouse loading
- AI-powered market insights generated with Claude API
- Interactive financial dashboard built with Streamlit

**Tech Stack**

AWS Lambda • Amazon S3 • EventBridge • BigQuery • Claude API • Streamlit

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
