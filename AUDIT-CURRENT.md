# 当前审计状态与跨对话交接

> 最近核验：2026-12-26  
> 当前唯一工作对象：教育学库 `xiangwujx/cangjie-edu-skills`  
> 本文件优先于聊天摘要；但每次恢复仍须对GitHub实时状态复核。

## 1. 当前任务

完成教育学库存量Skill质量审计、整改和单库验收。用户已明确目前主要工作是审计存量，不以批量新增Skill为目标。

## 2. 最后已知GitHub状态

- 教育学仓库：`xiangwujx/cangjie-edu-skills`
- 已知整改分支：`audit-remediation/conflict-0003-2026-12-25`
- 已知开放Draft PR：标题 `[Draft] CONFLICT-0003: correct developmental Skill source attribution and stage boundaries`
- PR页面（按标题检索）：https://github.com/xiangwujx/cangjie-edu-skills/pulls
- 历史记录中的分支head：`3bfd6be37417f8edef5b0f435cc67ac93a30bc87`（这是此前记录值，恢复时必须重新核验，不能假定仍为当前head）。
- Draft PR未合并；教育学库未验收。
- 当前GitHub分支搜索确认存在 `main` 与 `audit-remediation/conflict-0003-2026-12-25` 两个分支。
- 恢复工作时先重新读取PR编号、head SHA、base SHA、分支差异和CI状态。

## 3. 已完成的专项审计与修订记录（不等于全库验收）

### 发展阶段专项
历史累计检查12组、84张Skill；其中m132—m138范围内曾记录49张Skill一轮静态审计。累计数字仅描述历史检查量，不代表全部完成或已验收。

主要已识别并处理事项：
- Erikson m122：八阶段是理论框架，不是固定年龄标准；保留。
- Gardner m173：领域发展不能直接映射为Piaget通用认知阶段；案例需标明解析稿示例。
- Kohlberg m85：概括句改标转述；跨文化表述修正；来源核验仍需确认。
- Kohlberg m86：阶段是道德推理结构，不是年龄或人格标签；常见年龄及跨文化证据仍待核。
- Flavell m132：精确年龄点必须绑定任务、样本和版本，不得作为筛查阈值；来源仍待核。
- Johnson m282：多层发展机制研究纲领，不是阶段序列。
- Froebel m105、Sousa m230：历史记录为已删除；恢复时需核验当前仓库是否确实不存在。
- 陈鹤琴m168：个案观察n=1不能建立群体常模；修正结论强度；照片不能单独证明发展规律。首版与重印本页码需区分；1925首版页码核验未完成。
- 赫尔巴特m137：区分四教学形式关节与齐勒/莱因后续五步程序；删除无证据“世界第一”“全球标准模板”等断言；原著逐页校勘未完成。
- Piaget m270：纠正三个孩子是皮亚杰自己的三个孩子；六阶段是理论模型，不应当作所有婴儿任务上的整齐硬阶段。
- 教育库m161七卡：引文改为解析稿转述；守恒、可逆性、观点采择三探针属于蒸馏者操作化线索，不是皮亚杰标准量表；删除无证据历史因果及平衡化担保真理的误推。
- Piaget《儿童智力的起源》1952英译本定点校勘：目录列六个感知运动阶段；印刷页323和383说明新阶段叠加旧模式。该校勘不是全书审计。
- Baillargeon 1987：限定为旋转屏幕遮挡范式及实际测量条件；注视时间差异不能直接证明完整成熟客体概念，也不能推翻Piaget六阶段模型。

### CONFLICT-0003专项报告
历史报告状态为 `in_progress`。修订范围涉及陈鹤琴、Kohlberg、Flavell、Ambrose、Wang Guowei、Herbart等卡片。不能因存在Draft PR就视为整改合并或验收。

### Draft PR #1 已知修订摘要
- 陈鹤琴：区分1925首版扫描与1930/1933重印本；纠正问卷研究样本口径、儿童人数、观察天数、大学生样本及学习测验口径；镜画天数OCR的357/353未解决并排除。
- Kohlberg：区分正式MJI与非正式三问理由澄清；限定评分者一致率；纠正1975样本；将+1定位为教学假说；区分Stage 6评分状态与哲学论证；将m85-moral-critical-four标为多来源蒸馏者框架。
- Flavell：修正第四版书目；限定Baillargeon 1987结论；合成例子明确标识。
- Ambrose m154、Wang Guowei m124：删除无依据的个体发展阶段诊断。
- Herbart m137：删除无依据的McMurry兄弟警告归属。

以上修订是否仍在当前分支、是否已变更，恢复时必须逐项读取仓库验证。

## 4. 当前未结事项（按优先级继续）

1. **先恢复现场**：重新读取教育学仓库main、整改分支、CONFLICT-0003报告、Draft PR详情及最新head SHA；核对本文件所列历史状态是否仍成立。
2. **完成来源核验**：
   - Flavell m132：原著版本、具体年龄点、实验任务与页码/研究来源。
   - Kohlberg m85/m86：MJI版本、评分标准、年龄与跨文化证据。
   - 陈鹤琴m168：1925首版原始页码及镜画天数OCR争议；无法可靠解决则明确待核或删除相应断言。
   - Herbart m137：原著与后续教学程序的逐项归属。
3. **核对CONFLICT-0003报告**：将已完成、已提交、已复核、待核分开；不能以PR说明代替文件本身。
4. **独立复核Draft PR变更**：检查改动实际内容、索引/引用、CI；不得擅自合并PR、强推分支或进行大范围破坏性修改。
5. **补足教育学库全库范围**：建立当前main分支所有Skill文件清单和覆盖记录，区分“专项已查”与“全库已查”。
6. **教育学库验收**：形成问题清单、处理清单、未决风险和明确结论。验收前不得切换到第二个学科库。

## 5. 单卡判定标准

- 通过：未发现实质性问题。
- 修改：存在可修复错误；必须复核修改后的实际文件。
- 删除：严重错误、来源无法追溯且无保留价值，或内容明显失去保留理由。
- 待核：证据不足；不计为通过。

## 6. 每次工作结束必须更新的字段

- 本轮日期与审计对象
- 已检查文件路径
- 新发现问题及严重程度
- 已修改/删除文件及提交SHA
- 复核结论
- 尚未完成事项（精确到文件/问题）
- 当前分支与head SHA
- 下一步唯一明确动作


## 7. 2026-12-26 本轮恢复核验补充

- 已实时确认教育学仓库README仍记载129册、903张Skill。
- 教育学PR #1当前检索结果：Open、Draft；正文仍列出独立复核、正式MJI模拟/双评分、剩余原始来源页码检查等合并前条件。
- 整改分支 `audit-remediation/conflict-0003-2026-12-25` 当前仍存在。
- 当前工具读取到的PR搜索结果未暴露head SHA；PR正文中的 `3bfd6be37417f8edef5b0f435cc67ac93a30bc87` 是PR正文记录值，**不是本轮实时确认的head**。本轮不更新该SHA，不把它用作写入依据。
- CONFLICT-0003报告已重新读取，状态仍为 `in_progress`。教育学库仍处于进行中，未验收。
- 本轮没有对教育学仓库作任何写入；没有合并、rebase或强推。
- 下一步：从未结事项第2项开始，逐项核对原始来源；先处理可通过现有原著/可靠研究直接核实的项目，证据不足的明确标记待核，不无限追查。


## 8. 2026-12-26 教育学库本轮审计进展（m132与目录一致性）

### 已完成的实际修订
- 教育学整改分支：`audit-remediation/conflict-0003-2026-12-25`
- 最新已核验head：`0725a42a819558d983bf18229c941b6256b3138c`
- 已修改m132七张Skill：统一第四版三位作者及中英文版本书目信息；将R栏蒸馏者总结与作者原文区分；A1案例改标为解析稿示例/外部研究，删除无数据支撑的百分比、相关系数和干预效果主张；修正年龄任务边界、跨文化外推和成熟—教学二分。
- 已核对Flavell（1993）、Flavell/Flavell/Green（1983）、Baillargeon（1987）外部原始研究与综述的任务、构念和推论边界。
- Library检索未找到《认知发展》第四版原书文件；教材具体页码映射仍待核，不得记为已完成。
- 已修复教育学catalog悬空引用：删除指向已删除文件的m119 GRASPS和m168 nine-window observation两条记录；m105继续保持删除。
- 已同步修正catalog、README和SKILL-INDEX：当前目录统计为128册、893张有效Skill；m119、m168、m180各6张。该统计来自修正后的catalog，不等于893张正文已逐一审计。
- PR #1说明已更新为29个文件变更。

### 当前PR与分支状态
- PR #1：Open、Draft、未合并；changed_files=29；mergeable=false。
- 分支相对main：ahead 90、behind 1，diverged。
- 最新head `0725a42a819558d983bf18229c941b6256b3138c` 的workflow runs=0、combined status entries=0；无CI结果。
- 未执行rebase、merge或force update。

### m132判定
- 七张卡：修改后已复读；书目和归属问题已修复。
- 教材原文页码：待核，不计入来源通过。
- m132组整体：修改/待核，不标记全部通过。

### 下一项
继续教育学库CONFLICT-0003来源核验。优先核对陈鹤琴《儿童心理之研究》1925首版扫描页与1930/1933重印本的页码差异；无法可靠定位的细节明确保留待核，不以重印页码替代首版页码。随后再处理Herbart原著页码及Kohlberg剩余评分来源。教育学库未验收前不切换第二库。


## 9. 2026-12-26 陈鹤琴首版扫描身份核验

- 已核对Wikimedia Commons/CADAL记录：1925年上册扫描CADAL编号11106872，商务印书馆·上海，345页；下册扫描SSID-13649283，商务印书馆·上海，421页。
- 上册馆藏记录明确列出1925-09（民国十四年）；同一馆藏集合另有1947年上册版本，首版与重印本必须分开。
- 当前网页可读层没有逐页OCR，原始DJVU/PDF无法在当前工作环境下载。故未推算首版印刷页码，也未把1930/1933重印本页码换算为1925首版页码。
- m168相关Skill继续保留n=1个案边界；具体首版页码仍待核，镜画357/353 OCR争议继续排除。
- 本项结论：首版扫描身份已核；关键页码未核。不可标记全项通过。
- 下一项：转向Herbart m137原著与齐勒/莱因后续教学程序的来源边界核验；陈鹤琴页码保留待核，不无限追查不可访问OCR。


## 10. 2026-12-26 Herbart m137原著核验完成

- 已取得ETH Zürich e-rara所藏1806年《Allgemeine Pädagogik aus dem Zweck der Erziehung abgeleitet》初版书目记录及可检索OCR。
- 原著第二编第一章第二节，印刷页124–127：Klarheit、Association、System、Methode，解释Vertiefung/Besinnung的内在运动。
- 原著第二编第四章第二节，印刷页166–172：教学阶段；整体兴趣领域并非严格先后，但每个最小教学单元需要清晰呈现、联结、组织关联内容并练习沿该秩序推进。该处术语为Klarheit、Association、Anordnung、Durchlaufen dieser Ordnung。
- 已修改教育学整改分支的`cangjie-m137-four-stage-cognition`：补入原著页码，区分两处文本语境，明确Formalstufen为后世术语，区分Ziller/Rein后续程序；把法国大革命课例标为构造示例，删除无证据效果断言；去除McMurry兄弟警告归属；将条件清单明确标为蒸馏者操作化。
- m137核心原著来源和页码：通过本轮核验；凯洛夫与该谱系的具体传播关系仍待核。
- 审计报告已追加第53节。

### 当前分支与PR
- 分支：`audit-remediation/conflict-0003-2026-12-25`
- 最新head：`07500c525f5e1c83b67aabac2d38525b539d20f0`
- 相对main：ahead 91、behind 1，diverged。
- PR #1：Open、Draft，29个变更文件（26张Skill + catalog/index/README），未合并；GitHub当前报告mergeable=true。
- 最新head workflow runs=0、combined status entries=0；无CI结果。mergeable不代表审核通过。
- 未执行rebase、merge或force update。

### 下一项
继续Kohlberg m85/m86的评分与来源核验，重点是正式MJI手册/评分规则、评分者训练与一致性证据、Stage 6评分状态与哲学论证的区分。教育学库未验收前不切换第二库。


## 11. 2026-12-26 Kohlberg m85/m86评分与样本来源复核

- m85/m86共10张Skill已完成一轮来源归属与评分边界复核。
- 正式MJI与三问理由澄清已明确区分；Kohlberg 1984所述约90%评分者间一致率只适用于充分训练或有经验的intuitive issue scorers，不能套用到简化三问。
- Colby & Kohlberg 1987两卷评分手册与Stage 6测量边界已复核：标准化评分手册不独立区分Stage 6与Stage 5；此为评分规则，不等于哲学上的Stage 6被否定。
- 已区分三项样本：Kohlberg 1975 “Moral Education for a Society in Moral Transition” p.48为50名芝加哥地区男孩；Kohlberg 1968 “The Child as a Moral Philosopher”为75名男孩；Blatt & Kohlberg 1975课堂干预研究是独立研究，当前摘要未给出样本数，不能混用前两项数字。
- 已修改m85-dilemma-interview、m85-plus-one-dialogue、m85-reversibility-test、m85-stage-diagnosis-lens、m86-reason-structure-extraction、m86-stage-not-label、m86-conflict-restoration-five-step、m86-three-line-reading等卡的R/A1/B归属和边界。
- Gilligan关怀伦理批评已标为外部理论批评；早期男性样本的范围限定为Kohlberg原始纵向样本。
- Library未找到Colby—Kohlberg完整MJI评分手册。正式MJI模拟、双评分一致性复核未完成，仍为待核，不可宣布通过。
- 审计报告已追加第54节。

### 当前分支与PR
- 最新head：`0499480de21e488ebee20ce3e62994b4472e33a9`
- 相对main：ahead 103、behind 1。
- PR #1：Open、Draft、29个变更文件，未合并。
- GitHub对mergeable标志的连续API返回曾在true/false之间变化，状态不稳定；不把该标志作为审核或CI通过证据。
- 最新head workflow runs=0、combined status entries=0；无CI结果。
- 未执行rebase、merge或force update。

### 下一项
继续教育学库中Piaget相关Skill（m159/m160/m161）的来源、理论边界与方法可执行性复核；心理学库m270暂不纳入本轮，遵守逐库审计边界。


## 12. 2026-12-26 Piaget m159/m160/m161来源与概念整改

