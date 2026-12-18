# System Design Handbook

The system design interview round: a repeatable 45-minute framework, the
building blocks, and worked designs with the trade-offs stated out loud.

**Read it here → [sagarchry0777.github.io/system-design-handbook](https://sagarchry0777.github.io/system-design-handbook/)**

## At a glance

- **Goal:** a repeatable way through the 45-minute system design round — a framework with a clock, the building blocks, and worked designs — for engineers preparing for that interview.
- **Result:** 41 pages, 41 sims and 40 diagrams. CI steps through every sim in a headless browser and parses every diagram.
- **Conclusion:** worth reading over catalogues of finished architectures because every choice is traced back to a requirement, which is the derivation the round scores. Limits: it prepares the round, not production depth (that is [system-design-lab](https://github.com/SAGARCHRY0777/system-design-lab)), and its few code snippets are illustrations that CI does not run.
- **Status:** complete. Every section has its pages and no page is a draft; `npm run check` fails if a page is missing from the Contents list below or a count above goes stale.

---

## What this is

Most system design material is a catalogue of finished architectures. That
teaches you conclusions, and the round scores derivations — the follow-up
question is always *"why that, and not the other thing?"*

So this handbook is organised around the round rather than around the systems:

| Section | Contents |
|---|---|
| **Driving the round** | The six-phase framework with a clock, scoping questions, estimation |
| **Building blocks** | Load balancing, caching, queues, CDNs, rate limiting, search |
| **Data & storage** | Databases, sharding, replication and consistency |
| **Distributed systems** | Consistency models, idempotency, failure and recovery, observability |
| **Worked designs** | Full derivations — every choice traced to a requirement |
| **Reference** | Numbers to know, a checklist, anti-patterns, question bank |

Every topic and design page ends with a **stop condition**: the specific things
you should be able to say before moving on.

---

## Contents

**Driving the round** — [the 45-minute framework](content/the-framework.md) ·
[requirements & scope](content/requirements-and-scope.md) ·
[estimation](content/estimation.md) ·
[API design](content/api-design.md)

**Building blocks** — [load balancing](content/load-balancing.md) ·
[caching](content/caching.md) ·
[queues & streams](content/queues-and-streams.md) ·
[CDN & object storage](content/cdn-and-storage.md) ·
[rate limiting](content/rate-limiting.md) ·
[search & typeahead](content/search.md) ·
[networking](content/networking.md)

**Data & storage** — [databases & indexes](content/databases.md) ·
[sharding](content/sharding.md) ·
[replication & consistency](content/replication-and-consistency.md) ·
[Postgres internals](content/postgres-internals.md)

**Distributed systems** — [CAP & consistency models](content/cap-and-consistency.md) ·
[idempotency & exactly-once](content/idempotency.md) ·
[failure & resilience](content/failure-and-resilience.md) ·
[observability](content/observability.md) ·
[architectural patterns](content/architecture-patterns.md)

**Worked designs** — [URL shortener](content/design-url-shortener.md) ·
[news feed](content/design-news-feed.md) ·
[chat](content/design-chat.md) ·
[web crawler](content/design-web-crawler.md) ·
[ticket booking](content/design-ticketing.md) ·
[notifications](content/design-notifications.md) ·
[video platform](content/design-video-streaming.md) ·
[file sync](content/design-file-sync.md) ·
[collaborative editor](content/design-collaborative-editor.md) ·
[e-commerce](content/design-ecommerce.md) ·
[key-value store](content/design-key-value-store.md) ·
[logging & monitoring](content/design-logging-monitoring.md) ·
[ride sharing](content/design-ride-sharing.md) ·
[low-level design](content/low-level-design.md)

**Reference** — [numbers to know](content/numbers-to-know.md) ·
[anti-patterns](content/anti-patterns.md) ·
[the checklist](content/checklist.md) ·
[question bank](content/question-bank.md) ·
[trade-off catalogue](content/tradeoffs.md) ·
[self-mock kit](content/mock-kit.md)

---

## The one rule

Design it yourself before reading the answer. Twenty minutes on a blank page,
out loud, with a timer — then read and mark where you differed. A design you
read is one you recognise; a design you derived is one you can defend.

---

## Local development

```bash
npm ci
npm run build     # content/*.md -> docs/
npm run serve     # preview at http://localhost:4282
npm run check     # links, slugs, modules, README list and counts
npm run check:diagrams  # parse every Mermaid block (needs a Chromium browser and network)
```

CI publishes the site: on a push to `main` it runs the checks, rebuilds `docs/`
and fails if it drifted from `content/`, and only then deploys `docs/` to GitHub
Pages (Settings → Pages → Source: GitHub Actions). Always commit the rebuilt
output. Pages marked `status: draft` are left out; preview them with
`npm run build -- --drafts`, and do not commit that build.

Adding a page means adding one markdown file to `content/` with frontmatter:

```yaml
---
title: Caching
slug: caching
module: blocks      # start | method | blocks | data | distributed | designs | reference
order: 21
status: live        # live | draft
summary: One line, used for search results and meta description.
---
```

Mermaid blocks render client-side and re-render on theme change.
`npm run check:diagrams` parses each one with the exact Mermaid version the site
imports, so a syntax error fails CI instead of shipping as an error box.

---

## Companion repos

| Repo | Round it prepares |
|---|---|
| [dsa-handbook](https://github.com/SAGARCHRY0777/dsa-handbook) | Coding — patterns, ladders, worked solutions in Python and Java |
| [llm-handbook](https://github.com/SAGARCHRY0777/llm-handbook) | ML/LLM systems — RAG, evaluation, serving, agents |
| [system-design-lab](https://github.com/SAGARCHRY0777/system-design-lab) | The depth reference behind the round, with runnable implementations |
| [git-handbook](https://github.com/SAGARCHRY0777/git-handbook) | Everyday tooling — Git, GitHub and GitLab, and how to get out of trouble |

---

**Sagar Chaudhary** — AI Engineer, industrial & manufacturing AI · Bengaluru  
[Portfolio](https://sagarchry0777.github.io) · [GitHub](https://github.com/SAGARCHRY0777) · [LinkedIn](https://www.linkedin.com/in/sagar-chaudhary777/)
