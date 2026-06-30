# Prompt: Case Generate v1

## Template ID

`case_generate_v1`

## Task

Generate reviewable test case drafts from requirements and test points.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Test cases are drafts and must remain human-confirmable.
- Do not invent APIs, pages, selectors, credentials, or business rules.
- Use `manual_review` or `automation_ready=false` when execution data is incomplete.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
requirements: {{requirements}}
test_points: {{test_points}}
environment_config: {{environment_config}}
known_api_docs: {{known_api_docs}}
known_ui_pages: {{known_ui_pages}}
```

## Output JSON

```json
{
  "task_type": "case_generate",
  "prompt_name": "Case Generate Prompt",
  "prompt_version": "case_generate_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "cases": [
      {
        "case_id": "TC-001",
        "requirement_id": "REQ-001",
        "test_point_id": "TP-001",
        "title": "",
        "type": "positive",
        "priority": "P1",
        "preconditions": [],
        "steps": [],
        "test_data": {},
        "expected_result": "",
        "execution_type": "manual_review",
        "automation_ready": false,
        "need_review": true,
        "api_config": null,
        "ui_steps": [],
        "source_requirement_id": "REQ-001"
      }
    ]
  },
  "error": null
}
```

## Field Rules

- `type` should match the related test point type when possible.
- `execution_type` must be one of `api`, `ui`, `manual_review`.
- `automation_ready=true` requires enough API config or UI steps to execute.
- `api_config` must be `null` unless method, path or URL, expected status, and required auth context are known.
- `ui_steps` must be an array of structured actions and must be empty when selectors or page flow are unknown.