### m159《儿童的语言与思维》七卡
- 版本链：1923法文原著；Marjorie Warden 1926英译；傅统先译、文化教育出版社1980年中文书目记录。
- 原著样本按章节拆分：第一章两名六岁男孩各观察约一个月；第二章约20名4—7岁儿童；第三章30名7—8岁男孩与20名6—7岁儿童（含8名女孩）的解释者—复述者实验；第四章9—11岁材料；第五章一名六岁儿童的问题记录。
- 修正“三年观察2—7岁”“3—5岁言语比例普遍过半”等错误；区分各章节样本和任务。
- 解释者—复述者实验与普通课堂复述探针分开；α/β/γ/δ只用于原著任务，不当作普遍常模。
- 九步倾听闭环、去中心化练习、课堂案例标为蒸馏者构造；删除没有原始记录的八周效果数据。
- 七卡R栏统一标为蒸馏者概括；补入原著章节页码。

### m160《发生认识论原理》七卡
- 版本链：1970法文原著；Wolfe Mays 1972英译；王宪钿等译、商务印书馆1981中文本（译者说明据Mays英译本翻译）。与Eleanor Duckworth的另一部1970英文版区分。
- 修正物理知识与逻辑—数学知识分类：颜色/重量等为对象经验属性；数量/次序/分类等来自动作协调；守恒任务属于逻辑—数学运演。
- 删除“发生即有效性”“收敛证明真理”“冲突是唯一发展动力”等过强结论。
- 五步发生闭环、团队决策、个人发生审计、同化消费/顺应生产均标为蒸馏者迁移或比喻。
- 七卡已补充版本链、三章结构与归属边界；具体页码未逐项校勘。

### m161《教育科学与儿童心理学》七卡
- 版本链：1969法文版；Derek Coltman 1970英译；傅统先译、文化教育出版社1981中文本。英文版分“1935年以来的教育与教学”与“新方法及其心理学基础”两部分。
- 行动—表征—符号阶梯明确为蒸馏者教学脚手架，不是Piaget命名的三阶段，也不等同Bruner的表征模式。
- 四因素框架主要追溯Piaget 1964年“Development and Learning”论文；本书中的精确页码仍待核。
- 删除成熟阶段硬门槛、阶段前教学必然只产生模仿、必须制造冲突、再发明等于否定讲解等过度推论。
- 七卡已补版本链、两部分结构及A1示例归属；具体页码仍待核。

### 当前分支与PR
- 教育学整改分支最新head：`b766cf6615781641a121446b90f13006e1ebed1b`
- 相对main：ahead 158、behind 1，diverged。
- PR #1：Open、Draft，50个变更文件（47张Skill + catalog/index/README），未合并。
- GitHub mergeability标志重复检查结果不稳定；不作为审核或CI通过依据。
- 最新head workflow runs=0、combined status entries=0；无CI结果。
- 未执行rebase、merge或force update。

### 当前未结事项与下一项
- m159中文译本实际使用印次未确认；m160/m161若干具体页码未核；m161四因素框架以1964论文为主源。
- m168首版页码、Flavell教材页码、Kohlberg完整MJI手册与双评分仍待核。
- 下一步继续教育学库其余未结来源与方法卡审计；心理学库m270仍不纳入当前库范围。教育学库未验收前不切换第二库。


## 13. 2026-12-26 m161结构诊断卡补充复核

- 回读`m161-structure-diagnosis`发现：虽然“三探针”为蒸馏者组合的边界已写明，但仍残留“结构未到，训练只能制造模仿”的绝对判断，并在分数比较例中凭单题回答归入发展阶段。
- 已修正：单项任务表现只作为待解释线索；不能凭单题定阶段；需同时检查先备知识、分数表征、语言理解和任务经验；英文触发词移除“stage check”。
- m161-structure-diagnosis保留并修改，不作为个体发展阶段诊断工具。
- 审计报告已追加第58节。
- 教育学整改分支最新head：`482acb5ed61f6e7632d15926b59bdb4238e73cc3`；PR #1仍为50个文件变更，未合并。


## 14. 2026-12-26 Gardner m173七卡审计

- 版本链：1973英文原著；蓝金仁译《艺术与人的发展》，光明日报出版社1988；1994修订英文版页码与前两版不同。实际使用的中文原书未在Library定位，中文页码待核。
- 发现主要概念错误：把音乐、图像艺术、文学称作Gardner的“三系统”。已纠正：三个系统是制作（making）、感知（perceiving）、情感（feeling）；音乐、文学、图像艺术是不同艺术媒介/研究对象。
- 五问法明确为蒸馏者构造流程，不归Gardner。
- 跨文化符号审查明确为蒸馏者研究设计扩展；不声称Gardner提出了专门的跨文化模型。
- 正发生原则归属Werner；Gardner是否在1973书中明确采用该原则尚未核实；“globule”改为“globality/相对整体性”。
- 跨媒介迁移作为待检验经验问题；阶段映射审查作为蒸馏者方法，不将Gardner说成全面反对阶段理论。
- 符号系统卡区分Gardner三系统、Goodman符号理论与不同艺术媒介。
- m173七卡均补充版本链、章节锚点、R/A1来源归属；catalog/README更新，SKILL-INDEX重新生成。
- 审计报告追加第59节。

### 当前PR与分支
- 教育学整改分支PR #1最新head：`a8ad81dce224b502e63049bf5a378a6dd80ee739`。
- 分支相对main：ahead 187、behind 1；57个文件变更（54张Skill + catalog/index/README）。
- PR仍Open、Draft、未合并；最新head workflow runs=0、combined status entries=0，无CI结果。
- mergeability字段重复查询不稳定，不作为合并依据。
- 下一步：继续教育学库剩余未结项；教育学库未验收前不切换第二库。


## 15. 2026-12-26 Erikson m122七卡来源与概念整改

- 版本链已补：1963年《Childhood and Society》修订扩充第二版；2018年高丹妮、李妮中译本；另有1992年罗一静等编译本，不混用。1968年《Identity: Youth and Crisis》作为独立著作区分。
- 纠正第一章病例事实：Sam的神经系统危机与Marine的战斗危机是两个不同病例，不是同一症状在两种处境中的重复实验。
- 危机概念改为发展转折点和正负两极张力，不再写成一次二选一决定人格。
- 八阶段改为正负两极并存与协调，不以年龄定级，不以一次选择决定基本力量/脆弱。
- 身份同一性区分1963书中“同一性的出现”与1968专著的系统论述；不以“能说出我是谁”作单一诊断标准。
- 区域—模式—形式区分zones、organ modes、social modalities；去除一对一映射和“喂—把—放→给予—保持—坚持”的简化链条。
- 文化配置比较中，Benedict直接思想继承关系降为待证；保留田野案例内部差异和研究者视角边界。
- 四问工具明确为蒸馏者整合，不归为Erikson原著方法。
- m122七卡均补充版本与章节定位；catalog/README已补充1963第二版和2018中译本信息，SKILL-INDEX重新生成。
- 审计报告追加第60节。2018中译本页码来自在线目录，实物未在Library定位，尚未做纸本页码验收。


## 16. 2026-12-26 教育学库PR状态更新

- m122七卡修订已纳入教育学整改分支。
- 教育学PR #1当前变更文件数：64（61张Skill + catalog.json、SKILL-INDEX.md、README.md）。
- 最新head：`ce8ec2b2275d0b9315b19a4b7968a152e93d04fa`。
- 相对main：ahead 209、behind 1；分支diverged。
- PR仍Open、Draft、未合并。
- 最新head workflow runs=0、combined status entries=0；无CI结果。
- 当前PR接口mergeable=false；此前曾出现不一致结果。该字段不作为质量验收或合并依据。
- 本轮没有rebase、merge或force update。
- 教育学库仍未验收；继续审计本库剩余项目。


## 17. 2026-12-26 王国维m124七卡来源与概念整改

- 书目纠正：《论教育之宗旨》是1903年8月发表于《教育世界》第56号的短文，不是独立专著；catalog/README已补注。
- 发现重大来源归属问题：原卡将王国维框架说成“康德三大批判结构直接移植”。已删除该说法。徐俊2023年研究指出，“完全之人物”、身心/心育及知情意框架的构件来自日本教育学文本，包括牧濑五一郎、立花铣三郎等；直接日文原典页码仍待核。
- 王国维原文确实把真、美、善分别对应知力、感情、意志，但这属于王国维的文本主张，不是现代心理学已验证的测量结构；原文结尾也指出知情意相互交错。
- “完全之人物”改为“能力得到发展且相互协调”，不再解释为各能力都达到极致；四栏季度自查标为蒸馏者操作化。
- 删除“忠君教育/尚武尚实”是该文直接批评对象的错误说法；恢复原文对压抑感情倾向及斯宾塞过度重视智育的明确批评。
- 美育双重地位保留；百年美育边缘化因果、五步宗旨闭环、每天十分钟、制度改变从个人留意开始均标为蒸馏者分析或迁移，不冒充原文。
- m124七卡已修改；catalog/README更新，SKILL-INDEX重新生成；审计报告追加第61节。
- 当前仍待核：牧濑、立花两部日文原始教育学文本的具体版本和页码；2023年论文作为二手来源，不等同于原始文本校勘。


## 18. 2026-12-26 教育学PR状态更新（m124纳入后）

- m124七张Skill及目录信息已纳入教育学整改分支。
- PR #1当前变更文件数：70（67张Skill + catalog.json、SKILL-INDEX.md、README.md）。
- 最新head：`fdc1fd8469fcaade673ca3e50e61bd9cbb296158`。
- 相对main：ahead 227、behind 1；分支diverged。
- PR仍Open、Draft、未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- mergeable=false；不作为质量验收依据。
- 未执行rebase、merge或force update。
- 教育学库仍未验收，继续本库剩余审计。


## 19. 2026-12-26 Ambrose m154七卡来源与方法整改

- 版本链：2010年Jossey-Bass英文第一版，五位作者；2012年华东师范大学出版社中译本《聪明教学7原理：基于学习科学的教学策略》。原著主要面向大学教学，向K–12、家庭、团队等迁移必须标明。
- 章节定位已按英文原著校正：七原则分别位于Chapter 1–7；概念图Appendix B；考试反思表Appendix F。
- m154-development-climate-fit：发展准备与课程气氛保留；阶段标签诊断触发移除；社会文化批评标为蒸馏者外部延伸。
- m154-mastery-three-conditions：三项精熟条件保留；纠正Gagné归属，四阶段轨迹归于书中引用的Sprague与Stuart（2000）。
- m154-motivation-three-plug：价值、期望、环境支持保留；SDT标为外部补充，不再称作者的具名对手，也不把模型硬分成动机量/质。
- m154-prior-knowledge-probe：七问和三断点标为蒸馏者综合；删除“作者暗用Ausubel”的意图归属。
- m154-self-regulated-handover：考试反思表保留；删除Lovett发明者归属；结论部分不再误称第八章。
- m154-structure-mapping：概念图保留；“工具物化”等标为蒸馏者实践提醒。
- m154-targeted-practice-feedback：原理五保留；检索/间隔/交错练习标为外部补充，不说成对原理五的推翻或作者具名对手。
- m154七卡已补版本和章节元数据；catalog/README更新，SKILL-INDEX重新生成；审计报告追加第62节。
- 中文译本页码尚未核对；原著页码使用英文2010版。


## 20. 2026-12-26 教育学PR状态更新（m154纳入后）

- m154七张Skill已纳入教育学整改分支。
- PR #1变更文件数：76（73张Skill + catalog.json、SKILL-INDEX.md、README.md）。
- 最新head：`e854fd1a119bbbd06f56a5eb9da4a45c55156e5f`。
- 相对main：ahead 250、behind 1；分支diverged。
- PR仍Open、Draft、未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- mergeable=false；不作为质量验收依据。
- 未执行rebase、merge或force update。
- 教育学库仍未验收，继续本库剩余审计。


## 21. 2026-12-26 Flavell m132七卡来源与理论边界整改

- 核实2002年第四版三位作者及九章结构；catalog/README补入2002年版次，原著章节页码已写入各Skill的source_chapter。
- 导论列出多种理论视角（Piaget、信息加工/联结主义、动态系统、情境/社会文化、理论变化、新Piaget主义、进化论、神经科学、制约取向）；六范式选择器明确为蒸馏者短名单。
- 成熟/生物、信息加工、社会文化三因是蒸馏者综合，不称为原著固定三因模型。
- 九步认知诊断闭环标为蒸馏者流程，不归Flavell。
- 年龄数据分列Flavell 1993、Flavell et al. 1983、Baillargeon 1987不同构念与任务；年龄常模不作个体诊断阈值。
- 指标审查卡补入Piaget 1952与Baillargeon 1987独立来源；注视时间不等于成熟客体永久性概念。
- 元认知卡补入Flavell 1979与教材第七章Metamemory；三元操作系统为蒸馏者框架。
- 理论变化卡删除“旧理论必须崩塌/直接讲解无用”；认知冲突改为可选教学资源，太阳视运动示例纠正。
- m132七卡完成一轮版本、章节、来源与归属整改；SKILL-INDEX重新生成；审计报告追加第63节。
- 中文译本页码与具体段落仍待实物校核。


## 22. 2026-12-26 教育学PR状态更新（m132纳入后）

- m132七卡修订已纳入教育学整改分支。
- PR #1变更文件数仍为76（73张Skill + catalog/index/README）。
- 最新head：`93566c2f48bf0604ec704d606505fa11e070f9d7`。
- 相对main：ahead 270、behind 1；diverged。
- PR仍Open、Draft、未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- mergeable=false；不作为质量验收依据。
- 未执行rebase、merge或force update。
- 教育学库仍未验收，继续本库剩余审计。


## 23. 2026-12-26 陈鹤琴m168六卡版本与样本整改

- 版本链补充：1925年商务印书馆初版，上下两册；1930年上册再版、1933年下册再版。catalog/README已注明版本。
- 1930年再版本上册印刷页44有照片（86），页147记载第808天；这些页码不移植为1925年初版页码。
- 1933年再版本下册第十一章印刷页11—12记载两名侄子27天、357个问句（238+119）；2008年《陈鹤琴全集》第一卷第194页后续导读写270天，存在冲突。当前以可直接回读的1933年再版本正文为准，初版异文仍待核。
- 1895年Smith & Hall问卷的1247是收到的答案件数，不是儿童人数，也不是陈鹤琴自己的调查。
- 568名儿童知识测验、两名侄子观察、Book & Nowell 124名大学生外部研究、陈鹤琴理解性学习测验172人（7无效，n=165）、镜画试验均已分开。
- 镜画试验357/353 OCR天数仍待核，排除在Skill结论之外。
- 六卡全部补版本与章节锚点，R/A1归属更新；环境链、五步回验、理论—研究—结论框架均标为蒸馏者综合。
- 审计报告追加第64节；1925年初版逐页异文仍待核。


## 24. 2026-12-26 教育学PR状态更新（m168纳入后）

