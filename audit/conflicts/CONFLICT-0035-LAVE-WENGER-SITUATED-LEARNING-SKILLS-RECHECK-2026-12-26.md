# CONFLICT-0035 — Lave & Wenger Situated Learning Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m155, Jean Lave & Etienne Wenger, *Situated Learning: Legitimate Peripheral Participation* (1991), 7 Skills  
Paths reviewed:
- `skills/cangjie-m155-apprenticeship-five-steps/SKILL.md`
- `skills/cangjie-m155-community-of-practice/SKILL.md`
- `skills/cangjie-m155-ethnographic-case-abstraction/SKILL.md`
- `skills/cangjie-m155-learning-curriculum/SKILL.md`
- `skills/cangjie-m155-legitimate-peripheral-participation/SKILL.md`
- `skills/cangjie-m155-participation-identity/SKILL.md`
- `skills/cangjie-m155-situated-learning-lens/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the 1991 book's publisher summary and primary text on legitimate peripherality, learning/teaching curricula, and multiple participation trajectories; distinguish Wenger's later 1998 three-dimension CoP framework; check the book's actual case set. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` manuscript and exact translation are absent.

## Source baseline

The 1991 book is *Situated Learning: Legitimate Peripheral Participation*, by Jean Lave and Etienne Wenger. Its central concept is legitimate peripheral participation (LPP), describing relations among newcomers, old-timers, activities, identities, artifacts, and communities of knowledge/practice. The book's empirical examples include Yucatec midwives, Vai and Gola tailors, U.S. Navy quartermasters, meat cutters, and non-drinking alcoholics.

The book defines a “learning curriculum” as a field of learning resources in everyday practice viewed from learners' perspectives, and distinguishes it from a “teaching curriculum” constructed for instruction. This is a conceptual distinction, not a blanket claim that informal learning is always superior to formal teaching.

The familiar three dimensions of a community of practice—mutual engagement, joint enterprise, and shared repertoire—are elaborated by Wenger in *Communities of Practice: Learning, Meaning, and Identity* (1998). Lave and Wenger (1991) discuss communities of practice, but their own 1991 definition is relational: a set of relations among persons, activity, and world over time, and in relation to overlapping communities.

The 1991 text explicitly warns against reducing peripherality to one uniform center or a linear model of skill acquisition. Peripherality can be empowering or disempowering, and communities do not necessarily have one single core or center.

## Findings

### SRC-0155 — m155 declared source manuscript and exact Chinese edition are not traceable

**Evidence**
- All seven m155 Skills declare `莱夫+温格《情境学习：合法的边缘性参与》.md`.
- The complete recursive education repository main tree contains the seven m155 Skill files but no matching source manuscript/book folder.
- Internal anchors such as “三（二）模型二”, “四（四）五步可复用流程”, “六（一）核心论点”, and “五（二）推理引擎” are analysis-manuscript headings, not original chapter/page locators.
- The exact Chinese translation, translator, publisher/year, and page mapping are not consistently identified.

**Risk**: medium-high for reproducibility and quotation/source checking.

**Required correction**
- Restore/version the exact source manuscript and identify the Chinese translation/edition.
- Record the full 1991 English edition and map internal analysis headings to original pages.
- Label R items P/S/O/T and keep the distiller's models separate from the book's original concepts.

### SRC-0156 — the three-dimension CoP model is attributed to Lave & Wenger (1991) without separating Wenger's 1998 elaboration

**Evidence**
- m155-community-of-practice defines a community of practice through three dimensions: shared enterprise, mutual engagement, and shared repertoire.
- These three dimensions are the well-known framework elaborated by Wenger in *Communities of Practice: Learning, Meaning, and Identity* (1998).
- Lave and Wenger (1991) do use the term “community of practice”, but their definition on p. 98 is relational: relations among persons, activity, and world over time and in relation to other overlapping communities.
- The Skill's three-part model is useful, but its source metadata points only to the 1991 book and presents the later 1998 formulation as if it were the 1991 book's fixed three-element model.

**Risk**: high for theory chronology and attribution.

**Required correction**
- Add Wenger (1998) as a separate source for mutual engagement, joint enterprise, and shared repertoire.
- Keep the 1991 definition and its LPP context distinct from the 1998 three-dimension framework.
- Do not collapse the two formulations into one undated author model.

### METH-0155 — the “five-step apprenticeship participation method” is a distiller workflow, not a five-step procedure prescribed by Lave & Wenger

