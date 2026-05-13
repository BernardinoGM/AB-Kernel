# Activation Mode Classifier

## Purpose

Classify each active workstream into one of four activation modes:

- `exploration`
- `validation`
- `execution`
- `external_commitment`

The goal is not to trap the founder in a rigid workflow. The goal is to name the operating posture of the workstream so AI help, founder attention, and later task routing stay aligned.

## When To Use

Use this after `core/project_intake.md` exists and before breaking work into lower-level tasks. A single project can have multiple active workstreams, and different workstreams can sit in different activation modes at the same time.

Examples:

- product workstream in `execution`
- market workstream in `validation`
- funding workstream in `exploration`

The classifier does not block founder choice. It records the current posture so later routing stays honest.

## Required Inputs

- `project_intake`
- `founder_reality_calibration`
- `starting_point_anchor`
- `active_workstream`

## Four Activation Modes

### exploration

Definition:
Early searching, framing, comparison, and edge-finding work where the project is still opening up the landscape rather than narrowing toward a firm move.

Allowed AI actions:

- broad scan and synthesis
- structured note creation
- assumption mapping
- position map drafting
- disagreement surfacing
- question generation

Prohibited AI autonomous actions:

- external send
- live outside-party interaction
- deployment
- pricing commitment
- fundraising claim
- secret handling

Default founder attention level:
Periodic review. Founder should inspect the map and questions, but AI can do most of the first-pass digging.

Evidence expectation:
Mixed and uneven evidence is normal. Weak signals should stay labeled as weak.

Common next file:
`core/broad_reality_scan.md`

### validation

Definition:
The workstream has a real hypothesis and needs sharper testing, comparison, contradiction, or calibration before moving into active build or external commitment.

Allowed AI actions:

- contradiction finding
- evidence sorting
- calibration drafting
- constraint extraction
- comparable pattern analysis
- draft preparation for founder review

Prohibited AI autonomous actions:

- external send
- live outside-party interaction
- deployment
- pricing commitment
- fundraising claim
- secret handling

Default founder attention level:
Regular review. Founder should stay close because the work is moving from possibility toward decision pressure.

Evidence expectation:
Some direct evidence should exist, but partial evidence and open questions are still expected.

Common next file:
`core/founder_reality_calibration.md`

### execution

Definition:
The workstream is past broad debate and is now turning plans into reversible artifacts, structured outputs, or bounded implementation work.

Allowed AI actions:

- internal artifact drafting
- structured execution support
- bounded implementation work
- reversible file edits
- test-supported branch work
- packaging of evidence for review

Prohibited AI autonomous actions:

- external send
- live outside-party interaction
- deployment
- pricing commitment
- fundraising claim
- schema mutation without explicit founder approval
- secret handling

Default founder attention level:
Focused checkpoints. Founder does not need to hover over every step, but founder review should stay explicit at meaningful boundaries.

Evidence expectation:
Evidence should be specific enough to justify the work and precise enough to verify whether the output helped.

Common next file:
`core/stage_to_lane_router.yaml`

### external_commitment

Definition:
The workstream is preparing artifacts that shape outside perception, outside action, or irreversible operating posture, even if the final send or live action has not yet happened.

Allowed AI actions:

- external draft preparation
- structured review packaging
- contradiction spotting
- claim hardening
- decision support for founder review

Prohibited AI autonomous actions:

- external send
- live outside-party interaction
- deployment
- pricing commitment
- fundraising claim
- payment commitment
- legal commitment
- secret handling

Default founder attention level:
High attention. Founder review is expected before the work moves forward.

Evidence expectation:
Claims should be backed, contradictions should be visible, and uncertainty should be explicit.

Common next file:
`core/stage_to_lane_router.yaml`

## Gate Derivation Matrix

| Task profile | Derived gate severity | Notes |
|---|---|---|
| `internal_scratch` + `reversibility:high` + `ground_truth:strong` | `soft` | AI proceeds with notification |
| `internal_artifact` + `reversibility:high/medium` + `ground_truth:partial` | `soft` by default; `hard` if output flows to external next task | hard upgrade triggered by next task's destination |
| `code_branch` with tests + revert path available | `soft` | revert is the safety net |
| architecture / data model / core boundary changes | `hard` | reversible but expensive to undo |
| `external_draft` likely to shape external interaction | `hard` | drafting only; sending or live use is a separate task |
| `production_deploy` | `absolute` | irreversible without explicit rollback action |
| `customer_data` schema mutation | `absolute` | data corruption not always reversible |
| `external_send` message / outreach / public post | `absolute` | sending is the irreversible step |
| `external_interaction` live outside-party conversation | `absolute` | founder-only; relationship capital at stake |
| investor / legal / pricing / NDA / payment / public claim | `absolute` | reputational + legal irreversibility |

## Derivation Rule

- match `output_destination` first
- cross-check `reversibility`, `ground_truth_strength`, `externality`, `failure_cost`
- escalate if properties conflict
- write `derived_gate_severity` and `derivation_reason` into atomic task later

## Override Rule

Founder may downgrade a derived severity only via:

- typed justification
- decision_log entry
- risk_log entry
- rollback_or_stop condition

## Connects To

- `core/stage_to_lane_router.yaml`
- `core/atomic_task_template.md`

## Public-Safe Note

Use public-safe language only. This file describes operating posture and derivation rules. It does not include vendor truth, private business information, or hosted-only behavior.