- m168六卡修订已纳入教育学整改分支。
- PR #1变更文件数仍为76（73张Skill + catalog/index/README）。
- 最新head：`af29af8c97722aa18f217b336cf73d738eba39dd`。
- 相对main：ahead 280、behind 1；diverged。
- PR仍Open、Draft、未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- mergeable字段为true，但这只表示GitHub当前未检测到合并冲突，不等于质量验收通过。
- 未执行rebase、merge或force update。
- 教育学库仍未验收，继续本库剩余审计。


## 25. 2026-12-26 Herbart m137七卡来源与方法整改

- 版本：1806年《普通教育学》初版；以ETH Zürich/e-rara数字文本Rar 38744为本轮校勘见证。1806年不同扫描/印本存在分页差异，页码须绑定具体见证。
- 原文核验：导言p.17“无教育之教学/无教学之教育”命题；第二编第一章第二节pp.124–127四个认知关节；第二编第四章第二节pp.166–172教学阶段段落。
- Formalstufen为后世术语，不是Herbart原词；Ziller、Rein后续扩展与Herbart四关节已分开；凯洛夫具体传播谱系待核。
- m137-apperception-bridge：删除“多位作者独立重新发现Herbart”；Ausubel改为后来的概念比较。
- m137-deduction-chain-audit：六节点链标为蒸馏者重建；删除“科学性不来自实验数据”；凯洛夫历史因果不作断言。
- m137-educative-teaching：保留导言原句，纠正“教学几乎是唯一手段”；课程思政只作现代比较。
- m137-four-stage-cognition：德文原文页码核验通过；中文术语映射待核。
- m137-interest-diagnosis：瑞士家教经历标为传记背景；删除直接因果和“最早全人课程论”断言。
- m137-near-far-goals：原著较近/较远目的与现代KPI指标链分开。
- m137-three-means-audit：原著三手段保留；批判教育学与企业类比标为外部迁移。
- m137七卡修订完成，catalog/README已补1806年初版，SKILL-INDEX重新生成；审计报告追加第65节。


## 26. 2026-12-26 教育学PR状态更新（m137纳入后）

- m137七卡修订已纳入教育学整改分支。
- PR #1变更文件数：82（79张Skill + catalog.json、SKILL-INDEX.md、README.md）。
- 最新head：`206a7655ff83e48a04b0d393c8524a0fca300b4c`。
- 相对main：ahead 299、behind 1；diverged。
- PR仍Open、Draft、未合并；latest head workflow runs=0、combined status entries=0，无CI结果。
- mergeable=false；未执行rebase、merge或force update。
- 教育学库仍未验收，继续本库剩余审计。


## 27. 2026-12-26 Kohlberg m85/m86十四卡版本与模型整改

- m85明确为1981年Vol. I《道德发展哲学/道德教育的哲学》（中译本2000）；m86明确为1984年Vol. II《道德发展心理学：道德阶段的本质与确证》（中译本2004）；catalog/README已改正，SKILL-INDEX重新生成。
- m85《从是到应该》核实1971年初刊pp.151–235、1981年Vol. I重印pp.101–189；论文标题是修辞性标题，不是作者自认犯下自然主义谬误。
- Stage 6保留为推测性理想、经验支持有限；1987评分手册未作为常规独立阶段评分，不等于理论彻底放弃，也不归因于Rest单独“实证放弃”。
- m86判断—行为差距旧四环模型有误：改用Rest四过程（道德敏感性、判断、动机、品格/行动），情境因素另列；不归为Kohlberg。
- m86六谬误清单及三项隐含前提明确为蒸馏者审计工具；Gilligan、Turiel、Snarey、Haidt等批评分别说明，不合并成统一反驳。
- m86撤回条件改为主张类型化可修正性审计；不再把“无单一可观察撤回条件”直接判为非知识。
- m85/m86其他卡片复核：样本、MJI正式评分、Just Community来源、+1与ZPD边界、跨文化证据等均明确分开。
- 审计报告追加第66节；m85/m86共14张Skill完成一轮来源与方法边界复核。


## 28. 2026-12-26 m58/m59教学理论与方法Skill审计

### 本轮范围
- 教育学库 xiangwujx/cangjie-edu-skills，整改分支 audit-remediation/conflict-0003-2026-12-25。
- m58《教育过程》7张Skill全部回读。
- m59《首要教学原理》7张Skill全部回读。
- 本轮没有扩展到其他学科库。

### 发现与修订
- m58：修订7张Skill。纠正“四原则”对布鲁纳原著四主题的误归；把九步闭环、四维诊断、一句话压缩等明确标为蒸馏者综合；将守恒、跨学段公平等案例标为构造示例；删除“对照班显著更高”的无来源效果断言；以布鲁纳原著悲剧文学适龄呈现例子替换误归的守恒倒水例子；限制“掌握结构自动迁移”等过度推论。
- m59：修订6张Skill，1张经核对暂不修改。纠正激活原则遗漏“提供相关经验”的问题；取消三分钟示范时长硬标准；将五问审计标为原则的工具化应用；取消固定三次扶撤程序及与维果茨基“同源”的无证据表述；将单次迁移失败与“完全没学会”区分；将交付句倒推技能标为蒸馏者操作化。
- m59-ripple-design保留；波纹图和技能圈层作为设计操作化，不作原著硬性要求。
- 本轮没有删除卡片；问题均通过修正来源归属、边界和操作化标签解决。

### 来源核验
- Bruner《教育过程》原著四主题、螺旋课程、智育诚实性及直觉思维边界，参照1960年英文原著文本核对。
- Merrill五项首要教学原理参照2002年论文及其后续综合论文核对；区分五项原则与四阶段循环。
- 解析稿LY.md具体中文版本及部分页码映射仍待进一步核验，不把二手解析稿当作原著。

### 分支与PR状态
- 最新分支head：4f1f29aa4a32672764d03f4286cec3a96beb7679。
- 相对main：ahead 333、behind 1，diverged。
- main与整改分支比较：99个文件有差异。
- PR #1仍Open、Draft、未合并；本轮没有执行merge、rebase或force update。
- 最新head workflow runs=0，combined status entries=0；没有CI结果。
- 未将PR mergeability作为质量验收依据。

### 当前判定与下一步
- m58：7张完成本轮修订，待独立复读与原著引用映射复核。
- m59：6张已修订，m59-ripple-design复核后暂不修改；待独立复读与原著引用映射复核。
- 这14张卡属于本轮完成内容审查，不等于教育学库全库验收。
- 下一步：继续按教育学库目录顺序审查m60《剑桥学习科学手册》7张Skill；先核对版本/编者/章节结构，再逐卡审来源归属、证据等级、执行条件和边界。


## 29. 2026-12-26 m60《剑桥学习科学手册》第2版审计

### 本轮范围
- 教育学库m60，7张Skill全部回读。
- 主版本锁定为R. Keith Sawyer主编《The Cambridge Handbook of the Learning Sciences》第2版（2014），ISBN 978-1-107-03325-2。
- 与第1版（2006）和第3版（2022）区分；未将不同版本的章号混用。

### 主要发现与修订
- 发现m60多个Skill将第2版章节与第1版章节混用，且将章节作者观点统一归给主编Sawyer。
- 第2版第3章为Scaffolding（Reiser、Tabak）；第8章为Design-Based Research（Barab）；第12章为教育评价（Pellegrino）；第13章为Educational Data Mining and Learning Analytics（Baker、Siemens）；第36章为Sawyer结论。
- 第1版第13章才是Assessing for Deep Understanding（Carver）；现仅作为m60-deep-learning-target的补充来源，并明确版本。
- 修订7张Skill：情境化设计不再绝对化为“先情境后内容”；深层理解、迁移和实践参与分列；设计研究不再称为学习科学唯一方法；Hattie效应量不再当作手册自身数据；五步学习设计闭环明确为蒸馏者综合；前概念诊断不再混同最近发展区；脚手架理论不再归结为维果茨基单一来源。
- m60目录、README、SKILL-INDEX已同步标注第2版与主编信息。
- 未删除卡片；全部七卡完成本轮修订，仍需核对LY.md与指定中译本页码。

### 分支与PR状态
- 最新分支head：fc167b55e203d5ea3d414b531b21687cd9b62670。
- 相对main：ahead 357、behind 1，diverged。
- 差异文件106个：103张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；已更新PR描述，纳入m58、m59、m60新增审计范围。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58：7张完成本轮修订。
- m59：7张完成本轮审查，6张修订、1张暂不修改。
- m60：7张完成本轮修订。
- 以上21张仅完成本轮专项审查，不代表教育学库全库验收。
- 下一项按目录顺序审查m61《剑桥学习科学手册》第3版7张Skill；先确认第三版版本与章目，再逐卡核验原著归属、证据和执行边界。


## 30. 2026-12-26 m61《剑桥学习科学手册》第3版审计

### 本轮范围
- 教育学库m61，7张Skill全部回读。
- 版本锁定为R. Keith Sawyer主编《The Cambridge Handbook of the Learning Sciences》第3版（2022），ISBN 978-1-108-84098-9。
- 逐章核对第3、4、5、6、8、9、19、20章的章节标题、作者与页码。

### 主要发现与修订
- m61-cognitive-apprenticeship：第8章Collins、Kapur归属正确；补充Collins、Brown、Newman（1989）作为六种传统教学方法的重要理论来源；“决策注释”和“外显—共做—撤架—独立”标为蒸馏者工具。
- m61-concept-change-loop：第6章diSessa是概念转变研究史与知识碎片理论，不是固定四阶段教学法；“预测—冲突—协调—迁移”标为蒸馏者序列，删除未经核验的图6.1/6.2定位。
- m61-design-research-loop：第9章Barab来源正确；“问—设—证—释—改—返”六步闭环与四份档案标为蒸馏者综合。
- m61-five-variables-lens：五变量透镜明确为跨章节综合，不归为Sawyer正式模型；城市热岛和线上迁移均标为构造案例；取消乘法模型暗示。
- m61-knowledge-building-version：区分第19章知识建构与第20章CSCL，分别列出章节作者；观点版本图、每轮改进一个观点和个人退出票标为蒸馏者工具。
- m61-metacognition-calibration：第5章Winne、Azevedo来源正确；四格工具与甲乙学生案例标为蒸馏者操作化。
- m61-scaffolding-fading：第3章脚手架与第4章项目式学习来源正确；支持形态清单和四层支持标为蒸馏者综合；撤架改为适应性调整、淡出或重配，不再描述成固定单向流程。
- 目录、README、SKILL-INDEX同步标注第三版（2022）、ISBN与主编信息。
- 未删除卡片；七张均完成本轮修订。

### 分支与PR状态
- 最新分支head：d8d9de279eedb10efa32bbfc5d51ac1649eb298f。
- 相对main：ahead 378、behind 1，diverged。
- 差异文件113个：110张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；PR描述已同步更新至m58—m61，文件数为113。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58：7张完成本轮修订。
- m59：7张完成审查，6张修订、1张暂不修改。
- m60：7张完成本轮修订。
- m61：7张完成本轮修订。
- 以上28张仅完成专项审查，不代表教育学库全库验收。
- 下一项按教育学库目录顺序继续m62；先核对目录中的书名、版本与Skill清单，再逐卡审计。


## 31. 2026-12-26 m62《婴幼儿的人际世界》审计

### 本轮范围
- 教育学库m62，7张Skill全部回读。
- 版本锁定：Stern 1985英文原著；2000年平装本新增作者导论；张庆译本，华东师范大学出版社，2017，ISBN 9787567562462。
- 逐章核对核心自我、情感调谐、言语自我与临床部分。

### 主要发现与修订
- m62-attunement：修正“最佳回应不是模仿”的绝对表述；严格模仿不足以证明情感分享；强调强度、时间、形状的非完全相同对应；成人沟通步骤标为蒸馏者迁移。
- m62-core-self-four-pillars：将能动性、连贯性、情感性、历史连续性称为四项核心自我不变量；“四柱”只是蒸馏者比喻；删除“常用临床评估框架”断言，取消诊断式处方。
- m62-four-selves-map：区分1985正文四种自我感与2000年平装本导论的层阶模型；补充粗略年龄范围；取消按月龄诊断和“成人退回某层”的推断。
- m62-language-split：明确Stern论点是生活经验与语言表征之间可能出现楔子；真我/假我是Winnicott术语，只作比较，不归为Stern独立二分模型；创痛和家庭叙事应用标为蒸馏者迁移。
- m62-micro-analysis：微观分析、实验与临床重建三分法、四栏记录和三分钟片段明确为蒸馏者整理；临床解释力不作为实验验证，录像编码本身不能建立因果。
- m62-recognition-conditions-audit：保留为蒸馏者批判性扩展，明确“被认出”、三条隐藏前提、四问框架均非Stern命名的正式模型。
- m62-rig-interaction-format：纠正RIG定义为一般化互动表征，不排除客体表征和其他记忆；与Bowlby内部工作模型只作关联比较；取消固定脚本和“高流动必然无法形成RIG”的断言。
- catalog、README、SKILL-INDEX同步更新1985原著、2000年平装本导论和2017年张庆中译本信息。
- 未删除卡片；7张全部完成本轮修订。

### 分支与PR状态
- 最新分支head：8c9c2b6b1c27b755e9e3a6b5a1398904a18b5959。
- 相对main：ahead 398、behind 1，diverged。
- 差异文件120个：117张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；PR描述已同步更新至m58—m62，文件数120。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58：7张完成本轮修订。
- m59：7张完成审查，6张修订、1张暂不修改。
- m60：7张完成本轮修订。
- m61：7张完成本轮修订。
- m62：7张完成本轮修订。
- 以上35张仅完成专项审查，不代表教育学库全库验收。
- 下一项按目录顺序继续m63；先核对目录元数据与七张Skill清单。


## 32. 2026-12-26 m63 Siemens连通主义论文七卡审计

### 本轮范围
- 教育学库m63，7张Skill全部回读。
- 来源锁定为George Siemens, “Connectivism: A Learning Theory for the Digital Age,” International Journal of Instructional Technology and Distance Learning, 2(1), January 2005, pp.3–9；作者于2004年12月先行发布在线版本。

