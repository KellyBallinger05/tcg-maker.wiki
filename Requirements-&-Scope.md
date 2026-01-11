_Owner: Sasan Pourassef | Last updated: 2026-01-10 | Status: Draft_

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
- As a **TBD**, I want **TBD**, so that **TBD**.
- As a **TBD**, I want **TBD**, so that **TBD**.

## Scope
### In-scope (this term)
- TBD

### Out-of-scope
- TBD

## Project risks (high-level)
- Risk: TBD → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)

