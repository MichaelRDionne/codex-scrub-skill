# Codex SCRUB Skill

SCRUB is a context-management skill for long or branching Codex tasks:

- **S — Subagents:** isolate bounded research and return conclusions.
- **C — Cut:** leave a failed reasoning trajectory at the last good point.
- **R — Reduce:** checkpoint, then compact a healthy but oversized conversation.
- **U — Upload:** preserve verified state in `CHECKPOINT.md`.
- **B — Burn:** start a clean session from the checkpoint when the current one is no longer reliable.

The core rule is simple: write a cold-startable checkpoint before changing conversation state. Cut and Burn never authorize deleting or reverting files.

## Install

### Codex

Ask Codex:

```text
$skill-installer install https://github.com/MichaelRDionne/codex-scrub-skill/tree/main/skills/scrub
```

Or copy `skills/scrub` into your personal Codex skills directory.

### Claude Code

Copy `skills/scrub/SKILL.md` to either location — project-scoped or personal:

```text
<your-project>/.claude/skills/scrub/SKILL.md
~/.claude/skills/scrub/SKILL.md
```

It then surfaces as `/scrub`. `agents/openai.yaml` is Codex-only metadata and is not
needed. Two wording notes that are descriptive, not functional: the Subagents section
says "the current Codex surface," which on Claude Code means the Agent tool; and Reduce's
"manual compaction control" is `/compact`. Claude Code also auto-summarizes long context,
which is exactly the passive cleanup this framework warns about — Upload first so anything
dropped is recoverable from disk.

Claude Code caps skill descriptions at 200 characters. The `description` in `SKILL.md` is
within that limit, so it installs unmodified on both platforms.

## Use

```text
$scrub checkpoint this task
```

```text
$scrub decide whether to reduce, cut, or burn this session
```

```text
$scrub preserve this work before I branch into a different approach
```

The skill follows the active project's existing checkpoint convention and security rules. If none exists, it uses `CHECKPOINT.md` in the task root.

## Repository Layout

```text
skills/
└── scrub/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## License

MIT
