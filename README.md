# Skill Finder

A skill for finding and installing other agent skills.

This name was chosen as the version of `find-skills` (vercel-labs/skills) — it works the same way: when the user asks "how do I do X" or "is there a skill for X", this skill helps find a matching skill, verify its quality, then offer to install it.

## How it works

1. Understand the user's need — domain and specific task
2. Check the leaderboard first at https://skills.sh/
3. Search with `npx skills find [query]`
4. Verify quality — install count (prefer 1K+), source reputation, GitHub stars, and the contents of its SKILL.md
5. Present the options to the user with name, purpose, install count, install command, and link
6. Install only after the user agrees: `npx skills add <owner/repo@skill> -g -y`

## Skills CLI commands

- `npx skills find [query] [--owner <owner>]` — find a skill
- `npx skills add <package>` — install a skill
- `npx skills update` — update all skills

Browse skills at: https://skills.sh/

## Source

See `CREDITS.md`. This version is written cleanly in English based on `find-skills` from vercel-labs/skills, not a raw copy.

## License

MIT — see `LICENSE`.
