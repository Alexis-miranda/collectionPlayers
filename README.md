# CollectionPlayers

<p align="center">
  <img src="https://alexis-portfolio-lovat.vercel.app/projects/football-championship.svg" alt="Football Championship Platform cover" width="100%" />
</p>

A Java backend project built with Spring Boot, exploring a football-domain platform through REST APIs and microservice-oriented design. The repository currently contains services for players, teams and player statistics, alongside early foundations for match management.

> **Project status:** In development. The player, team and statistics services contain REST/JPA implementations. Match and championship capabilities are not yet complete. This README describes the code currently present on the `master` branch.

## Overview

The project is organised around independently structured Spring Boot applications:

| Module | Responsibility | Current implementation |
|---|---|---|
| `msvc-jugadores` | Player profiles and CRUD operations | REST API, Spring Data JPA, PostgreSQL |
| `msvc-equipos` | Team management and squad membership | REST API, Spring Data JPA, PostgreSQL; communicates with Players using OpenFeign |
| `msvc-estadistica` | Player performance statistics | REST API, Spring Data JPA, MySQL |
| `msvc-partidos` | Match management foundation | Maven/application scaffold; business API is not implemented yet |
| `msvc-campeonatos` | Championship management foundation | Initial Spring Boot application scaffold; not currently included in the root Maven reactor |

The main implemented workflow is team management with player association. The Teams service calls the Players service for operations such as assigning, creating and removing players from a team.

## Architecture

The current codebase is evolving towards a football competition platform. The diagram below distinguishes implemented service interactions from future capabilities.

```mermaid
flowchart LR
    Client[API Client]
    Teams[Teams Service]
    Players[Players Service]
    Stats[Statistics Service]
    Matches[Matches - planned]
    Championships[Championships - planned]

    PGTeams[(PostgreSQL)]
    PGPlayers[(PostgreSQL)]
    MySQL[(MySQL)]

    Client --> Teams
    Client --> Players
    Client --> Stats
    Teams -->|REST / OpenFeign| Players
    Teams --> PGTeams
    Players --> PGPlayers
    Stats --> MySQL
    Matches -. future integration .-> Championships
```

Each implemented service uses its own persistence configuration. The current repository still contains some early-stage design and configuration choices; the architecture is not yet a fully isolated or production-ready microservices platform.

## Main capabilities

### Players
- List players and retrieve a player by ID.
- Create, update and delete player records.
- Validate player request data.
- Persist player data in PostgreSQL.

### Teams
- List teams and retrieve team details.
- Create, update and delete teams.
- Manage team-player associations.
- Assign an existing player to a team.
- Create a player through the team workflow.
- Remove a player from a team.
- Communicate with the Players service through OpenFeign.

### Statistics
- List and retrieve player statistics.
- Create and update statistics records.
- Store statistics in MySQL.

The Matches and Championships modules are foundations for future development; their domain workflows and APIs should not be considered available yet.

## Technology stack

- **Java 17**
- **Spring Boot 3.4.4** (configured in the root parent and some service modules)
- Spring Web
- Spring Data JPA / Hibernate
- Jakarta Bean Validation
- Spring Cloud OpenFeign (used by Players/Teams-related modules)
- PostgreSQL
- MySQL
- Maven multi-module build
- Docker (a Dockerfile is currently present for the Players service)
- Postman for API exploration

The repository is in an incremental modernization phase. Some modules currently declare their own Maven parent and dependency configuration, so the build structure is not yet fully unified.

## API overview

The controllers currently expose these route patterns. Exact base URLs and ports depend on each service's `application.properties` configuration.

### Players service

| Method | Route | Description |
|---|---|---|
| GET | `/` | List players |
| GET | `/{id}` | Get a player |
| POST | `/` | Create a player |
| PUT | `/{id}` | Update a player |
| DELETE | `/{id}` | Delete a player |

### Teams service

| Method | Route | Description |
|---|---|---|
| GET | `/` | List teams |
| GET | `/{id}` | Get a team and its players |
| POST | `/` | Create a team |
| PUT | `/{id}` | Update a team |
| DELETE | `/{id}` | Delete a team |
| PUT | `/asignar-jugador/{equipoId}` | Assign an existing player |
| POST | `/crear-jugador/{equipoId}` | Create a player through the team workflow |
| DELETE | `/eliminar-jugador/{equipoId}` | Remove a player from a team |
| DELETE | `/eliminar-equipo-jugador/{id}` | Remove a team-player association |

### Statistics service

| Method | Route | Description |
|---|---|---|
| GET | `/` | List statistics |
| GET | `/{id}` | Get a statistics record |
| POST | `/` | Create a statistics record |
| PUT | `/{id}` | Update a statistics record |

These routes reflect the current controller mappings, not a final versioned API contract.

## Local development

### Prerequisites

- JDK 17
- Maven
- PostgreSQL for Players and Teams
- MySQL for Statistics

### Build

From the repository root:

```bash
mvn clean install
```

Run an individual service from its module directory:

```bash
cd msvc-jugadores
mvn spring-boot:run
```

Repeat with `msvc-equipos` or `msvc-estadistica` to start the other implemented services. Configure the relevant database connection and service URL in each module's `src/main/resources/application.properties` before running it.

The root Maven reactor currently lists Players, Teams, Statistics and Matches. The Championships folder is present in the repository but is not listed as a root reactor module. Check each module's POM before assuming a root-level build packages every folder.

## Configuration and security

Database connection settings are currently configured in service-level properties files. Before running the applications, review and replace local connection settings with values appropriate for your environment.

- Do not commit database passwords, API keys or other credentials.
- Prefer environment variables or a local, ignored configuration file for secrets.
- If sharing configuration examples, use placeholders rather than real credentials.
- Configure the Teams-to-Players service URL to match the address where the Players service is running.

## Roadmap

Potential next steps for the project:

- [ ] Unify the Maven parent and module structure.
- [ ] Standardise application configuration and externalise credentials.
- [ ] Complete the Matches service and its domain model.
- [ ] Integrate the Championships module into the build when it is ready.
- [ ] Define consistent API DTOs, validation and error responses.
- [ ] Expand automated unit and integration test coverage.
- [ ] Add reproducible local infrastructure with Docker Compose.
- [ ] Add database migrations and API documentation.
- [ ] Improve service health checks, logging and observability.

## Repository structure

```text
.
├── msvc-jugadores/       # Player REST API (PostgreSQL)
├── msvc-equipos/         # Team REST API (PostgreSQL)
├── msvc-estadistica/     # Player statistics API (MySQL)
├── msvc-partidos/        # Match service foundation
├── msvc-campeonatos/     # Championship service foundation
├── src/                  # Root Spring Boot application
└── pom.xml               # Root Maven parent and reactor
```

---

This is a learning and portfolio project focused on backend development, REST API design, relational persistence and service-to-service communication. Features and architectural improvements are introduced incrementally and documented according to their implementation status.
