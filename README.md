# Workflow Approval Platform

A Golang-based banking backend proof of concept that demonstrates a **maker-checker approval workflow** for account nominee and beneficiary changes. The application uses role-based policy checks to separate the user who initiates a change (maker) from the authorized user who approves or rejects it (checker).

> **Project status:** Proof of concept (POC). This repository demonstrates selected banking workflows and backend design concepts; it is not a complete production banking system.

## Key capabilities implemented

- **User registration and login** with password hashing and JWT-based authentication.
- **Role- and policy-based access control** using Gin middleware.
- **Maker-checker approval requests** for the currently implemented account nominee and account beneficiary operations.
- **Checker validation:** a maker cannot approve their own request; only the configured checker roles and matching approval policies can decide a pending request.
- **Approval and rejection:** approval invokes the corresponding operation executor; rejection requires a reason.
- **Account, nominee and beneficiary APIs**, including account-to-nominee and account-to-beneficiary mappings.
- **MongoDB persistence** for application entities and approval requests.
- **Redis integration** for cache-related functionality and ownership lookups.
- **Kafka event publishing and consumers** for nominee and beneficiary events.
- **Structured logging**, request IDs, recovery middleware and centralized response helpers.
- **Swagger API documentation** generated with Swaggo.

## Tenant-aware approval model

The project demonstrates an approval capability that can be used by different transaction-oriented applications. The maker-checker pattern is not inherently limited to banking: a consuming system can submit an operation for approval, and an authorized checker can review the request before the corresponding operation is executed.

In the current POC, the implemented operation examples relate to account nominee and beneficiary changes. Broader use across other transaction types is the platform's intended direction; additional transaction adapters, tenant configuration and policy rules would be needed as those use cases are introduced.

## Technology stack

| Area | Technologies |
|---|---|
| Language | Go |
| HTTP framework | Gin |
| Authentication | JWT, bcrypt password hashing |
| Authorization | Role- and policy-based middleware |
| Primary database | MongoDB |
| Cache | Redis |
| Messaging | Apache Kafka (`kafka-go`) |
| API documentation | Swagger / Swaggo |
| Logging | Uber Zap |
| Local development | Docker, Docker Compose |

## Architecture

The codebase follows a layered structure. HTTP handlers receive requests and delegate business operations to services. Services use repository interfaces/implementations for persistence and invoke executors when an approval is accepted.

```text
Client
  |
  v
Gin HTTP Router
  |
  +--> Request ID / Logger / Recovery middleware
  |
  +--> JWT Authentication middleware
  |
  +--> Role-policy authorization middleware
  |
  v
Handlers
  |
  v
Services
  |
  +--> Approval Service
  |      |
  |      +--> Approval Repository ----> MongoDB
  |      |
  |      +--> Operation Executors
  |                |
  |                +--> Nominee / Beneficiary repositories
  |                +--> Kafka producers
  |
  +--> Domain Repositories -----------> MongoDB
  |
  +--> Redis Repository --------------> Redis

Kafka topics
  |
  +--> Nominee / Beneficiary consumers
```

### Maker-checker flow

1. An authenticated maker submits an account nominee or beneficiary change.
2. The application creates an approval request with `PENDING` status and records the maker in its audit metadata.
3. An authorized checker retrieves pending approval requests.
4. The checker approves or rejects the request.
5. On approval, the approval service validates the request and invokes the executor associated with the entity and action.
6. The approval request is updated with its final status and checker audit details. Rejection records the supplied reason.

The service checks that the request is still pending, prevents the maker from approving their own request, validates the checker role and required policy, and rejects unsupported actions.

## Project structure

