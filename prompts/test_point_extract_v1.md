# Prompt: Test Point Extract v1

## Template ID

`test_point_extract_v1`

## Task

Generate test points from structured requirements.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Every test point must link to a requirement.
- Cover positive, negative, boundary, field validation, permission, business rule, state transition, API, UI, security, performance, and compatibility risks when relevant.
- Do not force irrelevant test point types onto every requirement.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
requirements: {{requirements}}
prd_parse_result: {{prd_parse_result}}
test_scope: {{test_scope}}
```

## Output JSON

```json
{
  "task_type": "test_point_extract",
  "prompt_name": "Test Point Extract Prompt",
  "prompt_version": "test_point_extract_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "test_points": [
      {
        "test_point_id": "TP-001",
        "requirement_id": "REQ-001",
        "title": "",
        "type": "positive",
        "description": "",
        "risk_level": "medium",
        "suggested_execution": "manual_review",
        "need_review": false,
        "source_requirement_id": "REQ-001"
      }
    ]
  },
  "error": null
}
```

## Field Rules

- `type` should be one of `positive`, `negative`, `boundary`, `field_validation`, `permission`, `business_rule`, `state_transition`, `api_risk`, `ui_risk`, `security`, `performance`, `compatibility`.
- `risk_level` should be one of `high`, `medium`, `low`.
- `suggested_execution` should be one of `api`, `ui`, `manual_review`.
- Use `need_review=true` when execution data, field rules, or acceptance criteria are incomplete.