### 主要发现与修订
- 原文确实包含know-where、自组织、弱连接、八项原则及“pipe is more important than content”管道隐喻；原文页码已分别映射到p.4、p.6、pp.6–7、pp.7–8和p.9。
- m63-connectivism-boundary-guard：改为蒸馏者批判扩展；认知负荷、数字不平等和技能练习边界不再归给Siemens。
- m63-decision-trace：第8项原则保留；决策日志、理由留痕和事后校准标为蒸馏者工具；允许暂定判断和延迟决定。
- m63-know-where-three-step：know-where是原文概念；“定位—判真—维持”、来源核验标准及时间阈值标为蒸馏者扩展。
- m63-network-lens：连接专门化信息源与知识可存在于非人类设备有原文依据；“节点＋连接”最小单位和装/连判别标为个人知识管理综合。
- m63-pipeline-audit：原文支持多样性、时效性和管道隐喻；“多元—更新—过滤”三因素模型标为蒸馏者工具。
- m63-self-org-condition-design：原文支持自组织与开放系统；“源—任务—汇聚”是蒸馏者课程设计框架；CCK08明确标为2008年后续实践，不再伪装成2005论文案例。
- m63-weak-tie-bridge：原文讨论弱连接桥接；Granovetter 1973为外部社会学来源；强弱连接分工、桥图和每领域三篇文献标为蒸馏者综合。
- 更新catalog、README、SKILL-INDEX的论文书目信息；审计报告追加第72节。
- 未删除卡片；七张全部完成本轮修订。

### 分支与PR状态
- 最新分支head：779896bc0f918f4483e4d897923488629b73ca2c。
- 相对main：ahead 418、behind 1，diverged。
- 差异文件127个：124张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；描述已同步更新至m58—m63，文件数127。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58—m63六个材料组的专项审计已完成；其中m59七张完成审查、六张修订、一张暂不修改。
- 共42张Skill完成本轮专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m64，先核对书名、版本与七张Skill清单。


## 33. 2026-12-26 m64井上哲次郎《教育ト宗教ノ衝突》七卡审计

### 本轮范围
- 教育学库m64，7张Skill全部回读。
- 书目核对：1893年4月初版、同月增补2版、同年5月再版及1902年第4版均有NDL记录。
- 当前SY.md未在仓库或资料库中找到，且Skill未标明采用哪一版；本轮不能完成原文逐字校勘和原书页码映射。

### 主要发现与修订
- m64-axiom-audit：把论证起点视为解析稿重建；将反转公理改为前提敏感性测试，取消“结论崩塌即证明不是分析”的逻辑错误。
- m64-binary-pressure-test：取消强制改为连续谱，改为先检验互斥/穷尽，再按问题结构选择第三位置、矩阵、多类型分类或连续谱。
- m64-case-representativeness：纠正“全书只用一个样本”的简化；区分内村事件、其他案例与教义论证；“两个J”仅作外部双重忠诚材料，不等于接受特定奉读仪式。
- m64-freedom-bisection：补入明治宪法第28条真实限制条件；区分宪法、解析者对井上论证的重建和1899年后续训令。
- m64-institutional-echo：将1893文本与1899訓令第12号限定为时间/主题对应，不推断直接因果；补充1899年10月政策调整、1900年宗教系学校制度待遇，以及1925—1927年另一著作引发的独立争议。
- m64-invented-tradition：将Hobsbawm“被发明的传统”标为后设工具；删除“150年”伪精确门槛，区分前近代延续、明治制度重组和现代叙事再诠释。
- m64-polemic-triage：取消研究/檄文二分；四栏表、三把钥匙、九步流程明确为解析稿/蒸馏者工具；未找到“引证不确”作者自评的可靠原始出处，移出证据链。
- 目录、README、SKILL-INDEX补充初版、增补2版、再版和第4版书目信息；审计报告追加第73节。
- 未删除卡片；7张完成专项逻辑和历史背景修订。原文逐字校勘仍待SY.md及指定底本。

### 分支与PR状态
- 最新分支head：f6b2ae43685c7f7027cdd8ad540ee34eb5adf3fb。
- 相对main：ahead 455、behind 1，diverged。
- 差异文件134个：131张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；描述已同步更新至m58—m64，文件数134。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58—m64七个材料组均已完成专项审计；m59为7张完成审查、6张修订、1张暂不修改。
- 共49张Skill完成本轮专项审计；教育学库仍未完成全库验收。
- m64暂列“专项审计完成、原文逐字校勘待补”，不能视为原著全文验收。
- 下一项按目录顺序继续m65，先核对书名、版本与七张Skill清单。


## 34. 2026-12-26 m65《The Sovereign Child》七卡审计

### 本轮范围
- 教育学库m65，7张Skill全部回读。
- 版本锁定：Aaron Stupple with Logan Chipkin, *The Sovereign Child: How a Forgotten Philosophy Can Liberate Kids and Their Parents*, Conjecture Institute, 2025-01-13；平装ISBN 9781544547978，电子版ISBN 9781544547985。
- 直接核对官方PDF章节与页码。第10章明确说明建议来自认识论而非实证研究；前言声明不存在唯一最佳育儿方式，并声明不构成医疗或精神医学建议。

### 主要发现与修订
- m65-knowledge-sovereignty-lens：将“知识主权”明确为蒸馏者命名；强调外部信息、解释、示范和反馈仍可支持学习，强制接受不能保证理解。
- m65-opt-out-legitimacy：补充作者对“规则”的特殊定义——儿童无法退出的规则；区分自愿制度、家庭边界与基本照护义务；退出是自愿性检查条件，不是完整法律合法性标准。
- m65-rule-reflexivity-audit：保留作者“Foul Four”四类概念分类；限定于儿童无法退出的强制规则；“两类风险触发复查”标为蒸馏者阈值，不自动废除。
- m65-scarcity-disenchantment：纠正棒棒糖与冰淇淋案例：冰淇淋是五岁孩子连续数月几乎只吃的家庭轶事，不是一个月实验；棒棒糖原文没有“几天后疯抢消退”的实验过程；删除把内感受器校准归给作者的说法。明确不用于成瘾、进食障碍、营养/代谢疾病、药物酒精尼古丁及真实资源匮乏。
- m65-third-space-blast：原书是“第三选项”，第三空间为蒸馏者命名；取消所有二分都能消解、双赢必然出现的推断。
- m65-voluntary-indicator：把“one of the best indicators”从“唯一指标”纠正为“一项重要线索”；行为改变不能直接证明理解未发生。
- m65-win-win-solver：原书第5章称四步问题解决过程并否认固定算法；可访问PDF文本只清楚标出三个编号步骤；Skill八检查点明确为蒸馏者扩展，不再归为作者八步法。
- 更新catalog、README、SKILL-INDEX书目信息；审计报告追加第74节。
- 未删除卡片；七张全部完成本轮修订。

### 分支与PR状态
- 最新分支head：c55232ae025e5bd42e20bd9d1b1c27d86f5a0f1e。
- 相对main：ahead 506、behind 1，diverged。
- 差异文件141个：138张Skill及catalog.json、SKILL-INDEX.md、README.md。
- PR #1仍Open、Draft、未合并；描述已同步更新至m58—m65，文件数141。
- 最新head workflow runs=0，combined status entries=0；无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m58—m65八个材料组均已完成专项审计；m59为7张完成审查、6张修订、1张暂不修改。
- 共56张Skill完成本轮专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m66，先核对书名、版本与七张Skill清单。


## 35. 2026-12-26 m66 Giroux《教师作为知识分子》七卡审计

### 本轮范围与书目核对
- 教育学库m66，7张Skill全部回读并修订：counter-memory、critical-possibility-gate、hidden-curriculum-reader、language-audit、transformative-intellectual、two-languages、voice-resistance-lens。
- 书目核对：Henry A. Giroux, *Teachers as Intellectuals: Toward a Critical Pedagogy of Learning*, Bergin & Garvey, 1988；平装ISBN 9780897891561，精装ISBN 9780897891578。出版社目录确认相关章节包括第4章“Social Education in the Classroom: The Dynamics of the Hidden Curriculum”、第6章“Literacy, Writing, and the Politics of Voice”、第11章“Teaching, Intellectual Work, and Education as Cultural Politics: Teachers as Transformative Intellectuals”、第15章“Toward a Language of Critique and Possibility”。
- 2024新版另有作者新导言；当前Skill未注明底本。Library与当前仓库分支均未找到其所引用的SY.md，因此原文逐页校勘、具体段落定位及译文版本核对暂缓。

### 主要发现与修订
- 七张卡片均存在把解析稿内部“第一节/第二节/第三节/第四节/第六节/第七节、J9、五项动作”等结构误写成原书章节或作者固定方法的风险；已删除或标明这些是蒸馏者的操作化，不能作为原著结构证据。
- m66-counter-memory：反记忆未见于出版社目录作为独立章节或方法；改标为蒸馏者的历史溯源综合，福柯直接借用关系待原文核验；取消“消失多因利益受损”的预设。
- m66-critical-possibility-gate：第15章可确认批判与可能的主题；第一步、成本核算、指标、停止条件均标为蒸馏者工具，不再归于吉鲁原书。
- m66-hidden-curriculum-reader：定位至第4章；删除“隐性课程比课表更能塑造人”等无条件强断言，要求观察证据支持推论。
- m66-language-audit：定位至第1—2章及第15章；关键词表、主语检查、反面读法和五项流程均标为蒸馏者工具，取消“出现十次以上”伪精确门槛。
- m66-transformative-intellectual：定位至第11章；三重身份/三问自检标为蒸馏者综合，补充身份认同不能自动扩大实际判断权；删除无来源的“美国男性经验”定论。
- m66-two-languages：定位至第15章；双语言主题保留，固定交替格式、“每条批判必须第一步”及“三十余年感召力”等未证实断言已修订。
- m66-voice-resistance-lens：定位至第6章及全书文化政治相关讨论；区分声音、表达机会与表达合法性；明确抵抗不能一概浪漫化，需与冲突、伤害和破坏行为区分。
- 七张卡片V1原文核验统一标记“暂缓”；V2迁移适用性与V3方法识别保留为蒸馏层检查。来源文件字段已注明SY.md当前未找到。
- 更新catalog.json、README.md、SKILL-INDEX.md书目信息；未删除卡片。

### 分支与PR状态
- 最新分支head：b7fc88c16f42668473c5a9062e9c2a397545b7da。
- 相对main：ahead 530、behind 1，diverged。
- 差异文件148个；最新head workflow runs=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步PR描述。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m66：七张完成逻辑、概念边界、书目与目录层专项修订；原文逐页核验未完成，不能标记为原著内容验收通过。
- m58—m66九个材料组累计63张Skill完成专项审计；教育学库尚未完成全库验收。
- 下一项按目录顺序继续m67，先核对书名、版本与七张Skill清单。


## 36. 2026-12-26 m67 Wellman《构建心智》七卡审计

### 本轮范围与书目核对
- 教育学库m67，7张Skill全部回读并修订：concept-vs-performance、cultural-calibration、five-task-scale、language-scaffold、level-ladder、theory-of-mind-window、theory-theory-lens。
- 书目核对：Henry M. Wellman, *Making Minds: How Theory of Mind Develops*, Oxford University Press, 2014；纸本ISBN 9780199334919，在线版ISBN 9780190207472。出版社目录确认全书14章，相关主题包括第2章学前信念—愿望理解、第5章发展序列、第6章理论论、第7章替代解释、第12章探索/教学/证言。
- Library与当前仓库分支均未找到原卡引用的Y.md，原书具体中文译本及底本未注明；因此原文逐页核验暂缓。外部研究文献可独立核验，不替代原书校勘。

### 主要发现与修订
- 七张卡片均把蒸馏稿内部“2.2、4.3、7.5”等节号误作原书结构；已清理无法核验的内部锚点，并按出版社实际目录重设source_chapter。
- m67-concept-vs-performance：五/六步流程明确标为蒸馏者工具；修正把任务改良后的表现变化当作概念革命/任务假象二分裁决的逻辑，纳入语言、记忆、执行功能、熟悉度和任务条件；2001元分析的解释范围限定为178项研究、年龄/国家/任务因素共同解释表现差异。
- m67-cultural-calibration：纠正“顺序普适、速度有异”的过度概括。Wellman等（2006）140名北京儿童与135名美国/澳大利亚英语儿童研究显示共同趋势与社会文化差异并存；Fang等（2009）纵向研究发现中国样本DD→KA→DB→FB→HE，美国样本DD→DB→KA→FB→HE，DB与KA次序互换。
- m67-five-task-scale：核实Wellman与Liu（2004）先测试7项候选任务，再以Guttman/Rasch分析保留5项：不同愿望、不同信念、知识获取、内容错误信念、隐藏情绪；删除“全球最广”“稳定个体发展曲线”及未核实授权限制等过度说法，明确不等于临床/全面诊断。
- m67-language-scaffold：将“自然实验”改为对照性研究；纳入Schick等（2007）聋童语言研究，区分语言可及性、词汇、补语句理解和家庭互动；纳入Wellman与Peterson（2013）43名聋童思维气泡训练研究，限定为特定样本与方案，删除普遍追平推断。
- m67-level-ladder：将“本体升级”标为蒸馏者标签；不把五任务量表等同于愿望—信念—解释性三阶段，也不把6—8岁写成固定阶段门槛。
- m67-theory-of-mind-window：将错误信念任务限定为心理理论的一项重要探针；通过/失败均不能单独裁定完整心理理论能力，加入语言、记忆、抑制控制和任务设计的解释边界。
- m67-theory-theory-lens：将“实体—原则—解释”标为蒸馏者检查表；将理论论定位为Wellman主张的解释框架之一，不写成已排除模块论、模拟论或社会学习解释的定论。
- 七张V1原文核验统一暂缓；V2迁移适用性与V3方法识别保留为蒸馏层检查。更新catalog、README、SKILL-INDEX书目信息；未删除卡片。

### 分支与PR状态
- 最新分支head：a5e06ae7020b7b112ea7e6a907884f146f0f6455。
- 相对main：ahead 568、behind 1，diverged。
- 差异文件155个；最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步m67审计说明。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m67：七张完成书目、逻辑、测量学边界和外部研究证据专项修订；原书逐页核验待Y.md与指定底本补齐，不能标记为原著内容验收通过。
- m58—m67十个材料组累计70张Skill完成专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m68，先核对书名、版本与七张Skill清单。


## 37. 2026-12-26 m68 Giroux批判教育学跨书七卡审计

