_Owner: Kelly Ballinger, Avery Smith, Sasan Pourassef, Jazzmyne Nixon | Last updated: 2026-02-19 | Status: Draft_

# Decision Log (short design notes)

> This log records key design decisions that we have made. Each entry will capture the question, options that were considered, final decision, and rationale in order to prevent any re-hashing and to document reasoning for reviewers.

## Decision entries

### Entry 1
- **Date:** 2026-01-11
- **Owner:** @Sasan
- **Question:** How will we structure project documentation?
- **Options considered:** A) Wiki only, B) Repo `/docs` only, C) Both
- **Decision:** C) Both
- **Why:** I found that the wiki is better for evolving, high-level project info, while the repo `/docs` folder is better for any technical artifacts that live with code (ERD, ADRs, API specs).
- **Consequences:** The team needs to keep links between the wiki and repo documents up to date.

### Entry 2
- **Date:** 2026-01-11
- **Owner:** Kelly Ballinger
- **Question:** What branching workflow will we use?
- **Options considered:** A) Direct commits to main, B) Trunk-based with feature branches + PR review, C) Full GitFlow with release branches
- **Decision:** B) Feature branches and PR review into main
- **Why:** This better balances development safety and simplicity, avoids destabilizing our main branch and also keeps a low overhead for our class timeline.
- **Consequences:** PR reviews are required which has already been decided upon. Merges in this case, should not happen without passing any necessary checks and at least on approval.

### Entry 3
- **Date:** 2026-02-19
- **Owner:** Kelly Ballinger
- **Question:** What level of detail do we want for the action log?
- **Options considered:** A) High level events only, report things that progress the game. B) A more granular route in terms of EVERY event happening
- **Decision:** Started with high level events first, and structuring each entry as a typed object so that we can expand to more granular logs later.
- **Why:** Gameplay will be simpler in the beginning stages of development, so starting with high level events first makes sense. Later, during more complex gameplay, we can expand our horizons onto being more granular. 
- **Consequences:** We must keep up with development and ensure this is something that we commit to, it is technically creating more work for us later on down the road.

### Entry 4
- **Date:** 2026-02-19
- **Owner:** Jazzmyne Nixon
- **Question:** Is there anything I can do with the UI that makes it easier for the back-end?
- **Options considered:** Open ended question, what route do we want the UI to go?
- **Decision**: Ensure that everything is kept standardized in terms of component structure (headers, action buttons, validation) so that way they can be reused across pages, cards and decks.
- **Why:** Standardizing UI makes it much quicker to develop in terms of UI and UX, as well as being friendlier for team members who might have to work on UI, but not be completely comfortable. This also increases uniformity between the app.
- **Consequences:** Quicker, more efficient development and a uniform look across the entire app. Good consequences only.

