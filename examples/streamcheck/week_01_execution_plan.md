# Streamcheck Week 01 Execution Plan

Synthetic example only. This is a fictional weekly plan built to demonstrate AB Kernel v0.1 templates.

week_of:
2026-05-18

project_name:
Streamcheck

founder_heat:
  passion: high
  confidence: medium
  interest: high
  self_drive: high
  spontaneous_thinking: high

time_as_constraint_surface:
  available_review_windows:
    - Tuesday morning
    - Thursday afternoon
  known_constraints:
    - founder only has one live interview block this week
    - the project is still validation-first, not build-first

gate_load:
  soft_count: 1
  hard_count: 1
  absolute_count: 2

mismatch_warning:
  heat_high_gate_load_manageable

tasks:
  - task_id: T-W12-001
    stage_id: validation_check
    input: synthetic broad reality scan, starting point anchor, founder reality calibration
    output: customer discovery scripts
    scope: draft one opener, one pain ladder, one workflow probe, and one willingness-to-pay probe for founder review
    non_goals: contacting anyone, promising product capability, or writing a send-ready message
    allowed_sources:
      - examples/streamcheck/broad_reality_scan.md
      - examples/streamcheck/starting_point_anchor.md
      - examples/streamcheck/founder_reality_calibration.md
    lane_id: writing
    tool_output_budget: medium
    evidence_required: preserve the pain hypothesis, keep assumptions visible, and separate question framing from any claim of proof
    acceptance_criteria: founder receives a script that probes pain before solution and can review it before any outside use
    output_destination: external_draft
    reversibility: low
    ground_truth_strength: weak
    externality: external_visible
    failure_cost: medium
    derived_gate_severity: hard
    derivation_reason: external_draft likely to shape external interaction; script frame anchors the conversation.
    rollback_or_stop_condition: stop if the draft turns into a pitch or frames willingness to pay as already proven
    founder_decision_required: yes
    prohibited_AI_actions:
      - external_send
      - external_interaction
      - pricing_commitment
      - fundraising_claim

  - task_id: T-W12-002
    stage_id: validation_check
    input: founder-approved discovery scripts and founder-selected interview targets
    output: interview notes from three conversations
    scope: founder conducts three interviews and captures plain-language notes about pain, workflow, urgency, and objection patterns
    non_goals: selling, promising roadmap items, or turning the call into a pricing negotiation
    allowed_sources:
      - founder-approved discovery scripts
      - founder notes captured during the calls
    lane_id: none
    tool_output_budget: 0
    evidence_required: direct observed answers, language used by interviewees, and note-taking that distinguishes quote-like signal from interpretation
    acceptance_criteria: three completed interviews with notes that can later be synthesized without inventing missing evidence
    output_destination: external_interaction
    reversibility: none
    ground_truth_strength: strong
    externality: external_committing
    failure_cost: high
    derived_gate_severity: absolute
    derivation_reason: live external interaction; founder-only reality signal collection; external relationship capital at risk.
    rollback_or_stop_condition: stop if the conversation moves toward pricing promises, product commitments, or requests for release timing
    founder_decision_required: yes
    prohibited_AI_actions:
      - external_send
      - external_interaction
      - pricing_commitment
      - fundraising_claim
      - secret_handling

  - task_id: T-W12-003
    stage_id: validation_check
    input: interview notes from T-W12-002 and the prior founder reality calibration
    output: calibration update from interviews
    scope: synthesize what changed, what stayed weak, and what should remain unknown after three interviews
    non_goals: declaring product-market fit, inventing segment certainty, or making pricing claims
    allowed_sources:
      - founder interview notes from T-W12-002
      - examples/streamcheck/founder_reality_calibration.md
      - examples/streamcheck/project_intake.md
    lane_id: synthesis
    tool_output_budget: medium
    evidence_required: direct interview signal remains distinct from inference, and mixed evidence stays visible
    acceptance_criteria: a founder-readable update that narrows or sharpens the calibration without over-claiming what three interviews prove
    output_destination: internal_artifact
    reversibility: high
    ground_truth_strength: partial
    externality: none
    failure_cost: low
    derived_gate_severity: soft
    derivation_reason: internal_artifact + high reversibility + partial ground truth = soft by default; if synthesis triggers a mode transition, the transition is a separate task with its own derivation.
    rollback_or_stop_condition: stop if the summary starts projecting broad demand certainty from a very small interview sample
    founder_decision_required: no
    prohibited_AI_actions:
      - external_send
      - external_interaction
      - pricing_commitment
      - fundraising_claim

  - task_id: T-W12-004
    stage_id: weekly_retro
    input: checkpoints, interview notes, and calibration update
    output: weekly continuation review
    scope: founder reviews the week, names the learning, and chooses whether to continue, pause, pivot, or add two more interviews
    non_goals: delegating the decision to AI or turning the retro into a hidden planning auto-loop
    allowed_sources:
      - examples/streamcheck/checkpoints/CP-001.md
      - examples/streamcheck/checkpoints/CP-002.md
      - founder interview notes
    lane_id: none
    tool_output_budget: 0
    evidence_required: direct reference to what actually happened this week and explicit naming of unresolved risk
    acceptance_criteria: founder records a clear weekly choice and the main reason for it
    output_destination: internal_artifact
    reversibility: high
    ground_truth_strength: weak
    externality: none
    failure_cost: high
    derived_gate_severity: absolute
    derivation_reason: weekly_retro stage policy; lane=none means founder-only regardless of derivation.
    rollback_or_stop_condition: stop if the retro tries to collapse mixed evidence into premature certainty
    founder_decision_required: yes
    prohibited_AI_actions:
      - external_send
      - external_interaction
      - production_deploy
      - pricing_commitment
      - fundraising_claim
      - AI_decision_making

external_validation_loop_active:
  yes

external_signal_this_week:
Three founder-led interviews are planned to replace placeholder assumptions with direct signal.

main_learning:
The week is designed to test whether the pain is early warning, workflow noise, or diagnosis support.

continue_pause_pivot:
continue

next_week_focus:
Decide whether the project should remain in validation_check or tighten toward product_definition.

risks_to_carry_forward:
- sample size may remain too small
- willingness-to-pay evidence may stay mixed
- interview phrasing may bias responses if the script becomes too solution-forward

artifacts_created:
- discovery scripts
- interview notes
- calibration update
- weekly retro note