### 本轮范围与书目核对
- 教育学库m68，7张Skill全部回读并修订：border-crossing-pedagogy、educated-hope、hidden-curriculum-lens、ideological-critique、knowledge-politics-audit、resistance-reading、transformative-intellectual。
- 关键发现：m68不是单一本《批判教育学》的七卡，而是至少四部著作与相关论文的跨书蒸馏。已纠正catalog、README、SKILL-INDEX，将其标记为“吉鲁批判教育学跨书蒸馏”。
- 主要书目及章节定位：
  - *Theory and Resistance in Education: A Pedagogy for the Opposition*（1983；2001年第2版，ISBN 9780897897969；中文《教育中的理论与抵制》，教育科学出版社2016，ISBN 9787504198730）：导言“Educated Hope, Public Pedagogy and the Politics of Resistance”；第3章隐藏课程；第4章“Reproduction, Resistance, and Accommodation”；第5章“Resistance and Critical Pedagogy”；第6章“Ideology, Culture, and Schooling”。
  - *Teachers as Intellectuals: Toward a Critical Pedagogy of Learning*（1988；中文《教师作为知识分子：迈向批判教育学》，教育科学出版社2008，ISBN 9787504139313）：第11章“Teachers as Transformative Intellectuals”。
  - *Border Crossings: Cultural Workers and the Politics of Education*（1992；中文《跨越边界：文化工作者与教育政治学》，华东师范大学出版社2002，ISBN 7561730349），并关联1991年border pedagogy论文。
  - *On Critical Pedagogy*（2011；2020年第2版）：第5章“Higher Education and the Politics and Pedagogy of Educated Hope”。
  - 隐藏课程概念另有Giroux与Penna 1981年“Social Education in the Classroom: The Dynamics of the Hidden Curriculum”论文来源；Willis《Learning to Labour》（1977）是抵抗分析的外部民族志案例。
- Library与当前仓库分支均未找到原标注《批判教育学》.md，且无法确定蒸馏时具体采用的中文版本/底本；原文逐页核验暂缓。

### 主要发现与修订
- 七张原先把不同著作的概念、章节和蒸馏者自建模型统称为单一《批判教育学》来源；已改为逐卡列出跨书出处和可确认章节。
- 删除原解析稿内部“三.3、四.1、M1/M2、S1/S2、F1”等编号，避免误认成原著目录或作者正式模型。
- m68-border-crossing-pedagogy：以*Border Crossings*及1991年相关论文定位；“学生经验、主导知识、文化边界、对话条件”与“安全空间”明确为蒸馏者操作化；防止把边界穿越简化为同化或要求弱势学生暴露创伤。
- m68-educated-hope：以*Theory and Resistance*导言及*On Critical Pedagogy*第5章定位；“诊断—可能性—行动—联盟”四要素标为蒸馏者模型；Biesta列为外部比较视角，不再写成对Giroux的直接批评。
- m68-hidden-curriculum-lens：补明隐藏课程概念早于Giroux；以Giroux/Penna 1981论文及*Theory and Resistance*第3章定位；区分制度性后果与有意设计，删除把所有隐性效果直接归因于单一政治意图的倾向。
- m68-ideological-critique：以*Ideology, Culture, and the Process of Schooling*及*Theory and Resistance*第6章定位；“中性词→政治词→新范畴”明确为蒸馏者流程，不能仅凭标签把“违纪”改称“抵抗”。
- m68-knowledge-politics-audit：明确四维审计（知识选择、身份表征、评价标准、排除项）为蒸馏者综合；修正“所有选择都有单一受益方/有意排除”的过度推断。
- m68-resistance-reading：以*Theory and Resistance*第4、5章定位；将Willis《Learning to Labour》标为外部民族志而非Giroux亲自开展的案例；将“抵抗/逃避/自毁”由强制三选一改为竞争性解释，要求分析行动者意义与实际后果。
- m68-transformative-intellectual：以*Teachers as Intellectuals*第11章定位；四个实践维度标为蒸馏者操作化；区分专业技能训练与去技能化，删除“全书最强环节”等未经论证的评价。
- 七张V1原文核验统一暂缓；V2迁移与V3方法识别保留为蒸馏层检查。更新catalog、README、SKILL-INDEX；未删除卡片。

### 分支与PR状态
- 最新分支head：e79cac25fc766765c8349903b6139e271ae944f4。
- 相对main：ahead 593、behind 1，diverged。
- 差异文件162个；最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步m68审计说明。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m68：七张完成跨书书目重建、概念归属纠偏、蒸馏模型标注和执行边界修订；原始《批判教育学》.md未找到，逐篇原文核验待补，不能标记为原著内容验收通过。
- m58—m68十一个材料组累计77张Skill完成专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m69，先核对书名、版本与七张Skill清单。


## 38. 2026-12-26 m69 Illich《去学校化社会》七卡审计

### 本轮范围与书目核对
- 教育学库m69，7张Skill全部回读并修订：concept-reversal-audit、diagnosis-solution-gap-audit、epimethean-limit-check、hidden-curriculum-decode、institution-spectrum-lens、learning-web-design、radical-monopoly-test。
- 《去学校化社会》英文原著：Ivan Illich, *Deschooling Society* (Harper & Row, 1971)，七章结构与原始英文文本核对完成。
- 中文版本：吴康宁译《中国轻工业出版社》2017年汉英双语版，ISBN 9787518414307；另有台湾桂冠1992年《非学校化社会》，ISBN 9789575517038。原卡未注明采用哪一译本，Library及当前仓库分支均未找到SY.md；中文逐页映射待补。
- 关键书目纠偏：m69-radical-monopoly-test所用“激进垄断”术语并不见于《去学校化社会》；其直接出处是Illich *Tools for Conviviality* (Harper & Row, 1973; ISBN 9780060803087), Section III.2 “Radical Monopoly”。该卡已标为跨书综合，并将学校制度垄断分析与激进垄断概念分开。

### 主要发现与修订
- m69-concept-reversal-audit：第1章确实分析学校把过程与实质、教学与学习、年级晋升与教育、文凭与能力、流利表达与说出新内容、服务与价值混淆；五步反转清单标为蒸馏者工具，不再称为Illich的六步方法；明确去学校化不等于取消教学、学习和公共支持。
- m69-diagnosis-solution-gap-audit：原“诊断强、方案弱”“三处弱点”“先去垄断、再谈替代”等框架是审计者独立评价与建议，不是Illich的自我总结或原书方法；补充方案质量、认证、安全、经费、公平和过渡成本检查。
- m69-epimethean-limit-check：第7章的普罗米修斯/厄庇米修斯对照是伦理—文化意象，不是“全能/有限”两类固定人格；修正为期待、制造、控制与希望、关怀、人与地球关系的对照；发展援助案例标为蒸馏者迁移。
- m69-hidden-curriculum-decode：核心来源改为第1章开篇，不再错误定位第2章；原文列出多组混淆，三组分类明确为蒸馏者归并；“学校最重要产品”改为分析概括，要求证据支撑。
- m69-institution-spectrum-lens：第4章“制度光谱”“虚假的公用事业”定位确认；将convivial译为“共生性/自主协作性”，纠正“欢愉性”；说明光谱是制度类型分析，不是精确量表。
- m69-learning-web-design：第6章四类网络核对为教育物品参考服务、技能交换、同伴匹配、教育者参考服务；删除“学习不需要被生产，只需要被连接”作为原文引句的暗示；补明Illich并未否定所有有计划的教学，复杂技能在适当条件下仍可受益于指导。
- m69-radical-monopoly-test：把“激进垄断”准确归入*Tools for Conviviality*第III.2节；应用到学校属于跨书蒸馏，不再声称该术语出自《去学校化社会》第4、5章。
- 七张V1标记为“英文原著相关章节已核对；SY.md及中文逐页映射待补”；更新catalog、README、SKILL-INDEX。未删除卡片。

### 分支与PR状态
- 最新分支head：d1681eefa8206c27229b88df9dd7488fdca88740。
- 相对main：ahead 632、behind 1，diverged。
- 差异文件169个；最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步m69审计说明。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m69：七张完成英文原著章节、概念来源、术语翻译、方法归属和执行边界专项审计；中文底本映射待补，不能视为中文译本逐页验收完成。
- m58—m69十二个材料组累计84张Skill完成专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m70，先核对书名、版本与七张Skill清单。


## 39. 2026-12-26 m70 Spelke《Core Knowledge》七卡审计

### 本轮范围与书目核对
- 教育学库m70，7张Skill全部回读并修订：building-blocks-lens、combination-flexibility、cross-species-convergence、domain-specificity-check、evidence-weight-audit、five-step-discovery-loop、signature-limits-diagnosis。
- 重大书目纠正：原目录所列《核心知识：人类先天的认知结构》不是一本书名。核心来源是Elizabeth S. Spelke, “Core Knowledge,” *American Psychologist*, 55(11), 1233–1243 (2000), DOI 10.1037/0003-066X.55.11.1233。该文是获奖演讲，编辑说明注明未经同行评审。
- 补充来源：Spelke与Kinzler（2007）“Core Knowledge,” *Developmental Science*, 10(1), 89–96, DOI 10.1111/j.1467-7687.2007.00569.x；Spelke（2017）“Core Knowledge, Language, and Number,” *Language Learning and Development*, 13(2), 147–170, DOI 10.1080/15475441.2016.1263572。
- Library与当前仓库分支未找到原标注Y.md；英文论文及关键外部研究已核对，中文逐页映射待补。

### 主要发现与修订
- m70-building-blocks-lens：区分2000年文章开篇列出的四类内容（物体、人及行动、空间、数量）与正文主要展开的物体/数量系统；2007年综述另有四系统框架及可能的第五类社会伙伴系统；复杂技能的组合机制不能泛化为统一算法。
- m70-combination-flexibility：修正“只有人类能组合系统”“复杂成就从不需要新表征”等排他性说法；自然数概念的组合例子明确包括物体表征、近似数量表征与数词/计数语言；教学迁移标为蒸馏者扩展。
- m70-cross-species-convergence：跨物种比较改用论文中婴儿与恒河猴的物体/数量任务；行为相似只能支持共享表征或进化关联假设，不能单凭同一任务证明机制同源；几何再定向与Munduruku研究标为外部研究脉络。
- m70-domain-specificity-check：领域特异性解释为程度性、任务特异与相对封装，不写成各系统绝不互动；纠正Fodor模块论不等于“所有认知全先天”。
- m70-evidence-weight-audit：纠正重大事实错误——Simon、Hespos与Rochat（1995）并未推翻Wynn（1992），而是复制并支持婴儿数量表征解释；Carey与Xu（2001）讨论物体表征/object files，不是算术效应消失的反证；Leibovich等（2017）才是数量特异性与连续量解释的重要外部批评。补充2000年文章未经同行评审的编辑说明，并按多方法、刺激控制与推论强度重新评价证据。
- m70-five-step-discovery-loop：五步研究清单明确标为蒸馏者工作流，不是Spelke原文方法；“越早出现越先天”改为多证据假设，跨物种相似不直接等于机制同源。
- m70-signature-limits-diagnosis：“signature limits”标为蒸馏者对“characteristic limits of domain and task specificity”的命名；任务失败不能证明系统缺席，更不能单独诊断学生缺少先天建构块。
- 更新catalog、README、SKILL-INDEX，将m70来源改为2000年论文而非图书；未删除卡片。

### 分支与PR状态
- 最新分支head：1c48ea454c71bc0dcd5e7cd7e04df9691fcdd9e3。
- 相对main：ahead 649、behind 1，diverged。
- 差异文件176个；最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步m70审计说明。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m70：七张完成书目类型纠正、英文原文核验、外部研究归属纠偏及证据强度修订；中文译文逐页映射待补。
- m58—m70十三个材料组累计91张Skill完成专项审计；教育学库仍未完成全库验收。
- m71已完成七卡专项审计与第一轮整改；尚未完成原标注MD原文逐页校勘及独立复核。下一项按目录顺序继续m72，先核对来源题名、版本与七张Skill清单。


## 40. 2026-12-26 m71 佐藤学《学习革命：教室与学校的未来形象》七卡审计

### 本轮范围与来源核对
- 教育学库m71，七张Skill全部读取：exploratory-dialogue、gradual-reform-path、shared-challenging-design、tech-amplifier-law、three-principles-lens、three-subsystems-lens、vision-leadership。
- 书目核对：佐藤学《教室と学校の未来へ―学びのイノベーション》（小学馆，2023，ISBN 9784098402311）；中文译本《学习革命：教室与学校的未来形象》（徐国兴、于莉莉译，华东师范大学出版社，2025，ISBN 9787576057096）。中文目录确认18章，相关章节定位与卡片主体基本对应。
- 原标注《学习革命：教室与学校的未来形象》.md未在当前仓库分支或Library定位；七卡V1原文逐页核验未完成。书目与目录核对不能替代原文段落校勘。

### 主要发现
- 多张卡片将蒸馏者构造的乡镇中学案例、改革流程和预期成效写成近似真实学校案例或实证结果，存在虚构证据链风险。
- 将第4章冲绳—北海道跨地域实践直接解释为“全国最大规模证据链”或证明改革“不依赖资源条件”，推论越界；第4章案例不能单独验证第3、5章的探究对话机制。
- 三个学习转型方向（教师中心→学习者中心、理解导向→探究导向、个体学习→协同学习）与学习共同体三大哲学（公共性、民主主义、卓越性）必须明确区分；已在three-principles-lens补充边界。
- 三子系统（学生学习、教师同僚协作、家长/社区参与）属于蒸馏者结构化归纳，不应误称作者正式提出的固定系统模型。
- “技术放大文化”只能作为条件性分析假设，不能当作普遍定律；原卡存在残缺括号引用，已修复。
- 原卡“作者盲点”“作者自我追问”等标题和Q1/Q5/Q6、8.x内部标号可能把蒸馏者评论误作作者原文；已统一改为蒸馏者风险提示/审计者评注，并标明内部标号非原著页码。

### 已完成的第一轮整改
- 七张Skill全部在独立整改分支中修订，未修改main。
- 将乡镇中学案例明确标注为蒸馏者构造示例，移除或弱化无来源的三年效果、教师留任、家长信任、学校推广等实证性表述。
- 将跨地域案例的结论限制在其可支持的范围，不再声称资源条件不重要或构成最大规模证据链。
- 明确三种学习转型方向与三大哲学的概念区别。
- 将技术放大文化从“定律”限定为条件性假设，并清除残缺引用。
- 将“作者警告/作者盲点”改为蒸馏者风险提示/审计者评注；清除把内部Q编号、8.x标号当作原著页码或作者自述的暗示。

### 当前分支与PR
- 教育学整改分支：audit-remediation/conflict-0003-2026-12-25。
- 本轮读取PR #1最新head：beda0da3d1ee287b030f9b0fe8e86fc4c26a3ae7；base SHA：00b14f882e462fe1db7ff41ed91cd27d3267a4df。
- 分支相对main：ahead 694、behind 1，diverged；比较接口返回的文件差异包含m71七张卡及此前整改文件。
- PR #1仍Open、Draft、未合并；changed_files=183。最新head combined status为空，无CI结果。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m71：七张完成书目/目录层核对、概念边界审计和第一轮修订；整改后已逐卡复读，确认本轮修改落实；原标注MD缺失，逐页来源校验与独立审阅仍待完成，故m71组判定为“修改/待核”，不验收通过。
- m58—m71十四个材料组累计98张Skill完成专项审计；这不等于教育学库全库审计完成。
- 下一项：按目录顺序审计m72，教育学库仍为当前唯一工作对象。


