# METH-0008：证据等级、证据类型与问题适配的跨库审计

日期：2026-12-26  
分支：`audit/cross-domain-pilot-2026-12-25`  
性质：跨库方法冲突审计。抽查18张代表性Skill，涉及8个学科库；不代表全库127张含“evidence”关键词的卡均已审完。

## 1. 基线完整性

18张目标Skill与2026-12-24中央清单比对，18/18 Git Blob SHA一致。审计期间未发现目标文件被改写。

## 2. 核心判断

**不存在适用于所有学科和所有问题的单一证据排行榜。**

证据评价必须先界定要回答的问题，再判断证据类型、研究设计、来源质量、推理方式和行动后果是否匹配。

医学GRADE方法评价的是针对具体结局的整组证据确定性，考虑偏倚风险、不一致性、间接性、不精确性和发表偏倚。系统综述是证据综合方法，不因名称本身自动获得最高确定性；研究设计只是起点，仍须评价研究执行与整组证据质量。

参考：
- Cochrane Handbook, Chapter 14: https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-14
- GRADE approach overview: https://book.gradepro.org/guideline/overview-of-the-grade-approach
- CDC ACIP GRADE Handbook, Chapter 7: https://www.cdc.gov/acip-grade-handbook/hcp/chapter-7-grade-criteria-determining-certainty-of-evidence/

## 3. 18张Skill的对象与边界

| Skill | 实际对象 | 审计判断 |
|---|---|---|
| `cangjie-m004-evidence-seven-tier` | 证据形式：直觉、经验、案例、证词、专家、统计、类比 | 有用的证据形式分类；R段另加的RCT／观察研究排序属于研究设计维度，应拆开 |
| `cangjie-m021-evidence-hierarchy` | 通用证据等级排序 | 将系统综述、RCT、观察研究、专家、个人、传闻排成普遍顺序，适用范围过宽 |
| `cangjie-m030-evidence-grading` | 训诂／文本考证中的材料等级 | 按时代距离、传承链和文本性质判断，不能套用医学研究设计等级 |
| `cangjie-m136-evidence-grading` | 教育证据等级与行动权限 | 属于本地治理规则，不是通用GRADE标准 |
| `cangjie-m216-evidence-tier-select` | 临床干预选择 | 应保留临床问题与个体适配；不能把Meta分析名称直接当作质量保证 |
| `cangjie-m242-randomized-evidence-gate` | 心理／行为干预的证据门槛与行动权限 | 属于领域内决策门，不等于通用证据等级 |
| `cangjie-m257-advice-vs-evidence-grading` | 关系建议的证据分级 | A—D是分析者启发式，不是GRADE或正式医学等级 |
| `cangjie-m249-evidence-chain-five-links` | 主张—来源—方法—数据—推论 | 证据链结构卡，适合作为上位检查框架 |
| `cangjie-m249-five-step-evidence-review-graded` | 证据审查与分级的执行流程 | 与上一张是框架—执行配对，不应判为简单重复 |
| `cangjie-m188-framework-evidence-audit` | 理论框架的证据审查 | 属于理论审计，不是研究设计等级 |
| `cangjie-experiment-evidence` | 干预研究的因果证据 | RCT有优势，但须考虑伦理限制、执行质量和其他识别设计 |
| `cangjie-cohort-evidence` | 队列研究与长期风险 | 默认使用关联语言是稳妥规则；但不能把队列研究一概排除在因果推断之外 |
| `cangjie-evidence-grading-not-switch` | Fisher式P值证据强度 | 属于统计检验解释，不是一般来源等级 |
| `cangjie-evidence-strength-stratify` | Carson对毒理、流行病学、现场和实验资料的综合 | 多条证据线相互印证，不是单一排行榜 |
| `cangjie-two-evidence-china` | 文献与考古材料互证 | 关键是材料独立性、年代与传承，不是研究设计等级 |
| `cangjie-object-to-evidence` | 考古对象如何转化为证据 | 依赖出土情境、层位、年代、来源和分析方法 |
| `cangjie-mill-system-of-logic-evidence-and-disbelief` | 对命题的支持与反驳证据 | 逻辑与科学推理方法 |
| `cangjie-mill-system-of-logic-inference-and-evidence` | 从已知推至未知的推理 | 与上一张执行流程高度相似，需共享核心并保留问题差异 |

## 4. 高优先级方法冲突

### 4.1 通用证据排行榜被过度推广

目标：`cangjie-m021-evidence-hierarchy`。

当前卡把系统综述／Meta分析置于最高层，并把该等级表用于健康、农业、政策、消费和投资等不同场景。

问题：
- 系统综述的质量取决于纳入研究、偏倚控制、异质性、间接性和发表偏倚；
- Meta分析可能精确汇总一组存在严重偏倚或不适用于目标问题的研究；
- 不同问题需要不同证据设计：干预效果、罕见伤害、诊断准确性、预后、历史事实、机制解释不能共用同一顺序；
- 该卡把“随机化和控制”说成区分自然恢复与干预效果的唯一途径，过度排除自然实验、准实验及满足识别假设的观察性因果推断。

处理意见：将通用排行榜改为“问题—证据设计适配表”；保留研究设计等级，但标明它只是特定问题的起点。

### 4.2 证据形式与研究设计混在一起

目标：`cangjie-m004-evidence-seven-tier`。

七类内容包括直觉、个人经验、典型案例、证词、专家意见、统计资料和类比。这些是不同证据形式或论证资源。RCT、队列研究、观察研究则是研究设计。

不能把两者放在同一条等级轴上。统计资料可以来自随机试验，也可以来自观察研究；类比是推理方式，不是与RCT平行的研究设计。

