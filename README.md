# MuuwKat

A playable SBURB-inspired web game connected to an ongoing comic in real time.

## Core Concept

* Players create characters and sessions.
* Events in the comic directly affect the game world.
* Actions taken by players can unlock comic pages, side stories, and hidden dialogue.
* The game updates automatically when new comic pages release.

## Discord Integration

* **Discord is the primary hub** for players.
* Players authenticate through Discord OAuth.
* **Lil Halper** (Discord bot) manages sessions, announces updates, and enables player actions.
* Lil Halper can roleplay as an in-universe AI assistant (sprite guide).

## Game Features

* Browser-based game (React + TypeScript)
* Character creation with Classpects
* Inventory system
* Procedural lands and Consort villages
* Strife system (combat)
* Alchemy system (crafting)
* Session management and multiplayer co-op

## Comic Integration

* Comic pages stored in a CMS
* Game pulls updates through an API
* Certain pages unlock game content
* Major story events create world events in active sessions
* Hidden achievements reveal secret comic panels

## Technology Stack

* **Frontend:** React + TypeScript
* **Backend:** Node.js + PostgreSQL
* **Discord Bot:** Discord.js
* **Authentication:** Discord OAuth
* **Real-time events:** WebSockets
* **Content pipeline:** Comic CMS connected to game API

## Development Phases

See [ROADMAP.md](ROADMAP.md) for detailed phases and timelines.

### Phase 1: Foundation (Months 1-2)
- Lil Halper Discord bot
- Comic CMS and API connection
- Basic character profiles

### Phase 2: Game Core (Months 3-4)
- Character creation (Classpects)
- Inventory and items
- Procedural lands

### Phase 3: Multiplayer (Months 5-6)
- Session management
- Strife system
- Alchemy system

### Phase 4: Live Experience (Months 7+)
- Browser game launch
- Real-time comic events
- Community features

## Inspirations

* Homestuck
* Hiveswap
* Quest for Glory
* MSPFA
* MMORPG event systems
* Discord community games

## Getting Started

(Coming soon — see [ROADMAP.md](ROADMAP.md) for setup instructions)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

*I'm sc4r3d to not exist, u should be too. but im alive, and i plan to stay that way.*