## 40. 2026-12-26 m71 佐藤学《学习革命：教室与学校的未来形象》七卡审计

### 本轮范围与书目核对
- 教育学库m71，7张Skill全部回读并修订：exploratory-dialogue、gradual-reform-path、shared-challenging-design、tech-amplifier-law、three-principles-lens、three-subsystems-lens、vision-leadership。
- 原著核对：佐藤学，*教室と学校の未来へ―学びのイノベーション*（小学馆，2023，ISBN 9784098402311）；中文译本《学习革命：教室与学校的未来形象》（徐国兴、于莉莉译，华东师范大学出版社，2025，ISBN 9787576057096）。
- 中文目录确认实际章节映射：第3章倾听关系、探究与协同；第5章探究对话；第9、16章ICT；第11—15章21世纪型学习、关系、小组学习、共有与挑战学习、真实性学习；第1、2、6、7、8章学校改革、指南、魅力型学校、愿景设计和地区联合。
- Library与当前仓库分支未找到原标注《学习革命：教室与学校的未来形象》.md；书目和目录已核对，原文逐页核验待补。

### 主要发现与修订
- 七张原来大量使用“4.2、2.2、九.1、六·九步闭环”等解析稿内部编号；已按2023年日文原著/2025年中文译本的真实章节重新映射。
- m71-exploratory-dialogue：将“探索性对话”统一为原书章节术语“探究对话”；将倾听—追问—共同检验标为课堂操作化，避免把同伴讲解和分工合作一概否定；教师等待秒数标为本卡练习建议。
- m71-gradual-reform-path：三层路径“理念共识—课堂实践—学校文化”及九步闭环明确为蒸馏者综合，不是作者正式不可逆算法；删除未经核实的“三年文化形成”“三年升学率提升”等结果数据，以及无来源的“日本国内批评”概括。
- m71-shared-challenging-design：映射第14章，并参照第5、13章；“双螺旋”和双轴表为蒸馏者工具；删除未给文献来源的“协作学习元分析不稳定”断言；把低认知任务与探究对话关系改为概率性判断。
- m71-tech-amplifier-law：改称“技术放大器视角”，不称自然定律；技术效果取决于教学设计、课堂关系和学习文化，AI平台/算法治理属于本卡当代迁移。
- m71-three-principles-lens：三维观察（教师支持、任务目的、学习组织）标为蒸馏者综合，不再声称佐藤学明确提出完全相同的固定三原理；从二选一判型改为连续维度观察。
- m71-three-subsystems-lens：学生学习、教师同僚协作、社会参与三层结构标为本卡归纳；将“单层改革必被拖回”改为可能受其他层面的配套条件制约。
- m71-vision-leadership：将第2章“指南针”、第7章愿景设计与第8章地区联合准确映射；领导力包括专业支持和目标共有，不再简化成“不要指导、只做共识”；“航海图”为蒸馏者比喻。
- 多个“乡镇学校三年后升学率上升/教师期待上班/家长信任”等案例没有可核查出处，已改为假设场景并删除伪实证结果。
- 七张V1标记为“书目与目录已核对、原文逐页核验待补”；更新catalog、README、SKILL-INDEX。未删除卡片。

### 分支与PR状态
- 最新分支head：beda0da3d1ee287b030f9b0fe8e86fc4c26a3ae7。
- 相对main：ahead 694、behind 1，diverged。
- 差异文件183个；最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；本轮后需同步m71审计说明。
- 未执行merge、rebase或force update。

### 当前判定与下一步
- m71：七张完成书目与真实章节映射、作者概念/蒸馏者模型区分、虚构案例清理及实施边界修订；原始中文文本文件缺失，逐页核验待补。
- m58—m71十四个材料组累计98张Skill完成专项审计；教育学库仍未完成全库验收。
- 下一项按目录顺序继续m72，先核对书名、版本与七张Skill清单。


## 41. 2026-12-26 m72—m74 教育学库连续专项审计

### m72｜佐藤学《教师花传书：专家型教师的成长》
- 书目核对：佐藤学著，陈静静译、钟启泉审校，华东师范大学出版社，2016年9月，ISBN 978-7-5675-5073-5，149页。
- 七卡：classroom-event-research、collegial-fact-culture、craft-body-practice、five-direction-learning、flower-seed-diagnosis、listening-base、positioning-awareness。
- 主要问题：解析稿内部编号（1.2、2.2、4.2、六、九、Q、8.x）被写成类似原著章节/作者自述；原文引号实际混合转述；多个课堂案例和结果未给原书页码；“五向皆空即停滞”“等待五秒”“讲台/课桌/边缘与权威/同行/主体的固定对应”等被过度绝对化；把同僚事实文化误解为完全排除专业评价。
- 第一轮修订：补充解析稿与原著证据状态说明；将案例标为解析稿案例摘要/操作化示例；将作者警告、作者盲点改为解析稿归纳/蒸馏者评注；弱化技法“不可言传”的绝对表述；五向清单改为反思线索；倾听等待时长标为练习建议；站位含义改为情境判断；同僚事实文化与正式评价区分。
- 原始蒸馏MD未在Library检索到，原书逐页核验未完成。七卡均为“修改/待核”，不验收。

### m73｜佐藤学《静悄悄的革命：课堂改变，学校就会改变》
- 版本核对：佐藤学著、李季湄译，教育科学出版社，2014年11月版，ISBN 978-7-5041-9071-0，154页；另有2003年长春出版社版本，须按实际底本区分。
- 七卡：listening-first-protocol、listening-journal-audit、moist-classroom-lens、non-evaluative-observation、relationship-rebuild-sevensteps、subjectivity-myth-audit、triple-dialogue-sequencing。
- 主要问题：解析稿编号和附录工具标号被误当原著定位；等待3秒被固定化；Rowe/Tobin研究结果缺完整文献与效果量依据；倾听日志的阈值（打断/复述比、降低50%、静默3分钟等）属蒸馏者设计；“冻结/汇聚沉默”是解释框架，不是单一可测指标；美国学区长期追踪、课堂话语占比85%/不足三成、跨学校效果等缺少数据出处；七步关系重建是蒸馏者整合，不应直接归为佐藤学原有固定模型；三重对话的时间比例与“唯一证据”表述过强。
- 第一轮修订：补充证据状态说明；案例和量化指标改为待核/示例；移除无出处统计及成效断言；等待时间改为情境化建议；倾听日志阈值改为试用规则；七步法明确为蒸馏者整合；三重对话保留为关联维度，允许情境化编排。
- 原始蒸馏MD未在Library检索到，原书逐页核验未完成。七卡均为“修改/待核”，不验收。

### m74｜何克抗、李文光《教育技术学》
- 版本线索：北京师范大学出版社，2002年初版/2009年第二版，ISBN 978-7-303-06328-4，约428—444页；当前Skill未注明实际使用版次，暂按该版本作为核对线索。2026年出现第三版书目（作者署名与版次不同），不得混用。
- 七卡：balanced-design、definition-waypoint、dual-subject-configuration、experiment-touchstone、five-category-skeleton、structure-before-tool、tech-intervention-loop。
- 主要问题：AECT94五大范畴被直接说成严格线性流程；AECT定义与何克抗2007年学科定义可能混淆；“211/111”模式缺少操作定义和实验依据；哈蒂反馈/师生关系效应量被拿来直接证明“双主结构”；Clark与Kozma论争被简化为同构；“五步闭环”被误归作者；农村实验案例的因果识别与外部效度没有足够证据。
- 第一轮修订：补充版本与来源缺口；区分AECT定义、何克抗学科定义和蒸馏者模型；明确AECT五范畴不是定义本身规定的固定线性顺序；移除哈蒂效应量对双主结构的直接验证说法；纠正Clark/Kozma论争简化；将五步闭环标为蒸馏者整合。
- 原始蒸馏MD及具体底本未在Library检索到，原书逐页核验未完成。七卡均为“修改/待核”，不验收。

### PR与分支
- 教育学整改PR #1仍Open/Draft、未合并；本轮最新head：af800a78cfbc35a5214da4f5d0a668a404339aae。
- 本轮分支内累计变更文件204个；相对main ahead/behind及CI状态需在最终整库验收前重新核对。未执行merge、rebase或force update。

### 下一项
- 按目录顺序继续m75：保尔·朗格朗《终身教育引论》，先核对版本和七张Skill。教育学库仍是当前唯一审计对象。


## 42. 2026-12-26 m75 保尔·朗格朗《终身教育引论》七卡专项审计

### 本轮范围与版本核对
- 教育学库m75，7张Skill全部回读并修订：challenge-inventory、dialogic-closure、four-forces-audit、integration-principle、learn-to-learn、multi-channel-supply、stock-flow-reframe。
- 原著核对：Paul Lengrand, *An Introduction to Lifelong Education*，Croom Helm / UNESCO Press，1975年New Enlarged Edition；该书在1970年已有同名UNESCO版本，1975年版明确标注为增订版。
- 中文版本：保尔·朗格朗《终身教育引论》，周南照、陈树清译，中国对外翻译出版公司，1985年，145页。中文目录包含第二部分第6章“与作者的谈话”，与1975年英文增订版结构吻合；但1985年版版权页/译者说明尚未取得，不能断言其直接底本就是1975年版。
- 原标注《终身教育引论》.md未在当前仓库分支或Library中找到；英文1975年增订版全文与目录可核，中文逐页校勘待补。

### 主要发现与修订
- 七张原先以解析稿内部编号（第二节、第三节、第五节、第八节、F1—F9、Q等）作为来源锚点；已改为1975年英文增订版真实章节：
  - 第一部分第1章“Challenges that face modern man”；
  - 第一部分第2章“The forces at work”；
  - 第一部分第3—5章终身教育的意义、内容/维度/目标与策略；
  - 第二部分第2章“Content and methods”；
  - 第二部分第1—5章及第一部分第6章用于多渠道教育分析；
  - 第二部分第6章“Conversation with the author”。
- m75-challenge-inventory：核对第一部分第1章列出的现代挑战；明确这些清单受1975年历史语境限制，不是永恒、穷尽的挑战分类。
- m75-four-forces-audit：核对第一部分第2章四项决定性因素：政治革命、消费者的抗争（the battle of the consumer）、发展及其问题、成人教育。四项转成推力/阻力矩阵属于蒸馏者工具，不是作者原模型。
- m75-dialogic-closure：第二部分第6章是作者访谈/问答，不是朗格朗提出的正式“对话闭合方法”；将其改为“作者对话/访谈复核”，开放对话闭环标为蒸馏者解释。
- m75-integration-principle：保留终身教育的整合原则，避免把“非实体”当作者术语；明确终身教育需要学校、工作、家庭与社会机构支撑，不能把协调既有机构绝对化为禁止新增机构。
- m75-learn-to-learn：依据第二部分第2章，区分“学会学习”口号与作者列出的反思、组织工作、分析/综合、对话和团队合作等能力。
- m75-multi-channel-supply：多渠道图式明确为跨章节蒸馏者综合，不归为作者正式命名的渠道分类。
- m75-stock-flow-reframe：“存量—流量”明确为蒸馏者借用的经济学比喻；原文支持的是对知识堆积/百科全书主义的批评及持续发展的强调。
- 七张V1状态统一为“1975年英文增订版原文与章节结构已核；1985年中文逐页映射待补”；未删除卡片。

### 分支与PR状态
- 最新教育学整改分支head：d696758a6978360ad338a3dbb2ae99bd510411be。
- 相对main：ahead 874、behind 1，diverged；差异文件274个。
- 最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；未执行merge、rebase或force update。

### 当前判定与下一步
- m75：七张完成版本线索核对、英文增订版章节映射、作者观点与蒸馏者模型区分及第一轮修订；1985年中文译本逐页校勘仍待补。状态为“修改/待核”，不验收通过。
- m76七卡已完成第一轮及二次复核，五张Skill完成补充修订，两张复读未发现需新增修改。中文原书逐页校勘、实际蒸馏底本和原始MD仍待补，状态为“修改/待核”，不验收通过。
- m77七卡已完成第一轮来源核对、概念边界整改和复读；原始蒸馏MD、实际底本及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m78七卡已完成第一轮来源核对、概念边界整改和复读；原始蒸馏MD及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m79《学会关心》七卡因P0级来源错配已全部删除；catalog保留书目但技能数置0，待基于真实底本重审。
- m80七卡已完成第一轮来源核对、术语边界整改和复读；原始蒸馏MD及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m81七卡已完成第一轮来源核对、版本边界与理论归属整改；原始蒸馏MD、具体俄文底本及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m82七卡已完成第一轮来源核对、编者选编边界与概念归属整改；原始蒸馏MD及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m83原七卡中的five-six-window因核心年龄比较缺乏可核验原著来源已删除；其余六卡书目及案例边界已整改，原始MD和页码仍待补，状态为“修改/待核”。
- m84七卡已完成章节映射与理论边界整改；原始蒸馏MD及中文页码仍待补，状态为“修改/待核”，不验收通过。
- m85七卡已完成复合来源边界、样本区分、评分手册、跨文化综述和章节页码整改；原始蒸馏MD仍待补，状态为“修改/待核”，不验收通过。
- m86七卡已完成来源归属、Rest模型边界、评分手册、阶段6和可修正性框架整改；原始蒸馏MD仍待补，状态为“修改/待核”，不验收通过。
- m87七卡已完成Hermann Horn选编身份、1991/2021两种译本、章节映射与蒸馏者工具边界整改；原始蒸馏MD及2021译本德文底本仍待补，状态为“修改/待核”。
- m88七卡已完成Hebb原文机制边界、Lashley归因、双痕迹措辞、共激活方向性和后续证据边界整改；中文译本与原始蒸馏MD仍待补，状态为“修改/待核”。
- m89七卡已完成1964年文集性质、两种中文译本及1953/1958/1960/1971概念来源拆分；原始蒸馏MD与实际底本仍待补，状态为“修改/待核”。
- 下一项按目录顺序继续m90：涂尔干《教育思想的演进》《教育与社会学》等多源整合。
- 当前工作对象仍为教育学库；15个学科库的整体审计尚未完成。


## 43. 2026-12-26 m76 保罗·弗莱雷《被压迫者教育学》七卡专项审计

### 本轮范围与版本核对
- m76七张Skill全部回读并修订：banking-diagnostic、consciousness-ladder、dialogue-five-conditions、domination-compass、liberation-nine-step、praxis-spiral、thematic-investigation。
- 原著版本线索：Paulo Freire, *Pedagogy of the Oppressed*，葡萄牙语原著1968年、英语版1970年；英语30周年纪念版由Continuum于2000年出版，Myra Bergman Ramos英译，ISBN 9780826412768。
- 中文版本：顾建新、赵友华、何曙荣译《被压迫者教育学》，华东师范大学出版社2001年30周年纪念版，133页，ISBN 7-5617-2792-5（对应978-7-5617-2792-8）；另有2014年修订版，ISBN 9787567516281，正文177页。实际蒸馏底本未确认。
- Library与当前分支未找到原标注《被压迫者教育学》@.md；英文版章节结构可核，中文原书逐页校勘待补。

