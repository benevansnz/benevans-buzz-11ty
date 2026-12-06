# Skills from aihero.dev

Matt Pocock's skills ([mattpocock/skills](https://github.com/mattpocock/skills),
MIT, see `LICENSE`), copied from `~/.claude/skills` at upstream commit
`6f7f783`, so Claude Code sessions in the cloud have them as well. On the Mac,
the copies in `~/.claude/skills` are used instead, because a personal skill
takes priority over a project skill with the same name.

After `npx skills update`, copy them again from the repo's root:

```bash
jq -r '.skills | to_entries[] | select(.value.source=="mattpocock/skills") | .key' ~/.agents/.skill-lock.json | while read -r s; do rm -rf ".claude/skills/$s"; cp -R ~/.claude/skills/"$s" .claude/skills/; done
```

Their config for this repo is committed too: the Agent skills block in
`.claude/CLAUDE.md`, and `.agents/` (the issue tracker, triage labels, domain
docs and glossary). Specs and tickets go in `.scratch/`, which is committed
as well.
