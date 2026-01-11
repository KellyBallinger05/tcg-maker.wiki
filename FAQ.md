_Owner: Kelly Ballinger | Last updated: 2026-01-10 | Status: Draft_

# FAQ

## Purpose
The beginnings of a knowledge base; keep answers short and link to deeper pages.

## Questions
Q1: How complex will the rules engine be in the MVP?
- A: The MVP will allow a simple, structured ruleset with turn order, drawing cards, plating
cards, basic combat, and win conditions. More advanced mechanics like triggered
abilities, stacking effects, or even multiphase sequences will be looked at for future
stretch goals.

Q2: Can users create their own custom rule systems?
- A: In the MVP, no. Users can slightly adjust fundamental settings like starting health,
deck size, copy limits, etc. but deeper rule customization is restricted to maintain
stability. Future versions might introduce a more dynamic rule system or scripting-based
rules system.

Q3: How will AI opponents work?
- A: The AI opponents in the MVP will use a simple heuristic based approach that will
evaluate the available plays, choose legal actions, and follow basic attack and defense
priorities. The focus here is functionality, not competitive strategy. More advanced AI
behavior might be introduced in later stretch goals.

Q4: Are image uploads supported for cards and game covers?
- A: Yes, users can upload images that are stored using Supabase Storage. These
images are referenced by URL from the database. Uploaded images need to meet size
limits and the acceptable content guidelines.

Q5: Why did we choose Supabase instead of using a custom backend?
- A: We selected Supabase as it provides a built-in authentication, Postgres hosting,
storage, and RLS which significantly reduces development time. The team can focus on
gameplay, UI, and creative tools rather than building an authentication system
completely from scratch.

