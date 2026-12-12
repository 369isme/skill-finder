---
name: skill-finder
description: 'Find, vet, and install agent skills matching a task. Use when a user asks how to do a common job, asks if a skill exists for a job, wants added agent capability, or wants tools, templates, or workflows for a domain.'
---

# Skill Scout: Right Skill, Found Fast

Scout first, build last. A proven skill from a public catalog can
save hours of fresh writing, and a bad skill can waste far more.
Job here: turn a vague wish into a short, vetted shortlist, show
clear options, and install only after an explicit yes.

Credit for inspiration sits in `CREDITS.md`. Wording here is fresh.

## When scouting starts

- User asks "how do I do X" and X looks common enough for a skill.
- User asks "find a skill for X" or "is skill X available".
- User wants added capability for design, testing, deployment,
  video, documents, or a similar domain.
- User wants tools, templates, or workflows, not a one-off answer.
- User plans a custom skill and wants a check for prior art first.

Skip scouting for a trivial one-off job. A direct answer wins
when search plus vetting would cost more effort vs doing a job.

## Catalog and CLI in one view

Skills CLI is a package manager for public agent skills.
Skills are modular bundles: guidance, workflow steps, and
sometimes scripts or reference files.

Key commands:

- `npx skills find [query] [--owner <owner>]`
  Search by keyword, optionally scoped to one GitHub owner.
- `npx skills add <package>`
  Install a skill from GitHub or a similar source.
- `npx skills update`
  Refresh installed skills.
- `npx skills init <name>`
  Scaffold a fresh skill folder.

Browse a ranked catalog at https://skills.sh/

## Workflow

### 1. Name a job in plain words

Pin down three facts before any search:

1. Domain, for example React, testing, design, deployment.
2. Exact task, for example writing tests or reviewing pull requests.
3. Inputs and outputs, for example long video in, vertical clips out.

Write a one-line job sentence. Vague input gives vague candidates.

### 2. Glance at a leaderboard first

Open https://skills.sh/ and scan ranked skills for a matching
domain. Rank reflects install volume, so top entries are popular
and battle-tested. Well-known examples for web work include
`vercel-labs/agent-skills` and `anthropics/skills`.

A leaderboard hit still needs vetting. Popularity is a signal,
not proof of fit or safety.

### 3. Query with task words

Run keyword search when a leaderboard scan leaves a gap:

```bash
npx skills find react performance
npx skills find pr review
npx skills find changelog
```

Rules for query craft:

- Use specific pairs: "react testing" beats plain "testing".
- Try synonyms on a miss: deploy, deployment, ci-cd.
- Scope by owner when a trusted source is known:
  `npx skills find design --owner anthropics`
- Run two or three variants before calling a shelf empty.

### 4. Vet every candidate

Never recommend from search snippets alone. Check:

1. Install count. Prefer 1K plus. Treat under 100 with caution.
2. Source reputation. Official orgs such as `vercel-labs`,
   `anthropics`, or `microsoft` carry more weight vs unknown names.
3. GitHub stars and recent activity on a source repo.
   Under 100 stars calls for extra skepticism.
4. Full `SKILL.md` content. Read trigger, steps, scripts,
   network calls, and approval gates before any install.
5. License and credit file. Missing license is a flag, not a detail.
6. Overlap with skills already installed. A duplicate with a
   similar trigger causes confusion; prefer an update or a merge.

Reject a candidate asking for secrets, broad file access, or
actions unrelated to a stated job. Say why in plain words.

### 5. Show a choosable shortlist

Present two to four options max, each with:

- Skill name and one-line purpose.
- Install count, source owner, and star count if known.
- Exact install command.
- Catalog link, for example
  https://skills.sh/vercel-labs/agent-skills/react-best-practices
- Fit note: why a candidate matches a job sentence, plus risks.

Rank options and name a top pick with reasons. Do not dump raw
search output and call such a dump a recommendation.

### 6. Install only after an explicit yes

Wait for user approval naming a chosen skill. Approval for a
search is not approval for an install.

```bash
npx skills add <owner/repo@skill> -g -y
```

Flag `-g` installs at user level. Flag `-y` skips prompts, so
use `-y` only after approval covers a named package and scope.

After install, verify: folder exists, `SKILL.md` parses,
trigger description reads clearly, and a sample prompt fires
a new skill as expected. Report a result with evidence.

### 7. Handle an empty shelf honestly

When no fitting skill turns up:

1. Say so plainly, naming queries already tried.
2. Offer direct help using general capability.
3. Offer a custom skill scaffold: `npx skills init my-skill`.
4. Suggest skill-maker style drafting for a repeated routine.

Never invent a skill name, install count, or catalog link.

## Category map

| Category | Example keywords |
|---|---|
| Web development | react, nextjs, typescript, css, tailwind |
| Testing | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| Documentation | docs, readme, changelog, api-docs |
| Code quality | review, lint, refactor, best-practices |
| Design | ui, ux, design-system, accessibility |
| Productivity | workflow, automation, git |
| Video | animation, storyboard, subtitle, clip, caption |

## Indonesian requests, English queries

Catalog text is mostly English. Translate a request into English
keywords first, run a search, and answer in a user language.

| User phrasing in Indonesian | Search keywords |
|---|---|
| gimana bikin video dari gambar | image to video |
| ada skill buat animasi pendek | animation short film |
| cari skill subtitle otomatis | subtitle transcription |
| potong video panjang jadi klip | video clip |
| ada skill buat nulis naskah | script writing |

Commands stay in English. Explanations follow user language.

## Extra ground for video creators

Try: video, animation, storyboard, prompt video, subtitle,
transcription, caption, clip, short-form, vertical video,
character, keyframe, diorama. Pair a format word with a job
word, for example "vertical clip captions".

## Curated catalog browsing

For broad browsing by category, consult
`references/skill-catalog.md` when present in a local install.
Catalog browsing plus live search is one function; do not split
such work into a duplicate skill. Note honestly when a reference
file is absent from a given package.

## Guardrails

- No install without explicit approval for a named package.
- No recommendation from snippets alone; read full content first.
- No invented counts, stars, links, or license claims.
- No silent replacement of a working local skill; propose a merge.
- Flag scripts, network calls, and credential requests up front.
- Keep rate and volume human-scale during catalog checks.
- A rate limit or block is a hard stop; report it plainly.

## Output format

```markdown
Job sentence: <one line>
Queries tried: <list>
Top pick: <name> — <fit reason>
Options:
1. <name> | <purpose> | <installs> | <source>
   Install: npx skills add <owner/repo@skill>
   Link: <catalog url>
   Risks: <notes or none found>
Next step: awaiting approval to install <name>, or direct help
```

Close with a clear choice for a user, not a wall of raw results.
