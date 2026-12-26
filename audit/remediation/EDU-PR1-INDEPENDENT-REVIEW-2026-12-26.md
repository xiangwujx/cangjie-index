# 教育学库 PR #1 独立复核记录

日期：2026-12-26  
仓库：`xiangwujx/cangjie-edu-skills`  
PR：#1（Draft）  
分支：`audit-remediation/conflict-0003-2026-12-25`  
复核范围：PR 元数据、20个文件变更、柯尔伯格十张卡及主分支新增删除。

## 一、PR 状态

- 20个文件变更；
- 包含10张 Kohlberg m85/m86 卡、6张 Chen Heqin m168 卡，以及4张其他修订卡；
- 分支相对 main：ahead 56、behind 1；
- PR 仍为 Draft，未合并；
- 当前未见 CI 或独立评分者报告。

## 二、正面复核

十张 Kohlberg 卡整体改进明显：
- 将理论阶段与正式 MJI 计分分开；
- 将“+1”降为教学假设；
- 将四种道德取向与阶段概念分开；
- 将可逆性测试、五步冲突恢复和三行阅读明确标为蒸馏者工具；
- 避免以年龄、行为结果或单一答案直接给人贴阶段标签。

独立复核结论：这些修订方向正确，建议保留。

## 三、合并阻断项

### 1. 主分支删除 GRASPS 后，m119 仍有悬空引用

main 分支提交：
`1f144f07419a664ab849b72c0d8efdcd3c87b172`

删除原因：GRASPS 卡声称七要素，但正文实际只列六项。删除该卡有依据。

但 `skills/cangjie-m119-whereto-planning/SKILL.md` 的 `related_skills` 仍引用：
`cangjie-m119-grasps-task-designer`

该引用在 main 和 PR 分支均未清理。因此，PR 描述中将 GRASPS 删除称为“无关变更”并不准确：它虽不属于20个文件的直接改动，却影响仓库内的调用完整性。

**要求：** 移除该悬空引用，或提供经重新审查的有效替代目标。

### 2. 删除九窗口卡后的引用修复只存在于 PR 分支

main 分支提交：
`00b14f882e462fe1db7ff41ed91cd27d3267a4df`

删除原因：标题称九个窗口，正文实际列出八个通道。删除有依据。

PR 分支已在四张 m168 卡中移除相关悬空引用，这是正确修复；但尚未合并，main 分支仍未获得这些修复。

### 3. 索引和目录尚未同步

PR 的20个变更文件不包含：
- `catalog.json`
- `SKILL-INDEX.md`
- 根 `README.md`

这两个已删除 Skill ID 仍残留在目录统计和索引中。当前教育学库：
- catalog 登记895张；
- 实际文件893张；
- 根索引标题仍登记903张。

差额与两张已删除卡直接相关，但根索引另有旧统计未更新。

**要求：** 合并前同步 catalog、索引和根统计；重新运行文件存在性及引用完整性检查。

### 4. MJI 标准表单限制需要补充

`m85-dilemma-interview` 已正确区分简化访谈与正式 MJI，但应加入 Form A/B/C 的完整组合验证边界，禁止把任意三则道德故事或缩短访谈称为标准 MJI。

## 四、独立复核结论

**PR #1 暂不具备合并条件。**

保留现有 Draft，不合并，不向 main 写回。完成以下事项后再复核：
1. 清理 m119 的 GRASPS 悬空引用；
2. 清理九窗口相关引用并确认 main 获得修复；
3. 同步 catalog、SKILL-INDEX 和 README；
4. 补充 MJI Form A/B/C 的验证限制；
5. 完成独立双评分和信度验证，或明确将其保留为延期项目。

本复核只修改总控审计记录，不修改原始学科仓库。


## 五、2026-12-26第二轮逐文件补充复核

### 1. m168-theory-case-conclusion存在文件内硬冲突

PR分支该卡I段已写“两侄子27天”，A1仍保留“270天”。这是同一文件内部直接矛盾，必须修复。

本轮原始材料复核进一步确认：
- 1925年初版下册第十一章印刷pp.11-12：27天、357句（甲238、乙119）；
- 1925年初版下册第4页：Chen Heqin报告Smith/Hall 1895年问卷收到1,247件答案；
- 2008年《全集》p.194的270天与1925年初版冲突，应保留为版本/二手资料冲突，不得覆盖初版原文。

