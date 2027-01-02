# 哲学库Skill结构抽样审计记录

- 日期：2027-01-02
- 被审仓库：`xiangwujx/cangjie-philosophy-skills`
- 分支：`main`
- 抽样时Git Tree SHA：`92f41668f92d861639ebe28412d6a8aa2cfd0817`
- 检查范围：书目直接Skill、跨书目Skill、专项完整书目结构整改

## 1. 检查标准

抽样卡逐项检查：
1. YAML frontmatter有开始和结束分隔符；
2. 存在来源字段（单书用`source_book`，跨书用`source_books`）；
3. 存在`related_skills`字段；
4. 正文具有R/I/A1/A2/E/B六段；
5. `related_skills`中可解析的Skill slug指向现行文件。

## 2. 代表性抽样

### 书目直接Skill（5张）

| 书目 | Skill |
|---|---|
| Bury《思想自由史》 | `cangjie-bury-ancient-rational-inquiry` |
| P006《意识的解释》 | `cangjie-dennett-multiple-drafts-audit` |
| P094《查拉图斯特拉如是说》 | `cangjie-nietzsche-zarathustra-identity-as-transition` |
| P164《人类理解论》 | `cangjie-locke-essay-concerning-human-understanding-habit-association` |
| 《美利坚合众国宪法：分析与解释》 | `cangjie-constitution-text-and-case-reading` |

结果：5/5通过；frontmatter闭合、来源字段、关联字段和六段结构均齐备；抽取到的关联Skill引用均解析成功。

### 跨书目Skill（5张）

| 所属书目 | Skill |
|---|---|
| 黑格尔《逻辑学》 | `cangjie-cross-book-hegel-logic-and-nature` |
| 黑格尔《精神哲学》 | `cangjie-cross-book-hegel-mind-spirit-psychology-and-modern-science` |
| 洛克《政府论（下篇）》 | `cangjie-cross-book-locke-second-treatise-hobbes-natural-state-and-sovereignty` |
| 穆勒《逻辑体系》 | `cangjie-cross-book-mill-system-of-logic-mill-comte-social-method` |
| P036《哲学与通信》 | `cangjie-voltaire-1734-commerce-cross-group-trust` |

结果：5/5通过；跨书目卡使用`source_books`标识多来源，其他结构要求均通过，关联引用均解析成功。

## 3. 专项完整结构整改

### 康德《实践理性批判》

- 书目卡总数：18（14项作者原著层、4项跨书目层）。
- 原问题：17张沿用旧版R/I/A2/E/B结构，且缺少`related_skills`字段。
- 整改：补入A1“原著中的论证线索”和`related_skills`字段；单卡“理性事实”同时补齐A1及关联字段。
- 完整复核：18/18 frontmatter闭合，18/18来源字段与关联字段齐备，18/18具备R/I/A1/A2/E/B六段。
- 已同步README和来源质量审计记录。
- 代表性调用：普遍法则检验通过。

### P164《人类理解论》

- 修复“观念联结：自然联系与习惯联结”卡缺失frontmatter结束分隔符。
- 确认三项`related_skills`引用均指向现行文件。
- 完成版本分层代表性调用：区分1690年初版第二卷第十一章§13早期问题意识与1700年第四版第二卷第三十三章系统专章。
- 保持原有结案状态，不重新开启原著核验。

## 4. 结论与限制

- 本轮抽样结构检查：10/10通过。
- P04专项全量结构检查：18/18通过。
- P164专项修复及代表性调用：通过。
- 本记录只证明抽样和专项项目结果，不代表对哲学库2,565个书目直接Skill文件完成全量frontmatter、六段结构和关联引用扫描。
- 后续仍按风险和异常优先原则扩展抽样；不因抽样结果良好就把全库标记为全部验收通过。


## 5. 2027-01-02宗教学卷补充抽样

从P236、P237、P238、P239、P247各抽取1张书目直接Skill，共5张：

- P236《论中国人的自然神学》：`cangjie-binary-fuxi`
- P237《四书》：`cangjie-anchor-tetrabiblos`
- P238《神学大全》：`cangjie-objection-reply`
- P239《论秘仪》：`cangjie-reply-structure`
- P247《中论》：`cangjie-eight-negations`

结果：5/5通过；frontmatter闭合，来源与关联字段齐备，RIA++六段完整，抽取到的关联引用均可解析。累计代表性抽样为15张（10张此前样本＋5张本次补充），15/15通过。此结果仍不代表全库2,565张书目直接Skill已完成全量结构扫描。


## 6. 宗教学卷第二轮结构抽样

