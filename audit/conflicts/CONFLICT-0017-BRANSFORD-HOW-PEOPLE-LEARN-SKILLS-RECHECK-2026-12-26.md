# CONFLICT-0017 — Bransford et al. How People Learn Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m136, *How People Learn*, 7 Skills  
Paths reviewed:
- `skills/cangjie-m136-conditionalized-coding/SKILL.md`
- `skills/cangjie-m136-deep-knowledge-triad/SKILL.md`
- `skills/cangjie-m136-evidence-grading/SKILL.md`
- `skills/cangjie-m136-four-lens-design/SKILL.md`
- `skills/cangjie-m136-metacognition-loop/SKILL.md`
- `skills/cangjie-m136-prior-knowledge-diagnosis/SKILL.md`
- `skills/cangjie-m136-transfer-bridging/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare core concepts against National Academies Press full-text chapters of *How People Learn: Brain, Mind, Experience, and School: Expanded Edition* (2000) and accessible summaries. Also distinguish the later *How People Learn II: Learners, Contexts, and Cultures* (2018). The exact Chinese edition/analysis manuscript is not present, so this is not a complete translation/page collation.

## Source baseline

The 2000 expanded edition describes expert knowledge as (1) a deep foundation of factual knowledge, (2) facts and ideas understood in a conceptual framework, and (3) knowledge organized to facilitate retrieval and application; the expert-knowledge discussion also explains conditionalization. The learning-environment framework has four perspectives: learner-centered, knowledge-centered, assessment-centered, and community-centered. The report discusses transfer as a dynamic process; overly contextualized knowledge can impede transfer, abstract representations can help, and explicit analogy cues can improve performance in the Gick–Holyoak tumor/fortress task. The 2018 *How People Learn II* is a separate later volume and should be cited independently when invoked.

## Findings

### SRC-0048 — m136 declared source manuscript and edition are not traceable

**Evidence**
- All seven Skills declare `约翰·布兰斯福特等《人是如何学习的》.md`.
- The complete recursive education repository main tree contains the seven m136 Skill files but no matching source manuscript/book folder.
- Source anchors use internal analysis headings such as “一.2”, “四.2”, “六 STEP”, “7.4”, “8.6”, and “9.4”, not the original report's chapter/section/page structure.
- The Skills do not consistently specify whether the source is the 1999 report, the 2000 expanded edition, a Chinese translation, or a combination.

**Risk**: medium-high. Exact quotation and page-level claims cannot be independently reproduced.

**Required correction**
- Restore/version the exact analysis manuscript and identify the precise 2000 expanded edition/translation.
- Separate the 1999 original report, 2000 expanded edition, and later *How People Learn II* (2018).
- Map internal analysis headings to actual source chapter/page anchors and label R items P/S/O/T.

### SRC-0049 — m136 uses *How People Learn II* (2018) as if it were a section or revision inside the 1999/2000 source book

**Evidence**
- m136-evidence-grading describes “HPL II 自我修正” and a twenty-year review as part of its source_book `《人是如何学习的》`.
- *How People Learn II: Learners, Contexts, and Cultures* is a distinct National Academies publication (2018), not a chapter or later edition of the 2000 expanded edition.
- The Skill attributes cultural processes, motivation, emotion, and updated interpretations to “HPL II” but does not provide a separate source record or precise chapter/page locators.

**Risk**: medium-high. Chronology and source boundaries are blurred, particularly where the Skill claims a policy meaning “reversal” of earlier cases.

**Required correction**
- Add *How People Learn II* as a separate source record with publication year and exact chapter/page anchors.
- State precisely what the 2018 volume extends or revises; avoid “reversal” language unless the specific earlier claim and later evidence are compared.

### METH-0040 — “knowledge value = quantity × structure × conditionalization” is an analyst formula, not an author-stated law

**Evidence**
- m136-deep-knowledge-triad states “知识的价值=数量×结构×条件化” and concludes that if any one element is zero, the whole approaches zero.
- The source does support deep factual knowledge, conceptual frameworks, and organization for retrieval/application, and discusses conditionalized knowledge.
- The reviewed source text does not establish this multiplication formula, zero-value rule, or a quantitative relationship among the three dimensions.

**Risk**: medium-high. A useful synthesis is presented as a formal law, which may distort the original conceptual argument.

**Required correction**
- Label the multiplication expression as a distiller's conceptual metaphor/model.
- Replace “任一为零则整体为零” with the source-grounded statement that the dimensions are mutually important for usable expertise, while their relative contribution depends on domain/task.
- Keep “conditionalized knowledge” distinct from a fully quantified third score.

### METH-0041 — conditionalized knowledge is extended into an organizational/SOP failure theory without source evidence

**Evidence**
- m136-conditionalized-coding moves from expert knowledge and the street-mathematics case to claims that most organizational procedures fail because they specify what to do but not when/where to use them.
- It adds Amazon's “two-pizza team” practice as an example of conditionalized coding.
- These are transfer applications authored by the distiller; they are not findings established by the cited *How People Learn* chapters.

**Risk**: medium. The transfer may be useful, but the organizational causal claim and corporate example need independent evidence.

**Required correction**
- Label organizational/SOP application as transfer/analogy, not book finding.
- Cite independent organizational research for the claim about procedure failure and for the Amazon example.
- Avoid “most organizations” without a defined population and evidence.

### METH-0042 — four learning-environment perspectives are turned into a rigid “all four or incomplete” rule

**Evidence**
- m136-four-lens-design says an effective learning environment “必须同时” have all four centers and “缺一即残缺”.
- The source presents four perspectives/lenses for designing and evaluating learning environments and emphasizes their importance and interaction; the four-lens framework is an implication of research, not a single causal checklist with a binary validity rule.
- The Skill later correctly calls it a design heuristic, creating tension with its absolute R statement.

**Risk**: medium-high. A flexible design framework becomes a rigid compliance standard.

**Required correction**
- Replace “缺一即残缺” with a diagnostic statement: examine all four dimensions and justify context-specific trade-offs.
- Keep the four lenses as overlapping design perspectives, not mandatory equal-weight components in every learning event.
- Label the “score lesson” and enterprise-training matrix as examples/operationalizations, not original source cases unless exact source passages support them.

### METH-0043 — the transfer Skill overgeneralizes the Gick–Holyoak analogy result into a universal “designed or it will not happen” law

**Evidence**
- m136-transfer-bridging says “迁移要么被设计，要么不会发生” and treats the tumor/fortress analogy as proof that remote transfer almost never occurs without an explicit bridge.
- The source's Box 3.7 reports that few students solved the tumor problem spontaneously, while over 90% succeeded when explicitly prompted to use the fortress story. This demonstrates the value of cueing in that specific analogical problem.
- The same source also states that all new learning involves transfer based on previous learning, that transfer is dynamic, and that abstract representations and varied learning experiences can support transfer. It does not establish that all transfer requires explicit prompts or that transfer otherwise does not occur.

**Risk**: high for overgeneralization. A strong experimental example is being converted into an absolute universal law.

**Required correction**
- Narrow the claim to “远距离类比迁移常不会自发发生，显性提示可显著提高特定任务中的迁移”.
- Distinguish spontaneous transfer, cued analogical transfer, near/far transfer, and transfer supported by abstract representation/varied practice.
- Avoid presenting the tumor/fortress task as universal proof of all transfer.

### METH-0044 — evidence-grading action permissions and “consensus audit” are distiller governance tools, not HPL's formal policy

**Evidence**
- m136-evidence-grading sets “strong evidence → direct action; medium → pilot; weak → discussion only” and a five-step evidence-permission system.
- It also claims that the source report silently excluded learning-styles matching and left transfer disputes unresolved, and that the 2018 volume reverses the policy meaning of the street-mathematics case.
- The action-permission mapping is a proposed governance rule, not established as a formal procedure in the 2000 report. The “silent exclusion”, “dispute left unresolved”, and “policy reversal” claims require exact text comparison and independent evidence.

**Risk**: high for authorship attribution and evidence-governance overclaim.

**Required correction**
- Label the action-permission matrix as a distiller-created decision framework.
- Cite a separate source for evidence grading and the learning-styles claim.
- For the 2000/2018 comparison, show the exact original and later passages before asserting reversal; distinguish addition, qualification, and contradiction.

### METH-0045 — specific five-step metacognition and prior-knowledge procedures are presented as source-standard protocols

**Evidence**
- m136-metacognition-loop describes a five-step closed loop and calls it “STEP5”; m136-prior-knowledge-diagnosis presents diagnose → externalize → confront → reconstruct as a standard procedure.
- The source supports metacognition, assessment/feedback, prior knowledge, diagnostic teaching, and conceptual revision; it does not establish these exact numbered procedures as universal author-prescribed protocols.
- The Skills' own source anchors point to internal “六 STEP” and “一.2/四.2” analysis headings.

**Risk**: medium-high. Useful instructional operationalizations are over-attributed and may be mistaken for empirically validated fixed sequences.

**Required correction**
- Label both sequences as distiller operationalizations based on multiple source principles and cases.
- State that the order is a design aid, not a universal causal sequence.
- For the Minstrell benchmark lesson, cite the specific case and preserve its context rather than declaring it an international standard script.

## What is supported

- Expert knowledge is organized around concepts, includes a deep factual foundation, and is conditionalized to specify contexts of applicability.
- The four learning-environment perspectives are learner-, knowledge-, assessment-, and community-centered.
- Prior knowledge strongly shapes learning; effective environments elicit and build on what learners bring.
- Transfer is difficult and context-sensitive; over-contextualization can hinder transfer, while abstraction, varied practice, and explicit analogy cues can support it.
- The tumor/fortress task shows a strong effect of explicit analogy cueing in that specific experiment.
- The Skills contain useful operational tools, but many need to be identified as synthesis, operationalization, or later-source transfer.

## Sources checked

1. National Academies Press, *How People Learn: Brain, Mind, Experience, and School: Expanded Edition*, Chapter 3 (expertise and conditionalized knowledge): https://www.nationalacademies.org/read/9853/chapter/3
2. National Academies Press, *How People Learn*, Chapter 6 (transfer, including Box 3.7 tumor/fortress): https://www.nationalacademies.org/read/9853/chapter/6
3. National Academies Press, *How People Learn*, Chapter 6 (learning-environment design and four perspectives): https://www.nationalacademies.org/read/9853/chapter/10
4. National Academies Press, *How Students Learn* (2005) overview of four lenses: https://www.nationalacademies.org/read/10126/chapter/2
5. Vanderbilt IRIS, HPL framework and four lenses: https://iris.peabody.vanderbilt.edu/module/hpl/cresource/q1/p01/
6. National Academies Press, *How People Learn II: Learners, Contexts, and Cultures* (2018): https://nap.nationalacademies.org/catalog/24783/how-people-learn-ii-learners-contexts-and-cultures

## Disposition

- Reviewed: 7/7 m136 Skills.
- Confirmed findings: 8 (2 source/chronology issues and 6 construct/method attribution issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript and edition; separate 2000 HPL from 2018 HPL II; correct the drafters' formula, four-lens rigidity, transfer generalization, and evidence-grading attribution; label the operational loops as S/O/T rather than P.
