# 福禄贝尔 m105 七张修订稿：家族一致性检查

日期：2026-12-25  
审计对象：总控审计库中的七份 m105 修订稿，以及此前固定的七张教育库原始 Skill。  
审计性质：修订稿结构与依赖关系检查；不是原著逐页校勘，也不是课堂效果验证。

## 一、七份修订稿清单与结构核验

本轮逐一回读七份修订稿，确认每份均包含 P/S/O/T 层级、边界说明、来源未核验状态和发布门槛。

| Skill | 修订稿 | P/S/O/T | 边界 | 发布门槛 |
|---|---|---|---|---|
| developmental-stages | `audit/drafts/FROEBEL-M105-developmental-stages-REVISED-DRAFT.md` | 有 | 有 | 有 |
| gift-sequence | `audit/drafts/FROEBEL-M105-gift-sequence-REVISED-DRAFT.md` | 有 | 有 | 有 |
| gardener-model | `audit/drafts/FROEBEL-M105-gardener-model-REVISED-DRAFT.md` | 有 | 有 | 有 |
| self-activity-audit | `audit/drafts/FROEBEL-M105-self-activity-audit-REVISED-DRAFT.md` | 有 | 有 | 有 |
| seed-lens | `audit/drafts/FROEBEL-M105-seed-lens-REVISED-DRAFT.md` | 有 | 有 | 有 |
| play-as-work | `audit/drafts/FROEBEL-M105-play-as-work-REVISED-DRAFT.md` | 有 | 有 | 有 |
| first-garden | `audit/drafts/FROEBEL-M105-first-garden-REVISED-DRAFT.md` | 有 | 有 | 有 |

## 二、原始卡依赖关系及修订处置

根据原始卡执行步骤与相关Skill字段，识别出以下依赖/关联：

| 原始卡 | 原始关系 | 风险 | 修订稿处理 |
|---|---|---|---|
| gift-sequence | E-1调用 developmental-stages | 将未核实年龄分期带入材料选择 | 删除阶段调用，改为任务、表现和材料适配分析 |
| gardener-model | E-4调用 developmental-stages | 将年龄分期带入支持条件判断 | 删除阶段调用，改为当前表现、资源和支持强度判断 |
| self-activity-audit | E-5调用 gardener-model | 把教师退位简化为单一角色原则 | 改为依据学习目标、风险和学习者表现选择支持方式 |
| play-as-work | E-5调用 gift-sequence | 将游戏活动判断与特定恩物序列绑定 | 改为独立检查材料是否限制自主探索，不再依赖特定序列卡 |
| first-garden | related/audited-by关联 developmental-stages | 可能使家庭活动被理解为必须按固定年龄分期匹配 | 新稿按儿童需要和家庭/机构条件判断，不再要求调用年龄分期卡 |
| seed-lens | related_skills关联 developmental-stages | 概念关联可能被误读为必须依赖年龄分期 | 新稿不以阶段标签推断潜能或学习资格 |
| 其余关系 | 多张卡之间有 composes-with / contrasts-with 关系 | 相关性不等于执行依赖 | 新稿保留概念上的互补，但避免隐含强制调用 |

## 三、家族级一致性结论

1. **固定年龄四期不再是任何一份新稿的执行前置条件。** 这修复的是提案层的规则传播，不代表原始卡已经被修复。
2. **原著命题与蒸馏者方法分层。** 七份草稿均区分P/S/O/T，原著定位不足的内容保持partial或unverified。
3. **操作工具不再冒充原著流程。** 活动观察、材料排序、家庭协作清单、自由游戏时段等均被列为操作化或现代迁移。
4. **边界更完整。** 七份草稿均保留安全、必要指导、资源不平等或个体差异等限制条件。
5. **历史事实与思想解释分开。** 幼儿园命名、欧文幼儿学校、普鲁士禁令、出版史等须由独立史料核验。
6. **本轮未做学科库原文件替换。** 七份草稿属于待审提案，不能标为正式发布。

## 四、仍未解决的关键问题

- 缺少七张Skill所依据的原始解析稿《人的教育》.md，内部章节锚点不能由第三方追溯。
- 尚未取得并逐条校勘指定德文底本；Hailmann 1887英译本§22只能支持有关发展阶段不可单凭年龄判定的有限结论。
- 七张卡中其他P级主张仍需逐条核验，不能因为本轮修订稿结构合格就判为来源通过。
- 需要检查七份草稿的Skill运行时元数据、命名约定和仓库规范，确认与目标Skill schema兼容。
- 尚无E1以上独立评估或E2/E3真实任务对照，不能宣称执行有效性已获证明。

## 五、处置决定

- `DEP-0001` 继续保持 `remediation`。
- 七份修订稿可进入独立复核，不得直接标记为verified。
- 原始教育库七张卡继续保留原状；调用时应遵守既有临时限制，尤其不得将0—3/3—7/7—14/14—21作为已证实的福禄贝尔原著分期或据此作教学禁令。
- 下一阶段：补齐原文材料、开展逐条来源核验、检查schema与调用图，再做独立复核和回归测试。

## 六、闭环状态

- 计划：七张卡统一修订框架。
- 执行：七份修订稿全部建立并登记。
- 检查：七份稿件结构已回读；原始调用依赖已对照并在提案层解除年龄分期强制依赖。
- 改进：进入来源核验和独立复核；在此之前不替换原始Skill。
