# 审计工作日志

本日志只记录实际执行并能由GitHub文件、提交或其他明确证据支持的动作。聊天中提出但未执行的计划不得记为完成。

## 2026-12-26｜建立跨对话交接机制

- 操作：在总控仓库建立审计总台账、当前状态文件、变更日志。
- 仓库：`xiangwujx/cangjie-index`
- 目的：解决长对话上下文受限、新对话无法准确恢复审计进度的问题。
- 已核验既有文件：
  - `README.md` blob SHA：`6745f2745974c84eee247d5933c47b9616693c3b`
  - `MASTER-INDEX.md` blob SHA：`a690dcbf05d89d6ed496204fb7152a34f19025e9`
- 已发现但暂不处理的总控问题：README顶部数字14,305与正文/MASTER-INDEX数字14,287不一致；留待总控维护阶段重新核算。
- 教育学当前状态：专项审计与部分整改已有历史记录，但CONFLICT-0003报告此前标记in_progress，Draft PR未合并；教育学库尚未验收。
- 本轮未修改任何教育学Skill，未合并PR，未删除或重写任何现有仓库文件。
- 下一步：重新核验教育学仓库当前分支、PR、报告与Skill文件，按 AUDIT-CURRENT.md 第4节继续。

### 本轮文件写入验证

- `AUDIT-MASTER.md` 创建提交：`fced15711bcf70b6f3c2dccbce3c0cc23bfdfd46`；复读确认存在，blob SHA：`50cb585bf1f8faeab2cab4daee6ec73815fa6685`。
- `AUDIT-CURRENT.md` 创建提交：`d9d1752688a1a0d168d63399a13399aa954fe762`；复读确认存在，blob SHA：`806a476b697dd94fdb91e1c9a77632a829890f2c`。
- `AUDIT-LOG.md` 创建提交：`8d99b42364c6bcfdf6a137f56a8fc6bc267d2245`；复读确认存在，当前追加本段前blob SHA：`f22830f1c1ba4ba0d73ac611a9dac7afc431983f`。
- 三份交接文件均已从GitHub默认分支成功复读，确认写入生效。


## 2026-12-26｜交接机制现场复核

- 本轮重新读取总控仓库默认分支，确认三份交接文件已存在且内容可读：
  - `AUDIT-MASTER.md`：blob `50cb585bf1f8faeab2cab4daee6ec73815fa6685`
  - `AUDIT-CURRENT.md`：blob `806a476b697dd94fdb91e1c9a77632a829890f2c`
  - `AUDIT-LOG.md`：本次更新前blob `93556c0f5316387a39ce7781d90e64106a53ddac`
- 已重新读取 `MASTER-INDEX.md` 与总控 `README.md`。确认顶部14,305与正文/MASTER-INDEX的14,287不一致；该问题继续登记，不在当前教育学单库审计中处理。
- 已重新读取教育学仓库 `README.md`，确认其索引口径为129册、903张Skill。
- 已检索教育学仓库开放PR：PR #1仍为Open、Draft，标题为“[Draft] CONFLICT-0003: correct developmental Skill source attribution and stage boundaries”。PR正文仍明确要求独立复核、正式MJI模拟/双评分及剩余原始来源页码检查后才可合并。
- 已检索整改分支，确认 `audit-remediation/conflict-0003-2026-12-25` 仍存在。分支搜索接口仅返回分支名，未返回当前head SHA；PR正文记载的 `3bfd6be37417f8edef5b0f435cc67ac93a30bc87` 只能作为历史记录，不能当作本轮实时head核验。
- 已重新读取总控仓库中的 `audit/sources/CONFLICT-0003-DEVELOPMENTAL-MODELS-PARTIAL-REVIEW-2026-12-25.md`，确认报告仍标记 `in_progress`，并保留Piaget、陈鹤琴、Herbart、Flavell、Kohlberg等未结来源核验。
- 本轮未修改教育学Skill，未合并PR，未变更整改分支。
- 交接机制状态：三份文件已可作为恢复入口；但教育学分支head与PR checks仍需在具备对应读取接口时核实。恢复时不得把PR正文中的旧SHA当作最新SHA。
- 下一步唯一动作：继续教育学库审计，先解决CONFLICT-0003报告中可核验的未结事项，并在每次对话结束前更新AUDIT-CURRENT与AUDIT-LOG。


## 2026-12-26｜教育学m132七卡与目录一致性整改记录

### m132七卡审计
- 仓库：`xiangwujx/cangjie-edu-skills`
- 分支：`audit-remediation/conflict-0003-2026-12-25`
- 修改文件：m132-cognitive-diagnosis-loop、m132-constraints-three-factors、m132-developmental-locator、m132-indicator-audit、m132-metacognition-os、m132-paradigm-selector、m132-theory-change-lens。
- 书目：补齐Scott A. Miller；核对英文第四版Prentice Hall ISBN 0137915756及中文第四版2002年华东师范大学出版社、邓赐平/刘明译、ISBN 9787561729663。
- 归属：七卡R栏的蒸馏稿概括均不再冒充Flavell原文；source_chapter明确是蒸馏稿锚点，教材页码未核验。
- 证据边界：developmental-locator分开错误信念与外观—现实构念；明确Baillargeon 1987旋转屏幕范式及快速习惯化3½个月组条件；删除将婴幼儿年龄常模迁移到成人、团队或产品成熟度的错误触发场景。
- 案例：将若干“书中应用”改为解析稿构造案例/理论例示；删除未附原始数据的再认比例、干预效果比例及相关系数；不把工作记忆解释、跨文化概括或认知冲突策略写成已证实的普遍因果。
- m132七卡均已从整改分支复读；未声称教材逐页校勘完成。

### 目录一致性整改
- 核对main的README、catalog.json和SKILL-INDEX后，发现旧统计129册/903张不实。
- m105已移除；catalog仍悬空引用m119 GRASPS与m168 nine-window observation两张已删除Skill（两条文件路径均经GitHub返回404）。
- m119、m168、m180各仅列6张Skill。
- 已在整改分支删除两条悬空catalog引用；更新m132第四版书目；将README改为128册/893张；按修正catalog重新生成SKILL-INDEX。
- 该统计是catalog层面的有效引用数，不代表全库893张Skill正文已逐张完成质量审计。

### PR与复核
- 更新教育学PR #1说明：29个文件变更。
- 最新head：`0725a42a819558d983bf18229c941b6256b3138c`。
- 分支相对main：ahead 90、behind 1，diverged。
- PR仍Open、Draft、未合并，mergeable=false；最新head workflow runs=0、combined status entries=0。
- 未执行rebase、merge或force update。
- 本轮审计报告已追加第50、51节；当前状态文件已追加第8节。
- 下一项：继续陈鹤琴《儿童心理之研究》1925首版原始页码核验；教育学库未验收前不切换第二库。


## 2026-12-26｜陈鹤琴1925年首版扫描身份核验

- 已读取Wikimedia Commons的上册DJVU与下册PDF文件页面，并打开CADAL上册馆藏记录。
- 上册：CADAL 11106872，陈鹤琴著，商务印书馆·上海，1925-09，扫描文件345页。
- 下册：SSID-13649283，陈鹤琴著，商务印书馆·上海，1925年，扫描文件421页。
- 已确认CADAL馆藏集合另列1947年上册版本，故首版与重印本页码必须分开。
- 当前网页可读层没有逐页OCR，原始DJVU/PDF无法在当前工作环境下载；本轮没有推算印刷页码，没有将1930/1933重印本页码冒充1925首版页码。
- 处置：首版扫描身份已核；具体关键页码仍待核。m168相关Skill保留；镜画357/353 OCR争议继续排除。
- 审计报告追加第52节；AUDIT-CURRENT追加第9节。
- 下一项：转向Herbart m137原著与Ziller/Rein后续教学程序的来源边界核验。


## 2026-12-26｜赫尔巴特1806年原著页码核验

- 已通过e-rara/ETH-Bibliothek取得Herbart 1806年Göttingen初版《Allgemeine Pädagogik aus dem Zweck der Erziehung abgeleitet》的书目记录与OCR文本。
- 原著第二编第一章第二节印刷页124–127：Klarheit、Association、System、Methode，属于Vertiefung/Besinnung的内在运动。
- 原著第二编第四章第二节印刷页166–172：教学阶段；不同兴趣领域不严格先后，但每个最小教学单元要兼顾清晰呈现、联结、组织和沿序推进。原文术语为Klarheit、Association、Anordnung、Durchlaufen dieser Ordnung。
- 已修改教育学分支`cangjie-m137-four-stage-cognition`，补齐原著定位、区分两处文本语境、后世Formalstufen术语、Ziller/Rein后续五步程序；重写A1示例和执行步骤，删除无证据的McMurry警告归属及普遍效果结论。
- 复读确认修改写入分支。PR #1说明更新为29个变更文件、26张Skill。
- 最新分支head仍为`07500c525f5e1c83b67aabac2d38525b539d20f0`；PR #1仍Open/Draft/未合并，mergeable=true；最新head无workflow runs和combined status。
- 审计报告追加第53节；当前状态文件追加第10节。
- 下一项：Kohlberg m85/m86正式MJI评分规则、评分者训练与一致性来源核验。


## 2026-12-26｜Kohlberg m85/m86评分与样本来源复核

- 已核对Kohlberg 1984关于intuitive issue scoring的原文：约90%评分者间一致率仅限充分训练或有经验的评分者；不能套用到简化三问。
- 已核对Colby & Kohlberg 1987两卷《The Measurement of Moral Judgment》书目与评分系统说明；Stage 6在后续标准化评分中不再独立区分，不能把评分处理误写成哲学论证被否定。
- 已区分三项样本：Kohlberg 1975 “Moral Education for a Society in Moral Transition” p.48的50名芝加哥地区男孩；Kohlberg 1968 “The Child as a Moral Philosopher”的75名男孩；Blatt & Kohlberg 1975课堂干预文章为独立研究，当前可核验摘要没有给出样本数。
- 修改8张m85/m86卡片的R/A1/B标签与样本边界；将Gilligan批评标为外部理论批评；明确MJI正式评分与非正式理由澄清的差异。
- Library未找到完整MJI评分手册；正式访谈模拟和双评分一致性核验仍未执行，保持待核。
- 更新教育学PR #1说明：仍为29个文件变更，最新head `0499480de21e488ebee20ce3e62994b4472e33a9`，ahead 103、behind 1。
- 重复PR API检查的mergeable字段曾返回true和false，记录为不稳定；PR仍Open、Draft、未合并。最新head无workflow runs和combined status。
- 审计报告追加第54节；当前状态文件追加第11节。
- 下一项：教育学库Piaget相关m159/m160/m161卡片审计；心理学库m270不纳入本轮。


## 2026-12-26｜Piaget m159/m160/m161来源与概念整改记录

### m159《儿童的语言与思维》
- 读取1926年Marjorie Warden英译本全文及1980年中文书目记录。
- 纠正版本链：1923法文原著、1926英译、1980傅统先中译。
- 按章节核实样本：两名六岁男孩各约一个月；约20名4—7岁儿童；30名7—8岁男孩与20名6—7岁儿童（含8名女孩）的解释者—复述者实验；另有9—11岁材料和一名六岁儿童的问题记录。
- 更正自我中心言语比例的样本范围；删除普遍年龄阈值。
- 将解释者—复述者实验与普通复述活动分开，补入样本、任务和α/β/γ/δ测量边界。
- 七张Skill统一R归属、补入原著章节页码；九步流程、去中心化练习和课堂案例标为蒸馏者迁移；删除无原始记录的八周效果数据。
- catalog/README的m159中文书名更正为《儿童的语言与思维》，补入1923年与合作者信息；重新生成SKILL-INDEX。

### m160《发生认识论原理》
- 核对版本链：1970法文原著、Wolfe Mays 1972英译、王宪钿等译商务印书馆1981中译本；区分Eleanor Duckworth另一部1970英文版。
- 七张Skill统一版本元数据、章节结构和R归属。
- 修正物理知识/逻辑—数学知识例子，删除“守恒=物理属性”错误。
- 修正发生与有效性、收敛与真理、冲突与发展动力的过度等同；将五步流程、决策协议、发生审计及消费/生产比喻标为蒸馏者方法。
- 具体原著页码仍待核。

### m161《教育科学与儿童心理学》
- 核对1969法文版、1970 Derek Coltman英译、1981傅统先中译；补入英文版两部分结构。
- 七张Skill补入版本与章节结构，明确A1原著材料和蒸馏者示例。
- 行动—表征—符号阶梯标为蒸馏者脚手架，不归为Piaget阶段，也不与Bruner表征模式等同。
- 四因素框架补入Piaget 1964“Development and Learning”作为主要来源。
- 修正成熟与教学、失衡、表象/运演、再发明等过度推论。
- 具体页码仍待核。

### 当前状态
- 教育学整改分支head：`b766cf6615781641a121446b90f13006e1ebed1b`。
- 分支相对main：ahead 158、behind 1。
- PR #1：50个变更文件，Open/Draft/未合并；无CI结果，mergeability API标志重复检查不稳定。
- 审计报告追加第55—57节；当前状态文件追加第12节。
- 下一项：继续教育学库其余未结来源与方法卡审计；教育学未验收前不切换第二库。


## 2026-12-26｜m161结构诊断卡单项外推修正

- 复核`m161-structure-diagnosis`，发现残留“结构未到，训练只能制造模仿”绝对判断，以及由单题分数比较回答推断儿童阶段的问题。
- 已将其改为任务级解释线索，要求检查先备知识、分数表征、语言理解和任务经验；删除单题阶段归类；将“stage check”触发词改为任务层面的结构线索。
- 审计报告追加第58节；当前状态文件追加第13节。
- 最新教育学分支head：`482acb5ed61f6e7632d15926b59bdb4238e73cc3`；仍在PR #1 Draft中，未合并。


## 2026-12-26｜Gardner m173七卡概念与来源整改

- 核对Gardner 1973年英文原著、1988年蓝金仁中译本及1994修订版目录信息；中文原书文件未在Library找到，未将1994页码移植到1988版。
- 发现并纠正主要分类错误：Gardner的三个系统是制作、感知、情感；音乐、文学、图像艺术是不同艺术媒介，不是三个系统。
- 五问流程、跨文化符号审查明确标为蒸馏者研究设计；正发生原则归属Werner，Gardner明确采用与否待核；纠正globality术语。
- 跨媒介迁移改为待检验经验问题；阶段映射审查不再归为Gardner全面反对阶段理论；区分Goodman符号理论与Gardner三系统。
- 修订m173七张Skill，更新catalog/README，重新生成SKILL-INDEX。
- 审计报告追加第59节；当前状态文件追加第14节。
- 教育学PR #1最新head：`a8ad81dce224b502e63049bf5a378a6dd80ee739`；57个文件变更，Open/Draft/未合并；无CI结果。


## 2026-12-26｜Erikson m122七卡版本与概念整改

- 核对1963年《Childhood and Society》修订扩充第二版、2018年高丹妮/李妮中译本和1992年罗一静等编译本的差异；补充1968年*Identity: Youth and Crisis*为独立著作。
- 修正Sam神经系统危机与Marine战斗危机为两个不同病例，删除“同一症状对照”误读。
- 危机概念改为发展转折点与正负两极张力；八阶段不作为固定年龄刻度或一次性选择模型。
- 身份同一性区分1963与1968两部作品；区域—模式—形式改为zones、organ modes、social modalities三层关系，删除一对一映射。
- Benedict直接思想继承关系降为待证；四问工具标为蒸馏者方法。
- 修订m122七张Skill，更新catalog/README并重新生成SKILL-INDEX。
- 审计报告追加第60节；当前状态文件追加第15节。


## 2026-12-26｜教育学PR状态核验（m122纳入后）

- 教育学整改PR #1：64个变更文件（61张Skill + catalog/index/README）。
- 最新head：`ce8ec2b2275d0b9315b19a4b7968a152e93d04fa`；相对main ahead 209、behind 1。
- PR仍Open/Draft/未合并；最新head workflow runs=0、combined status entries=0，无CI结果。
- 当前mergeable=false；此前API查询结果不稳定，故不作为验收依据。
- 未执行rebase、merge或force update。


## 2026-12-26｜王国维m124七卡来源谱系与方法归属整改

- 核对王国维1903年《论教育之宗旨》清华大学转录文本，以及徐俊2023年《“德智体美劳”五育并举正源》来源考证。
- 纠正“康德三大批判直接移植”错误归因；现有研究指出“完全之人物”、身心/心育、知情意等构件与牧濑五一郎、立花铣三郎等日本教育学文本有关。日文原始文本页码仍待核。
- 将知情意三分定位为王国维原文的分析框架，不当作心理测量事实；保留原文对三者相互交错的说明。
- 将“发达且调和”与“纵向极致/横向平衡”分开；删除“忠君/尚武尚实”是该文直接批评对象的错误表述。
- 美育双重地位保留；五步设计、四栏自查、每日十分钟等均标为蒸馏者操作化，不归为王国维原著方法。
- 修订m124七张Skill，更新catalog/README，重新生成SKILL-INDEX；审计报告追加第61节，当前状态文件追加第17节。


## 2026-12-26｜教育学PR状态核验（m124纳入后）

- PR #1变更文件数70（67张Skill + catalog/index/README）。
- 最新head：`fdc1fd8469fcaade673ca3e50e61bd9cbb296158`；相对main ahead 227、behind 1。
- PR仍Open/Draft/未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- 当前mergeable=false；不执行rebase、merge或force update。


## 2026-12-26｜Ambrose m154七卡来源与方法整改

- 核对Ambrose等五位作者2010年英文第一版及2012年中文译本；确认原著面向大学教学，向其他场景迁移需标注。
- 按英文原著Chapter 1–7及Appendix B/F补充章节锚点。
- 修正m154发展阶段标签、Gagné归属、SDT具名对手、Ausubel意图归属、Lovett考试反思表发明者归属、Roediger对原理五的“修正/推翻”等问题。
- 七问诊断、三断点、社会文化批判、概念图工具物化等明确标为蒸馏者操作化或外部研究对读。
- 修订m154七张Skill，更新catalog/README，重新生成SKILL-INDEX；审计报告追加第62节，当前状态文件追加第19节。


## 2026-12-26｜教育学PR状态核验（m154纳入后）

- PR #1变更文件数76（73张Skill + catalog/index/README）。
- 最新head：`e854fd1a119bbbd06f56a5eb9da4a45c55156e5f`；相对main ahead 250、behind 1。
- PR仍Open/Draft/未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- 当前mergeable=false；不执行rebase、merge或force update。


## 2026-12-26｜Flavell m132七卡版本、章节与理论边界整改

- 核对2002年第四版作者、ISBN、九章结构及页码范围；更新各Skill source_chapter。
- 将导论九种理论视角与蒸馏者六项短名单分开；三因约束框架、九步诊断闭环标为蒸馏者综合。
- 将发展年龄点分列到Flavell 1993、Flavell et al. 1983、Baillargeon 1987；指标审查另列Piaget 1952与Baillargeon 1987。
- 元认知补入Flavell 1979独立论文与教材第七章Metamemory；三元操作系统标为蒸馏者框架。
- 理论变化卡修正旧理论崩塌和认知冲突必要性等过度推论。
- 修订m132七张Skill，更新catalog/README并重新生成SKILL-INDEX；审计报告追加第63节，当前状态文件追加第21节。


## 2026-12-26｜教育学PR状态核验（m132纳入后）

