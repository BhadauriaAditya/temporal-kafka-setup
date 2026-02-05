# Temporal + Kafka + Kafka UI Docker Setup

This setup includes the following components:

- Temporal server with Postgres
- Temporal Web UI
- Kafka (Confluent)
- Zookeeper
- Kafka UI (Provectus)

---

## 🧭 Service Overview

| Service        | Description                              | URL / Host:Port                  |
|----------------|------------------------------------------|----------------------------------|
| **Temporal**        | Workflow orchestration engine              | `localhost:7233` (gRPC API)      |
| **Temporal Web UI** | UI for Temporal workflows                 | [http://localhost:8080](http://localhost:8080) |
| **Postgres**        | Temporal backend database                 | `localhost:5432`                 |
| **Kafka**           | Event streaming platform                  | `localhost:9092`                 |
| **Zookeeper**       | Kafka dependency for broker coordination  | `localhost:32181`                |
| **Kafka UI**        | Web UI for inspecting Kafka topics, etc.  | [http://localhost:8081](http://localhost:8081) |

---

## ⚙️ Docker Compose Commands

Start all services:

```bash
docker-compose up -d
