# FixPoint

[Русский](README.md) · [English](README_EN.md)

[![CI](https://github.com/MaxSC2/FixPoint/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/MaxSC2/FixPoint/actions/workflows/ci.yml)

**A web application for managing a computer and electronics repair service centre.**

FixPoint started as an academic web-programming project and grew into a multi-role server-side application. It brings together repair requests, technician workflows, customer communication, appointments, a service catalogue and administrative operations.

The repository demonstrates hands-on work with PHP, MySQL, server-side application architecture, access control, transactions, database migrations and automated testing. It is an academic/portfolio project, not a claim of commercial production use.

## Features

| Area | Implemented functionality |
|---|---|
| Repair requests | Request creation, device and issue details, technician assignment, diagnostics, estimates, customer approval and status history. |
| User roles | Separate customer, technician and administrator workflows and permissions. |
| Chat and attachments | Request-linked conversations, per-user read markers, unread state and private image attachments. |
| Service catalogue | Categories, search, filtering, pagination and service detail pages. |
| Knowledge base | Article categories, search, publishing controls and links from guides to request creation. |
| Appointments | Technician availability, time slots, personal time blocks, booking and appointment management. |
| Profiles and reviews | Public technician profiles, specialities, work history, customer reviews and reputation. |
| Administration | User, request, technician, catalogue, knowledge-base and review management, plus statistics. |

## Technology

- **Backend:** PHP 8.3+, custom server-side architecture without a full-stack PHP framework.
- **Database:** MySQL 8, InnoDB, utf8mb4, PDO and prepared statements.
- **Frontend:** PHP templates, HTML5, CSS3 and vanilla JavaScript.
- **Infrastructure:** Docker Compose, Apache and GitHub Actions.
- **Quality:** PHP lint, unit/integration tests, HTTP smoke tests, migration checks and Docker runtime checks.

## Architecture

The application is a server-rendered monolith with clear responsibility boundaries:

~~~text
Browser
  → public/index.php
  → Router
  → Middleware (Auth, Role, CSRF, SecurityHeaders)
  → Controller
  → Service
  → Repository / PDO
  → MySQL
  → View Renderer
  → HTML response
~~~

Key directories:

| Path | Responsibility |
|---|---|
| app/Core/ | HTTP primitives, routing, configuration, sessions and rendering. |
| app/Controllers/ | HTTP controllers. |
| app/Services/ | Business rules and application workflows. |
| app/Repositories/ | SQL and PDO persistence. |
| app/Middleware/ | Authentication, role checks, CSRF and security headers. |
| app/Views/ | Server-rendered page templates. |
| config/ | Application configuration and route table. |
| database/migrations/ | Versioned database schema changes. |
| database/seeds/ | Local demonstration data. |
| tests/ | Lint, unit/integration and HTTP smoke tests. |

See the [technical and portfolio overview](docs/PORTFOLIO-OVERVIEW.md) for module details, architecture decisions and engineering notes.

## Run locally

Requirements: Docker Engine or Docker Desktop with Docker Compose v2.

1. Clone the repository and open its directory.
2. Create a local environment file:

~~~bash
cp .env.example .env
~~~

3. Change local passwords in .env when needed. Never commit this file.
4. Build and start the application:

~~~bash
docker compose up --build
~~~

- Application: http://localhost:8080
- Health check: http://localhost:8080/health

Stop the containers while preserving data:

~~~bash
docker compose down
~~~

The command below also removes the local database volume:

~~~bash
docker compose down -v
~~~

Do not use the volume-removal command in an environment containing data you need.

## Demo accounts

A clean local database is seeded with demonstration users:

| Role | Email |
|---|---|
| Administrator | admin@fixpoint.test |
| Technician | master.ivanov@fixpoint.test |
| Customer | customer.kovalev@fixpoint.test |

The password is controlled by SEED_PASSWORD in .env. The example environment file uses FixPoint!Dev1. This is for local demonstration only.

## Tests

~~~bash
php tests/lint.php
php tests/run.php
php tests/smoke.php
~~~

Integration tests require a reachable MySQL database. Set the connection variables and APP_ENV=testing. The test database name must end in _test because the runner prepares the schema for the test suite. Never point destructive test setup at a working or demo database.

### Latest release verification

The release validation on the integration branch reported:

- 262 automated tests passed, 0 failed;
- 2,905 assertions;
- PHP lint: 198 files;
- HTTP smoke: 30/30;
- Docker Compose runtime: passed.

After publication, GitHub Actions also passed both jobs on the main merge commit: [CI run 50114242236](https://github.com/MaxSC2/FixPoint/actions/runs/50114242236).

Automated CI does not replace a separate manual browser review.

## Scope and limitations

The repository provides a reproducible local Docker Compose demo. A public production deployment is not claimed.

The project does not currently include online payments, spare-parts inventory, delivery logistics, external SMS/messaging integrations, native mobile apps, real-time chat or push notifications.

## License

No open-source license has been added. The Composer package metadata marks the project as proprietary, so the code should not be assumed to be freely reusable.
