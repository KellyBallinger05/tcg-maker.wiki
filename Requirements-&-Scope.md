_Owner: Sasan Pourassef | Last updated: 2026-03-09 | Status: Completed_

# Requirements & Scope

> This page will summarize the key requirements, scope boundaries, and risks for the Online Trading Card Game Maker (OTCG Maker) MVP that is being developed. It condenses the full Requirements and Design Documents into an implementation-focused reference that keeps the project feasible and makes sure testing remains aligned with the original intent.

## Condensed requirements
### Functional requirements
1. Users can register, log in, and authenticate using account-based access.
2. Authenticated users can create, edit, publish, and delete their own TCG games.
3. Users can author custom cards with images, stats, and rules text.
4. Published games appear in a public Portal that can be viewed by all users.
5. Users can create decks and launch playtest using saved user-created decks loaded from Supabase.
6. Users can play a match against a minimal AI opponent for solo testing.
7. The playtest engine enforces core turn flow, actions, combat, and win conditions.
8. Gameplay actions are shown in a shared action log during playtesting.

### Non-functional requirements (metrics)
- Responsiveness:
    - Portal page target load time: within 2 seconds.
    - Common gameplay actions such as drawing, playing a card, and ending a turn should feel near-immediate during demos.

- Reliability:
    - Core CRUD, authentication, and Alpha playtest flows should remain stable during development demos.
    - No data loss should occur during normal create/edit/publish/update flows.

- Scale / projected users:
    - Designed to support around 50-200 concurrent users and over 1,000 games/cards in the database.

- Security baseline:
    - Account authentication via Supabase Auth
    - Route guards protect Studio routes for signed-out users
    - Row-Level Security enforces ownership of games and cards
    - Only owners can edit their content; unauthorized access should behave like “not found” where applicable

## Key user stories
- As a **game creator**, I want **to create and publish a custom TCG**, so that **other users can view and try it**.
- As a **game creator**, I want **to design custom cards with stats, rules text, and images**, so that **I can test unique mechanics**.
- As a **user**, I want **to build a deck and launch playtest using saved deck data**, so that **I can test my cards in gameplay**.
- As a **player**, I want **to play against a simple AI opponent**, so that **I can quickly solo test a game without waiting for another player**.
- As a **user**, I want **to browse published games in a Portal**, so that **I can discover and try new TCGs**.

## Scope
### In-scope (this term)
- Web-based application (Next.js frontend + backend services)
- User authentication and authorization
- Game CRUD (create, edit, publish, delete)
- Card authoring and management
- Card detail and edit flow
- Deck creation and saved deck loading for playtest
- Single-player gameplay vs a minimal AI opponent
- Basic game engine enforcing turn order, legality, combat flow, and win conditions
- Shared gameplay/action log during playtesting
- Ownership enforcement through route guards and RLS

### Out-of-scope
- Real-time multiplayer (player vs player)
- Advanced AI or learning-based opponents
- Card trading or in-game economy
- Monetization features
- Mobile-native apps
- Complex scripting or fully custom rule engines
- Advanced moderation or reporting systems
- Automatic deck generation from arbitrary game rules, unless explicitly completed in a later milestone
- Persistent match history / full results logging, unless explicitly completed in a later milestone

## Project risks (high-level)
- **Risk:** Game engine complexity exceeds MVP timeline -> **Mitigation:** Limit gameplay to a defined Alpha ruleset and defer advanced mechanics.
- **Risk:** Scope language drifts beyond what is actually merged -> **Mitigation:** Keep the wiki aligned with merged PRs and clearly separate current Alpha features from future goals.
- **Risk:** Database schema or access-control changes disrupt development -> **Mitigation:** Review schema and policy changes carefully and continue enforcing ownership at the backend.
- **Risk:** UI/UX polish lags behind core functionality -> **Mitigation:** Prioritize stable creator workflows and playtest functionality before advanced polish.
- **Risk:** AI behavior is too simplistic for realistic competitive testing -> **Mitigation:** Treat the AI as an Alpha playtest helper rather than a sophisticated opponent.

see [Risk Register & Mitigations](<Risk Register & Mitigations>)

