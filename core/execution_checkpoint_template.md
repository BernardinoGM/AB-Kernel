# Execution Checkpoint Template

## Purpose

Capture what happened after an atomic task runs. The checkpoint is the execution trace, not a status update.

## When To Use

Use this immediately after an atomic task completes, stops, or reaches a founder-waiting point. The checkpoint exists so later review can inspect what actually happened rather than rely on memory.

## Template

```md
checkpoint_id:
task_id:
created_at:
stage_id:
lane_id:

input_used:
output_created:
changed_files:
files_not_touched:
commands_run:
tests_or_checks_run:
results:
evidence_links_or_paths:
decisions_made_by_AI:
decisions_requiring_founder:
failed_approaches:
confusion_or_uncertainty:
risk_flags:
remaining_work:
gate_status:
  # soft_notified | hard_waiting | absolute_founder_only | completed | stopped
commit_status:
  # not_applicable | uncommitted | committed | blocked
next_action:
```

## Rules

- Do not hide failed approaches.
- Do not convert confusion into polished certainty.
- If AI is confused, emit `confusion_or_uncertainty`.
- If `output_destination` changes, create a new atomic task.
- Checkpoint does not approve itself.

## Public-Safe Note

Record what happened plainly. Keep it traceable, scoped, and free of hidden implementation or private operating details.
