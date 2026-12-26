# CONFLICT-0016 — Hattie Visible Learning Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m135, John Hattie, 7 Skills  
Paths reviewed:
- `skills/cangjie-m135-comparison-baseline/SKILL.md`
- `skills/cangjie-m135-effect-size-lens/SKILL.md`
- `skills/cangjie-m135-evidence-four-questions/SKILL.md`
- `skills/cangjie-m135-feedback-triplet/SKILL.md`
- `skills/cangjie-m135-resource-priority/SKILL.md`
- `skills/cangjie-m135-visible-learning/SKILL.md`
- `skills/cangjie-m135-visible-teaching/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare source-work identity and quantitative claims with Hattie / Hattie & Timperley publications and accessible academic/institutional summaries. This is not a full page-by-page collation against the exact Chinese translation or 2009 English edition because the declared source manuscript and exact edition are absent.

## Source baseline

*Visible Learning: A Synthesis of Over 800 Meta-Analyses Relating to Achievement* (2009) reports 138 influences across six domains and introduces the average effect size / “hinge point” of about d=0.40 as a way to frame discussion of what works best. Hattie and Timperley's separate 2007 article, “The Power of Feedback”, proposes the three feedback questions (“Where am I going?”, “How am I going?”, “Where to next?”) and distinguishes four feedback levels: task, process, self-regulation, and self/person. *Visible Learning for Teachers* (2012) is a later work associated with the “know thy impact” framing and a later 150-influence update. These source works must not be silently collapsed into the 2009 book.

## Findings

### SRC-0046 — m135 declared source manuscript and exact edition are not traceable

**Evidence**
- All seven m135 Skills declare `约翰·哈蒂《可见的学习》.md`.
- The complete recursive education repository main tree contains the seven m135 Skill files but no matching Hattie source manuscript/book folder.
- Cards cite internal headings such as “第四节核心概念”, “第五节五步流程”, “第八节实操方法论”, “第七节真问题”, rather than stable original-book chapter/page anchors.
- The exact English/Chinese edition, translator, publisher, year, and page mapping are not consistently supplied.

**Risk**: medium-high. Quantitative claims and exact quotation labels cannot be reproduced against the declared edition.

**Required correction**
- Restore/version the exact analysis manuscript and identify the exact 2009 edition/translation.
- Separate source-book material from the 2007 Hattie & Timperley article and the 2012 *Visible Learning for Teachers* book.
- Mark R items P/S/O/T; preserve verbatim status only with exact edition/page evidence.

### SRC-0047 — m135 feedback and “know thy impact” concepts draw on later/separate works but are declared under the 2009 book alone

**Evidence**
- m135-feedback-triplet uses the three feedback questions and feedback-level distinctions associated with Hattie & Timperley's 2007 article, *The Power of Feedback* (Review of Educational Research 77(1)).
- m135-visible-teaching uses the “know thy impact” framing and the teacher-as-learner-of-teaching language without identifying the later 2012 *Visible Learning for Teachers* source.
- All these cards declare only *Visible Learning* (2009) as source_book.

**Risk**: medium-high. Core ideas may be compatible with the 2009 synthesis, but source-work attribution and chronology are incomplete.

**Required correction**
- Add Hattie & Timperley (2007) and Hattie (2012) as separate source records where the card relies on them.
- Distinguish what is present in the 2009 synthesis from what is introduced, elaborated, or named in later work.
- Provide exact article/book page anchors for quoted models and slogans.

### METH-0034 — the d≈1.44 “self-reported grades” finding is conflated with a causal self-assessment intervention

**Evidence**
- m135-visible-learning states that “学生自评成绩” has d≈1.44 and then interprets it as evidence that teaching students to self-assess is a high-leverage intervention.
- The 2009 influence is commonly identified as “self-reported grades” / students' expectations or predictions of their own achievement. It concerns students predicting their performance, usually accurately based on prior achievement; it is not, by itself, an estimate of the causal effect of a teacher-delivered self-assessment intervention.
- The Skill's own description says students' estimates correlate with actual achievement, but its next step upgrades this association/prediction into a manipulable causal lever.

**Risk**: high. The finding is materially misinterpreted and may cause schools to overvalue self-scoring exercises as if they had the reported d=1.44 effect.

**Required correction**
- Translate the construct as “学生对自身成绩的预测/预期” rather than treating it as synonymous with self-assessment instruction.
- Separate predictive validity/correlation from intervention effect.
- If recommending self-assessment instruction, provide independent causal evidence and specify the actual intervention.

### METH-0035 — m135 feedback questions and feedback levels are conflated; the four-level model is misrepresented

**Evidence**
- m135-feedback-triplet correctly identifies the three questions as goal/current progress/next step, but labels the three-part Chinese synthesis “原文”.
- Its I section says Hattie divides feedback into “任务反馈、过程反馈、自我反馈” and does not preserve the complete four-level distinction.
- Hattie & Timperley (2007) distinguish four levels: task, process, self-regulation, and self/person. Self-regulation feedback is not the same as person-level praise/criticism; conflating them loses a central distinction. Person-level feedback is often less effective when it contains little task/process information.
- The three questions and four levels are different axes of the model; they should not be collapsed into one “three-part feedback” taxonomy.

**Risk**: high. The card's core taxonomy is incomplete and risks teaching the wrong construct.

**Required correction**
- Separate the three feedback questions (feed up / feedback / feed forward) from the four levels (task / process / self-regulation / person).
- Do not translate self-regulation as “self-feedback”.
- Mark the Chinese formulation as a structured paraphrase, not a verbatim original quotation.

### METH-0036 — d≈0.40 hinge point is turned into an overly rigid universal adoption threshold

**Evidence**
- m135-effect-size-lens says factors above d≈0.4 are worth pursuing and below it should be deprioritized; resource-priority then requires options to be sorted above/below the hinge point.
- Hattie's later explanation explicitly presents 0.40 as a starting point for discussion and says variability, moderators, study quality, and implementation costs matter. The hinge point is not a universal causal or budget threshold for every context, outcome, and population.
- The Skill's own boundary section recognizes contextual limitations, but the execution rule still operationalizes the hinge point as a hard two-band gate.

**Risk**: high. It may lead to rejecting contextually important interventions or prioritizing high but weakly evidenced averages.

**Required correction**
- Present d≈0.40 as a heuristic reference point, not a universal decision threshold.
- Require study quality, design, outcome relevance, population, moderators, uncertainty, costs, and local baseline to be reviewed before decisions.
- Avoid ranking correlated factors and experimental interventions as if their d values were directly interchangeable.

### METH-0037 — the fixed resource order “teacher development > feedback > curriculum > hardware/class size” is not established as Hattie's universal prescription

**Evidence**
- m135-resource-priority describes this as the default allocation order and tells users to apply it.
- Its R block correctly labels the statement as “转述·推断”, but the I/E sections attribute the order to Hattie's overall conclusion and convert it into a reusable budget rule.
- Hattie's effect-size synthesis ranks average influences on measured achievement; it does not by itself establish a universal cost-effectiveness order for budgets. Basic facilities, class-size thresholds, student composition, implementation feasibility, and outcome choice change the decision.

**Risk**: high for resource-allocation decisions. A descriptive effect-size ranking is not a cost-benefit analysis or a universal funding prescription.

**Required correction**
- Label the fixed order as the distiller's provisional heuristic, not Hattie's rule.
- Add local cost, implementation capacity, baseline deficiency, subgroup effects, and outcome priorities before resource allocation.
- Remove “default order” language where no context-specific evidence is available.

### METH-0038 — the five-step evidence loop and four-question evidence audit are distiller-created frameworks, not verified Hattie procedures

**Evidence**
- m135-comparison-baseline and related Skills describe a “五步循证闭环”; m135-evidence-four-questions presents “和谁比、测的是什么、对谁有效、证据多新” as a complete method.
- Their source anchors point to internal analysis headings (“第五节五步流程”, “第八节实操方法论”) and the R block of the four-question card labels the formulation “转述·推断”.
- The questions are sensible extensions of evidence appraisal, but the reviewed source records do not establish that Hattie prescribed this exact five-step loop or four-question checklist.

**Risk**: medium-high for authorship attribution, lower for practical utility if correctly labelled.

**Required correction**
- Relabel both as distiller-created operationalizations based on Hattie's comparative/evidence stance.
- Cite external methodological sources for evidence freshness, subgroup heterogeneity, and study-design appraisal.
- Do not present the checklist as a verbatim or formal author-defined procedure.

### METH-0039 — cross-study effect sizes are treated as a more directly comparable “common currency” than the underlying designs warrant

**Evidence**
- m135-effect-size-lens describes d as a universal common currency and instructs users to sort factors by d.
- The card does note cross-design comparability concerns, but the operational steps still assume that any available d values can be placed on a common ranking.
- Hattie's synthesis pools results from many meta-analyses and research designs; outcome definitions, populations, comparison conditions, study quality, moderators, and publication bias differ. A standardized mean difference does not remove those design differences.

**Risk**: medium-high. A common metric is useful for synthesis, but does not make underlying causal estimates exchangeable.

**Required correction**
- Use d as a standardized effect-size descriptor, not as a guarantee of direct comparability.
- Preserve design type, comparator, outcome, population, confidence/uncertainty, and source meta-analysis with each effect.
- Separate correlation-heavy influences from intervention effects; do not infer causal resource priorities from ranking alone.

## What is supported

- The 2009 synthesis did report 138 influences and use d≈0.40 as an average-effect reference / hinge point.
- Hattie & Timperley (2007) explicitly proposed the three feedback questions and four feedback levels; the questions and levels are distinct model dimensions.
- The d≈1.44 entry is commonly identified as self-reported grades / students' expectations of their achievement, not a direct trial estimate of teaching a self-assessment routine.
- Feedback's average effect is substantial but varies by type and delivery; feedback can have positive or negative effects.
- Hattie's synthesis is valuable as a broad evidence map, but it is not a context-free recipe or a substitute for local causal evaluation.

## Sources checked

1. Hattie & Timperley (2007), “The Power of Feedback”, *Review of Educational Research* 77(1): https://journals.sagepub.com/doi/10.3102/003465430298487
2. Full text / model extract for the three feedback questions and four levels: https://open-publishing.org/wp-content/uploads/2024/02/Hattie-PowerFeedback-2007.pdf
3. Springer review of Hattie's *Visible Learning* (138 influences, six domains, d≈0.40 hinge point): https://link.springer.com/article/10.1007/s11159-011-9198-8
4. Hattie's later *Visible Learning for Teachers* excerpt on d=0.40 as a starting point and contextual moderators/costs: https://newteacherlibraryandtools.square.site/uploads/b/e4443390-f724-11ec-9291-b5b724deb1dc/Visible%20Learning%20for%20Teachers%20Maximizing%20Impac.pdf
5. Summary of the 2009 self-reported-grades entry: https://studylib.net/doc/7719785/visible-learning-by-john-hattie--2009-
6. Institutional summary table listing self-reported grades 1.44 and feedback 0.73: https://nee.theedhub.org/EdHub_DT/Canvas/Student_Learning_Growth_Development/Research_based_Instructional_Strategies/Module_2_Visible_Learning_and_Teaching/docs/Visible%20Learning%20-%20An%20Introduction%2C%20Grades%201-12%20PDF.pdf
7. TU Delft Teaching Support, distinguishing three questions from four feedback levels: https://www.tudelft.nl/teaching-support/educational-advice/teach/provide-effective-feedback

## Disposition

- Reviewed: 7/7 m135 Skills.
- Confirmed findings: 8 (2 source-traceability/source-work issues and 6 construct/decision-boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact analysis manuscript and editions; repair the self-reported-grades interpretation, feedback taxonomy, effect-size decision rules, and source attribution; mark the five-step/four-question/resource-order tools as distiller operationalizations.