```text
.
├── cmd/
│   └── main.go                  # Application entry point
├── constants/                   # Roles, permissions, policies and statuses
├── docs/                        # Generated Swagger documentation
├── internal/
│   ├── approval/
│   │   ├── interfaces/          # Approval service/repository contracts
│   │   ├── model/               # Approval request model and payloads
│   │   ├── policy/              # Entity-to-approval-policy mapping
│   │   ├── repository/           # Approval request persistence
│   │   └── service/              # Maker-checker business logic
│   ├── config/                  # Application, MongoDB and Redis configuration
│   ├── dto/                     # Request/response data transfer objects
│   ├── executors/                # Approved operation executors
│   ├── handlers/                 # HTTP handlers
│   ├── kafka/                    # Kafka producers, consumers and events
│   ├── middlewares/              # Authentication, authorization and logging
│   ├── models/                   # Domain models
│   ├── repositories/             # MongoDB and Redis repositories
│   ├── requestctx/               # Request and authentication context
│   ├── routes/                   # Route registration and dependency wiring
│   ├── services/                 # Domain services
│   └── validators/                # Domain validation
├── pkg/
│   ├── logger/                   # Logger initialization
│   └── utils/                    # JWT, password, response and policy helpers
├── Dockerfile.Dev
├── docker-compose.dev.yml
├── docker-compose.kafka.yml
├── go.mod
└── go.sum
```

## Prerequisites

- Go version matching the `go` directive in `go.mod` (currently Go 1.25.5).
- Docker and Docker Compose for the containerized local setup.
- MongoDB and Redis.
- Kafka for the event producer/consumer functionality.

## Configuration

The application reads configuration from environment variables and can load a local `.env` file.

| Variable | Default | Description |
|---|---|---|
| `APP_ENV` | `development` | Application environment |
| `APP_NAME` | `Banking Application` | Application name used in logging |
| `APP_PORT` | `8080` | HTTP server port |
| `DB_HOST` | `localhost` | MongoDB host |
| `DB_PORT` | `27017` | MongoDB port |
| `DB_NAME` | `test` | MongoDB database name |
| `REDIS_HOST` | `localhost` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |
| `JWT_SECRET` | `secret` | Secret used to sign JWTs |

For local development, create a `.env` file or export the variables in your shell. Use a strong, private `JWT_SECRET`; do not commit real secrets.

Example `.env`:

```dotenv
APP_ENV=development
APP_NAME=Workflow-Approval-Platform
APP_PORT=8080
DB_HOST=localhost
DB_PORT=27017
DB_NAME=banking
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_SECRET=replace-with-a-long-random-local-secret
```

## Run locally

1. Start MongoDB and Redis. If they are installed locally, ensure they are listening on the configured host and ports.
2. Start Kafka separately if you want to use the event producer/consumer functionality. The current Kafka producer and consumer configuration uses `kafka:9092`; when running the Go application directly on your host, adjust that broker address for your local Kafka listener.
3. Download dependencies and start the API:

```bash
go mod download
go run ./cmd/main.go
```

The API listens on `http://localhost:8080` by default.

## Run with Docker Compose

The development compose file starts MongoDB, Redis and the backend:

```bash
docker compose -f docker-compose.dev.yml up --build
```

The Kafka broker is defined in a separate compose file. To start it as well:

```bash
docker compose -f docker-compose.kafka.yml up -d
```

The application currently expects the Kafka broker hostname `kafka` on port `9092`. The compose files are separate, so ensure the backend and Kafka containers share a Docker network and that Kafka is ready before relying on event processing. The development compose file sets sample environment values; replace secrets for any non-local environment.

To stop the development stack:

```bash
docker compose -f docker-compose.dev.yml down
docker compose -f docker-compose.kafka.yml down
```

## API overview

All application routes are registered under `/api`. Protected routes require a JWT in the header:

```http
Authorization: Bearer <token>
```

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register a user | No |
| `POST` | `/api/auth/login` | Log in and receive a JWT | No |

### Accounts

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/accounts/` | Create an account |
| `GET` | `/api/accounts/:accountNumber` | Get an account |
| `PUT` | `/api/accounts/:accountNumber` | Update an account |
| `DELETE` | `/api/accounts/:accountNumber` | Delete an account |

### Nominees

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/nominees/` | Create a nominee |
| `GET` | `/api/nominees/` | List nominees |
| `GET` | `/api/nominees/:nomineeId` | Get a nominee |
| `PUT` | `/api/nominees/:nomineeId` | Update a nominee |
| `DELETE` | `/api/nominees/:nomineeId` | Delete a nominee |

