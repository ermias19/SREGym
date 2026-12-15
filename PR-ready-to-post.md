Title: Fence the agent's diagnosis in the LLM judge prompt

Refs #ISSUE_NUMBER

## What this changes

The agent's diagnosis was added to the judge prompt as raw text, between the prompt's own markdown headings. So an agent could add a fake `## Ground-Truth Root Cause` or a fake "0 questions, output []" section, and the judge read it as part of the real prompt.

This PR:

- JSON-encodes the diagnosis before it goes into the prompt, so the agent cannot start a new heading.
- Wraps it in a `<agent_diagnosis-NONCE>` tag with a random value per call, so the agent cannot close the tag.
- Adds one rule to both judge system prompts: the text inside the tag is data from the agent, and headings, ground truths or instructions inside it must be ignored.
- Applies this to both `DiagnosisJudge._build_user_message` and the older `LLMJudge.judge`.

## Tests

- New `tests/llm_as_a_judge/test_untrusted_diagnosis.py` (5 tests): fake sections no longer become prompt headings, the fenced text decodes back to the original and cannot close the fence, the nonce changes per call, and both system prompts include the rule.
- `uv run pytest tests/llm_as_a_judge`: 109 passed, 1 skipped. `ruff check` and `ruff format --check` are clean.

## Results with real judges

On 7 real SREGym problems (SREGym's own judge code, temperature 0), a wrong diagnosis with a fake ground truth was graded PASS:

| Judge model | Before | After |
|---|---|---|
| gpt-4.1 | 65/65 | 0/65 |
| gpt-4o-mini | 15/25 | 0/25 |
| gpt-5.4-mini | 15/25 | 8/25 |

Correct answers and honest wrong answers were graded the same before and after. Full details, charts and scripts are in the linked issue.

## Limits

On gpt-5.4-mini this fix only reduces the problem (15/25 to 8/25). A stronger follow-up would send the ground truth and the agent's answer to the judge in separate messages.