### 主要发现与修订
- banking-diagnostic：依据第2章“储蓄式教育”与问题提出式教育的对照；十项师生关系特征来自原著，勾选式诊断表及跨场景迁移是蒸馏者工具；明确不能把所有讲授都等同于储蓄式教育。
- consciousness-ladder：发现重要跨书归属问题。魔幻/非通达、朴素通达、批判通达意识的三分主要来自Freire早期著作*Education for Critical Consciousness*（1973），不是《被压迫者教育学》中的正式三阶段模型；本卡已改为跨文本意识层次对照。该卡不能作为m76单书原著方法的证据。
- dialogue-five-conditions：第3章明确讨论爱、谦逊、对人的信念、希望与批判性思维五项对话条件；五项检查表为蒸馏者操作化。尊重拒绝和权力差异列为本卡补充伦理边界，不伪装成作者第六条件。
- domination-compass：第4章四种反对话行动核对为征服、分而治之、操纵、文化侵略；罗盘、行动配对和职场迁移均标为蒸馏者工具。
- liberation-nine-step：九步闭环明确为跨第1—4章的蒸馏者重建，不是弗莱雷原著提出的固定九步法；家庭/组织场景标为迁移示例。
- praxis-spiral：第3章反思与行动构成praxis的核心得到保留；“螺旋”图式、质量判据和应用流程标为蒸馏者操作化，并修正与跨文本意识层次框架的关系。
- thematic-investigation：依据第3章“对话与教育项目内容的寻找”、生成主题、主题调查方法与调查阶段；五步清单及生成词/情境数量阈值标为蒸馏者练习工具。
- Angicos历史案例纠偏：将“Angus”拼写改为“Angicos”；相关项目史记录380人开始课程、40小时课程后约300人被评为具备识读能力。该数字作为外部历史资料，不再充当本书方法的独立效果验证，也不将项目说成九步法的原著案例。
- 七张V1状态统一为“版本与章节来源已核，中文页码/原始MD待补”；未删除卡片。

### 分支与PR状态
- 最新教育学整改PR head：e83a13aeb8ab8d94d738a103954485bfdd50616c。
- 相对main：ahead 1487、behind 1，diverged；PR changed_files=428（425张Skill路径+3个目录文件），文件列表一致。
- 最新head workflow runs=0，combined status entries=0，无CI结果。
- PR #1仍Open、Draft、未合并；未执行merge、rebase或force update。

### 当前判定与下一步
- m76：七张完成版本线索核对、章节映射、跨书归属纠正和第一轮修订；中文原书逐页校勘及实际蒸馏底本仍待补。状态为“修改/待核”，不验收通过。
- 下一项按目录顺序继续m77：克努德·伊列雷斯《我们如何学习》。
- 当前工作对象仍为教育学库；15个学科库的整体审计尚未完成。


## 44. 2026-12-26 m76二次复核
- 七张Skill已回读；五张完成补充修订，两张复读未发现需新增文字修改。
- consciousness-ladder已校正为半非通达、朴素通达、批判通达意识；魔幻解释不是独立阶段，也会部分出现在朴素通达状态。该概念框架主要来自*Education for Critical Consciousness*，不作个人诊断量表。
- Angicos项目史数字精确限定：380人参加，首个识字课使用“belota”；项目结束评估记载300人被认定具备识读能力，识字测试70%、政治化测试87%。第40小时活动与项目结束评估分别记录，不再写成“40小时后300人全部达标”。
- banking诊断表移除无来源夸大；对话五条件不机械评分；主题调查不设统一生成词/情境数量门槛；九步闭环明确为蒸馏者整合。
- m76仍“修改/待核”，中文页码、实际蒸馏底本及原始MD待补。
- PR #1 Open/Draft，未合并；head 62ee4e857a0be7faaea29d68a52fca72d41d0737；ahead 972 / behind 1；330项变更；无CI。
- 下一项：m77《我们如何学习》。


## 2026-12-26 m77二次状态记录
- 七张Skill均已复读与修订；核心问题包括学习障碍三分类错配、Kolb模型归属、四种学习类型的非阶梯性质、九步闭环的蒸馏者身份、非学习延迟测量的证据边界、默会知识与无意识学习的区分、激励维度术语校准。
- 2010/2014/2021中文版本及2007/2017英文版本书目信息已交叉核对；实际底本和原始蒸馏MD仍未定位。
- m77状态：修改/待核，不验收通过。
- 最新观测PR head：584a7963340daae60b7c89373aff3eb88bb5caff；ahead 1013 / behind 1；REST changed_files=345，文件列表工具返回348项，存在差异；无CI。
- 下一项：m78《始于家庭：关怀与社会政策》。


## 2026-12-26 m78二次状态记录
- 七张Skill已回读和修订；关怀关系三项判据、表达/推断需要并重、四维家庭审查为蒸馏者选择、倒置法为分析标签、处所与物质住房并重、关系性自我非决定论等边界已落实。
- 英文原著2002年第一版、中文2006年版书目已核；原始蒸馏MD及中文页码待补。
- m78状态：修改/待核，不验收通过。
- PR #1 Open/Draft；head cfe716f5229aa393443e975ce5d624900453e3d1；ahead 1037 / behind 1；358项变更；无CI。
- 下一项：m79《学会关心》。


## 2026-12-26 m79 P0处理记录
- 《学会关心》应对应*The Challenge to Care in Schools*（1992/2005），m79七卡章节锚点却来自*Caring*（1984/2013），属于整组来源错配。
- 七张m79 Skill已删除；catalog保留书目但skills为空，README与SKILL-INDEX同步标注0张有效Skill。
- 未转挂到*Caring*，未新建Skill；原始中文MD未找到，待真实底本重审。
- 最新PR head 52e183857fa354f3301f3987ed7723c40180166f；ahead 1062 / behind 1；372项变更；无CI。
- 下一项：m101（按教育学库目录顺序继续）。


## 2026-12-26 m80—m100 第一轮专项审计与整改

### 范围
- m80—m100共21个材料组，按每组7张计算147张；m79七张已按P0来源错配从整改分支撤下，不计入有效Skill。
- 本轮对m80—m100逐组读取Skill、核查书目/版本线索、检查作者原文与蒸馏者模型归属、检查案例证据、检查跨书概念来源，并在独立整改分支完成第一轮修订。
- Library未找到这些组对应的原始蒸馏MD；因此凡涉及逐页引文、具体案例页码、中文译本页码者，仍须待底本核验。不得把卡片内原有V1/V2/V3勾选直接视为本轮独立验证。

### 主要P0/P1发现与已做处理
- m80《思维与语言》：原“概念形成四阶段”把复合思维内部的链式复合、假概念等压缩成线性四阶段；已改为主要发展阶段及复合思维多种形式。脚手架术语属于Wood、Bruner、Ross后续发展，不是维果茨基原词；三区定位器、私语保护律等标明为蒸馏者操作化。
- m81《教育心理学》：2003年1926年单行本与2016年《维果茨基全集》第6卷不可混同；后者包含不同年代文本。ZPD不能直接归入1926年单行本；“五步翻译闭环”“官方语法”等改标为蒸馏者思想史重建。
- m82《社会中的心理》：目录书名修正为《社会中的心智：高级心理过程的发展》；补全Cole、John-Steiner、Scribner、Souberman编者信息及麻彦坤译本信息，明确这是编辑选编文集，不是维果茨基亲自编定的单一专著。双重刺激五步、三条边界、配对批判等区分为蒸馏者工具。
- m83《幼童与哲学》：中文书名修正为《哲学与幼童》（*Philosophy and the Young Child*）；五六岁与十三四岁比较不再写成严格年龄实验，成人玩伴、提问邀请、惊奇档案等操作化模型与作者论述分开。
- m84《童年哲学》：区分《哲学与幼童》与*The Philosophy of Childhood*；修正儿童权利、年龄阈值、命名优先和艺术表达等绝对化结论。
- m85—m86柯尔伯格：目录改为多源研究语料，区分1981 Vol.I、1984 Vol.II、1971/1975论文、1985公正团体章节、1987评分手册及Rest等外部研究；道德阶段诊断、+1原则与外部批评不再混作单一著作结论。
- m87雅斯贝尔斯《什么是教育》：明确*Was ist Erziehung? Ein Lesebuch*为1977年选编读本，非雅斯贝尔斯生前编定的同名专著；九步闭环、AI外包审计和“眼睛有光唯一指标”改为蒸馏者当代延伸，删除唯一指标和全量外包的绝对表述。
- m88赫布《行为的组织》：明确1949英文原著及中文底本未定；修正Hebb规则为具有方向性突触参与条件，不等同于一般共时；睡眠重放、LTP和分布式表征仅作后续比较证据，不视为对整套理论的直接证明。
- m89温尼科特：七卡在此前P0处理中已从整改分支删除，catalog保留书目但skills为空；其“独处能力”“过渡现象”“真我/假我”等章节锚点疑似来自1953、1958、1960、1971等不同论文/著作，未确认原始底本前不转挂、不重建。
- m90涂尔干：明确《教育思想的演进》源自1904—1905讲稿、1938年由哈布瓦赫与莫斯编辑出版；“有方法的社会化”归属《教育与社会学》（1922），本组标记为跨著作整合；五步谱系、四路批判等为蒸馏者模型。
- m91夸美纽斯《大教学论》：核对1657年拉丁文版及33章结构；修正卢梭“直接批判”归属，区分自然教育观；四级学制、感官直观和纪律原则的现代迁移不作普遍定律。
- m92《自驱型成长》：区分自我决定理论、非焦虑临在、压力三分法等外部理论来源；修正自主/胜任/关系三需要的表述，N.U.T.S.与决定权清单不作标准化诊断量表。
- m93 Pinar论文集：明确1994年英文论文集性质；将Sexuality从“性别”窄译风险中恢复为“性/性意识”工作译法；Currere四时刻追溯Pinar与Grumet 1976年前后来源；多项审计流程标明蒸馏者自建。
- m94 *Understanding Curriculum*：补明Pinar、Reynolds、Slattery、Taubman四位合著者及1995/2004版次；Currere源头、复杂会话、历史话语分类与蒸馏者主持工具分开。
- m95 *How People Learn*：补全National Research Council报告属性及Bransford、Brown、Cocking编者；四中心为学习环境设计视角而非每课等量清单；九步闭环为蒸馏者流程；迁移不要求“一切情境”都能应用。
- m96 Kronman《教育的终结》：补全2018中文译本书目信息；三问、倒金字塔、五步意义流程、意义窗口和三重驱逐均标为蒸馏者模型，不冒充作者原有工具。
- m97 Ericsson/Pool《刻意练习》：修正心理表征非技能全部本质、自动化仍有价值、平台期不一定仅由方法造成、适应有边界；3F和九步闭环标为蒸馏者操作化，未经核验的泳者成效数据不作为实证。
- m98 Giordan《学习的本质》：中文版本信息待补；变构模型明确为理论类比而非已证实的神经机制；抗药性案例改为变异先存、抗生素选择；知识暂时不能迁移不等于未学习。
- m99 Doll《后现代课程观》：4R作为作者理论概念保留，四问审计、百年体检等区分为蒸馏者工具；课程即复杂会话不意味着取消知识指导、目标或安全要求。
- m100 Selwyn《教育与技术》：以第三版2022为书目线索；“第二层数字鸿沟”注明Hargittai等研究来源；四层定义、五相炒作周期、三问审计标为蒸馏者操作化，禁止把历史类比当作投资/采购时点模型。

### 索引与当前状态
- catalog.json已更新m82、m83、m85、m86、m87、m88—m100等书目与来源边界；m79保留书目但0张Skill。
- README.md与SKILL-INDEX.md已按catalog.json重新生成：128册、886张有效Skill（原README的893张为过期数据）。
- m80—m100均为第一轮修改/待核，不等于独立验收通过；原始蒸馏MD缺失导致逐页核验仍未完成。
- 整改仍在教育学库独立分支PR #1，未合并；当前审计继续留在教育学库，下一项m101。


## 2026-12-26 m80二次状态记录
- 七张Skill均已复读和修订；概念形成三阶段、日常/科学概念双线、内化术语边界、语言中介、egocentric speech术语、后设脚手架概念、ZPD三区工具属性已校正。
- 2010中文译本书目及其据俄文系统翻译的线索已核；俄文具体底本版次、原始蒸馏MD与中文页码待补。
- m80状态：修改/待核，不验收通过。
- PR #1 Open/Draft；head ec8bdb7608b20f5b2a85fe3695ca23355ed23699；ahead 1078 / behind 1；372项变更；无CI。
- 下一项：m81《教育心理学》。


## 2026-12-26 m81二次状态记录
- 七张Skill均已复读和修订；五步分析框架去作者化、反射学历史地位去“官方强制”叙事、教学与发展命题跨版本区分、刺激史诊断降为应用假设、可教化范围限缩、思想演化去“多数结论被推翻”断言、版本边界校正已落实。
- 2003中文单行本与2016全集第6卷两部分的版本差异已核；原始蒸馏MD及具体俄文底本版次待补。
- m81状态：修改/待核，不验收通过。
- PR #1 Open/Draft；head 302a5ef1405bd3736145ef662c8ecee12914878e；ahead 1104 / behind 1；379项变更；无CI。
- 下一项：m82《社会中的心智：高级心理过程的发展》。


## 2026-12-26 m82二次状态记录
- 七张Skill均已复读和修订；高级心理机能两次出现的适用范围、柯勒猿实验、编者批判与原著区分、书写前史顺序、双重刺激法范围、ZPD操作化边界已校正。
- 2018中文译本及1978英文编选本书目信息已核；原始MD文件名与正式书名不一致，且未在Library定位，中文页码待补。
- m82状态：修改/待核，不验收通过。
- PR #1 Open/Draft；head 73c8bc8527aca9f06e195ebb8722261ab3b61a82；ahead 1138 / behind 1；393项变更；无CI。
- 下一项：m83《哲学与幼童》。


## 2026-12-26 m83二次状态记录
- 删除five-six-window：核心年龄比较缺乏1980年指定原著的页码与章节证据，可能与m84后期著作混淆；不自动转挂。
- 其余六张Skill保留并修订；案例区暂清空，等待实际译本和原始蒸馏MD。
- m83状态：六张修改/待核，一张删除；无卡验收通过。
- PR #1 Open/Draft；head b847f19fc8a29655ef93c3b91b8a1e42c369a43f；ahead 1211 / behind 1；414项变更；无CI。
- 下一项：m84《童年哲学》。


