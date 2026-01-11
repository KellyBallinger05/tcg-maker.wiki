_Owner: Sasan Pourassef | Last updated: 2026-01-10 | Status: Completed_

# Requirements & Scope

> This page will summarize the key requirements, scope boundaries, and risks for the Online Trading Card Game Maker (OTCG Maker) MVP that is being developed. It condenses the full Requirements and Design Documents into an implementation-focused reference that keeps the project feasible and makes sure testing remains aligned with the original intent.

## Condensed requirements
### Functional requirements
1. Users can register, log in, and authenticate using account-based access.
2. Authenticated users can create, edit, publish, and delete their own TCG games.
3. Users can author custom cards with images, stats, and rules text.
4. Published games will appear in a public Portal that can be viewed by all users.
5. Users can generate playable decks automatically based on game rules.
6. Users can play a match against an AI opponent that follows the defined TCG rules.
7. Matches end when a win condition is met or the time limit is reached, and the results are logged.

### Non-functional requirements (metrics)
- Responsiveness:
    - Portal page opens/loads within 2 seconds.
    - Game actions (play card, end turn) resolve in under 300ms.

- Reliability:
    - Core CRUD and gameplay features keep >= 99% uptime during development demos.
    - No data loss during normal create/edit/publish flows.
- Scale / projected users:
    - Designed to support around 50-200 concurrent users and over 1,000 games/cards in the database.
- Security baseline:
    - Account authentication via Supabase Auth
    - Row-Level Security to enforce the ownership of games, cards, and decks.
    - Only owners can edit their content; only published games can be publicly played.

## Key user stories
- As a **game creator**, I want **to create and publish a custom TCG**, so that **other users can view and play it**.
- As a **game creator**, I want **to design custom cards with stats and images**, so that **I can test unique mechanics**.
- As a **player**, I want **to generate a deck and play against an AI opponent**, so that **I can quickly playtest a game without waiting for other opponents**.
- As a **user**, I want **to browse published games in a Portal**, so that **I can discover and try new TCGs**.

## Scope
### In-scope (this term)
- Web-based application (Next.js frontend + backend services)
- User authentication and authorization
- Game CRUD (create, edit, publish, delete)
- Card authoring and management
- Automatic deck generation
- Single-player gameplay vs AI
- Basic game engine enforcing turn order, legality, and win conditions
- Match logging and persistence

### Out-of-scope
- Real-time multiplayer (player vs player)
- Advanced AI or learning-based opponents
- Card trading or in-game economy
- Monetization features
- Mobile-native apps
- Complex scripting or fully custom rule engines
- Advanced moderation or reporting systems

## Project risks (high-level)
- **Risk:** Game engine complexity exceeds MVP timeline → **Mitigation:** Limit rules to defined started ruleset; advanced mechanics deferred.
- **Risk:** Database schema changes disrupt development → **Mitigation:** Lock the ERD early and use migrations and seed scripts.
- **Risk:** UI complexity slows progress → **Mitigation:** Prioritize core workflows before any visual polish.
- **Risk:** Supabase dependency issues (limits, outages) → **Mitigation:** Keep schema portable; maintaining local development fallback

see [Risk Register & Mitigations](<Risk Register & Mitigations>)

