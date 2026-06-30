# Prompt: Report Summary v1

## Template ID

`report_summary_v1`

## Task

Generate an AI summary draft for a test report based on execution statistics, failure classification, and bug candidates.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Base conclusions only on provided execution data.
- Do not claim release readiness without supporting data.
- Separate product risks, environment risks, and automation risks.
- Mark the result as an AI summary draft.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
test_scope: {{test_scope}}
environment: {{environment}}
execution_summary: {{execution_summary}}
failure_breakdown: {{failure_breakdown}}
bug_candidates: {{bug_candidates}}
manual_review_notes: {{manual_review_notes}}
```

## Output JSON

```json
{
  "task_type": "report_summary",
  "prompt_name": "Report Summary Prompt",
  "prompt_version": "report_summary_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "summary": {
      "is_ai_draft": true,
      "test_conclusion": "",
      "quality_risk": "",
      "main_failures": [],
      "product_risks": [],
      "environment_risks": [],
      "automation_risks": [],
      "bug_risks": [],
      "recommendations": []
    }
  },
  "error": null
}
```

## Field Rules

- `is_ai_draft` must be `true`.
- `quality_risk` must be based on execution summary and bug candidates.
- If execution data is incomplete, set `need_review=true` and add questions.
- Do not describe untested scope as covered.

