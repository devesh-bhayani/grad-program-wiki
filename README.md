# Grad Program Wiki — an agent-maintained knowledge base template

Every graduate cohort rebuilds the same knowledge from scratch — which courses are worth taking, which professors to seek out, what the degree actually requires, how the visa/housing/job logistics work — scattered across Reddit threads, WhatsApp groups, and advice from seniors who are about to graduate and take it with them.

This is a **fork-able template** that turns an agentic coding tool (e.g. Claude Code) into a **librarian** for your program. You drop raw sources into `raw/`, the agent ingests them into a structured, cross-linked wiki, and you *query the wiki* to make decisions — not re-read the sources every time.

It's program-agnostic: fork it, fill in the placeholders for your school/program, and start clipping.

---

## What you get

- **A proven operating schema** (`CLAUDE.md`) — the agent's instructions for ingesting sources, maintaining pages, fixing cross-links, and generating deliverables.
- **Four operations**: `INGEST` (process a source), `QUERY` (answer from the wiki), `LINT` (health-check + auto-fix), `OUTPUT` (generate a plan/comparison/report).
- **A page-type system** with naming conventions: professors, courses, labs, topics, logistics, comparisons, and generated outputs — all connected with `[[wikilinks]]`.
- **Example placeholder pages** so the structure is concrete from the first run.

## How it works

```
   raw/  ──ingest──▶  wiki/  ──query──▶  decisions
 (sources)          (your processed,   (plans, comparisons,
                     cross-linked        section picks, etc.)
                     knowledge)
```

You never edit `raw/` (immutable sources). You rarely hand-edit `wiki/` (the agent maintains it). You *ask questions*, and periodically run `lint` to keep it healthy.

## Quickstart

1. **Fork / copy this directory** into its own repo.
2. Open `CLAUDE.md` and replace every `{{PLACEHOLDER}}` with your program's details.
3. Delete the `example-*` pages once you've seen the structure.
4. Drop a source into `raw/` (a course catalog page, a syllabus, a forum thread you exported).
5. Tell your agent: **"ingest raw/<filename>"**.
6. Ask it questions: *"which intro course has the lighter workload?"*, *"build me a first-semester plan."*
7. Run **"lint"** every few weeks to catch broken links and stale data.

## ⚠️ Responsible use — read before you publish anything

This template is designed to be **a private planning tool**. The *framework* is safe to open-source; **the content you generate often is not.** Before making any of your vault public:

- **Don't republish third-party content.** `raw/` will fill up with forum posts, ratings-site data, and catalog text whose terms often forbid redistribution. Keep `raw/` private (it's `.gitignore`-d by default).
- **Don't publish named negative judgments about real people.** "Professor X is bad, avoid" sourced from a ratings site, attached to a real name, at public scale, is a reputation and liability problem. Keep candid assessments in a private vault.
- **Don't publish private correspondence.** An advisor's emailed answer was given to *you*, not the internet. Strip names and quotes before any sharing.
- **Date everything that rots.** Instructors, sections, requirements, and ratings change every term. The schema requires you to tag semester-specific facts and re-verify them. **Stale, confident data is worse than none.**

**Recommended split:** open-source *this template* (the engine); keep *your filled-in vault* (the data) private, or share it only within a trusted cohort group.

## License

MIT — see `LICENSE`. The framework is yours to fork, adapt, and share. The responsibility for what you put in `raw/` and publish from `wiki/` is yours.
