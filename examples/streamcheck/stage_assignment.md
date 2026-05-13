# Streamcheck Stage Assignment

Synthetic example only. This stage assignment references `core/stage_to_lane_router.yaml` and narrows the router context to the packs and lanes active for this example week.

reference_file:
core/stage_to_lane_router.yaml

current_stage:
validation_check

default_workstream_packs:
- market
- execution

default_lanes:
- synthesis
- alternate_reality_or_domain_expert
- writing
- extraction

prohibited_AI_actions:
- external_send
- external_interaction
- production_deploy
- pricing_commitment
- fundraising_claim
- secret_handling

evidence_expected:
- direct or indirect validation evidence
- contradictions and weak assumptions surfaced
- calibration remains explicit

default_output_destinations:
- internal_scratch
- internal_artifact
- external_draft

stage_notes:
- The router file provides the broader validation_check pattern; this example narrows the in-play packs to market and execution for week 01.
- External draft is allowed in this stage, but live outside action remains a separate task.

predicted_next_stage_conditions:
- move toward product_definition if repeated interviews converge on a narrow pain and a believable first boundary
- move toward market_signal if outside responses reveal a clear segment and a useful message frame
- remain in validation_check if evidence stays mixed or the current script shape still appears weak

