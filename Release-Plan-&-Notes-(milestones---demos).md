_Owner: Sasan Pourassef | Last updated: 2026-03-09 | Status: Completed_

# Release Plan & Notes (milestones/demos)

> This page shows the planned development milestones for our Online Trading Card Game Maker. For each milestone, we will describe what functionality is introduced, how it will be demonstrated, and if there are any limitations. This page will be used to plan demos, communicate progress, and track feature readiness throughout the term.

## Milestones
### Milestone 1 — Core Platform & Content Creation (Target: 2026-02-15)
**What’s new**
- User authentication (login/logout)
- Portal page showing published games (only viewable)
- Create, edit, and delete TCG games (draft)
- Card authoring (create/edit cards with stats and images)
- Database schema deployed and seeded
- Basic UI flows implemented (Portal, My Games, Card Editor)

**How to try it**
1. Navigate to the deployed app URL.
2. Register a new user account or log in.
3. Create a new game from the “My Games” dashboard.
4. Add several cards to the game.
5. Save changes and verify persistence.
6. Publish the game and confirm it appears in the public Portal.

**Known issues**
- Gameplay is not yet available.
- Limited UI validation and visual polish.
- No AI opponent at this stage.

### Milestone 2 — Gameplay & AI Playtesting (MVP Complete) (Target: 2026-03-08)
**What’s new**
- Automatic deck generation based on game rules
- Match engine enforcing turn order and win conditions
- Single-player gameplay vs AI opponent
- Match logging (turns, actions, results)
- Improved UI feedback during gameplay
- Authorization hardening (ownership enforcement)

### Current Status (as of 2026-02-19)
- Playtest page now somewhat usable with a sample dev deck
- Action log implemented
- End turn implemented, turn progression supported and showcased
- Rule enforcement + edge case handling still being finalized
- AI opponent still not complete, in the works
- Automatic full deck generation based on game rules not yet complete
- UI feedback and polish, as well as error states are still continuously ongoing.

### Current Status (as of 2026-03-09) (Alpha)

 - Core match engine for playtesting is merged including match state, decks, starting hands, reduce based actions, phase regression.
 - A functional playtest page is merged, giving us a working Alpha playtest environment
 - Playtest is now connected to saved user decks in Supabase, replacing hard coded only approach.
 - A minimal AI opponent is now merged into main. The AI draws, plays cards and has its own unique zones while the actions it uses are written to the action log for solo playtesting. AI and player actions are now shared using the same functions so AI does not bypass gameplay logic.
 - Authorization hardening is in place through next.js route guards, a hardened auth callback flow and corrected cookie handling along with GitHub OAuth sign in.
 - Studio now has a merged card detail and card edit flow with server side validation, redirects and cache revalidation along with RLS backed ownership checks.

### How to try it
 - Log in using Magic Link or GitHub
 - Create custom and unique cards
 - Create a deck in the deck builder page
 - Playtest against the AI opponent in the playtest page
 - Try different decks with different card categories and unique new cards

**Known issues**
- AI strategy is simplistic and non-competitive.
- Gameplay visuals are functional but minimal.
- Edge-case rule combinations may not be supported.
- Performance tuning is ongoing.
- Deck and rules edge cases may not behave consistently until enforcement is 100% complete

## Demo readiness checklist (per milestone)
- [x] Tests passing
- [x] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [x] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)
- [x] Demo data is manipulatable
- [x] Known issues are reviewed and communicated

