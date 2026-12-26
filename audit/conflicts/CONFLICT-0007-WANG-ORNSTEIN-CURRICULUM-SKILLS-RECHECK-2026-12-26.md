# Wang Guowei / Ornstein–Hunkins Curriculum Skills Recheck — 2026-12-26

## Scope and evidence

Reviewed all 14 Skills in education clusters m124 (Wang Guowei, 《论教育之宗旨》) and m151 (Ornstein and Hunkins, 《课程：基础、原理和问题》). Read the individual SKILL.md files and checked the complete recursive main-branch tree of xiangwujx/cangjie-edu-skills (1,794 paths; truncated=false). The tree contains no paths matching either source title, either author's name, or the declared analysis files 《论教育之宗旨》Y.md and 《课程：基础、原理和问题》LY.md.

External cross-checks:
- Tsinghua's reproduction of Wang's essay records the original publication as 《教育世界》第56期, June 1903, and presents the primary text. It supports the original distinctions among body/spirit, knowledge/feeling/will, and education in intellectual/moral/aesthetic domains.
- Academic interpretations of the genealogy differ. Some scholarship emphasizes Kant and Schiller; another study traces key structural components to Japanese educational texts, especially the translated works associated with Tachibana and Makise. The source genealogy must therefore be presented as debated, not as a single settled direct derivation.
- Pearson identifies the English source as *Curriculum: Foundations, Principles, and Issues*, 7th edition, by Allan C. Ornstein and Francis P. Hunkins, published 2016/©2017; its contents list chapters 1–10, including curriculum field, four foundations, design, development, implementation, and evaluation. This provides a verifiable edition/structure reference, but not a substitute for the absent analysis source or exact page-level quotation mapping.

## Findings

### SRC-0031 — m124 and m151 named source/analysis files are not delivered in the education repository tree (medium)

All seven m124 Skills declare 《论教育之宗旨》Y.md; all seven m151 Skills declare 《课程：基础、原理和问题》LY.md (or a shortened Ornstein title) as their source file. Neither file nor matching book-title/author paths appears in the complete main-branch tree. Multiple source_chapter fields combine real source-text sections/chapters with analysis-source headings such as “第2节总纲”, “M1四基础模型”, “第六节金句式表述”, and “第四节七步程序”. The latter are distillation document anchors, not independently verifiable primary-text locations.

Remediation: restore/archive the named analysis files with provenance; split primary_source_chapter/page from analysis_source_file/section; map quotations and factual claims to the exact edition and page.

### METH-0014 — m124 states a disputed Kantian genealogy as settled fact (high)

m124-framework-transplant-audit states that Wang transplanted Kant's three Critiques / knowledge-will-feeling triad into an educational “three-floor” structure. This is presented as a confident historical explanation. The academic literature located in this review is not uniform: one line emphasizes Kant/Schiller influence, while another detailed study traces key elements of the “complete person”, body/mind and knowledge-feeling-will structure to Japanese educational textbooks and argues that Wang's framework was assembled from these sources. The current Skill omits this competing genealogy and its evidentiary basis.

Remediation: rewrite as a contested intellectual genealogy. Separate (a) direct textual evidence in Wang's essay, (b) documented Japanese source texts and translations, and (c) later scholarly hypotheses about Kant/Schiller influence. Do not say “Kant's three Critiques were translated into the educational structure” as an established fact without a source comparison.

### METH-0015 — m124 invents a life-stage weighting rule not stated by Wang (medium)

m124-development-harmony-balance says “成长期重发达、成熟期重调和” and makes this a practical stage diagnosis. The source essay defines “发达且调和” as a combined standard but does not divide life into growth and maturity phases or assign different weights to the two terms. The Skill itself later admits Wang did not specify the phase weights, which conflicts with its earlier claim that the method “gives a stage theory”.

Remediation: retain the distinction between development and harmony as an analyst's planning heuristic only; explicitly label the growth/maturity weighting as a contemporary operational proposal, not Wang's theory. Do not use it to diagnose a person's developmental stage.

### SRC-0032 — m151 analyst formulations are labelled “original short quotations” (high)

At least three m151 Skills label analyst-built summaries as 【原文·短句】:
- development-orientations: “技术取向让课程可控，艺术取向让课程有意义” and the three-question decision rule;
- four-foundations-inquiry: the four-question checklist about valuable knowledge, inherited practice, learning assumptions, and represented interests;
- seven-step-development: the seven-step sequence “定需求—立目标—选内容—组顺序—定实施—做评估—回馈修订” and the claim that this adds “取向自觉” to Tyler's sequence.

The quote locators point to internal analysis tables/sections (M1/M3, J7, table 4-1) rather than exact textbook wording and page numbers. These are useful operational summaries but cannot be labelled as verbatim source quotations. Other m151 cards correctly use 【转述·推断】 for similar synthesized formulations, showing inconsistent quotation controls within the same cluster.

Remediation: relabel these as analyst summaries/operationalizations; retain quotation marks and 【原文】 only for wording verified against the specified edition/page. Separate the textbook's concepts from the analyst's added question sets, decision rules, and seven-step synthesis.

## Controls and strengths observed

- m124's aesthetic dual-role quote is consistent with Wang's primary text: aesthetic education develops feeling and also serves intellectual/moral education.
- m124's five-step purpose-design and framework-transplant cards mark their central formulas as 【转述·推断】, correctly signalling analyst synthesis.
- m151's implementation-orientations and assessment-alignment cards also use 【转述·推断】 for synthesized claims.
- Pearson's seventh-edition chapter structure broadly supports the m151 chapter-level topic mapping, but exact page references and the missing LY.md remain unresolved.

## Disposition

Added SRC-0031, METH-0014, METH-0015, and SRC-0032 to the central audit register. No original education-library Skills were modified.
