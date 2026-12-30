# Real-Time CDC-to-Lakehouse Platform

An end-to-end, locally runnable streaming data platform that captures row-level changes from PostgreSQL via Change Data Capture (CDC) and lands them into an **Apache Iceberg** lakehouse with schema enforcement, dead-letter handling, and observability.

## Why This Project?
Mirrors the core ingestion architecture of modern big-tech data platforms—focusing on exactly-once semantics, schema evolution, late-arriving data, and operational monitoring.

## Required Skills
* **Docker & Docker Compose:** Wiring multi-container networks, mounting volumes, and debugging container logs.
* **Java or Scala:** Building and packaging streaming applications with Maven, Gradle, or SBT.
* **SQL & Relational DBs:** Basic PostgreSQL operations (`CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`) and primary keys.
* **Kafka Fundamentals:** Brokers, topics, partitions, offsets, consumer groups, and Avro/Schema Registry concepts.
* **Streaming Concepts:** High-level understanding of event time vs. processing time, watermarks, and checkpointing.
* **REST / CLI Basics:** Using `curl` to register connectors and inspect service endpoints.

## Architecture Overview
`PostgreSQL (Logical Replication) -> Debezium Connect -> Apache Kafka (Avro + Schema Registry) -> Apache Flink -> Apache Iceberg (MinIO/S3)`

* **Error Handling:** Malformed or schema-breaking events are routed to a Kafka Dead Letter Queue (DLQ).
* **Observability:** Consumer lag, Flink checkpoint durations, and JVM metrics scraped by Prometheus and visualized in Grafana.

## Tech Stack
* **Source DB:** PostgreSQL 15+ (`wal_level=logical`)
* **CDC & Streaming:** Debezium, Apache Kafka (KRaft mode), Confluent Schema Registry
* **Stream Processing:** Apache Flink (Java / Scala)
* **Lakehouse & Storage:** Apache Iceberg, MinIO (S3-compatible object store)
* **Infrastructure & Ops:** Docker Compose, Prometheus, Grafana

## Implementation Roadmap
- [ ] **Milestone 1: Local Infrastructure & CDC**
  - [ ] `docker-compose.yml` with Postgres, Kafka (KRaft), Debezium, and MinIO
  - [ ] Register Debezium Postgres connector and verify raw change events in Kafka
- [ ] **Milestone 2: Flink Streaming to Iceberg**
  - [ ] Flink job consuming Kafka CDC events
  - [ ] Handle `INSERT`, `UPDATE`, and `DELETE` upserts into an Iceberg table on MinIO
  - [ ] Configure Flink checkpointing for fault tolerance
- [ ] **Milestone 3: Schema Contracts & DLQ**
  - [ ] Migrate payloads to Avro with Schema Registry
  - [ ] Implement a Dead Letter Queue (DLQ) for deserialization/schema failures
  - [ ] Test backward-compatible schema evolution (adding/dropping columns)
- [ ] **Milestone 4: Observability & Maintenance**
  - [ ] Expose Flink/Kafka metrics to Prometheus + Grafana dashboard
  - [ ] Trigger Iceberg snapshot expiration and file compaction

## Getting Started
```bash
git clone https://github.com/<your-username>/cdc-flink-iceberg-platform.git
cd cdc-to-lakehouse-platform

# 1. Start the local data stack
docker compose up -d

# 2. Register the Debezium connector
curl -X POST -H "Content-Type: application/json" --data @connectors/postgres-cdc.json http://localhost:8083/connectors
```

## Key Engineering Scenarios Tested
* [ ] **Broker/Worker Crash:** Kill Flink TaskManager mid-stream and verify zero data loss/duplication upon restart.
* [ ] **Schema Drift:** Alter source Postgres table and verify downstream Iceberg table evolution.
