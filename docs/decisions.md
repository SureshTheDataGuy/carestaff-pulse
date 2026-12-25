# Design Decisions

A running log of the key choices in this project and why I made them.

## 1. AWS as the cloud
Matches most data engineering job posts, and I already have Azure experience, so AWS broadens my skills.

## 2. Event-driven ingestion, orchestrated transformation
Lambda + S3 + Snowpipe load data as soon as it lands (serverless, cheap). Airflow runs the dbt transformations, which need dependencies, retries and backfills.

## 3. Snowflake as the warehouse
Snowpipe, Streams and Time Travel make loading and CDC easy to demonstrate.

## 4. Watermark CDC instead of Debezium
Free and fully explainable. Debezium (log-based CDC) is a stretch goal so I can compare both approaches.

## 5. No Kafka / streaming
The data changes hourly, not every second. Streaming would add cost and complexity without real benefit.

## 6. Cost guardrail
AWS budget alert at $5/month set on day 1.