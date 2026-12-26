# 15个学科库质量审计总台账

> 本文件是跨对话恢复工作的权威入口。每次审计状态变化后更新。  
> 最近更新：2026-12-26  
> 审计范围：15个学科Skill仓库；总索引仓库仅用于管理审计状态。  
> 工作原则：逐库完成、逐库验收；15库全部完成后才开展跨库审计。

## 一、总体状态

- 当前阶段：单库审计与整改
- 当前库：教育学 `xiangwujx/cangjie-edu-skills`
- 当前状态：进行中，尚未验收
- 已完成验收：0 / 15（此前检查和局部修订不等于全库验收）
- 已建立交接文件：AUDIT-MASTER.md、AUDIT-CURRENT.md、AUDIT-LOG.md
- 下一步：从 AUDIT-CURRENT.md 所列教育学未结事项继续；不得跳到其他库。

## 二、15库清单与状态

状态定义：未开始 / 进行中 / 待复核 / 已验收。

| 顺序 | 学科库 | 仓库 | 状态 |
|---:|---|---|---|
| 1 | 教育学 | [cangjie-edu-skills](https://github.com/xiangwujx/cangjie-edu-skills) | 进行中 |
| 2 | 心理学 | [cangjie-psych-skills](https://github.com/xiangwujx/cangjie-psych-skills) | 未开始 |
| 3 | 哲学 | [cangjie-philosophy-skills](https://github.com/xiangwujx/cangjie-philosophy-skills) | 未开始 |
| 4 | 自然科学 | [cangjie-science-skills](https://github.com/xiangwujx/cangjie-science-skills) | 未开始 |
| 5 | 经济学 | [cangjie-economics-skills](https://github.com/xiangwujx/cangjie-economics-skills) | 未开始 |
| 6 | 管理学 | [cangjie-management-skills](https://github.com/xiangwujx/cangjie-management-skills) | 未开始 |
| 7 | 美学 | [cangjie-aesthetics-skills](https://github.com/xiangwujx/cangjie-aesthetics-skills) | 未开始 |
| 8 | 医学与健康 | [cangjie-med-health-skills](https://github.com/xiangwujx/cangjie-med-health-skills) | 未开始 |
| 9 | 数学与统计 | [cangjie-math-stat-skills](https://github.com/xiangwujx/cangjie-math-stat-skills) | 未开始 |
| 10 | 社会学与人类学 | [cangjie-socio-anthro-skills](https://github.com/xiangwujx/cangjie-socio-anthro-skills) | 未开始 |
| 11 | 历史与文学 | [cangjie-history-literature-skills](https://github.com/xiangwujx/cangjie-history-literature-skills) | 未开始 |
| 12 | 计算机与信息 | [cangjie-computer-information-skills](https://github.com/xiangwujx/cangjie-computer-information-skills) | 未开始 |
| 13 | 政治与国际关系 | [cangjie-politics-ir-skills](https://github.com/xiangwujx/cangjie-politics-ir-skills) | 未开始 |
| 14 | 系统与工程 | [cangjie-systems-engineering-skills](https://github.com/xiangwujx/cangjie-systems-engineering-skills) | 未开始 |
| 15 | 思想与传播 | [cangjie-thought-communication-skills](https://github.com/xiangwujx/cangjie-thought-communication-skills) | 未开始 |

> 顺序说明：教育学列为首库，因为当前工作已在该库持续进行；其余顺序暂按总索引仓库清单组织。若用户此前另有明确顺序，以用户明确顺序为准。

## 三、统一审计标准

每张Skill检查：
1. 来源可靠：原著、作者、版本、章节、页码可追溯。
2. 理论准确：不误归作者、不混淆学派，不把后人解释冒充原作者观点。
3. 逻辑严谨：概念清楚、推理成立、结论不超出证据。
4. 方法有效：步骤具体、条件明确，能够指导实践。
5. 边界完整：适用范围、失效条件、误用风险清楚。
6. 结构合格：索引、关联Skill、调用路径无错误或悬空依赖。

单卡结论：**通过 / 修改 / 删除 / 待核**。
- 通过：未发现实质性问题。
- 修改：存在可修复错误或缺陷，须复核修改结果。
- 删除：严重错误、来源无法追溯且无保留价值，或内容明显失去保留理由。
- 待核：证据不足，不能判定；不得计入通过。

## 四、单库验收门槛

一个库只有同时满足以下条件才标记“已验收”：
- 审计范围与文件清单有记录；
- 发现的问题均有明确处置结论；
- 修改和删除均有Git提交证据；
- 关键修改已复核，待核项明确列出且不影响安全、可靠使用；
- README、框架、索引及卡片引用关系完成检查；
- 形成该库验收报告。

15库全部验收后，才开展跨库重复、方法冲突、来源可靠性和执行有效性审计。

## 五、跨对话交接规则

每次对话结束或切换前：
1. 更新 AUDIT-CURRENT.md：最后完成文件、下一项、未结事项、分支和提交号。
2. 向 AUDIT-LOG.md 追加本轮实际完成的检查、修改、删除、复核及证据。
3. 更新本文件中的库状态和验收计数。
4. 未经实际GitHub读取或写入验证，不得声称文件已修改或任务已完成。

新对话开始：
1. 先读取本文件、AUDIT-CURRENT.md、AUDIT-LOG.md。
2. 再读取当前学科库的实时文件状态及相关分支/PR。
3. 对照提交号核验上次变更。
4. 从当前记录的下一项继续，不重复已验收项目。

## 六、总控仓库已知待处理问题（不阻断当前单库审计）

- README.md 顶部标注14,305张，正文及 MASTER-INDEX.md 标注14,287张；需在后续总控维护阶段重新核算并统一。
- 该项属于总索引维护，不得因此提前开展跨库审计或打断教育学库工作。
