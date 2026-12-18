# WikiDocify Search

Two Go services store and search text documents. PostgreSQL holds the original documents. Elasticsearch serves full-text queries, and Kafka carries change events between the services.

A search for `route` can match a title or a paragraph. The default query gives title matches a boost of 2. You can also restrict the search to one field, filter by an exact author name and page through the results.

## Follow a document through the system

| Step | What happens | Code |
| --- | --- | --- |
| 1. Write | The document API validates the request and saves the document in PostgreSQL. | [HTTP handlers](Wikidocify/file-upload-service/internal/handlers/document_controller.go) · [Database writes](Wikidocify/file-upload-service/internal/models/document.go) |
| 2. Publish | After a successful write, the service sends a create, update or delete event to the Kafka topic `document-events`. | [Producer](Wikidocify/file-upload-service/internal/kafka/producer.go) |
| 3. Index | For creates and updates, the consumer fetches the latest document by ID from the API and indexes it. A delete event removes the entry by ID. | [Consumer](Wikidocify/elasticsearch-service/internal/kafka/consumer.go) · [Indexing and sync](Wikidocify/elasticsearch-service/internal/services/search_sercie.go) |
| 4. Search | The search API builds an Elasticsearch query with field weights, filters and pagination. | [Query builder](Wikidocify/elasticsearch-service/internal/elastic/client.go) |

## Try a write and a search

Use Docker Compose v2 and curl on a local development machine. The [Compose configuration](Wikidocify/docker-compose.yml) exposes development ports and disables Elasticsearch security. Use sample data and keep the stack off public networks.

```sh
git clone https://github.com/MaTb3a/wikidocify-search-service.git
cd wikidocify-search-service/Wikidocify
docker compose up -d --build file-upload-service elasticsearch-service
docker compose ps
```

Once both services respond to their health checks, create a document.

```sh
curl -fsS http://localhost:8081/health
curl -fsS http://localhost:8080/health

curl -fsS http://localhost:8081/documents \
  -H 'Content-Type: application/json' \
  -d '{"title":"Route planning","content":"Compare two paths through a city.","author":"demo"}'
```

Search for a word that appears only in the title. Indexing is asynchronous, so the first request may return an empty list. Retry after a few seconds.

```sh
curl -fsSG http://localhost:8080/api/v1/search \
  --data-urlencode 'query=route' \
  --data-urlencode 'author=demo' \
  --data-urlencode 'limit=5'
```

The example document should appear in `documents`. Repeat the query with `type=content` to exclude it, or use `type=title` to match it again. Use `offset` to skip earlier results.

Run `docker compose logs file-upload-service elasticsearch-service` to trace the event. Stop the stack with `docker compose down`. Named volumes retain local data.

## What happens if an event is lost?

The database write and the Kafka publish are separate operations. A database write can succeed even if publishing fails. By default, the search service rereads existing documents at startup and every five minutes in [pages of 100](Wikidocify/elasticsearch-service/internal/config/config.go). This can repair a missed create or update. A missed delete can leave a stale hit, because the scan only sees documents that still exist.

The [standalone WikiDocify API](https://github.com/MaTb3a/WikiDocify) shows the simpler Go and PostgreSQL implementation.