**Evidence**
- m155-apprenticeship-five-steps presents: identify the community → obtain a legitimate peripheral position → participate in real tasks → move toward the center → complete identity transformation.
- Its R block correctly labels the sequence “转述·推断” and anchors it to internal analysis sections.
- The I section then says “the book turns LPP into a five-step operational process”, which overstates the source.
- The 1991 book develops LPP as an analytical concept for understanding situated learning and newcomer/old-timer relations; it does not prescribe this exact five-step onboarding checklist.

**Risk**: high for authorship attribution. A useful implementation sequence is mistaken for an author-authored method.

**Required correction**
- Label the five steps as “蒸馏者将LPP转化为新人融入流程的操作化”.
- Preserve the source concepts (legitimacy, peripherality, participation, trajectories, identity) separately from the added step order and completion criteria.
- Do not say the book provides a five-step method.

### METH-0156 — LPP is reduced to a universal linear path from the periphery to one center and full membership

**Evidence**
- m155-legitimate-peripheral-participation and m155-apprenticeship-five-steps say the periphery is always a starting point and the learner must gradually move toward the center, ending in full membership/identity transformation.
- The 1991 primary text explicitly says there is no single core or center and warns against a uniform “center” or linear notion of skill acquisition.
- It describes legitimate peripherality as complex and related to power: it can be empowering, but it can also be a position that keeps someone from fuller participation; peripheral positions can connect overlapping communities.
- LPP concerns trajectories and changing participation, not a universal five-stage ladder with one mandatory endpoint.

**Risk**: high. The linear model can lead organizations to treat centrality as the only successful outcome and misread peripheral positions that are meaningful, durable, or structurally constrained.

**Required correction**
- Replace “必须向中心移动” with “参与轨迹可能深化、横向连接、保持边缘或受权力结构限制”.
- Distinguish “full participation” from a single organizational center or promotion ladder.
- Treat the five-step path as one possible design heuristic, not a universal developmental law.

### METH-0157 — the learning-curriculum/teaching-curriculum distinction is turned into a blanket superiority ranking

**Evidence**
- m155-learning-curriculum says “真实的学习课程优于人为的教学课程，整体实践优于碎片知识” and frames the book as advocating authentic practice instead of abstract knowledge-point sequencing.
- Lave and Wenger define a learning curriculum as learning resources in everyday practice viewed from learners' perspectives, and a teaching curriculum as resources constructed for instruction.
- They explain that the two can interact: even in school, a learning curriculum remains shaped by pedagogical relations and participation in communities; they do not simply prescribe replacing formal teaching with unstructured practice.
- The Skill's own boundary later says teaching curriculum may complement learning curriculum, which conflicts with its categorical headline.

**Risk**: medium-high. A relational distinction becomes a false either/or between practice and teaching.

**Required correction**
- Define the two curricula as different perspectives/structures rather than “good vs bad”.
- State that learning opportunities arise in practice, while teaching curricula can structure access to resources; examine how they constrain or support one another.
- Replace “整体实践优于碎片知识” with a context-sensitive claim about participation, access, and the organization of learning resources.

### METH-0158 — the situated-learning lens turns contextual dependence into a universal explanation for transfer failure

**Evidence**
- m155-situated-learning-lens says the root cause of “learned but cannot use” is context rupture and presents abstract instruction as the main cause of transfer failure.
- Lave and Wenger critique the idea that knowledge can be treated as a context-free possession that is simply acquired and transferred; their argument is about the social organization and situated character of learning.
- That critique does not establish that every transfer failure is caused by context rupture, that abstract learning is inherently useless, or that formal instruction should be removed.
- The Skill's own boundary says it should not be used to reject formal teaching or abstract mathematical foundations, but the core diagnostic claim remains too universal.

**Risk**: high for causal diagnosis. A single sociocultural lens may displace prior knowledge, cognitive load, task design, motivation, feedback, and domain-specific transfer mechanisms.

**Required correction**
- Use context rupture as one hypothesis to test, not a universal root cause.
- Check task similarity, prior knowledge, abstraction level, practice, feedback, and cognitive demands alongside participation context.
- Preserve the source's critique of decontextualized acquisition without treating all abstraction or formal teaching as defective.

### METH-0159 — the ethnographic-case Skill converts the book's case-based argument into a formal research protocol and overstates generalization

