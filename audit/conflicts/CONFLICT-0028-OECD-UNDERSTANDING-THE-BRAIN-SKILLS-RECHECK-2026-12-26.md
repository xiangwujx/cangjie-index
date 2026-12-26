# CONFLICT-0028 — OECD Understanding the Brain Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m147, OECD, *Understanding the Brain: The Birth of a Learning Science* (2007), 7 Skills  
Paths reviewed:
- `skills/cangjie-m147-blackbox-layering/SKILL.md`
- `skills/cangjie-m147-inquiry-five-step/SKILL.md`
- `skills/cangjie-m147-learning-ecology/SKILL.md`
- `skills/cangjie-m147-neuromyth-detection/SKILL.md`
- `skills/cangjie-m147-neuronal-recycling/SKILL.md`
- `skills/cangjie-m147-plasticity-window/SKILL.md`
- `skills/cangjie-m147-reversible-choice/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the OECD 2007 report's contents and relevant passages on plasticity, neuromyths, adolescence, and neuronal recycling; verify the original Dehaene & Cohen 2007 neuronal-recycling paper. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` source manuscript and exact translation are absent.

## Source baseline

*Understanding the Brain: The Birth of a Learning Science* is an OECD 2007 report. It brings together a main report and contributions from multiple researchers; it is not a single-author neuroscience textbook. It discusses brain plasticity, sensitive periods, sleep, emotion, motivation, social context, adolescence, and neuromyths. It also cites the neuronal-recycling hypothesis; the hypothesis is associated with Stanislas Dehaene and Laurent Cohen, including their 2007 paper “Cultural Recycling of Cortical Maps” (*Neuron* 56(2), 384–398, DOI 10.1016/j.neuron.2007.10.004). The OECD report's own use of the concept should not erase its originating researchers.

## Findings

### SRC-0111 — m147 declared analysis manuscript and exact OECD report edition are not traceable

**Evidence**
- All seven m147 Skills declare `《理解脑：学习科学的诞生》.md`.
- The complete recursive education repository main tree contains the seven m147 Skill files but no matching source manuscript/book folder.
- The source is a 2007 OECD report with multiple parts and contributed sections; the Skills use internal analysis anchors such as “第4节四问”, “第5节五步流程”, “第7节”, and “第8节应用指引” without consistent page/section mapping to the report.
- The report's main text and contributed Part II articles do not all have the same authorship; the Skills mostly record only OECD.

**Risk**: medium-high. The source is identifiable, but exact quotation and contributor-level attribution cannot be reproduced.

**Required correction**
- Restore/version the exact analysis manuscript and identify the exact OECD publication/edition.
- Add contributor names for any Part II article-specific claims.
- Map internal analysis headings to original report pages/sections and label R items P/S/O/T.

### SRC-0112 — neuronal recycling needs its originating Dehaene & Cohen source record, not only the OECD report

**Evidence**
- m147-neuronal-recycling presents neuronal recycling as a core concept of the OECD report and uses it to explain the reuse of neural circuits for cultural skills.
- The OECD report cites Dehaene's earlier work and uses the concept, but the formal neuronal-recycling hypothesis is associated with Dehaene and Laurent Cohen; their 2007 *Neuron* paper explicitly proposes the hypothesis.
- The Skill does not create a separate source record for Dehaene & Cohen (2007), so the originating theoretical contribution is blurred.

**Risk**: medium-high for intellectual attribution and theory provenance.

**Required correction**
- Add Dehaene & Cohen (2007) as a separate primary source.
- Attribute the hypothesis to Dehaene and Cohen; cite OECD 2007 for its inclusion in the learning-science synthesis.
- Distinguish the OECD report's summary from the original theory and later refinements.

### METH-0111 — the five-step inquiry loop and the purported “original quote” are distiller-created, not OECD procedures

**Evidence**
- m147-inquiry-five-step presents question → evidence → interpretation → test → return to teaching as a five-step inquiry method.
- It labels “机制术语必须转译为可操作变量，才可能进入教育实践” as an “原文·短句”.
- The cited OECD chapter 7 discussion concerns the creation of a transdisciplinary approach and reciprocal exchange between neuroscience and education; the five-step sequence is not presented there as an author-prescribed method.
- The quoted sentence is a distiller formulation, not a verified verbatim sentence in the OECD report.

