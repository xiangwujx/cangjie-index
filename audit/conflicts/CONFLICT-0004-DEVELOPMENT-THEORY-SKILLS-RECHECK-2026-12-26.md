# Development-Theory Skills Recheck — 2026-12-26

## Scope and method

Reviewed 28 Skills indexed under education-library clusters m122 (Erikson), m159–m161 (Piaget), and m80–m82 (Vygotsky). Read the relevant SKILL.md files from the education repository main branch and inspected its complete recursive tree (truncated=false; 1,794 paths). This is a targeted cluster audit, not a complete audit of the education repository.

## Findings

### 1. Source-chain and chapter-anchor gaps

The education repository tree contains no paths matching the source-book names 《童年与社会》《儿童的语言和思维》《发生认识论原理》《教育科学与儿童心理学》《思维与语言》《教育心理学》《社会中的心理》. Several cards cite analysis-source files by name (for example, 《思维与语言》@.md, 《教育心理学》Y.md, 《社会中的心理》LY.md), but no such files are delivered in the repository tree.

Across m122, m159, and m160, source_chapter fields mix genuine book chapters with headings that are plainly internal distillation structures, such as “模型四：八阶段”, “听懂儿童的九步闭环”, “五步可复用流程”, “三区定位仪”, and “认知诊断九步闭环”. These are useful analysis-source anchors, not primary-book chapter locations. m161 more transparently labels several statements “解析稿整理；原著页码待核”, but this still leaves the original text/page chain unverified.

**SRC-0026 — Missing developmental-theory analysis sources and mixed primary/analysis chapter anchors (medium).**
Remediation: restore or archive the named analysis sources with explicit provenance; split source_book/source_chapter from analysis_source_file/analysis_source_section; map all primary claims and quotations to edition-specific chapters/pages. Until then, downgrade direct-primary-source verification to unverified.

### 2. m80 “original quotation” is not securely an original quotation

The m80 ZPD card labels a synthesized sentence (“教学不应瞄准儿童独立完成的水平……教学走在发展的前面，创造最近发展区”) as 【原文·短句】, while its attribution line points to an analysis text and internal headings. The cited analysis file 《思维与语言》@.md is absent from the repository tree. This wording should not be presented as a verbatim Vygotsky quotation without exact edition/page verification.

**SRC-0027 — m80 ZPD paraphrase is labelled as an original quotation without a verifiable primary-text locator (high).**
Remediation: remove quotation marks and relabel as analyst paraphrase unless an exact primary-text passage and page can be supplied.

### 3. Piaget m159 age and language claims are overgeneralized

The m159 cards make claims such as “3—5岁自我中心比例过半”, “7岁前主导”, “观点采择能力……7—8岁后才逐步成熟”, and the nine-step listening loop says “7岁前社会化滞后是成熟问题”. The cards do not consistently bind these age statements to the original study sample, task, coding method, language/cultural context, or edition/page. They risk turning context-bound observations into universal age thresholds and interpreting a language pattern as a fixed maturity deficit.

**METH-0011 — m159 Piaget age bands and speech-function findings are generalized into universal developmental thresholds (medium).**
Remediation: attach each numeric claim to the exact study/task/sample and page; describe age ranges as context-bound tendencies, not diagnostic cutoffs; remove the causal assertion that delayed socialized speech before age seven is simply a maturity issue unless separately supported.

### 4. m80 three-zone locator extends ZPD into an analyst-built framework

The card presents “独立区—ZPD—恐慌区” as a three-zone locator and includes an example in which a child learns to tie shoes after a week/two weeks of fading help. The card does state that the locator is a dynamic operationalization and that ZPD is relational, but the three-zone taxonomy and case timing are not securely attributable to Vygotsky's text. The source file is absent, and the cited headings are internal analysis sections.

**METH-0012 — m80 three-zone ZPD locator and illustrative outcome are not separated sharply enough from Vygotsky's original theory (medium).**
Remediation: label the three-zone scheme as a later operationalization, not Vygotsky's own three-part theory; label the shoe-tying case as an illustrative scenario unless independently documented; avoid implying a predictable one-/two-week effect.

## Controls and strengths observed

- m122 eight-stage map explicitly warns against treating stages as age rulers or fixed pass/fail labels; it also notes historical and cross-cultural limits.
- m160 equilibration engine warns that equilibration is not a predictive formula and that structural coordination does not guarantee truth.
- m161 structure-diagnosis card explicitly says its “three probes” are an analyst-built combination, not a standardized Piaget scale; other m161 cards mark several claims as analysis-draft material with page verification pending.
- m81 distinguishes the 1926 *Educational Psychology* argument from the later ZPD concept and explicitly warns against chronological anachronism.
- m82 acknowledges that Vygotsky's text does not provide a standardized ZPD measurement procedure and labels its help-coding/fading sequence as a present-day operationalization.

These safeguards reduce the severity of some method risks, but do not repair missing source files or unverified primary-text quotation labels.

## Disposition

Four findings added to the central audit register: SRC-0026, SRC-0027, METH-0011, METH-0012. No original education-library Skill files were modified. The next audit target should be the remaining developmental clusters (m124, m137, m141, m151, m168, m173, m174) after these source-chain findings are logged.
