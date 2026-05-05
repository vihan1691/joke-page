# Joke Webpage — Design Spec
_Date: 2026-05-05_

## Overview

A single-page web app that displays a random joke fetched from a public API. The user can reveal the punchline on demand and request a new joke at any time.

## Visual Style

Playful and colorful:
- Background: purple gradient (`#667eea` → `#764ba2`)
- Joke cards: semi-transparent white (`rgba(255,255,255,0.15)`) with rounded corners
- Primary button: yellow (`#fbbf24`) with dark text, pill-shaped
- Font: system sans-serif
- Centered layout, full-viewport card

## Architecture

Single `index.html` file. No build step, no dependencies, no framework. Open directly in any browser. All HTML, CSS, and JavaScript live in one file.

## Joke Source

**API:** `https://v2.jokeapi.dev/joke/Any?type=twopart&safe-mode`

- `type=twopart` — ensures every joke has a setup and delivery (required for the reveal interaction)
- `safe-mode` — filters out explicit, racist, sexist, and political content
- Category `Any` — broad variety (programming, puns, misc, etc.)

## UX Flow

### State 1 — Loading
- Shown immediately on page load and after "Another One" is clicked
- Joke card shows "Fetching a joke..." with a subtle loading indicator
- "Another One" button is disabled during fetch

### State 2 — Setup Shown
- Joke card displays the setup text
- A dashed "Tap to reveal punchline" button sits below the setup
- "Another One" button is active (skips to a new joke, resetting the reveal)

### State 3 — Punchline Revealed
- Setup remains visible, slightly dimmed
- Punchline fades in below it in a bright white card with purple text
- "Tap to reveal" button disappears
- "Another One" button remains active

### Error State
- If the API call fails (network error or non-200 response), the card shows a friendly fallback message: "Couldn't fetch a joke right now. Try again!"
- "Another One" button re-enabled so the user can retry

## Interactions

| Action | Result |
|--------|--------|
| Page loads | Fetch joke → State 1 → State 2 |
| Tap "reveal punchline" | State 2 → State 3 (CSS fade-in transition) |
| Tap "Another One" | Fetch new joke → State 1 → State 2 (reveal resets) |
| API failure | Error state shown, button re-enabled |

## Transitions

- Punchline reveal: `opacity` transition, 300ms ease-in
- "Another One" fetch: joke card fades out briefly, then new content fades in

## File Structure

```
joke-page/
└── index.html   ← everything lives here
```

## Out of Scope

- Joke categories filter UI
- Favouriting / saving jokes
- Share buttons
- Joke rating
- Dark mode toggle