**Risk**: high for quotation integrity and method attribution.

**Required correction**
- Remove the “原文” label and classify the sentence as distiller synthesis.
- Label the five-step loop as a distiller-created inquiry workflow inspired by the report's call for reciprocal exchange.
- Cite the exact report pages for the source principles and do not attribute the sequence to OECD.

### METH-0112 — the five-layer “black box” model is an analyst framework and is inconsistent with the four-layer evidence model in m147-inquiry-five-step

**Evidence**
- m147-blackbox-layering defines five layers: neural, cognitive, behavioral, contextual, and institutional, and describes them as the report's layered black-box model.
- The OECD report does discuss the challenge of opening the “black box” of learning and the need to connect levels of analysis, but it does not prescribe this exact five-layer taxonomy as a formal framework.
- m147-inquiry-five-step separately uses four evidence layers (neural, cognitive, behavioral, context) and omits the institutional layer.
- The two Skills do not explain whether the four-layer model is a subset of the five-layer model or a different taxonomy.

**Risk**: medium-high. A useful analytical map is misattributed and internally inconsistent.

**Required correction**
- Label the five-layer model as distiller operationalization.
- Reconcile the four- and five-layer maps and specify which questions each layer answers.
- Avoid describing the model as “the report's five levels” without a direct source locator.

### METH-0113 — m147 hypothetical cases are filed under “book applications”, blurring source examples and analyst scenarios

**Evidence**
- m147-inquiry-five-step presents a brain-memory training scenario and a 30-day learning experiment under “书中的应用”, while its own description identifies the case as hypothetical.
- m147-blackbox-layering uses a two-group reading-score comparison as an “application” without identifying it as an OECD case.
- m147-reversible-choice uses a robotics-project choice as an illustrative scenario, not a case from the report.
- These are useful teaching examples but are not source examples from the 2007 report.

**Risk**: medium. The examples are not inherently wrong, but their placement can cause readers to attribute them to OECD.

**Required correction**
- Rename the section “蒸馏者假设案例/迁移应用”.
- Reserve “书中案例” for examples actually documented in the report, with page references.
- Mark all synthetic scenarios as examples, not evidence.

### METH-0114 — m147 neuronal recycling is generalized beyond the domains and constraints supported by the source

**Evidence**
- m147-neuronal-recycling extends neuronal recycling from reading/numeracy-related neural specialization to a broad rule that all new cultural learning reuses old circuits and can be designed by mapping new content onto existing neural pathways.
- Dehaene and Cohen's hypothesis concerns cultural inventions such as reading and arithmetic finding neuronal niches in evolutionarily older circuitry; it does not imply that every new skill has a simple one-to-one neural mapping or that teachers can directly design neural recycling.
- The OECD report's discussion is an overview of specific research, not a general classroom-level neural engineering recipe.

**Risk**: medium-high. The theory risks being turned into a universal and directly manipulable teaching mechanism.

**Required correction**
- Preserve the hypothesis's scope and constraints; identify the domains (e.g. reading, number) supported by the cited evidence.
- Label “map new content to old circuits” as an educational analogy, not a direct neuroscientific intervention rule.
- Do not infer an individual's neural learning route from a classroom task alone.

### METH-0115 — m147 plasticity wording must distinguish sensitive periods from the absence of a single universal learning deadline

**Evidence**
- m147-plasticity-window correctly states that learning remains possible across life and that sensitive periods are not absolute cutoffs.
- Some summary wording compresses this into “no human critical period” and may be read as denying all critical periods in human development.
- The OECD report distinguishes specific sensitive windows and developmental constraints from the stronger claim that a skill must be learned by one fixed age or it becomes impossible.
- The distinction is especially important for sensory systems, language, and broader educational learning, which do not share one universal timetable.

**Risk**: medium. The Skill's central corrective is useful, but the headline can be overread.

