# 第三方开源许可证台账（首轮）
本台账是初步核验，不构成法律意见。根 LICENSE 不一定覆盖所有文件；复制/改编前检查子目录 LICENSE、NOTICE、版权声明、第三方素材和依赖。

| 仓库 | 已核验 | 许可 | 商用初步判断 | 必须执行 |
|---|---|---|---|---|
| erphq/skills | 根 LICENSE | MIT | 可商用 | 保留版权与许可 |
| alihusains/enterprise-skills | 根 LICENSE | MIT | 可商用 | 保留版权与许可；审查依赖 |
| AgentManufacturing | 根 LICENSE | MIT | 可商用 | 保留版权与许可；遵守开发状态和验证边界 |
| prosulum/sop-templates | 根 LICENSE | CC BY 4.0 | 可商用，须署名 | 作者/来源署名、许可链接、说明修改 |
| success-foundry | 根 LICENSE | MIT | 可商用 | 保留版权与许可；确认示例数据属性 |
| finance-skills | 根 LICENSE | MIT | 可商用 | 保留版权与许可；财务规则专业审核 |
| department-skills | 根 LICENSE | MIT | 初步可用 | 存在目录级 LICENSE.txt，逐文件核验 |
| katonic-agent-catalog | 根 LICENSE + NOTICE | Apache-2.0 | 可商用 | 提供许可证副本、修改声明、适用 NOTICE |
| skill-os | 根 LICENSE | MIT | 可商用 | 保留版权与许可；核对第三方来源 |
| awesome-claude-corporate-skills | 根 LICENSE | MIT | 初步可用 | 子目录有 LICENSE/LICENSE.txt，文件级许可优先 |
| fsi-skills-library | 根 LICENSE | MIT | 初步可用 | 检查 NOTICE、raw_sources、监管材料来源 |
| agentic-business-analysis | 根 LICENSE + NOTICE.md | MIT | 可商用 | 保留许可与 NOTICE，附来源 |
| enterprise-work-knowledge | 根 LICENSE | CC BY 4.0 | 仅覆盖有权授权的原创/贡献内容 | 第三方资产遵循原许可，不得统一改成 CC BY 4.0 |

## 许可证要点
- MIT：允许商业使用、复制、修改、分发、再许可和销售；保留版权声明和许可文本。
- Apache-2.0：允许商业使用；提供许可证副本、标记修改、保留版权/专利/商标/归属声明，按要求保留 NOTICE。
- CC BY 4.0：允许商业分享和改编；适当署名、提供许可链接、说明修改；不得暗示原作者背书。
- 无 LICENSE：不能仅因公开访问就复制、改编或商用；除非取得明确授权。
- 根 LICENSE 与文件级声明冲突时，不直接导入，先做权利核验。

## 资产台账必备字段
asset_id、source_repository、source_file_path、source_url、source_commit、copyright_holder、license_id、license_file_path、notice_required、third_party_dependencies、modification_summary、attribution_text、reviewer、review_date、commercial_use_status。

## 当前未完成项
本轮没有对全部仓库的每个文件完成法律审查。README 技能数属于作者说明，不代表所有文件均通过许可/质量核验。高价值商用交付前应由专业法律人员复核。