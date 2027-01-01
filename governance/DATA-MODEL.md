# 知识库数据模型（初版）

本项目采用“问题—任务—机会—方案”关联结构。初期以 Markdown 文件为主，后续如有需要再迁移为结构化数据。

## 核心实体

| 实体 | 含义 | 建议唯一标识 |
|---|---|---|
| Business Problem | 企业经营或管理问题 | BP-行业缩写-编号 |
| Job SOP | 岗位实际工作流程 | SOP-行业缩写-编号 |
| Work Task | 可独立分析的工作任务 | TASK-部门缩写-编号 |
| AI Opportunity | 基于问题/任务识别的 AI 机会 | AIO-编号 |
| Solution Case | 方案实施与验证案例 | CASE-编号 |

## 关系

- 一个 Business Problem 可以关联多个 Job SOP 或 Work Task；
- 一个 Job SOP 可以拆分为多个 Work Task；
- 一个 Work Task 可以关联多个 AI Opportunity；
- 一个 AI Opportunity 可以有多个方案版本或验证案例；
- 一个 Solution Case 可以覆盖多个任务，但应说明各自的效果证据。

## 通用元数据建议

每条记录尽量包含：

- `id`：唯一标识；
- `title`：标题；
- `industry`：行业；
- `department`：部门；
- `role`：岗位；
- `source_type`：来源类型；
- `verification_status`：验证状态；
- `created_at`：创建日期；
- `updated_at`：更新日期；
- `anonymized`：是否完成脱敏；
- `related_ids`：关联记录。

## 重要约定

- 未知值写“未知”，不要猜测；
- 时间使用 ISO 日期格式 YYYY-MM-DD；
- 量化指标必须带单位、周期和口径；
- 不同企业的内部岗位名称可以保留在原始描述中，但分类字段应尽量映射到通用岗位；
- 该数据模型是初版，任何结构调整应更新本文件和相关模板。
