# Skill Scout: Right Skill, Found Fast

Find a proven agent skill before writing a fresh one. Scout a
public catalog, vet candidates on installs, source, stars, and
full content, show a short ranked list, and install only after
an explicit yes.

## How to use

1. Install a folder as a skill, or paste `SKILL.md` into a chat.
2. Describe a job in plain words, in English or Indonesian.
3. Review a shortlist with install counts and fit notes.
4. Approve a named package before any install runs.
5. Verify a fresh install with a sample prompt.

Example prompt: "Find a skill for cutting long video into
vertical clips with captions, vet options, and show install
commands. Do not install yet."

## Main functions

- Leaderboard scan at https://skills.sh/ before keyword search.
- Keyword search via `npx skills find`, scoped by owner if useful.
- Quality vetting: installs, source reputation, stars, full
  `SKILL.md` reading, license, overlap with installed skills.
- Ranked shortlist with exact install commands and catalog links.
- Install via `npx skills add <owner/repo@skill> -g -y` after yes.
- Indonesian request translation into English search keywords.
- Category map plus video-creator keyword ground.
- Empty-shelf path: direct help or `npx skills init` scaffold.
- Update path via `npx skills update`.

## Honest limits

- Catalog and CLI are external tools; offline use cannot scout.
- Install counts and stars shift over time; recheck live values.
- Popularity signals fit only loosely; reading content is mandatory.
- A reference catalog file may be absent from a given package.
- No install happens without explicit user approval, by design.

## Source and license

See `CREDITS.md` for inspiration credit. Package license: MIT,
see `LICENSE` in a repo root when present.
