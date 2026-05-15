# RAG Chat Storage Service

A production-ready Spring Boot microservice for persisting chat sessions and messages for RAG (Retrieval-Augmented Generation) chatbots. Ships with a built-in browser UI, API-key authentication, fixed-window rate limiting, structured request tracing, Flyway schema migrations, Swagger UI, and Docker support.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start — Local Maven](#quick-start--local-maven)
- [Quick Start — Docker Compose](#quick-start--docker-compose)
- [Configuration Reference](#configuration-reference)
- [API Reference](#api-reference)
- [Request / Response Contracts](#request--response-contracts)
- [Error Responses](#error-responses)
- [Security](#security)
- [Rate Limiting](#rate-limiting)
- [Browser UI](#browser-ui)
- [Swagger UI](#swagger-ui)
- [H2 Console](#h2-console)
- [Actuator Endpoints](#actuator-endpoints)
- [Request Tracing](#request-tracing)
- [Postman Collection](#postman-collection)
- [Running Tests](#running-tests)
- [Project Structure](#project-structure)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Browser / API Client                                           │
│  X-API-Key: <your-key>                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTP
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Spring Boot (port 8080)                                        │
│                                                                 │
│  RequestTracingFilter  ──  MDC: requestId, correlationId        │
│  ApiKeyAuthenticationFilter  ──  validates X-API-Key header     │
│  RateLimitFilter  ──  fixed window, 60 req/min per key          │
│                                                                 │
│  SessionController   /api/v1/sessions                          │
│  MessageController   /api/v1/sessions/{id}/messages            │
│  HealthController    /api/v1/health                            │
│                                                                 │
│  SessionService  ──  MessageService  ──  HealthService          │
│                                                                 │
│  Spring Data JPA  ──  Flyway migrations                         │
│                                                                 │
│  H2 (file-backed, PostgreSQL-compat mode)                       │
│  ./data/rag-chat.mv.db                                          │
└─────────────────────────────────────────────────────────────────┘
```

**Stack:** Java 21 · Spring Boot 3.3.5 · Spring Security · Spring Data JPA · H2 · Flyway · SpringDoc OpenAPI 2.6.0

---

## Prerequisites

| Tool | Minimum version | Notes |
|---|---|---|
| JDK | 21 | Temurin, Corretto, or any OpenJDK 21 distribution |
| Maven | 3.9+ | Or use the `./mvnw` wrapper if present |
| Docker / Podman | any recent | Only required for the Docker Compose path |

---

## Quick Start — Local Maven

### 1. Clone and enter the project

```bash
git clone <repo-url>
cd xdigit.ai.codex.ai
```

### 2. Set the API key (and any other overrides)

The simplest approach is to export environment variables before running:

```bash
export API_KEY=my-secret-key
```

Or create a `.env` file and source it:

```bash
cp .env.example .env        # edit .env to set at least API_KEY
export $(grep -v '^#' .env | xargs)
```

### 3. Start the application

```bash
mvn spring-boot:run
```

The app starts on `http://localhost:8080` by default.

### 4. Verify it is running

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP", ...}
```

```bash
curl -H 'X-API-Key: my-secret-key' http://localhost:8080/api/v1/health
# {"status":"UP","liveness":"UP","readiness":"UP","timestamp":"..."}
```

---

## Quick Start — Docker Compose

### 1. Create a `.env` file

```bash
cp .env.example .env
```

Minimum `.env` content:

```dotenv
API_KEY=my-secret-key
APP_PORT=8080
CORS_ALLOWED_ORIGINS=http://localhost:8080
```

### 2. Build and start

```bash
docker compose up --build
```

For Podman:

```bash
podman compose -f docker-compose.yml up --build
```

The compose file mounts a named volume (`h2-data`) to `/app/data` inside the container so the H2 database file persists across container restarts.

### 3. Stop and clean up

```bash
docker compose down          # stops containers, keeps the named volume
docker compose down -v       # stops containers AND removes the named volume (data loss!)
```

---

## Configuration Reference

All settings have sensible defaults for local development. Override them via environment variables or by editing `src/main/resources/application.properties`.

| Environment variable | Property | Default | Description |
|---|---|---|---|
| `APP_PORT` | `server.port` | `8080` | HTTP listen port |
| `DB_PATH` | `spring.datasource.url` (path segment) | `./data/rag-chat` | H2 file path without extension |
| `DB_USERNAME` | `spring.datasource.username` | `sa` | H2 JDBC username |
| `DB_PASSWORD` | `spring.datasource.password` | *(empty)* | H2 JDBC password |
| `H2_CONSOLE_ENABLED` | `spring.h2.console.enabled` | `true` | Enable the H2 web console at `/h2-console` |
| `API_KEY_HEADER` | `app.security.api-key-header` | `X-API-Key` | Name of the authentication header |
| `API_KEY` | `app.security.api-key` | `change-me` | **Required in production** — the secret API key |
| `CORS_ALLOWED_ORIGINS` | `app.cors.allowed-origins` | `http://localhost:3000` | Comma-separated list of allowed CORS origins |
| `RATE_LIMIT_CAPACITY` | `app.rate-limit.capacity` | `60` | Max requests per window per API key |
| `RATE_LIMIT_WINDOW` | `app.rate-limit.window` | `PT1M` | Rate-limit window as an ISO-8601 duration |

> **Production checklist**
> - Set `API_KEY` to a long random secret (not `change-me`).
> - Set `CORS_ALLOWED_ORIGINS` to your actual frontend origin(s).
> - Set `H2_CONSOLE_ENABLED=false` (the console is useful only for local debugging).

---

## API Reference

All `/api/v1/**` endpoints require the configured API key in the `X-API-Key` header (or the header name set by `API_KEY_HEADER`).

### Sessions

| Method | Path | Status | Description |
|---|---|---|---|
| `POST` | `/api/v1/sessions` | 201 | Create a new chat session |
| `GET` | `/api/v1/sessions` | 200 | List sessions for a user (paginated) |
| `PATCH` | `/api/v1/sessions/{sessionId}` | 200 | Update title and/or favorite flag |
| `DELETE` | `/api/v1/sessions/{sessionId}` | 204 | Delete a session and all its messages |

**Query parameters for `GET /api/v1/sessions`:**

| Parameter | Type | Required | Default | Constraint |
|---|---|---|---|---|
| `userId` | string | yes | — | max 100 chars |
| `favorite` | boolean | no | *(all)* | `true` or `false` |
| `page` | integer | no | `0` | ≥ 0 |
| `size` | integer | no | `20` | 1–100 |

**Query parameters for `PATCH` and `DELETE`:**

| Parameter | Type | Required |
|---|---|---|
| `userId` | string | yes |

### Messages

| Method | Path | Status | Description |
|---|---|---|---|
| `POST` | `/api/v1/sessions/{sessionId}/messages` | 201 | Append a message to a session |
| `GET` | `/api/v1/sessions/{sessionId}/messages` | 200 | Get paginated message history |

**Query parameters (both message endpoints):**

| Parameter | Type | Required | Default | Constraint |
|---|---|---|---|---|
| `userId` | string | yes | — | max 100 chars |
| `page` | integer | no | `0` | ≥ 0 (GET only) |
| `size` | integer | no | `20` | 1–100 (GET only) |

### Health

| Method | Path | Auth | Status | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/health` | yes | 200 / 503 | App-level readiness + liveness |
| `GET` | `/actuator/health` | no | 200 / 503 | Spring Actuator health (Kubernetes probes) |
| `GET` | `/actuator/info` | no | 200 | Build info |

---

## Request / Response Contracts

### Create session — `POST /api/v1/sessions`

```json
{
  "userId": "user-123",
  "title": "Research notes"
}
```

- `userId` is required (max 100 chars).
- `title` is optional; blank or absent values default to `"Untitled Chat"` (max 255 chars).

Response `201 Created`:

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "userId": "user-123",
  "title": "Research notes",
  "favorite": false,
  "messageCount": 0,
  "createdAt": "2026-05-15T10:00:00Z",
  "updatedAt": "2026-05-15T10:00:00Z"
}
```

### Update session — `PATCH /api/v1/sessions/{sessionId}?userId=user-123`

```json
{
  "title": "Renamed chat",
  "favorite": true
}
```

- At least one field must be present.
- `title`, if provided, must not be blank.

### Create message — `POST /api/v1/sessions/{sessionId}/messages?userId=user-123`

```json
{
  "sender": "ASSISTANT",
  "content": "Here is the answer based on the retrieved documents.",
  "retrievedContext": "{\"source\":\"kb-2\",\"chunks\":3}"
}
```

- `sender` must be `"USER"` or `"ASSISTANT"`.
- `content` is required (max 10 000 chars).
- `retrievedContext` is optional (max 20 000 chars); blank values are stored as `null`.

Response `201 Created`:

```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "sessionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "sender": "ASSISTANT",
  "content": "Here is the answer based on the retrieved documents.",
  "retrievedContext": "{\"source\":\"kb-2\",\"chunks\":3}",
  "createdAt": "2026-05-15T10:01:00Z"
}
```

---

## Error Responses

All errors use a consistent JSON envelope:

```json
{
  "code": "RESOURCE_NOT_FOUND",
  "message": "Session 3fa8... was not found for user user-123",
  "timestamp": "2026-05-15T10:00:00Z",
  "path": "/api/v1/sessions/3fa8..."
}
```

| HTTP status | `code` | Cause |
|---|---|---|
| 400 | `BAD_REQUEST` | Business rule violated (e.g., empty update body, blank title on update) |
| 400 | `INVALID_REQUEST_BODY` | Bean Validation failure on the request body |
| 400 | `INVALID_PARAMETER` | Bean Validation failure on a query/path parameter |
| 401 | `UNAUTHORIZED` | Missing or invalid `X-API-Key` header |
| 404 | `RESOURCE_NOT_FOUND` | Session not found or owned by a different user |
| 405 | `METHOD_NOT_ALLOWED` | HTTP method not supported for the path |
| 429 | `RATE_LIMIT_EXCEEDED` | Per-key request quota exhausted; check `Retry-After` header |
| 500 | `INTERNAL_SERVER_ERROR` | Unexpected server error |

---

## Security

Authentication uses a static API key compared in constant time (via `MessageDigest.isEqual`) to prevent timing attacks. Supply the key in the request header:

```
X-API-Key: my-secret-key
```

Routes that are publicly accessible without an API key:

- `GET /` and `/index.html` — the browser UI
- Static assets (`*.css`, `*.js`, `*.ico`)
- `GET /swagger-ui.html`, `/swagger-ui/**`, `/v3/api-docs/**`
- `GET /actuator/health/**`, `/actuator/info/**`
- `GET /h2-console/**`
- `OPTIONS /**` (CORS preflight)

All `/api/v1/**` routes are protected.

---

## Rate Limiting

A fixed sliding-window rate limiter is applied per API key after authentication. Default limits: **60 requests per minute**.

Response headers on every allowed request:

| Header | Description |
|---|---|
| `X-Rate-Limit-Limit` | Maximum requests per window |
| `X-Rate-Limit-Remaining` | Requests remaining in the current window |

When the quota is exhausted, the service returns `HTTP 429` with:

| Header | Description |
|---|---|
| `Retry-After` | Seconds until the window resets |

Override defaults via environment variables:

```dotenv
RATE_LIMIT_CAPACITY=120
RATE_LIMIT_WINDOW=PT2M
```

---

## Browser UI

Open `http://localhost:8080/` in a browser.

The single-page UI lets you:

- Enter your **API key** and **userId** in the credentials bar at the top.
- **Create**, **rename**, **favorite**, and **delete** sessions from the left sidebar.
- Filter the session list by **All** / **Favorites**.
- Select a session to view its **message history**.
- Compose and post `USER` and `ASSISTANT` messages, with an optional **RAG context** field.
- Monitor the live **health indicator** (polls every 30 s).
- Open **Swagger UI** or the **Actuator health** page from the header links.

All data requests made by the UI include the `X-API-Key` header automatically.

---

## Swagger UI

Interactive API documentation is available without authentication:

```
http://localhost:8080/swagger-ui.html
```

Click the **Authorize** button and enter your API key to make authenticated test calls directly from the browser.

The raw OpenAPI spec (JSON):

```
http://localhost:8080/v3/api-docs
```

---

## H2 Console

The embedded H2 web console is enabled by default for local development.

```
http://localhost:8080/h2-console
```

**JDBC URL when running locally via Maven:**

```
jdbc:h2:file:./data/rag-chat
```

**JDBC URL when running inside Docker / Podman Compose:**

```
jdbc:h2:file:/app/data/rag-chat
```

Username: `sa` · Password: *(leave blank)*

> Disable the console in production by setting `H2_CONSOLE_ENABLED=false`.

---

## Actuator Endpoints

Spring Boot Actuator exposes health probes without requiring an API key:

| Endpoint | Use |
|---|---|
| `GET /actuator/health` | Full health detail (liveness + readiness) |
| `GET /actuator/health/liveness` | Kubernetes liveness probe |
| `GET /actuator/health/readiness` | Kubernetes readiness probe |
| `GET /actuator/info` | Application metadata |

---

## Request Tracing

Every request receives two tracing headers echoed in the response:

| Header | Behaviour |
|---|---|
| `X-Request-Id` | Generated as a random UUID if not supplied by the caller |
| `X-Correlation-Id` | Taken from the caller's header; falls back to `X-Request-Id` |

Both IDs are included in every log line via SLF4J MDC:

```
2026-05-15T10:00:00.000Z [http-nio-8080-exec-1] INFO  ... [req=abc-123 corr=xyz-456 path=/api/v1/sessions] - request.completed ...
```

Pass `X-Correlation-Id` from your gateway or client to correlate a chain of service calls in distributed logs.

---

## Postman Collection

A comprehensive Postman collection with 87 requests is included at the project root:

```
RAG_Chat_Storage.postman_collection.json
```

Import it into Postman (File → Import), then set the collection variables:

| Variable | Default | Description |
|---|---|---|
| `baseUrl` | `http://localhost:8080` | Base URL of the running service |
| `apiKey` | `change-me` | Must match `API_KEY` in your configuration |
| `userId` | `postman-user` | Owner ID used in all test requests |

The collection covers:

- **00 · Health** — liveness and auth checks
- **01 · Sessions Create** — happy path, title defaults, boundary validation, auth failures
- **02 · Sessions List** — pagination, favorite filter, edge cases
- **03 · Sessions Update** — partial updates, ownership checks
- **04 · Messages Create** — both sender types, context handling, validation boundaries
- **05 · Messages List** — pagination, ordering
- **06 · Sessions Delete** — cascade verification, 404 on double-delete
- **07 · Security** — timing-safe key checks, injection in userId, XSS storage
- **08 · Rate Limit** — header presence and decrement verification
- **09 · Static / Swagger** — public path accessibility
- **10 · End-to-End** — full lifecycle: create → message → update → favorite → delete → verify cascade

---

## Running Tests

```bash
mvn test
```

Tests use an in-memory H2 instance. No external dependencies are required.

To run a specific test class:

```bash
mvn test -Dtest=SessionServiceTest
```

---

## Project Structure

```
src/main/java/ai/xdigit/ragchatstorage/
├── RagChatStorageApplication.java       # Entry point
├── controller/
│   ├── HealthController.java            # GET /api/v1/health
│   ├── MessageController.java           # POST/GET /api/v1/sessions/{id}/messages
│   └── SessionController.java           # CRUD /api/v1/sessions
├── service/
│   ├── HealthService.java               # Database probe
│   ├── MessageService.java              # Message business logic
│   └── SessionService.java              # Session business logic
├── repository/
│   ├── ChatMessageRepository.java       # JPA message queries
│   ├── ChatSessionRepository.java       # JPA session queries
│   └── MessageCountView.java            # Batch count projection
├── model/
│   ├── ChatMessage.java                 # Message entity
│   ├── ChatSession.java                 # Session entity (cascades to messages)
│   └── Sender.java                      # USER / ASSISTANT enum
├── dto/
│   ├── ApiErrorResponse.java            # Unified error envelope
│   ├── CreateMessageRequest.java
│   ├── CreateSessionRequest.java
│   ├── HealthResponse.java
│   ├── MessageResponse.java
│   ├── PageResponse.java
│   ├── SessionResponse.java
│   └── UpdateSessionRequest.java
├── security/
│   ├── ApiKeyAuthenticationFilter.java  # Constant-time API key validation
│   ├── RateLimitDecision.java           # Immutable rate-limit result
│   ├── RateLimitFilter.java             # 429 enforcement
│   ├── RateLimitService.java            # Fixed-window token bucket
│   └── SecurityConfig.java             # Spring Security filter chain
├── config/
│   ├── CorsProperties.java              # app.cors.*
│   ├── LoggingConfig.java               # Tracing filter registration
│   ├── OpenApiConfig.java               # Swagger/OpenAPI metadata
│   ├── RateLimitProperties.java         # app.rate-limit.*
│   ├── RequestTraceContext.java         # MDC + request attribute helpers
│   ├── RequestTracingFilter.java        # Per-request trace initialisation
│   ├── SecurityProperties.java          # app.security.*
│   └── WebConfig.java                   # CORS configuration source
└── exception/
    ├── BadRequestException.java         # → HTTP 400
    ├── GlobalExceptionHandler.java      # Maps all exceptions to ApiErrorResponse
    └── ResourceNotFoundException.java   # → HTTP 404

src/main/resources/
├── application.properties               # Runtime defaults + env var bindings
├── db/migration/
│   └── V1__create_chat_tables.sql       # Flyway baseline schema
└── static/
    └── index.html                       # Single-file browser UI

src/test/java/...                        # Unit and integration tests
Dockerfile                              # Multi-stage build (Maven → JRE)
docker-compose.yml                      # App + named H2 volume
RAG_Chat_Storage.postman_collection.json
```

---

## Example curl Commands

**Create a session:**

```bash
curl -s -X POST http://localhost:8080/api/v1/sessions \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: change-me' \
  -d '{"userId":"user-123","title":"My first chat"}' | jq .
```

**List sessions:**

```bash
curl -s 'http://localhost:8080/api/v1/sessions?userId=user-123&page=0&size=20' \
  -H 'X-API-Key: change-me' | jq .
```

**Append a USER message:**

```bash
SESSION_ID=<paste-id-from-create-response>

curl -s -X POST "http://localhost:8080/api/v1/sessions/${SESSION_ID}/messages?userId=user-123" \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: change-me' \
  -d '{"sender":"USER","content":"What did the retriever return?"}' | jq .
```

**Append an ASSISTANT message with RAG context:**

```bash
curl -s -X POST "http://localhost:8080/api/v1/sessions/${SESSION_ID}/messages?userId=user-123" \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: change-me' \
  -d '{
    "sender": "ASSISTANT",
    "content": "Based on the retrieved documents, the answer is ...",
    "retrievedContext": "{\"source\":\"kb-1\",\"chunks\":2}"
  }' | jq .
```

**Delete a session (cascades to messages):**

```bash
curl -s -X DELETE "http://localhost:8080/api/v1/sessions/${SESSION_ID}?userId=user-123" \
  -H 'X-API-Key: change-me'
# HTTP 204 No Content
```