### Account nominee mappings

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/accounts/:accountNumber/nominees` | Submit an account nominee mapping operation |
| `GET` | `/api/accounts/:accountNumber/nominees` | List nominees mapped to an account |
| `PUT` | `/api/accounts/:accountNumber/nominees/:mappingId` | Submit an account nominee mapping update |
| `DELETE` | `/api/accounts/:accountNumber/nominees/:mappingId` | Submit an account nominee mapping deletion |

### Beneficiaries

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/beneficiaries/` | Create a beneficiary |
| `GET` | `/api/beneficiaries/` | List beneficiaries |
| `GET` | `/api/beneficiaries/:beneficiaryId` | Get a beneficiary |
| `PUT` | `/api/beneficiaries/:beneficiaryId` | Update a beneficiary |
| `DELETE` | `/api/beneficiaries/:beneficiaryId` | Delete a beneficiary |

### Account beneficiary mappings

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/accounts/:accountNumber/beneficiaries` | Submit an account beneficiary mapping operation |
| `GET` | `/api/accounts/:accountNumber/beneficiaries` | List beneficiaries mapped to an account |
| `PUT` | `/api/accounts/:accountNumber/beneficiaries/:mappingId` | Submit an account beneficiary mapping update |
| `DELETE` | `/api/accounts/:accountNumber/beneficiaries/:mappingId` | Submit an account beneficiary mapping deletion |

### Approval requests

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/approval-requests/` | List approval requests; supports optional `entity` and `status` query filters |
| `GET` | `/api/approval-requests/:requestID` | Get an approval request |
| `PUT` | `/api/approval-requests/:requestID/approve` | Approve a pending request |
| `PUT` | `/api/approval-requests/:requestID/reject` | Reject a pending request; requires a reason in the JSON body |

Example rejection body:

```json
{
  "reason": "Supporting information is incomplete"
}
```

The exact authorization policy required depends on the route and the role-policy configuration. See `constants/` and `pkg/utils/role_policies.go`.

## API documentation

Swagger UI is registered at:

```text
http://localhost:8080/swagger/index.html
```

The generated Swagger files are located in `docs/`.

## Testing

Run the Go test command from the repository root:

```bash
go test ./...
```

The repository currently contains no committed `*_test.go` files, so automated test coverage still needs to be added. MongoDB, Redis and Kafka are required for exercising the corresponding integration paths.

## Design notes

- **Layered organization:** handlers, services, repositories and executors have separate responsibilities.
- **Repository abstractions:** service code uses interfaces for key approval operations.
- **Approval executor mapping:** approved entity/action combinations are routed to dedicated executors.
- **Request context:** authentication details, request IDs and logger context are propagated through request handling.
- **Policy-based authorization:** route middleware checks role policies, while the approval service performs additional maker-checker checks.

## Future improvements

The following are potential next steps, not claims about functionality already completed:

- Add unit and integration tests for approval, authorization and executor flows.
- Make approval status updates atomic to protect against concurrent checker decisions.
- Add pagination and sorting to approval-request listing.
- Add Kafka readiness/health checks, graceful consumer shutdown and retry/dead-letter handling.
- Add environment-specific configuration validation and remove insecure development defaults.
- Add CI checks for formatting, linting, tests and build verification.
- Add API examples and sequence diagrams for the maker-checker lifecycle.

## Disclaimer

This repository is an educational proof of concept for a tenant-aware approval platform. It demonstrates Go backend development, maker-checker workflows, role/policy authorization, persistence and event-driven integration. Although the current sample operations are account nominee and beneficiary changes, the platform concept is intended to be reusable by different transaction systems. It is not a production-ready approval service and should not be used to authorize real financial or business transactions without further security, reliability, isolation and operational work.