- 抽样范围：P220—P247实际书目直接Skill文件。
- 抽样数量：10张，覆盖P220、P223、P229、P233、P237、P240、P245等书目。
- 抽样时Git Tree SHA：`67c4a0378d96d3b1002c12a73eca7bd355a9ff37`。
- 检查项：frontmatter闭合、`source_book`、`source_chapter`、`related_skills`、RIA++六段及关联slug路径。
- 结果：10/10通过；所有抽样卡均具备规定字段和六段结构，抽取到的关联引用均解析成功。

累计代表性结构抽样25张，25/25通过（此前15张＋本轮10张）。该抽样结果本身不代表全量扫描；宗教学卷152张活动卡的全量基础结构扫描见第7节。


## 7. 2027-01-02宗教学卷全量基础结构扫描（P220—P247）

- 检查基准：哲学库 `main` 分支 Git Tree `67c4a0378f96d3b1002c12a73eca7bd355a9ff37`。
- 范围：P220—P247共28册，书目直接 `skills/*/SKILL.md` 活动文件152张；不含跨书目目录、项目工具清单文件及归档/重建目录。
- 检查方式：逐张读取152个实际Skill文件，检查frontmatter闭合、来源字段、`related_skills`字段及RIA++六段标题。

| 检查项 | 结果 |
|---|---:|
| 实际读取 | 152/152 |
| frontmatter开闭完整 | 152/152 |
| 来源字段存在 | 152/152 |
| `related_skills`字段存在 | 152/152 |
| R/I/A1/A2/E/B六段齐全 | 152/152 |
| 本轮发现结构缺项 | 0 |

**结论：宗教学卷152张活动卡的基础结构检查通过。** 本项只证明字段和六段结构完整，不证明原著来源准确、方法归属正确、关联目标全部有效或实际调用有效；不得据此把152张全部计为作者方法Skill，也不得据此消除“72张旧口径”的分类差异。后续仍需完成项目工具/作者方法语义分类、关联引用解析及代表性调用。


## 8. 宗教学卷代表性方法调用测试

### P220《圣经》：先听后判

- Skill：`cangjie-bible-hear-both-sides-before-judgment`
- 测试场景（合成案例）：项目交付延期，甲方称供应方未按约交付；供应方称甲方中途变更规格。
- 调用结果：先将“未按约交付”标为甲方单方主张；分别记录双方时间线和关键文件；检查合同、变更单、验收记录与沟通记录；将已证实事项、存在矛盾事项和未决事项分开；不得在材料不足时直接归责。
- 边界检查：若存在即时安全风险，先采取保护措施；不要求受胁迫方直接面对对方；不将双方陈述机械等权处理。
- 结果：步骤可执行，输出清晰，安全与证据边界明确。

### P233《论选择的自由》：正直性定义

- Skill：`cangjie-freedom-for-rectitude`
- 测试场景（概念解释）：分析一个人在有机会通过欺骗获利时，选择保持诚实的行为是否体现安瑟尔谟意义上的自由。
- 调用结果：先给出第3章定义；拆解能力、保存、意志正直性、为正直本身四要素；区分“有能力作恶”与“自由的本质”；再说明该定义的伦理—神学语境，避免直接套入现代消极自由或替代可能性争论。
- 边界检查：若问题转向现代政治自由或责任理论，须引入其他概念框架及学术争论，不能单凭本卡下结论。
- 结果：概念步骤可执行，原著边界与现代迁移限制清楚。

以上为方法调用的结构性干跑，不代表对所有应用情境完成实证验证。


## 9. 宗教学卷关联引用全量解析（152张）

- 检查范围：P220—P247全部152张书目直接Skill的frontmatter `related_skills`。
- 初始解析：351条引用；发现4条未能在哲学库当前活动Skill路径中解析。
- 分类结果：其中2条实际指向经济学库P001《贫穷的本质》的现行Skill，已在`xiangwujx/cangjie-economics-skills`的Git Tree中确认目标文件存在，属于有效跨库引用；另2条指向P220结案后归档的候选卡，不应继续作为现行Skill关联。
- 整改：从P220《圣经》`cangjie-bible-cost-before-commitment`的`related_skills`中移除2条归档候选卡引用，保留2条现行关联。
- 修改后：349条现行关联；本库目标均可解析，2条跨库引用均在经济学库确认存在；未发现仍指向归档候选卡或不存在目标的活动引用。

**结论**：宗教学卷152张活动卡的关联引用解析通过（349条有效引用，含2条跨库引用）。该检查只验证目标文件存在，不替代对关联关系语义是否最优的逐项判断。
