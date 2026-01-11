_Owner: Sasan Pourassef | Last updated: 2026-01-10 | Status: Draft_

# Team Standards for Development
> This page discusses the working agreements, coding standards, testing practices, and release processes for the Online Trading Card Game Maker (OTCG Maker). These standards ensure consistency, quality, and accountability across the team as we move forward from design into implementation.

## Team Communication Standards (461 policy summary)
- Primary channel: Discord, `#general` for main team communication
- Response expectations:
    - Weekdays: Within 24 hours
    - Weekends: Within 48 hours, unless it is urgent/pushing a deadline
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>) and/or [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

## Coding Standards
- Languages & style guides: TBD
- Formatting: TBD
- Linting: TBD
- Commenting & documentation: TBD
- Static analysis: TBD

## Testing Plan & How to Run Tests
### What we test
- Unit tests:
    - Game engine logic (turn order, win conditions)
    - Deck generation logic
    - Utility/helper functions
- Integration tests:
    - API endpoints (game CRUD, card CRUD, deck generation, match start)
    - Authentication and authorization flows
- Manual checks / smoke tests:
    - Log in / log out
    - Create game → add cards → publish
    - Generate deck → play match vs AI
    - Portal visibility (published vs unpublished games)

### Test data
- Seed data strategy:
    - Seed script creates demo users, sample games, cards, and decks
- Fixtures strategy:
    - Static JSON fixtures are used for predictable test cases
- Sensitive data policy:
    - No real credentials
    - Environment variables that are stored in `.env.local` 

### How to run tests
```bash
# unit
TBD

# integration
TBD

# full suite
TBD
```

## Branching & Release
- Branch model (e.g., trunk-based or GitFlow): TBD
- Branch naming: TBD
- Versioning/tagging: TBD
- Release checklist:
  - [ ] Build passes
  - [ ] Lint/format completed
  - [ ] Test suite passes
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes (no direct pushes to `main`)
- Required approvals: At least one teammate's approval
- Review checklist:
  - [ ] Correctness
  - [ ] Tests included or updated
  - [ ] Security & authorization checks
  - [ ] Maintainability & readability
- Pair programming:
    - Used for complex features like game engine logic and schema changes.

## CI/CD
- Pipeline triggers:
    - On pull requests
    - On merge to `main`
- Stages: 
    - Build → Lint → Test → Deploy (if any)
- Environments: 
    - Dev: Local development
    - Staging: Auto-deployed from `main`
- Ownership:
    - CI configuration that is maintained by the team together
    - One designated maintainer updates pipeline configs as needed

