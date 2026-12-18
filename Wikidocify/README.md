# Running WikiDocify locally

This directory contains two Go modules and their shared [Docker Compose configuration](docker-compose.yml). Start with the [write and search walkthrough](https://github.com/MaTb3a/wikidocify-search-service#try-a-write-and-a-search) for a complete example.

## Architecture

```mermaid
flowchart LR
    D[Document API] -->|Stores documents| P[(PostgreSQL)]
    D -->|Publishes changes| K[Kafka]
    K -->|Delivers events| S[Search API]
    S -->|Fetches current document by ID| D
    S -->|Indexes and queries| E[(Elasticsearch)]
```

| Service | Default address | Purpose |
| --- | --- | --- |
| [Document API](file-upload-service/README.md) | `localhost:8081` | Read and write JSON documents |
| [Search API](elasticsearch-service/README.md) | `localhost:8080` | Run full-text queries and consume change events |
| PostgreSQL | `localhost:5432` | Persist document records |
| Elasticsearch | `localhost:9200` | Store the search index |
| Kafka | `kafka:9092` inside Compose | Deliver document events |
| Kibana | `localhost:5601` | Inspect Elasticsearch |
| Kafka UI | `localhost:8090` | Inspect topics and messages |

## Start the services

Run these commands from the directory containing `docker-compose.yml`. Use the default development ports for this example. The local stack exposes several ports and uses unsecured services, so use a trusted development environment and sample documents.

```sh
docker compose up -d --build file-upload-service elasticsearch-service
docker compose ps -a
docker compose logs kafka-init
```

Compose starts the required dependencies. The `kafka-init` job creates the `document-events` topic and exits. A successful exit is expected. To add the optional dashboards, run `docker compose up -d kibana kafka-ui`.

## Trace a missing result

1. Read the original record with `GET http://localhost:8081/documents/{id}`, replacing `{id}` with the returned ID.
2. Check `docker compose logs file-upload-service` for publication errors. A successful write can still leave the search index behind.
3. Check `docker compose logs elasticsearch-service` for consumer, document fetch or indexing errors. The search health check only covers Elasticsearch and the document API.
4. Retry the search without the author filter. Author names use exact matching.

Stop the local services with `docker compose down`. Named volumes persist across restarts.
