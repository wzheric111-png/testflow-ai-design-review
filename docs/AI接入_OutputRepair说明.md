# AI 接入 Output Repair 设计说明

## 1. 能力定位

Output Repair 用于提升大模型结构化输出的稳定性。

在 AI 接入链路中，业务 Prompt 会要求模型输出 JSON，但模型实际返回可能出现格式错误、字段缺失、类型不一致、Markdown 包裹、解释文字混入等问题。Output Repair 负责在不改变业务含义的前提下，对输出进行格式修复。

核心定位：

```text
修格式，不重判业务；补结构，不编造事实。
```

## 2. 适用场景

Output Repair 适用于以下场景：

- JSON 解析失败；
- 输出被 Markdown 代码块包裹；
- JSON 外混入解释文字；
- 缺少必填字段；
- 字段名不符合约定；
- 字段类型不符合 Schema；
- 数组 / 对象层级错误；
- 布尔值、数字、枚举值格式异常；
- 输出内容被截断后需要标记无效；
- 模型返回内容不满足统一输出结构。

## 3. 不适用场景

Output Repair 不应用于重新做业务判断。

禁止行为：

- 新增 PRD 未提供的需求；
- 新增不存在的接口、页面、字段、角色或状态；
- 改变测试结论；
- 把失败结果修成通过；
- 把证据不足修成证据充分；
- 把环境问题改成产品 Bug；
- 重新生成测试用例；
- 对 Bug 是否成立进行二次推理。

如果业务内容本身不可信，应输出 `invalid` 或 `need_review`，而不是尝试补全事实。

## 4. 输入与输出

### 4.1 输入

Output Repair 建议接收：

```text
original_output
target_schema
task_type
required_fields
allowed_enums
repair_rules
```

其中：

- `original_output`：模型原始输出；
- `target_schema`：目标 JSON 结构；
- `task_type`：PRD 解析、需求拆解、用例生成、Bug 分析等；
- `required_fields`：当前任务必填字段；
- `allowed_enums`：状态、类型、置信度等枚举约束；
- `repair_rules`：只允许格式修复，不允许新增业务事实。

### 4.2 输出

修复后建议统一输出：

```text
status
confidence
need_review
questions
data
source_map
error
repair_notes
```

推荐状态：

```text
usable
need_review
invalid
```

`repair_notes` 用于记录修复动作，例如：

- 移除 Markdown 代码块；
- 补齐空数组字段；
- 修正字段类型；
- 标记输出截断；
- 标记缺少必填业务字段。

## 5. 推荐处理流程

```text
调用业务 Prompt
  -> 接收模型原始输出
  -> JSON 解析校验
  -> Schema 校验
  -> 业务枚举校验
  -> 校验通过：保存并展示
  -> 校验失败：调用 Output Repair
  -> 再次 JSON / Schema 校验
  -> 修复成功：保存并标记 repaired
  -> 修复失败：标记 AI 输出失败，进入人工复核或重新生成
```

建议最多修复 1 次，避免陷入循环调用。

## 6. 与业务 Prompt 的关系

Output Repair 是所有业务 Prompt 的通用兜底层。

| 业务 Prompt | Output Repair 处理重点 |
|---|---|
| `prd_parse_v1.md` | 修复 PRD 解析结果结构，不能新增 PRD 内容 |
| `requirement_split_v1.md` | 修复需求字段，不能新增需求事实 |
| `test_point_extract_v1.md` | 修复测试点结构，不能虚构测试范围 |
| `case_generate_v1.md` | 修复用例字段，不能新增不存在的执行条件 |
| `bug_analyze_v1.md` | 修复 Bug 分析结构，不能把非产品问题改成产品 Bug |
| `report_summary_v1.md` | 修复报告结构，不能生成无数据支撑的结论 |

## 7. 后端校验建议

Output Repair 不应替代后端校验。

后端仍需要做：

- JSON parse；
- Schema validation；
- required fields 校验；
- enum 校验；
- 字段类型校验；
- 长度限制；
- 安全过滤；
- repair 次数限制；
- 原始输出留档；
- 修复后输出留档。

建议同时保存：

```text
raw_ai_output
repaired_output
repair_status
repair_notes
model_name
prompt_version
skill_version
created_at
```

## 8. 设计价值

- 提高 AI 输出可解析率。
- 降低前端展示失败概率。
- 提升后端入库稳定性。
- 支持不同模型服务商输出差异。
- 保留原始输出和修复输出，便于审计。
- 避免一次格式错误中断整个测试流程。

## 9. 风险与边界

主要风险：

- 过度修复导致业务语义被改变；
- 模型把缺失事实补成确定结论；
- 修复后 JSON 合法但业务不可用；
- 修复链路增加调用成本和响应时间。

控制方式：

- 明确“只修格式，不重判业务”；
- 修复后仍做后端 Schema 校验；
- 保留 `need_review` 和 `invalid` 状态；
- 保存原始输出；
- 限制修复次数；
- 对 Bug、报告结论等高风险输出保留人工复核。
