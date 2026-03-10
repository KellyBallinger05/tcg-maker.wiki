_Owner: Kelly Ballinger | Last updated: 2026-03-09 | Status: Complete_

# FAQ

## Purpose
The beginnings of a knowledge base; keep answers short and link to deeper pages.

## Questions
Q1: How complex will the rules engine be in the MVP?
- A: The Alpha will allow a simple, reliable workflow alongside the AI opponents. The current ruleset includes a maximum limit for decks, and then the actual playing, dismissal and drawing of cards and seeing the AI participate the same via the high level action log.

Q2: Can users create their own custom rule systems?
- A: In the Alpha, no. Not at the moment. Further and deeper game creation customization is going to be developed upon as development continues.

Q3: How will AI opponents work?
- A: The AI in the Alpha release works by using a mirrored deck, the same as you are using. The AI calls the same functions the user can call, either attempting to play a card on their battlefield or draw a new card. You can see these actions via the action log, as well as the visible updates on the AI's battlefield.

Q4: Are image uploads supported for cards and game covers?
- A: Yes, users can upload images that are stored using Supabase Storage. These
images are referenced by URL from the database. Uploaded images need to meet size
limits and the acceptable content guidelines.

Q5: Why did we choose Supabase instead of using a custom backend?
- A: We selected Supabase as it provides a built-in authentication, Postgres hosting,
storage, and RLS which significantly reduces development time. The team can focus on
gameplay, UI, and creative tools rather than building an authentication system
completely from scratch.

