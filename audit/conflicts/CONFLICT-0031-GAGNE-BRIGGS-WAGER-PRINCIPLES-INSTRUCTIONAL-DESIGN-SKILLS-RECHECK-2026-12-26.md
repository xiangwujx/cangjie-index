# CONFLICT-0031 — Gagné, Briggs & Wager Principles of Instructional Design Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m150, Robert M. Gagné, Leslie J. Briggs, and Walter W. Wager, *Principles of Instructional Design* (1992, 4th ed.), 7 Skills  
Paths reviewed:
- `skills/cangjie-m150-addie-loop/SKILL.md`
- `skills/cangjie-m150-five-outcomes/SKILL.md`
- `skills/cangjie-m150-formative-iteration/SKILL.md`
- `skills/cangjie-m150-media-fit/SKILL.md`
- `skills/cangjie-m150-nine-events-engine/SKILL.md`
- `skills/cangjie-m150-performance-objective/SKILL.md`
- `skills/cangjie-m150-prerequisite-tree/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; verify the 1992 fourth-edition bibliographic record and author list; compare the ADDIE/IPISD history, formative-evaluation origin, Clark–Kozma media debate, and Mager/Gagné–Briggs objective formats. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` source manuscript and exact translation are absent.

## Source baseline

The cited 1992 fourth edition is *Principles of Instructional Design*, by **Robert M. Gagné, Leslie J. Briggs, and Walter W. Wager**. It develops systematic instructional design, five varieties of learned capability, nine events of instruction, media selection, objectives, task analysis, and formative/summative evaluation.

The acronym ADDIE is not the name of a single original model authored by Gagné, Briggs, and Wager. The 1975 IPISD military procedures developed through Florida State University's Center for Educational Technology used five top-level phases: Analyze, Design, Develop, Implement, and **Control**; they did not use the ADDIE acronym. Michael Molenda's historical review concludes that “ADDIE” emerged as an informal umbrella label in the mid-1990s, with early located uses in 1995/1996.

Michael Scriven coined “formative evaluation” and “summative evaluation” in 1967 in program/curriculum evaluation; Benjamin Bloom subsequently applied the distinction to student learning assessment. Tyler's objectives-based evaluation is historically important, but he did not coin the formative-evaluation term.

The Clark–Kozma media debate began with Clark's 1983 “Reconsidering Research on Learning from Media” and Kozma's 1991 “Learning with Media”. It is a separate debate, not one initiated by Gagné et al.'s 1992 book.

## Findings

### SRC-0131 — m150 source metadata omits two co-authors and the declared analysis manuscript is not traceable

**Evidence**
- All seven m150 Skills list only Robert M. Gagné as author of `《教学设计原理》`.
- The 1992 fourth edition's full author list is Robert M. Gagné, Leslie J. Briggs, and Walter W. Wager.
- The complete recursive education repository main tree contains the seven m150 Skill files but no matching `.md` source manuscript/book folder.
- Internal anchors such as “第3节全书思维模型”, “第5节流程”, “第8节模型5”, and “核心立论⑦” are analysis-manuscript locations, not original chapter/page locators.
- The exact Chinese translation, translator, publisher, and page mapping are not consistently identified.

**Risk**: high for source provenance. Two co-authors are omitted, and the cited source manuscript cannot be reproduced.

**Required correction**
- Restore/version the exact source manuscript and identify the exact Chinese translation/edition.
- Record all three authors and the full 1992 fourth-edition bibliographic details.
- Map internal analysis headings to original chapters/pages and label R items P/S/O/T.

### SRC-0132 — ADDIE acronym and IPISD history are misattributed to the Gagné–Briggs–Wager book

**Evidence**
- m150-addie-loop says “ADDIE 是本书定型的教学系统开发正典流程” and presents the 1975 IPISD as the origin of ADDIE.
- The 1975 IPISD was developed through Florida State University's Center for Educational Technology under a U.S. Department of Defense/Army contract; its five phases were Analyze, Design, Develop, Implement, and Control.
- The IPISD did not use the ADDIE acronym. The acronym's early located uses are in 1995 and 1996; Molenda's 2003 review concludes it became an informal umbrella label for a family of ISD models, not a single model with one author.
- The 1992 Gagné–Briggs–Wager book is an influential systematic-design text, but that does not make it the source or author of the ADDIE acronym.

**Risk**: high for historical attribution and method genealogy.