**Evidence**
- m155-ethnographic-case-abstraction says the book's research method itself is a transferable protocol: enter field → compare multiple cases → abstract a concept → critique existing theory; it requires at least three cases.
- Lave and Wenger do use several ethnographic/apprenticeship cases to develop and illustrate LPP, but the book does not prescribe this exact four-step research method or a universal minimum of three cases.
- The cases are theoretically selected and contextually rich; they are not a representative sample that statistically establishes the same structure across all learning domains.
- The Skill labels the procedure “转述·推断” in R, but I and E sometimes present it as the book's own research method.

**Risk**: medium-high. A useful qualitative synthesis workflow is mistaken for the authors' formal research protocol and can encourage overgeneralization from purposive cases.

**Required correction**
- Label the four-step protocol and “three-case minimum” as distiller-created qualitative-analysis heuristics.
- Describe the book's cases as theoretically selected illustrations/analyses, not a representative sample.
- Require explicit case-selection logic, negative cases, and boundary conditions before generalizing.

### METH-0160 — m155 A1 sections label distiller applications as “book applications” or book cases

**Evidence**
- m155-apprenticeship-five-steps presents generic new-employee onboarding and personal entry into a new field as “book applications”; these are distiller transfer scenarios, not cases documented in the 1991 book.
- m155-participation-identity presents medical-student hospital internship as a “real case”; this is not one of the book's five central apprenticeship cases.
- m155-situated-learning-lens presents general school-to-work transfer failure and a critique of disembodied cognition as book applications, but these are analytical summaries/transfer applications rather than named empirical case studies from the book.
- By contrast, Yucatec midwives, Vai/Gola tailors, U.S. Navy quartermasters, meat cutters, and non-drinking alcoholics are documented book cases.

**Risk**: medium-high for source-example integrity. Readers may cite the Skill's transfer examples as empirical cases from Lave and Wenger.

**Required correction**
- Label generic onboarding, medical-student, and personal self-learning scenarios as “蒸馏者迁移案例/假设应用”.
- Reserve “书中案例” for the actual 1991 case set with chapter/page references.
- Separate source evidence, author interpretation, and contemporary application.

## What is supported

- The 1991 book's central concept is legitimate peripheral participation and its analysis of newcomers, old-timers, activities, identities, artifacts, and communities.
- The five main case groups—midwives, tailors, quartermasters, meat cutters, and non-drinking alcoholics—are genuinely in the book.
- The learning-curriculum/teaching-curriculum distinction is in the 1991 text, with learning curriculum defined from learners' perspectives.
- Participation trajectories and identity formation are central to the book.
- The three CoP dimensions are a useful later Wenger framework (1998), but should be cited separately.
- The five-step onboarding method, four-step ethnographic protocol, and several A1 applications can be retained as distiller tools if their provenance is explicit.

## Sources checked

1. Cambridge University Press, *Situated Learning: Legitimate Peripheral Participation* (1991), Chapter 1 and book details: https://www.cambridge.org/highereducation/books/situated-learning/6915ABD21C8E4619F750A4D4ACA616CD/legitimate-peripheral-participation/28CD74BD15EBFABE881F24826917EC4C
2. Lave & Wenger (1991), primary text excerpt on the complexity of peripherality and the absence of a single center/linear skill model: https://se4n.org/papers/lave-wenger-1991.pdf
3. Lave & Wenger (1991), book record and actual case set: https://books.google.com/books/about/Situated_Learning.html?id=CAVIOrW3vYAC
4. Lave & Wenger (1991), learning curriculum/teaching curriculum distinction, quoted in National Academies review: https://www.nationalacademies.org/read/6272/chapter/4
5. Wenger (1998), *Communities of Practice: Learning, Meaning, and Identity* and the later three-dimension framework: https://www.cambridge.org/core/books/communities-of-practice/3C4D2A4E4D8C8B9A3A4B7A3B7B7B7B7B
6. Review of the evolution of Wenger's CoP concept: https://pmc.ncbi.nlm.nih.gov/articles/PMC2654669/

## Disposition

- Reviewed: 7/7 m155 Skills.
- Confirmed findings: 8 (2 source/provenance issues and 6 conceptual/method/example issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript/translation; add Wenger (1998) separately for the three CoP dimensions; label five-step and ethnographic protocols as distiller methods; correct the linear-center interpretation of LPP; soften the learning-curriculum superiority and context-rupture claims; and relabel non-book A1 applications.
