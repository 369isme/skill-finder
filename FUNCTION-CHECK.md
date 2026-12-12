# Skill Scout: Right Skill, Found Fast

## Function check

| Capability | Origin | Status | Verification |
|---|---|---|---|
| Trigger on how-to and skill-search requests | Inspiration + existing | covered | Sample prompts in SKILL.md trigger section |
| Leaderboard scan before search | Inspiration + existing | covered | Workflow step 2 names skills.sh |
| Keyword search via Skills CLI | Inspiration + existing | covered via external tool | Run `npx skills find react performance` |
| Owner-scoped search | Inspiration + existing | covered via external tool | Run find with `--owner anthropics` |
| Quality vetting: installs, source, stars | Inspiration + existing | covered | Workflow step 4 checklist |
| Read full SKILL.md before install | Existing | covered | Workflow step 4, item 4 |
| License and overlap check | Existing, expanded | covered | Workflow step 4, items 5-6 |
| Ranked shortlist with commands and links | Inspiration + existing | covered | Output format block |
| Install only after explicit yes | Inspiration + existing | covered | Workflow step 6 plus guardrails |
| Global install flags `-g -y` explained | Existing | covered | Workflow step 6 |
| Post-install verification | Existing, expanded | covered | Workflow step 6 closing check |
| Update installed skills | Inspiration + existing | covered via external tool | Run `npx skills update` |
| Category map | Existing | covered | Category map section |
| Indonesian to English keyword translation | Existing | covered | Translation section with examples |
| Video-creator keyword ground | Existing | covered | Video section |
| Empty-shelf path plus init scaffold | Inspiration + existing | covered via external tool | Workflow step 7 |
| Curated catalog reference file | Existing | gap | Reference file is not inside a current package; SKILL.md says so honestly |
| Live install counts and stars | Inspiration | covered via external tool | Recheck catalog and GitHub live; values shift |
| Offline scouting | New ask | gap | Catalog and CLI need network access |

## Honest summary

Core scouting, vetting, and approval-gated install flow is
covered in guidance. Live search, install, and update depend on
Skills CLI plus network access. A curated catalog reference file
remains a gap in a current package, so a claim of full parity
would be false.
