# TestFlow AI - AI 接入设计资料

本资料包用于整理 TestFlow AI 中 AI 接入相关的设计内容，便于进行方案讨论和技术参谋。

## 目录结构

```text
docs/
  AI 接入相关设计说明

skills/
  AI 测试工程师 Skill 规则

prompts/
  PRD 解析、需求拆解、测试点生成、测试用例生成、Bug 分析、报告总结等 Prompt 模板
```

## docs

`docs` 目录放置面向方案讨论的说明文档：

- `AI接入_Skill说明.md`
- `AI接入_Prompt模板说明.md`
- `AI接入_OutputRepair说明.md`

## skills

`skills` 目录放置 AI 测试工程师规则。

当前包含：

```text
skills/qa-test-engineer/SKILL.md
```

该 Skill 用于约束大模型在 PRD 解析、需求拆解、测试点生成、测试用例生成、执行结果分析、Bug 分析和测试报告总结中的行为。

## prompts

`prompts` 目录放置 AI 调用模板。

当前包含：

- `prd_parse_v1.md`
- `requirement_split_v1.md`
- `test_point_extract_v1.md`
- `case_generate_v1.md`
- `bug_analyze_v1.md`
- `report_summary_v1.md`
- `output_repair_v1.md`

## 说明

本资料包只包含 AI 接入设计相关内容，不包含完整项目代码、配置密钥、数据库文件或运行环境文件。

