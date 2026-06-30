# Prompt: Requirement Split v1

## Template ID

`requirement_split_v1`

## Task

Split PRD analysis results into structured, testable requirements.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- One requirement should describe one clear behavior or rule.
- Do not merge permissions, state transitions, business rules, and normal functions into one vague item.
- Mark unclear or untestable requirements for review.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
prd_text: {{prd_text}}
prd_parse_result: {{prd_parse_result}}
existing_requirements: {{existing_requirements}}
```

## Output JSON

```json
{
  "task_type": "requirement_split",
  "prompt_name": "Requirement Split Prompt",
  "prompt_version": "requirement_split_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "requirements": [
      {
        "requirement_id": "REQ-001",
        "title": "",
        "description": "",
        "type": "functional",
        "priority": "P1",
        "status": "pending_confirm",
        "testable": true,
        "acceptance_criteria": [],
        "related_fields": [],
        "related_roles": [],
        "related_apis": [],
        "related_pages": [],
        "questions": [],
        "source_text": ""
      }
    ]
  },
  "error": null
}
```

## Field Rules

- `type` should be one of `functional`, `permission`, `business_rule`, `state_transition`, `data_rule`, `non_functional`, `integration`, `unknown`.
- `priority` should be one of `P0`, `P1`, `P2`, `P3`.
- `status` should be one of `pending_confirm`, `need_more_info`, `confirmed_suggestion`.
- `testable=false` requires at least one question explaining why.

