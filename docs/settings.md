# Technical notes

## Settings and their effect
- STEP_LIMIT = 4: the agent stops after 4 steps, so it cannot loop forever or spend extra calls.
- ABSTAIN_THRESHOLD = 6.0: below this retrieval score the assistant declines instead of guessing.

## Evaluation (42 cases)
- Baseline (threshold 6.0): 37/42 passed.
- Changed threshold (4.0): 36/42 passed.

Raw runs are in eval/runs.jsonl and the cases are in eval/cases.json.
