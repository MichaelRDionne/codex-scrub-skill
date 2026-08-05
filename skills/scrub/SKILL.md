---
name: scrub
description: "Preserve and recover useful task context with the SCRUB workflow: Subagents, Cut, Reduce, Upload, and Burn. Use when the user says SCRUB, asks to checkpoint a task, wants to compact safely, needs to abandon a bad reasoning trajectory, wants a restartable handoff, or needs to start a clean session without losing verified progress."
---

# SCRUB

Keep long tasks reliable by putting verified state on disk before changing conversation state. Treat the checkpoint as the spine. Use Subagents for bounded noise, Reduce for healthy volume, Cut for a contaminated trajectory, and Burn for an overloaded or poisoned session.

## Safety And Placement

- Search the active project for an existing checkpoint or handoff convention. Reuse it instead of creating a competing format.
- Otherwise, write one `CHECKPOINT.md` in the project or task root and update it in place.
- Follow all project instructions about secrets, personal information, regulated data, and approved storage. If no authorized location exists, do not put sensitive content in a checkpoint; stop and request one.
- Keep mandatory rules in `AGENTS.md`, a skill, or checked-in project documentation. Treat generated memory as recall, not as the only source of required rules.
- Never delete, revert, reset, archive, or overwrite substantive work as part of Cut or Burn. Conversation cleanup does not authorize filesystem cleanup.

## Choose The Operation

Always perform Upload before Reduce, Cut, or Burn.

1. Use **Subagents** when authorized and when bounded research would otherwise flood the main thread: several independent lookups, more than roughly three files, or more than roughly 1,000 lines that are not needed verbatim later.
2. Use **Reduce** when the thread is heavy but its assumptions and direction remain sound.
3. Use **Cut** when a failed approach or disproven assumption contaminated later turns but a clearly identifiable last-good point remains.
4. Use **Burn** when the thread is overloaded or poisoned past a reliable Cut: repeated failed repairs, detected confabulation, conflicting instructions, or multiple stacked compactions.
5. Never Reduce a thread containing a known-wrong assumption. Compaction can preserve the error; use Cut or Burn.

## Upload

Before any conversation-state change and before ending a long session:

1. Read the existing checkpoint when present.
2. Reconcile it against current files, tests, decisions, and blockers.
3. Update it in place using the schema below.
4. Use an absolute date and time rather than relative terms such as `today`.
5. Make `Next` concrete enough that a fresh agent can begin without reconstructing the conversation.
6. Keep at most the two most recent `## Burned` notes.

```markdown
# Checkpoint — <task slug>
Updated: <absolute date and time>
Status: in-progress | blocked | done
Goal: <one sentence>

## Done
- <verified result; name files touched when applicable>

## Stale
- <files or conclusions from cut trajectories; do not trust without review>

## Decisions
- <decision — reason>

## Next
1. <first cold-startable action>

## Open
- <question, blocker, or risk>

## Constraints
- <rules currently in force>

## Burned <absolute date and time>
- <what was wrong and what must not be retried>
```

The checkpoint passes only when a fresh session with the file and project can resume from `Next` without asking what happened.

## Subagents

Delegate only bounded work whose raw exploration does not belong in the main thread.

- Use subagents only when the user, project instructions, or active skill authorizes them and the current Codex surface supports them.
- Keep the main agent responsible for the goal, decisions, writes, and final verification.
- Give write-capable agents explicit file ownership and warn them not to revert other work.
- Restate applicable safety constraints because a subagent may not receive full conversational context.
- Request conclusions rather than raw logs.

Use this prompt shape:

```text
Task: <one bounded question>
Return: conclusion only, no more than <N> lines, with file references when useful.
Constraints: read-only unless ownership is explicit; protect sensitive data; do not delete files; do not broaden scope.
```

Subagents can improve focus and speed but may consume more total tokens. Use them for context isolation, not as an automatic cost-saving mechanism.

## Reduce

Use Reduce for volume, not correctness failures.

1. Update and verify the checkpoint.
2. Tell the user: `Checkpoint updated — this is a good moment to compact.`
3. Recommend the current surface's manual compaction control only when positively verified. Otherwise, let normal compaction occur after the checkpoint exists.
4. If automatic compaction occurs first, reconstruct the checkpoint immediately from surviving context and filesystem evidence.

The agent prepares Reduce; the user invokes the conversation control.

## Cut

Use Cut for a bad trajectory when a clean prefix still exists.

1. Update the checkpoint and list dead-end artifacts under `Stale`.
2. Identify the exact last-good message or decision.
3. Recommend backtracking or forking from that point only when the current surface supports it.
4. If the surface can fork only from the current tip, use Burn instead. A tip fork copies the contaminated tail and is not a Cut.
5. Leave failed-path files in place and flagged. Treat reverting files as a separate, explicitly authorized operation.

The agent prepares Cut; the user invokes the conversation control.

## Burn

Use Burn when a reliable Cut is no longer possible.

1. Update the checkpoint.
2. Append a `## Burned` note describing the failure and what not to retry.
3. Verify that `Next` starts from a clean, evidence-backed action.
4. Recommend a new session rather than a branch from the contaminated tip.
5. Supply this exact opening line:

```text
Read CHECKPOINT.md and continue from Next.
```

Never delete files, perform a destructive reset, erase memories, or hide prior work as part of Burn.

## Closeout

Report:

- checkpoint path;
- operation completed or recommended;
- stale artifacts, if any;
- exact next action;
- whether the user must invoke compact, fork/backtrack, or a new session.
