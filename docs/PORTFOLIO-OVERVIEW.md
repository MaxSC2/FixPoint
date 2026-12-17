# FixPoint — technical and portfolio overview

## Project context

FixPoint began as an academic web-programming project: build a database-backed website for a computer and electronics repair service. It was then expanded into a multi-role web application with a complete request workflow and supporting service-centre operations.

The project demonstrates practical web engineering: server-side PHP, relational data modelling, role-scoped workflows, security controls, database migrations, automated tests and a reproducible local environment.

It is an academic/portfolio project, not a claim of a production commercial deployment.

## Product model

FixPoint connects three user roles:

| Role | Main responsibilities |
|---|---|
| Customer | Browse services and repair guides, submit a repair request, track progress, communicate with the service centre, book an appointment and leave a review after completion. |
| Technician | Work with assigned requests, record diagnostics and estimates, update repair progress, manage availability and appointments, and maintain a public profile. |
| Administrator | Manage customers, technicians, requests, assignments, services, categories, knowledge-base content, reviews, reputation and service-centre statistics. |

### Core customer journey

~~~mermaid
flowchart TD
    A[Customer has a device problem] --> B[Browse services or repair guides]
    B --> C[Create a repair request]
    C --> D[Administrator assigns a technician]
    D --> E[Technician diagnoses the device]
    E --> F[Estimate is sent to customer]
    F --> G{Customer decision}
    G -->|Approves| H[Repair proceeds]
    G -->|Declines| I[Request is closed or cancelled]
    H --> J[Customer and technician communicate]
    J --> K[Appointment / device handover]
    K --> L[Repair completed]
    L --> M[Customer leaves a review]
~~~

The exact workflow is controlled by server-side rules and request statuses. The diagram is a product-level overview, not a complete state-transition specification.

## Main functional areas

### Request management
- Customer request creation with device details and problem description.
- Request ownership and technician assignment.
- Diagnostics, estimates and customer approval/decline.
- Status history and role-specific views.
- Administrator-created requests on behalf of an existing customer.

### Communication
- Conversation centre connected to repair requests.
- Per-user read state and unread counters.
- Private image attachments with access checks before delivery.
- Internal staff notes are kept separate from customer-visible information.

The conversation list is refreshed through normal page requests; the project does not claim real-time messaging or push delivery.

### Catalogue and knowledge base
- Service categories, searchable service catalogue and service detail pages.
- Administrator management of services and categories.
- Knowledge-base categories, article search, article pages and publishing controls.
- Links from repair guidance to the request-creation flow.

### Appointments
- Technician availability, time slots and personal calendar blocks.
- Customer booking, confirmation, rejection, cancellation and rescheduling.
- Time-zone-aware display with UTC storage.
- Server-side slot validation and transactional booking to prevent conflicting reservations.

### Technician profiles and reputation
- Public technician profiles, specialities and work history.
- Customer reviews associated with completed work.
- Review moderation and reputation calculations.
- A homepage honour board based on technician ratings.

### Administration
- User and role management.
- Request registry, assignment and creation on behalf of a customer.
- Catalogue and knowledge-base management.
- Technician profile and review moderation tools.
- Statistics and content management.

## Architecture

FixPoint uses a server-rendered PHP monolith with an explicit separation of responsibilities.

~~~mermaid
flowchart TD
    Browser[Browser] --> Public[public/index.php]
    Public --> Router[Router and route table]
    Router --> Middleware[Auth / Role / CSRF / Security headers]
    Middleware --> Controller[HTTP Controller]
    Controller --> Service[Business Service]
    Service --> Repository[Repository]
    Repository --> PDO[PDO]
    PDO --> MySQL[(MySQL 8)]
    Controller --> View[View Renderer]
    View --> Response[HTML response]
    Response --> Browser
~~~

### Code boundaries

| Layer | Responsibility |
|---|---|
| public/ | Public document root and front controller. |
| app/Core/ | HTTP primitives, routing, configuration, sessions and view rendering. |
| app/Middleware/ | Authentication, role checks, CSRF and security headers. |
| app/Controllers/ | Translate HTTP requests into application operations. |
| app/Services/ | Business rules and workflow orchestration. |
| app/Repositories/ | SQL and persistence through PDO. |
| app/Views/ | PHP templates and presentation. |
| config/ | Explicit route configuration and application settings. |
| database/migrations/ | Versioned schema changes. |
| database/seeds/ | Local demonstration data. |
| tests/ | Lint, unit, integration and HTTP smoke tests. |

The dependency direction is intentional:
- Controllers do not own SQL queries.
- Services do not render HTML.
- Repositories do not decide which user is allowed to perform an action.
- Views do not access PDO or perform business mutations.
- Authorization and validation are enforced on the server, not only through hidden UI controls.

## Engineering decisions worth discussing

### 1. Role-scoped access
A customer must only see their own requests; a technician must only work with assigned requests; administrators have broader operational access. Access is checked on the server and repeated at service boundaries where appropriate. Hiding a link is not treated as an authorization mechanism.

### 2. Transactional state changes
Request state changes and their history are persisted together. Appointment booking validates availability inside a transaction and uses database locking so two concurrent booking attempts cannot silently reserve the same slot.

### 3. Time-zone handling
Appointment instants are stored in UTC. Availability is evaluated against the technician's schedule and existing appointments, while dates and times are presented in the configured local time zone.

### 4. Private file delivery
Uploaded attachments are stored outside the public document root. Files are delivered through an authenticated route that checks whether the current user is allowed to access the related request.

### 5. Reproducible schema and tests
Database structure is advanced through migrations. The integration test runner requires a database whose name ends in _test before it can run destructive test setup; it must not be pointed at a working database.

## Technology stack

- PHP 8.3+
- MySQL 8 / InnoDB / utf8mb4
- PDO with native prepared statements
- HTML5, CSS3 and vanilla JavaScript
- Docker Compose
- GitHub Actions

No full-stack PHP framework is used. The application uses a small custom server-side architecture to make request handling, persistence and business rules explicit.

## Verification evidence

The release PR reported the following integration-branch checks:

- PHP lint: 198 files.
- Automated tests: 262 passed, 0 failed.
- Assertions: 2,905.
- HTTP smoke checks: 30/30.
- Docker Compose runtime: passed in GitHub Actions.

After the release was merged into main, GitHub Actions run [50114242236](https://github.com/MaxSC2/FixPoint/actions/runs/50114242236) also completed successfully on the merge commit. Both the PHP/MySQL job and Docker Compose runtime job passed.

These are automated CI results. They do not replace a fresh manual browser review on every device size.

## Scope boundaries

The repository provides a reproducible local demonstration through Docker Compose. A public production deployment is not claimed here.

The project does not currently claim:
- online payment processing;
- spare-parts inventory and supplier integrations;
- courier or delivery logistics;
- SMS, WhatsApp or other external messaging integrations;
- native Android/iOS applications;
- real-time chat or push notifications.

The repository does not contain an open-source license. The Composer package metadata marks the project as proprietary; reuse should not be assumed to be permitted.

## Useful discussion topics for an interview

1. Why was a server-rendered PHP monolith chosen instead of a framework or SPA?
2. How are role checks and request ownership enforced when a user manually changes a URL?
3. How does the appointment service handle two customers trying to book the same slot?
4. Why are attachments stored outside the public document root?
5. How are database changes and integration tests kept reproducible?

The best demonstration is a complete request lifecycle across the customer, technician and administrator roles, followed by the appointment and review flows.
