# Codex SCRUB Skill

SCRUB is a context-management skill for long or branching Codex tasks:

- **S — Subagents:** isolate bounded research and return conclusions.
- **C — Cut:** leave a failed reasoning trajectory at the last good point.
- **R — Reduce:** checkpoint, then compact a healthy but oversized conversation.
- **U — Upload:** preserve verified state in `CHECKPOINT.md`.
- **B — Burn:** start a clean session from the checkpoint when the current one is no longer reliable.

The core rule is simple: write a cold-startable checkpoint before changing conversation state. Cut and Burn never authorize deleting or reverting files.

## Install

Ask Codex:

```text
$skill-installer install https://github.com/MichaelRDionne/codex-scrub-skill/tree/main/skills/scrub
```

Or copy `skills/scrub` into your personal Codex skills directory.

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