**Required correction**
- Replace “ADDIE is the book's canonical process” with “the book develops a systematic instructional-design approach that can be summarized using the later ADDIE shorthand”.
- Separate the 1975 IPISD history (Analyze–Design–Develop–Implement–Control) from the later ADDIE label (Analysis–Design–Development–Implementation–Evaluation).
- Cite Molenda (2003) for the acronym's history and Branson et al. (1975) for IPISD.

### METH-0131 — formative evaluation is incorrectly attributed to Tyler rather than Scriven

**Evidence**
- m150-formative-iteration says “形成性评价是本书评价论的核心创见（借自课程评价之父泰勒）”.
- The term “formative evaluation” was coined by Michael Scriven in 1967 in the context of program/curriculum evaluation.
- Benjamin Bloom subsequently adapted the formative/summative distinction to student assessment; Gagné, Briggs, and Wager use formative evaluation within instructional design.
- Tyler's objectives-based evaluation tradition is relevant to evaluation history, but the Skill's direct attribution is incorrect.

**Risk**: high for source and intellectual-history accuracy.

**Required correction**
- Replace Tyler with Scriven (1967) as the origin of the formative/summative terminology.
- Add Bloom (1969/1971) for the extension to student assessment.
- Attribute Gagné–Briggs–Wager's use to their instructional-design system, not to the invention of the concept.

### METH-0132 — the media-fit Skill conflates Gagné's media-selection framework with the independent Clark–Kozma debate

**Evidence**
- m150-media-fit says the Clark–Kozma debate was “点燃” by the book's media-selection framework and that the book's framework is based on a “媒体中立” premise.
- Clark's “Reconsidering Research on Learning from Media” was published in 1983; Kozma's “Learning with Media” followed in 1991. Both precede the 1992 fourth edition.
- Clark's position is that media do not produce learning benefits independently of instructional method; Kozma argues that media capabilities and methods can interact with cognitive/social processes.
- Gagné–Briggs–Wager's media-selection chapter is a separate instructional-design treatment. It may be compared with the debate, but the book did not initiate it and cannot be assumed to adopt Clark's full media-neutral thesis without exact textual evidence.

**Risk**: high. A separate debate is misattributed to the book and the book's media position is reduced to one side of that debate.

**Required correction**
- Treat Clark (1983) and Kozma (1991) as separate sources and a later comparison lens.
- Describe Gagné–Briggs–Wager's media-selection criteria from their own chapter before comparing them with Clark/Kozma.
- Remove the claim that the 1992 book ignited the debate or necessarily rests on Clark's media-neutral premise.

### METH-0133 — the performance-objective Skill uses Mager's three-part format without a separate Mager source record

**Evidence**
- m150-performance-objective uses condition + observable behavior/performance + criterion/standard.
- The Skill explicitly says it “接梅格（Mager）的目标编写传统”, but its only source_book is Gagné–Briggs–Wager's *Principles of Instructional Design*.
- Mager's condition–performance–criterion format is a distinct objective-writing tradition; Gagné and Briggs also developed a more differentiated objective format involving situation, learned capability, object, action, and tools/constraints.
- The simplified three-part format is a legitimate practical adaptation, but it should not be left as though it were only a Gagné-derived format.

**Risk**: medium-high for method genealogy and objective-writing precision.

**Required correction**
- Add Mager's *Preparing Instructional Objectives* as a separate source.
- Add the Gagné–Briggs objective format as a distinct alternative.
- Label the three-part format as a simplified Mager-style adaptation when used in the m150 workflow.

### METH-0134 — the “event–media matching matrix” is presented as a book-provided matrix without a traceable original locator

**Evidence**
- m150-media-fit calls the “事件—媒体匹配矩阵” a practical framework in the book.
- The source chapter supports selecting media in relation to objectives, learning outcomes, events, and media capabilities, but the Skill's exact matrix, row structure, and decision test (“remove the medium and ask whether the event can still be achieved”) are anchored to internal analysis tables, not a traceable book figure/table.
- The execution steps are a useful decision procedure, but they are the distiller's organization of the source principles.

**Risk**: medium. The tool may be useful, but source status is overstated.

**Required correction**
- Label the exact matrix and removal test as distiller operationalization unless an original book figure/table is supplied.
- Cite the original media-selection chapter for the source principles.
- Separate “book's media-selection criteria” from “distiller's event–media matrix”.

