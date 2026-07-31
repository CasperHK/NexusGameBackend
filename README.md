# Nexus Game Backend 🌌

> **The Ultra-High-Performance, Full-Stack, Real-Time 3D Browser Game Backend & Architecture**

---

## 🧭 Architecture Overview

```text
[ Browser Client (Qwik UI + Bevy Wasm) ]
         │ (WebTransport / WebSocket / HTTP)
         ▼
[ API Gateway & Matchmaking (Go Fiber / Rust Axum) ]
         │
         ├──► [ System of Record: PostgreSQL ]
         ├──► [ Reactive Room Cache: DiceDB (In-memory + QWATCH) ]
         └──► [ Distributed State Layer: SpacetimeDB (Reducers / Sync) ]
         │
         ▼ (60Hz Authoritative Game Loop)
[ Game Server Core (Tokio + Bevy ECS + Lightyear) ]

```

---

## 🛠️ Technology Stack & Responsibilities

| Layer / Component | Technology | Role & Responsibility |
| --- | --- | --- |
| **Frontend Shell** | **Qwik** | Zero-hydration, instant-load UI for lobbies, auth, inventory, and menus. Dynamically mounts the 3D Canvas. |
| **Client 3D Engine** | **Bevy (Wasm)** | Compiles to WebAssembly, running directly inside the browser on WebGL2/WebGPU for high-performance rendering. |
| **API & Gateway** | **Go Fiber / Rust Axum / Salvo** | Edge routing, JWT authentication, REST endpoints, and player matchmaking queue distribution. |
| **Lobby & Matchmaking** | [**Nakama**](https://heroiclabs.com/nakama/) | Enterprise-grade server handling authentication, social systems (friends, chat), and player matchmaking queues |
| **Reactive Memory DB** | [**DiceDB**](https://dicedb.io/) | High-performance, multi-threaded in-memory store with query subscriptions (`QWATCH`) for real-time room sessions and leaderboards. |
| **Distributed Sync** | [**SpacetimeDB**](https://spacetimedb.com/) | Cloud-native database hosting server-side logic (Reducers) with instant, automatic WebSocket state replication. |
| **Game Server Core** | **Tokio + Bevy ECS** | The hard-core heartbeat. Asynchronous I/O combined with an Entity Component System running a 60Hz deterministic game loop. |
| **Network & Replication** | **Lightyear** | Manages WebTransport/WebSocket transport, client-side prediction, rollback, and automatic component replication. |
| **Persistent Storage** | **PostgreSQL** | The ultimate System of Record for player profiles, long-term progression, assets, and game session summaries. |

---

## 🚀 Key Features

* **End-to-End Rust Synergy**: Share data structures seamlessly between the server-side Bevy ECS core and the browser-side Wasm client with zero serialization friction.
* **Microsecond-Level Real-Time Sync**: Powered by `Lightyear` and `Tokio`, eliminating traditional polling delays through client-side prediction and differential state replication.
* **Reactive State Management**: Leverages `DiceDB` query subscriptions to instantly broadcast room state changes without database polling bottlenecks.
* **Blazing Fast Web Delivery**: Combines `Qwik`’s resumability for instant page loads with GPU-accelerated Bevy Wasm 3D rendering.

---

## 📦 Project Directory Structure

```text
vibe-nexus-engine/
├── apps/
│   ├── web-client/          # Qwik UI framework & Bevy Wasm integration
│   └── game-server/         # Tokio + Bevy ECS + Lightyear server core
├── services/
│   ├── api-gateway/         # Go Fiber / Rust Axum auth & matchmaking
│   └── spacetimedb-logic/   # Rust reducers for decentralized state
├── database/
│   ├── postgres/            # Migrations and schemas for persistent records
│   └── dicedb/              # Real-time reactive cache configurations
└── docker-compose.yml       # Local development orchestration

```

---

## 🏁 Getting Started

### Prerequisites

* **Rust Toolchain** (Latest stable with `wasm32-unknown-unknown` target)
* **Go** (v1.22+)
* **Node.js** (v20+) & **pnpm**
* **Docker & Docker Compose**

### 1. Run Infrastructure Services (PostgreSQL & DiceDB)

```bash
docker compose up -d postgres dicedb

```

### 2. Start the API Gateway

```bash
cd services/api-gateway
go run main.go

```

### 3. Run the Game Server Core (Authoritative Server)

```bash
cd apps/game-server
cargo run --release -- --server

```

### 4. Launch the Web Client

```bash
cd apps/web-client
pnpm install
pnpm dev

```
