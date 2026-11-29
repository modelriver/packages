# sprint-lineup

`/sprint-lineup <task>` runs a big task as a supervised agent team:

1. Asks one or two connected questions to make the task clear.
2. Writes and shares a milestone plan (work split, team, gates, owner decisions with defaults, risks).
3. Starts the lineup: a shared team board, an engineering manager, a quality master, a security master and 3–5 workers (8 agents or fewer on a 4-CPU machine), each worker on its own branch and worktree.

Every change needs a quality OK, a security OK and the manager's approval on the same commit; the lead then runs the full test round, merges in milestone order and pushes. Heavy jobs share one lock, agents pause cleanly on usage limits, and an hourly watchdog resumes them.

## Install in Claude Code

```
/plugin marketplace add modelriver/packages
/plugin install sprint-lineup@modelriver
```

Then run `/sprint-lineup <your task>` in your repository.

## Other tools (Codex, Cursor and others)

Tools that read Agent Skills (`SKILL.md`) can load the skill. Copy it into your project:

```
git clone https://github.com/modelriver/packages
mkdir -p .agents/skills
cp -r packages/sprint-lineup/skills/sprint-lineup .agents/skills/
```

For all your projects, copy it to `~/.agents/skills/` instead. In Codex, call it with `$sprint-lineup`. In Cursor, type `/sprint-lineup`.

What works there: the clarifying questions and the milestone plan. What doesn't, as written: the agent team itself. It starts agents that message each other, which relies on Claude Code's team tools, so in other tools you run the plan's steps yourself.

## Files

- `skills/sprint-lineup/SKILL.md`: the skill.
- `skills/sprint-lineup/templates/`: templates for the team board and agent prompts.

Branching and paths follow your repository's CLAUDE.md.

## License

MIT. See [LICENSE](../LICENSE).
