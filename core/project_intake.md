# Project Intake

## Purpose

Project Intake is the lightweight project declaration that happens after the broad reality scan, starting point anchor, and founder reality calibration.

It records what the project is, what stage it is in, what move is intended this week, what constraints matter, which workstreams are active, and which decisions remain founder-held.

## When To Use

Use this once the founder has enough reality context to declare an active project without pretending the whole path is already known.

This is the transition from exploration into structured execution preparation.

## Prompt To Run This Step

Copy, paste, and fill the bracketed fields:

```text
Help me write a lightweight Project Intake for this project.

project_name: [project name]
one_line_description: [one sentence]

Instructions:
- use the broad reality scan, starting point anchor, and founder reality calibration as inputs
- keep the declaration lightweight and practical
- do not over-specify future work
- identify the current stage honestly
- name the intended move for this week
- keep founder-only decisions explicit
- record autonomy preference, but do not assume automation
- keep the result public-safe

Return the result in this structure:
- project_name
- one_line_description
- current_stage
- this_week_intended_move
- existing_assets
- constraints
- active_workstreams
- founder_only_decisions
- autonomy_preference
```

## Required Fields

- `project_name`
- `one_line_description`
- `current_stage`
  - `exploration`
  - `validation_check`
  - `product_definition`
  - `market_signal`
  - `funding_readiness`
  - `execution_build`
  - `external_commitment_prep`
  - `review_ship`
  - `weekly_retro`
- `this_week_intended_move`
- `existing_assets`
- `constraints`
  - `time`
  - `money`
  - `dependencies`
  - `founder_availability`
- `active_workstreams`
  - `product`
  - `market`
  - `funding`
  - `execution`
- `founder_only_decisions`
- `autonomy_preference`
  - `notify_on_soft`
  - `silent_on_soft`
  - `notify_on_all`

Autonomy preference note: v0.1 records preference only. It does not automate behavior. Hard and absolute gates remain founder-attended regardless of preference.

## Template

```md
# Project Intake

project_name:
one_line_description:
current_stage:
this_week_intended_move:

existing_assets:
- asset:

constraints:
- time:
- money:
- dependencies:
- founder_availability:

active_workstreams:
- product:
- market:
- funding:
- execution:

founder_only_decisions:
- decision:

autonomy_preference:
- notify_on_soft:
- silent_on_soft:
- notify_on_all:
```

## Connects To Next File

This connects to `core/activation_mode_classifier.md`.

## Public-Safe Note

Keep entries public-safe and synthetic. Do not place private names, hidden deal details, non-public operating data, or secret material in this file.
