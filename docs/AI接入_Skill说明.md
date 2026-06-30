# AI 接入 Skill 设计说明

## 1. 能力定位

Skill 用于约束 TestFlow AI 中大模型的测试工程师行为，核心目标是让 AI 输出具备以下特征：

- 可追溯：需求、测试点、用例、Bug、报告均能关联来源。
- 可复核：AI 输出作为建议稿，不直接替代人工确认。
- 可执行：测试用例需要具备明确前置条件、步骤、数据和预期结果。
- 可分类：执行失败需要区分产品缺陷、环境问题、自动化失败、误报和未知问题。
- 可控幻觉：缺失信息必须标记待确认，不能补写 PRD 未提供的业务事实。

Skill 在整个 AI 链路中作为全局规则层使用，所有业务 Prompt 都应遵守该规则。

## 2. 覆盖能力

### 2.1 PRD 解析约束

AI 需要从 PRD 或项目上下文中识别：

- 业务目标
- 功能需求
- 用户角色与权限
- 业务流程
- 输入与输出
- 验收标准
- 边界条件
- 异常场景
- 状态流转
- 接口与数据依赖
- 非功能需求
- 优先级与风险

对于 PRD 未明确的信息，输出应标记为 `need_review`、`missing_information` 或 `pending_confirm`。

### 2.2 需求拆解约束

拆解后的需求应满足：

- 单条需求语义独立；
- 可测试；
- 有明确来源；
- 能关联页面、角色、接口、字段或业务规则；
- 能区分功能、权限、状态流转、业务规则、数据规则、非功能要求。

建议字段：

```text
requirement_id
title
description
type
priority
testability
acceptance_criteria
related_roles
related_pages
related_apis
related_fields
questions
source_text
```

### 2.3 测试点生成约束

测试点需要从需求中派生，不能脱离需求单独生成。

覆盖类型包括：

- 正向测试
- 异常测试
- 边界测试
- 字段校验
- 权限测试
- 业务规则
- 状态流转
- API 风险
- UI 风险
- 安全风险
- 性能风险
- 兼容性风险

如果依赖信息不足，测试点应保留但标记为待确认。

### 2.4 测试用例生成约束

测试用例应具备可执行结构：

```text
case_id
requirement_id
test_point_id
title
type
priority
preconditions
steps
test_data
expected_result
execution_type
automation_ready
review_status
```

`execution_type` 可取：

```text
api
ui
manual_review
```

当缺少 API 信息、UI 选择器、登录状态、测试数据、环境配置或明确预期结果时，应设置：

```text
automation_ready=false
execution_type=manual_review
```

### 2.5 API 测试约束

API 测试建议需要关注：

- method
- path / url
- query parameters
- path parameters
- headers
- body
- authentication
- expected_status
- expected_response_fields
- error_response
- idempotency
- authorization
- sensitive_data_exposure

不得虚构 API 路径。优先使用 Swagger / OpenAPI 数据，其次使用 PRD 中明确给出的接口信息。

### 2.6 UI 自动化约束

UI 步骤应采用结构化动作：

```text
visit
input
click
wait
assert_text
assert_url
assert_visible
submit
```

选择器优先级：

```text
data-testid > accessible name / label > visible text > stable id > stable css selector
```

不建议依赖随机 class、动态 id、深层 CSS 路径。

### 2.7 执行结果分析约束

失败类型统一分类：

```text
product_failure
environment_failure
automation_failure
suspected_false_positive
unknown
```

只有同时满足以下条件时，才能建议生成产品 Bug：

- 预期结果明确；
- 实际结果明确；
- 有执行证据；
- 失败类型为产品缺陷或高度疑似产品缺陷；
- 可描述复现步骤。

### 2.8 Bug 生成约束

Bug 建议应包含：

```text
title
module
severity
priority
environment
preconditions
reproduction_steps
expected_result
actual_result
evidence
linked_requirement
linked_case
failure_type
```

禁止在以下场景直接生成产品 Bug：

- 无执行证据；
- 环境不可用；
- 自动化脚本失败；
- 需求预期不清楚；
- 只有 AI 推测，没有实际结果；
- 失败类型仍为 unknown。

### 2.9 测试报告约束

测试报告总结必须基于执行统计，不允许凭空给出质量结论。

建议包含：

- 测试范围
- 测试环境
- 用例总数
- 通过数
- 失败数
- 阻塞数
- 失败类型分布
- Bug 候选
- 产品风险
- 环境风险
- 自动化风险
- 回归建议
- 后续测试建议

## 3. 输入与输出要求

### 3.1 输入

Skill 本身不直接处理业务输入，而是作为系统级规则参与每次 AI 调用。

业务 Prompt 可传入：

- PRD 原文
- 解析后的需求
- 测试点
- 测试用例
- 执行记录
- 截图、日志、响应体等证据摘要
- 项目配置
- Swagger / OpenAPI 信息

### 3.2 输出

所有 AI 输出建议采用 JSON 兼容结构：

```text
status
confidence
need_review
questions
data
source_map
error
```

推荐状态：

```text
usable
need_review
invalid
```

推荐置信度：

```text
high
medium
low
```

## 4. 与 Prompt 的协作方式

Skill 是全局规则层，Prompt 是任务执行层。

调用时建议组合：

```text
System / Developer Instruction
  + qa-test-engineer Skill
  + 当前任务 Prompt
  + 当前业务输入
  + JSON 输出 Schema
```

例如：

```text
qa-test-engineer Skill
  + bug_analyze_v1.md
  + 执行结果
  + 证据摘要
  -> Bug 候选分析 JSON
```

## 5. 设计价值

- 降低模型幻觉对测试结果的影响。
- 统一 PRD、需求、测试点、用例、Bug、报告之间的追踪关系。
- 支持不同模型服务商时保持输出标准一致。
- 为后续 AI 自动生成、人工复核、自动执行、报告归档提供稳定基础。
- 让系统能够区分“产品真的有问题”和“自动化/环境/配置有问题”。