**处置：P0阻断。** 全卡统一为27天；把270天列入“后续版本/二手来源冲突”说明。PR body也应补1925初版页码，而非只依赖1933再版本。

### 2. m132-indicator-audit已知页码仍标待补

PR分支source_chapter仍称Flavell 2002第四版页码待补。本轮已核得：
- p.97：3—4个月隐藏物体/注视研究；
- pp.200—201：4—5岁错误信念任务。

**处置：补页码。** 保留“任务特定研究描述，不是儿童个体年龄诊断常模”的限制。

### 3. m154-development-climate-fit的A2仍残留阶段语义

PR分支description和I段已改为任务准备度、先备经验和社会情感支持，但A2仍有“不同发展阶段学生身上的意义”表述。

**处置：修改为**“不同认知准备、先备经验、文化位置和支持条件下的意义”，彻底避免未经测量的阶段诊断触发。

### 4. m124与m137覆盖不完整

- PR只改m124-development-harmony-balance，未改m124-know-feel-will-diagnosis；后者仍把原文“知力、感情及意志”写成“知力、意志与感情”。
- PR只改m137-four-stage-cognition，其他六张m137卡的R/B来源层级仍待复核。

这两项不阻止当前20文件PR单独合并，但不能据此宣布m124/m137整组已通过。

### 5. MJI Form A/B/C边界仍未写完整

PR分支m85-dilemma-interview已写“标准化形式包含三个故事、六个议题”，但未说明：
- Form A、B、C各自规定的三则故事组合；
- 信效度只在各自规定的组合上建立；
- 其他故事组合或少于三则故事未获充分验证。

**处置：P1阻断。** 按Colby等1987 Vol.II前言补足具体限制；简化三问不得称标准MJI或使用标准计分。

### 6. Kohlberg四批判框架的版本差异

当前main的m85-moral-critical-four列Gilligan、Habermas、Rest、Lickona；PR分支改为Gilligan、Habermas、Snarey、Lickona。
- Snarey适合代表跨文化普遍性与经验效度检验；
- Rest更适合代表道德判断到道德行动的心理机制与四组件模型。

二者并非同一批评方向。建议将其作为不同批判维度分别列出；若坚持“四路”，必须说明选择标准，不要把替换当作纯粹书目修正。

### 7. PR覆盖范围再次确认

PR当前20文件包括m85六张、m86四张，共10张；未覆盖m85-ought-from-is及m86-judgment-action-gap、m86-six-fallacy-audit、m86-withdrawal-condition。以上四张仍须在独立整改记录中处理。

### 8. PR内其余修订复核

以下改动方向正确：
- m85-plus-one-dialogue：明确Blatt—Kohlberg 1975没有直接比较+1与+2，删除“跳两级必然无效”。
- m85-reversibility-test：分开Kohlberg可逆性、Rawls原初状态和金律，纠正阶段6“无人达到/作者自认无实例”的过度说法。
- m85-just-community：以Kohlberg 1985章节和Power等1991专著替代解析稿章节作为来源；若具体追溯1974—75 Cambridge Cluster实验，建议再补原始研究报告。
- m86-conflict-restoration-five-step：明确为蒸馏者流程。
- m86-reason-structure-extraction：四类理由降为低精度讨论索引，不冒充六阶段评分。
- m86-stage-not-label：将反标签要求标为本Skill伦理边界。
- m86-three-line-reading：明确为蒸馏者阅读框架。
- m137-four-stage-cognition：删除未证实的McMurry警告归属。

## 六、更新后的合并判断

PR #1整体修订仍然有价值，但**当前仍不建议合并**。必须先完成：
1. P0：m168 27/270内部矛盾；
2. P1：m85-dilemma-interview Form A/B/C验证边界；
3. P1：m132已核页码补入；
4. P1：m154 A2阶段语义清理；
5. 之后同步main、重跑引用/目录/索引检查。

另外，PR外的m124、m137、m85/m86未覆盖卡继续留在后续整改清单，不得因PR #1合并而标记为全组通过。