处理意见：拆为两张表：
1. 证据形式／来源类型；
2. 研究设计与因果识别能力。

### 4.3 临床证据选择必须按问题和结局评价

目标：`cangjie-m216-evidence-tier-select`、`cangjie-experiment-evidence`、`cangjie-cohort-evidence`。

RCT通常是干预效果估计的重要设计，但：
- 诊断问题需要诊断准确性研究；
- 罕见或长期伤害可能需要大型观察研究；
- 预后问题需要纵向队列；
- 不可随机化的政策或自然事件可以采用准实验或其他观察性因果设计；
- 研究质量和目标人群适用性仍需逐项评价。

队列研究卡建议将“队列研究不能建立因果”改为：
> 队列研究本身不能自动排除混杂；若存在明确识别策略、合理控制混杂、敏感性分析及稳健性证据，可以支持因果推断。没有这些条件时，使用关联语言。

### 4.4 证据等级与行动权限不能直接等同

目标：`cangjie-m136-evidence-grading`、`cangjie-m242-randomized-evidence-gate`、`cangjie-m257-advice-vs-evidence-grading`。

三张卡都把证据等级映射为行动权限，但等级体系分别是教育治理、心理干预和关系建议的本地规则。

必须明确：
- A—D或强／中／弱不是通用GRADE；
- 证据确定性不等于行动价值；
- 行动还取决于收益、伤害、成本、可行性、公平性和实施条件；
- 高确定性证据也可能不支持立即行动；低确定性证据也可能在高风险情境中支持审慎预防。

处理意见：保留本地分级，但标明“领域内行动门”，并增加价值、风险和可行性判断。

### 4.5 文本、历史和考古证据不能按医学等级排序

目标：`cangjie-m030-evidence-grading`、`cangjie-two-evidence-china`、`cangjie-object-to-evidence`。

这三张卡处理的是来源和材料：
- 文本考证：年代、版本、作者、传承、语义语境；
- 文献与考古互证：两类材料是否独立支持同一结论；
- 考古对象：出土层位、情境、年代、来源和分析方法如何构成证据。

它们应按来源可靠性、独立性、情境完整性和推论跨度评价，不能放入RCT—队列—专家意见的研究设计等级表。

### 4.6 Fisher的P值不是通用证据等级

目标：`cangjie-evidence-grading-not-switch`。

该卡讨论P值作为反对零假设的连续证据，而非一般来源可靠性。保留其统计专属路由。需确保：
- P值不是零假设为真的概率；
- P值大小不能单独衡量效应重要性；
- 不把“非0.05即无证据”作为规则；
- Fisher的历史表述与后来的二元显著性仪式分开。

### 4.7 多条证据线汇聚不是简单加总

目标：`cangjie-evidence-strength-stratify`。

Carson的论证使用流行病学、毒理学、实验和现场观察等不同证据线。其方法价值在于不同来源的独立汇聚和机制互补，不是把所有证据按一个分数相加。

### 4.8 Mill两张证据卡存在方法近重复

目标：
- `cangjie-mill-system-of-logic-evidence-and-disbelief`
- `cangjie-mill-system-of-logic-inference-and-evidence`

两张卡的E步骤都包含定义问题、重建推理、追踪来源、列出假设、寻找反例、限定结论，操作结构高度相似。

处理意见：建立共享“证据与推理审查”核心；保留一张针对支持／反驳，一张针对从已知到未知的推论，分别锚定《逻辑体系》的不同章节。

## 5. 其他近重复关系

- `cangjie-m136-evidence-grading` 与 `cangjie-m242-randomized-evidence-gate`：都是“证据等级→行动权限”，可共享治理核心，但不能共用同一证据门槛。
- `cangjie-m021-evidence-hierarchy` 与 `cangjie-m216-evidence-tier-select`：都使用研究设计等级；前者过度通用，后者应保留临床问题适配。
- `cangjie-m249-evidence-chain-five-links` 与 `cangjie-m249-five-step-evidence-review-graded`：明确是框架与执行流程配对，保留。
- `cangjie-m004-evidence-seven-tier` 与 `cangjie-m021-evidence-hierarchy`：一个分类证据形式，一个评价研究设计等级，不应合并。

## 6. 建议的统一方法核心

任何证据审查先回答七个问题：

1. **主张是什么？** 描述、因果、预测、诊断、解释、历史事实还是行动建议？
2. **证据来自哪里？** 观察、实验、文本、器物、访谈、测量、模型还是推理？
3. **证据如何产生？** 研究设计、取样、测量、来源传承和数据处理是什么？
4. **偏倚与缺失是什么？** 混杂、选择、测量误差、发表偏倚、层累或情境缺失？
5. **证据是否独立？** 多条材料是否真正独立，还是共享同一来源或解释假设？
6. **推论跨了几步？** 证据能支持到何种强度，是否存在替代解释？
7. **决策还需要什么？** 收益、伤害、成本、价值、公平性和实施条件。

该核心是跨领域路由框架，不取代各学科的专业评价标准。

## 7. 处置结论

- 18张卡全部保留，不自动删除。
- 修正通用证据排行榜的跨领域推广。
- 将证据形式、研究设计、证据确定性、来源可靠性和行动权限分开。
- 将医学GRADE限定于相应临床问题和具体结局。
- 将历史、文本和考古证据按来源、年代、情境、独立性与推论链审查。
- 将Fisher P值卡保留为统计专属方法。
- 将Mill两张卡改为共享核心＋不同问题适配。
- 将教育、心理、关系建议中的A—D分级明确标记为领域内启发式。
- 原始Skill仓库保持不变；所有修订先在中央审计仓库完成。