**Required correction**
- Phrase the conclusion as “there is no single universal critical-period deadline for human learning; specific systems and abilities have different sensitive windows and constraints”.
- Keep the distinction between critical period, sensitive period, and age-related change.
- Avoid using the report to claim that all abilities remain equally plastic at all ages.

### METH-0116 — the 2007 neuromyth list is treated as a current exhaustive checklist without updating the evidence base

**Evidence**
- m147-neuromyth-detection uses the OECD 2007 list of myths (e.g. fixed learning styles, left/right-brain teaching, learning during sleep, and narrow critical-period claims) as a present-day screening checklist.
- The report is a valuable historical synthesis, but it is nearly two decades old; neuroscience and educational evidence have continued to develop.
- Some claims need updated wording: e.g. sleep does not enable broad new learning while unconscious, but targeted memory reactivation and sleep-dependent consolidation are active research areas; “learning styles” needs careful distinction between matching instruction to a preferred style and ordinary individual differences.
- A 2007 list should not be treated as a complete or permanently closed inventory of neuromyths.

**Risk**: medium-high for current evidence use.

**Required correction**
- Label the checklist as “OECD 2007 neuromyth claims” and add a current evidence review.
- Separate disproven claims, oversimplifications, and active research questions.
- Date-stamp each myth check and cite current systematic reviews where present-day decisions are involved.

### METH-0117 — reversible-choice and learning-ecology protocols are distiller policies, not OECD's formal prescriptions

**Evidence**
- m147-reversible-choice combines high challenge, reversible decisions, and emotional support into a three-part rule; its robotics case and decision matrix are distiller-created.
- m147-learning-ecology creates a five-day log and a sleep-review → sleep-consolidation → next-day-retrieval cycle.
- The OECD report supports the importance of adolescent development, sleep, stress, motivation, emotion, and social context, but does not prescribe these exact three-part or five-day protocols.
- The Skills correctly label some elements as inference, but their execution sections can be read as author-backed procedures.

**Risk**: medium. The protocols are practical, but provenance and evidence status need clearer separation.

**Required correction**
- Label the three-part reversible-choice rule and five-day ecology log as distiller operationalizations.
- Cite independent research for the specific decision matrix and sleep/learning routine.
- Avoid implying that one fixed log or cycle is universally optimal.

## What is supported

- The 2007 OECD report explicitly addresses plasticity, sensitive periods, sleep, motivation, emotion, social context, adolescence, and neuromyths.
- It warns against simplistic “brain-based” educational claims and advocates reciprocal dialogue between neuroscience and education.
- The report discusses neuronal recycling and cites Dehaene's work, but the originating hypothesis belongs to Dehaene and Cohen.
- The “high horsepower, poor steering” phrase appears in the report's adolescent-brain discussion; it should be used as a population-level explanatory metaphor, not an individual diagnosis.
- The Skills' five-step inquiry, black-box layers, reversible-choice matrix, and learning-ecology log may be retained as distiller tools if their provenance and validation status are explicit.

## Sources checked

1. OECD, *Understanding the Brain: The Birth of a Learning Science* (2007), official report PDF: https://www.oecd.org/content/dam/oecd/en/publications/reports/2007/06/understanding-the-brain_g1gh7b3c/9789264029132-en.pdf
2. Dehaene & Cohen (2007), “Cultural Recycling of Cortical Maps”, *Neuron* 56(2), 384–398: https://doi.org/10.1016/j.neuron.2007.10.004
3. Dehaene, “Inside the Letterbox: How Literacy Transforms the Human Brain”: https://pmc.ncbi.nlm.nih.gov/articles/PMC3704307/
4. OECD report Chapter 7, transdisciplinary approach and reciprocal exchange: same official report, pp. 140–143.
5. OECD report Chapter 6, neuromyths: same official report.
6. OECD report on adolescence, “high horsepower, poor steering”: same official report, executive summary and adolescent-brain chapter.

## Disposition

- Reviewed: 7/7 m147 Skills.
- Confirmed findings: 9 (2 source/provenance issues and 7 method/claim-boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript; add Dehaene & Cohen (2007) as a separate source; remove the false original-quote label and source-procedure attribution; reconcile four/five-layer models; relabel hypothetical cases; and update the 2007 neuromyth list against current evidence.
