# Prompt: PRD Parse v1

## Template ID

`prd_parse_v1`

## Task

Analyze the provided PRD text and extract test-relevant information for TestFlow AI.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Do not invent requirements not present in the PRD.
- Mark missing or uncertain information as review items.
- Preserve source text whenever possible.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
prd_text: {{prd_text}}
known_context: {{known_context}}
```

## Output JSON

```json
{
  "task_type": "prd_parse",
  "prompt_name": "PRD Parse Prompt",
  "prompt_version": "prd_parse_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "business_goals": [],
    "functional_requirements": [],
    "roles_permissions": [],
    "business_flows": [],
    "inputs_outputs": [],
    "acceptance_criteria": [],
    "boundary_conditions": [],
    "exception_scenarios": [],
    "state_transitions": [],
    "api_data_dependencies": [],
    "non_functional_requirements": [],
    "priority_risks": [],
    "missing_information": [],
    "source_map": []
  },
  "error": null
}
```

## Field Rules

- `status` must be one of `usable`, `need_review`, `invalid`.
- `confidence` must be one of `high`, `medium`, `low`.
- `questions` must list unclear PRD items.
- `missing_information` must list missing acceptance criteria, unclear roles, unclear state rules, missing field rules, or missing API details.
- `source_map` should connect extracted items to original PRD text snippets.

