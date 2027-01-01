# 深度拆解批次 001：首批 8 个真实文件
研究日期：2027-01-01
状态：已读取本批列出的文件内容；以下为方法重建与产品化设计，不代表客户现场验证（L1）。

## 1. ERP•AI — 客服工单生命周期
- 原始路径：`departments/customer-support/01-org-under-100/ticket-lifecycle/SKILL.md`
- 来源：https://github.com/erphq/skills/blob/main/departments/customer-support/01-org-under-100/ticket-lifecycle/SKILL.md
- 许可：仓库根 MIT；保留原版权与许可。
- 适用：中小企业；客服/客户成功；1–5 人支持团队的流程描述适用性最高。
- 任务：多渠道工单受理、分类、路由、客户上下文获取、回复草拟、内部升级、跟进、关闭、CSAT 和重复问题识别。
- SOP（人如何完成）：
  1. 从邮件/在线聊天/表单/社媒接收请求并建立唯一工单；
  2. 识别问题类别（账单、故障、使用咨询、功能请求）和紧急程度；
  3. 查询客户等级、套餐、近期活动、历史问题；
  4. 按责任队列分派，确认首次响应 SLA；
  5. 参考知识库和历史案例拟定答复，由客服核验后发送；
  6. 涉及故障/高影响客户/重复问题时升级至技术、产品或负责人；
  7. 跟踪跨部门待办，确认解决后关闭并收集 CSAT；
  8. 汇总重复问题，推动知识库或产品改进。
- 判断规则：类别、客户价值、影响范围、SLA、是否重复/故障、是否需要专业团队介入。具体阈值应由客户配置，不能把仓库示例 SLA 当成行业统一标准。
- 异常：信息不足则追问；高影响故障/安全风险立即升级；无法确认答案不编造；跨团队任务未完成不得直接关闭。
- AI Skill：ticket_intake_classifier、customer_context_brief、reply_draft_with_citations、escalation_router、followup_tracker、recurring_issue_detector。
- 企业应用：接入邮箱/企微/飞书客服/CRM/工单系统；AI 做分类、上下文汇总、草拟和提醒；发送、退款、承诺和关闭等动作按权限审批。
- KPI：首次响应时长、首次解决率、平均解决时长、SLA 达成率、升级准确率、CSAT、重复工单率。
- 关键风险：客户数据最小化；不同客户/套餐权限隔离；未经审核不得自动对外承诺。

## 2. ERP•AI — 应付账款处理
- 原始路径：`departments/finance-accounting/01-org-under-100/accounts-payable/SKILL.md`
- 来源：https://github.com/erphq/skills/blob/main/departments/finance-accounting/01-org-under-100/accounts-payable/SKILL.md
- 许可：MIT。
- 适用：中小企业；财务/应付会计/出纳协同。
- 任务：账单收集、字段提取、供应商匹配、重复发票检测、审批提醒、付款计划。
- SOP：
  1. 从财务邮箱/上传入口接收发票；
  2. 提取供应商、发票号、日期、金额、税额、币种、付款期限；
  3. 与供应商主数据匹配，处理名称别名；
  4. 以供应商+发票号+金额等规则检查重复；
  5. 核对合同/订单/验收/预算（企业有相应凭证时）；
  6. 根据授权矩阵提交审批；
  7. 按到期日和现金安排形成付款批次；
  8. 付款执行后核销并归档。
- 判断规则：重复风险、供应商身份、金额阈值、预算、合同/验收凭证、付款到期日。仓库描述的小企业简化流程不能直接套用到大型制造企业。
- 异常：供应商未知、发票重复、金额不一致、缺审批、疑似篡改、账户变更时暂停付款并人工核验。
- AI Skill：invoice_extract、vendor_entity_match、duplicate_invoice_check、invoice_evidence_reconcile、approval_pack_builder、payment_due_monitor。
- 企业应用：邮箱/票据OCR→ERP AP 草稿→供应商主数据→审批流→付款前复核；AI 不得自主更改收款账户或释放付款。
- KPI：发票录入时长、重复付款拦截数、匹配准确率、审批周期、逾期付款率、差错率。
- 关键风险：付款欺诈、账户变更攻击、财务数据权限；付款动作必须由授权人员最终批准。

## 3. Enterprise Skills — 业务流程泳道梳理
- 原始路径：`skills/operations/operations-process-mapping/SKILL.md`
- 来源：https://github.com/alihusains/enterprise-skills/blob/main/skills/operations/operations-process-mapping/SKILL.md
- 许可：MIT。
- 适用：全行业；流程负责人、运营经理、企业 AI 顾问。
- 任务：把真实流程映射为按角色分泳道的现状图，显式记录交接、决策、等待、返工。
- SOP：
  1. 确定流程起点、终点和单次业务对象；
  2. 访谈每个实际执行岗位，而不只访谈管理者；
  3. 收集系统时间戳、表单、工单等证据；
  4. 区分现状流程与目标流程，不混画；
  5. 按角色绘制步骤、判断、交接、等待和返工；
  6. 标记未知和未经验证的环节；
  7. 量化处理时间、等待时间和返工；
  8. 与岗位代表核对后确认。
