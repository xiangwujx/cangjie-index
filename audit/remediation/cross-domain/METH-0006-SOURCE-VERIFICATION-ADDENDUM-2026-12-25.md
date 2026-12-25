# METH-0006来源核验补充：三张优先Skill的作者归属与版本边界

日期：2026-12-25  
状态：来源证据补充；不等于三张Skill已通过完整原典审计。  
关联文件：
- `audit/conflicts/METH-0006-risk-probability-uncertainty-prediction-cross-domain-review-2026-12-25.md`
- `audit/remediation/cross-domain/METH-0006-THREE-SKILLS-IMPLEMENTATION-DRAFT-AND-REGRESSION-2026-12-25.md`

## 1. 信息经济学：奈特风险与不确定性

### 1.1 版本与教材目录已确认

高等教育出版社产品页确认：
- 书名：《信息经济学（第二版）》
- 作者：乌家培、谢康、肖静华
- 出版时间：2007年4月
- ISBN：978-7-04-020565-7
- 全书第二章题为“不确定性、风险与信息”。

证据：
- 高等教育出版社产品信息：<https://xuanshu.hep.com.cn/front/book/findBookDetails?bookId=59ca7bb9ba9eb884cf80cc04>
- 图书馆书目记录：<https://jp.tfswufe.edu.cn/opac/book/a2b005a4cb9a6454a863c68134f9982e>

该版本与Skill所标作者和章节相符。仍未取得仓库所列解析稿全文，故不能核对解析稿的具体表述和页码。

### 1.2 奈特原典核验所得

Frank H. Knight, *Risk, Uncertainty and Profit* (1921)，第七章“Risk and Uncertainty”是区分风险与不确定性的核心章节。Econlib/Online Library of Liberty可检索版本显示：

- 风险对应可测量的不确定性；其关键依据是能否把结果归入一组可比较的相似实例，并知道或估计该组结果分布。
- 奈特式不确定性通常与事件高度独特、难以形成可比较实例组有关。
- “没有历史数据”不是原典定义本身。无数据可能只是证据不足；还要判断是否存在可形成的相似事件组、可用的先验计算或其他可辩护分布依据。
- 奈特指出，在只涉及单一个案时，可测风险与不可测不确定性对行动者的行为并无差别；风险的可测性在群体合并/风险池化等情形下才具有实际意义。
- 奈特在第八章进一步讨论保险等通过合并实例处理不确定性的制度安排。

原典来源：
- <https://www.econlib.org/library/Knight/knRUP.html?chapter_num=3>
- <https://www.econlib.org/library/Knight/knRUP.html?chapter_num=10>
- <https://oll.libertyfund.org/titles/knight-risk-uncertainty-and-profit/read>

### 1.3 对当前Skill的进一步审查

当前卡R段将“风险可测、不确定性不可测”压缩成二分，基本方向符合奈特，但需要增加两个限定：
1. “可测”不等于某个单一事件必然能被精确预测；奈特的判别与相似实例组及其分布有关。
2. 对单个具体决策，风险/不确定性分类未必直接改变行动；风险池化、保险和群体统计才使测量差异具有制度意义。

当前卡I段“不可测的那类，做预案是自我安慰，真正有效的是留冗余与保留选择权”不是奈特原典命题。它是当代管理迁移，而且过于绝对。面对不确定性仍可做条件预案、情景推演、准备触发信号；只是不能假装拥有可靠的客观概率分布。

当前卡把“利润源于奈特不确定性”表述为一般因果命题也过宽。应限定为奈特关于企业家利润、判断与不确定性的理论解释，不应推广为所有利润来源的普遍定律。

### 1.4 对实施草案的增补要求

在此前修订草案基础上增加：
- 将“是否有历史数据”升级为“是否存在可比较的同类实例组，以及其结果分布能否得到辩护”。
- 增加“单个实例与群体/组合层面”的分析单位区分。
- 将“不可测则预案无用”改为“避免伪精确概率；仍可使用条件预案、情景、触发指标、冗余与选择权”。
- 将“利润源于不确定性”限定为奈特的企业家利润理论命题。

## 2. 管理学：施瓦茨《长远的眼光》

### 2.1 书目与可核实内容

英文原书为 Peter Schwartz, *The Art of the Long View: Planning for the Future in an Uncertain World*。Wiley书目记录确认1997年版，ISBN 978-0-471-97785-8；Google Books目录显示全书核心章节包括：
- Uncovering the Decision
- Information-Hunting and Gathering
- Creating Scenario Building Blocks
- Composing a Plot
- Three Scenarios
- Rehearsing the Future
- Steps to Developing Scenarios

来源：
- Wiley：<https://www.wiley-vch.de/en/areas-interest/finance-economics-law/business-management-13ba/management-13ba1/strategic-management-13ba12/the-art-of-the-long-view-978-0-471-97785-8>
- Google Books：<https://books.google.com/books?id=lY9rQgAACAAJ>

MIT Systems Engineering Advancement Research Initiative对施瓦茨八步情景规划流程的教学材料，列出决策界定、关键力量识别、驱动因素排序、情景逻辑、情景展开、影响分析与标志信号等步骤，并引述施瓦茨关于情景应当既可信又有意外性的观点：
<https://seari.mit.edu/documents/courses/PI26s/SEAri_SC-2010-PI26s-03-1.pdf>

### 2.2 当前Skill存在的归属问题

当前Skill的R段明确标注“【转述·推断】”，这比直接称原文更谨慎；但其内容“所有设想的未来里都不至于灾难”“主张三：稳健性”仍需要解析稿与指定译本核验，不能仅凭二手资料认定为施瓦茨原话或固定命题。

