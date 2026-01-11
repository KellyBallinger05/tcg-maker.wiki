_Owner: Kelly Ballinger | Last updated: 2026-01-10 | Status: Draft_

# User Guide

## Purpose
This guide explains how to use the web app to sign in, create a game, and create cards for that game. It also includes common troubleshooting steps for typical issues during use.

## Getting started
### Requirements

* A modern web browser (Chrome, Firefox, Safari, or Edge)

* Access to the TCG Maker web app

* An email address you can receive messages at (used for magic-link sign-in)

### Sign in (Supabase email magic link)

* Open the TCG Maker web app.

* Navigate to the Sign In page.

* Enter your email address and submit.

* Check your email for a sign-in link.

* Click the link to return to TCG Maker and complete sign-in.

* The magic link may expire after a short time. If it fails, request a new one.

## Key workflows

### Create a new game

* Sign in.

* Go to My Games (or the Games dashboard).

* Click New Game / Create Game.

* Fill in the required fields (example: title and description).

* Submit to create the game.

* Confirm the game appears in your games list.

### Create a new card

* Sign in.

* Navigate to Cards (or a specific game’s page, depending on your UI).

* Click New Card / Create Card.

* Select the Game the card belongs to (dropdown).

* Fill in card fields (example: name, description/rules text, stats, image URL if supported).

* Submit to create the card.

* Confirm the card appears under the selected game (or in My Cards).

### View cards for a game (Cards by Game)

* Sign in.

* Open My Games and select a game (or open a game selector on the Cards page).

* View the list of cards associated with that game.

* Click a card (if supported) to see more details.

## Troubleshooting

### I never received the magic link email

* Check your spam/junk folder.

* Wait 1–2 minutes and refresh your inbox.

* Try again and ensure the email address was typed correctly.

* If the issue persists, try a different email provider potentially.

### The magic link says it expired or is invalid

* Request a new sign-in link and use the most recent email.

* Avoid clicking an older magic-link email after requesting a newer one.

### I’m signed in but my games/cards are missing

* Confirm you are signed in with the same email account you used to create them.

* Refresh the page (hard refresh if needed).

* If the issue persists, it may be a permissions or filtering issue—report it to the team with the page name and what you expected to see.

### I can’t create a game or card (error on submit)

* Make sure all required fields are filled in.

* If stats must be numeric, verify you entered valid numbers (no letters/symbols).

* Try again after refreshing the page.

* If it still fails, capture: the exact error message, the page you were on, the steps you tried and an optional screenshot, submit as a Github issue please!

### I can see content while signed out (security issue)

* This should not happen in the final Alpha.

* Report immediately as a bug with: the URL you visited, what content is visible to you and whether you were previously logged in on that session.