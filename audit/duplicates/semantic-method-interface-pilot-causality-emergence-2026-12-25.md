# 跨库方法审查：因果识别、预测与涌现解释

日期：2026-12-25  
范围：数学统计、经济金融、哲学、科学思想、系统工程五库定点抽样  
性质：跨学科方法接口试点；不是五库全量内容审计。

## 一、统计学“相关不等于因果”卡片：高重叠，保留差异

### 直接读取
- 数学统计：`cangjie-correlation-causation-direction`（《魔鬼数学》）
- 数学统计：`cangjie-correlation-not-cause`（《数学思维》）

### 内容比较
两张卡都针对观察性数据中的两变量相关，要求检查第三变量、反向因果，并限制结论强度。两者都把这些操作作为原著/解析稿的当代转译，而非原作者逐字提出的标准流程。

差异：
- 《魔鬼数学》卡多检查样本选择偏差（Berkson）和机制陈述，步骤更完整；
- 《数学思维》卡增加共同趋势检查，适合初步识别统计相关的常见误读；
- 两卡均对随机实验设置了停止或转向条件，但“随机实验已经建立因果”仍需看随机化执行、失访、依从性、测量和分析是否可靠。

### 判定
**高语义重叠／部分包含，不是完全重复。**
建议以四查作为完整版本，将三问保留为轻量入口；两卡互链，明确简版与扩展版，不合并、不删除。

## 二、经济史“制度断点即自然实验”卡：因果识别表述过强

### 直接读取
经济学库：
`books/p070-mei-guo-huo-bi-shi/skills/cangjie-mh-natural-experiment/SKILL.md`

卡片中有四个需要修正的跳跃：

1. 将制度变更一概描述为“外生冲击”。制度变更本身可能是对经济状况、政治压力或预期变化的内生反应。
2. 将断点前后比较和一个安慰剂指标作为主要操作。单纯前后比较不能排除同期冲击、趋势变化、预期效应、样本构成变化和测量口径变化。
3. 将历史案例描述为当代断点回归、双重差分和合成控制的“直接先声”，存在方法史过度追认风险。历史比较可以启发识别思路，但不能仅凭相似性证明它已经具备现代设计的识别条件。
4. A2把个人培训/工具上线前后自我比较称作“最便宜的效果检验”。单一个体前后变化不能自动构成自然实验；若缺乏对照或稳定基线，结论只能是描述性前后变化。

### 判定
这是**方法有效性与概念边界问题**，优先级高于普通语义重叠。已建立整改稿，建议改为“制度变更作为候选准实验事件”，先审查分配机制和识别假设，再选择具体设计；不满足条件时只作描述性历史比较。

## 三、密尔因果方法与现代因果推断：理论资源互补，不应合并

### 直接读取
哲学库：
- `cangjie-mill-system-of-logic-four-experimental-methods`
- `cangjie-mill-system-of-logic-causation-and-composition`

数学统计与经济学样本显示，密尔的求同、求异、共变、剩余等方法可以帮助提出和组织因果假设，但不能替代现代研究设计的识别假设、数据结构和估计方法。

建议关系：
- 密尔方法：因果探究的逻辑结构和候选机制检查；
- 现代因果推断：定义估计对象、识别策略、识别假设、估计与稳健性分析；
- 两者互补，不建立“密尔四法=现代准实验”的错误等号。

## 四、预测与因果解释：须分离目标

### 直接读取
- 数学统计：`cangjie-forecast-competition-evidence`
- 数学统计：`cangjie-inference-honesty-error-bar`
- 数学统计：`cangjie-structure-stability-assumption`
- 系统工程：`cangjie-s024-prediction-type-triage`

这些卡分别处理预测方法比较、统计不确定性、结构稳定性和预测任务分类。它们可组成预测评估链，但预测准确不等于因果解释成立；因果识别也不自动保证样本外预测准确。

需谨慎对待系统工程预测类型卡的三分法（确定性、统计性、信息性）：这是该来源体系的分类框架，不宜当作跨学科公认的穷尽分类。特别是“样本量划界”应保留来源归属和争议说明。

## 五、涌现：不同层次的解释，不是同义重复

### 直接读取
科学思想库：
- `cangjie-emergence`（盖尔曼）
- `cangjie-system-vs-aggregate`（康德《自然地理学》）
- `cangjie-simple-and-complex`（盖尔曼）

系统工程库：
- `cangjie-s028-emergence-not-aggregation`（霍兰德）
- `cangjie-s028-cgp-mechanism`（霍兰德）
- `cangjie-s015-nonadditivity-measure`（贝塔朗菲）

### 方法层次
- 康德“系统/聚合”：知识组织与整体—部分的构成秩序；不能直接等同现代复杂系统涌现。
- 盖尔曼“层展”：跨层级规律与描述自主性，强调上层规律不简单等于底层定律的直接读出。
- 霍兰德“涌现非聚合”：整体性质来自部件互动；“受限生成过程”进一步要求写出机制、连接和约束，属于机制构造/仿真方向。
- 贝塔朗菲“非加和性测量”：将协同或整体效应转成可测量的交互项，偏向效应量化和评估。

### 判定
有共同上位问题，但**对象和操作层次不同**，无直接合并候选。建议形成关系图而不是统一成一张“涌现万能卡”。特别要避免：
- 把康德的系统/聚合判据说成现代复杂性科学的涌现定义；
- 把“整体性质不能简单加总”误写为“整体不可分析”；
- 把非加和性测量等同于全部涌现理论；
- 把一次仿真成功视为机制唯一性证明。

## 六、建议建立跨库因果与系统分析的分层流程

1. **问题类型**：预测、因果解释、机制构造、整体—部分描述，先分清任务。
2. **概念与尺度**：界定变量、对象、层级、时间窗口和结果指标。
3. **假设生成**：调用密尔因果探究、相关审计、领域理论，列竞争解释。
4. **识别设计**：说明随机化、自然实验、IV、RD、DiD、合成控制或观察性设计的具体分配机制和识别假设。
5. **估计与检验**：估计目标、基线、比较组、稳健性、安慰剂/伪阈值、敏感性分析。
6. **机制与层级**：需要解释整体行为时，进一步写出部件、互动规则、约束和跨层级关系。
7. **结论边界**：分别报告描述性、预测性、因果性和机制性证据；不互相替代。

## 七、外部方法依据

- Natural experiments require a credible assignment mechanism and identifying assumptions; a naturally occurring policy change alone does not establish exogeneity.
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC6485604/
  - https://escholarship.org/content/qt0wk7534d/qt0wk7534_noSplash_21d3ecb80018b57a2d73f6da7f313c30.pdf
- Regression discontinuity requires a threshold assignment structure and continuity assumptions around the cutoff.
  - https://journals.sagepub.com/doi/full/10.1177/25152459231218610
- Difference-in-differences requires a defensible comparison group and assumptions such as parallel trends; pre-trend checks do not prove the counterfactual assumption.
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC3796763/
  - https://jamanetwork.com/journals/jama/fullarticle/2818746
- Emergence is discussed in terms of scale-dependent macro-properties and constituent interactions; the literature distinguishes weak and strong forms rather than one universally agreed definition.
  - https://plato.stanford.edu/entries/scientific-unity/
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC9125231/

## 八、范围与限制

本轮直接读取13张Skill，覆盖数学统计、经济金融、哲学、科学思想、系统工程五库。属于定点语义与方法接口审查，不能外推为五库全量审计。没有修改任何学科原始Skill。
