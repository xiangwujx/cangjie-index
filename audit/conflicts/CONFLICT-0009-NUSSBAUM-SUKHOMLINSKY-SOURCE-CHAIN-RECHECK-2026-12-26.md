# Nussbaum / Sukhomlinsky Skills Source-Chain Recheck — 2026-12-26

## Scope

Reviewed 14 Skills in m126 (Martha C. Nussbaum, 《培养人性》) and m127 (Vasily Sukhomlinsky, 《把整个心灵献给孩子》). Checked the complete recursive main-branch tree of the education repository: 1,794 paths, truncated=false. No paths match either source title or author names.

## Findings

### SRC-0035 — m126/m127 source texts and declared analysis files are absent from the education repository tree (medium)

m126 Skills declare 《培养人性》Y.md; m127 Skills declare 《把整个心灵献给孩子》.md. Neither named analysis file, either book title, nor the authors' names appear in the complete main-branch tree. The source_chapter fields mix plausible primary-text chapter topics with internal distillation sections such as “第3节 论证结构审计”, “第5节 五步流程”, “第6节 心灵教育九步闭环”, and “第9节 五育核对表”. These internal headings cannot independently verify primary-text quotations, historical facts, or the analyst's reconstructed teaching procedures.

Remediation: restore/archive the named analysis files with provenance; distinguish primary-text chapter/page anchors from analysis-source section anchors; verify direct quotations against exact editions and pages.

## Review notes and controls

### m126 — Nussbaum

The central three-part framework in *Cultivating Humanity* is substantially aligned with the primary text and external bibliographic descriptions: Socratic critical self-examination, world citizenship, and narrative imagination. The skills generally mark their concise formulas as 【转述·推断】 rather than verbatim quotations. The argument-audit card also identifies a genuine weak point in the inference from literary reading to more just conduct, and the narrative-imagination card explicitly warns that empathy does not automatically transfer to public judgment. No additional method-validity issue is registered in this pass.

### m127 — Sukhomlinsky

- connect-before-correct cites a concrete rose-and-grandmother anecdote and includes an exception for immediate safety risks.
- joy-calibration and self-esteem-guard preserve the distinction between genuine achievement-based pride and empty praise.
- living-knowledge explicitly says life-based problems do not replace systematic abstract training.
- study-the-child warns against turning individual profiles into labels or surveillance.
- five-education-lens labels its integrated five-education checklist as 【转述·推断】, not an original quotation.

Direct-quotation claims in m127 (including the rose dialogue, the “first golden rule” on self-esteem, and the word-source passage) remain unverified at edition/page level until the named source file is restored.

## Disposition

Added SRC-0035. No original education-library Skills were modified.