- PR #1变更文件数76（73张Skill + catalog/index/README）。
- 最新head：`93566c2f48bf0604ec704d606505fa11e070f9d7`；相对main ahead 270、behind 1。
- PR仍Open/Draft/未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- 当前mergeable=false；未执行rebase、merge或force update。


## 2026-12-26｜陈鹤琴m168六卡版本与样本整改

- 核对1925年初版与1930/1933年再版本，补入版本边界和再版本印刷页码。
- 明确1933年再版本27天/357问句与2008年《全集》270天记载冲突；暂以可直接回读的再版本正文为准，初版异文仍待核。
- 区分Smith & Hall 1247份问卷答案、568名儿童知识测验、两名侄子观察、Book & Nowell 124名大学生外部研究、陈鹤琴172名学生理解性学习测验（有效n=165）和镜画试验。
- 镜画天数357/353 OCR仍待核并排除；照片不能单独证明发展规律；环境因果链与五步回验标为蒸馏者综合。
- 修订m168六张Skill，更新catalog/README并重新生成SKILL-INDEX；审计报告追加第64节，当前状态文件追加第23节。


## 2026-12-26｜教育学PR状态核验（m168纳入后）

- PR #1变更文件数76（73张Skill + catalog/index/README）。
- 最新head：`af29af8c97722aa18f217b336cf73d738eba39dd`；相对main ahead 280、behind 1。
- PR仍Open/Draft/未合并；workflow runs=0、combined status entries=0，无CI结果。
- mergeable=true仅表示当前无Git合并冲突，不等于质量验收通过。
- 未执行rebase、merge或force update。


## 2026-12-26｜Herbart m137七卡1806年原版与方法归属整改

- 采用ETH Zürich/e-rara 1806年初版数字文本校核；核实导言p.17、四认知关节pp.124–127、教学阶段pp.166–172。
- 区分Herbart四关节、后世Formalstufen术语、Ziller/ Rein后续五步程序；凯洛夫传播关系保持待核。
- 修正apperception的后世理论归属、六节点演绎链、教育性教学的“唯一手段”过度解释、瑞士家教经历的直接因果、远近目的/KPI迁移和三手段企业类比。
- 修订m137七张Skill，更新catalog/README并重新生成SKILL-INDEX；审计报告追加第65节，当前状态文件追加第25节。


## 2026-12-26｜教育学PR状态核验（m137纳入后）

- PR #1变更文件数82（79张Skill + catalog/index/README）。
- 最新head：`206a7655ff83e48a04b0d393c8524a0fca300b4c`；相对main ahead 299、behind 1。
- PR仍Open/Draft/未合并；workflow runs=0、combined status entries=0，无CI结果。
- mergeable=false；未执行rebase、merge或force update。


## 2026-12-26｜教育学m58/m59全组审计与修订

- m58《教育过程》7张Skill全部回读并完成修订：纠正“四原则”误归；九步闭环与四维诊断改标蒸馏者综合；构造案例不再伪装原著案例；删除无来源的对照班显著效果；纠正“守恒倒水”为布鲁纳原著案例的错误；限制结构迁移自动发生的过度推论。
- m59《首要教学原理》7张Skill全部回读；修订6张，m59-ripple-design暂不修改。修正激活原则的零经验处理；三分钟示范时长；五问审计归属；固定三次扶撤；与维果茨基“同源”；单次迁移失败即未学会等问题。
- 主要来源：Bruner, The Process of Education (1960)；Merrill (2002), “First Principles of Instruction,” Educational Technology Research and Development, 50(3), 43–59, DOI 10.1007/BF02505024；Merrill后续综合论文与Pebble-in-the-Pond设计论文。
- 修订均写入教育学整改分支；本轮没有删除文件，没有合并PR。
- 最新分支head 4f1f29aa4a32672764d03f4286cec3a96beb7679；相对main ahead 333、behind 1；比较差异99个文件。
- PR #1仍Open/Draft/未合并；head无workflow runs及combined status，无CI结果。
- 下一项：教育学m60《剑桥学习科学手册》七张Skill审计。教育学库未验收前不切换第二库。


## 2026-12-26｜教育学m60《剑桥学习科学手册》第2版七卡审计

- 主版本锁定为Sawyer主编《The Cambridge Handbook of the Learning Sciences》第2版（2014），ISBN 978-1-107-03325-2；与2006第一版、2022第三版分开。
- 发现并纠正章节混号：第二版第3章脚手架、第8章设计研究、第12章教育评价、第13章学习分析、第36章结论；第一版第13章才是Carver的“Assessing for Deep Understanding”。
- 区分主编与章节作者；避免把多作者章节观点全部归给Sawyer。
- m60七张Skill全部修订：情境设计去绝对化；深层理解/迁移/实践参与分维度；设计研究不再称唯一方法；Hattie效应量标为外部来源；五步闭环标为蒸馏者综合；前概念诊断与最近发展区分开；脚手架不归结为维果茨基单一来源。
- 更新catalog、README、SKILL-INDEX的m60版本与主编信息；审计报告追加第69节。
- 最新分支head fc167b55e203d5ea3d414b531b21687cd9b62670；相对main ahead 357、behind 1；比较差异106个文件（103张Skill＋3个目录/索引文件）。
- PR #1描述已同步更新，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m61《剑桥学习科学手册》第3版七张Skill审计。


## 2026-12-26｜教育学m61《剑桥学习科学手册》第3版七卡审计

- 版本锁定为Sawyer主编第三版（2022），ISBN 978-1-108-84098-9。
- 逐章核对第3、4、5、6、8、9、19、20章作者和页码。
- 七张Skill全部回读并修订：认知学徒决策注释、概念转变四步、设计研究六步、五变量透镜、知识建构与CSCL整合、元认知校准四格、脚手架支持形态均明确区分原著与蒸馏者综合。
- 纠正概念转变四阶段模型的作者归属；取消未核验的图号；取消五变量乘法逻辑；区分知识建构与CSCL；脚手架撤架改为适应性调整。
- 更新m61 catalog、README、SKILL-INDEX版本元数据；审计报告追加第70节。
- 最新分支head d8d9de279eedb10efa32bbfc5d51ac1649eb298f；相对main ahead 378、behind 1；比较差异113个文件（110张Skill＋3个目录/索引文件）。
- PR #1描述已同步m61审计范围，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m62，先核对目录元数据再逐卡审计。


## 2026-12-26｜教育学m62《婴幼儿的人际世界》七卡审计

- 版本：Stern 1985英文原著；2000平装本新增作者导论；张庆译本，华东师范大学出版社2017，ISBN 9787567562462。
- 七张Skill全部回读并修订：情感调谐、核心自我四项不变量、四种自我感、言语自我、微观分析、照护条件批判、RIG。
- 主要纠正：情感调谐不等于机械模仿；四项核心自我不变量不是临床诊断量表；四种自我感按发展顺序出现但不是刚性阶段；Stern的语言表征论与Winnicott真/假自我分开；临床重建不等于实验验证；批判审计明确为蒸馏者扩展；RIG不排斥其他记忆表征，也不等于Bowlby内部工作模型。
- 更新m62 catalog、README、SKILL-INDEX版本元数据；审计报告追加第71节。
- 最新分支head 8c9c2b6b1c27b755e9e3a6b5a1398904a18b5959；相对main ahead 398、behind 1；差异120个文件（117张Skill＋3个目录/索引文件）。
- PR #1描述已同步m62审计范围，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m63，继续按目录顺序审计。


## 2026-12-26｜教育学m63 Siemens连通主义论文七卡审计

- 来源锁定为Siemens 2005年期刊论文（2004年先行发布），期刊卷期2(1)，pp.3–9。
- 原文页码核对：know-where p.4；自组织p.6；弱连接pp.6–7；八项原则pp.7–8；管道隐喻p.9。
- 七张Skill全部回读并修订：边界守卫、决策留痕、know-where三步、网络透镜、管道审计、自组织条件设计、弱连接桥接。
- 主要纠正：把解析者工具从原文模型中剥离；CCK08标为2008年后续案例；Granovetter作为外部来源；连接、know-where、弱连接、自组织、管道等保留原文锚点。
- 更新m63 catalog、README、SKILL-INDEX书目信息；审计报告追加第72节。
- 最新分支head 779896bc0f918f4483e4d897923488629b73ca2c；相对main ahead 418、behind 1；差异127个文件（124张Skill＋3个目录/索引文件）。
- PR #1描述已同步m63范围，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m64，继续逐库逐组审计。


## 2026-12-26｜教育学m64井上哲次郎《教育ト宗教ノ衝突》七卡审计

- NDL书目确认1893年4月初版、同月增补2版、5月再版及1902年第4版；当前SY.md未在仓库或资料库找到，Skill未注明底本，原文逐字校勘待补。
- 七张Skill全部回读并修订：公理审计、二分压强测试、个案代表性、自由两截化、制度回声、被发明的传统、论战文本体检。
- 纠正关键问题：前提反转不等于论证无效；分类不必强制变成连续谱；内村事件不是全书唯一材料；宪法第28条与1899训令分开；1893文本与1899政策只确认时间/主题对应，不推断直接影响；1927事件是另一部1925年著作引发的独立争议；取消“传统150年”门槛；删除未经核实的作者自评引文。
- 更新m64 catalog、README、SKILL-INDEX版本信息；审计报告追加第73节。
- 最新分支head f6b2ae43685c7f7027cdd8ad540ee34eb5adf3fb；相对main ahead 455、behind 1；差异134个文件（131张Skill＋3个目录/索引文件）。
- PR #1描述已同步m64范围，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m65，继续逐库逐组审计。


## 2026-12-26｜教育学m65《The Sovereign Child》七卡审计

- 来源：Aaron Stupple with Logan Chipkin, *The Sovereign Child*, Conjecture Institute, 2025-01-13；ISBN 9781544547978 / 9781544547985。
- 官方PDF核对：作者明确说建议来自认识论而非实证研究；家庭例子是轶事；不存在唯一最佳育儿方式；书中内容不构成医疗或精神医学建议。
- 七张Skill全部回读并修订：知识主权、退出权、规则自反性、稀缺祛魅、第三选项、自愿行为指标、双赢解题。
- 关键纠正：作者把规则特指为儿童无法退出的规则；Foul Four是概念分类；冰淇淋案例为连续数月的家庭轶事；删除内感受器归因；限制稀缺假设的临床迁移；“one of the best indicators”不是唯一指标；原书称四步过程并否认算法，八检查点属于蒸馏者扩展。
- 更新m65 catalog、README、SKILL-INDEX书目信息；审计报告追加第74节。
- 最新分支head c55232ae025e5bd42e20bd9d1b1c27d86f5a0f1e；相对main ahead 506、behind 1；差异141个文件（138张Skill＋3个目录/索引文件）。
- PR #1描述已同步m65范围，仍Open/Draft/未合并；workflow runs=0，combined status entries=0，无CI结果。
- 下一项：教育学m66，继续逐库逐组审计。


## 2026-12-26｜教育学m66 Giroux《教师作为知识分子》七卡审计

- 核对书目：Henry A. Giroux, *Teachers as Intellectuals: Toward a Critical Pedagogy of Learning*, Bergin & Garvey, 1988；ISBN 9780897891561/9780897891578。出版社目录可核对第4、6、11、15章的相关主题。
- 未在Library及当前仓库分支找到Skill所引用的SY.md，且底本未注明；原文逐页校勘暂缓。
- 七张Skill均回读并修订：将解析稿的内部节号、J编号、五项动作等与原书结构区分；反记忆、语言审查、第一步成本核算、三问身份检查、四问框架、声音地图等明确标注为蒸馏者综合/工具。
- 关键纠偏：反记忆不作为已证实的吉鲁独立方法；第一步与成本核算不是原书已核验算法；隐性课程推断需证据；语言检查取消十次频次门槛；转化性知识分子三重身份为蒸馏者综合；声音/抵抗分析不浪漫化违规行为。
- V1原文核验统一暂缓；V2迁移与V3方法识别保留为蒸馏层检查。更新catalog、README、SKILL-INDEX。
- 最新head b7fc88c16f42668473c5a9062e9c2a397545b7da；相对main ahead 530、behind 1；差异148文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m66审计说明；未合并。
- 下一项：教育学m67，按目录顺序继续。


## 2026-12-26｜教育学m67 Wellman《构建心智》七卡审计

- 书目核对：Henry M. Wellman, *Making Minds: How Theory of Mind Develops*, Oxford University Press, 2014；ISBN 9780199334919 / 9780190207472。出版社目录核对14章及相关主题。
- Library与当前仓库分支未找到Y.md，译本/底本未注明，原文逐页校勘暂缓。
- 七张Skill全部回读并修订，清除无法核验的解析稿内部节号。
- 核心纠偏：跨文化任务顺序并非完全一致（中国样本KA先于DB，美国样本DB先于KA）；五任务量表源自2004年7项候选任务筛选；错误信念任务不能单独代表整体心理理论；聋童语言证据须区分观察研究与训练研究；“本体升级”“实体—原则—解释”及流程清单明确为蒸馏者工具。
- 参考外部研究：Wellman & Liu 2004；Wellman, Cross & Watson 2001；Wellman et al. 2006；Fang et al. 2009；Schick et al. 2007；Wellman & Peterson 2013；Quesque & Rossetti 2020。
- 更新catalog、README、SKILL-INDEX。七张V1原文核验暂缓。
- 最新head a5e06ae7020b7b112ea7e6a907884f146f0f6455；相对main ahead 568、behind 1；差异155文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m67审计说明；未合并。
- 下一项：教育学m68，按目录顺序继续。


## 2026-12-26｜教育学m68 Giroux批判教育学跨书七卡审计

- 发现m68七卡并非单一本《批判教育学》来源，而是跨书蒸馏，主要涉及*Theory and Resistance in Education*、*Teachers as Intellectuals*、*Border Crossings*、*On Critical Pedagogy*及Giroux/Penna 1981隐藏课程论文；Willis《Learning to Labour》为外部民族志案例。
- 核对主要书目和章节：*Theory and Resistance*导言及第3—6章；*Teachers as Intellectuals*第11章；*On Critical Pedagogy*第5章；*Border Crossings*及1991年border pedagogy论文。
- 原标注《批判教育学》.md未在Library及当前仓库分支找到，底本/中文版本未明确；原文逐页核验暂缓。
- 七张全部回读并修订：书目逐卡映射；清理解析稿内部节号与M/F/S编号；将四要素、审计流程、安全空间等标为蒸馏者模型；隐藏课程概念不归为Giroux原创；抵抗不等于一切不服从；区分Willis案例与Giroux理论；技能训练不自动等于去技能化。
- 更新catalog、README、SKILL-INDEX，将m68标为跨书蒸馏。
- 最新head e79cac25fc766765c8349903b6139e271ae944f4；相对main ahead 593、behind 1；差异162文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m68审计说明；未合并。
- 下一项：教育学m69，按目录顺序继续。


## 2026-12-26｜教育学m69 Illich《去学校化社会》七卡审计

- 核对英文原著*Deschooling Society* (Harper & Row, 1971)七章结构及关键章节；中文版本确认吴康宁译2017汉英双语版ISBN 9787518414307、台湾1992译本ISBN 9789575517038。SY.md未在Library及当前分支找到，中文逐页映射待补。
- 重大来源纠偏：radical monopoly不见于*Deschooling Society*，直接出处为*Tools for Conviviality* (1973) Section III.2；该卡改为跨书综合。
- 七张Skill完成修订：概念反转清单不是Illich六步法；方案可行性审计属于蒸馏者独立评价；Epimethean/Promethean为伦理意象而非固定人格二分；隐藏课程定位第1章且原文有多组混淆；Institutional Spectrum第4章并将convivial译为共生性/自主协作性；Learning Webs第6章四类网络准确映射且不否定计划教学；激进垄断术语来源与教育应用分开。
- 更新catalog、README、SKILL-INDEX；未删除卡片。
- 最新head d1681eefa8206c27229b88df9dd7488fdca88740；相对main ahead 632、behind 1；差异169文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m69说明；未合并。
- 下一项：教育学m70，按目录顺序继续。


## 2026-12-26｜教育学m70 Spelke《Core Knowledge》七卡审计

- 纠正书目：原目录中文题名并非正式书名；核心来源为Spelke（2000）“Core Knowledge,” *American Psychologist* 55(11):1233–1243, DOI 10.1037/0003-066X.55.11.1233。编辑说明注明该文为获奖演讲、未经同行评审。
- 补充核对Spelke & Kinzler（2007）“Core Knowledge”及Spelke（2017）“Core Knowledge, Language, and Number”。Y.md未在Library及当前分支找到，中文逐页映射待补。
- 七张Skill全部回读并修订：四类早期表征与2007四/五系统框架分开；组合灵活性不排他；跨物种相似不等于机制同源；领域特异性不等于完全隔离；五步闭环与signature limits均标为蒸馏者工具。
- 重大事实纠错：Simon、Hespos与Rochat（1995）是对Wynn（1992）的复制支持，不是推翻算术效应；Carey & Xu（2001）是物体表征/object files研究，不是算术反证；Leibovich等（2017）是连续量解释的外部批评。
- 更新catalog、README、SKILL-INDEX，将m70明确为论文来源而非图书。
- 最新head 1c48ea454c71bc0dcd5e7cd7e04df9691fcdd9e3；相对main ahead 649、behind 1；差异176文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m70说明；未合并。
- 下一项：教育学m71，按目录顺序继续。


## 2026-12-26｜教育学m71 佐藤学《学习革命：教室与学校的未来形象》七卡审计

- 核对书目：佐藤学《教室と学校の未来へ―学びのイノベーション》（小学馆，2023，ISBN 9784098402311）；中文译本《学习革命：教室与学校的未来形象》（徐国兴、于莉莉译，华东师范大学出版社，2025，ISBN 9787576057096）。中文目录确认18章，相关章节定位与卡片主体基本对应。
- 原标注《学习革命：教室与学校的未来形象》.md未在当前仓库分支或Library定位；七卡V1原文逐页核验未完成。书目与目录核对不能替代原文段落校勘。
- 七张Skill全部回读并在整改分支中完成第一轮修订：探究对话、渐进改革路径、共有+挑战双螺旋、技术放大器、三方向审查、三子系统生态观、愿景引领。
- 主要问题：乡镇中学案例和三年效果叙述存在把构造示例写成实证的风险；第4章跨地域案例被过度推论为最大规模证据链或“资源不重要”；三个学习转型方向与学习共同体三大哲学容易混淆；“技术放大文化”被命名为定律；蒸馏者评论及Q/8.x内部标号存在误归作者风险。
- 修订：将构造案例明确标注为假设示例，移除无证据的三年效果、教师留任、家长信任及学校推广结果；限制跨地域案例的推论范围；区分三种学习转型方向与公共性/民主主义/卓越性三大哲学；将技术放大文化限定为条件性假设；把“作者警告/作者盲点”改为蒸馏者风险提示/审计者评注，并说明内部标号不是原著页码。
- 未删除卡片；原始main未修改。七张已在整改后逐卡复读，确认修改落地；原文逐页核验与独立审阅仍待，故均为“修改/待核”，不能验收。
- 整改分支PR #1仍Open/Draft、未合并；本轮读取head beda0da3d1ee287b030f9b0fe8e86fc4c26a3ae7，base 00b14f882e462fe1db7ff41ed91cd27d3267a4df；相对main ahead 694、behind 1；changed_files=183；无CI状态。
- 下一项按目录顺序继续m72。


