<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Jimin Song, Data Engineer, Database Platform" width="100%">
</picture>

I build data pipelines on AWS and keep them running. I also measure how databases store and read data, to explain why a query is fast, slow or expensive.

**[LinkedIn](https://linkedin.com/in/jimin-song-985240203)** · **[Email](mailto:aangava1117@gmail.com)** · AWS Certified Solutions Architect – Associate

| Live | What you can see |
|---|---|
| **[Bluesky pipeline](https://orangehallway460.grafana.net/public-dashboards/2f99996e32f5510f98fc7791b678525b)** | Production metrics of a 24/7 streaming pipeline (Grafana) |
| **[GitHub event trends](https://gh-archive-lakehouse.streamlit.app/)** | Daily results from a lakehouse on S3 and Iceberg (Streamlit) |
| **[Database monitoring demo](https://dip-ingress.dip-staging-741e6515.workers.dev/)** | Query rankings and incidents from a synthetic PostgreSQL workload |

## Featured projects

### [Bluesky Stream Platform](https://github.com/jiminRolandSong/bluesky-stream-platform)

A real-time pipeline that streams Bluesky posts through Kafka into PostgreSQL. It has run 24/7 on one small AWS server since December 20, 2026, and it is built to recover from failures by itself.

| 13.0M events | 9 of 9 recoveries | 97% in 30 s |
|:---:|:---:|:---:|
| stored in the second 72-hour run (the first one failed) | from server interruptions in that run, all automatic | storage target, with email alerts |

`Kafka` `PostgreSQL` `CloudNativePG` `Kubernetes (k3s)` `Python` `Terraform` `GitHub Actions` `EC2` `S3` `OpenTelemetry` `Grafana Cloud`

<details>
<summary><b>How it works, what failed, and what is next</b></summary>

#### How it works

- Each position moves forward only after the next step has the data: the stream cursor is saved after Kafka confirms, and Kafka offsets are saved in the same PostgreSQL transaction as the rows
- Writes are idempotent, so processing the same message twice does not create duplicates or inflate the counts
- Kafka and PostgreSQL (primary + replica, daily backups to S3) run on single-node Kubernetes (k3s) on an EC2 Spot instance, with a $25 monthly budget cap

#### Results so far

- **First 72-hour run failed:** the consumer ran out of memory and restarted 994 times, and only about 10% of minutes had stored posts. The main fix was limiting how much the Kafka client prefetches
- **Second 72-hour run passed:** 13.0M events. AWS stopped the server 9 times and it recovered by itself every time, with no new gaps recorded
- **A real outage:** one oversized event stopped ingestion for almost 10 hours, and Kafka deleted 101,770 events during the catch-up before they were stored. I fetched all of them again, raised the size limit and capped the catch-up speed
- **SLOs and alerts:** the target is 97% of new posts stored within 30 seconds, with burn-rate alerts by email. The first alert fired on a real delay
- **Automatic failover, tested in CI:** writes stopped for 3–18 s when the primary database pod was deleted, with no events lost
- **Next:** failover and backup-restore drills on AWS, then fault-injection tests

</details>

### [GitHub Event Lakehouse](https://github.com/jiminRolandSong/gh-archive-lakehouse)

A daily lakehouse pipeline on GitHub event data (S3 + Apache Iceberg), and a benchmark that changes one thing at a time, table layout or query engine, and explains why each result differs.

| 118.8M rows | about 29× faster | 10× less data |
|:---:|:---:|:---:|
| in the largest test, one month | one-repo lookup after sorting | scanned by a one-day query with day partitions |

`S3` `Apache Iceberg` `Athena` `Glue` `DuckDB` `PostgreSQL` `dbt Core` `MWAA Serverless` `Terraform` `Lambda` `Claude API` `Streamlit`

<details>
<summary><b>Benchmark results and pipeline</b></summary>

#### Results

Measured on one day (3.9M rows), one week (27.9M rows) and one month (118.8M rows, 3.5 GB as Parquet).

- **Sorting:** sorting by `repo_id` made a one-repo lookup about 29× faster (1.56 s → 0.05 s), because DuckDB could skip all but 7 row groups
- **Partitioning:** without day partitions, a one-day Athena query took about the same time but scanned 10× the data (26.6 MB → 262.6 MB), so it cost 10× more
- **PostgreSQL:** the same small BRIN index made a one-day query 5× faster on a month of data (cold) but 1.8× slower on a week (warm), because the planner dropped its parallel plan
- **Engines:** up to a week, DuckDB on one EC2 was fastest in 31 of 32 cells. At one month, Athena was 1.8–3.3× faster on the heavy queries (cold)
- **Trustworthy numbers:** queries are frozen, every engine must return the same answer, and the rules and predictions were written down before measuring. 18 of 184 cells failed the reproducibility check, and they are marked in the reports

#### Pipeline

- Hourly ingestion to Amazon S3 with AWS Lambda and EventBridge Scheduler
- Bronze → silver → gold Iceberg tables built daily by dbt on MWAA Serverless; re-running a day gives the same result
- All AWS resources in Terraform, with failure alerts and runbooks, for about $10 a month
- Daily AI trend summary with Claude API

</details>

<sub>Previous version (Snowflake + Airflow, archived): [gh-archive-dbt](https://github.com/jiminRolandSong/gh-archive-dbt)</sub>

### [Database Intelligence Platform (DIP)](https://github.com/jiminRolandSong/DIP)

An agent-based database observability platform that explains whether rising database load comes from more calls, slower queries, or possible lock contention. In development. **[Interactive walkthrough](https://jiminrolandsong.github.io/DIP/)**

| 3 of 3 runs | 1.0% | 5,760 of 5,760 |
|:---:|:---:|:---:|
| told load, volume surges and locks apart, per scenario | median throughput cost of collection | samples stored in a 24-hour cloud trial |

`Python` `FastAPI` `PostgreSQL` `MySQL` `SQLAlchemy` `SQLite` `React` `TypeScript` `Docker` `GitHub Actions` `Railway` `Cloudflare Workers` `Supabase`

<details>
<summary><b>How it works, validation, and current stage</b></summary>

#### How it works

- PostgreSQL and MySQL agents collect read-only statistics without collecting SQL text. They send telemetry over authenticated HTTPS and buffer samples locally in SQLite during connectivity failures.
- The analysis engine ranks pseudonymous query groups by execution load, compares one-minute windows with the previous five, and links findings to the underlying measurements. Missing data or restricted visibility can produce an inconclusive result.
- An interactive dashboard presents query rankings, incidents, forecasts and agent health. An optional, locally tested DBA Copilot uses evidence-backed explanations with deterministic fallback.
- A cloud staging pipeline separates the monitored database, workload, agent, ingestion gateway, receiver and telemetry storage across Railway, Cloudflare Workers and Supabase.

#### Results and validation

Measured on synthetic workloads, not production customer databases.

- **Diagnosis:** distinguished normal load, volume surges and lock contention in all three repeated runs of each scenario. [Experiment report](https://github.com/jiminRolandSong/DIP/blob/main/docs/M4_REPORT.md)
- **Collection overhead:** median throughput loss of 1.0% across five paired trials at a 15-second sampling interval on a shared host.
- **Cloud reliability:** a 24-hour staging trial stored all 5,760 expected 15-second slots, with no missing or duplicate slots, despite 29 delivery errors. Median receipt delay was 2.18 s (p95 3.41 s, including clock effects). [Verification report](https://github.com/jiminRolandSong/DIP/blob/main/docs/experiments/M23_5_VERIFICATION.md)

#### Current stage

The public demo uses a synthetic PostgreSQL database and a bounded pgbench workload. A private, single-PC workspace supports invitation-based accounts, owner/viewer permissions, agent enrollment and token rotation. [Local workspace guide](https://github.com/jiminRolandSong/DIP/blob/main/docs/M25_WORKSPACE.md) · Public customer onboarding and independent-site validation remain in development.

</details>

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python, SQL |
| **Databases and query engines** | PostgreSQL, DuckDB, Athena, Snowflake, BigQuery |
| **Data engineering** | Kafka, Iceberg, dbt Core, Airflow, PySpark, Databricks, dimensional modeling (star schema) |
| **Cloud and infrastructure** | AWS (Lambda, S3, EC2, EventBridge, ECR, IAM), Terraform, Kubernetes (k3s), Docker |
| **Delivery and monitoring** | GitHub Actions, Git, OpenTelemetry, Grafana, Streamlit |

## Currently learning

- **PostgreSQL internals:** partitioning, indexes, WAL and vacuum
- **Running databases on Kubernetes:** failover, backups and point-in-time recovery
- **Reliability engineering:** SLOs, error budgets and fault injection

## Earlier projects

- **Yelp Streaming Analytics:** Kafka, PySpark on Databricks and BigQuery ([dashboard](https://yelpnjimin.streamlit.app/), [repository](https://github.com/jiminRolandSong/yelp-streaming-pipeline))
- **Financial Intelligence Pipeline:** daily stock data with AWS Lambda, S3 and BigQuery ([dashboard](https://financial-pipeline-jiminsong.streamlit.app/), [repository](https://github.com/jiminRolandSong/financial-pipeline))
