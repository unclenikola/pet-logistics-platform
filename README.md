# pet-logistics-platform

Учебный стенд (пет-проект): три микросервиса на Spring Boot + Kafka + Redis + PostgreSQL + ClickHouse.

## Статус

В процессе разработки. Сейчас поднято окружение: PostgreSQL, Redis, Apache Kafka, ClickHouse.

## Планируемая архитектура

- **Notification Service** — идемпотентность через Redis (ключ `device_id + timestamp`), батчи в Kafka для пиковых нагрузок.
- **Reporting Service** — аналитика в ClickHouse, материализованные представления, замер «до/после».
- **Logistics Service** — Kafka Streams, окна, геозоны, событие `geofence-exit`.

## Стек

Java 17, Spring Boot 3, PostgreSQL, Redis, Apache Kafka, ClickHouse, Kafka Streams, Docker, Kubernetes, JUnit 5, Mockito.

## Как запустить

```bash
cp .env.example .env
docker compose up -d