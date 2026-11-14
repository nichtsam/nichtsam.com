---
name: Underdose
startedYear: 2026
role: Solo
stack:
  - TypeScript
  - Cloudflare Workers
  - Hono
  - React Router
  - D1
  - Gemini
links:
  - title: underdose.dev
    href: https://underdose.dev
stories:
  - date: 2026-06
    title: Started the project
    body:
      'It began with language learning specifically: one short article a day in
      the target language, sent by email.'
  - date: 2026-11
    title: Rethought one article a day
    body:
      A little variety turned out to help. A second article, keeping up a
      language I already knew, added no load and even spiced up the daily
      reading. The code now holds any set of learning items per person, one
      article each a day, while the experience stays restrained.
    open: true
  - title: Generating ahead of sending
    body:
      Articles are generated the moment they’re sent, so when the model has a
      bad hour, a retry gets only what’s left of the send window, while people
      wait for today’s article. Generating a day ahead stretches that to a full
      day, with nobody waiting. It also opens the way to an article pool, where
      weak pieces get filtered out by hand before they go out and articles
      written by language experts can join later.
---

A way to stay in touch with what you’re learning without ever feeling the load.
