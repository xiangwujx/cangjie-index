# Novak / Gowin Learning-Tools Skills Recheck — 2026-12-26

## Scope

Reviewed all seven Skills in m130 (Joseph D. Novak and D. Bob Gowin, 《学习如何学习》). Checked the complete recursive main-branch tree of the education repository (1,794 paths; truncated=false). No paths match the book title, author names, or the declared source file 《学习如何学习》.md.

## Findings

### SRC-0038 — m130 source text and declared analysis file are absent; several analyst formulations are labelled original quotations (medium)

All seven Skills declare 《学习如何学习》.md as the source file. It is absent from the complete main-branch tree. Several R sections label analyst-built summaries as 【原文】:
- cognitive-load-budget: “认知劳动不可外包，凡以外包方式采用的工具都退化为仪式的布景”;
- gowin-vee-dissection: “Vee教我们同时回答：我知道什么，以及我凭什么知道”;
- metacognitive-revision: “一稿概念图只是草稿，修订才是学习的发生时刻”;
- teaching-learning-fallacy: “好教学不必然导致好学习——把讲述当成教学是教育的第一谬误”;
- tool-lineage-audit: the “工具出身审计” rule that origin determines strongest use and validity boundary;
- understanding-as-structure: “理解的质量=关系结构的质量” with the two structural indicators.

Their locators point to internal analysis chapters, application notes, and short-quote tables rather than exact primary-text wording and edition/page references. The concept-map five-step card more carefully labels its summary as 【转述·推断】.

Remediation: restore/archive the named analysis source; split primary-source chapter/page anchors from analysis-source sections; relabel analyst formulations as paraphrases or operationalizations. Verify exact quotations against the specified edition and page.

## Controls and strengths observed

- concept-map-five-steps correctly labels its five-part process as 【转述·推断】 and distinguishes the analyst's workflow from the source concepts.
- gowin-vee-dissection recognizes the epistemological purpose of the Vee and excludes low-age contexts where the conceptual demands are too high.
- teaching-learning-fallacy preserves teacher responsibility and explicitly warns against using learner agency as an excuse for institutional non-performance.
- cognitive-load-budget distinguishes reducing incidental complexity from removing the learner's essential cognitive work.
- tool-lineage-audit says provenance alone is not enough and calls for evidence and load checks.

## Disposition

Added SRC-0038. No original education-library Skills were modified.
