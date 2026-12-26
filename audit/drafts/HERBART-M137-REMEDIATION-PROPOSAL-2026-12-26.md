# Herbart m137七张Skill整改提案

日期：2026-12-26  
依据：`audit/sources/HERBART-M137-PRIMARY-SOURCE-RECHECK-2026-12-26.md`  
性质：审计库提案，不修改教育学库原始Skill。

## 一、统一来源分层

- **P（Primary）**：Herbart原著可定位的逐字引文或明确概念。
- **S（Summary）**：对原著概念的解析稿转述/合成。
- **O（Operationalization）**：本Skill为执行而设计的检查表、流程、诊断维度。
- **T（Transfer）**：向现代教学、组织或管理场景的迁移。
- **H（Historical）**：后继者、McMurry、Dewey等教育史材料。

所有七张卡的B段标题“作者在书中警告的失败模式”建议统一改为“解析稿整理的误读与方法风险”；只有能定位Herbart原著的明确警告才保留作者归属。

## 二、逐卡修改建议

### 1. apperception-bridge

R改为“原著概念转述”，锚点：
- Herbart, *Outlines of Educational Doctrine*, §74, pp.64-65。
- apperception/assimilation通过唤起既有观念并使其与新元素结合。

“旧观念群”“新知识必须挂接已有结构”等可保留为解释性译述，不加引号，不标“逐字原文”。

### 2. deduction-chain-audit

R改为“蒸馏者框架”。三问：
1. 为什么教；
2. 心智如何学习；
3. 如何组织教学；
是本Skill从Herbart伦理基础、心理基础与教学论中提炼的审计表，不是Herbart原著中的固定三问。补充输入、步骤、完成标准、判停条件和反例。

### 3. educative-teaching

R保留为原著引文译文，补充：
- Herbart, *Allgemeine Pädagogik* (1806), Introduction, p.17。
- 中文标注“本Skill译文”，如使用正式中译本则补译者、版次和页码。

### 4. four-stage-cognition

将四阶段来源写为：
- Herbart 1806《普通教育学》第二卷第二章的四阶段概念；
- Herbart 1835《教育学纲要》（Lange英译1901/1904）作为相关文本对照；
- “形式阶段”术语与固定课堂流程属于后继者的发展，不能直接等同于Herbart本人规定的课堂脚本。

补充明确区别：
- Herbart四阶段：Klarheit、Assoziation、System、Methode；
- 后继者五步骤：Preparation、Presentation、Association、Systematization、Application。

A1中“McMurry兄弟的警告被制度淹没”建议替换为：

> McMurry与McMurry 1903年《The Method of the Recitation》设有“Variety versus Uniformity in Methods of Instruction”及“Applications and Criticisms”章节，说明其讨论过教学方法的多样性与应用问题。但现有证据不足以证明他们明确警告“形式阶段将被制度化并压制”。对课堂机械固定顺序的直接批评应归于Dewey《How We Think》(1910)第15章，pp.202-206：形式步骤是教师备课需考虑的因素，不是课堂教学必须依次经过的固定路标。

### 5. interest-diagnosis

R改为“原著概念合成转述”：
- §71, pp.60-61：“Interest means self-activity.”
- §83, pp.76-77：六类兴趣为empirical、speculative、aesthetic、sympathetic、social、religious。

保留原著说明：六类兴趣是方便分类，不是互斥、穷尽的自然分类或心理测量维度。

### 6. near-far-goals

R改为“原著概念转述”，补§62, pp.44-45：
- instruction的最终目的为virtue；
- 较近目标为many-sidedness of interest。

OKR/目标管理类比保留在T段，不归Herbart原文。

### 7. three-means-audit

R改为“原著结构转述”，补：
- §44, p.29：government、instruction、training三大部分；
- §57, p.40：government主要处理当下秩序，instruction与training面向未来。

术语统一为“管理/治理（government）、教学（instruction）、训育（training）”，避免把三部分说成三个可互换的教学技巧。

## 三、发布门槛

- 七张卡R/B来源标签完成修正；
- 1806与1835两部作品在source_book中分别列明，不混用页码；
- McMurry/Dewey归属修正；
- 四阶段与后继者五步骤明确分层；
- 现代管理类比不回填为Herbart原著；
- 独立复核和回归测试通过。

**处置建议：七张均保留，修正来源层级与历史归属；不删除原有方法工具。**