- 判断规则：没有执行人员访谈或证据的环节标为未验证，不得用想象补全；每个节点明确责任角色和交接产物。
- AI Skill：interview_note_to_process、handoff_extractor、wait_time_analyzer、rework_loop_detector、as_is_to_sop_draft。
- 企业应用：接入会议纪要、工单和业务日志，生成流程图谱与瓶颈报告，作为 AI 诊断和流程改造的前置产品。
- KPI：流程覆盖率、未验证节点比例、交接等待时间、返工率、流程梳理周期。
- 关键价值：直接支持本项目的企业 AI 应用诊断与流程改造，是通用底层能力。

## 4. Enterprise Skills — 采购申请受理与风险分级
- 原始路径：`skills/procurement/procurement-intake-and-risk-tiering/SKILL.md`
- 来源：https://github.com/alihusains/enterprise-skills/blob/main/skills/procurement/procurement-intake-and-risk-tiering/SKILL.md
- 许可：MIT。
- 适用：全行业采购、IT、法务、信息安全、业务负责人。
- 任务：采购需求入口受理；先理解业务需求，再判断数据暴露和业务关键性，确定所需审查。
- SOP：
  1. 记录申请人、业务负责人、业务痛点和现有替代方案；
  2. 识别供应商处理的数据类型、数量、主体和地域；
  3. 评估系统访问/API/SSO/数据接口范围；
  4. 判断是否涉及 AI 或自动化决策；
  5. 查询现有供应商与软件资产，排查重复采购；
  6. 根据数据暴露和业务关键性矩阵分级；
  7. 生成所需安全、法务、隐私、财务审查清单；
  8. 审查完成后才进入供应商比较和商务谈判。
- 判断规则：关键输入缺失时不得默认低风险；产品名称不能替代业务需求；已在使用的试用产品要补登记和追溯。
- AI Skill：purchase_request_parser、business_need_clarifier、vendor_data_exposure_classifier、existing_license_checker、review_path_generator。
- 企业应用：采购门户/企业微信→需求澄清→供应商资产库→风险矩阵→法务/安全/财务审批。
- KPI：采购受理周期、资料一次完整率、重复采购识别率、高风险供应商审查覆盖率、越权试用数。
- 关键风险：分级矩阵必须由企业治理负责人批准；AI 不得自行批准供应商准入。

## 5. AgentManufacturing — 生产计划草案
- 原始路径：`skills/family-02-production-planning/build-production-plan/SKILL.md`
- 来源：https://github.com/jeremylongworth-source/AgentManufacturing/blob/main/skills/family-02-production-planning/build-production-plan/SKILL.md
- 许可：MIT。
- 适用：离散制造/生产计划、PMC、计划经理。
- 任务：在给定计划周期、订单需求、产能、物料和人工约束下生成可行计划草案。
- SOP：
  1. 确认计划周期、需求来源、物料/产能/人工数据日期；
  2. 校验订单数量、交期、优先级和计量单位；
  3. 汇总各资源可用产能和物料；
  4. 按明确优先级分配需求；
  5. 标记产能/物料/人工瓶颈；
  6. 输出可执行范围、未满足需求、假设和责任人；
  7. 交由计划负责人审核后再进入 ERP/MES。
- 判断规则：只允许使用输入数据；缺失产能不得臆造；计划分配不得超过需求、产能、物料或人工；没有优先级时不得擅自创造承诺。
- AI Skill：demand_normalizer、capacity_constraint_checker、material_constraint_checker、production_plan_drafter、unmet_demand_explainer。
- 企业应用：ERP订单+库存+MES产能+班次数据→AI 计划草案→PMC 审核→ERP/MES 下发。
- KPI：计划编制时长、计划达成率、订单延期率、产能利用率、缺料停线率。
- 关键风险：不得直接下达工单、排班或向客户承诺交期；需校验数据时效和单位。

## 6. AgentManufacturing — OEE 计算
- 原始路径：`skills/family-05-performance/calculate-oee/SKILL.md`
- 来源：https://github.com/jeremylongworth-source/AgentManufacturing/blob/main/skills/family-05-performance/calculate-oee/SKILL.md
- 许可：MIT。
- 适用：制造/设备管理/生产管理/精益改善。
- 任务：对指定设备、产线和时间段计算可动率、性能率、良品率和 OEE。
- SOP：
  1. 明确设备、产线、统计周期和计划生产时间定义；
  2. 收集停机时间、运行时间、理想节拍、总产量、良品数；
  3. 核对时间、数量单位和统计口径；
  4. 计算可动率、性能率、良品率；
  5. 计算 OEE 并保留中间值；
  6. 检查负值、零分母、良品数大于总产量、周期不一致等异常；
  7. 输出计算结果、证据来源、缺失项和复核要求。
