# 福禄贝尔 m105 七张Skill候选稿：RIA++结构兼容检查

日期：2026-12-25  
目标仓库：`xiangwujx/cangjie-edu-skills`  
审计仓库：`xiangwujx/cangjie-index`  
范围：七张候选稿的结构、元数据字段和内部Skill引用检查；不是原著校勘、独立审查或效果测试。

## 一、仓库规范依据

教育库README明确规定，每张Skill包含frontmatter及R/I/A1/A2/E/B六段，并包含“相关skills”和“审计信息”。`FRAMEWORK.md`进一步规定教育问题应检查学习机制、课程内容、教学支架、评价反馈和制度文化五层；教学支架应有示范、引导练习、独立练习及撤架标准。

本轮读取：
- `README.md`
- `FRAMEWORK.md`
- `catalog.json`中m105条目

m105目录登记七张Skill，候选稿数量与目录一致。

## 二、候选稿清单

以下七份候选稿已建立于审计库的`audit/release-candidates/`，均未写入教育库：

1. `FROEBEL-M105-developmental-stages-SKILL-CANDIDATE.md`
2. `FROEBEL-M105-first-garden-SKILL-CANDIDATE.md`
3. `FROEBEL-M105-gardener-model-SKILL-CANDIDATE.md`
4. `FROEBEL-M105-gift-sequence-SKILL-CANDIDATE.md`
5. `FROEBEL-M105-play-as-work-SKILL-CANDIDATE.md`
6. `FROEBEL-M105-seed-lens-SKILL-CANDIDATE.md`
7. `FROEBEL-M105-self-activity-audit-SKILL-CANDIDATE.md`

## 三、结构检查结果

逐份回读七个候选文件，检查结果：

| 检查项 | 结果 |
|---|---:|
| frontmatter含name | 7/7 |
| frontmatter含description | 7/7 |
| frontmatter含source_book | 7/7 |
| frontmatter含source_chapter | 7/7 |
| frontmatter含tags | 7/7 |
| frontmatter含related_skills | 7/7 |
| R段 | 7/7 |
| I段 | 7/7 |
| A1段 | 7/7 |
| A2段 | 7/7 |
| E段 | 7/7 |
| B段 | 7/7 |
| 相关skills | 7/7 |
| 审计信息 | 7/7 |
| 内部Skill引用指向m105七卡家族 | 7/7 |

候选稿把来源归属P、解释综合S、操作化O、现代迁移T写入审计信息，同时保留教育库要求的RIA++六段结构。这样既保留来源分层，又不破坏仓库约定的Skill外形。

## 四、与旧版审计草稿的区别

`audit/drafts/FROEBEL-M105-*-REVISED-DRAFT.md`是来源与逻辑审计提案，使用P/S/O/T作为分析结构；它们并非直接可加载的Skill文件。

`audit/release-candidates/`中的七份候选稿才按教育库README的frontmatter + R/I/A1/A2/E/B结构编排，具备进入后续独立复核的格式基础。

## 五、与FRAMEWORK.md的对齐

候选稿执行步骤增加或保留：
- 任务目标和学习者起点；
- 当前表现、先备经验与资源条件；
- 示范、支持、直接指导和自主活动之间的选择；
- 完成标准和复查；
- 安全、责任、公平性及制度边界。

本轮尚未对每张候选稿进行真实教学任务测试，故不能宣称其与五层框架的实际执行效果已经验证。

## 六、原始仓库保护检查

重新读取教育库七张原始Skill，blob SHA均与本轮审计开始时记录一致：

- developmental-stages: `158a4e6cd46c1a321e32e1c86eff64fea897fccf`
- first-garden: `7943a11c9156bb9e90b6115358be66358d5e0b26`
- gardener-model: `ff2f9efcca4111853019d4f05ea0d1b070c29b91`
- gift-sequence: `15f9ae6c538d6d86344f130ae922d093dd2e8b0f`
- play-as-work: `9f96008e25c5b16994b5f7ca71cd774c9364dcf2`
- seed-lens: `451bc4aca90db07cd00d5e3dd41dfe6907ea470d`
- self-activity-audit: `2d277193fa3d269d22a6e035f6b8289d9f3bc929`

因此，候选稿仍仅存于审计仓库，原始教育库未被改动。

## 七、未完成事项与下一门槛

1. 对七张候选稿进行独立内容复核，重点检查每一条P级原文归属、译者注和现代迁移。
2. 核验所有source_chapter锚点、页码和译本标识；目前部分段落有页码，德文底本仍未校勘。
3. 进行真实教学场景任务测试，检验步骤是否可执行、是否能产生可观察证据、是否符合FRAMEWORK中的起点诊断和支架撤除要求。
4. 完成独立复核和回归测试后，再考虑向教育库提交PR。

**结论：**七张候选稿通过本轮RIA++结构与内部引用静态检查，具备进入独立复核的格式基础；不等于来源验证通过，不等于Skill正式发布，也不等于实际教学有效性已证实。
