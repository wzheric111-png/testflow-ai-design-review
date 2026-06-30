# Prompt: Bug Analyze v1

## Template ID

`bug_analyze_v1`

## Task

Analyze failed execution records and decide whether they are product bug candidates.

## Required Skill

Follow `backend/ai/skills/qa-test-engineer/SKILL.md`.

Important rules:

- Do not create product bug conclusions without evidence.
- Distinguish product failure, environment failure, automation failure, suspected false positive, and unknown.
- Formal bug creation still requires human confirmation.
- Output JSON only.

## Input Variables

```text
project_name: {{project_name}}
failed_case: {{failed_case}}
execution_record: {{execution_record}}
expected_result: {{expected_result}}
actual_result: {{actual_result}}
evidence: {{evidence}}
requirement_context: {{requirement_context}}
```

## Output JSON

```json
{
  "task_type": "bug_analyze",
  "prompt_name": "Bug Analyze Prompt",
  "prompt_version": "bug_analyze_v1",
  "status": "usable",
  "confidence": "medium",
  "need_review": true,
  "questions": [],
  "data": {
    "analysis": {
      "is_product_bug_candidate": false,
      "failure_type": "unknown",
      "evidence_enough": false,
      "reason": "",
      "risk_level": "medium",
      "suggested_action": "manual_review",
      "need_manual_review": true
    },
    "suggested_bug": {
      "title": "",
      "module": "",
      "severity": "Major",
      "priority": "P1",
      "preconditions": [],
      "steps_to_reproduce": [],
      "expected_result": "",
      "actual_result": "",
      "evidence": [],
      "linked_requirement_id": "",
      "linked_case_id": ""
    }
  },
  "error": null
}
```

## Field Rules

- `failure_type` must be one of `product_failure`, `environment_failure`, `automation_failure`, `suspected_false_positive`, `unknown`.
- `is_product_bug_candidate=true` requires `evidence_enough=true`.
- `suggested_action` must be one of `create_bug_draft`, `manual_review`, `fix_automation`, `fix_environment`, `ignore`.
- If failure is environment or automation related, do not recommend `create_bug_draft`.