更重要的是，当前卡把“最大最小（maximin）或最小后悔（minimax regret）”并列成该书的选择判据，并在执行步骤中只计算每个方案的最差收益格。其审计信息又承认这两种判据是“解析稿重建的判据结构，非书中公式”。因此：
- 不能将maximin/minimax regret写成施瓦茨明确提出的原著公式；
- 当前执行流程实际只做了maximin式最差结果筛选，没有计算regret matrix；
- “情景集有偏或可概率化→用风险模型”不成立为一般规则。情景分析与概率模型可以并用，概率赋值是否适合取决于方法目标与情景构造原则；
- “三到四个方案/情景”不应成为硬门槛。情景数量需结合差异性、可理解性和决策问题确定。

### 2.3 修订要求

- 将R段统一标为“解析稿转述/蒸馏者重建”，不将稳健判据公式归为施瓦茨原文。
- 把施瓦茨情景规划核心（决策焦点、驱动因素、不确定性、情景逻辑、故事展开、影响与早期信号）与后续决策理论判据分层。
- maximin和minimax regret若保留，明确为可选的外部决策理论工具，并分别给出正确计算步骤。
- 删除“可概率化即不适用”的排斥条款；允许概率分析、敏感性分析、压力测试与情景推演形成组合。
- 结论限定为“在构造的情景集内表现稳健”，不声称覆盖所有未来。

## 3. 系统工程：Scott E. Page《模型思维》

### 3.1 书目结构核验

Scott E. Page, *The Model Thinker: What You Need to Know to Make Data Work for You*。现有书目目录显示：
- 第5章：Normal Distributions: The Bell Curve
- 第6章：Power-Law Distributions: Long Tails
- 第9章：Models of Value and Power

书目目录与章节摘要来源：
- <https://www.kriso.ee/model-thinker-what-you-need-know-db-9781541675711.html>
- 第5章内容检索：<https://api.usaskillsinc.com/backend/files/Cx6rHm8WEQ181TUxSK9q.pdf#page=74>
- 第6章内容检索：<https://api.usaskillsinc.com/backend/files/Cx6rHm8WEQ181TUxSK9q.pdf#page=84>

### 3.2 当前Skill存在的作者归属与章节定位问题

当前Skill将以下句子标注为“【命题·作者】”和“【应用·作者】”：
- “分布决定策略——正态世界不必为极端恐慌，幂律世界必须为极端准备；先定分布，再谈风险。”
- “分布定诊器：先问正态还是幂律——身高世界不必恐慌黑天鹅，财富世界必须；分布判断是一切风险决策的第一道工序。”

目前取得的英文原书章节材料可以支持：
- 分布形态影响我们如何理解变异、极端值与模型；
- 正态分布与幂律分布具有不同尾部结构；
- Page以身高、城市规模、财富、书籍销量等例子说明分布差异；
- 幂律现象常与非独立性和正反馈机制有关。

但现有原书材料尚不足以证明上述两句是作者原文或忠实概括。当前Skill所写“七.1论点五与九.1”也与可见英文版目录第5章正态、第6章幂律、第9章价值与权力的结构不一致。该编号可能来自蒸馏解析稿内部结构，不能当作原书章节定位。

### 3.3 修订要求

- 删除“【命题·作者】”“【应用·作者】”这种未经逐字核对的强归属标签，改为“解析稿转述”或“蒸馏者操作化”。
- 将标题从“正态世界不必怕极端”改为“先检查分布与尾部，再评估风险”。
- 不得把“近似正态”直接推成“轻备”或“无需准备”；风险准备还取决于损失严重度、暴露规模、相关性、恢复能力和承受能力。
- 不得把“重尾/幂律”直接推成“必须按最大可信损失定额”；须说明估计区间、模型风险和情景依据。
- 执行流程不得强制二分正态/幂律；应允许对数正态、混合分布、有界分布、分布漂移及“尚无法识别”的结果。
- 原书第5、6章是目前可定位的分布章节；具体页码必须按Skill实际采用的英文版或中文译本重新核对。

## 4. 三卡来源状态建议

| Skill | 原典可定位性 | 关键归属问题 | 当前状态建议 |
|---|---|---|---|
| 奈特不确定性 | 已定位Knight 1921第VII、VIII章；教材第二版第2章已确认 | 单一事件/群体分布、预案无用、利润普遍化 | 原典锚点部分核验，教材解析稿待核 |
| 施瓦茨稳健决策 | 已定位原书版本、目录与八步流程二手教学资料 | maximin/minimax regret不是已证实原书公式；实际步骤只算maximin | 原典主题可定位，公式归属待修 |
| Page分布风险 | 已定位第5、6章主题和部分章节文本 | 两句作者命题未经证实；章节编号不符；正态不等于低准备 | 章节主题已核，逐句归属待修 |

## 5. 审计结论

这轮来源核验发现三类不同问题，不能混为一个“引文错误”：

1. **奈特卡：理论概念压缩。** 风险/不确定性区分基本方向正确，但将“缺少历史数据”过度当作分类依据，并把不确定性下的行动工具写得过于绝对。
2. **施瓦茨卡：外部决策判据嵌入。** 情景规划方法与稳健决策判据被放在同一层级；maximin/minimax regret属于后续重建工具，不能直接归为作者原著方法。
3. **Page卡：作者归属与风险推论越界。** 原书章节确实讲正态和幂律分布，但Skill中的口号式命题尚无充分原文支持，且从分布类别直接推出资源准备强度过于简单。

本补充报告只更新来源核验结论与修订要求，不修改任何原始学科仓库文件。