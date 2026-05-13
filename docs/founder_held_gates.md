# Founder-Held Gates

Founder-held gates are the core control surface of the founder execution kernel.

## Gate Ownership

Gate belongs to founder.

Severity means founder attention required, not AI authority.

AB blocks AI autonomous execution beyond defined boundaries.

## Gate Levels

### Soft

Used when the work is still internal, reversible, and low-cost to inspect or unwind. AI may prepare the draft or structure, but the founder still owns acceptance.

### Hard

Used when the work is moving toward an external-facing draft, a lasting structural change, or a higher-cost mistake surface. Founder review is required before forward motion.

### Absolute

Used when the action would create a real-world effect, a live outside-party interaction, or a high-cost irreversible consequence. AI cannot perform the action. The founder must decide and act directly.

## Severity Derivation

Gate severity is derived by output destination, reversibility, ground truth, externality, and failure cost.

That means the same stage can carry different review requirements depending on where the output goes and how costly it is to be wrong.

This gate derivation model starts with output destination, not AI confidence.

## Override Requirements

High-risk override requires structure and logging. At minimum, the override form must include:

- typed justification
- decision_log entry
- risk_log entry
- rollback_or_stop condition

Founder can override direction, but high-risk override must be structured and logged.

## AI Cannot Self-Authorize

AI cannot self-authorize:

- autosend
- external commitment
- deploy
- pricing
- fundraising claims
- schema mutation
- secret handling

## Draft, Send, And Interaction Semantics

- `external_draft` = draft intended for external use; may require hard review
- `external_send` = actual send, post, or publish; absolute
- `external_interaction` = live outside-party conversation; absolute

## Why These Gates Exist

The gate is not there to block the founder. The gate is there to prevent AI from taking ambiguous momentum, weak evidence, or polished language and converting it into unauthorized action.
