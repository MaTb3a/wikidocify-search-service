# Document API

The document service accepts JSON over HTTP, persists documents in PostgreSQL and publishes change events to Kafka. The [local stack guide](https://github.com/MaTb3a/wikidocify-search-service/tree/main/Wikidocify) covers Docker Compose and service dependencies.

## Create and read a document

```sh
curl -fsS http://localhost:8081/documents \
  -H 'Content-Type: application/json' \
  -d '{"title":"Route planning","content":"Compare two paths through a city.","author":"demo"}'

curl -fsS 'http://localhost:8081/documents?page=1&limit=5'
```

Send `title` and `content` as strings. Both fields are required for writes. The optional `author` supports exact filtering in the search API. The service stores content as a byte slice, so the document API returns it as base64 in JSON. The search service converts it back to text for indexing.

## Routes

| Method | Path | Action |
| --- | --- | --- |
| POST | `/documents` | Create a document |
| GET | `/documents` | List documents, starting at page 1 with a default limit of 20 |
| GET | `/documents/:id` | Read a document |
| PUT | `/documents/:id` | Update a document using the same body format as creation |
| DELETE | `/documents/:id` | Delete a document |
| GET | `/health` | Check whether the HTTP server responds |

The [router](internal/routes/routes.go) registers these paths. The [request handlers](internal/handlers/document_controller.go) parse the body, ID and pagination parameters.

## From PostgreSQL to Kafka

The [document model](internal/models/document.go) writes to PostgreSQL first. The [producer](internal/kafka/producer.go) uses the document ID as the Kafka message key and sends `created`, `updated` or `deleted` events. If publication fails, the service logs the error. The database write and the publish are separate operations.

Compose supplies the database configuration, `UPLOAD_SERVICE_PORT`, `KAFKA_BROKER` and `KAFKA_TOPIC`. From the directory containing the Compose file, run `docker compose logs file-upload-service` to inspect writes and events. For the Go toolchain version, see [go.mod](go.mod).

The earlier setup guide referenced [pbl-week2](https://github.com/atheeralattar/pbl-week2). The commands here refer to the services in this repository.
