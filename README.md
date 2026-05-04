# Comment Courtroom

A prototype exploring the question:

> **Can AI help users anticipate the reaction to their post before publishing?**

You a draft post. A jury of AI personas reacts, replying to the post and to each other, showing you a nested comment thread that looks and feels like a real one.

## The idea

Most "AI feedback on writing" tools tell you whether your post is *good*. That's not the question writers actually have when they hover over the publish button. The real question is: **how will this land?**

Comment Courtroom simulates the messy, opinionated, sometimes-helpful, sometimes-petty thing that happens after publish online.

## How it works

1. User write a post
2. User asks for the courtroom's opinion.
3. The app generates a nested comment thread from a preset jury.
4. User reads the thread, gets a feel for the room, decides what (if anything) to do with it.

## The jury (v1)

A fixed cast of archetypes:

- **The Enthusiast** — loves it, says so loudly.
- **The Skeptic** — politely unconvinced.
- **The Nitpicker** — one small thing…
- **The Contrarian** — actually,
- **The Lurker** — finally speaks up, lands a zinger.

## Scope for v1

- Plain-text post input.
- Preset jury (above).
- Nested thread, max 2 replies deep.
- 3–5 top-level comments per run, scaled to post length.
- Provider-agnostic AI integration (swappable model backend).

## Stack

- React 19
- Vite
- AI provider: TBD, kept behind a thin abstraction so we can swap.

## Running it

```bash
npm install
npm run dev
```

## Status

Early prototype. Things will change.
