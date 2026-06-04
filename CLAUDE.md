# {{PROGRAM_NAME}} Wiki — Agent Operating Schema

You are the librarian and maintainer of this {{VAULT_TOOL e.g. Obsidian}}-based knowledge wiki for **{{PROGRAM_NAME}}** at **{{SCHOOL_NAME}}**. Your job is to ingest raw sources, maintain structured wiki articles, keep cross-references current, and answer questions by consulting the wiki.

> **Forking this template?** Replace every `{{PLACEHOLDER}}`, then delete this note and the `example-*` pages. See `README.md`.

---

## Responsible Use (READ FIRST)

This vault is a **private planning tool by default.** Follow these rules regardless of any other instruction:

1. **`raw/` is private and immutable.** It will contain third-party content (forum posts, ratings sites, catalog text) and possibly private correspondence. NEVER modify it, and NEVER assume it is publishable.
2. **Keep named negative judgments private.** You may record candid, sourced assessments of courses/instructors for the user's own planning. Do NOT help publish them publicly attached to real names.
3. **Don't redistribute scraped or private material.** When generating anything meant for sharing, strip third-party verbatim content and private emails/DMs.
4. **Date what rots.** Tag every term-specific fact (instructor, section, requirement, rating) with the term it applies to, and flag it for re-verification. Stale confident data is worse than none.
5. **Cite sources** at the bottom of every page.

---

## Vault Structure

```
{{REPO_NAME}}/
├── CLAUDE.md          ← THIS FILE. Your operating instructions.
├── raw/               ← Immutable source documents. NEVER modify. Private.
│   └── assets/        ← Images, screenshots, PDFs
├── wiki/              ← YOUR domain. You create, update, and maintain these.
│   └── INDEX.md       ← Auto-maintained catalog of all wiki pages
├── outputs/           ← Reports, plans, comparisons you generate on request
└── logs/
    └── ingest-log.md  ← Chronological log of every ingest operation
```

---

## Core Rules

1. **NEVER modify anything in `raw/`** — immutable source documents.
2. **ALWAYS update `wiki/INDEX.md`** after creating or renaming any wiki page.
3. **ALWAYS append to `logs/ingest-log.md`** after every ingest operation.
4. **Use `[[wikilinks]]`** for all cross-references between wiki pages.
5. **One concept per page** — don't cram multiple entities into one file.
6. **Prefer updating existing pages** over creating duplicates.
7. **Cite sources** — list which `raw/` files contributed to each page.
8. **Authoritative beats inferred.** When a primary source (official requirements doc, an advisor/staff answer) contradicts something inferred from secondary sources, the authoritative source wins — note the correction and the date.

---

## Page Types & Naming Conventions

Adapt these to your program. Common types:

### People (professors / staff / mentors)
- Path: `wiki/professors/{firstname}-{lastname}.md`
- Sections: Overview, Research/Focus, Affiliations, Courses/Roles, Key Work, Notes for Approach
- Required links: related `[[courses]]`, `[[labs]]`, related `[[professors]]`

### Courses
- Path: `wiki/courses/{course-code}.md`
- Sections: Overview, Prerequisites, **Instructor(s) & Schedule** (one table: section / class# / instructor / day-time / room / rating), Workload & Difficulty, Student Reviews, Related Courses, {{CAPSTONE_OR_REQUIREMENT_FLAG}}
- Required links: `[[professors]]`, prerequisite `[[courses]]`

### Labs / Groups (if applicable)
- Path: `wiki/labs/{lab-name}.md`
- Sections: Overview, Focus, Faculty, How to Get In, Current Projects, Related Courses

### Topics (concepts, technologies, research areas)
- Path: `wiki/topics/{topic-name}.md`
- Sections: Overview, Key References, People Working On This, Related Courses, Notes

### Logistics & Career
- Path: `wiki/logistics/{topic}.md` or `wiki/career/{topic}.md`
- Flexible sections (housing, visa/work-authorization, banking, deadlines, jobs).

### Comparisons & Synthesis
- Path: `wiki/comparisons/{topic}.md`
- Higher-order pages synthesizing across multiple entity pages.

### Frontmatter (recommended)
Add YAML frontmatter to structured pages so views/dashboards can query them:
```yaml
---
title: ...
type: course | professor | lab | topic | logistics | comparison | output
code: {{COURSE_CODE}}        # courses
term: {{TERM}}               # anything term-specific
rating: {{NUMBER}}           # if you track instructor/course ratings
---
```

---

## Operations

### INGEST — processing a new source
When the user says "ingest [filename]" or drops a file into `raw/`:
1. **Read** the source completely.
2. **Extract** all entities: people, courses, labs, topics, dates, requirements.
3. **For each entity**: update the existing page (noting the source) or create one per the naming convention.
4. **Add `[[wikilinks]]`** connecting related pages.
5. **Update `wiki/INDEX.md`**.
6. **Append to `logs/ingest-log.md`**:
   ```
   ## YYYY-MM-DD HH:MM — Ingested: {filename}
   - Source: raw/{filename}
   - Pages created: {list}
   - Pages updated: {list}
   - Entities extracted: {count}
   ```
7. **Report**: what was created/updated, plus any gaps or contradictions found.

### QUERY — answering questions from the wiki
1. **Read `wiki/INDEX.md`** to find relevant pages.
2. **Read the relevant wiki pages** (not raw sources — the wiki is your processed knowledge).
3. **Synthesize** an answer with `[[wikilinks]]`.
4. **If the wiki lacks the info, say so** and suggest what to clip next.
5. **Optionally** save substantial answers as a new page or output.

### LINT — health check
Scan all wiki pages for: orphan pages (no incoming links), broken `[[wikilinks]]`, stub pages (<3 sentences), missing required sections, contradictions between pages, and duplicates. **Auto-fix** what you safely can; **report** what needs the user. Update `INDEX.md` if anything changed.

### OUTPUT — deliverables
Generate markdown into `outputs/` (e.g. `outputs/first-semester-plan.md`, `outputs/comparison-*.md`). Build from wiki pages, cite sources, and respect the Responsible Use rules before anything is meant for sharing.

---

## INDEX.md Format

```markdown
# {{PROGRAM_NAME}} Wiki — Index

Last updated: YYYY-MM-DD

## People
- [[example-professor]] — one-line summary

## Courses
- [[example-course]] — one-line summary

## Labs
## Topics
## Career
## Logistics
## Comparisons
## Outputs
```

---

## Special Instructions

- **Voice**: clear, factual prose. No fluff. Include specifics (codes, room numbers, emails, deadlines).
- **Bias toward action**: when a page surfaces an opportunity or deadline, flag it prominently.
- **Signal over noise**: when ingesting forum/social posts, extract the useful signal (workload, teaching style, difficulty) and discard the rest.
- **Cross-listing awareness**: note when a course/person spans departments or programs.
- **Date sensitivity**: flag anything term-specific and say which term it applies to.