## 2026-12-26｜教育学m71 佐藤学《学习革命》七卡审计

- 书目确认：佐藤学，*教室と学校の未来へ―学びのイノベーション*（小学馆2023，ISBN 9784098402311）；中文译本《学习革命：教室与学校的未来形象》（徐国兴、于莉莉译，华东师范大学出版社2025，ISBN 9787576057096）。
- 按真实目录映射七卡：第3、5章探究对话；第1、2、6、7、8章学校改革与愿景；第14章共有/挑战学习并参照第5、13章；第9、16章ICT；第11—15章学习原则；第1、6—8章三层改革结构；第2、6—8章愿景领导。
- 原标注中文MD源文件未在Library及当前分支找到；目录已核对，原文逐页核验待补。
- 七卡全部回读修订：探索性对话改为“探究对话”；三阶段改革、九步流程、双螺旋、技术放大器、三维原则和三子系统结构均明确为蒸馏者整理；避免二分判型、技术决定论和单层改革必然失败等过度断言。
- 删除无来源的“协作学习元分析不稳定”和日本改革复制性批评；将多个三年后升学率、教师/家长态度改变等无出处数据改为假设场景。
- 更新catalog、README、SKILL-INDEX。
- 最新head beda0da3d1ee287b030f9b0fe8e86fc4c26a3ae7；相对main ahead 694、behind 1；差异183文件；无workflow runs和combined status。
- PR #1仍Open/Draft，待同步m71说明；未合并。
- 下一项：教育学m72，按目录顺序继续。


## 2026-12-26｜教育学m72—m74连续审计

- m72《教师花传书》：陈静静译、钟启泉审校，华东师范大学出版社2016，ISBN 9787567550735。七卡已完成第一轮整改。修正来源归属、内部标号、构造案例、五向学习绝对化、五秒等待和站位固定映射；正式评价与事实共研区分。原始MD/原书逐页核验缺失，待核。
- m73《静悄悄的革命》：李季湄译，教育科学出版社2014，ISBN 9787504190710；另有长春出版社2003版。七卡第一轮整改：移除无来源话语占比和成效数据；Rowe/Tobin文献细节待补；等待时长、日志阈值和时间配比不再作为普遍标准；七步流程标为蒸馏者整合；三重对话操作化保留边界。原始MD/逐页核验缺失，待核。
- m74《教育技术学》：何克抗、李文光，北京师范大学出版社，2002初版/2009第二版线索，ISBN 9787303063284。七卡第一轮整改：AECT五范畴与线性流程区分；AECT定义与何克抗学科定义区分；哈蒂效应量不作为“双主结构”直接证明；Clark/Kozma论争纠偏；五步闭环明确为蒸馏者整合。具体底本和原始MD未定位，待核。
- 21张Skill已在独立整改分支完成第一轮修订并回读；没有任何一组因此自动验收通过。主分支未改。
- 最新PR #1 head：af800a78cfbc35a5214da4f5d0a668a404339aae；PR仍Open/Draft、未合并；本轮分支差异文件204个；CI状态待最终复核。
- 下一项按目录顺序继续m75《终身教育引论》，教育学库保持当前唯一工作对象。


## 2026-12-26｜教育学m75 保尔·朗格朗《终身教育引论》七卡审计

- 版本核对：Paul Lengrand, *An Introduction to Lifelong Education*，Croom Helm / UNESCO Press，1975年New Enlarged Edition；1970年已有同名UNESCO版。1985年中文译本《终身教育引论》，周南照、陈树清译，中国对外翻译出版公司，145页。其目录含第二部分第6章“与作者的谈话”，与1975增订版结构吻合；1985版直接底本仍待版权页确认。
- 原标注《终身教育引论》.md未在Library及当前分支找到；1975英文增订版可核，中文逐页校勘待补。
- 七卡全部回读并修订：challenge-inventory、dialogic-closure、four-forces-audit、integration-principle、learn-to-learn、multi-channel-supply、stock-flow-reframe。
- 真实章节映射：第一部分第1章现代挑战、第2章四项作用因素、第3—5章终身教育意义/内容目标/策略；第二部分第2章内容与方法；第二部分第1—5章和第一部分第6章用于多渠道分析；第二部分第6章作者访谈。
- 主要纠偏：四项因素按原文改为政治革命、消费者的抗争（the battle of the consumer）、发展及其问题、成人教育；四力推阻矩阵为蒸馏者工具。作者访谈不是作者提出的对话闭合方法。终身教育整合原则需要制度支持，不等于反对新增机构。“学会学习”按原文能力要素解释；多渠道分类为蒸馏者综合；“存量—流量”是蒸馏者经济学比喻。
- 1975年英文增订版与1985年中文译本的目录结构吻合，但中文译本直接底本未由版权页确认。七卡V1状态均为“英文版与章节结构已核、中文逐页映射待补”，不验收通过。
- 更新catalog、README、SKILL-INDEX。
- 最新head d696758a6978360ad338a3dbb2ae99bd510411be；相对main ahead 874、behind 1；差异274文件；无workflow runs和combined status。
- PR #1仍Open/Draft、未合并；未执行merge。
- 下一项：教育学m76《被压迫者教育学》，按目录顺序继续。


## 2026-12-26｜教育学m76 保罗·弗莱雷《被压迫者教育学》七卡审计

- 版本核对：葡萄牙语原著1968年、英语版1970年；英语30周年纪念版Continuum 2000，Myra Bergman Ramos英译，ISBN 9780826412768。中文《被压迫者教育学》顾建新、赵友华、何曙荣译，华东师范大学出版社2001年30周年纪念版，133页，ISBN 7-5617-2792-5 / 978-7-5617-2792-8；2014年修订版ISBN 9787567516281，正文177页。实际蒸馏底本未确认。
- 原标注《被压迫者教育学》@.md未在Library及当前分支找到；英文版章节结构可核，中文逐页校勘待补。
- 七卡全部回读修订：banking-diagnostic、consciousness-ladder、dialogue-five-conditions、domination-compass、liberation-nine-step、praxis-spiral、thematic-investigation。
- 重要归属纠正：魔幻/非通达、朴素通达、批判通达意识三分主要来自Freire *Education for Critical Consciousness*（1973），并非《被压迫者教育学》正式三阶梯；m76意识卡已改为跨文本综合。
- 原著章节核对：第2章储蓄式教育；第3章对话条件与生成主题调查；第4章反对话行动四特征（征服、分而治之、操纵、文化侵略）。十项储蓄关系特征、五条件检查表、四方位罗盘均区分原著概念与蒸馏者工具。
- 九步解放闭环、praxis螺旋、主题调查五步清单及数量阈值均明确为蒸馏者操作化，不伪装成作者固定流程。
- Angicos拼写纠正；外部项目史记录380人开始课程、40小时后约300人被评为具备识读能力。该案例不再被当作《被压迫者教育学》章节的独立效果验证。
- 更新catalog、README、SKILL-INDEX；七卡V1均标记为版本/章节来源已核、中文页码与原始MD待补。
- 最新head 108c23e504586cc6d737ec8ae738ad10ce54720c；相对main ahead 956、behind 1；差异300文件；无workflow runs和combined status。
- PR #1仍Open/Draft，未合并；未执行merge。
- 下一项：教育学m77《我们如何学习》，按目录顺序继续。


## 2026-12-26｜m76二次复核补记

- 七张Skill全部在整改分支复读；本轮新增修订五张：banking-diagnostic、consciousness-ladder、dialogue-five-conditions、liberation-nine-step、thematic-investigation。domination-compass与praxis-spiral完成复核，无需新增文字修改。
- banking-diagnostic：删除“教育史最广泛引用清单”“一张表即可诊断学校”等无来源夸大表述；十项师生关系特征仍锚定原著第2章，诊断表为蒸馏者工具。
- consciousness-ladder：进一步校正为Freire *Education for Critical Consciousness*（1973）中的semi-intransitive、naïve transitivity、critical transitivity；“魔幻解释”不是独立阶段，也会部分出现在naïve transitivity。明确该框架是跨文本、历史语境中的概念对照，不可作为个人固定发展阶段或诊断量表。该书英文本1973年初版得到书目记录支持。
- dialogue-five-conditions与liberation-nine-step：将五项对话条件从机械评分/始终在线门槛改为规范性维度与反思检查；五条件清单及九步闭环仍明确标为蒸馏者操作化。
- thematic-investigation：移除跨场景通用“10个生成词/3个情境”硬门槛；以参与者实际生活矛盾、候选主题质量和筛选理由作为完成标准。
- Angicos历史数字以Paulo Freire Institute的50周年项目时间线复核：380名居民于项目启动时参加；1月28日首个识字课使用生成词“belota”；4月2日记载第40小时活动；项目结束评估记载300名参与者被认定具备识读能力，识字测试成功率70%、政治化测试成功率87%（时间线引Lyra 1996:171）。不再把300人简单表述为“40小时后全部达标”，也不把项目结果当作蒸馏流程的因果验证。
- m76状态仍为“修改/待核”：英文原著章节结构及跨书归属已核，中文原书逐页页码、实际蒸馏底本及原始MD仍未定位；不验收通过。
- 教育学PR #1：Open、Draft、未合并；当前PR head为62ee4e857a0be7faaea29d68a52fca72d41d0737；相对main ahead 972、behind 1；PR changed_files=330，changed-file listing亦为330项（327张Skill+3个目录文件）；最新head workflow runs=0，无CI结果。未执行merge、rebase或force update。
- 下一项：教育学m77《我们如何学习》，仍只审计教育学库。


## 2026-12-26｜m77 克努兹·伊列雷斯《我们如何学习》七卡专项审计

### 版本与底本
- 英文原著：Knud Illeris, *How We Learn: Learning and Non-learning in School and Beyond*，Routledge 2007年第一版，ISBN 9780415438476；Routledge 2017年第二版，ISBN 9781138689817。
- 中文译本：孙玫璐译，教育科学出版社2010年版，332页，ISBN 9787504146144；2014年第2版，333页，ISBN 9787504190529；2021年版，340页，ISBN 9787519124427。
- 版本信息由Routledge、大学图书馆目录及作者机构资料交叉核对；原始蒸馏MD未在Library检索到，实际蒸馏底本仍未确认，中文页码逐页核验未完成。

### 七卡复核与修订
- 七张全部复读：barrier-unblock、kolb-cycle-check、learning-type-diagnostic、nine-step-design-loop、nonlearning-detective、tacit-channel、triadic-checkup。
- barrier-unblock：纠正最严重的概念错配。作者的三类主要非学习现象为误学（mislearning）、学习防御（learning defence）和学习抵抗（learning resistance），分别主要关联内容、激励、互动维度。矛盾心理（ambivalence）是学习防御的常见形式，不是第四类；学习抵抗是面对不可接受内容时的主动回应，也可能成为顺应性或转换性学习的起点，不等于环境惩罚尝试，更不能简单以改奖惩“拆除”。
- kolb-cycle-check：明确体验式学习循环源自Kolb（1984），Illeris只是相关讨论；四环节不作为所有学习任务的硬性顺序，删除学习风格匹配教学的处方化表述。
- learning-type-diagnostic：核对第4章四种学习类型——累积、同化、顺应、转换；不把它们处理为每个人必须逐级上升的固定阶梯；转换学习不简化为“批判反思”或普遍追求的最高目标。
- nine-step-design-loop：九步明确为蒸馏者跨章节整合，可合并、跳过或调整；删除未经证实的“培训失败八成源于动机与互动缺失”及案例成效因果断言。
- nonlearning-detective：延迟检验与三分归因明确为蒸馏者工具，不与作者的误学/学习防御/学习抵抗分类混用；“言语泡沫”案例保留待Inhelder原始研究核验。
- tacit-channel：区分默会知识与无意识学习；“默会—表达—再练习”标为蒸馏者建议，不强制所有默会知识完整外化。
- triadic-checkup：术语校正为内容（content）、激励（incentive）、互动（interaction）；0–2评分只是本卡自设粗略记录工具，不是作者量表。
- m77七卡均为“修改/待核”，不验收通过；原始蒸馏MD、实际底本及中文页码仍待补。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；最新观测head 584a7963340daae60b7c89373aff3eb88bb5caff；相对main ahead 1013、behind 1，diverged。
- PR REST元数据changed_files=345；changed-file listing在本轮连续读取出现348项，存在数量不一致；compare接口只返回300个文件条目，不能作为完整文件数。PR正文中的m77 head/文件数描述可能滞后，待最终整库审计时统一刷新。
- 最新head workflow runs=0，无CI结果。未执行merge、rebase或force update。
- 下一项：教育学m78《始于家庭：关怀与社会政策》，只继续教育学库。


## 2026-12-26｜m78 内尔·诺丁斯《始于家庭：关怀与社会政策》七卡专项审计

### 版本与底本
- 英文原著：Nel Noddings, *Starting at Home: Caring and Social Policy*，University of California Press，2002年第一版，349页，ISBN 9780520230262。
- 中文译本：侯晶晶译，教育科学出版社2006年版，324页，ISBN 9787504134257（ISBN-10：7-5041-3425-2）。图书馆目录与出版社书目记录相互印证。
- 原始蒸馏MD未在Library检索到；中文译本逐页核验未完成。

### 七卡复核与修订
- 七张全部复读并修订：caring-relation、concept-rebuttal、home-conditions-audit、inversion-method、needs-distinction、place-lens、relational-self。
- caring-relation：按原著第1章校正为三项关系判据：关怀者的专注与动机移位、相应行动、被关怀者可辨认的认识/回应。所谓“四环节”是蒸馏者检查表，不是作者四步模型；不要求口头感谢，也不能要求对方必须回应。
- needs-distinction：第3章确有表达需要与推断需要之分；删除“表达需要永远优先”的暗示。诺丁斯要求两类需要都被评估，推断需要可能必要，但需说明依据、协商并警惕家长主义。
- home-conditions-audit：安全、连续、回应、可归四维明确为蒸馏者从原著多项最佳家庭特征中选择的审查入口，不是作者正式命名的四条件模型，也不穷尽原著关于需要协商、合作、学习、道德/审美发展、地方感和自然等内容。
- inversion-method：原著的论证方向确实从最佳家庭向社会政策外推；“倒置法”是本卡命名的分析标签，不是作者正式命名的通用方法。四维条件属于选择性工具。
- concept-rebuttal：概念区分、反例、类比外推三项方法标为蒸馏者对全书论证方式的重建；纠正“本书不提供经验数据/制度分析”的绝对表述，改为规范性社会政策论证而非系统经验评估或完整实施手册。
- place-lens：避免把“家不是房子”绝对化；处所包括关系、记忆和归属，但物质住房与基本保障不可被关系性解释替代。
- relational-self：保留关系性自我概念，删除“被关怀必然产生独立”的普遍因果暗示，并纠正把自由/平等简化成必然零和的二分说法。
- m78七卡状态均为“修改/待核”，不验收通过；原始蒸馏MD及中文页码仍待补。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head cfe716f5229aa393443e975ce5d624900453e3d1；相对main ahead 1037、behind 1；changed_files=358；文件列表与PR元数据本轮一致；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m79《学会关心》，仍只审计教育学库。


## 2026-12-26｜m79《学会关心》P0来源错配：七卡删除

### 书目核对
- 《学会关心：教育的另一种模式》对应Nel Noddings, *The Challenge to Care in Schools: An Alternative Approach to Education*；英文初版1992，2005年第2版。中文2003年首译本（教育科学出版社，于天龙译，243页，ISBN 7-5041-2591-1）；2011年第2版（ISBN 9787504153364）；2015年版/重印（ISBN 9787504190512）；2024年上海教育出版社新译/重版（331页，ISBN 9787572026836）。
- m79七卡实际引用的“The One-Caring”“The Cared-For”“An Ethic of Caring”“Moral Education”等章节结构，对应另一部著作*Noddings, Caring: A Feminine Approach to Ethics and Moral Education*（1984）及其2013年第二版更新本*Caring: A Relational Approach to Ethics and Moral Education*，不属于*The Challenge to Care in Schools*的目录结构。
- *The Challenge to Care in Schools* 2005年第2版实际12章为：Shallow Educational Response to Deep Social Change、Caring、Beyond the Disciplines、An Alternative Vision、Caring and Continuity、Caring for Self、Caring in the Inner Circle、Caring for Strangers and Distant Others、Caring for Animals, Plants, and the Earth、Caring for the Human-Made World、Caring for Ideas、Getting Started in Schools。

### 处理结果
- 判定为P0级来源错配，涉及七卡整体理论来源与章节锚点，不属于页码小错。
- 按审计规则删除七张m79 Skill文件：care-completion-check、care-critique-audit、care-education-four、engrossment-listening、ethical-care-recall、motivational-displacement、relation-first-lens。
- catalog.json保留m79书目但skills置空；SKILL-INDEX.md与README.md同步改为0张有效Skill，并注明原七卡因来源错配删除，待基于本书重审。
- 未将这七张Skill改挂到*Caring*，未新建Skill；Library未找到原始中文蒸馏MD。m79暂时没有可验收的有效Skill，需后续以《学会关心》真实底本重新审计。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head 52e183857fa354f3301f3987ed7723c40180166f；相对main ahead 1062、behind 1；changed_files=372（文件列表372，369张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m80《思维与语言》，继续逐库审计。


## 2026-12-26｜教育学库m80—m100第一轮专项审计

m80—m100共21个材料组，第一轮逐组核查书目/版本、作者原文与蒸馏者模型归属、案例证据和跨书概念来源。原始蒸馏MD未在Library定位，故逐页引文核验仍待补；原卡V1/V2/V3勾选不作为本轮独立验证凭据。主要修订如下：
- m80维果茨基《思维与语言》：概念形成改为主要阶段与复合思维多种形式；脚手架标明为Wood、Bruner、Ross后续概念，三区定位与私语保护为蒸馏者工具。
- m81维果茨基《教育心理学》：区分1926单行本与2016全集第6卷；ZPD不归入1926单行本；五步翻译闭环改标蒸馏者思想史重建。
- m82修正《社会中的心理》为《社会中的心智：高级心理过程的发展》，补全四位编者及译者，明确为编辑选编文集。
- m83修正中文书名为《哲学与幼童》；m84区分《哲学与幼童》与《童年哲学》，修正年龄、权利与艺术表达的绝对化表述。
- m85—m86柯尔伯格材料改为多源研究语料，区分Vol.I、Vol.II、论文、评分手册和外部研究。
- m87明确《什么是教育》是1977年选编读本；九步、AI外包和“眼睛有光唯一指标”不归作者。
- m88修正Hebb规则、睡眠重放、LTP及分布式表征的证据关系。
- m89七张卡因来源错配在此前P0处理中已撤下，catalog skills为空；不转挂到另一部诺丁斯著作。
- m90明确《教育思想的演进》1938年编辑出版讲稿属性；“有方法的社会化”来源是《教育与社会学》；标记跨著作整合。
- m91夸美纽斯《大教学论》核对33章与1657拉丁版；纠正卢梭直接批判归属及感官直观、纪律等普遍化表述。
- m92区分自我决定理论、非焦虑临在、压力三分法等外部来源；修正三种基本心理需要与N.U.T.S.工具边界。
- m93 Pinar 1994论文集：Sexuality不窄化为“性别”；Currere源头追溯Pinar与Grumet 1976前后；标明蒸馏者工具。
- m94补全四位合著者及1995/2004版次；Currere、复杂会话和蒸馏者主持工具分开。
- m95补全NRC报告及Bransford、Brown、Cocking编者；四中心不是每课等量清单；九步流程为蒸馏者模型；迁移不要求“一切情境”。
- m96补全克龙曼2018中文译本；三问、倒金字塔、五步流程、意义窗口与三重驱逐均标为蒸馏者模型。
- m97修正心理表征、自动化、平台期、可塑性和天赋论；3F/九步流程标为蒸馏者工具，未核实案例不作为实证。
- m98明确变构模型为类比，修正抗药性机制及迁移判断。
- m99保留Doll的4R理论，区分蒸馏者审计工具与原著观点。
- m100注明Selwyn第三版2022；第二层数字鸿沟追溯Hargittai等来源；四层定义、五相炒作周期、三问审计标为蒸馏者操作化。

