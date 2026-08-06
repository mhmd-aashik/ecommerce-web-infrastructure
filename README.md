# Ecommerce infrastructure

Local Docker Compose stack for the Kafka Shop ecommerce microservices study project.

## Services

| Service | Port(s) | Purpose |
| --- | --- | --- |
| Keycloak | `8080` | Auth (`ecommerce` realm auto-imported) |
| Postgres | `5432` | Shared/local Postgres |
| Order Postgres | `5433` | Order-service database |
| Kafka | `9092` | Event broker |
| Kafka UI | `8085` | Kafka browser UI |
| MailHog | `1025` / `8025` | Local SMTP + inbox UI |

## Start

```bash
docker compose up -d
```

## Keycloak study users

| Username | Password | Roles |
| --- | --- | --- |
| `customer1` | `Customer123!` | customer |
| `admin1` | `Admin123!` | admin, customer |

Keycloak admin console: http://localhost:8080 (`admin` / `admin`)

These credentials are for **local study only**.
