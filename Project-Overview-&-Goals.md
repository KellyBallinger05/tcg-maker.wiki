_Owner: Kelly Ballinger | Last updated: 2026-03-9 | Status: Draft_

# Project Overview & Goals

> TCG Maker is a browser-based web app that allows users to design and publish custom trading card games in one centralized place. Creators can sign in using Supabase email magic-link authentication (for now), create games on the webapp, and create cards tied to those games. The long-term vision is a full platform that supports deck building and rules-aware playtesting, but this term’s Alpha (MVP) focuses on a secure and stable creator workflow: sign in → create game → create cards → view/manage content, supported by clear documentation.

## One-page summary
### Problem
Designing a custom trading card game usually involves working with multiple tools (spreadsheets for stats, documents for rules text, and folders for images). This makes iteration slow, increases the chance of inconsistent versions, and makes sharing difficult. Existing tools may require installation, assume technical knowledge, or don’t provide an end-to-end web workflow in the full capacity in which we are trying to do.

TCG Maker addresses this by providing an online creation environment where games and cards are stored persistently, organized by user, and accessible from any browser.

### Who benefits
- TCG creators and hobbyists who want a simple web-based way to define games and build card libraries

* Students and project teams prototyping card sets and mechanics for coursework or capstone projects

* Testers and reviewers (later in the roadmap) who want an easy way to view a game’s card set in one place

### What success looks like
- For this term, “success” means the project delivers a reliable, secure creator workflow that can be graded and demoed end-to-end without manual fixes:

* Secure access control: unauthenticated users cannot view or modify any user-owned games/cards, and authenticated users cannot access other users’ data.

* Complete creator loop: a signed-in user can create a game, add multiple cards to it, and reliably view what they created in the UI.

* Usable UX baseline: sign-in, navigation, forms, and error states are clear (no dead ends, confusing blank screens, or silent failures).

* Data integrity: cards are always associated with the correct game and owner, and basic required fields are validated. Users can only view and edit their data.

* Demo-ready build: the team can run a short demo from a fresh start (sign in → create game → create cards → view results) consistently. Following that, the team and or grader can playtest against the AI opponent in place.

* Documentation-quality: the wiki explains setup, architecture, and security decisions well enough that a TA can understand and run the project.

## Short demo checklist
- [x] User can sign in via Supabase email magic link | GitHub | and successfully create a session
- [x] Signed-out users cannot access “My Games” / “My Cards” data
- [x] Signed-in user can create a game (scoped to their account)
- [x] Signed-in user can create cards for a selected game (scoped to their account)
- [x] User can view cards by game (and/or “My Cards”)
- [x] Basic validation + readable error messages exist for create flows
- [x] Wiki includes setup instructions, architecture overview, and database/security notes