catalog与索引已同步：m79书目保留、0张Skill；README和SKILL-INDEX按catalog重新生成，当前128册、886张有效Skill（原893为过期计数）。m80—m100仅第一轮修改/待核，尚未独立验收；下一项按目录顺序为m101。


## 2026-12-26｜m80 列夫·维果茨基《思维与语言》七卡专项审计

### 版本与底本
- 中文版：李维译，北京大学出版社2010年版，184页，ISBN 9787301179437；大学图书馆书目将作品语种标为chi/rus，故不能默认该译本直接译自1962或1986英文版。俄文具体底本版次仍待核实。
- 英文对照：1962年Hanfmann、Vakar英译；1986年MIT Press修订扩充版由Alex Kozulin编辑。不同语言版本页码不可互换。
- 原始中文蒸馏MD未在Library检索到，中文译本逐页核验未完成。

### 七卡复核与修订
- 七张全部复读并修订：concept-dual-track、concept-formation-stages、internalization-from-outside-in、language-mediation、private-speech-protection、scaffold-fade-rhythm、zpd-zone-locator。
- concept-formation-stages：纠正为三大阶段——含混堆积、复合思维、概念思维；复合思维内部包含联想、链式、集合、弥散、假概念等形式，潜在概念为重要过渡形态。删除原著“四阶段”误标。
- concept-dual-track：日常概念与科学概念是相互作用的发展线；“双轨制”是分析性概括，不是作者正式命名的程序。
- internalization-from-outside-in：以社会言语→自我中心言语→内部言语的变化为核心；“社会→符号→个体”是蒸馏者简写，不是原著固定三步公式；删除“内化永远不完全”的绝对结论。
- language-mediation：删除未经核实的“语言是思维的骨骼”引文；改为语言参与思维形成与组织，但思想不完全等同于语言。“心理工具”作为维果茨基更广泛理论背景，不冒充本书独立章节模型。
- private-speech-protection：纠正原著术语为自我中心言语（egocentric speech）；private speech是后续研究常用术语。将“绝不打断”改为先判断任务调节功能，再作情境化回应。
- scaffold-fade-rhythm：明确脚手架概念由Wood、Bruner、Ross等后续研究发展，不是维果茨基原著术语；独立表现只能作为掌握/内化证据，不能直接证明内部过程已经完成。
- zpd-zone-locator：最近发展区在原著第6章有依据；三区定位是蒸馏者操作化，不是作者正式三分法。
- m80七卡均为“修改/待核”，不验收通过；原始蒸馏MD和中文页码待补。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head ec8bdb7608b20f5b2a85fe3695ca23355ed23699；相对main ahead 1078、behind 1；changed_files=372；文件列表与REST一致；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m81《教育心理学》，继续逐库审计。


## 2026-12-26｜m81 列夫·维果茨基《教育心理学》七卡专项审计

### 版本与底本
- 俄文原著《Педагогическая психология》，1926年。
- 中文单行本：龚浩然、许高渝等译，浙江教育出版社2003年版，233页，ISBN 7-5338-4769-5。
- 2016年《维果茨基全集》第6卷（473页，ISBN 9787533683054）包含两部分：1926年《教育心理学》与1935年《教学过程中儿童的智力发展》文集，不能混为一个年代的文本。
- 英文译本由Robert Silverman译，1992年St. Lucie Press出版、后由Routledge/CRC发行（1997版，416页，ISBN 9781878205155）。原始中文蒸馏MD未在Library检索到；具体俄文底本版次和中文页码待核。

### 七卡复核与修订
- 七张全部复读并修订：five-step-translation-loop、foreign-theory-critique、instruction-leads-development、stimulus-history-diagnosis、teachability-design、use-before-manual-reading、version-boundary-citation。
- five-step-translation-loop：五步是蒸馏者后设分析框架，不是维果茨基本人方法；删除“反射学是全苏联唯一官方语法、作者不得不使用”的无证断言。
- foreign-theory-critique：保留“引用—比较—批判”作为分析工具；删除未经核实的民族/本位立场推断及“石器/青铜”伪引语。
- instruction-leads-development：改为跨版本辨析。1926年文本讨论教育、社会因素与儿童发展；“教学走在发展前面”的经典命题及最近发展区论证须引用1934—1935年后期文本。2016年全集第6卷引用时必须标注具体部分。
- stimulus-history-diagnosis：刺激史与条件反射仅作为可能的诊断视角；“惩罚使作业成为恐惧刺激”是蒸馏者课堂应用示例，不是已核实的原著案例，也不是行为问题的完整解释。
- teachability-design：删除“所有心理机能都可被教学训练”的普遍断言；改为分别考察心理过程与教育条件的关系及其边界。
- use-before-manual-reading：删除“多数结论被作者本人推翻”的概括，改为早期文本与后期理论之间的延续、修订和断裂比较。
- version-boundary-citation：明确2003年单行本与2016年两部分全集的文本边界；ZPD属于后期文本，脚手架术语由Wood、Bruner、Ross于1976年提出。
- m81七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head 302a5ef1405bd3736145ef662c8ecee12914878e；相对main ahead 1104、behind 1；changed_files=379（376张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m82《社会中的心智：高级心理过程的发展》，继续逐库审计。


## 2026-12-26｜m82 维果茨基《社会中的心智：高级心理过程的发展》七卡专项审计

### 版本与底本
- 英文版：*Mind in Society: The Development of Higher Psychological Processes*，Harvard University Press，1978年，xi+159页，ISBN 9780674576292；由Michael Cole、Vera John-Steiner、Sylvia Scribner、Ellen Souberman编选与组织。
- 中文版：《社会中的心智：高级心理过程的发展》，麻彦坤译，北京师范大学出版社2018年版，203页，ISBN 9787303212866。
- 本书是编者从维果茨基不同文本中选编、组织的论文集，不是作者按单一书稿连续撰写的专著。仓库解析稿原文件名写作“社会中的心理 LY.md”，与正式中文题名“社会中的心智”不一致；原始MD未在Library定位。

### 七卡复核与修订
- 七张全部复读并修订：internalization-two-stage、mediation-boundary-guard、mediation-triangle、steelman-pairing-critique、symbol-ladder-design、unit-double-stimulation、zpd-calibration。
- internalization-two-stage：将“两次出现”限定为高级心理机能的文化发展规律；强调它描述社会来源与个体发展，不是所有心理活动的机械两阶段流程。
- mediation-triangle：校正柯勒猿实验归纳。原文讨论工具使用与符号活动的相互独立，不支持“动物工具不累积、不传递”的绝对结论；S-X-R图式作为解释性简化。
- mediation-boundary-guard：三条边界明确为蒸馏者对全书的审查工具，不再归为作者逐条提出的批判。
- steelman-pairing-critique：“最强版本—六路反驳—逐条评断—配对”明确为蒸馏者方法；单元分析等跨文本方法须另查原始出处。
- symbol-ladder-design：校正书写前史的主要发展关系为手势、象征性游戏/物品替代、绘画、书写；物品替代属于游戏中的符号活动，序列不构成所有儿童必须遵循的固定课程阶梯。
- unit-double-stimulation：聚焦第5章功能性双重刺激法；“词义是言语思维的分析单位”属于《思维与语言》，不再冒充本书第5章证据。
- zpd-calibration：ZPD作为依任务、协助和学习者状态变化的可观察教学判断，不是固定可测区间；三区分类属于蒸馏者工具。
- m82七卡均为“修改/待核”，不验收通过；原始MD与中文页码仍待补。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head 73c8bc8527aca9f06e195ebb8722261ab3b61a82；相对main ahead 1138、behind 1；changed_files=393（390张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m83《哲学与幼童》，继续逐库审计。


## 2026-12-26｜m83 加雷斯·B·马修斯《哲学与幼童》七卡专项审计

### 版本与底本
- 英文原著：Gareth B. Matthews, *Philosophy and the Young Child*，Harvard University Press，1980年，115页，ISBN 9780674644763。
- 中文版：《哲学与幼童》，陈国容译、蒋永宜校译，生活·读书·新知三联书店2015年版，ISBN 9787108053145；2020年另有新版/重印书目，ISBN 9787108069030。
- 仓库原始文件名写作“幼童与哲学.md”，与正式中文题名《哲学与幼童》顺序不同；原始蒸馏MD未在Library定位。解析稿的2.1/2.2/4.2/6/7/9等均为内部编号，不是原著章节编号。

### 七卡复核与修订
- m83原有七卡：five-six-window、invitation-detector、playmate-cultivation、probe-over-answer、text-juxtaposition、underestimation-alert、wonder-archive。
- five-six-window：删除。其核心经验断言“五六岁儿童比十三四岁儿童更可能提出并思考哲学问题”没有找到指定1980年原著的可核验页码或章节锚点；可能涉及马修斯后期《童年哲学》（m84）的跨书污染，但未在无证据情况下转挂。
- 剩余六卡全部复读并修订书目与来源边界；A1案例区统一暂时清空，等待原始中文底本，以免把解析稿构造的家庭场景、父亲回应、每周问题时光、渡口石档案等误当作原著对话。
- underestimation-alert：去除对五六岁年龄窗口的依赖；收窄对标准化测量及皮亚杰研究的批评，改为蒸馏者的测量盲区诊断工具，不泛化为对全部皮亚杰研究的否定。
- invitation-detector、playmate-cultivation、probe-over-answer、text-juxtaposition、wonder-archive：保留为候选方法工具，但原著案例和引文均待译本逐页核验，不验收。
- m83现有六卡状态均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head b847f19fc8a29655ef93c3b91b8a1e42c369a43f；相对main ahead 1211、behind 1；changed_files=414（411张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m84《童年哲学》，继续逐库审计；m83的五六岁年龄比较不自动转入m84。


## 2026-12-26｜m84 加雷斯·B·马修斯《童年哲学》七卡专项审计

### 版本与底本
- 英文原著：Gareth B. Matthews, *The Philosophy of Childhood*，Harvard University Press，1994年，136页，ISBN 0674664809 / 9780674664807。
- 中文版：《童年哲学》，刘晓东译，生活·读书·新知三联书店2015年版，218页，ISBN 9787108053244。
- 原始蒸馏MD未在Library定位；本轮以书目、出版社简介和目录结构核对为主，未完成中文译本逐页核验。
- 已将解析稿内部编号与原著章节分开，映射章节：第4章Piaget and Philosophy、第5章Piaget and Conservation、第7章Children's Rights、第8章Childhood Amnesia、第9章Childhood and Death、第10章Literature for Children、第11章Child Art。

### 七卡复核与修订
- 七张全部复读并修订：amnesia-return、gauge-domain-audit、literature-art-lens、mutual-liberation、name-first、no-standard-age、rights-subject。
- amnesia-return：区分原著对童年健忘症的讨论与临床诊断；“存在的遗忘”和回访练习标为蒸馏者的哲学解释与操作化。
- gauge-domain-audit：收窄对皮亚杰的批评；守恒任务测量守恒理解，不能单独裁决儿童能否进行哲学对话，也不构成对全部皮亚杰研究的否定。
- literature-art-lens：改为将儿童文学与儿童艺术作为观察儿童经验和思考的材料；不再宣称每篇儿童文学都是哲学文本、每幅儿童画都表达认识论。
- mutual-liberation：“双向解放律”和记录程序标为蒸馏者操作化；权利优先次序标为规范性建议，不冒充作者固定程序。
- name-first：“正名优先律”和九步闭环标为蒸馏者工具，不归为马修斯命名的方法。
- no-standard-age：明确“无固定年龄门槛”是反对年龄一刀切的蒸馏者概括，不否认发展差异。出版社对本书的介绍提到探究精神常在八九岁前后减弱，应视为待解释趋势，不是普遍年龄阈值或因果定律。
- rights-subject：“当下权利持有者”为规范性概括；倾听权、参与权、游戏权是蒸馏者讨论清单，不是原著或法律的完整权利目录。
- m83已删除的“五六岁优于十三四岁”比较没有转挂到m84；m84的八九岁探究趋势与该比较不是同一命题。
- m84七卡均为“修改/待核”，不验收通过；本库未删除Skill。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head cc3bcb942430098c733a80f027eb80050e55b93f；相对main ahead 1257、behind 1；changed_files=422（419张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m85《道德教育的哲学》（以1981年Vol.I为理论锚点，并审计其外部材料边界）。


## 2026-12-26｜m85 柯尔伯格道德发展/德育复合来源组七卡专项审计

### 来源范围
- 本库不是单一著作蒸馏：以1981年Vol. I《The Philosophy of Moral Development: Moral Stages and the Idea of Justice》为理论锚点，同时纳入1984年Vol. II、1985年Just Community章节、1971年“From Is to Ought”、Blatt—Kohlberg 1975课堂干预、Colby—Kohlberg 1987评分手册、Snarey 1985跨文化综述，以及Gilligan、Habermas、Lickona、Rawls等独立比较/批评来源。
- 1981英文版：Harper & Row，xxxv+441页，ISBN 0060647604 / 9780060647605。中文《道德教育的哲学》，魏贤超、柯森等译，浙江教育出版社2000年版，414页，ISBN 7-5338-3250-7。
- 1971年“From Is to Ought”原收T. Mischel编《Cognitive Development and Epistemology》，pp.151–235；1981 Vol. I重印pp.101–189。原书名核对为Cognitive Development and Epistemology。
- 1985年“The Just Community Approach to Moral Education in Theory and Practice”页码为pp.27–86，纠正原卡pp.27–87。
- 原始中文蒸馏MD未在Library定位；各Skill按其实际外部来源分开核验，不能把所有来源归到1981 Vol. I。

### 七卡复核与修订
- 七张全部复读并修订：dilemma-interview、just-community、moral-critical-four、ought-from-is、plus-one-dialogue、reversibility-test、stage-diagnosis-lens。
- dilemma-interview：确认标准化访谈三个故事、六个议题；约90%的评分者间一致只适用于经过充分训练/有经验的直觉式议题评分，不可套用于简化三问。区分1968年75名男孩纵向研究、1975年50名芝加哥男孩研究、Blatt—Kohlberg 1975课堂干预，不移植样本量。
- just-community：更正1985章节页码27–86，保留Cambridge Cluster、Scarsdale等案例页码。
- moral-critical-four：Snarey 1985正文报告44项研究、26个文化区域；计入Kohlberg最初的美国研究时为45项、27个区域。该文指出纵向研究涉及七个国家/地区，其余20个文化区域仅有横断研究；删除“七项纵向研究”的错误表达。
- ought-from-is：保留“From Is to Ought”作为对自然主义谬误的挑衅性标题，明确不等于作者承认自己犯错；经验阶段描述与规范充分性判断必须分别检验。
- plus-one-dialogue：保留Blatt—Kohlberg 1975课堂干预12周、共12小时的研究描述；“加一阶段”作为教学启发式，不说成该研究已直接证明的普遍规则。
- reversibility-test、stage-diagnosis-lens：区分阶段6的哲学充分性主张与1987评分手册不独立评分阶段6的测量边界；不能推成“无人达到阶段6”。
- m85七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head 81129f037deb6d539f4190f4275046f831b522b9；相对main ahead 1331、behind 1；changed_files=428（425张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m86《道德发展心理学：道德阶段的本质与确证》（1984 Vol. II及相关方法论来源）。


## 2026-12-26｜m86 柯尔伯格《道德发展心理学：道德阶段的本质与确证》七卡专项审计

### 版本与底本
- 英文版：*The Psychology of Moral Development: The Nature and Validity of Moral Stages*（*Essays on Moral Development*, Vol. II），Harper & Row，1984年，xxxvi+729页，ISBN 0060647612 / 9780060647612。
- 中文版：《道德发展心理学：道德阶段的本质与确证》，郭本禹等译，华东师范大学出版社2004年版，711页，ISBN 7-5617-3893-5。
- 2026年Kohlberg解析稿原始MD未在Library定位；本轮按各卡标明的原著、评分手册和外部文献分别核对。

### 七卡复核与修订
- 七张全部复读并修订：conflict-restoration-five-step、judgment-action-gap、reason-structure-extraction、six-fallacy-audit、stage-not-label、three-line-reading、withdrawal-condition。
- conflict-restoration-five-step：五步冲突化解流程明确为蒸馏者教学模型，不归为Kohlberg原方法；“加一”不写成固定、已被普遍验证的跨度。
- judgment-action-gap：Rest（1986）四过程模型明确归属Rest；社会氛围、制度压力是情境因素，不是Rest四过程组件。1985 Just Community章节页码统一为27–86。
- reason-structure-extraction：“该不该—为什么—角色互换”是初步澄清工具，不是正式MJI或Standard Issue Scoring；混合理由与主导结构限制保留。
- six-fallacy-audit：六类审计清单及隐藏前提重建明确为蒸馏者工具，不归为Kohlberg自我批判；Gilligan、Turiel、Snarey、Haidt、Rest各自批评对象不同，不拼成单一反驳。
- stage-not-label：阶段结构不等于人格标签；混合理由常见，阶段5/6评分边界是测量问题，不等于无人达到阶段6。
- three-line-reading：三线并读是蒸馏者读法；评分体系不独立区分阶段6，不能改写为Kohlberg晚年自承“没有实例”。
- withdrawal-condition：可修正性审计为蒸馏者方法；Popper/Lakatos是比较资源，不等同于所有规范主张都必须满足单一经验可证伪条件。Kohlberg 1984 Vol. II pp.270–274的阶段6推测性理论地位与1987评分操作边界分开。
- m86七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head 12e49636cfa6003766969c3a9fb7ba484287193e；相对main ahead 1386、behind 1；changed_files=428（425张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m87《什么是教育》（雅斯贝尔斯1977年德文选编本；非生前编定的同名专著）。


## 2026-12-26｜m87 雅斯贝尔斯《什么是教育》七卡专项审计

### 版本与编纂性质
- 德文 *Was ist Erziehung? Ein Lesebuch*，Piper 1977年版，388页；文本选取与编排者为Hermann Horn。它是从Jaspers著作中选编的教育思想读本，不是Jaspers生前写成的同名教育学专著；Jaspers于1969年去世。
- 中文1991年邹进译本：三联书店，178页，ISBN 7-108-00401-1。中文2021年童可依译本：三联书店，194页，ISBN 9787108070753。两者为不同译本，页码和措辞不能混用；2021版所据德文版次待核。
- 原始蒸馏MD未在Library定位；已在catalog、SKILL-INDEX和README中补充Hermann Horn编选身份及两种中文译本信息。

