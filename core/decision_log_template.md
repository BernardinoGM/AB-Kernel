# Decision Log Template

## Purpose

Record founder decisions, AI-proposed decisions, and override decisions so the project keeps a visible reasoning trail instead of retrospective storytelling.

## Decision Types

- `founder_decision`
- `AI_proposed_decision`
- `override_decision`
- `mode_transition`
- `continue_pause_pivot`
- `external_commitment`

## Template

```md
decision_id:
date:
project_name:
related_task_id:
related_checkpoint_id:
decision_type:
decision_summary:
options_considered:
AI_recommendation_if_any:
founder_decision:
reason:
known_unknowns:
evidence_used:
risks_accepted:
override_form:
  typed_justification:
  linked_risk_log_entry:
  rollback_or_stop_condition:
follow_up_date:
```

## Rules

- Founder owns final decision.
- AI may propose options, not self-authorize.
- Override must be structured and logged.
- Decision log records founder reasoning, not AI certainty.

## Public-Safe Note

Keep the log focused on reasoning, evidence, and explicit choice. Do not let polished AI language replace decision ownership.
