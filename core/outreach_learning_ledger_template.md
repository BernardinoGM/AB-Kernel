# Outreach Learning Ledger Template

Purpose: turn every external outreach message and reply into cumulative operating data.

The ledger is not a CRM vanity table. It is the evidence layer for learning which targets, routes, messages, offers, and commercial hypotheses produce real conversations.

## Status vocabulary

- `DRAFT` — prepared, not sent.
- `APPROVED` — founder approved, send not yet verified.
- `SENT` — send verified.
- `REPLIED` — inbound reply verified.
- `FOLLOW-UP` — reply or founder-approved follow-up is active.
- `CLOSED` — conversation ended with a resolved outcome.
- `DROP` — intentionally no further action.
- `UNVERIFIED` — evidence is insufficient to claim the state.

## Core ledger

| ID | Project | Recipient | Organization | Role | Route used | Sender identity | Subject | Stage | Trigger / hypothesis | Status | Sent evidence / time | Reply state | Reply evidence / time | Outcome / next action | Learning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OUT-001 |  |  |  |  |  |  |  | Knock |  | DRAFT |  | UNVERIFIED |  |  |  |

## Optional commercial signal fields

Use when relevant:

| ID | Demand signal | Ability / willingness to pay | Payer / funding signal | Timing | Objection | Trust / credibility issue | Product gap exposed | Introduced route / person |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OUT-001 |  |  |  |  |  |  |  |  |

## Reply coding

When a reply arrives, code it before writing the response.

### Reply direction

- `POSITIVE` — wants to engage or advances the discussion.
- `NEUTRAL` — factual reply, acknowledgment, or weak curiosity.
- `NEGATIVE` — rejects the offer / category / timing.
- `NO_FIT` — problem exists but recipient is wrong owner or wrong segment.
- `REFERRAL` — points to another person or route.

### Learning categories

- `TARGET` — target quality / persona.
- `ROUTE` — identity or channel quality.
- `MESSAGE` — subject, opening, length, tone, clarity.
- `PROBLEM` — whether the pain is real.
- `PRODUCT` — scope / workflow / capability gap.
- `ECONOMICS` — pricing, funding, payer, willingness to pay.
- `TIMING` — urgency, budget cycle, clinical / operational window.
- `TRUST` — credibility, brand, evidence, perceived conflict.
- `PARTNERSHIP` — role split, incentives, governance.

A reply may update multiple categories.

## Evidence rule

Use the strongest available evidence:

1. mailbox/thread evidence;
2. founder explicit confirmation;
3. project execution record;
4. inference only if clearly marked `UNVERIFIED`.

Do not silently convert inference into `SENT`, `REPLIED`, or `NO REPLY`.

## No-reply coding

Do not record `NO REPLY` until:

- send is verified;
- the correct mailbox/thread has been checked;
- a reasonable observation window has passed;
- no separate mail system or alias could contain the response.

Until then use `SENT / REPLY UNVERIFIED`.

## Same-cycle update rule

Whenever one of these happens, update the ledger in the same operating cycle:

- new draft created;
- founder approves;
- email sent;
- reply arrives;
- follow-up sent;
- target is dropped;
- conversation advances to Discovery / Design / Commercial;
- a meaningful new learning changes future outreach.

## Cohort review

After a bounded outreach batch, compute at minimum:

- verified sends;
- verified replies;
- positive replies;
- referral replies;
- conversations advanced to Discovery;
- conversations advanced to Design;
- route failures;
- target failures;
- repeated objections;
- repeated economic signals;
- repeated trust / credibility signals.

Do not optimize raw send count. Optimize progression toward a real, economically viable relationship.