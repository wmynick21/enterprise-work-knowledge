# GitHub 开源企业工作资产库
研究日期：2027-01-01｜版本：首轮候选 V0.1

本库目标不是收集文档，而是将企业真实工作任务转化为可交付 AI 应用能力。

## 统一处理链
企业真实任务 → SOP（人如何完成工作）→ AI Skill（AI 如何完成工作）→ 企业 AI 应用（AI 如何嵌入企业流程并产生可衡量结果）。

每项引入资产必须完成：
1. 来源识别：仓库、原始文件路径、提交版本、版权人、LICENSE、NOTICE、文件级例外。
2. 任务抽取：行业、部门、岗位、触发条件、输入、工作目标、输出成果。
3. SOP 重建：步骤、判断规则、质量标准、异常处理、责任人、权限边界、证据记录。
4. Skill 设计：触发条件、输入输出结构、执行步骤、工具、判断逻辑、校验、失败处理、人工审批。
5. 企业应用设计：接入 CRM/ERP/MES/WMS/客服/财务/协同系统的节点、数据权限、读写权限、审批、回滚。
6. 业务验证：记录基线，定义时长、成本、差错率、响应 SLA、转化率、库存、交付、质量等指标。
7. 许可与质量验收：核验许可证、NOTICE、第三方素材；运行结构检查、行为评测和业务专家审核。

## 三层资产定义

| 层级 | 核心问题 | 必备内容 | 交付物 |
|---|---|---|---|
| SOP | 人怎么完成工作 | 触发、角色、输入、步骤、判断、输出、异常、记录 | 岗位 SOP、流程图、检查表 |
| AI Skill | AI 怎样完成工作 | 触发描述、输入 schema、步骤、工具、规则、拒答/升级、输出 schema、评测 | SKILL.md、工具定义、测试集 |
| 企业 AI 应用 | AI 如何嵌入业务并产生结果 | 系统连接、数据权限、流程节点、审批、人工接管、指标、监控 | Agent/工作流/集成方案/运营服务 |

## 质量等级
- L0 来源记录：确认文件、路径、许可；不能对外承诺。
- L1 结构化推导：开源内容转为 SOP/Skill 草案；只能作为方法/原型。
- L2 专业审核：行业专家审核并补足本地规则；可用于方案设计，不等于客户实证。
- L3 企业现场验证：授权客户真实流程试点，有基线、运行记录和验收证据；只可陈述已验证范围和结果。

## 首轮仓库候选总表

| ID | 仓库 | 规模/资产类型 | 行业/部门/岗位 | 可转化任务 | 根许可证 | 决策 |
|---|---|---|---|---|---|---|
| GHA-001 | https://github.com/erphq/skills | README 声明 251 个 SKILL.md；7 个职能部门、模板和研究 | 客服、财务、人力、IT、项目运营、销售 CRM、供应链 | 应收应付、对账、招聘入职、工单/SLA、采购库存、销售管道、系统集成 | MIT | A/P0 |
| GHA-002 | https://github.com/alihusains/enterprise-skills | README 声明 39 Skills、14 部门，带评测/CI | 运营、财务、HR、法务、销售、市场、数据、IT | 流程映射、SOP 编写、供应商评估、指标定义、报表 QA、工单分流、合同审阅 | MIT | A/P0 |
| GHA-003 | https://github.com/jeremylongworth-source/AgentManufacturing | README 声明 159 Skills、20 家族、18 skillsets/38 workflows | 制造：生产、工艺、质量、设备、安全、计量 | 排产、产能/OEE、良率、SPC、CAPA、维护、作业指导 | MIT | A/B P0；开发库，必须现场验证 |
| GHA-004 | https://github.com/prosulum/sop-templates | 23 份 Markdown SOP | 中小企业销售、客服、电商、财务、采购、人事、项目 | 订单履约、退款、线索跟进、月结、付款、入职离职 | CC BY 4.0 | A/P0；署名并标明修改 |
| GHA-005 | https://github.com/mateuxcv/success-foundry | 客户成功 Skill、playbooks、assets、示例和行为评测 | B2B/B2C/B2B2C 客户成功、交付、客服 | onboarding、客户健康、续费/流失、价值回顾、服务容量 | MIT | A/P0 |
| GHA-006 | https://github.com/loopfour/finance-skills | 9 个财务 Skills | B2B 财务、收入运营 | 应收催收、合同到发票、计费审查、收入确认 QA、对账、月结 | MIT | A/B P1；专业审核 |
| GHA-007 | https://github.com/gifmaster/department-skills | README 声明 168 Skills、8 部门；tree 770 路径 | HR、财务、供应链、销售、客服、市场、法务、IT | 采购、预测、供应商评分、合同、客服、现金流、招聘、营销 | MIT | A/B P1；存在目录级许可证须检查 |
| GHA-008 | https://github.com/katonic-dev/katonic-agent-catalog | README 声明 629 Agent、23 packs；tree 15,110 路径 | 银行、保险、通信、医疗、政府、财务、HR、采购、销售、客服、航空 | 三单匹配、供应商准入、线索分配、工单、理赔/合规辅助 | Apache-2.0 + NOTICE | B/P1；审查平台绑定与依赖 |
| GHA-009 | https://github.com/mittuled/skill-os | README 声明约 527/528 Skills、86 roles、15 部门 | 管理、研究、销售、客户成功、运营 | 竞争研究、市场研究、销售机会、客户健康 | MIT | B/P1；广度高需筛选 |
| GHA-010 | https://github.com/w95/awesome-claude-corporate-skills | README 声明 166 Skills；tree 447 路径 | 高管、财务、HR、市场、销售、法务、运营、IT、数据、采购 | 竞品分析、董事会材料、风险、SOP、销售研究 | MIT | B/P1；子目录存在 LICENSE.txt |
| GHA-011 | https://github.com/ctaylor1/fsi-skills-library | README 声明 173 Skills、14 类；tree 26,240 路径 | 银行、保险、支付、资产管理、金融犯罪合规 | KYC、制裁筛查、支付异常、保险条款、信用研究、AI 风险 | MIT | B/P1；只取正式目录，逐项查来源 |
| GHA-012 | https://github.com/AlekseiUL/agentic-business-analysis | 流程分析方法、模板、45 分自动化评分、Agent job card、评测 | 企业 AI 咨询/流程改造 | 客户诊断、流程地图、自动化优先级、Agent 权限、试点范围 | MIT + NOTICE | A/P0 |
| GHA-013 | https://github.com/wmynick21/enterprise-work-knowledge | 本项目原创知识结构、模板和治理 | 全行业 | 统一资产模型、SOP、任务、AI 机会、案例验证 | CC BY 4.0 | A/P0；只覆盖有权授权的原创内容 |

## 建设顺序
第一梯队：Agentic Business Analysis、ERP•AI Skills、AgentManufacturing、Enterprise Skills、SOP Templates、Success Foundry。
第二梯队：Finance Skills、Department Skills、Katonic Agent Catalog、Skill OS、Corporate Skills、FSI Skills。
先导入索引和元数据，不整库复制。优先面向中国制造业、外贸/跨境电商、消费品牌、供应链做本地化。

## 重要声明
本轮完成的是扩展检索、仓库树盘点、README/根许可证抽查和部分文件级核验，不是全 GitHub 穷尽扫描，也不是所有文件已逐一阅读全文。仓库 tree 路径数不等于 SOP 数或可交付 Skill 数；README 数量是作者声明，需以文件内容、重复项、评测和许可审查为准。