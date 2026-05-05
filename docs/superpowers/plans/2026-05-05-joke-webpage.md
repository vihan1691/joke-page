# Joke Webpage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single `index.html` joke page that fetches two-part jokes from jokeapi.dev and lets the user reveal the punchline on demand.

**Architecture:** Everything lives in one `index.html` file — HTML structure, `<style>` block for CSS, and `<script>` block for JS. State is managed by a small set of functions (`showLoading`, `showSetup`, `showPunchline`, `showError`) that toggle CSS classes on existing DOM elements. No framework, no build step.

**Tech Stack:** HTML5, CSS3 (custom properties, transitions, flexbox), vanilla JS (fetch API), jokeapi.dev

---

### Task 1: HTML skeleton + full CSS

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with the full HTML structure and CSS**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Joke Machine</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #667eea, #764ba2);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      padding: 24px;
    }

    .card {
      width: 100%;
      max-width: 480px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }

    .card-title {
      font-size: 2rem;
      font-weight: 800;
      color: white;
      text-align: center;
    }

    .joke-box {
      width: 100%;
      background: rgba(255, 255, 255, 0.15);
      border-radius: 16px;
      padding: 20px;
      color: white;
      font-size: 1rem;
      line-height: 1.6;
      text-align: center;
      min-height: 72px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .joke-box.dimmed {
      opacity: 0.65;
    }

    .punchline-box {
      width: 100%;
      background: rgba(255, 255, 255, 0.9);
      border-radius: 16px;
      padding: 20px;
      color: #4c1d95;
      font-size: 1rem;
      font-weight: 700;
      line-height: 1.6;
      text-align: center;
      opacity: 0;
      transition: opacity 300ms ease-in;
    }

    .punchline-box.visible {
      opacity: 1;
    }

    .btn-reveal {
      width: 100%;
      background: transparent;
      color: white;
      border: 2px dashed rgba(255, 255, 255, 0.5);
      padding: 12px 24px;
      border-radius: 12px;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .btn-next {
      width: 100%;
      background: #fbbf24;
      color: #1a202c;
      border: none;
      padding: 14px 24px;
      border-radius: 9999px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: opacity 200ms;
    }

    .btn-next:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .card-content {
      width: 100%;
      display: contents;
      transition: opacity 200ms ease;
    }

    .card-content.fading {
      opacity: 0;
    }

    /* visibility helpers */
    .hidden { display: none !important; }
  </style>
</head>
<body>
  <div class="card">
    <div class="card-title">🎭 Joke Machine</div>

    <div class="joke-box" id="jokeBox">Fetching a joke...</div>

    <div class="punchline-box hidden" id="punchlineBox"></div>

    <button class="btn-reveal hidden" id="btnReveal" onclick="revealPunchline()">
      👆 Tap to reveal punchline
    </button>

    <button class="btn-next" id="btnNext" onclick="fetchJoke()" disabled>
      ✨ Another One!
    </button>
  </div>

  <script>
    // populated by fetchJoke(), read by revealPunchline()
    let currentDelivery = '';

    function showLoading() {
      const jokeBox = document.getElementById('jokeBox');
      const punchlineBox = document.getElementById('punchlineBox');
      const btnReveal = document.getElementById('btnReveal');
      const btnNext = document.getElementById('btnNext');

      jokeBox.textContent = 'Fetching a joke...';
      jokeBox.classList.remove('dimmed');

      punchlineBox.classList.add('hidden');
      punchlineBox.classList.remove('visible');
      punchlineBox.textContent = '';

      btnReveal.classList.add('hidden');
      btnNext.disabled = true;
    }

    function showSetup(setup) {
      const jokeBox = document.getElementById('jokeBox');
      const btnReveal = document.getElementById('btnReveal');
      const btnNext = document.getElementById('btnNext');

      jokeBox.textContent = setup;
      jokeBox.classList.remove('dimmed');
      btnReveal.classList.remove('hidden');
      btnNext.disabled = false;
    }

    function revealPunchline() {
      const jokeBox = document.getElementById('jokeBox');
      const punchlineBox = document.getElementById('punchlineBox');
      const btnReveal = document.getElementById('btnReveal');

      jokeBox.classList.add('dimmed');

      punchlineBox.textContent = currentDelivery + ' 😄';
      punchlineBox.classList.remove('hidden');
      // force reflow so transition fires
      punchlineBox.getBoundingClientRect();
      punchlineBox.classList.add('visible');

      btnReveal.classList.add('hidden');
    }

    function showError() {
      const jokeBox = document.getElementById('jokeBox');
      const btnReveal = document.getElementById('btnReveal');
      const btnNext = document.getElementById('btnNext');

      jokeBox.textContent = "Couldn't fetch a joke right now. Try again!";
      jokeBox.classList.remove('dimmed');
      btnReveal.classList.add('hidden');
      btnNext.disabled = false;
    }

    async function fetchJoke() {
      // fade out the card content, then reset + fetch
      const card = document.querySelector('.card');
      card.style.opacity = '0';
      card.style.transition = 'opacity 200ms ease';

      await new Promise(r => setTimeout(r, 200));
      showLoading();
      card.style.opacity = '1';

      try {
        const res = await fetch('https://v2.jokeapi.dev/joke/Any?type=twopart&safe-mode');
        if (!res.ok) throw new Error('API error');
        const data = await res.json();
        currentDelivery = data.delivery;
        showSetup(data.setup);
      } catch {
        showError();
      }
    }

    // kick off on load
    fetchJoke();
  </script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify loading state**

Open `index.html` directly in a browser (File → Open, or `open index.html` on macOS).

Expected:
- Purple gradient background fills the viewport
- Card is centered
- "Fetching a joke..." appears in the semi-transparent box
- "Another One!" button is visible but greyed out (disabled)
- After a moment the setup text appears and the "Tap to reveal punchline" button appears

- [ ] **Step 3: Verify setup state**

Expected after joke loads:
- Setup text shown in the joke box
- Dashed "Tap to reveal punchline" button visible below the joke box
- "Another One!" button is now active (full yellow colour)

- [ ] **Step 4: Verify punchline reveal**

Click "Tap to reveal punchline".

Expected:
- Setup text dims slightly
- Punchline fades in below it in a white card with purple text + 😄
- "Tap to reveal" button disappears
- "Another One!" button remains active

- [ ] **Step 5: Verify "Another One" resets and fetches**

Click "Another One!".

Expected:
- Card resets to "Fetching a joke..."
- Button goes disabled
- New setup loads shortly after
- Punchline box is gone, reveal button reappears

- [ ] **Step 6: Verify error state**

To test without a real network failure, temporarily break the URL: in the `<script>` block change `https://v2.jokeapi.dev/joke/Any?type=twopart&safe-mode` to `https://invalid.invalid/joke`. Reload.

Expected:
- "Couldn't fetch a joke right now. Try again!" appears
- "Another One!" button is active so the user can retry

Restore the correct URL after verifying.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add joke webpage — purple gradient, reveal punchline, jokeapi.dev"
```

---

### Task 2: Smoke-test on mobile viewport

**Files:**
- No changes — verification only

- [ ] **Step 1: Open browser DevTools and switch to a mobile viewport**

In Chrome/Firefox DevTools, toggle the device toolbar and select iPhone SE (375×667) or similar.

Expected:
- Card fits the screen with no horizontal overflow
- All text is readable
- Buttons are full-width and easy to tap
- No content is clipped

- [ ] **Step 2: Commit if any CSS tweaks were needed**

If you made changes to fix mobile layout:

```bash
git add index.html
git commit -m "fix: improve mobile layout for small viewports"
```

If no changes needed, skip this step.
