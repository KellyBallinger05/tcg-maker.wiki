_Owner: Sasan Pourassef | Last updated: 2026-01-11 | Status: Completed_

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

**How to try it**
1. Log in and select a published game from the Portal.
2. Click “Play” to generate a deck and start a match.
3. Play multiple turns against the AI opponent.
4. End the match via win condition or timeout.
5. Verify match results are saved and displayed.

**Known issues**
- AI strategy is simplistic and non-competitive.
- Gameplay visuals are functional but minimal.
- Edge-case rule combinations may not be supported.
- Performance tuning is ongoing.
- Deck and rules edge cases may not behave consistently until enforcement is 100% complete

## Demo readiness checklist (per milestone)
- [ ] Tests passing
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)
- [ ] Demo data has been seeded (users, games, cards)
- [ ] Known issues are reviewed and communicated

