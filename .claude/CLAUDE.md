## Agent skills

The engineering skills are in `.claude/skills/` (Matt Pocock's, from aihero.dev). Their config is in the hidden `.agents/` folder. The skills, this file, `.agents/` and `.scratch/` are all committed, so sessions in the cloud have them too.

### Issue tracker

None: this is a hobby project with no ticketing system. Specs and tickets are markdown files in `.scratch/`, committed like the rest of the repo. See `.agents/issue-tracker.md`.

### Triage labels

The five default labels, recorded as `Status:` lines in the `.scratch/` files: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `.agents/triage-labels.md`.

### Domain docs

Single-context, kept in `.agents/` (`.agents/GLOSSARY.md`, `.agents/adr/`), not at the repo root. See `.agents/domain.md`.
