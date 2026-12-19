# FavDigest — One Step a Day

**Saving is not learning.** FavDigest turns your pile of saved articles, videos, and
bookmarks into **one small action step a day** — so saving actually turns into progress
instead of storage.

- **Live demo:** https://668li.github.io/favdigest/one-step/
- **Built for:** Merry Shipmas — Open build track (Luxor Agent Cloud Power-Up selected; see integration status below)

## Who it's for

Students who save articles, videos, and bookmarks every day but never go back to them.
The pile grows, guilt grows with it, and nothing gets used.

## What problem it solves

Saved content piles up into a guilt backlog. FavDigest picks **one** item a day
(oldest first — they've waited longest), turns it into a concrete step with a timebox
and an observable "done when" finish line, and tracks your streak. One step a day
beats a perfect system you never open.

## How it works

1. **Import** your favorites: paste a list (`Title | https://link`, one per line,
   link optional), add items one by one, or paste the full text of a saved article.
2. **Key-point extraction** (in-browser, no server): pasted articles get their key
   points extracted with a frequency + position scoring pass, and today's step is
   built from those points.
3. **Step engine**: each item is classified (tutorial / tool / video / paper /
   concept) and gets a matched step template — action, minutes, and a "done when"
   criterion you can actually check.
4. **7-day plan**: your queue is laid out one step per day so you can see the pile
   shrinking.
5. **Reflect & streak**: finishing a step asks for one line — what you actually did —
   and keeps your day streak honest. Then it stops: a calm "Done for today — come
   back tomorrow" state (added after tester feedback) instead of dealing another
   card, with tomorrow's step previewed and an optional extra step.
6. **Optional AI boost (bring your own key)**: paste an OpenAI-compatible API key and
   "Sharpen step with AI" rewrites today's step via an OpenAI-compatible endpoint
   (preset to [Nebius Token Factory](https://tokenfactory.nebius.com),
   `https://api.tokenfactory.nebius.com/v1`, default model `moonshotai/Kimi-K2.6`).
   The key is stored only in your browser's localStorage and sent only to that
   endpoint. Everything else works fully offline. Note: this preset was not
   live-tested with a real key during the event (see below).

All data stays in your browser (localStorage). No account, no backend.

## Relationship to the original FavDigest (extension disclosure)

This project is an **extension of FavDigest**, a single-file web app first built and
submitted to the BUILD 4 ALL hackathon (original: https://668li.github.io/favdigest/).
The original did: import titles → draw one a day → generic 5-minute action card →
streak. This Merry Shipmas edition keeps that core loop and adds, during the event
window:

- Article paste-in with **in-browser key-point extraction** feeding the step
- A **classification-based step engine** (5 item kinds, timeboxes, "done when" lines)
  replacing the one-size-fits-all action card
- **Links** on saved items and `Title | URL` bulk import
- A **7-day plan** view of the queue
- **Reflection lines** on completion, kept with the item
- Optional **AI step-sharpening** via an OpenAI-compatible endpoint preset to Nebius Token Factory (BYO key, not live-tested — see below)
- A **daily-cap / Done-for-today state** shipped from tester feedback (v3)

## Run locally

No build step, no dependencies. Either open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Power-up integration status

- **Nebius:** not entered. The Nebius Power-Up was removed from this project on
  Dec 18 because creating an API key required adding a payment method, which we
  chose not to do. The in-app AI boost remains a bring-your-own-key preset for the
  Token Factory endpoint; it was never live-tested with a real key, so we do not
  claim a Nebius integration.
- **Luxor Agent Cloud:** selected as a Power-Up, but not integrated — the Luxor
  API key the event said would be sent never arrived, so no sandbox deployment
  was made. The submitted build is the Open build entry above.
