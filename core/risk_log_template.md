# Risk Log Template

## Purpose

Track risks that emerge from reality calibration, task execution, external commitments, and founder overrides.

## Risk Categories

- `reality_gap`
- `hallucination_risk`
- `external_commitment_risk`
- `legal_or_financial_risk`
- `reputational_risk`
- `technical_execution_risk`
- `founder_capacity_risk`
- `optionality_risk`

## Template

```md
risk_id:
date:
project_name:
related_task_id:
related_decision_id:
risk_category:
risk_description:
source:
  # observed | inferred | AI_flagged | founder_flagged | external_signal
severity:
  # low | medium | high | catastrophic
probability:
  # low | medium | high | unknown
reversibility:
  # high | medium | low | none
mitigation:
owner:
review_date:
status:
  # open | mitigated | accepted | closed
linked_override:
```

## Sophisticated Optionality Warning

Multiple active projects are allowed, but if none has a live external validation loop, the founder may be preserving optionality instead of committing.

This is a warning, not a shutdown rule.

## Public-Safe Note

Risks should stay legible even when they are uncomfortable. Hidden risk does not become low risk just because it was omitted from the log.