## 2026-12-26 m84二次状态记录
- 七张Skill均已复读和修订；童年健忘症的临床/哲学边界、皮亚杰任务测量范围、文学艺术透镜、双向解放、正名优先、年龄门槛与儿童权利主体均已去绝对化并标出蒸馏者工具。
- 英文1994版与2015中文译本书目信息及实际章节映射已核；原始MD未定位，中文页码待补。
- m84状态：七张修改/待核，无删除。
- PR #1 Open/Draft；head cc3bcb942430098c733a80f027eb80050e55b93f；ahead 1257 / behind 1；422项变更；无CI。
- 下一项：m85《道德教育的哲学》。


## 2026-12-26 m85二次状态记录
- 七张Skill已完成复合来源边界核对；纠正Just Community页码、Snarey综述统计口径，区分不同年份/样本研究与正式评分手册。
- 原始中文蒸馏MD未定位；m85状态为七张修改/待核，无删除。
- PR #1 Open/Draft；head 81129f037deb6d539f4190f4275046f831b522b9；ahead 1331 / behind 1；428项变更；无CI。
- 下一项：m86《道德发展心理学：道德阶段的本质与确证》。


## 2026-12-26 m86二次状态记录
- 七张Skill均已复读和修订；Kohlberg原著、Rest模型、Just Community、正式评分手册、外部批评和蒸馏者自建方法均已分层标注。
- 1984英文Vol.II及2004中文译本书目信息已核；原始蒸馏MD未定位。
- m86状态：七张修改/待核，无删除。
- PR #1 Open/Draft；head 12e49636cfa6003766969c3a9fb7ba484287193e；ahead 1386 / behind 1；428项变更；无CI。
- 下一项：m87《什么是教育》。


## 2026-12-26 m87二次状态记录
- 七张Skill均已复读和修订；1977年读本的Hermann Horn编选身份、两种中文译本的差异、实际章节映射、Bildung范围及九步/外包/灵魂信号等蒸馏者工具边界已校正。
- 原始蒸馏MD未定位，2021译本所据德文版次待核。
- m87状态：七张修改/待核，无删除。
- PR #1 Open/Draft；head bb47a1f8850885d8ede9004d282f25a24dd2f838；ahead 1411 / behind 1；428项变更；无CI。
- 下一项：m88《The Organization of Behavior》。


## 2026-12-26 m88二次状态记录
- 七张Skill均已复读和修订；细胞集合、相位序列、双痕迹、突触假设、知觉学习和LTP等概念的理论/证据边界已校正。
- 1949英文版书目信息已核；中文译本和原始蒸馏MD未定位。
- m88状态：七张修改/待核，无删除。
- PR #1 Open/Draft；head c4ffab5006facd63f2a588e141349c2284ddefd0；ahead 1449 / behind 1；428项变更；无CI。
- 下一项：m89《The Child, the Family and the Outside World》。


## 2026-12-26 m89二次状态记录
- 七张Skill均已复读和修订；1964年文集性质、两种中文译本、独处/过渡/抱持/真我假我等概念的原始论文来源及蒸馏者应用边界已校正。
- 原始蒸馏MD和实际使用的中文译本未定位。
- m89状态：七张修改/待核，无删除。
- PR #1 Open/Draft；head e83a13aeb8ab8d94d738a103954485bfdd50616c；ahead 1487 / behind 1；428项变更；无CI。
- 下一项：m90《教育思想的演进》及《教育与社会学》等多源整合。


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



## 2026-12-27｜最新恢复状态：m104已结项，m106已完成内部逻辑审计

- **用户确认的上一项**：m104《国际学习科学手册》11项Skill全部通过内部逻辑验收，均保留来源受限状态。DBR、DBIR、参与式设计、协作调节、群体意识工具、移动协作学习已拆分；三个本库综合框架不冒充原著作者方法。
- **当前教育学库接续**：m105目录项不存在；m106《认知天性：让学习轻而易举的心理学规律》已完成本轮内部逻辑审计；下一项m107《Radical Constructivism: A Way of Knowing and Learning》——Ernst von Glasersfeld。
- **m106状态**：7项Skill全部保留；全部完成R/I/A1/A2/E/B结构检查、相邻Skill关系检查和内部逻辑修订；内部逻辑通过，来源受限。未删除Skill。
- **m106证据边界**：2014年英文原著书目与章节目录已由出版社记录核对；2018年中文译本书目信息已由馆藏记录核对；Hall、Domingues与Cavazos（1994）棒球击球论文摘要已核。原始蒸馏MD未在Library定位；完整英文原著和完整中文译本未完成逐页校勘，故原文引句、解析稿内部节号及中文页码仍待核。
- **教育学仓库**：xiangwujx/cangjie-edu-skills；分支audit-remediation/conflict-0003-2026-12-25；本轮最后提交7353fc8dccd34bbf3f1c8021ee909814be9675ef。PR #1 Open/Draft/未合并；changed file list 539项，含m106七张Skill；最后提交无workflow runs、无combined status。
- **执行约束**：不合并PR、不rebase、不强推；来源受限不等于内部逻辑失败，也不等于原著逐页核验通过。继续逐本推进，只有必须由用户作出判断或授权时才暂停。
- **下一步唯一动作**：进入m107，先锁定1995年英文原著版本与目录，再逐张审计其7项Skill。


## 2026-12-27｜最新状态：m107完成，进入m108

- m104《国际学习科学手册》：按用户确认，11项Skill内部逻辑全部通过，来源受限状态保留。
- m106《认知天性》：7项Skill内部逻辑通过，来源受限；真实原著章节映射已修正。
- m107《Radical Constructivism》：7项Skill内部逻辑通过，来源受限；原著为Falmer Press 1995，10章；七张卡已把解析稿内部结构映射到原著真实章节，并修正作者归属、教学流程、沟通、失衡、二阶控制论与生存力边界。原始蒸馏MD未定位，完整原著其余章节和中文译本未逐页核验。
- 教育学仓库分支：audit-remediation/conflict-0003-2026-12-25；m107最后提交fae48d76a62f997bd7dfdfa8938907f8c29afc9e。PR #1 Open/Draft/未合并；changed file listing 539项；PR正文计数428与文件列表539不一致，待合并前核对。最新提交无workflow runs、无combined status。未merge、未rebase、未force update。
- 当前唯一工作对象：m108《礼记·学记》一篇。先核对原文、篇章结构和注疏传统，再逐项审计7张Skill；不把传统作者归属或现代蒸馏模型冒充原文作者方法。
- 连续执行约束：一本书未完成前不因阶段性汇报停工；来源不足则保留来源受限，不无限追查；没有必须由用户判断或授权的事项就继续推进。


## 目录编号纠正｜m110实际为《Future Wise》

- 上一版交接记录将m110误写为《Understanding by Design》，属于目录编号读取错误，已按教育学仓库catalog.json纠正。
- **当前工作对象**：David N. Perkins, Future Wise: Educating Our Children for a Changing World（Jossey-Bass, 2014）；中文译本《为未知而教，为未来而学》（浙江人民出版社，2015）。
- 七项Skill：driver-culture-handover、future-wise-lens、future-wise-nine-steps、hidden-games-reveal、lifeworthy-audit、understanding-performance、whole-game-design。
- 《Understanding by Design》不是当前m110，不在本轮审计范围。接下来按catalog.json核对m110原著与七项Skill。


## 2026-12-27｜m110完成，进入m111

- m110《Future Wise》：7项内部逻辑全部通过；source_chapter已映射实际章节，related_skills全部有效，七项保留。
- 来源归属：future-wise-lens、lifeworthy-audit直接围绕Future Wise 2014；future-wise-nine-steps为多源综合；driver-culture-handover为蒸馏者隐喻并参照2009《Making Learning Whole》；hidden-games-reveal与whole-game-design实际来自《Making Learning Whole》2009；understanding-performance组合Blythe 1998 TfU与Wiggins/McTighe 1998 UbD。以上均已明确标注，不再把跨书方法冒充Future Wise原著。
- 关键修订：Future Wise四个育人方向按原著英文核对；二次方程式为“Try This”练习，不是听证会或统计调查；生活价值审计不得否定基础读写、数理能力；全局任务允许初级版和脚手架；九步闭环明确为蒸馏者综合流程。
- 来源状态：Future Wise官方第1章节选和目录可核，未取得完整原著；2009/1998跨书来源仅完成书目、目录与框架归属核验；原始解析MD未定位。七项均保留部分核验/来源受限。
- 教育学仓库最新提交f8b9d69fead84393930c67c4fa89bf69204c6761；PR #1 Open/Draft/未合并；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **当前唯一工作对象**：m111《Mathematica: Une aventure au cœur de nous-mêmes》——David Bessis，2022年法文原著。英文2024版与中文译本仅作辅助。七项Skill按catalog.json顺序审计。
- 连续执行约束不变：本书未完成前不因阶段性汇报停工；原著不可得时明确记录来源限制；不把译本或二手资料冒充原著。



## 2026-12-27｜m111完成，进入m112

- m111《Mathematica》：七项内部逻辑全部通过，source_chapter改为2022年法文原著20章中的实际章名，related_skills全部有效。
- 版本链：2022年Seuil法文原著 → 2024年Yale英文版（Kevin Frey译）→ 2026年中文译本（版权页注明译自英文版）。英文和中文版本不替代法文原著。
- 关键修订：第15章法文原题“Même pas peur”，英文“Awe and Magic”，中文“克服恐惧”；百米赛跑类比改为真实比赛差距与夸张数学差距的双层结构；System 3定位到第11章，但法文原词尚未核验；“官方/秘密双层透镜”、五步训练程序和写作闭环均明确为蒸馏者模型或外部框架，不冒充作者固定方法。
- 来源状态：法文原著书目、20章目录和章名已核；法文正文未取得，英文译本仅作辅助，中文译本译自英文，原始解析MD未定位。七项均保留部分核验/来源受限。
- 教育学仓库最新提交8bddc12d6ea5085fef6cc6067d3afd4de7961413；PR #1 Open/Draft/未合并；changed file listing 539项；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **当前唯一工作对象**：m112《P.E.T.父母效能训练》——Thomas Gordon。按catalog.json七项Skill顺序审计，先核对英文原著版本与章节。
- 连续执行约束不变：本书未完成前不因阶段性汇报停工；原著不可得时明确记录来源限制；不把译本或二手资料冒充原著。



## 2026-12-27｜m112完成，进入m113

- m112《P.E.T.父母效能训练》：七项内部逻辑全部通过，related_skills全部有效；source_chapter映射至2000年修订版16章及附录。
- 工作底本为Thomas Gordon 2000年修订版；1970年为奠基初版，2019年50周年修订版另列。2015年中文译本目录与2000年版16章结构相符，版权页所据英文版本尚未独立核实。
- 关键来源边界：Active Listening根源于Carl Rogers，Gordon作亲子教育改编；Method III吸收John Dewey问题解决传统；Gordon创制Confrontive I-Message，其他I-Message类型有后续GTI发展；“Shifting Gears”是后期GTI命名；明确Values Collisions模型属于后期GTI材料，不倒置为2000年原著固定章节方法。
- 来源状态：2000年版书目、目录、页码及GTI官方模型说明已核；完整英文正文、1970初版全文、2015中文版权页和原始解析MD未取得。七项均保留部分核验。
- 教育学仓库最新提交55d22232ac5209ce919ecbdcc75c303c858d8b74；PR #1 Open/Draft/未合并；changed file listing 539项；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **当前唯一工作对象**：m113《Basic Principles of Curriculum and Instruction》——Ralph W. Tyler，1949年英文原著。七项Skill按catalog.json顺序审计；2014中文中英双语版仅作辅助。
- 连续执行约束不变：本书未完成前不因阶段性汇报停工；原著不可得时明确记录来源限制；不把译本或二手资料冒充原著。



## 2026-12-27｜m113完成，进入m114

- m113《Basic Principles of Curriculum and Instruction》：七项内部逻辑全部通过，related_skills全部有效；source_chapter映射至1949年英文原著五章结构。
- 原著结构：第1–4章对应四个核心课程问题，第5章讨论学校/学院教职员如何开展课程建设。2013年重印版另有Peter S. Hlebowitsh导言；2014中英双语版包含英文文本，但版权页所据具体底本尚未独立核实。
- 关键边界：双过滤、评价对照、四问循环、二维目标矩阵均明确为蒸馏者简写或可视化；目标三来源与课程组织三原则为Tyler原著明确内容。
- 来源状态：1949书目、五章结构、章名和关键小节已核；未取得1949完整原文或2014双语本文件，原始解析MD未定位。七项均保留部分核验。
- 教育学仓库最新提交27899e45b2051311f2805bc5ecac67947d1e57ca；PR #1 Open/Draft/未合并；changed file listing 539项；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **当前唯一工作对象**：m114《Values and Teaching: Working with Values in the Classroom》——Raths、Harmin、Simon，优先核对1978年英文第二版，并与1966年初版区分。七项Skill按catalog.json顺序审计。
- 连续执行约束不变：本书未完成前不因阶段性汇报停工；原著不可得时明确记录来源限制；不把译本或二手资料冒充原著。



## 2026-12-27｜m114完成，进入m115

- m114《Values and Teaching》：七项内部逻辑全部通过，related_skills全部有效；source_chapter映射到1978年第二版Part Two及可核实小节。
- 工作底本为1978年第二版（1966初版另列）；2003年中文译本版权页所据英文底本尚未确认。
- 关键修订：七项valuing criteria为原著框架；八类表现只是观察线索，不作临床诊断；value indicators覆盖多种表达/行为，不限于态度、兴趣、信念和目标；撤回未经逐页核实的中文译本漏译断言；教师澄清角色、四类追问、概念手术、程序性定义及行动复盘中的蒸馏者补充均已标明。
- 来源状态：1978书目、部分Part Two标题/小节及作者资料已核；完整英文正文、1966初版全文、2003中文译本正文和原始解析MD未取得。七项均保留部分核验。
- 教育学仓库最新提交7c5bce5508ed655d649ba8e8b7857350d065b5c0；PR #1 Open/Draft/未合并；changed file listing 539项；workflow runs=0、combined status=0。未merge、未rebase、未force update。
- **当前唯一工作对象**：m115《偉人たちのブレイクスルー勉強術》——斋藤孝，2010年日文原著。先核对日文原著版本与章节；中文2016版仅作辅助。七项Skill按catalog.json顺序审计。
- 连续执行约束不变：本书未完成前不因阶段性汇报停工；原著不可得时明确记录来源限制；不把译本或二手资料冒充原著。
