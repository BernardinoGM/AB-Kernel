# Atomic Task Template

## Purpose

Define the smallest executable AI task unit. If a task cannot be written without ambiguity, it is not ready for AI execution.

## When To Use

Use this after stage, lane, and activation mode are clear enough to assign one bounded task to AI. This is the pre-execution contract, not the execution trace.

## Atomic Task Rule

- one task
- one output
- one scope
- one acceptance standard
- one derived gate severity

## Template

```md
task_id:
project_name:
workstream:
stage_id:
task_title:
task_description:

input:
output:
scope:
non_goals:
allowed_sources:
allowed_files:
disallowed_actions:

lane_id:
tool_output_budget:
evidence_required:
acceptance_criteria:

# Gate derivation source fields
output_destination:
  # allowed values:
  # internal_scratch | internal_artifact | external_draft | external_interaction
  # external_send | code_branch | production | customer_data | irreversible_action

reversibility:
  # high | medium | low | none

ground_truth_strength:
  # strong | partial | weak | none

externality:
  # none | internal_only | external_visible | external_committing

failure_cost:
  # low | medium | high | catastrophic

derived_gate_severity:
  # soft | hard | absolute

derivation_reason:

rollback_or_stop_condition:

founder_decision_required:
prohibited_AI_actions:

override_required:
override_fields_if_applicable:
  typed_justification:
  decision_log_entry:
  risk_log_entry:
  rollback_or_stop_condition:
```

## Rules

- `derived_gate_severity` is never chosen directly.
- It must be derived from `core/activation_mode_classifier.md`.
- `output_destination` is the most decisive field.
- `external_draft` and `external_send` are not interchangeable.
- `external_interaction` is founder-attended by default.
- AI cannot self-authorize `external_send`, `external_interaction`, `production`, `customer_data`, `irreversible_action`, pricing, fundraising claims, legal commitments, or secret handling.

## Connects To

- `core/execution_checkpoint_template.md`

## Public-Safe Note

Keep this contract public-safe and synthetic. Use lane abstractions, explicit boundaries, and machine-readable enums.
