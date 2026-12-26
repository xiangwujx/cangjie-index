# CONFLICT-0029 — Sternberg Beyond IQ Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m148, Robert J. Sternberg, *Beyond IQ: A Triarchic Theory of Human Intelligence* (1985), 7 Skills  
Paths reviewed:
- `skills/cangjie-m148-competing-models/SKILL.md`
- `skills/cangjie-m148-component-diagnosis/SKILL.md`
- `skills/cangjie-m148-definition-reframe/SKILL.md`
- `skills/cangjie-m148-falsifiability-audit/SKILL.md`
- `skills/cangjie-m148-novelty-automatization/SKILL.md`
- `skills/cangjie-m148-tacit-knowledge-demo/SKILL.md`
- `skills/cangjie-m148-three-strategies/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare against the 1985 book's bibliographic record and chapter structure, Sternberg's 1984 “Toward a Triarchic Theory of Human Intelligence” article, and his published discussion of novelty/automatization, contextual intelligence, and componential analysis. Cross-check the m148 comparison with the m138 Cognitive Load Theory cluster. This is not a page-by-page collation against the exact Chinese translation because the declared `LY.md` manuscript and exact edition are absent.

## Source baseline

*Beyond IQ: A Triarchic Theory of Human Intelligence* was published by Cambridge University Press in 1985. Its structure includes the context, experience, and componential subtheories; tests of inductive/deductive reasoning and verbal comprehension; social and practical intelligence; implications for testing; and a methodological appendix on testing componential models.

Sternberg's 1984 paper explicitly describes interfaces among the subtheories. The componential and contextual subtheories are linked through macrocomponents (adaptation, shaping, selection) constituted by microcomponents; the two-facet subtheory links novelty and automatization with contextual functioning. Sternberg also says that, for many but probably not all tasks, novelty and automatization may lie along an experiential continuum. The most informative points for measuring intelligence are early encounters with novelty and later automatization—not a single middle band.

## Findings

### SRC-0118 — m148 declared `LY.md` analysis manuscript and exact Chinese edition are not traceable

**Evidence**
- All seven m148 Skills declare `罗伯特·J.斯腾伯格《超越智商》LY.md`.
- The complete recursive education repository main tree contains the seven m148 Skill files but no matching `LY.md`, book folder, or source text.
- The metadata uses two Chinese titles—`《超越智商》` and `《超越IQ：人类智力的三元理论》`—without consistently identifying the translator, publisher, year, or exact edition.
- Several Skills state that the source was not read page by page and that page numbers remain “待核实”, while audit information reports V1 as verified.

**Risk**: high for source reproducibility and audit reliability.

**Required correction**
- Restore/version the exact `LY.md` and identify the exact Chinese edition/translation.
- Record the 1985 English edition and its full chapter/appendix mapping.
- Correct V1 status until page-level source verification is complete; label R items P/S/O/T.

### SRC-0119 — m148 uses Sternberg's 1984 article and earlier componential research without separate source records

**Evidence**
- m148-falsifiability-audit and m148-novelty-automatization rely on claims and language that are more directly documented in Sternberg's 1984 article “Toward a Triarchic Theory of Human Intelligence”.
- m148-competing-models and m148-component-diagnosis draw on componential analysis research originating in Sternberg's earlier work (including 1977/1983 studies) and the 1985 book's methodological appendix.
- The source metadata records only the 1985 book, so article-level claims, earlier research, and the book's synthesis are not distinguished.

**Risk**: medium-high. The theoretical synthesis is broadly related, but chronology and exact provenance are blurred.

**Required correction**
- Add Sternberg (1984), the original componential-analysis articles, and the 1985 book as separate source records.
- Identify which claims are original research, which are later theoretical synthesis, and which are the distiller's critique.
- Do not cite an internal analysis section as a substitute for an original article/page locator.

### METH-0118 — the novelty–automatization Skill reverses Sternberg's account by claiming the middle segment is most informative

**Evidence**
- m148-novelty-automatization states “太新与太熟都不显智力，中间段最显” and treats novelty and automatization as the two ends of one continuum for all tasks.
- Sternberg's 1984 article says that, for many but probably not all tasks, novelty and automatization may occur along an experiential continuum. It identifies two particularly informative points: (a) when a task is first encountered, and (b) when novelty wears off and automatization begins.
- Sternberg explicitly says performance at other points may be less informative for measuring intellectual level; he does not say that the middle of the continuum is the best point.
- The source also says the same task can measure novelty processing early and automatization later.

**Risk**: high. The Skill's headline reverses the source's measurement logic and can lead to incorrect instructional sequencing.

**Required correction**
- Replace “中间段最显” with the source-grounded distinction: early novelty and later automatization can both be informative, for different reasons.
- Preserve “many but not all tasks”; do not universalize the continuum.
- Distinguish task difficulty, task novelty, processing automatization, and the measurement of intelligence.

### METH-0119 — m148 mischaracterizes Cognitive Load Theory as treating automatization as the final endpoint of teaching

**Evidence**
- m148-novelty-automatization says “斯威勒说自动化是教学终点” and contrasts this with Sternberg's claim that automatization can become a source of rigidity.
- Cognitive Load Theory treats automatization as a way to reduce working-memory demands and free resources for more complex processing; it does not establish that automatization is the final endpoint of all teaching.
- The m138 Skills and their source recheck distinguish automatization as one learning outcome/resource mechanism from broader learning, transfer, and adaptive expertise.
- Sternberg's concern is that novelty processing and automatization can each be relevant to intelligent performance, not that automatization itself necessarily creates rigidity.

**Risk**: high for cross-theory attribution. The contrast creates a false opposition between two theories.

**Required correction**
- Remove the claim that Sweller regards automatization as the teaching endpoint.
- Describe CLT's role more precisely: automatization can free working-memory resources, while instructional goals may also include transfer and adaptive use.
- Label the “automatization may become rigidity” claim as a possible transfer/overlearning risk, not a direct Sternberg law.

### METH-0120 — the falsifiability audit overlooks Sternberg's explicit integration architecture and overstates that the three subtheories lack a connecting mechanism

**Evidence**
- m148-falsifiability-audit says “三面并列无横梁” and claims Chapters 12–13 only restate integration without a mechanism.
- Sternberg's 1984 article explicitly describes interfaces: adaptation, shaping, and selection are macrocomponents constituted by componential microprocesses; novelty and automatization connect experiential functioning with contextual adaptation.
- The 1985 book includes two concluding chapters on integration and implications and a methodological appendix on componential-model testing.
- This does not prove that the integration is fully successful, but it does mean that “no integration mechanism” is too strong without engaging the macro/microcomponent and two-facet connections.

**Risk**: high for fairness and completeness of the critical reading.

**Required correction**
- Rebuild the critique around the actual proposed interfaces and ask whether they are empirically adequate, not whether they exist.
- Distinguish “integration mechanism proposed” from “integration mechanism fully validated”.
- Cite the 1984 article and the 1985 Chapters 12–13 before concluding that the theory lacks a connecting structure.

### METH-0121 — the falsifiability critique treats partial under-specification as near-circularity and underplays Sternberg's stated testable predictions

**Evidence**
- m148-falsifiability-audit frames the theory as “聪明=适应得好=聪明” and calls the definition mildly circular.
- Sternberg's 1984 paper directly discusses falsifiability, parsimony, structural adequacy, empirical adequacy, and quantifiability. It acknowledges that the contextual subtheory is the least specified, but also gives a potential falsifier: straightforward adaptation can be less intelligent than shaping or selection under specified conditions.
- The same article reports quantitative tests of componential models using response-time and response-choice data and discusses internal/external validation.
- The theory's contextual constructs (purpose, relevance, success) remain open to criticism, but this is not equivalent to the entire theory being unfalsifiable or tautological.

**Risk**: high for critical-method accuracy. The critique collapses uneven evidential support across subtheories into a general claim of circularity.

**Required correction**
- Separate the componential, experiential, and contextual subtheories by degree of operationalization and empirical support.
- State the contextual subtheory's under-specification and contested external criteria precisely.
- Treat circularity as a risk in operationalizing “success/adaptation”, not as an established property of the full theory.

### METH-0122 — the tacit-knowledge Skill makes demonstration the “only entry” and treats failure to demonstrate as evidence of luck

**Evidence**
- m148-tacit-knowledge-demo says the only entry to tacit knowledge is to ask for a demonstration and that if a person cannot demonstrate it, the performance was probably luck.
- Sternberg's work on tacit knowledge emphasizes action-oriented, context-specific, often non-explicit knowledge and uses situation-based measures such as tacit-knowledge inventories; demonstration can be one elicitation route but is not the only one.
- Failure to demonstrate under one test condition can reflect task mismatch, anxiety, limited opportunity, communication differences, or the fact that the knowledge is context-specific; it does not establish that prior success was luck.
- The Skill's own description notes that tacit knowledge measurement often relies on self-report and has validity limits, which contradicts the “only entry” rule.

**Risk**: high if used in hiring, promotion, or capability evaluation; it may falsely reject genuine expertise.

**Required correction**
- Treat demonstration as one evidence channel alongside scenario judgment, repeated performance, observation, and contextual history.
- Replace “不会示范＝运气” with “当前示范证据不足，需换情境或补充证据”.
- Keep tacit knowledge distinct from refusal to explain, but do not require a single demonstration format.

### METH-0123 — the “fixed/equal/zero” competing-model labels and “at least three models” rule are not verified as Sternberg's canonical model set

**Evidence**
- m148-competing-models gives fixed, equal, and zero models as examples and requires at least three competing models.
- Sternberg's componential analysis does require an explicit model of task components, parameterization, and model testing; the 1985 methodological appendix is titled “Testing componential models”.
- The Skills do not provide an exact page or original study showing that fixed/equal/zero is Sternberg's named canonical model set or that three alternatives are a universal author requirement.
- The Skill labels some of this as inference, but the execution section can be read as a standard prescribed by the book.

**Risk**: medium-high. The heuristic is useful, but its status as a Sternberg-specific formal rule is unclear.

**Required correction**
- Label the three-model minimum and fixed/equal/zero labels as a distiller experimental-design heuristic unless exact source examples are supplied.
- Cite the original componential-analysis studies for any named model.
- Keep the source principle at the level of explicit competing models, parameterized predictions, and validation.

### METH-0124 — m148 audit status claims V1 source verification while the Skills admit the source was not read page by page

**Evidence**
- All seven Skills' audit metadata report “三重验证：V1 ✓” and claim multiple source anchors.
- The same Skills repeatedly state “解析者未逐页通读原书” and mark page numbers “待核实”; m148-falsifiability-audit also says named opposing views depend on secondary sources that remain to be checked.
- V1 cannot be marked complete if the declared source manuscript is missing and the primary text/page mapping has not been checked.

**Risk**: high for audit integrity. The verification label overstates the actual source-validation work.

**Required correction**
- Change V1 to “部分完成/待核验” until the exact edition and pages are read.
- Keep V2 (transfer usefulness) and V3 (counterintuitive insight) separate from source fidelity; they cannot substitute for V1.
- Do not claim “三重验证完成” where primary-source page verification is still outstanding.

## What is supported

- *Beyond IQ* (1985) is the correct title and its structure includes the three subtheories, tests, implications, and methodological appendix.
- The componential theory distinguishes metacomponents, performance components, and knowledge-acquisition components.
- The contextual theory defines intelligent behavior in terms of purposive adaptation, shaping, and selection of real-world environments relevant to one's life.
- The experiential theory relates novelty processing and automatization; for many but not all tasks they can form an experiential continuum, with early novelty and later automatization both informative.
- Sternberg's 1984 article explicitly addresses the theory's testability and interfaces among subtheories.
- The Skills' diagnostic checklists, hiring procedures, three-model minimum, and cross-theory comparisons may be retained as distiller tools if clearly labelled.

## Sources checked

1. Google Books, Sternberg, *Beyond IQ: A Triarchic Theory of Human Intelligence* (1985), contents and bibliographic record: https://books.google.com/books/about/Beyond_IQ.html?id=jmM7AAAAIAAJ
2. Sternberg (1984), “Toward a Triarchic Theory of Human Intelligence”, *Behavioral and Brain Sciences*: https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/toward-a-triarchic-theory-of-human-intelligence/0DEC250567AE583E8B1097255EEB11F1
3. Sternberg (1984) full article excerpt on novelty/automatization continuum and measurement points: https://gwern.net/doc/iq/1984-sternberg.pdf
4. Sternberg's discussion of practical intelligence and tacit knowledge: https://robert-sternberg.squarespace.com/successful-intelligence
5. Sternberg's componential theory research record (1983): https://www.sciencedirect.com/science/article/pii/001002778390032X

## Disposition

- Reviewed: 7/7 m148 Skills.
- Confirmed findings: 9 (2 source/provenance issues and 7 theory/method/audit issues).
- Original education repository: unchanged.
- Next action: restore the exact `LY.md` and translation; add Sternberg's 1984 and earlier componential research as separate sources; correct the novelty/automatization measurement logic; repair the Sweller comparison; reassess the integration and falsifiability critiques; and downgrade V1 until page-level primary-source verification is complete.
