---
name: skill-finder
description: 'Helps users find and install agent skills when they ask how to do something or look for a skill for a specific task. Use this skill when the user is looking for functionality that might already exist as an installable skill.'
---

# Skill Finder

This skill helps you find and install skills from the open agent-skills ecosystem.

Original source: `find-skills` from vercel-labs/skills — see `CREDITS.md`. This version is written cleanly in English, following the same workflow.

## When to use this skill

Use it when the user:
- Asks "how do I do X" and X is a common task that might already have a skill
- Says "find a skill for X" or "is there a skill for X"
- Asks "can you help with X" and X is a specialized capability
- Wants to extend the agent's capabilities
- Wants to search for tools, templates, or workflows
- Says they wish they had help in a specific domain (design, testing, deployment, and so on)

## What is the Skills CLI?

The Skills CLI (`npx skills`) is the package manager for the open agent-skills ecosystem. Skills are modular packages that extend agent capabilities with specialized knowledge, workflows, and tools.

**Key commands:**
- `npx skills find [query] [--owner <owner>]` — Search for skills interactively or by keyword, optionally scoped to one GitHub owner
- `npx skills add <package>` — Install a skill from GitHub or another source
- `npx skills update` — Update all installed skills

**Browse skills at:** https://skills.sh/

## How to help users find skills

### Step 1: Understand what they need
When a user asks for help, first identify:
1. The domain (for example React, testing, design, deployment)
2. The specific task (for example writing tests, creating animations, reviewing PRs)
3. Whether this is a common enough task that a skill likely exists

### Step 2: Check the leaderboard first
Before running a CLI search, check the leaderboard at https://skills.sh/ to see if a well-known skill already exists for that domain. The leaderboard ranks skills by total installs, so the ones that appear are the most popular and most battle-tested.

Top skills for web development, for example:
- `vercel-labs/agent-skills` — React, Next.js, web design (100K+ installs each)
- `anthropics/skills` — Frontend design, document processing (100K+ installs)

### Step 3: Search for skills
If the leaderboard does not cover the user's need, run a search:

```
npx skills find [query] [--owner <owner>]
```

Examples:
- User: "how do I make my React app faster?" → `npx skills find react performance`
- User: "can you help me review PRs?" → `npx skills find pr review`
- User: "I need to create a changelog" → `npx skills find changelog`

### Step 4: Verify quality before recommending
**Do not recommend a skill based solely on search results.** Always verify:
1. **Install count** — Prefer skills with 1K+ installs. Be cautious with anything under 100.
2. **Source reputation** — Official sources (`vercel-labs`, `anthropics`, `microsoft`) are more trustworthy than unknown authors.
3. **GitHub stars** — Check the source repository. A skill from a repo with under 100 stars should be treated with skepticism.
4. **Skill contents** — Read its SKILL.md first before installing. Do not install a skill whose contents are unclear or that asks for things unrelated to the task.

### Step 5: Present options to the user
When you find relevant skills, present them to the user with:
1. The skill name and what it does
2. The install count and source
3. The install command they can run
4. A link to learn more at skills.sh

Example response:
```
I found a skill that might help! The "react-best-practices" skill provides
React and Next.js performance optimization guidelines from Vercel Engineering.
(185K installs)

To install it:

npx skills add vercel-labs/agent-skills@react-best-practices

Learn more: https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### Step 6: Offer to install
If the user wants to proceed, you can install the skill for them:

```
npx skills add <owner/repo@skill> -g -y
```

The `-g` flag installs globally (user-level) and `-y` skips confirmation prompts.

**Rule:** Do not install anything without the user's approval. Show the skill name, source, and command first, wait for the user to agree, then install.

## Common skill categories

| Category | Example keywords |
|----------|-------------------|
| Web Development | react, nextjs, typescript, css, tailwind |
| Testing | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| Documentation | docs, readme, changelog, api-docs |
| Code Quality | review, lint, refactor, best-practices |
| Design | ui, ux, design-system, accessibility |
| Productivity | workflow, automation, git |

## Tips for effective searches
1. **Use specific keywords:** "react testing" is better than just "testing".
2. **Try alternative terms:** If "deploy" finds nothing, try "deployment" or "ci-cd".
3. **Check popular sources:** Many skills come from `vercel-labs/agent-skills` or `ComposioHQ/awesome-claude-skills`.

## Example searches in Indonesian

Users often ask in Indonesian — translate their question into English keywords first before searching, because most skills are written in English:

| User says (Indonesian) | Search with |
|-------------------------|-------------|
| "gimana bikin video dari gambar?" | `npx skills find image to video` |
| "ada skill buat bikin animasi pendek?" | `npx skills find animation short film` |
| "cari skill buat subtitle otomatis" | `npx skills find subtitle transcription` |
| "bisa bantu potong video panjang jadi klip?" | `npx skills find video clip` |
| "ada skill buat nulis naskah?" | `npx skills find script writing` |

Answers to the user stay in the user's language, but the `npx skills` commands stay in English.

## Extra categories for video creators
Besides the common categories above, for video and animation creators try these keywords:
- video, animation, storyboard, prompt video
- subtitle, transcription, caption
- clip, short-form, vertical video
- character, keyframe, diorama

## When no skills are found
If no relevant skills exist:
1. Acknowledge that no existing skill was found.
2. Offer to help with the task directly using general capabilities.
3. Suggest the user could create their own skill with `npx skills init`.

Example:
```
I searched for skills related to "xyz" but didn't find any matches.
I can still help you with this task directly! Would you like me to proceed?

If this is something you do often, you could create your own skill:
npx skills init my-xyz-skill
```
