# Docker Node.js MongoDB

> **FR** — API Node.js de profil utilisateur, connectée à MongoDB, orchestrée avec Docker Compose. Démontre la gestion des réseaux Docker, des variables d'environnement et des volumes persistants.
>
> **EN** — Node.js user-profile API backed by MongoDB, orchestrated with Docker Compose. Demonstrates Docker networking, environment variables, and persistent volumes.

![Node.js](https://img.shields.io/badge/Node.js-20-green?logo=nodedotjs)
![MongoDB](https://img.shields.io/badge/MongoDB-latest-green?logo=mongodb)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?logo=docker)

---

## Problem

A multi-container application needs its pieces to find each other, keep data across restarts, and expose an admin view — without any of that being hardcoded to "localhost." Get the networking or the volume wrong and you either lose data on every restart or end up with containers that can't resolve each other by name.

## Solution

A small Express API stores and serves a user profile (read/update, plus a profile picture endpoint) backed by MongoDB. Three containers — the app, MongoDB, and Mongo Express (an admin UI) — are wired together with Docker Compose: a dedicated network for service-name resolution, a named volume so MongoDB data survives container restarts, and credentials passed as environment variables rather than hardcoded in the application.

## Architecture

```mermaid
flowchart LR
    subgraph Network["Docker network"]
        APP["my-app\nNode.js — port 3000"]
        DB[("mongodb\nport 27017")]
        UI["mongo-express\nport 8081"]
    end
    VOL[("mongo-data\nnamed volume")]

    Client -->|"GET /, /get-profile\nPOST /update-profile"| APP
    APP -->|"service-name DNS: mongodb"| DB
    UI -->|"admin UI"| DB
    DB --> VOL
```

## Skills demonstrated

- Docker Compose service networking: containers addressing each other by service name rather than IP or `localhost`
- Data persistence across container restarts via a named volume, as opposed to ephemeral container storage
- Environment-variable-driven configuration (Mongo credentials, connection URL) so the same image runs identically in different environments
- Building and pushing an image to a private registry as part of a repeatable workflow
- Gating container startup order on an actual readiness check (`healthcheck` + `depends_on: condition: service_healthy`), not just container-exists ordering

## Key technical decisions

| Decision | Why |
|---|---|
| Named volume (`mongo-data`) instead of a bind mount | Portable across hosts; Docker manages the storage location rather than depending on a specific host path. |
| Dedicated Compose network instead of the default bridge | Keeps service discovery explicit and scoped to this application's containers. |
| Credentials via environment variables, not hardcoded in `server.js` | The same image can run against different Mongo instances/credentials without a rebuild. |
| `healthcheck` on MongoDB + `depends_on: condition: service_healthy` on the app | Without it, Compose starts `my-app` as soon as the MongoDB *container* exists, not once MongoDB is actually accepting connections — a race condition that intermittently fails the app's first requests. |

## Limitations

- MongoDB credentials are set as plain environment variables in `mongo.yaml` — acceptable for a local/demo setup, not for production (would need a secrets manager or Docker secrets).
- Single-node MongoDB, no replication — this project is about container orchestration, not database availability (see `kubernetes-lke-springboot` for a replicated setup).

## Roadmap

- [ ] Move credentials to a `.env` file (git-ignored) with a committed `.env.example`

---

## FR — Description

- Écriture d'un `Dockerfile` pour l'application Node.js (image `node:20-alpine`)
- Passage des credentials MongoDB via des variables d'environnement Docker
- Connexion des conteneurs via un réseau Docker (`mongo-network`)
- Persistance des données MongoDB avec un volume nommé (`mongo-data`)
- Accès à l'interface d'administration MongoDB Express sur le port 8081
- Build et push de l'image vers un registre privé (Nexus)
- Déploiement multi-conteneurs avec Docker Compose

## EN — Description

- Writing a `Dockerfile` for the Node.js application (`node:20-alpine`)
- Passing MongoDB credentials via Docker environment variables
- Connecting containers via a Docker network (`mongo-network`)
- MongoDB data persistence with a named volume (`mongo-data`)
- Accessing the MongoDB Express admin UI on port 8081
- Building and pushing the image to a private registry (Nexus)
- Multi-container deployment with Docker Compose

---

## Prerequisites

- Docker and Docker Compose

## Usage

```bash
docker compose -f mongo.yaml up
# app:            http://localhost:3000
# mongo-express:  http://localhost:8081
```

## Project Structure

```
.
├── Dockerfile          # Node.js app image (node:20-alpine)
├── mongo.yaml          # Docker Compose (app + MongoDB + Mongo Express)
└── app/
    ├── server.js       # Express API — profile read/update, profile picture
    ├── index.html
    └── package.json
```