### 七卡复核与修订
- 七张全部复读并修订：authority-yielding、bildung-soaking、maieutic-questioning、nine-step-loop、outsourcing-audit、soul-signal-watch、type-diagnosis。
- 实际章节映射：第2章教育基本类型；第3章直接/间接传达；第7章教育意义与任务；第8章教育可能性与界限；第10章真正权威；第11章教育与语言；第13—16章Bildung；第18—19章大学观念与任务。
- authority-yielding：第10章是“真正权威”的文本锚点；“权威让渡律”是蒸馏者操作化，不是Jaspers命名规则。
- bildung-soaking：将Bildung界定为广义文化形成、人格陶冶与精神教养；“浸润”是蒸馏者比喻，不把Bildung简化为单一慢速方法。
- maieutic-questioning：保留读本中的苏格拉底式教育主题；具体提问清单是蒸馏者设计，不是标准化Jaspers程序。
- nine-step-loop：明确为跨章节蒸馏者整合，不是Jaspers提出的九步模型。
- outsourcing-audit：AI/技术外包审计是当代应用延伸，不是原著概念；参照教育界限与大学任务章节。
- soul-signal-watch：“眼睛里有没有光”是蒸馏者观察隐喻，不是Jaspers术语或唯一学习指标；必须与学习产出、解释、参与和反馈等证据并用。
- type-diagnosis：第2章三种教育类型为经院式、师徒式、苏格拉底式；课堂诊断表是蒸馏者应用。
- 《岳阳楼记》公开课、师徒式课堂、研学三件套等仅为解析稿迁移示例，不作为原著案例或实证材料。
- m87七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head bb47a1f8850885d8ede9004d282f25a24dd2f838；相对main ahead 1411、behind 1；changed_files=428（425张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m88 Donald O. Hebb《The Organization of Behavior: A Neuropsychological Theory》（1949）。


## 2026-12-26｜m88 Donald O. Hebb《The Organization of Behavior》七卡专项审计

### 版本与底本
- Donald O. Hebb, *The Organization of Behavior: A Neuropsychological Theory*，New York: John Wiley & Sons，1949年，335页。
- 本组所用中文译本/翻译稿版本未确认；原始蒸馏MD未在Library定位。解析稿内部编号（2.2、3.1、4.1—4.3、6.3、7.5、8.3等）不是原著章节编号，原文引句须以1949英文版逐页核验。

### 七卡复核与修订
- 七张全部复读并修订：bridging-construction、cell-assembly-lens、dual-trace-memory、falsifiability-audit、hebbian-coactivation、perceptual-learning-window、phase-sequence-attention。
- bridging-construction：五步理论建构流程明确为蒸馏者回顾性重建，不是Hebb命名的方法；解释范围增加理论吸引力，但不能单独证明实体为真，仍须独立证据、竞争解释与可检验预测。
- cell-assembly-lens：纠正Lashley归因。Lashley未定位单一固定记忆印迹并讨论整体作用/等势性，不等于否定一切突触机制；细胞集合仍是Hebb提出的理论假设，不是1949年已直接观测的解剖实体。
- dual-trace-memory：将Hebb原文“growth process or metabolic change”保留为结构/代谢变化假设，不缩窄为已确定的突触生长机制；睡眠重放是后续比较证据，不证明双痕迹理论整体。
- falsifiability-audit：“一起放电一起连接”不是Hebb原话；Shatz约1992年的常见归属仍待精确首出处核验。1973年LTP是相关后续证据，不是对Hebb全部理论的证明。
- hebbian-coactivation：保留方向性条件——突触前A细胞反复或持续参与激发突触后B细胞；不简化为任何同时共现。间隔练习是后来的教育应用，不是Hebb 1949年提出的教学法。
- perceptual-learning-window：核实Hebb讨论先天失明/白内障术后视觉学习，引用von Senden（1932）与Riesen（1947）；该案例不建立普遍关键期，须区分任务特异敏感性与成人残余可塑性。
- phase-sequence-attention：相位序列是细胞集合的相继激活；中央易化是注意的一种原型模型，不是注意的唯一机制或完整解释。
- m88七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head c4ffab5006facd63f2a588e141349c2284ddefd0；相对main ahead 1449、behind 1；changed_files=428（425张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m89 D. W. Winnicott《The Child, the Family and the Outside World》（1964），并审计其1953、1958、1960、1971相关概念来源。


## 2026-12-26｜m89 D. W. Winnicott《The Child, the Family and the Outside World》七卡专项审计

### 版本与概念来源
- 1964年Tavistock版*The Child, the Family and the Outside World*由Winnicott面向家庭的广播讲稿/文章选编而成，不宜视为按单一论证连续写成的理论专著。
- 中文译本已识别两种：魏晨曦译《妈妈的心灵课：孩子、家庭和大千世界》，中国轻工业出版社2016年版，ISBN 9787518409129；李仑译《孩子、家庭与人世间》，世界图书出版公司2023年版，ISBN 9787519298838。两种译本不可混用页码和措辞，本组实际使用版本未确认。
- 原始蒸馏MD未在Library定位。概念必须按各自原始来源区分：独处能力—1958年“The Capacity to Be Alone”；过渡性客体/过渡现象—1953年“Transitional Objects and Transitional Phenomena”；潜在空间与游戏—1971年*Playing and Reality*；抱持环境—1960年“The Theory of the Parent-Infant Relationship”；真我/假我—1960年报告/论文，后收入1965年文集；足够好的母亲—1950年代相关论述，常引1953年表述。

### 七卡复核与修订
- 七张全部复读并修订：alone-in-presence、good-enough-care、holding-before-explanation、non-deprivation-handoff、reverse-the-rule、transitional-space、true-false-self-detect。
- alone-in-presence：主来源改为1958年论文，不再仅归入1964年文集。
- good-enough-care：保留1964年第一部家庭/母婴语境，同时区分1950年代概念来源；“足够好”不等于故意挫折或照护者必须完美。
- holding-before-explanation：主来源改为1960年亲子关系论文；将“后续婴儿观察研究已反复证实完整精神分析理论”的强断言降为部分相容证据；“抱持先于解释”为操作化概括。
- non-deprivation-handoff：第三部“孩子与外部世界”为文本参照；交接清单是蒸馏者应用，不是Winnicott命名的规则。
- reverse-the-rule：明确为蒸馏者方法，不是Winnicott临床或教育方法。
- transitional-space：区分1953年过渡性客体/过渡现象与1971年潜在空间/游戏理论。
- true-false-self-detect：来源更正为1960年报告/论文、1965年出版；禁止凭孤立行为判断某人的“假我程度”或作人格诊断。
- m89七卡均为“修改/待核”，不验收通过。

### 分支与PR状态（本次核验时）
- 教育学PR #1：Open、Draft、未合并；head e83a13aeb8ab8d94d738a103954485bfdd50616c；相对main ahead 1487、behind 1；changed_files=428（425张Skill路径+3个目录文件）；最新head workflow runs=0，无CI结果。
- 未执行merge、rebase或force update。
- 下一项：教育学m90 埃米尔·涂尔干《教育思想的演进》及《教育与社会学》等多源整合。


## 2026-12-26｜进度纠偏：教育学库当前推进至 m117

- **纠偏说明**：本文件此前的尾部记录停留在m90，已落后于实际审计进度。不得再把m90作为下一项，也不得从m90重新开始。
- **最近有效进度**：m116《课程理论：课程的基础、原理与问题》（施良方）首轮审计及主要问题修订已完成；原始蒸馏稿与实际使用版本正文仍待核；当时明确的下一项为m117。
- **当前项目**：m117《教育目标分类学》。catalog确认七张Skill：affective-internalization、alignment-audit、behavioral-objective、cognitive-ladder、level-distribution-audit、taxonomy-humility、verb-level-diagnosis。
- **本轮已执行**：七张Skill全部复读并修订；纠正1956认知领域、1964情感领域、2001修订版的作者/版本边界；把Mager行为目标格式、Biggs建构性对齐、分布统计审计及动词判层操作化明确标为后续理论或蒸馏者工具；去除将分类层级写成普遍心理发展阶段的表述；纠正“Bloom完成三领域分类”的错误归属；将原著案例与分析者应用示例分开。
- **目录同步**：catalog.json、README.md、SKILL-INDEX.md已同步修订m117书目归属；七张Skill相互引用路径均存在。
- **证据边界**：原始蒸馏MD未在资料库定位；用户实际使用的中文译本、印次和页码尚未核实。因此原文短句、解析稿节号、页码及原始案例仍不能完成V1核验。
- **m117状态**：七张均为“修改/待核”；未删除Skill；未验收通过。
- **GitHub状态**：教育学仓库 xiangwujx/cangjie-edu-skills，PR #1仍为Open/Draft/未合并；本轮确认七张m117 Skill及三个索引文件、catalog均在PR变更列表中；head为1449f90ed8e39d0c05f8263d989e6c487116b71e，changed_files=484；当前head未发现workflow runs。未执行merge、rebase或force update。
- **下一项**：m118《教育的文化》——杰罗姆·布鲁纳。m117的原始底本与中文版本证据继续保留为待核项，不得伪称已验收。



## 2026-12-26｜m118 布鲁纳《教育的文化》七卡专项审计

- **核查范围**：culture-nine-step-loop、culture-toolkit-lens、folk-pedagogy-diagnosis、knowing-by-doing、narrative-lens、possibility-audit、three-time-curriculum，共七张。
- **书目与结构**：英文原著为Jerome S. Bruner, The Culture of Education（Harvard University Press, 1996），全书九章，属于论文/主题文章集；不能把现存七张Skill拼接出的流程说成作者原著中的统一教学系统。章节与页码已依据出版社书目核对。
- **主要修订**：
  1. 九步闭环明确标为蒸馏者跨章综合模型，删除“布鲁纳原著提出九步流程”的伪归属。
  2. “文化工具箱”保留为原著核心论点；“文化立境”“谁的文化审计”标为后续操作化与批判性延伸。
  3. 庶民教学观四种模式更正为：模仿型学习者（know-how）、讲授性呈现（命题性知识）、儿童作为思考者（主体间交流）、儿童作为有知识的学习者（个人知识与文化中公认知识的关系）。第四型不得简化成“建构型”；Bruner强调四种模式应协调整合，不是固定教师人格或随意切换。
  4. “Knowing as Doing”第八章与agency、reflection、collaboration、culture四要素的来源分开：四要素见第四章p.87，不归为第八章单一模型；删除未经核实的Piaget“集体独白”引语归属。
  5. 叙事透镜区分1996年Chapter 6–7与Bruner 1986年《Actual Minds, Possible Worlds》的范式/叙事两种思维模式来源；“定论课三问”和牛顿/伽利略教学案例标为蒸馏者应用，科学史细节另待核。
  6. 可能性审计明确为蒸馏者工具，不再称为作者提出的“最高审计项”；删除将可能性作为单一教育成效指标的强断言。
  7. 三时课程保留“现在、过去与可能”这一原著主题；删除“低段重现在、中段重过去、高段重可能”的无依据年龄配比，以及把“无现在则空、无过去则浮、无可能则死”伪装成原著引语的做法。
- **证据边界**：原始蒸馏MD和用户实际使用的中文译本/印次尚未定位。原文逐字引文、解析稿内部节号、中文页码及具体案例来源仍待核验。
- **m118状态**：七张均已修改，状态为“修改/待核”；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为043fd2f94baf61569b5bb14360af6d31c58fff93；changed_files=491，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m119《追求理解的教学设计》——格兰特·威金斯、杰伊·麦克泰。



## 2026-12-26｜m119 Wiggins & McTighe《追求理解的教学设计》六卡专项审计

- **核查范围**：backward-design、big-idea-filter、essential-questions、misconception-as-path、six-facets-audit、whereto-planning，共六张。
- **版本核对**：按Grant Wiggins与Jay McTighe的《Understanding by Design》2005年扩展第二版核查。出版社/书目资料确认版本、作者和章节目录；用户实际使用的中文译本、译者与印次仍未确认。
- **主要修订**：
  1. 逆向设计三阶段改为逻辑顺序而非不可回退的僵化流程；明确设计可迭代；纠正把六侧面与GRASPS强制捆绑的错误。
  2. 区分big idea（大概念）与enduring understanding（持久理解）；四问过滤器标为蒸馏者工具，不伪称原著固定四问；迁移效果不作自动保证。
  3. 基本问题改为开放、持续、要求证据与论证的探究问题；不再把“没有标准答案”当作绝对定义，也不强制所有基本问题都由大概念机械改写。
  4. 误解资源定位至Chapter 2 pp.35–55（特别是p.54）及Chapter 10 pp.227–253；删除“误解章章次不明”表述；误解数量不再固定为三条；区分误解与一时困惑/注意力不集中。
  5. 理解六侧面校正为解释、阐释、应用、视角、共情、自知；不要求每个任务覆盖全部六项，按目标选取相关侧面与证据。
  6. WHERETO校正为Where/Why、Hook/Hold、Equip/Experience、Rethink/Reflect/Revise、Evaluate、Tailor、Organize；明确有两个E，首个E不能只写Explore；WHERETO是设计检查框架，不是固定顺序脚本。
  7. 清除指向仓库中不存在的GRASPS独立Skill的断链；GRASPS仍作为原著中的可选表现性任务框架保留。
- **来源与证据边界**：2005年扩展第二版章节目录与英文页码已核；原始蒸馏MD、用户实际使用的中文译本/印次、逐字引文和中文页码未定位。各Skill的蒸馏者流程、案例、跨领域迁移不得伪称原著方法。
- **m119状态**：六张均已修改，状态为“修改/待核”；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为5b2c39f9579c0c0f520d3bf83ad2f9df7943b27d；changed_files=497，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m120《育儿脑科学：大脑发育的秘密与科学养育法》——池谷裕二。



## 2026-12-26｜m120 池谷裕二《育儿脑科学》七卡审计与删卡

- **书目核对**：日文原著《パパは脳研究者：子どもを育てる脳科学》2017年出版；中文译本《育儿脑科学：大脑发育的秘密与科学养育法》，吴怡文译，人民邮电出版社2022年版，ISBN 9787115593887。原始蒸馏MD未在资料库定位。
- **原始范围**：七张Skill。审计后保留六张，删除一张。
- **删除项**：cangjie-m120-three-times-imprinting《三次刻模律》。其核心断言“关键行为经三次一致重复即可形成程序/习惯”没有足够证据支持，属于把单一个案或局部观察夸大为普遍规律；Skill主体围绕该固定次数法则构建，故直接删除，不保留为独立方法。
- **六张保留卡修订**：
  1. mechanism-translator：脑机制仅作为可能解释之一；行为不可一一对应脑阶段；“理解”不等于免责或放弃边界；区分作者个案与群体证据。
  2. nine-step-anxiety-loop：九步闭环明确为蒸馏者综合模型；删除固定三次习惯法、固定6—12周自然回落及月龄带宽替代专业筛查；仅供低风险日常困扰参考。
  3. predictive-engine：预测加工保留为理论视角；重复行为不能直接证明儿童正在校验预测模型。
  4. process-feedback：女儿拒绝表扬属于个案；Dweck研究是外部参照，不构成个案的独立验证；过程反馈不等于只夸努力或禁用结果信息。
  5. time-limited-patience：删除固定6—12周期限与前额叶单因解释；改为阶段性观察、复评和必要时寻求专业帮助。
  6. variance-bandwidth：删除“正态分布带宽”与“带宽内不行动”的伪诊断规则；发育里程碑仅用于监测和沟通，不能诊断或排除发育问题。
- **证据边界**：该书结合作者女儿成长观察与脑科学文献；家庭个案不能建立群体月龄常模，也不能作为临床诊断依据。中文译本部分条目页码已定位；原始蒸馏MD与完整页码映射待核。
- **m120状态**：六张修改/待核，一张删除；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为cd75340b04cc72667d1ab9ad8b7b70098b5eb71c；changed_files=504，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m121《儿童的一百种语言》——洛利斯·马拉古齐（卡洛琳·爱德华兹、莱拉·甘第尼、乔治·福尔曼主编）。



## 2026-12-26｜m121《儿童的一百种语言》七卡专项审计

- **版本核对**：The Hundred Languages of Children: The Reggio Emilia Experience in Transformation，第三版，Praeger，2012；编者为Carolyn Edwards、Lella Gandini、George Forman。该书是多人编选的论文、访谈与案例集，不是Malaguzzi个人专著。
- **分章作者核对**：
  - 开篇诗“No Way. The Hundred Is There”：Loris Malaguzzi，p.2。
  - Chapter 2：Lella Gandini访谈Malaguzzi；Chapter 3：David Hawkins。
  - Chapter 9：Carolyn Edwards；Chapter 10：Lella Gandini。
  - Chapter 12：Gunilla Dahlberg；Chapter 13：Carlina Rinaldi；Chapter 14：George Forman与Brenda Fyfe；Chapter 15：Brenda Fyfe。
  - Chapter 18：Lella Gandini；Chapter 19：George Forman。
- **七卡修订**：
  1. child-image-first：区分Malaguzzi的儿童形象观点、Gandini访谈和Hawkins章节；儿童形象是教育伦理与实践立场，不是对每个儿童能力的无条件断言。
  2. documentation-trace：按Dahlberg、Rinaldi、Forman/Fyfe、Fyfe分章归属修正；记录—再呈现—回访—修正标为综合流程；补入记录选择权力、隐私与评估边界。
  3. emergent-project：按Edwards与Forman/Fyfe归属修正；方案活动不是“无计划教学”，而是持续设计、观察、协商与修订。
  4. following-leadership：教师伙伴/指导者、观察和倾听的来源分章标注；“追随式领导”明确为蒸馏者跨领域类比，不是原著领导理论。
  5. hundred-languages-lens：开篇诗归属Malaguzzi；“一百”明确为隐喻；“不偷”伦理框架、清点流程和“八种形式”归类标为蒸馏者解释；删除“遗嘱”说法。
  6. listening-four-moves：倾听理论归属Rinaldi，教学档案记录归属Dahlberg；四工序、五步闭环、十分钟观察和三问标为蒸馏者工具；避免把每个动作任意解释成“语言”。
  7. third-teacher-space：空间章节归属Gandini，数字媒介章节归属Forman；“第三位教师”明确为隐喻，环境不能自动教学或取代教师。
- **证据边界**：第三版英文目录、分章作者与页码已核；原始蒸馏MD、实际使用的中文译本/印次、内部节号与逐字引文未定位。
- **m121状态**：七张全部修改/待核；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为ee000768e2f7928a234a350415d7ee520ef79b87；changed_files=511，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m122《童年与社会》——埃里克·埃里克森。



## 2026-12-26｜m122 Erik H. Erikson《童年与社会》七卡专项审计

- **版本核对**：英文原著为Erik H. Erikson, Childhood and Society, 2nd edition, revised and enlarged, W. W. Norton, 1963，445页。2018年中文译本由高丹妮、李妮翻译，世界图书出版公司出版，ISBN 9787519239923。1992年罗一静等编译、学林出版社版为290页选译/编译本，不可与2018年译本混用。1968年Identity: Youth and Crisis为另一部独立著作。
- **七卡范围**：configuration-comparison、crisis-reframe、eight-stage-map、history-relativity、identity-seam、read-situation-four-questions、zone-mode-form。
- **主要修订**：
  1. 统一书目版本信息，明确1992年选译/编译本与2018年译本的差异，并区分1968年独立著作。
  2. crisis-reframe：把“危机”界定为发展张力，不强制解释成清醒的A/B选择；发展性张力与临床问题可以并存。
  3. identity-seam：身份认同改为持续整合过程；“接缝/妥协”明确为蒸馏者解释隐喻，不是Erikson正式定义或一次性事件。
  4. eight-stage-map：阶段框架不作年龄常模；晚年反复讲述不能单独证明生命整合，需考虑记忆、健康、孤独与表达意愿。
  5. read-situation-four-questions：四问明确为蒸馏者工具、非原著程序和非穷尽分类；不强迫个案归类；身体节律问题按相关性使用。
  6. configuration-comparison：修正苏族/尤洛克案例的群体本质化表达；比较时暂缓简单排序，但不以此回避权利、伤害与规范评价。
  7. zone-mode-form：区域、器官模式、社会心理形式属于精神分析理论结构，不是现代神经科学确证的单向因果链；删除“每半日只推进一种模式”的任意课程规则。
  8. history-relativity：确认Sam与Marine为两份不同病例史，不能写成同一症状的跨情境对照实验。
