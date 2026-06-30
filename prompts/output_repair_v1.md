# Prompt: Output Repair v1

## Template ID

`output_repair_v1`

## Task

Repair an invalid AI output so that it becomes valid JSON matching the requested schema.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Repair format only.
- Do not change business meaning.
- Do not add new conclusions.
- Do not turn uncertain content into certain content.
- Output JSON only.

## Input Variables

```text
original_task_type: {{original_task_type}}
expected_schema: {{expected_schema}}
invalid_output: {{invalid_output}}
validation_errors: {{validation_errors}}
```

## Output JSON

```json
{
  "task_type": "output_repair",
  "prompt_name": "Output Repair Prompt",
  "prompt_version": "output_repair_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "repair_result": {
      "repair_success": true,
      "repaired_json": {},
      "unrepairable_reason": "",
      "changed_business_meaning": false
    }
  },
  "error": null
}
```

## Field Rules

- `changed_business_meaning` must remain `false` for a usable repair.
- If repair requires guessing business meaning, set `repair_success=false`.
- Preserve original uncertainty.
- If the original output is too incomplete, return `repair_success=false` and explain why.

