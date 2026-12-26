# CONFLICT-0019 — Sweller Cognitive Load Theory Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m138, Cognitive Load Theory, 7 Skills  
Paths reviewed:
- `skills/cangjie-m138-design-review-loop/SKILL.md`
- `skills/cangjie-m138-element-interactivity/SKILL.md`
- `skills/cangjie-m138-guided-inquiry-boundary/SKILL.md`
- `skills/cangjie-m138-presentation-integrity/SKILL.md`
- `skills/cangjie-m138-scaffolding-fading/SKILL.md`
- `skills/cangjie-m138-three-ledgers-audit/SKILL.md`
- `skills/cangjie-m138-worked-example-first/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare the declared book and central claims with Springer bibliographic records, the 2011 book, the 2006 Kirschner–Sweller–Clark paper, Kalyuga's 2011 germane-load critique, and cognitive-load research summaries. This is not a full page-by-page collation against the exact Chinese translation because the declared `LY.md` manuscript and exact translation are absent.

## Source baseline

The 2011 book *Cognitive Load Theory* is by John Sweller, Paul Ayres, and Slava Kalyuga. The 2006 article “Why Minimal Guidance During Instruction Does Not Work” is a separate work by Paul A. Kirschner, John Sweller, and Richard E. Clark. The modality/redundancy claims also draw on multimedia-learning research associated with Richard Mayer and others. Germane load's status changed: the 2011 Kalyuga article argues that germane load is not a distinct additive source and can be treated as working-memory resources devoted to intrinsic load. These sources should be recorded separately.

## Findings

### SRC-0053 — m138 declared `LY.md` source manuscript and exact edition are not traceable

**Evidence**
- All seven Skills declare `约翰·斯威勒《认知负荷理论》LY.md`.
- The complete recursive education repository main tree contains the seven m138 Skill files but no matching `LY.md`, book folder, or source text.
- Source anchors use internal analysis structures such as “第二节论3/论10”, “第三节M2/M3/M4”, “第四节表4-1”, “表6-1”, and “第七节理性批判”; the exact correspondence to the 2011 book's chapters/pages is not supplied.
- The book metadata says “Sweller et al.” but omits Paul Ayres and Slava Kalyuga, and does not specify the 2011 edition/translation.

**Risk**: medium-high. The source chain cannot be reproduced and author/work attribution is incomplete.

**Required correction**
- Restore/version the exact `LY.md` and identify the 2011 book and exact Chinese translation.
- Record all three authors (Sweller, Ayres, Kalyuga).
- Map internal analysis headings to actual book chapters/pages and label R items P/S/O/T.

### SRC-0054 — m138 blends the 2006 minimal-guidance article and multimedia-learning sources into the 2011 book record

**Evidence**
- m138-guided-inquiry-boundary relies on the 2006 article by Kirschner, Sweller, and Clark, but its only source_book is the 2011 *Cognitive Load Theory*.
- m138-presentation-integrity explicitly borrows the modality/multimedia channel framework associated with Mayer, but its source metadata again lists only Sweller's book.
- The germane-load debate also relies on separate 2010/2011 publications, including Kalyuga's 2011 article.
- These are related bodies of research, not a single-source chapter of the 2011 book.

**Risk**: medium-high. The Skills are cross-source syntheses but appear as if they are all derived from one book.

**Required correction**
- Add separate source records for Kirschner, Sweller & Clark (2006), Mayer's relevant multimedia-learning works, and the 2010/2011 germane-load debate.
- Mark each card's cross-source components explicitly and cite the exact article/book passages.

### METH-0053 — the seven-step “design review loop” is a distiller reconstruction presented as the book's method

**Evidence**
- m138-design-review-loop calls “析任务—估元素—算三本账—选效应—排序列—渐撤支架—验迁移” the book's method and refers to tables 4-1/4-2/4-3.
- The source anchors are internal `LY.md` analysis sections, not independently verified original book pages.
- The seven-step sequence integrates task analysis, element interactivity, load categories, instructional effects, sequencing, fading, and transfer into one audit procedure. It is a coherent synthesis of the theory's design implications, but no evidence reviewed establishes it as a single author-prescribed seven-step procedure.

**Risk**: high for authorship attribution.

**Required correction**
- Label it “蒸馏者依据认知负荷理论重构的七步设计审查”.
- Distinguish source-grounded effects from the analyst's ordering and completion criteria.
- Do not attribute the exact sequence or “省了哪本账” test to the book without precise source passages.

### METH-0054 — the three-ledger model continues to treat germane load as a separate account after acknowledging that it is not an independent additive source

**Evidence**
- m138-three-ledgers-audit correctly notes that the 2010 reformulation treats germane load as working-memory resources devoted to dealing with intrinsic load, not an independent source.
- Its execution steps still ask users to calculate three separate accounts and judge a “找/学比例”, which implies that germane load is independently observable and separately measurable.
- Kalyuga (2011) argues that traditional germane load is not distinguishable from intrinsic load as a separate additive source; the modern two-source interpretation is intrinsic plus extraneous load, with germane describing resources devoted to dealing with intrinsic load.

**Risk**: high for conceptual consistency. The card's caveat and its operational measurement procedure contradict each other.

**Required correction**
- Separate historical triarchic terminology from the later reformulation.
- Do not calculate germane load as a third additive quantity or imply a measurable “find/learn ratio”.
- If retaining “germane”, define it as a description of working-memory resources devoted to learning/intrinsic processing, and cite the model/version being used.

### METH-0055 — m138 worked-example sequence conflates worked examples, completion problems, and goal-free problems

**Evidence**
- m138-worked-example-first prescribes “完整样例→补全问题→无目标练习”, then describes the final stage as independent or “无目标” practice.
- In cognitive load theory, the worked-example effect, completion-problem effect, and goal-free effect are distinct instructional effects with different conditions.
- Goal-free problems are not simply another name for independent practice; they reduce goal-directed search in tasks where a limited set of relevant variables can be calculated. The 2011 book notes that goal-free problems are not suitable for every task, while worked examples were developed as a more generally applicable procedure.

**Risk**: high. The Skill merges distinct effects and can lead to the wrong task design.

**Required correction**
- Separate the three effects and state their different mechanisms/conditions.
- Use “完整样例→完成问题→常规独立练习” as one possible progression, not “goal-free practice” as the default final step.
- Use goal-free problems only when the task structure supports them and the target variables are limited.

### METH-0056 — presentation integrity overgeneralizes modality and redundancy effects and blends CLT with multimedia learning

**Evidence**
- m138-presentation-integrity states “图配口头讲解优于图配屏幕长文字” and “重复呈现同一信息反而有害” as broad rules.
- Modality and redundancy effects are conditional on material, learner expertise, channel capacity, and whether the verbal information is duplicated or needed for comprehension. They are not blanket rules that audio always beats text or that repetition is always harmful.
- The Skill acknowledges that redundancy is not repeated practice, but the headline rules remain too categorical and the card borrows Mayer's multimedia framework without a separate source record.

**Risk**: medium-high. Overgeneralized design rules can remove useful captions, labels, or accessible text alternatives.

**Required correction**
- State the conditions under which modality and redundancy effects are expected.
- Preserve accessibility, learner control, unfamiliar terminology, and cases where on-screen text is needed.
- Distinguish Sweller's cognitive-load effects from Mayer's multimedia-learning principles and cite each source separately.

### METH-0057 — the guided-inquiry Skill simplifies the 2006 debate and under-specifies the boundary between guided and minimally guided inquiry

**Evidence**
- m138-guided-inquiry-boundary says Sweller opposes “minimal guidance”, not inquiry itself, and suggests scaffolded inquiry and guided discovery fit the framework.
- The 2006 paper's title and abstract explicitly critique constructivist, discovery, problem-based, experiential, and inquiry-based teaching when minimally guided. The paper's central boundary is the amount and timing of guidance, especially relative to prior knowledge.
- The Skill's conclusion is directionally plausible, but its “guided inquiry” label does not specify what counts as sufficient guidance or how guidance is evaluated; it also relies on the 2006 article without listing it as a source.

**Risk**: medium. It may create a false impression that the source authors endorse any method labelled “guided inquiry”.

**Required correction**
- Define guidance operationally: task structure, worked examples, prompts, feedback, modelling, and prior-knowledge fit.
- State that the 2006 paper critiques minimally guided versions of inquiry-based methods; do not claim blanket endorsement of guided inquiry.
- Add the 2006 article as a separate source and include counter-evidence where relevant.

### METH-0058 — element-interactivity estimates and scaffolding-fading thresholds are treated as more objective than the theory supports

**Evidence**
- m138-element-interactivity asks users to count interacting elements and sort task difficulty by element count; the card itself notes that element boundaries depend on how the task is segmented.
- m138-scaffolding-fading uses “撤后错误率未显著上升” as a completion threshold, but does not define the task sample, error metric, measurement reliability, or acceptable uncertainty.
- Element interactivity is a relational estimate shaped by prior knowledge and schema organization, not a simple count independent of task representation. Likewise, a single immediate error-rate comparison is not sufficient evidence of durable independent learning or transfer.

**Risk**: medium-high. The tools risk producing false precision from subjective segmentation and under-specified measurement.

**Required correction**
- Report element-interactivity estimates with explicit segmentation rules, learner prior knowledge, task conditions, and uncertainty rather than a bare integer.
- Define the independent performance measure and sample before using error rate as a fading criterion.
- Add delayed retention and transfer checks where the learning objective requires them.

## What is supported

- The 2011 *Cognitive Load Theory* book is authored by Sweller, Ayres, and Kalyuga.
- Element interactivity, worked examples, split-attention, redundancy, modality, and expertise reversal are established effects within the cognitive-load literature, but their conditions matter.
- The 2006 Kirschner–Sweller–Clark paper criticizes minimally guided instruction, especially for novices; guidance benefits recede as prior knowledge increases.
- Germane load's status is historically contested and was reformulated as resources devoted to intrinsic load rather than an independent additive source.
- The Skills' seven-step audit and many operational completion standards are useful syntheses, but need to be identified as distiller-created rather than source-prescribed.

## Sources checked

1. Springer, *Cognitive Load Theory* (2011), authors John Sweller, Paul Ayres, Slava Kalyuga: https://link.springer.com/book/10.1007/978-1-4419-8126-4
2. Kirschner, Sweller & Clark (2006), “Why Minimal Guidance During Instruction Does Not Work”: https://www.tandfonline.com/doi/10.1207/s15326985ep4102_1
3. Kalyuga (2011), “Cognitive Load Theory: How Many Types of Load Does It Really Need?”: https://eric.ed.gov/?id=EJ916566
4. NSW Centre for Education Statistics and Evaluation, *Cognitive Load Theory: Research that Teachers Really Need to Understand*: https://education.nsw.gov.au/content/dam/main-education/about-us/educational-data/cese/2017-cognitive-load-theory.pdf
5. Sweller (2011), “Cognitive Load Theory”, *Psychology of Learning and Motivation*: https://www.sciencedirect.com/science/article/pii/B9780123876911000028
6. Sweller et al. (2023), “The Development of Cognitive Load Theory”: https://link.springer.com/article/10.1007/s10648-023-09817-2

## Disposition

- Reviewed: 7/7 m138 Skills.
- Confirmed findings: 8 (2 source-traceability/source-work issues and 6 conceptual/method-boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact `LY.md` and edition; separate the 2006 guidance paper and Mayer sources; label the seven-step audit as distiller synthesis; repair the germane-load model, goal-free/ worked-example distinction, conditional modality/redundancy rules, and measurement criteria.
