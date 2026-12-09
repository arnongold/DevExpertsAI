# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A prompt-only solution with no application code, build or tests. The product is the Claude Code skill `sales-research`, which researches a company on the web and writes a CRM sales brief.

Run it with `/sales-research <company> [website or country]`, e.g. `/sales-research Mercury acme.com`. The second argument disambiguates colliding names.

- `.claude/skills/sales-research/SKILL.md`: the research workflow and the report template. Change the brief's structure here.
  - Its frontmatter `allowed-tools` (WebSearch, WebFetch, Read, Write, Glob) limits what the skill can use. Update it if a workflow change needs another tool.
- `.claude/skills/sales-research/offering.md`: the seller's CRM product, ICP and competitors. The skill reads it at run time to tailor pitches; while it holds `TODO` placeholders, briefs stay vendor-neutral and say so in a note at the top.
- `research/`: generated briefs, named `<company-slug>-<YYYY-MM-DD>.md`. `research/matrix-it-2026-11-20.md` is a finished example of the expected output (entity disambiguation note, `[n]` citations, *(inferred)* markers).
- `README.md`: user-facing usage, including a "What's in a brief" list that mirrors the SKILL.md template. Keep the two in sync when the template changes.

## Rules for generated briefs

- Never invent stakeholders or figures. Cite every name and number, mark inferences *(inferred)*, and flag role data older than 12 months as *verify*.
- Public business information only: no personal contact details or private-life data about individuals.
- Confirm which company is meant before researching in depth when the name is ambiguous.