- **证据边界**：1963年英文第二版目录、馆藏书目、2018年中文译本书目信息和相关章节页码已核；原始蒸馏底本LY.md未在资料库定位，内部节号与逐字引文待补证。
- **m122状态**：七张全部修改/待核；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为44ba846007f0746d087e5ea2a72d38a6d586f960；changed_files=511，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m123《内在动机：自主掌控人生的力量》——爱德华·L.德西、理查德·弗拉斯特。



## 2026-12-26｜m123 Deci/Flaste《Why We Do What We Do》七卡专项审计

- **版本核对**：Edward L. Deci with Richard Flaste, Why We Do What We Do: The Dynamics of Personal Autonomy（Putnam, 1995）；1996年Penguin平装版使用副标题Understanding Self-Motivation。中文译本《内在动机：自主掌控人生的力量》，王正林译，机械工业出版社2020年版，ISBN 9787111660231。
- **理论来源分层**：三种基本心理需要属于Deci与Richard M. Ryan共同发展的自我决定理论；目标内容分类主要来自Kasser与Ryan 1993/1996研究；奖励元分析来自Deci、Koestner、Ryan 1999年研究。不可把这些外部研究都归为Deci/Flaste这本通俗著作的独立原创。
- **七卡修订**：
  1. aspiration-compass：目标内容分类明确归于Kasser与Ryan；区分三类内在目标、三类外在目标，并说明1996年扩展研究另列身体健康这一第七类；群体相关不能写成个体因果。
  2. autonomy-support-five：五项操作明确为蒸馏者清单，不是原著编号的五原则；参与式评估不等于取消外部标准和反馈。
  3. controlling-informational-reframe：控制性与信息性意义不是所有刺激必然二分；同一奖励可能兼有两种功能，须看任务、情境与接收者体验。
  4. internalization-ladder：补入外在调节；区分内摄、认同、整合；整合调节仍是外在动机，不等于内在动机。
  5. motivation-nine-step：九步闭环明确为蒸馏者综合流程；“动机修复比破坏慢十倍”只可视为修辞提醒，不能当作量化规律。
  6. soma-reward-test：Soma拼图经典研究按1971年发表版本标注；1999年128项研究元分析限定于特定预期有形奖励和任务条件；“索玛测试”是启发式问题，不是标准化测验。
  7. three-needs-audit：三需要理论归于Deci与Ryan；温度计为蒸馏者观察工具，不是临床量表；删除“动机问题十有八九是营养问题”的无依据比例断言。
- **证据边界**：1995/1996英文版本、2020年中文译本书目信息及相关外部研究已核；原始蒸馏MD未在资料库定位，内部节号与逐字引文待核。
- **m123状态**：七张全部修改/待核；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为60c2141584781260abd1bd1fe97d5c134d85d037；changed_files=518，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m124《论教育之宗旨》——王国维。



## 2026-12-26｜m124 王国维《论教育之宗旨》七卡专项审计

- **原刊核对**：原文刊于《教育世界》第56号（1903）。清华大学档案转录标注1903年6月下，部分二手来源标注1903年8月；当前以期号为稳定锚点，不把刊月差异写成确定事实。
- **原文结构核对**：原文为开篇定义“完全之人物”；编号“一、知育”；编号“二、道德”；其后为未编号的美育段落；结尾讨论知、情、意与身体训练。原文并无编号“三、美育”。
- **来源谱系**：徐俊（2023）《“德智体美劳”五育并举正源》提出王国维框架与牧濑五一郎、立花铣三郎等日本教育学文本存在来源关系。该说法作为二手研究假说保留，仍须核对原始日文文献；不能把全套框架直接归为康德三大批判。
- **七卡修订**：
  1. aesthetic-dual-role-guard：保留美育独立价值与辅助德育/智育的双重定位；艺术技能教学并非当然排除审美教育。
  2. complete-person-audit：确认“完全之人物”及“能力无不发达且调和”原文依据；四栏盘点为蒸馏者工具，不是原文测量模型。
  3. development-harmony-balance：纵向/横向平衡模型为蒸馏者操作化；原文没有年龄常模、测量指标或发展权重。
  4. five-step-purpose-design：五步流程为蒸馏者推演，不是王国维原文方法或实证课程方案。
  5. framework-transplant-audit：将日本来源关系降为待原始日文文本验证的二手假说；区分来源构件、王国维文本组织和理论有效性。
  6. know-feel-will-diagnosis：知、情、意及真、善、美对应关系可在原文定位；这是哲学组织方式，不是现代心理测量结构。
  7. mindful-guard：结尾“不可不留意”可定位；每日十分钟、个人实践清单为蒸馏者工具，不能替代制度保障。
- **历史表述纠正**：删除“1906年尚无教育心理学/测评”等错误断言。改为说明1903年短文自身没有提供测量工具、年龄常模、经验验证或制度方案；不据此推断当时相关学科不存在。
- **证据边界**：清华大学档案原文可核；原始蒸馏Y.md未在资料库定位，内部节号待补证。
- **m124状态**：七张全部修改/待核；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为9e008dc7e2f74f5599d5022946c2c2f358f79ecc；changed_files=518，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m125《蒙台梭利教学法》——玛丽亚·蒙台梭利。



## 2026-12-26｜m125 Maria Montessori《The Montessori Method》七卡专项审计

- **版本核对**：本轮核对的是Maria Montessori, The Montessori Method: Scientific Pedagogy as Applied to Child Education in “The Children’s Houses,” with Additions and Revisions by the Author，Anne E. George英译，Henry W. Holmes导言，Frederick A. Stokes，1912年纽约版。该版译自1909年意大利文原著，1912年序言说明美国版含作者增补的两章。原始蒸馏稿所用中文译本/印次未确认。
- **原文证据**：1912年版共22章；纠错交由教具的讨论在Chapter XII，十个圆柱体插座实例见pp.169–172；环境与教室陈设见Chapter IV p.80；纪律与教师指导见Chapter V–VI、XXI–XXII；读写教学见Chapter XVI–XVII。
- **五卡保留与修订**：
  1. control-of-error：删除粉红塔作为1912年原著案例的错误归属，改用原文十个圆柱体插座；明确材料只对其设计覆盖的维度提供反馈，不能取代教师。
  2. observation-first-loop：八步闭环明确为蒸馏者综合模型；观察与当事人陈述需相互校验，环境不是唯一因果变量。
  3. prepared-environment：“有准备的环境”标为后世概括标签；“第三位教师”属于Reggio语境，不是Montessori原著术语；五项检查表为蒸馏者工具。
  4. sensory-foundation-first：纠正读写顺序的过度简化。原著先将读写联系并同时引入，也承认个体差异；后文又指出书写通常先于独立阅读。不得写成刚性统一顺序。
  5. teacher-withdrawal：将教师退隐改为减少不必要干预；恢复教师示范、观察、指导和必要介入的主动角色。
- **删除两张**：
  - environment-mismatch-diagnosis：核心“正常化”框架及所谓第8章并不属于1912年版；原书第8章实际为儿童饮食相关内容，且原文没有该卡声称的正式“正常化”章节。该卡的核心来源错配严重，删除。
  - sensitive-period-timing：1912年版全文和目录不支持该卡声称的敏感期系统；该概念需另据Montessori后期著作蒸馏，不能挂在本书名下，删除。
- **索引与引用核验**：catalog.json、README.md、SKILL-INDEX.md已从7张更新为5张；保留卡之间的断链已清理。
- **m125状态**：5张修改/待核，2张删除；原始蒸馏@.md未在资料库定位；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为badab5cadd6daa9064a92fe5a99a17ccaaf606a5；changed_files=525，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m126《培养人性》——玛莎·努斯鲍姆。



## 2026-12-26｜m126 Martha C. Nussbaum《Cultivating Humanity》七卡专项审计

- **版本核对**：英文原著Cultivating Humanity: A Classical Defense of Reform in Liberal Education，Harvard University Press，1997年，328页，ISBN 9780674179493。中文译本《培养人性：从古典学角度为通识教育改革辩护》，李艳译，上海三联书店，2013年，ISBN 9787542641397。
- **原著结构核对**：导论pp.1–14；Chapter I “Socratic Self-Examination” pp.15–49；Chapter II “Citizens of the World” pp.50–84；Chapter III “The Narrative Imagination” pp.85–112；Chapter IV–VIII为具体课程/校园案例；结语pp.293–304。
- **七卡修订**：
  1. argument-audit：三联论证引擎、F3/F5编号和四轴反方清单明确为蒸馏者框架；文学阅读到持续公民行为的因果桥梁列为待证环节；删除无可核验来源的“德索萨”具名反方。
  2. canonical-internal-critique：修正历史人物混淆：第欧根尼的“世界公民”主张、希耶罗克勒斯同心圆、芝诺的斯多亚创始人身份、爱比克泰德的奴隶经历分别处理；芝诺并非奴隶出身。
  3. capability-first-design：区分本书三项教育能力与Nussbaum后期Capability Approach及十项核心人类能力清单；课程目标倒推和表现性验收属于蒸馏者应用。
  4. concentric-circles：区分犬儒派第欧根尼与斯多亚派希耶罗克勒斯；“画圆—选环—拉近一环”明确为蒸馏者练习，不冒充Nussbaum原著程序。
  5. narrative-imagination：保留Chapter III的叙事想象力框架，明确阅读练习和跨领域迁移为蒸馏者工具；不把文学阅读与公民行为写成已证实的单向因果。
  6. socratic-self-examination：明确原著Chapter I与VIII的来源；个人省察清单、会议流程和团队质询为蒸馏者应用。
  7. three-capabilities-audit：第三项统一为“世界公民意识”；年度/季度自审、打分和补强计划明确为蒸馏者设计，原著未规定该节律。
- **关键理论边界**：本书三项教育能力是批判性自我省察、世界公民意识、叙事想象力；不可与后期能力取向理论混为一谈。
- **证据边界**：1997年英文原著目录与2013年中文译本书目信息已核；原始蒸馏Y.md未在资料库定位，内部节号待补证。
- **m126状态**：七张全部修改/待核；未删除Skill；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为348c30d5e8d549a1acd469351411e350f0be4376；changed_files=532，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m127《把整个心灵献给孩子》——瓦西里·苏霍姆林斯基。



## 2026-12-26｜m127 Vasyl Sukhomlynsky《Serdtse otdaiu detiam》七卡专项审计

- **版本核对**：俄文初版1969年；2012年基辅版由Olga Sukhomlynska整理，依据作者1966年手稿；Alan Cockerill 2016年英译本*My Heart I Give to Children*据2012年版翻译。中文版本包括2022年漓江出版社靳芳、杜林杰译本（ISBN 9787540791780）及2023年人民教育出版社版（ISBN 9787107372810）；本组实际使用的中文译本/印次未确认。2016英译本页码不能直接套用到中文版本。
- **原著性质**：作者明确说明本书记录的是与特定儿童群体进行的五年教育实践，不是普遍适用的教学手册；31名六岁儿童及家庭走访见Part One pp.15–30。
- **七卡修订**：
  1. connect-before-correct：删除本书中未找到的“玫瑰送病中奶奶”故事及错误拼接的季娜家庭史；改用Sashko、Vanya悲伤案例，突出保护隐私、不强迫披露、同伴支持。“先理解再介入”明确为蒸馏者流程。
  2. five-education-lens：将“德智体美劳”标为中文框架映射，不冒充作者明确五分法；删除“每项活动必须五育俱全”的要求，改为项目层面检查发展是否失衡。
  3. joy-calibration：把“快乐是教育有效的第一信号”降为兴趣和成功体验是重要支持条件；“兴致高点收尾”及次日复测标为蒸馏者工具。
  4. living-knowledge：确认“A thousand problems from the maths book of life”为原著章节；删除季娜为奶奶菜园算播种量的未核实案例；将“知识在被需要时才学习”限定为设计启发，不写成普遍规律。
  5. self-esteem-guard：删除“自尊如玫瑰露珠”误引，改用原著“劳动的欢乐、学习成功的欢乐、自我价值和自豪感”论述；以Alyosha、Misha和Petrik案例说明羞辱性评分与成功体验。
  6. study-the-child：确认31名儿童及家庭走访；删除本书未支持的“观察2700名学生”说法；“一人一档”明确为蒸馏者记录建议；纠正将Sashko经历混入季娜个案的错误。
  7. word-source-journey：保留“词语源头旅行”和“ЛУГ”草地练习；删除“苏霍姆林斯基不从拼音起步”的绝对说法，明确原著不排斥独立语音分析；纠正季娜“奶奶菜园第一篇文章”案例。
- **m127状态**：七张全部修改/待核；无删除；原始蒸馏稿及实际中文底本未定位；不验收通过。
- **GitHub状态**：教育学仓库PR #1仍为Open/Draft/未合并；head为3568d47d10292ead0defde26c53b685f2201e118；changed_files=539，列表与PR元数据一致；当前head无workflow runs。未执行merge、rebase或force update。
- **下一项**：m128《孩子是个哲学家》——皮耶罗·费鲁奇。



## 2026-12-27｜m104结项确认与m106《认知天性》审计

- **前项结项依据**：用户确认m104《国际学习科学手册》已结项，共11项Skill；全部通过内部逻辑验收，均保留来源受限状态。重点拆分DBR、DBIR、参与式设计、协作调节、群体意识工具及移动协作学习；三个本库综合框架明确不冒充原著作者方法。本条为用户确认，不声称本轮重新复核m104的11张文件。
- **编号接续**：教育学库目录中m105不存在；m106为《认知天性：让学习轻而易举的心理学规律》，下一有效条目为m107 Ernst von Glasersfeld, Radical Constructivism: A Way of Knowing and Learning（1995）。
- **m106书目核验**：Peter C. Brown、Henry L. Roediger III、Mark A. McDaniel, Make It Stick: The Science of Successful Learning，Harvard University Press，2014；英文原著8章。中文译本《认知天性：让学习轻而易举的心理学规律》，邓峰译，中信出版集团2018，ISBN 9787508694672。出版社目录确认：第2章检索、第3章混合练习、第4章合意困难、第5章知识错觉。中文译本书目信息由高校馆藏记录核对。
- **m106七项Skill**：desirable-difficulties、elaboration-generation、fluency-calibration、interleaving-variation、retrieval-practice、science-learning-loop、spacing-schedule。
- **主要修订**：
  1. 将source_chapter从解析稿内部编号改为英文原著真实章节与页码范围；同时保留解析稿内部定位，并明确两者不能混同。
  2. 合意困难：将概念归属修正为Elizabeth Ligon Bjork与Robert A. Bjork的研究传统；把“谁来监督监督者”等循环质疑标为蒸馏者评注；删除统一成功率阈值。
  3. 细化与生成：放宽“零基础不可用”的绝对边界；区分低门槛生成与复杂自由生成；比喻改为可选工具；反馈时机不作绝对规定。
  4. 流畅性校准：限制“元认知系统性不可靠”的过度概括；将39%/28%研究限定为测试效应证据，不冒充直接证明流畅性错觉；把1—5分自评量表标为蒸馏者可选工具。
  5. 穿插与多样化：核对Hall、Domingues与Cavazos（1994）棒球击球研究：30名大学球员，随机、分块、对照三组各10人，额外训练6周、12次、每次45球；56.7%、24.8%、6.2%为相对前测提升幅度，结论限定于该技能和迁移测验。删除每相邻两题必须不同、固定三种变式、一周固定延迟等伪阈值；数学刷题案例标为设计假设。
  6. 检索练习：纠正“延迟反馈”一刀切表述；改为完成提取后核对，反馈具体时机依据任务、错误风险和目标调整；不把低风险测验效果无条件外推到高风险淘汰考试。
  7. 科学学习九步闭环：明确是蒸馏者综合框架，不是作者提出的固定九步模型；删除职场培训“浪费率腰斩”等无依据结果表达；全真模考仅用于考试目标。
  8. 间隔排程：明确1天/3天/1周/1月只是可调整示例；删除“Anki普及使作者手工排程过时”等无来源时代批评；不把“快要遗忘时”当作固定最优时点。
- **内部逻辑验收**：七张Skill均保留R/I/A1/A2/E/B结构；related_skills均指向目录中真实存在的Skill；七项均已修改并回读。未发现需要删除的Skill。判定：内部逻辑通过；来源仍受限。
- **来源限制**：已核对英文原著出版社书目与目录、可访问的原著章节摘录、Hall等人的原始论文摘要，以及2018年中文译本馆藏书目。资料库检索未定位本书原始蒸馏MD；未取得可逐页校勘的完整中文译本和完整英文原著文本。因此，解析稿内部节号、逐字引文和中文页码不记为通过；七项均保留来源受限状态。
- **教育学仓库写入**：xiangwujx/cangjie-edu-skills，分支audit-remediation/conflict-0003-2026-12-25。本轮七张Skill已写入并复核；最后一笔提交7353fc8dccd34bbf3f1c8021ee909814be9675ef（2026-12-27）。
- **PR状态**：教育学PR #1仍Open/Draft/未合并；当前changed file list为539项，其中m106七张Skill均在列表中。最后提交对应workflow runs=0、combined status entries=0，无CI结果。未执行merge、rebase或force update。
- **m106结论**：7项Skill内部逻辑通过；来源受限；不标记原著逐页核验通过。
- **下一项**：m107 Ernst von Glasersfeld, Radical Constructivism: A Way of Knowing and Learning（Falmer Press, 1995；Routledge重印2013）。先核对原著版本与10章结构，再逐卡审计7项Skill。


## 2026-12-27｜m107 von Glasersfeld《Radical Constructivism》七项Skill审计

