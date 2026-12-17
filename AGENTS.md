# AGENTS.md

Multi-tenant notification and campaign service: Java 21, Spring Boot 3.2, PostgreSQL. A CSV
upload becomes async Email/SMS/Push jobs with rate limiting, retries and a rule engine.

## Before you start

Restate the task in your own words: the goal, the expected output, what is out of scope, and
open questions. Wait for confirmation if anything is unclear.

## Commands

```bash
cd backend
mvn -B verify                       # unit + H2 requirements + Testcontainers PostgreSQL
mvn test -Dtest=RequirementsIT      # printed report of every core requirement
docker build -t notification-platform .
```

## Done means

- `mvn -B verify` and the Docker build pass. CI runs both.
- A behaviour change updates `RequirementsIT` so the printed report proves it.
- Report what passed, what failed and what you did not test.

## Conventions

- A notification must never be sent twice: keep the atomic job claim and the unique
  `campaignId:recipientId` constraint.
- Rules (suppression, do-not-disturb, de-duplication) run before any provider call.
- Schema changes go in a new Flyway file (`V2__...sql`); never edit `V1__init.sql`.

## Needs a human

Schema migrations and changes to retry or rate-limit limits. Open a pull request; do not
merge it yourself.
