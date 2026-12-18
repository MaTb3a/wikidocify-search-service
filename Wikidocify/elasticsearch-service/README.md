# Search API

This Go service consumes Kafka events and indexes documents in Elasticsearch. The HTTP API supports full-text queries, field selection, author filtering and pagination.

Use the [local stack guide](https://github.com/MaTb3a/wikidocify-search-service/tree/main/Wikidocify) to start the dependencies and both services. The [example document](https://github.com/MaTb3a/wikidocify-search-service#try-a-write-and-a-search) uses the title “Route planning” and the author `demo`.

## Search documents

```sh
curl -fsSG http://localhost:8080/api/v1/search \
  --data-urlencode 'query=route' \
  --data-urlencode 'type=title' \
  --data-urlencode 'author=demo' \
  --data-urlencode 'limit=10' \
  --data-urlencode 'offset=0'
```

| Parameter | Meaning |
| --- | --- |
| `query` | Required search text |
| `type` | Choose `title` or `content`, or omit for both fields with a title boost of 2 |
| `author` | Optional exact match on the author keyword |
| `limit` | Page size, default 10 |
| `offset` | Number of results to skip, default 0 |

See the [request and response types](internal/models/document.go), [registered routes](internal/routes/routes.go) and [Elasticsearch query](internal/elastic/client.go).

## Keep the index current

- The [Kafka consumer](internal/kafka/consumer.go) reads a document ID from each event. For creates and updates, it fetches the latest record from the [document API client](internal/services/doc_service.go). For deletes, it removes the corresponding Elasticsearch entry.
- The [sync loop](internal/services/search_sercie.go) reads existing documents in pages and indexes them by ID. With the default settings, it runs at startup and every five minutes. It can recover missed writes, but it does not remove entries for records missing from the source.
- The [server](cmd/server/main.go) starts these background tasks. The public routes expose search, service information and health checks. Synchronization runs internally.

## Configuration and diagnostics

The [configuration loader](internal/config/config.go) reads `PORT`, `DOC_SERVICE_URL`, `ELASTICSEARCH_URL`, `ELASTICSEARCH_INDEX`, `ENABLE_SYNC`, `SYNC_INTERVAL` and `SYNC_BATCH_SIZE`. The consumer reads `KAFKA_BROKER`, `KAFKA_TOPIC` and `KAFKA_GROUP_ID`.

Use `curl -fsS http://localhost:8080/health` to check Elasticsearch and the document API. Inspect the consumer logs separately for Kafka connectivity. For local development outside Compose, see the Go version in [go.mod](go.mod) and supply addresses reachable from your process.
