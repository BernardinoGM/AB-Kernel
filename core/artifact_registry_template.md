# Artifact Registry Template

## Purpose

Track what artifacts exist, where they came from, whether they are internal or external-facing, and whether they are safe to reuse.

## Artifact Types

- `reality_scan`
- `starting_point_anchor`
- `calibration_report`
- `project_intake`
- `atomic_task`
- `checkpoint`
- `decision_log`
- `risk_log`
- `draft`
- `code`
- `deck`
- `memo`
- `public_claim`

## Template

```md
artifact_id:
artifact_name:
artifact_type:
created_at:
created_by:
related_task_id:
related_checkpoint_id:
source_inputs:
destination:
  # internal_only | external_draft | external_send | public | hosted_only
status:
  # draft | reviewed | approved | archived | superseded
reuse_allowed:
  # yes | no | founder_review_required
private_data_present:
  # yes | no | unknown
external_use_risk:
  # low | medium | high
notes:
```

## Rules

- Internal artifact is not automatically external-safe.
- Public claim requires founder review.
- Hosted-only implementation details must not appear in public repo artifacts.

## Public-Safe Note

This registry helps separate existence from reuse. An artifact can exist, be useful, and still require founder review before any outside use.
