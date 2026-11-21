<div align="center">

  <img src="https://alexis-portfolio-lovat.vercel.app/projects/football-championship.svg" alt="CollectionPlayers — Football Championship Platform" width="100%" />

  <h1>CollectionPlayers</h1>
  <p><strong>A football platform built with Java and Spring Boot</strong></p>
  <p>Managing players, teams and statistics through RESTful services.</p>

  <p>
    <img src="https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white" alt="Java 17" />
    <img src="https://img.shields.io/badge/Spring_Boot-3.4.4-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 3.4.4" />
    <img src="https://img.shields.io/badge/Maven-Multi--module-C71A36?logo=apachemaven&logoColor=white" alt="Maven multi-module" />
    <img src="https://img.shields.io/badge/Architecture-Microservices-2563EB" alt="Microservices architecture" />
    <img src="https://img.shields.io/badge/Status-In_Development-orange" alt="In development" />
  </p>

</div>

---

## About

**CollectionPlayers** is a backend portfolio project built around football-domain management. It explores REST API development, relational persistence and communication between Spring Boot services.

The current implementation focuses on three capabilities:

- **Players** — player profiles and CRUD operations.
- **Teams** — team management and squad membership.
- **Statistics** — player performance records.

Match and championship management are part of the project's direction, but are not yet complete in this branch.

## Services

| Module | What it does | Persistence / integration |
|:--|:--|:--|
| `msvc-jugadores` | Create, list, update and delete players | PostgreSQL |
| `msvc-equipos` | Manage teams and player associations | PostgreSQL · OpenFeign client to Players |
| `msvc-estadistica` | Manage player statistics | MySQL |
| `msvc-partidos` | Match service foundation | Not implemented as a business API |
| `msvc-campeonatos` | Championship service foundation | Initial application scaffold |

## Architecture at a glance

```mermaid
flowchart LR
    Client[API Client]
    Teams[Teams Service]
    Players[Players Service]
    Stats[Statistics Service]

    PGTeams[(PostgreSQL)]
    PGPlayers[(PostgreSQL)]
    MySQL[(MySQL)]

    Client --> Teams
    Client --> Players
    Client --> Stats
    Teams -->|OpenFeign / HTTP| Players
    Teams --> PGTeams
    Players --> PGPlayers
    Stats --> MySQL
```

Each implemented service has its own application and persistence configuration. The Teams service communicates with Players for squad-related workflows.

## Tech stack

<div align="center">

| Backend | Data | Tooling |
|:--|:--|:--|
| Java 17 | PostgreSQL | Maven |
| Spring Boot 3.4.4 | MySQL | Docker (Players Dockerfile) |
| Spring Web | Spring Data JPA | Postman |
| Jakarta Validation | Hibernate | OpenFeign |

</div>

## API overview

The following endpoints are mapped in the current controllers. The services use the configured ports shown below; database connectivity must be configured locally.

<details>
<summary><strong>Players</strong> · port 8005</summary>

| Method | Endpoint | Description |
|:--:|:--|:--|
| `GET` | `/` | List players |
| `GET` | `/{id}` | Get a player |
| `POST` | `/` | Create a player |
| `PUT` | `/{id}` | Update a player |
| `DELETE` | `/{id}` | Delete a player |

</details>

<details>
<summary><strong>Teams</strong> · port 8006</summary>

| Method | Endpoint | Description |
|:--:|:--|:--|
| `GET` | `/` | List teams |
| `GET` | `/{id}` | Get a team with its players |
| `POST` | `/` | Create a team |
| `PUT` | `/{id}` | Update a team |
| `DELETE` | `/{id}` | Delete a team |
| `PUT` | `/asignar-jugador/{equipoId}` | Assign a player |
| `POST` | `/crear-jugador/{equipoId}` | Create a player through the team workflow |
| `DELETE` | `/eliminar-jugador/{equipoId}` | Remove a player from a team |
| `DELETE` | `/eliminar-equipo-jugador/{id}` | Remove a team-player association |

</details>

<details>
<summary><strong>Statistics</strong> · port 8007</summary>

| Method | Endpoint | Description |
|:--:|:--|:--|
| `GET` | `/` | List statistics |
| `GET` | `/{id}` | Get a statistics record |
| `POST` | `/` | Create a statistics record |
| `PUT` | `/{id}` | Update a statistics record |

</details>

## Run locally

### Requirements

- JDK 17
- Maven
- PostgreSQL for Players and Teams
- MySQL for Statistics

### Build the root Maven reactor

From the repository root:

```bash
mvn clean install
```

### Start a service

For example, to start Players:

```bash
cd msvc-jugadores
mvn spring-boot:run
```

You can use the same command from `msvc-equipos` or `msvc-estadistica` to start those services. Start and configure the required database first.

> [!IMPORTANT]
> Database settings currently live in each service's `application.properties`. Review them before running the project. Do not commit real credentials; move local secrets to environment-based configuration before sharing or deploying the application.

## Project roadmap

The project is evolving incrementally. The next improvements include:

- [ ] Unify the Maven parent and module configuration.
- [ ] Externalise database credentials and service URLs.
- [ ] Complete the Matches domain and REST API.
- [ ] Integrate and develop the Championships module.
- [ ] Introduce consistent DTOs and API error responses.
- [ ] Expand unit and integration test coverage.
- [ ] Add Docker Compose for the local development environment.
- [ ] Add database migrations and API documentation.
- [ ] Improve health checks, logging and observability.

## Repository layout

```text
collectionPlayers/
├── msvc-jugadores/       # Players REST service
├── msvc-equipos/         # Teams REST service
├── msvc-estadistica/     # Statistics REST service
├── msvc-partidos/        # Matches foundation
├── msvc-campeonatos/     # Championships foundation
├── src/                  # Root Spring Boot application
└── pom.xml               # Root Maven parent and reactor
```

---

<div align="center">
  <sub>Built as a backend learning and portfolio project · Java · Spring Boot · REST APIs</sub>
</div>
