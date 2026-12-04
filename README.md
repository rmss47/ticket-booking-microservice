# Ticket Booking Platform — Spring Boot Microservices

A small event-ticketing backend built as a set of independently running Spring Boot services. I put this project together to explore the parts of a microservices system that are easy to overlook in a single application: service boundaries, synchronous service calls, asynchronous events, API routing, authentication, and keeping inventory in sync.

The idea is straightforward: a customer books tickets for an event, the booking service checks availability, and a booking event is sent through Kafka. The order service listens for that event, records the order, and asks the inventory service to reduce the available capacity.

This repository is intentionally focused on the backend. There is no frontend included.

## What it includes

- **API Gateway** — one entry point for the APIs, with routes to the backend services, JWT validation, and a circuit-breaker fallback for booking requests.
- **Inventory Service** — exposes event and venue inventory and updates event capacity.
- **Booking Service** — validates a booking against the customer and event inventory, calculates the total, and publishes a booking event to Kafka.
- **Order Service** — consumes booking events, persists orders, and updates inventory after processing.
- **MySQL** — stores customer, event, venue, and order data.
- **Kafka** — carries booking events from the booking service to the order service.
- **Keycloak** — provides the identity provider used by the gateway to validate JWTs.
- **OpenAPI / Swagger UI** — API documentation for the services, aggregated through the gateway.

## Architecture

```mermaid
flowchart LR
    Client[Client] --> Gateway[API Gateway :8090]
    Gateway --> Booking[Booking Service :8081]
    Gateway --> Inventory[Inventory Service :8080]
    Booking --> MySQL[(MySQL)]
    Inventory --> MySQL
    Booking -->|booking event| Kafka[(Kafka)]
    Kafka --> Order[Order Service :8082]
    Order --> MySQL
    Order -->|reduce capacity| Inventory
    Keycloak[Keycloak :8091] -->|JWT keys / issuer| Gateway
```

### Booking flow

1. A client sends a booking request to the API Gateway.
2. The gateway forwards it to the Booking Service.
3. The Booking Service checks that the customer exists.
4. It calls the Inventory Service to retrieve the event's available capacity and ticket price.
5. If enough tickets are available, the service calculates the total and publishes a `BookingEvent` to the `booking` Kafka topic.
6. The Order Service consumes that event and saves an order.
7. The Order Service calls the Inventory Service to subtract the booked ticket count.

The booking API responds after the event is sent to Kafka. Order creation and inventory reduction happen asynchronously in the consumer. That distinction is worth keeping in mind when trying the project locally.

## Technology

| Area | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.0.9 |
| Service communication | Spring Cloud Gateway Server MVC, Spring `RestTemplate` |
| Messaging | Apache Kafka |
| Persistence | Spring Data JPA, MySQL 8 |
| Authentication | Spring Security Resource Server, Keycloak |
| Resilience | Resilience4j circuit breaker |
| API documentation | Springdoc OpenAPI 3 |
| Local infrastructure | Docker Compose |
| Build | Maven |

Each service has its own Maven project and can be built independently. The services share the same Java and Spring Boot baseline, but they are not packaged as one deployable application.

## Repository layout

```text
.
├── apigateway/
│   ├── src/main/java/com/ms/apigateway/
│   └── pom.xml
├── bookingservice/
│   ├── src/main/java/com/ms/bookingservice/
│   └── pom.xml
├── inventoryservice/
│   ├── docker/
│   ├── docker-compose.yml
│   ├── src/main/java/com/ms/inventoryservice/
│   └── pom.xml
├── orderservice/
│   ├── src/main/java/com/ms/orderservice/
│   ├── src/main/java/com/ms/bookingservice/event/
│   └── pom.xml
└── README.md
```

`BookingEvent` is a small event contract used by both the Booking Service and Order Service. Each service keeps its own copy so that the services remain independently buildable; the package name is kept consistent on both sides for Kafka JSON type mapping.

## Requirements

Install the following before running the services:

- JDK 25
- Docker Desktop or Docker Engine with the Docker Compose plugin
- Git
- A terminal (PowerShell, Windows Terminal, macOS Terminal, or a Linux shell)

Maven Wrapper scripts and their configuration are included in each service. You do not need a separate Maven installation. The first wrapper run downloads Maven 3.9.9, and the first build downloads the required dependencies, so an internet connection is needed.

Check your Java installation:

```bash
java -version
```

It should report Java 25.

## Running locally

### 1. Start the supporting infrastructure

The Docker Compose file is in the `inventoryservice` directory:

```bash
cd inventoryservice
docker compose up -d
```