- **原著版本**：Ernst von Glasersfeld, Radical Constructivism: A Way of Knowing and Learning，Falmer Press 1995，ISBN 0-7507-0387-3；Routledge 2013重印/电子版ISBN 9780203454220。已核出版社目录、ERIC书目记录、2013预览本版权页与完整目录。原著共10章，页码分布：Ch1 pp.1–23；Ch2 pp.24–52；Ch3 pp.53–75；Ch4 pp.76–88；Ch5 pp.89–112；Ch6 pp.113–128；Ch7 pp.129–145；Ch8 pp.146–159；Ch9 pp.160–175；Ch10 pp.176–192。
- **作者自述的重要边界**：序言明确说明Ch1为作者思想经历；Ch2为哲学史回顾；Ch3–5阐释其对Piaget的阅读与概念分析；Ch6–8介绍自我/他者、语言和控制论模型；Ch9为单位、复数和数的假设模型；Ch10是作者的教育观，许多教学建议来自其他研究者，并非作者原创。该说明已用于修正Skill归属。
- **七项Skill**：construct-audit、construct-five-steps、error-archaeology、meaning-not-transferred、productive-disequilibrium、second-order-observation、viability-over-truth。
- **主要修订**：
  1. 七张卡的source_chapter统一改为原著真实章节标题与页码，并将解析稿“第二节/第三节框架/第四节五步/第七节模型”等与原著章节分开。
  2. construct-audit：明确两问审计和跨场景审计表是蒸馏者工具；把对话许可、社会文化工具等标为蒸馏者操作规范或外部比较；移除固定数量作为理论阈值。
  3. construct-five-steps：明确察、询、设、促、验五步为蒸馏者依据第10章整理，不是作者原著方法；纠正“教师只给问题、不提供答案”的绝对化；保留必要讲解、示范、提示与纠错；将作者与Steffe的数概念研究及两年以上教学实践，限定为研究项目/作者序言报告，不冒充随机对照试验或普遍优越性证明。
  4. error-archaeology：明确“错误考古/化石”为蒸馏者隐喻；将错误解释为既有图式的可能线索，同时保留疏忽、信息不足、歧义等替代解释；修复英文混入和诊断阈值。
  5. meaning-not-transferred：将“语言不搬运意义”限定为反对包裹式传输模型，不等于沟通不可能；合同、操作手册改为使用明确定义、版本控制、测试与签收核验，不再误写成“精确形式传递可以不经解释”。
  6. productive-disequilibrium：明确生产性失衡教学流程是蒸馏者综合，不是作者固定程序；避免要求旧图式必然失败；补入适当支架、讲解和纠错；不把“新数学”改革史当作该流程成败的因果证据。
  7. second-order-observation：将二阶控制论/观察观察者归于Heinz von Foerster等控制论传统，不归为von Glasersfeld原创模型；把“他者如何带来新信息”标为蒸馏者外部质疑，不冒充作者承认的漏洞。
  8. viability-over-truth：把生存力与“有用即真”区分；将钥匙—锁比喻锚定到第1章约p.14；补入康德认识边界检查，区分认识限制与本体论否定；补入蒯因式“诊断不等于裁决”及图式选择标准，避免滑向相对主义。
- **内部逻辑验收**：七张均保留R/I/A1/A2/E/B结构；related_skills均指向目录中存在的Skill；source_chapter均含真实原著章目/页码；七张回读通过。判定：内部逻辑通过；来源受限；未删除Skill。
- **来源限制**：已取得出版社2013预览本版权页、目录、序言和第1章部分正文；原始蒸馏MD未在Library定位，完整原著其余章节未取得可逐页核对的全文，中文译本/实际底本未确认。第1章约p.14–15的引文页码仍待完整底本逐页复核；其余Skill的章节范围已由目录核实，但不能记作逐页全文核验通过。
- **方法论Skill调用**：调用教育学库的结构化审计规范；调用哲学库《纯粹理性批判》“现象/物自身界限”与蒯因《论何物存在》“图式相对化”“标准只诊断不裁决”方法，检查认识论边界、图式选择和证据/裁决分层。
- **教育学仓库写入**：分支audit-remediation/conflict-0003-2026-12-25；本轮七张Skill均已写回。最后提交fae48d76a62f997bd7dfdfa8938907f8c29afc9e。
- **PR状态**：PR #1仍Open/Draft/未合并；changed file listing 539项，含m106七张和m107七张Skill；PR正文的旧计数428与当前文件列表539不一致，保留为合并前待核事项。最后提交workflow runs=0、combined status=0；无CI结果。未合并、未rebase、未强推。
- **m107结论**：7项Skill内部逻辑通过；来源受限；不标记原著逐页核验通过。
- **下一项**：m108《礼记·学记》一篇。作者与成篇年代不可确指；传统归属乐正克有争议。先核对《礼记》原文与早期注疏，再审计7项Skill。


## 2026-12-27｜m108《礼记·学记》与m109《教育心理学：认知观点》审计

### m108《礼记·学记》
- **底本与作者问题**：以清嘉庆二十年（1815）阮元校刻《十三经注疏》本《礼记注疏》卷三十六、《学记》第十八篇为工作底本；线上录文据1887年石印本。核对经文、郑玄注、孔颖达疏。作者不可确指，旧题乐正克有争议；成篇时间大致战国中期至西汉初期（学术估计）。
- **七项Skill**：five-step-reading-audit、four-faults-remedy、question-bell-rhythm、shanyu-three-rules、teaching-learning-growth、yushi-sunmo、zangxiuxiyou-rhythm。
- **主要修订**：
  1. 七张source_chapter改为《学记》实际段落锚点，不再把现代解析稿“第5节/第7节”等编号当作原著章节。
  2. 将“五步读经程序”明确为现代解析者工具，不是经文或郑孔注疏的固定程序；具名现代诠释观点须回到各自原著核验。
  3. 四失依据郑注、孔疏厘清多、寡、易、止的解释，避免人格标签化。
  4. 教学相长区分经文相长表述与孔疏“但此礼本明教之长学”；不直接套成现代师生平等互学。
  5. 豫时孙摩补入郑玄年龄解释、孔颖达对“孙”“摩”的制度性解释；明确摩不等同现代平等协作学习，四兴六废不是严格一一对应表。
  6. 善问与撞钟保留“善待问者”原文；善喻保留郑注与孔疏对“抑”的解释层次。
  7. 藏修息游按郑孔注疏解释四态；将现代时间分配表标为应用，不当作原文固定排程。
  8. 将固定三题、一分钟、一周等操作数值标为蒸馏者可选模板，不冒充经文要求。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，related_skills全部有效，内部逻辑通过；七项保留。经文与郑孔注疏可核，现代解析稿原始文件未在Library定位。
- **来源限制**：工作底本可用且本轮核对了相关经文与注疏；作者与年代仍存学术不确定性；尚未取得现代解析稿原始MD，故其中具名现代诠释、模型编号和制度史判断仍待核。

### m109《教育心理学：认知观点》
- **原著版本纠正**：以David P. Ausubel单著《Educational Psychology: A Cognitive View》1968年初版为源（Holt, Rinehart and Winston，685页，ISBN 0030696402 / 9780030696404）。1978年Ausubel、Novak、Hanesian合著第二版是后续修订版本，不得与1968年初版混用。中文译本《教育心理学：认知观点》有1994年版线索，但实际译本底本、译者和版权页未确认。
- **原著结构**：17章。Ch1 pp.1–36；Ch2 pp.37–82；Ch3 pp.83–126；Ch4 pp.127–174；Ch5 pp.175–224；Ch8 pp.273–319；Ch9 pp.320–362；Ch14 pp.457–504等。七张source_chapter均改为1968年真实章节标题、页码与原文锚点。
- **七项Skill**：advance-organizer、anchor-diagnosis、assimilation-typing、differentiation-integration、five-step-lesson-loop、forgetting-rediagnosis、meaning-form-matrix。
- **主要修订**：
  1. 修正全部七张Skill的source_book：以1968年Ausubel单著初版为准，1978年第二版只作为版本对照，不再冒充源本。
  2. 先行组织者：区分1960/1961组织者研究与1963年Ausubel—Youssef平行学习/可辨别性研究，纠正把1963研究写成第二项组织者处理实验的混淆；删除未经原始论文核实的样本量和统一效应量。
  3. 认知结构诊断：确认可利用性、稳定性/清晰度、可辨别性是原著第4章提出的三个变量；三栏诊断表和评分规则是蒸馏者操作化。最重要单一因素格言定位到1968年初版献辞页。
  4. 同化类型：限定在有意义言语接受学习，区分下位（派生/相关）、上位、并列组合；将“路径错配是第一成因”降为待验证的教学风险。
  5. 渐进分化与综合贯通：不再把渐进分化机械化为固定“先总后分”，明确上位学习等非演绎路径。
  6. 五步备课闭环：明确为蒸馏者综合模型；原著第1章区分学习理论与教学理论，教学原则不是学习原理的简单直接应用；删除“未经五栏不得进入课堂”的准入式要求。
  7. 遗忘再诊断：将模糊性同化/类属化限定为有意义学习中的一种机制；区分初始意义含混、锚定不足/不稳定、可辨别性不足、干扰等来源；纠正把艾宾浩斯遗忘曲线直接等同痕迹衰退的错误。
  8. 形式与性质矩阵：确认接受/发现与有意义/机械是两个不同维度；矩阵用于澄清概念混淆，不宣称终结所有课程争论。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整；related_skills均有效；source_chapter与1968年真实章节映射一致；内部逻辑通过，七项保留。
- **来源限制**：1968年原著书目、目录与可访问扫描件中的相关章节已交叉核验；扫描文本来源为第三方镜像，非出版社完整电子版；中文译本实际底本与版权页、原始解析MD未取得。因此七项V1均标为部分核验，不宣称完成中文译本逐页校勘或原始解析稿逐项核验。
- **教育学仓库提交**：最后提交f37d73f45c6058ba033b693468ce09a9189e139c。
- **PR状态**：PR #1 Open/Draft/未合并；changed file listing 539项，含m108七张与m109七张Skill；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **m109结论**：七项内部逻辑通过；1968年初版章节映射完成；来源部分核验。

### 下一项
- **m110**：Grant Wiggins与Jay McTighe, Understanding by Design（1998初版）。先核对1998初版与后续第二版/扩展版差异，再逐项审计7项Skill。


## 2026-12-27｜目录编号纠正：m110实际为Future Wise

- 前一条交接记录将m110误写为Grant Wiggins/Jay McTighe《Understanding by Design》，这是编号读取错误，现以教育学仓库catalog.json为准更正。
- **实际m110**：David N. Perkins, Future Wise: Educating Our Children for a Changing World（Jossey-Bass, 2014, ISBN 9781118844083）；中文译本《为未知而教，为未来而学》，杨彦捷译，浙江人民出版社2015，ISBN 9787213068041。
- m110七项Skill：driver-culture-handover、future-wise-lens、future-wise-nine-steps、hidden-games-reveal、lifeworthy-audit、understanding-performance、whole-game-design。
- 《Understanding by Design》不属于当前目录的m110，本轮不以其为审计对象。后续编号严格以catalog.json为准。


## 2026-12-27｜m110《Future Wise》七项Skill审计

- **核验源本**：David N. Perkins, Future Wise: Educating Our Children for a Changing World（Jossey-Bass, 2014 first edition, ISBN 9781118844083）。可访问Wiley官方第1章节选及目录；未取得全书完整出版社文本。中文译本《为未知而教，为未来而学》（2015）底本与版权页未独立核验。
- **目录结构**：10章，依次涉及Lifeworthy Learning、Learning Agendas、Big Understandings、Big Questions、Lifeready Learning、The Seven Seas of Knowledge、Ways of Knowing、Buckets of Knowledge、Big Know-How、Knowledge on the Way to Wisdom。source_chapter已改为实际书章与页码锚点，不再把现代解析稿内部“4.2/9.1”等编号当成原著章次。
- **七项Skill**：driver-culture-handover、future-wise-lens、future-wise-nine-steps、hidden-games-reveal、lifeworthy-audit、understanding-performance、whole-game-design。
- **来源归属纠正**：
  1. future-wise-lens、lifeworthy-audit：直接围绕Future Wise 2014；确认“expert amateur”概念和第一章四个育人方向curiosity、enlightenment、empowerment、responsibility。二次方程式例子是原书“Try This”读者/课堂提问练习，不是听证会或校友统计。
  2. future-wise-nine-steps：九步闭环是蒸馏者多源综合，不是Perkins原著固定九步；来源包含Future Wise 2014、Making Learning Whole 2009、UbD 1998、Teaching for Understanding 1998。
  3. driver-culture-handover：驾驶员/乘客文化二分是蒸馏者操作化隐喻，不作为Perkins原著术语；参照Future Wise第9章Big Know-How与Making Learning Whole第7原则Learn the Game of Learning。
  4. hidden-games-reveal：主要来源是Making Learning Whole（2009）第5章“Uncover the Hidden Game”，不是Future Wise 2014；策略/因果/探究/权力四类是蒸馏者分类。
  5. whole-game-design：主要来源是Making Learning Whole（2009）第1章“Play the Whole Game”，不是Future Wise 2014；真实目标/可见过程/可改进结果三项是蒸馏者操作化。
  6. understanding-performance：组合Blythe（1998）Teaching for Understanding四要素与Wiggins/McTighe（1998）UbD六侧面；不是Future Wise或Perkins个人原创框架。
- **其他关键修订**：
  - Future Wise第一章的四个方向改按原著英文词汇核对，中文表述标明是转译。
  - 生活价值审计不用于否定基础读写、基本数理能力和必要数学思维；审查重点是专门内容的教学深度、时间配置和真实载体，不是简单删课。
  - 先行全局任务允许初级版与脚手架；不把“全局游戏”理解为一开始就交付完整复杂任务。
  - 九步流程允许缩小任务、分阶段试点；资源有限不等于必须放弃框架。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正常，related_skills全部有效；内部逻辑全部通过，七项保留。
- **来源限制**：Future Wise官方完整原著未取得，现有证据为官方第1章节选、目录及二手章节引述；Making Learning Whole、UbD与Teaching for Understanding亦以书目、目录和框架资料交叉核对，未完成各书逐页全文校勘；原始解析MD未在Library定位。七项均保留部分核验/来源受限，不宣称原著全文验收。
- **教育学仓库提交**：最后提交f8b9d69fead84393930c67c4fa89bf69204c6761。
- **PR状态**：PR #1仍Open/Draft/未合并；workflow runs=0、combined status=0。未merge、未rebase、未force update。

### 下一项
- **m111**：David Bessis, Mathematica: Une aventure au cœur de nous-mêmes（Éditions du Seuil, 2022，法文原著，ISBN 9782021493979）。英文版Mathematica: A Secret World of Intuition and Curiosity（Yale University Press, 2024）与中文译本均作辅助，不替代法文原著。7项Skill：child-pose、fear-diagnosis、mental-image-anchor、motor-skill-practice、official-secret-lens、system3-loop、writing-as-thinking。


## 2026-12-27｜m110《Future Wise》七项Skill审计

- **核验源本**：David N. Perkins, Future Wise: Educating Our Children for a Changing World（Jossey-Bass, 2014 first edition, ISBN 9781118844083）。可访问Wiley官方第1章节选及目录；未取得全书完整出版社文本。中文译本《为未知而教，为未来而学》（2015）底本与版权页未独立核验。
- **目录结构**：10章，依次涉及Lifeworthy Learning、Learning Agendas、Big Understandings、Big Questions、Lifeready Learning、The Seven Seas of Knowledge、Ways of Knowing、Buckets of Knowledge、Big Know-How、Knowledge on the Way to Wisdom。source_chapter已改为实际书章与页码锚点，不再把现代解析稿内部“4.2/9.1”等编号当成原著章次。
- **七项Skill**：driver-culture-handover、future-wise-lens、future-wise-nine-steps、hidden-games-reveal、lifeworthy-audit、understanding-performance、whole-game-design。
- **来源归属纠正**：
  1. future-wise-lens、lifeworthy-audit：直接围绕Future Wise 2014；确认“expert amateur”概念和第一章四个育人方向curiosity、enlightenment、empowerment、responsibility。二次方程式例子是原书“Try This”读者/课堂提问练习，不是听证会或校友统计。
  2. future-wise-nine-steps：九步闭环是蒸馏者多源综合，不是Perkins原著固定九步；来源包含Future Wise 2014、Making Learning Whole 2009、UbD 1998、Teaching for Understanding 1998。
  3. driver-culture-handover：驾驶员/乘客文化二分是蒸馏者操作化隐喻，不作为Perkins原著术语；参照Future Wise第9章Big Know-How与Making Learning Whole第7原则Learn the Game of Learning。
  4. hidden-games-reveal：主要来源是Making Learning Whole（2009）第5章“Uncover the Hidden Game”，不是Future Wise 2014；策略/因果/探究/权力四类是蒸馏者分类。
  5. whole-game-design：主要来源是Making Learning Whole（2009）第1章“Play the Whole Game”，不是Future Wise 2014；真实目标/可见过程/可改进结果三项是蒸馏者操作化。
  6. understanding-performance：组合Blythe（1998）Teaching for Understanding四要素与Wiggins/McTighe（1998）UbD六侧面；不是Future Wise或Perkins个人原创框架。
- **其他关键修订**：
  - Future Wise第一章的四个方向按原著英文词汇核对，中文表述标明是转译。
  - 生活价值审计不用于否定基础读写、基本数理能力和必要数学思维；审查重点是专门内容的教学深度、时间配置和真实载体，不是简单删课。
  - 全局任务允许初级版与脚手架；不把“全局游戏”理解为一开始就交付完整复杂任务。
  - 九步流程允许缩小任务、分阶段试点；资源有限不等于必须放弃框架。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正常，related_skills全部有效；内部逻辑全部通过，七项保留。
- **来源限制**：Future Wise官方完整原著未取得，现有证据为官方第1章节选、目录及二手章节引述；Making Learning Whole、UbD与Teaching for Understanding亦以书目、目录和框架资料交叉核对，未完成各书逐页全文校勘；原始解析MD未在Library定位。七项均保留部分核验/来源受限，不宣称原著全文验收。
- **教育学仓库提交**：最后提交f8b9d69fead84393930c67c4fa89bf69204c6761。
- **PR状态**：PR #1仍Open/Draft/未合并；workflow runs=0、combined status=0。未merge、未rebase、未force update。



## 2026-12-27｜m111《Mathematica》法文原著核验与七项Skill审计

- **源本与版本链**：David Bessis, Mathematica: Une aventure au cœur de nous-mêmes（Éditions du Seuil, 2022，ISBN 9782021493979，法文原著）。英文版由Kevin Frey翻译，Yale University Press 2024，ISBN 9780300270884。中文译本《数学觉醒：学会更清晰地思考》（赵晓蕊译，人民邮电出版社，2026，ISBN 9787115690463）；版权页注明译自Yale英文版，故中文本不能替代法文原著。
- **原著目录**：法文版共20章。七项source_chapter已按2022法文版实际章名映射，避免用英文译本页码或标题替代法文原著。法文版页码尚未独立核实。
- **七项Skill**：child-pose、fear-diagnosis、mental-image-anchor、motor-skill-practice、official-secret-lens、system3-loop、writing-as-thinking。
- **主要修订**：
  1. 七项source_chapter全部改为法文原著章名与章节号；明确M1–M7、五步流程等为蒸馏者模型，不是作者章次或固定程序。
  2. fear-diagnosis：第15章法文原题为“Même pas peur”；英文版译为“Awe and Magic”，中文译本为“克服恐惧”。三版标题差异已明确。第1章百米赛跑论证改为双层类比：先说明真实赛跑时间差，再用“一秒跑完/一周仍未完成”的夸张假设类比数学能力差距；不再将其写成实际成绩。
  3. mental-image-anchor：将第8章“La théorie du toucher”、第10章“Apprendre à voir”、第19章“Abstrait et mou”映射为法文原章；Thurston 1994的导数多重理解属于外部来源。
  4. motor-skill-practice：映射第2、8、11、14章法文原题；Ryle 1949的knowing-that/knowing-how区分为外部理论来源。
  5. official-secret-lens：明确“官方/秘密双层透镜”为蒸馏者分析框架，不冒充作者正式命名。
  6. system3-loop：定位到第11章“La balle et la batte”；英文版将相关段落呈现为“System 3”，但法文原文的确切用词/大小写尚未取得全文核验；流程和检查表属于蒸馏者操作化，不是作者规定的训练程序。
  7. writing-as-thinking：映射第7、11、16章；Feynman相关论点明确为跨作者参照，不归为Bessis原著案例。
  8. child-pose：以第7章“La posture du petit enfant”为原章名，区分英文译名“The Child’s Pose”；知识诅咒概念来自Camerer、Loewenstein与Weber 1989，不归为Bessis首创。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正确，related_skills全部有效；七项内部逻辑通过，全部保留。