### METH-0135 — the five-phase ADDIE sequence is treated as a Gagné-authored canonical process rather than a later umbrella synthesis

**Evidence**
- m150-addie-loop states that the book's canonical process is Analysis → Design → Development → Implementation → Evaluation and makes this a required six-step execution discipline.
- Molenda (2003) concludes that ADDIE is an informal label for a family of systematic instructional-development models, with no original fully elaborated model or single author.
- The 1975 IPISD used “Control” as its fifth phase, not “Evaluation”; the later ADDIE shorthand uses Evaluation.
- The Skill's detailed completion standards (three output documents, one trial/revision round, stop conditions) are the distiller's process specification, not a universal Gagné–Briggs–Wager rule.

**Risk**: high for authorship and method rigidity. A broad family label is treated as a fixed, source-authored procedure.

**Required correction**
- Label the five phases as a generic ISD/ADDIE synthesis, not a canonical Gagné-authored model.
- Keep the book's actual systematic-design stages distinct from the distiller's completion standards.
- Allow iteration between phases; do not require one rigid linear pass in every instructional context.

### METH-0136 — the military IPISD and Clark–Kozma debate are labelled as “book applications” although they are external historical contexts

**Evidence**
- m150-addie-loop presents the 1975 IPISD as a case from the book and says Gagné–Briggs developed the military system from wartime pilot training.
- m150-media-fit places the Clark–Kozma debate under “书中的应用”, although Clark's 1983 and Kozma's 1991 articles are independent publications predating the 1992 book.
- These histories can contextualize Gagné–Briggs–Wager's work, but they are not automatically cases described by the book.
- The IPISD's development is associated with Florida State University's Center for Educational Technology and Branson et al.; the Skill does not provide a source showing Gagné, Briggs, and Wager authored the IPISD.

**Risk**: high for source-example integrity and intellectual-history attribution.

**Required correction**
- Move IPISD history and the Clark–Kozma debate to “外部历史背景/后续争论”.
- Cite Branson et al. (1975), Clark (1983), and Kozma (1991) independently.
- Do not call them “书中案例” unless the 1992 book itself explicitly documents the case and a page is provided.

## What is supported

- The 1992 fourth edition has three authors: Gagné, Briggs, and Wager.
- It includes five learned capabilities, nine events of instruction, media selection, task analysis, objectives, and formative/summative evaluation.
- The nine events are accurately represented as external instructional events corresponding to internal learning processes; the Skills correctly warn against ritualized use.
- The five learning outcomes and prerequisite-skill analysis are substantially source-grounded.
- Formative iteration, event–media matrices, Mager-style objectives, and the ADDIE workflow can be retained as practical tools if their source lineage is correctly identified.

## Sources checked

1. Canada CCI catalogue, *Principles of Instructional Design*, 4th ed. (1992), authors and publication record: https://app.pch.gc.ca/application/bibicc-ccilib/detailler-detail.app?authedit=&con1=2&doctype=&f0=&f1=&f2=&f3=&f4=&lang=en&pID=412&ps=25&pub1=&pub1Comp=5&pub2=&pub2Comp=3&query=&rID=ccicat8491&sort=0&ssm=true&sub=&title=
2. Molenda (2003), “In Search of the Elusive ADDIE Model”, ERIC record: https://eric.ed.gov/?id=EJ676523
3. ADDIE acronym early uses and history (1995/1996): https://www.knowledgejump.com/history_isd/acronym.html
4. IPISD and later ADDIE conceptual framework history: https://link.springer.com/rwe/10.1007/978-981-19-0351-9_4-1
5. Scriven (1967) and formative evaluation origins: https://www.perlego.com/book/1609701/handbook-of-formative-assessment-pdf
6. Clark (1983), “Reconsidering Research on Learning from Media”: https://journals.sagepub.com/doi/10.3102/00346543053004445
7. Kozma (1991), “Learning with Media”: https://journals.sagepub.com/doi/10.3102/00346543061002179
8. Gagné, Briggs & Wager (1992), nine events reference: https://www.gdrc.org/info-design/instruct/events.html

## Disposition

- Reviewed: 7/7 m150 Skills.
- Confirmed findings: 8 (2 source/history issues and 6 method/attribution issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript; record all three authors; separate ADDIE acronym history from the 1975 IPISD and the 1992 book; correct Scriven/Tyler attribution; separate Clark/Kozma from Gagné's media-selection chapter; and add Mager as a separate source for the objective-writing format.