This compose file starts MySQL, Zookeeper, Kafka, Kafka UI, Schema Registry, and Keycloak with its database.

Useful local endpoints:

| Component | Address |
|---|---|
| MySQL | `localhost:3306` |
| Kafka broker | `localhost:9092` |
| Kafka UI | `http://localhost:8084` |
| Schema Registry | `http://localhost:8083` |
| Keycloak | `http://localhost:8091` |

The compose configuration imports the Keycloak realm from `inventoryservice/docker/keycloak/realms/`. The development credentials and service connection values in this repository are for local learning only. Change them before using this project in any shared or production environment.

> **Local infrastructure note:** the compose file and the service configuration are a development setup, not a production deployment. In particular, review the Keycloak database settings, health checks, secrets, Kafka listener configuration, and persistent volumes before relying on it outside a local machine.

### 2. Build the services

Open a separate terminal for each command, or run them one after another:

```bash
cd apigateway
./mvnw clean verify
```

```bash
cd bookingservice
./mvnw clean verify
```

```bash
cd inventoryservice
./mvnw clean verify
```

```bash
cd orderservice
./mvnw clean verify
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

### 3. Start the services

Start the services in separate terminals. Start Inventory first because Booking and Order call it.

```bash
cd inventoryservice
./mvnw spring-boot:run
```

```bash
cd bookingservice
./mvnw spring-boot:run
```

```bash
cd orderservice
./mvnw spring-boot:run
```

```bash
cd apigateway
./mvnw spring-boot:run
```

Default application ports:

| Service | Port |
|---|---:|
| Inventory Service | `8080` |
| Booking Service | `8081` |
| Order Service | `8082` |
| API Gateway | `8090` |
| Keycloak | `8091` |

The application properties currently point to local infrastructure and use development defaults. If your local ports, credentials, or Keycloak realm differ, update the relevant `application.properties` files before starting the applications.

## API documentation

Once the services are running, the Swagger UI is available at the gateway:

- Gateway Swagger UI: `http://localhost:8090/swagger-ui.html`
- Inventory API docs: `http://localhost:8090/docs/inventoryservice/v3/api-docs`
- Booking API docs: `http://localhost:8090/docs/bookingservice/v3/api-docs`

The service-level OpenAPI endpoints are also configured on the individual services:

- Inventory: `http://localhost:8080/swagger-ui.html`
- Booking: `http://localhost:8081/swagger-ui.html`

## Main API routes

The gateway currently defines routes for inventory and booking:

| Method | Gateway route | Purpose |
|---|---|---|
| `POST` | `/api/v1/booking` | Submit a ticket booking |
| `GET` | `/api/v1/inventory/venue/{venueId}` | Read venue information |
| `GET` | `/api/v1/inventory/event/{eventId}` | Read a specific event's inventory |

The Inventory Service also exposes `GET /api/v1/inventory/events` and `PUT /api/v1/inventory/event/{eventId}/capacity/{capacity}` directly on port `8080`; those two operations are not currently routed through the gateway. The exact request and response fields are defined in the request/response classes and controllers under each service's `src/main/java` directory. The gateway is configured as an OAuth2 Resource Server, so protected requests need a JWT issued by the configured Keycloak realm. Swagger and API-doc routes are excluded from authentication by the gateway configuration.

## Configuration

Configuration is kept in each service's `src/main/resources/application.properties` file.

At a minimum, check these values if your local setup is different:

- MySQL JDBC URL, username, and password
- Kafka bootstrap server
- Inventory service base URL
- Keycloak issuer and JWK Set URL
- Service ports

Do not commit real credentials, private keys, or production connection strings. For a real deployment, move secrets to environment variables or a secret manager and use environment-specific configuration.

## A few implementation notes

- The services are separate Maven projects; build and run them from their own directories.
- Booking uses a synchronous HTTP call to check inventory before accepting a booking.
- Kafka is used for the follow-up order workflow rather than making the booking request wait for order persistence.
- The gateway's booking route includes a circuit breaker and a simple `503 Service Unavailable` fallback.
- The database schema is supplied through the MySQL initialization SQL and the inventory service's Flyway dependencies. Review the SQL and migration configuration if you change the data model.
- The project is a learning/demo codebase. It does not yet include production-grade concerns such as distributed transactions, an outbox pattern, idempotent event processing, centralized secret management, container images for every service, or comprehensive integration tests.

## Stopping the infrastructure

From the `inventoryservice` directory:

```bash
docker compose down
```

To remove the local database volumes as well (this permanently deletes the local MySQL data):

```bash
docker compose down -v
```

## License

See [LICENSE](LICENSE) for the license included with this repository.