- 判断规则：不得把未知值填零；不得静默截断超出常规区间的结果；单位/口径不一致返回 NEEDS_INPUT。
- AI Skill：oee_input_validator、oee_calculator、downtime_data_quality_checker、oee_variance_explainer。
- 企业应用：MES/设备采集→数据口径校验→OEE计算→班组/设备看板→异常工单；根因归属仍需现场证据。
- KPI：OEE 数据完整率、计算耗时、异常数据发现率、停机损失闭环率、OEE 趋势。
- 关键风险：OEE 计算本身不等于原因诊断；不能把相关性说成根因。

## 7. SOP Templates — 电商订单履约
- 原始路径：`templates/ecommerce-order-fulfillment.md`
- 来源：https://github.com/prosulum/sop-templates/blob/main/templates/ecommerce-order-fulfillment.md
- 许可：CC BY 4.0；商业改编需署名、许可链接、说明修改，不得暗示作者背书。
- 适用：跨境电商/品牌电商/零售/仓储履约；订单运营、仓库、客服。
- 任务：从订单创建到配送完成的核验、库存分配、拣货、包装、发货、异常处理。
- SOP：
  1. 订单进入 OMS，核对支付授权、地址和风控信号；
  2. 触发审核条件则挂起并交指定审核人；
  3. 检查可售库存和仓库位置，决定正常履约/缺货/拆单；
  4. 生成拣货任务，仓库按 SKU、批次、库位拣货；
  5. 复核 SKU、数量、包装要求；
  6. 生成物流面单并在承运商截单前交接；
  7. 追踪物流状态，对延误/丢件/地址问题触发异常流程；
  8. 送达后完成订单归档，按周分析异常原因。
- 判断规则：支付未授权、风控信号达到阈值、地址异常、库存不足、承运商截单、特殊包装等触发人工审核/异常分支；阈值和政策由客户配置。
- AI Skill：order_risk_precheck、inventory_allocation_advisor、pick_pack_checklist_generator、shipping_exception_monitor、customer_notice_drafter。
- 企业应用：TikTok Shop/Shopify/OMS→ERP库存→WMS拣货→物流 API→客服通知；AI 提供建议和异常监控，不替代仓库实物复核。
- KPI：订单及时发货率、错发漏发率、订单履约周期、库存准确率、物流异常率、退款/取消率。
- 关键风险：库存和物流状态实时性；跨境税务/海关/平台政策不在该模板自动覆盖范围内。

## 8. Agentic Business Analysis — 自动化机会评分
- 原始路径：`docs/automation-scoring.md`
- 来源：https://github.com/AlekseiUL/agentic-business-analysis/blob/main/docs/automation-scoring.md
- 许可：MIT + NOTICE.md；保留许可与 NOTICE 归属。
- 适用：全行业；企业 AI 顾问、流程负责人、业务负责人。
- 任务：在实施前评估业务痛点、频次、重复性、数据可得性、集成难度、人工审批适配、错误风险、试点可见性和商业价值。
- SOP：
  1. 定义待评估任务和责任人；
  2. 采集业务痛点、发生频次、工作量和当前成本；
  3. 评估任务重复性与例外比例；
  4. 检查数据源、权限、质量和系统接口；
  5. 判断 AI 草拟/审核/执行的审批可行性；
  6. 评估错误损失、可回滚性和可观测性；
  7. 按 9 维度 1–5 分评分，最高 45 分；
  8. 排定 PoC，明确基线、成功阈值和停止条件。
- 判断规则：高风险、高不可逆、缺数据、缺流程负责人或结果不可观测的任务不得作为首批自主执行场景；评分不能替代业务访谈和现场验证。
- AI Skill：ai_opportunity_interview、automation_score_calculator、risk_and_approval_analyzer、pilot_charter_generator。
- 企业应用：企业诊断访谈/业务数据→机会评分→试点池→项目管理→效果复盘，是本项目 AI 应用诊断的底层工作流。
- KPI：诊断周期、场景识别数量、评分一致性、试点转化率、试点成功率、实际 ROI。
- 关键风险：评分权重需按行业/企业调整；不能将分数直接作为投资/采购承诺。

## 本批次的产品化优先方向
1. 企业 AI 流程诊断与流程地图：第 3、8 项可组成诊断前置能力。
2. 供应链/采购风险与准入：第 4 项可与供应商尽调、合同审查技能串联。
3. 制造业生产计划与 OEE：第 5、6 项组成生产计划和经营效率分析工作流。
4. 电商订单履约：第 7 项可接跨境平台、OMS、ERP、WMS、物流系统。
5. 财务应付：第 2 项可与发票、采购订单、收货验收和付款审批组成 AP 自动化。

## 验收状态
- 已读取并分析：本文件列出的 8 个原始文件。
- 已形成：8 项 SOP/Skill/企业应用映射草案。
- 尚未完成：全仓库所有文件逐项读取、完整许可证逐文件核验、专业人员审核、企业现场验证。
- 质量等级：L1（结构化推导）；不是 L2/L3。
