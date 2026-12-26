# Herbart / Dewey Education-Theory Skills Recheck — 2026-12-26

## Scope
Reviewed m137 (Herbart, seven Skills) and m141 (Dewey, seven Skills), focusing on source provenance, direct quotation labels, and analyst-built teaching models.

## Findings

### SRC-0029 — m137/m141 source books and analysis-source files are not delivered in the education repository (medium)

The 14 Skills cite 《普通教育学》 and 《经验与教育》. The education repository main branch's complete recursive tree has 1,794 paths (truncated=false) and no path matching either title or the authors' names. Several m137 source_chapter entries point to internal analysis structures such as “六、解决问题逻辑：五步闭环”, “应用启示”, and “核心短句”; m141 entries include analyst-created tables and models such as “第三节 M3自由分层（分析者整理）” and “M4参与生秩序（分析者整理）”. Those are valid analysis-source anchors but not primary-book chapter/page locations.

Remediation: restore/archive the named analysis files; separate primary-source chapter/page references from internal analysis sections; map all quoted claims to exact edition and page.

### SRC-0030 — m137 synthesized educational maxims are labelled as Herbart's original wording (high)

The m137 Skill cangjie-m137-deduction-chain-audit labels “任何教育方案应能回答三问——目的何在（伦理层）？心理机制何在（为什么有效）？程序何在（如何执行）？三问缺一，方案即不完整。” as 【原文】. This is an analyst-created audit template, not presented with an exact Herbart edition/page and not identifiable as a verbatim quotation. The apperception bridge card similarly labels a synthesized explanatory sentence about new ideas connecting to the existing “思想范围” as 【原文】. The interest-diagnosis card labels a composite synthesis as 【原文·合成】, which is internally inconsistent: a composite formulation must not be presented as an original quotation.

Remediation: remove direct-quotation status and quote marks for analyst-built maxims; mark them as analyst summaries or operationalizations. Preserve verbatim quotation labels only with exact edition/page locators.

## Controls observed

- m137-four-stage-cognition explicitly marks its opening statement as a concept paraphrase and says the original quotation/page needs verification; it also warns against calling Herbart's four moments a globally standardized lesson template.
- m141-freedom-ladder and m141-participation-order explicitly identify their models as analyst-organized operationalizations.
- m141-growth-audit warns that “growth” must not be treated as automatically good and includes negative-growth counterexamples.
- Several m141 cards distinguish Dewey's original standards from the analyst's transfer into training, organizational, and course-design settings.

## Disposition
Added SRC-0029 and SRC-0030. No original education-library Skills were modified.
