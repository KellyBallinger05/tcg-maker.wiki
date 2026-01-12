_Owner: Kelly Ballinger, Avery Smith, Sasan Pourassef, Jazzmyne Nixon | Last updated: 2026-01-11 | Status: Draft_

# Decision Log (short design notes)

> This log records key design decisions that we have made. Each entry will capture the question, options that were considered, final decision, and rationale in order to prevent any re-hashing and to document reasoning for reviewers.

## Decision entries

## Entries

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


