# 全量范围盘点与逐文件审查台账
版本：V0.2｜盘点日期：2027-01-01

## 执行口径
本项目按用户要求采用“全量纳入研究、逐文件判断、逐项深挖”的工作口径。P0/P1 仅表示落地先后，不作为是否纳入审查的筛选门槛。

必须区分：
- **文件树盘点**：从 GitHub recursive tree 获得文件路径和数量。
- **文件内容审查**：实际读取文件内容，判断业务任务、SOP/Skill/应用价值。
- **许可审查**：根许可证、NOTICE、目录级 LICENSE、文件声明及第三方来源。
- **资产引入**：保留原始路径与来源，不代表可以把第三方文件改写为本项目许可证。
- **企业验证**：没有客户现场证据时不得标成 L3。

本表中“候选数量”是从实际仓库 tree 统计的文件数量；路径命名只能用于初步分类，不能替代阅读全文。凡未完成全文读取的文件，状态必须保持“待逐文件审查”。

## 已盘点仓库（实际默认分支 recursive tree）
| 仓库 | 默认分支 | 文件总数 | SKILL.md 数 | Agent 配置/说明文件 | 当前判断 |
|---|---:|---:|---:|---:|---|
| erphq/skills | main | 285 | 251 | — | 跨职能企业工作技能库 |
| alihusains/enterprise-skills | main | 60 | 39 | — | 企业职能流程、规则、评测 |
| jeremylongworth-source/AgentManufacturing | main | 964 | 161 | — | 制造流程/生产/质量/设备；README 声明 159，tree 实际 161，差异待核 |
| prosulum/sop-templates | main | 25 | 0 | — | 23 个可编辑 SOP 模板 |
| mateuxcv/success-foundry | main | 47 | 1 | — | 客户成功 playbooks、资产、评测 |
| loopfour/finance-skills | main | 14 | 9 | — | 财务与收入运营技能 |
| gifmaster/department-skills | main | 567 | 168 | — | 多部门企业技能、目录分类 |
| katonic-dev/katonic-agent-catalog | main | 13,373 | 0 | 2,536 | Agent 目录，含 instructions/workflow/tests 等配置；需按实际文件结构逐项审查 |
| mittuled/skill-os | main | 2,598 | 527 | — | 多岗位多部门技能集合 |
| w95/awesome-claude-corporate-skills | main | 242 | 166 | — | 企业岗位技能，存在多个目录级 LICENSE |
| ctaylor1/fsi-skills-library | main | 22,435 | 466 | — | 金融服务业技能库；含大量 validation snapshots/历史副本，必须去重并识别正式版本 |
| AlekseiUL/agentic-business-analysis | main | 39 | 2 | — | 流程诊断、自动化评分、Agent job card、试点设计 |
| wmynick21/enterprise-work-knowledge | main | 19 | 4 | — | 本项目自有知识模型、模板和治理文档 |

**合计**：13 个仓库；40,668 个文件路径；1,813 个 SKILL.md/SOP 模板/相关技能文件（其中 SOP Templates 23 个）；另有 Katonic 2,536 个 Agent 配置/说明类文件。以上是文件树盘点统计，不等于 4 万个业务资产，也不等于已完成 1,813 份逐文件审查。

## 逐文件处理状态
| 仓库 | 文件树盘点 | 内容逐文件审查 | 许可逐文件审查 | SOP→Skill→应用建模 | 全量状态 |
|---|---|---|---|---|---|
| 13 个仓库 | 已完成首轮 | 仅已读取文件可记已审 | 根许可证/部分例外初核 | 首批样本开始 | 进行中 |

逐文件审查的状态枚举：
- TODO：未读取；
- READ：已读取全文；
- LICENSE-CHECK：已核文件及适用许可证；
- TASK-MAPPED：已抽取行业/岗位/任务；
- SOP-MAPPED：已重建 SOP；
- SKILL-MAPPED：已形成 AI Skill 规格；
- APP-MAPPED：已形成企业应用设计；
- QA-PASSED：结构、规则、异常、权限和测试通过；
- EXCLUDED：明确排除并记录原因；
- DUPLICATE：重复文件，记录规范主文件；
- HOLD：许可或来源不清，禁止商业引入。

## 全量逐文件审查的文件范围
必须审查：
1. 所有 SKILL.md、SOP、procedure、playbook、runbook、checklist、workflow、模板和岗位任务文档；
2. Agent instructions、workflow.yaml、agent.yaml、tests.yaml、评测集、输入输出 schema；
3. 直接影响业务判断的 references、规则表、计算公式、行业标准引用；
4. 代码脚本：判断其是否为执行逻辑、数据校验、计算器或集成组件，并检查安全边界；
5. README、CHANGELOG、LICENSE、NOTICE、目录级 LICENSE、版权和来源说明；
6. 其他文件如仅为 CI、徽标、发布配置、无业务价值的演示材料，也要记录排除理由，而不是静默遗漏。

## 每份资产必须产出
- 来源：仓库、分支/commit、完整路径、原始 URL、作者/版权方、许可证和 NOTICE；
- 业务：行业、部门、岗位、工作任务、触发、输入、输出、上下游；
- SOP：角色责任、前置条件、逐步操作、判断规则、质量标准、异常分支、审批和记录；
- Skill：触发条件、输入/输出 schema、执行步骤、工具、引用知识、验证、拒答/升级、人工审批；
- 企业应用：CRM/ERP/MES/WMS/HRIS/客服/协同等接入点，读写权限、审批、回滚、日志、人工接管；
- 指标：当前基线、目标、计算口径、数据来源、观察周期；
- 质量：L0-L3 等级、测试案例、失败案例、专业审核状态；
- 许可：允许用途、署名文本、修改声明、再分发限制、待确认事项。

## 已经实际读取的首批文件
详见 deep-dive-batch-001.md。未在该文档列明的路径不得标记为已逐文件审查。

## 风险与纠偏
- GitHub 文件公开可见不等于获得复制、改编或商用许可。
- 根 LICENSE 不自动覆盖第三方素材或另有许可证的子目录。
- FSI 仓库中大量 validation / snapshot / pre-edit / post-edit 路径不得按多个独立技能重复计数。
- AgentManufacturing 的 SKILL.md tree 计数为 161，与 README 声明 159 不同，需核验差异。
- 对财务、法律、合规、制造安全和质量判定，AI 只能在明确规则与授权边界内辅助；高风险决策必须保留专业人员审批。
- 企业应用效果指标先定义口径，实际数值必须由客户现场运行数据证明。
