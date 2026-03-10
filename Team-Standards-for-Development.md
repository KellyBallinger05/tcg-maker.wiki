_Owner: Sasan Pourassef | Last updated: 2026-03-09 | Status: Complete_

# Team Standards for Development
> This page discusses the working agreements, coding standards, testing practices, and release processes for the Online Trading Card Game Maker (OTCG Maker). These standards ensure consistency, quality, and accountability across the team as we move forward from design into implementation.

## Team Communication Standards (462 policy summary)
- Primary channel: Discord, `#general` for main team communication
- Response expectations:
    - Weekdays: Within 24 hours
    - Weekends: Within 48 hours, unless it is urgent/pushing a deadline
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>) and/or [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

## Coding Standards
- **Languages & style guides**: TypeScript for app code, utilizing Next.js and React conventions. Naming is of course in camelCase for variables and functions, PascalCase for components and snake_case for constants.
- **Formatting**: Prettier as the formatter as decided during our first quarter, format-on-save. Prefer small readable functions over large, behemoth files and line length should be reasonable under Prettier defaults.
- **Linting**: ESLint is the obvious choice for us with Next.js recommendations. PRs should not have any new lint warnings or errors and lint rules should absolutely not be disabled unless justified for one reason or another.
- **Commenting & documentation**: Comment with a why or intention based on code another team member couldn't immediately understand. Short doc comments for any shared utilities multiple people will touch, including game engine and rules code. Also, keep the wiki updated of course if workflows do change.
- **Static analysis**: Type checking must pass and unsafe type assertions must be avoided including any supabase generated types. Server secrets must NOT be referenced in client components.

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

# install our deps
npm install

# lint required before PR merging
npm run lint

# typecheck if script exists
npm run typecheck

# unit tests if added
npm run test

# integration if added
npm run test:integration

# build catches any / many next.js problems
npm run build

# run local for smoke testing
npm run dev
```

## Branching & Release
- Branch model (e.g., trunk-based or GitFlow): GitFlow - Alpha
- Branch naming: Feature | Bug
- Versioning/tagging: N/A ATM
- Release checklist:
  - [x] Build passes
  - [x] Lint/format completed
  - [x] Test suite passes
  - [x] Demo script updated
  - [x] Release notes updated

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

