_Owner: Sasan Pourassef | Last updated: 2026-03-09 | Status: Completed_

# System Design (with diagrams)

> This page will talk about the high-level system design for our Online Trading Card Game Maker. It will provide a shared model of the system's major components, how they communicate, how data flows through the application, and the assumptions that guide implementation. Detailed designs and diagrams are available in our full Design Document.

## Big picture
The OTCG Maker is a web-based platform that allows users to create, publish, and play their custom TCGs. The system follows a client-service-data type architecture where a browser-based UI will communicate with the backend services through well-defined APIs, and all persistent state is stored in a relational database. 

### Components
- Client/UI:
  - Next.js web application
  - Implements: 
    - Portal
    - Game management (create/edit/publish)
    - Card authoring UI
    - Deck generation triggers
    - Match play interface against AI
  - Handles client-side state, form validation, and rendering
  - Communicates exclusively with backend APIs
- API/service(s):
  - Node.js/Next.js server routes
  - Responsibilities:
    - Authenticate and authorization checks
    - Game, card, and deck CRUD
    - Deck generation logic
    - Match initialization and progression
    - AI opponent turn execution
  - Acts as the single source of truth for game rules and match state
- Data stores: 
  - PostgreSQL (via Supabase)
    - Users
    - Games
    - Cards
    - Decks & deck_cards
    - Matches, turns, action logs
  - Supabase Storage
    - Card images
    - Game cover images
  - Enforced with Row-Level Security
- External dependencies:
  - Supabase (Auth, Database, Storage)
  - Hosting provider
  - GitHub (version control & CI)
  - Node.js ecosystem (npm packages, testing tools)

### Data flow
1. **User Interaction Flow:** User interacts with the UI → UI sends API request → API validates auth & ownership → database is queried/updated → response returned to UI.
2. **Game Creation Flow:** Create/Edit Game → Save draft → Publish → Game becomes visible in Portal.
3. **Gameplay Flow:** Generate deck → Start match → Backend runs match engine → AI responds → Match state updates returned to UI → Game ends → Results logged.

## Diagram

```mermaid
flowchart LR
  User --> UI
  UI --> API
  API --> Auth
  API --> DB
  API --> Storage
  API --> AI
  AI --> API
  API --> UI
```

## Key assumptions
  - The Alpha supports single-player gameplay vs AI only
  - All gameplay rules are enforced server-side
  - Users will not create arbitrarily complex rule systems in Alpha (No ruleset systems yet)
  - Supabase provides reliable authentication and data access
  - Performance targets are moderate (class-scale usage, not production scale)

### Current system flow

```mermaid
flowchart TD
    U[User in Browser] --> UI[Next.js Client UI]

    UI --> RG[Route Guards / Protected Routes]
    RG --> AUTH[Supabase Auth]

    UI --> CD[Card Detail / Edit Flow]
    CD --> SA[Server Actions + Validation]
    SA --> DB[(Supabase Postgres)]
    SA --> CR[Cache Revalidation]
    CR --> UI

    UI --> PT[Playtest Page /playtest/[deckId]]
    PT --> DL[Load Saved Deck + Card Data]
    DL --> DB

    PT --> ENG[Match Engine / Turn Logic]
    ENG --> AI[Minimal AI Opponent]
    AI --> LOG[Shared Action Log]
    ENG --> LOG
    LOG --> UI

    DB --> RLS[Row-Level Security]
    RLS --> DB

    UI --> ST[Supabase Storage]

---

```md
### Authorization and ownership enforcement

```mermaid
flowchart TD
    U[Authenticated User] --> UI[Studio UI]
    UI --> RG[Next.js Route Guard]
    RG --> AUTH[Supabase Auth Check]

    UI --> API[Server Action / Query]
    API --> RLS[Supabase RLS Policy]
    RLS --> DB[(Games / Cards / Decks)]

    RLS -->|Owner| OK[Allow Read / Update]
    RLS -->|Not Owner| NF[Return Not Found / Deny Access]

## Notes for diagrams, images, and rich docs
- Diagram Key:
  - User = User (Browser)
  - UI = Client UI (Next.js)
  - API = Backend API / Services
  - Auth = Supabase Auth
  - DB = (PostgreSQL Database)
  - Storage = (Image Storage)
  - AI = AI Opponent Logic
- For more details, view our [Design Document](https://docs.google.com/document/d/1kZ4PBha8V2MxYB1vJIYPCHnzgtARyJdGROF7TbNsK3M/edit?usp=sharing)