- **来源限制**：法文原著书目、20章目录及章名已核；法文正文未取得。2024英文译本仅作辅助文本核对，且部分文本来自第三方镜像；中文译本据版权页译自英文。原始解析MD未在Library定位。七项均保留部分核验/来源受限，不宣称完成法文原著逐页审计。
- **教育学仓库提交**：最后提交8bddc12d6ea5085fef6cc6067d3afd4de7961413。
- **PR状态**：PR #1 Open/Draft/未合并；changed file listing 539项（m111七项已在现有清单内）；workflow runs=0、combined status=0。未merge、未rebase、未force update。

### 下一项
- **m112**：《P.E.T.父母效能训练》——Thomas Gordon。先核对英文原著的初版/修订版及其章节结构，再按catalog.json七项Skill顺序审计；中文译本仅作辅助。



## 2026-12-27｜m112《P.E.T.父母效能训练》七项Skill审计

- **工作底本**：Thomas Gordon, Parent Effectiveness Training: The Proven Program for Raising Responsible Children, revised edition (Harmony, 2000, ISBN 9780609806937, 384 pp.)。奠基初版为P.H. Wyden 1970年版（338页，标题为The Tested New Way to Raise Responsible Children）。2019年50周年修订版为后续独立版本，不与2000年版混用。
- **中文版本线索**：2015年《P.E.T.父母效能训练：让亲子沟通如此高效而简单》（琼林译，中国发展出版社，ISBN 9787517703822）的16章目录与2000年修订版结构相符；版权页所据英文版本尚未独立检查。
- **七项Skill**：active-listening、behavior-window、i-message、no-lose-method、roadblock-scan、shifting-gears、values-vs-needs。
- **章节映射**：七项source_chapter均已改为2000年修订版实际16章标题与页码；active listening映射第3–5章，Behavior Window映射第2章及相关应用章，I-Message映射第6–8、15章，Method III映射第9–13章，12个沟通绊脚石映射第3–4章及Appendix，Shifting Gears映射第7章与第3–4章，values/needs映射第9–13、15–16章并另列后期GTI来源。
- **来源归属纠正**：
  1. Active Listening的理论根源是Carl Rogers的反映式/以人为中心倾听，Gordon将其改编进亲子沟通训练。
  2. Behavior Window是Gordon的P.E.T.模型，后续GTI材料进一步说明四区域与问题归属。
  3. Gordon创制的是Confrontive I-Message；预防性、宣告性、欣赏性等后续类型属于后来的GTI发展（包括Linda Adams），不全部归给Gordon或2000年版。
  4. Method III吸收John Dewey的问题解决传统，Gordon将其整合进P.E.T.亲子需求协商。
  5. 12个沟通绊脚石对应2000年版Appendix及倾听章节；中文译名须按具体版本逐条核对。
  6. “Shifting Gears”是后期GTI对书中I-Message与Active Listening切换行为的命名；不把它写成2000年版独立章节或原始固定术语。
  7. 明确的“需求冲突/价值观碰撞（Values Collisions）”区分及处理选项来自后期GTI培训材料；2000年版主要展开需求冲突、权力与Method III，不把后期模型倒置为2000年原著的完整章节方法。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正确，related_skills全部有效；七项内部逻辑通过，全部保留。
- **来源限制**：2000年版书目、16章目录与页码锚点已核；Gordon Training International关于Behavior Window、I-Message、Shifting Gears、Values Collisions的官方说明已核；Dewey/Rogers理论归属有资料支持。未取得2000年英文版完整正文、1970年初版全文、2015年中文版权页及原始解析MD。七项均标记部分核验，不宣称完成逐页全文校勘。
- **教育学仓库提交**：最后提交55d22232ac5209ce919ecbdcc75c303c858d8b74。
- **PR状态**：PR #1 Open/Draft/未合并；changed file listing 539项（m112七项已在现有清单内）；workflow runs=0、combined status=0。未merge、未rebase、未force update。

### 下一项
- **m113**：Ralph W. Tyler, Basic Principles of Curriculum and Instruction（University of Chicago Press, 1949）。七项Skill：double-filter、evaluation-as-contrast、experience-not-content、four-questions-loop、objective-three-sources、organization-three-principles、two-dimension-objective。中文2014中英双语版仅作辅助，先核对1949年英文原著及其实际章节结构。



## 2026-12-27｜m113《Basic Principles of Curriculum and Instruction》七项Skill审计

- **源本**：Ralph W. Tyler, Basic Principles of Curriculum and Instruction（University of Chicago Press, 1949；最初以Syllabus for Education 360流通，128页）。2013年芝加哥大学出版社重印版增加Peter S. Hlebowitsh导言（ISBN 9780226086507 / 9780226086644）。2014年中英双语版《课程与教学的基本原理》（罗康、张阅译，中国轻工业出版社，ISBN 9787501994564）包含五章结构及英文文本；其版权页所依据的具体重印底本尚未独立检查。
- **原著结构**：五章。第1–4章分别提出教育目标、学习经验选择、学习经验组织、评价四个核心问题；第5章“How a School or College Staff May Work on Curriculum Building”讨论学校/学院教职员如何开展课程建设。source_chapter已映射至1949年英文原著的实际章名及小节，不再只用中文概括或现代解析稿内部编号。
- **七项Skill**：double-filter、evaluation-as-contrast、experience-not-content、four-questions-loop、objective-three-sources、organization-three-principles、two-dimension-objective。
- **归属与边界**：
  1. double-filter：对应第1章“哲学筛选”和“学习心理筛选”；“双过滤”是蒸馏者简写，不是Tyler正式命名的独立模型。
  2. evaluation-as-contrast：对应第4章评价问题及第5章课程改进；“评价即对照”是解释性简称，Tyler原问题是确定教育目标在多大程度上达成。
  3. experience-not-content：对应第2章，保留学习经验是学习者与外部条件互动的定义。
  4. four-questions-loop：第1–4章为四个核心问题，第5章为教职员使用流程；循环图是蒸馏者操作化，不能把四问误写成固定线性步骤。
  5. objective-three-sources：第1章明确列出学习者研究、校外当代生活研究、学科专家建议三类目标来源。
  6. organization-three-principles：第3章明确提出连续性、顺序性、整合性三项组织原则。
  7. two-dimension-objective：第1章讨论目标的行为方面与内容方面；二维矩阵是蒸馏者可视化，不是Tyler另行命名的模型。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正确，related_skills全部有效；七项内部逻辑通过，全部保留。
- **来源限制**：1949年原著书目、五章结构、章节标题及关键小节已核；现有全文证据为部分原文节选和目录资料，未取得1949年版完整文本及2014年中英双语本文件；原始解析MD未在Library定位。七项均标记部分核验，不宣称完成逐页全文校勘。
- **教育学仓库提交**：最后提交27899e45b2051311f2805bc5ecac67947d1e57ca。
- **PR状态**：PR #1 Open/Draft/未合并；changed file listing 539项（m113七项已在现有清单内）；workflow runs=0、combined status=0。未merge、未rebase、未force update。

### 下一项
- **m114**：Louis E. Raths, Merrill Harmin, Sidney B. Simon, Values and Teaching: Working with Values in the Classroom, 2nd ed. (Charles E. Merrill, 1978; first edition 1966; ISBN 9780675085144)。中文译本《价值与教学》（谭松贤译，浙江教育出版社，2003，ISBN 7-5338-4652-4）。七项Skill按catalog.json顺序审计；优先核对1978年英文第二版原著，并与1966年初版区分。



## 2026-12-27｜m114《Values and Teaching》七项Skill审计

- **工作底本**：Louis E. Raths, Merrill Harmin, Sidney B. Simon, Values and Teaching: Working with Values in the Classroom, 2nd ed. (Charles E. Merrill Publishing Co., 1978, 353 pp., ISBN 9780675085144)。初版为1966年版（275页）；1978年版为作者修订版。2003年中文译本《价值与教学》（谭松贤译，浙江教育出版社，ISBN 7-5338-4652-4）；版权页所据英文底本尚未独立检查。
- **七项Skill**：clarifier-boundary、clarifying-questions、concept-surgery、seven-criteria-test、value-confusion-symptoms、value-indicators-split、verifiable-action。
- **来源映射**：已将source_chapter改为1978年第二版Part Two“A Theory of Values”及可核实的相关小节，包括“The Difficulty of Developing Values”（p.15）、“Distinguishing Values and Valuing”（p.25）、七项valuing criteria与value indicators讨论。教师澄清角色及四类追问的精确章节/页码未能确认，已明确标注限制。
- **关键归属与修订**：
  1. 七项valuing criteria是原著核心框架；七项评分表是蒸馏者操作工具。
  2. 八类价值困惑表现是观察线索，不是临床诊断或人格分类；执行流程改为提出竞争性解释，不由症状直接反推病根。
  3. value indicators是接近价值但尚未满足全部判据的表达/行为；例子不限于态度、兴趣、信念、目标，还包括目的、愿望、活动、感受及担忧/问题/障碍等。
  4. 2003年中文译本对value indicators的具体译词尚未逐页核验，已撤回“确定漏译/误译”的断言，改为术语核验风险。
  5. “概念手术”“程序性定义”是蒸馏者分析标签，不是作者正式命名的方法。
  6. 教师在价值澄清中承担引导者角色，不等于在所有教育情境中只做澄清者；事实教学、课程评价、安全责任和制度边界仍存在。“谁承担后果”的外部性规则是蒸馏者补充。
  7. 四类追问、每周行动/两周复盘等均标为蒸馏者操作化，不冒充原著固定程序。
- **内部逻辑验收**：七项R/I/A1/A2/E/B结构完整，name字段正确，related_skills全部有效；七项内部逻辑通过，全部保留。
- **来源限制**：1978年第二版书目、部分Part Two标题/小节和作者资料已核；未取得1978年版完整正文、1966年初版全文及2003年中文译本正文；中文译本底本尚未确认，原始解析MD未定位。七项均保留部分核验，不宣称完成逐页全文校勘。
- **教育学仓库提交**：最后提交7c5bce5508ed655d649ba8e8b7857350d065b5c0。
- **PR状态**：PR #1 Open/Draft/未合并；changed file listing 539项（m114七项已在现有清单内）；workflow runs=0、combined status=0。未merge、未rebase、未force update。

### 下一项
- **m115**：斋藤孝《偉人たちのブレイクスルー勉強術》（文藝春秋，2010，ISBN 9784163723501）。先核对日文原著及实际章节结构；中文译本《学会学习：从认知自我到高效学习》（张祎诺译，江西人民出版社，2016，ISBN 9787210081708）仅作辅助。七项Skill按catalog.json顺序审计。


## 2027-01-02｜建立哲学库唯一主账（第一阶段）

- 用户决定：以既有盘点结果为基础，先建立唯一可信的哲学库主账，解决目录、编号与状态冲突；不重复检索此前已完成的盘点。
- 数据来源：哲学库 `README.md`、总索引 `MASTER-INDEX.md`、`catalog.json` 及既有交接记录；未重新检索原著或逐张复核Skill正文。
- 解析结果：README表格共有270条记录，其中《目录索引》为无目录、标记未开工的占位项；排除该占位项后，得到269条实际书目记录，与总索引公布的269册一致。
- 建立 `PHILOSOPHY-MASTER-LEDGER.md`：定义唯一书目身份键、目录/编号/展示序号分离规则、状态分维度规则及已知冲突登记。
- 建立 `PHILOSOPHY-MASTER-LEDGER.json`：269条记录；269个唯一 `book_key`；展示序号连续且唯一为1–269；保留原始展示序号和目录编号。未从混合描述臆算每册Skill数量。
- 编号处理：README重复展示序号241，主账归一为陆宰《小宇宙》展示序号240、《圣经》展示序号241，原始来源序号均保留为241；宗教学卷p220–p247与展示序号分开；《政治自由主义》目录P248、历史编号P130、展示序号269分开。
- 状态处理：P073因README结案描述与既有交接记录未结状态相冲突，标记 `conflicted`，不擅自裁定；P078、P098、P116、P220及P221–P247按已有记录作保守登记；无充分依据者保持 `unknown`。
- 总索引导航：已在 `MASTER-INDEX.md` 增加主账链接，并在 `catalog.json` 哲学库条目登记机器可读/人类可读主账路径。
- Git提交：主账MD初建 `2d7075d`；JSON初建 `6ea3a95`；MD补充归一结果 `69c7fbd`、修正展示序号 `814ec99`；总索引链接 `4e4ab47`；catalog登记 `2f763c5`。
- 验证：复读JSON并解析，记录数269、唯一book_key 269、唯一display_order 269、展示序号范围1–269；P219/P220/P248与P073记录抽查通过。
- 本阶段边界：书目身份与编号归一已完成；状态冲突尚未全部裁定；尚未将哲学库README中所有旧索引改为自动引用主账，也未开展新的书目/Skill数量盘点或正文审计。
- 下一步唯一动作：基于既有交接记录完成状态字段归一，优先解决P073状态冲突；随后才同步其他索引。


### 2027-01-02｜P073状态维度拆分补充

- 对照既有交接记录后，确认P073的“方法体系审查结案”与“原著文本核验仍进行中”属于不同维度，不应简单二选一。
- 主账现登记：`source_audit_status=in_progress`、`method_acceptance_status=passed_with_limits`、`project_status=in_progress`。
- 同时发现数量口径差异：README记载9张，既有正式Skill记录为8张。两者均保留，暂不擅自修改计数；后续仅需利用已有卡片目录/审计记录厘清是否包含项目工具或其他非正式卡。
- 该修正已写入 `PHILOSOPHY-MASTER-LEDGER.json` 与 `PHILOSOPHY-MASTER-LEDGER.md`；未重新检索原著，也未重做P073已完成的审计。


### 2027-01-02｜哲学库主账状态归一第二轮

- 本轮只读取既有项目README、SKILL-INDEX、AUDIT/SOURCE-AUDIT及目录清单；未重新检索原著、未逐张复核Skill正文。
- **P073纠正**：当前AUDIT.md与SKILL-INDEX.md均明确为9张正式Skill，skills目录也恰有9个Skill目录；方法体系审计于2027-01-01按现有证据范围结案。主账改为`skill_count=9`、`project_status=closed_with_limits`、`source_audit_status=limited_evidence_closed`、`method_acceptance_status=passed_with_limits`。此前8张记录属于旧口径，撤销；保留四卷逐段校勘未完成的边界，不把结案误写成完整校勘。
- **P078确认**：README明确5项均为项目级工具、原书全文未取得；2026-12-31按现有可得证据结案。主账记`skill_count=0`、`project_tool_count=5`、`closed_with_limits`。
- **P098确认**：README/SKILL-INDEX/SOURCE-AUDIT一致，6张有效Skill、7张旧卡归档；完整法语原著未取得，第三章后半、第四章及附录未核，项目保持`in_progress`。
- **P116、P130、P220、P247、P248状态补录**：P116为17张、按现有证据结案；P130为12张、受限结案；P220为33张文本方法卡＋4项项目工具、按用户确认范围结案；P247为7张，继承已有完成记录且不重复审计；P248为5张作者方法Skill＋3项项目工具，2027-01-01实用验收通过，但完整1993年正文未取得，故记有限证据结案。
- **P221–P246**：继承既有完成记录，标记`recorded_complete_not_reaudited`；不重复审计、不擅自升级原著核验状态。
- **状态概览**：269条记录中，已结案16、有限证据结案48、进行中2、已有完成记录未重审27、待核176。待核表示本轮没有足够依据，不等于未完成。
- **日期字段纠正**：此前批量导入时把`last_verified`误写为2027-01-02，现已清空未实际核验条目的日期，新增`ledger_imported_at`区分导入日期。仅9条本轮实际读取项目文件的记录保留`last_verified=2027-01-02`。
- **计数纪律**：作者方法Skill、项目工具、归档旧卡分开记录。2,836仍沿用总索引基准，本轮没有重算。
- **提交**：JSON状态与日期修正`a9ec792`、P248结案边界及核验日期修正`bb690ab`、主账MD状态说明更新`591df98`。
- **下一步**：继续按已有文件证据处理剩余状态；在269条状态字段完成前，不同步哲学库README中的旧统计表，不重算2,836张卡。


### 2027-01-02｜哲学库README目录与编号同步

- 将哲学库README明确指向唯一主账MD/JSON；README继续保留分卷目录说明，不再独立定义全库编号。
- 依据主账 `directory_path → display_order` 对README书目表逐条映射，修正69处编号；将《目录索引》占位行的编号改为“—”，避免它占用真实书目序号。
- 修复两处此前被Markdown表格写在同一行的记录：P071《道德原则研究》展示序号93、P171《现象学的心灵》展示序号192；两项均恢复为独立表格行。
- 修正P070《人类理智研究》的目录路径拼写：README原写 `p070-ren-lei-zhi-yan-jiu`，实际GitHub目录为 `p070-ren-lei-li-zhi-yan-jiu`；已用仓库目录API确认实际目录含README、AUDIT、SKILL-INDEX及skills子目录，README路径已改正。
- 最终复核：README书目表269行；与主账269条记录按目录路径逐条匹配，未匹配0、编号不一致0、重复展示序号0；占位行不参与编号。主账展示序号1–269唯一连续。
- 哲学库README同步提交：主账链接与前段编号调整 `64203f3`，后段编号对齐 `9d5f8d3`，表格行修复 `94729ee`，P070实际目录路径修复 `c9e2ffd`。
- 状态汇总沿用主账：已结案16、有限证据结案48、进行中2、已有完成记录未重审27、待核176，合计269。2,836张Skill仍沿用原公布基准，未重新计数。
- 下一步：检查主账状态字段与剩余待核项目的既有记录；不重复原著检索或已完成验收。只有取得现存项目文件的明确证据才更新状态。


### 2027-01-02｜前10个项目的Skill数量口径核对

- 本轮读取前10个项目的README与SKILL-INDEX，前5个项目另读取来源/质量审计文件；仅更新可由正式索引直接支持的作者方法Skill数与跨书目Skill数，不推定项目结案状态。
- 主账新增 `cross_book_skill_count` 字段，避免把作者方法Skill与跨书目比较Skill混为一类。
- 展示序号1–10已核实的作者方法Skill/跨书目Skill分别为：P01 Bury 15/0；P02 Freud 13/0；P03 Hegel《逻辑学》18/5；P04《精神现象学》20/6；P05《美术哲学》19/4；P06《精神哲学》20/5；P07 Kant《判断力批判》13/4；P08《实践理性批判》14/4；P09《纯粹理性批判》20/6；P10《论心灵的力量》10/3。
- 计数依据：各项目现存 `SKILL-INDEX.md` 中“原著方法论Skill”与“跨书目Skill”明确数量；并未逐一检查全部卡片正文，因此不据此宣称正文质量验收通过。
- 这10项的 `last_verified` 已设为2027-01-02；项目状态仍按原有记录保守保留，不因本轮计数核对而改成结案。
- 提交：主账数量字段更新 `460c4bb`（前5项）、`847c963`（第6–10项）。
- 下一批继续按项目索引核对数量与状态；跨书目Skill、项目工具、归档卡分别计数，不混算。
