# OneTicket Notifications

Notifications is the Kotlin and Spring Boot service intended to send order confirmation, ticket and refund emails. Business message consumers and email delivery are not implemented yet.

## Layout

- `src/main/kotlin/org/oneticket/notifications/config` contains the clock and request correlation configuration.
- `errors` contains the shared HTTP problem response handler.
- `src/test/kotlin` contains application and HTTP integration tests.
- `docs/notifications_api.yaml` is the milestone 2 OpenAPI draft copied from OneTicket-Main. Its business endpoints describe planned functionality.
- `src/main/resources/application.properties` contains application defaults.

The central [agent instructions](../OneTicket-Main/AGENTS.md) link to the project constraints and ADRs.

## Requirements

- JDK 25
- Docker for integration tests using PostgreSQL Testcontainers
- Docker Compose and the sibling OneTicket-Main repository for the container setup

## Build and test

```powershell
./gradlew.bat test
```

The tests start PostgreSQL with Testcontainers. RabbitMQ is not required by the current tests.

## Configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `SERVER_PORT` | `8083` | HTTP port |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5433/notifications_db` | JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | `notifications` | Database user |
| `SPRING_DATASOURCE_PASSWORD` | None | Database password, required for local startup |
| `SPRING_RABBITMQ_HOST` | `localhost` | RabbitMQ host |
| `SPRING_RABBITMQ_PORT` | `5672` | RabbitMQ port |
| `SPRING_RABBITMQ_USERNAME` | `guest` | RabbitMQ user |
| `SPRING_RABBITMQ_PASSWORD` | `guest` | RabbitMQ password |

## Run with Docker Compose

From the sibling OneTicket-Main repository:

```powershell
docker compose -f compose.yaml -f compose.local.yaml up --build notifications
```

To follow the logs:

```powershell
docker compose -f compose.yaml -f compose.local.yaml logs -f notifications
```

## Run on the host

Provide a reachable PostgreSQL instance and set the datasource password. The central Compose file does not publish the database port to the host. Its database is named `notifications`, so override the default URL if you publish it on port 5433.

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5433/notifications"
$env:SPRING_DATASOURCE_PASSWORD = "<password of the notifications database>"
./gradlew.bat bootRun
```

The default readiness endpoint is `http://localhost:8083/actuator/health/readiness`. Spring Boot does not load the central `.env` file automatically.

## Planned integrations

The milestone 2 design includes asynchronous order, ticket and refund notifications. Message consumers, email delivery, customer lookup and ticket attachment retrieval remain to be implemented. The OpenAPI draft also describes internal email tracking operations that are not available yet.
