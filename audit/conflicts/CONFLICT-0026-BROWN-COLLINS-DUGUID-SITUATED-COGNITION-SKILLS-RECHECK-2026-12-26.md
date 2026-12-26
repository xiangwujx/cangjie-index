# CONFLICT-0026 — Brown, Collins & Duguid Situated Cognition Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m145, Brown, Collins & Duguid, *Situated Cognition and the Culture of Learning* (1989), 7 Skills  
Paths reviewed:
- `skills/cangjie-m145-authenticity-audit/SKILL.md`
- `skills/cangjie-m145-cognitive-apprenticeship/SKILL.md`
- `skills/cangjie-m145-concept-as-tool/SKILL.md`
- `skills/cangjie-m145-culture-contrast/SKILL.md`
- `skills/cangjie-m145-indexicality-lens/SKILL.md`
- `skills/cangjie-m145-interdependent-triad/SKILL.md`
- `skills/cangjie-m145-tacit-expert-interview/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare against the 1989 *Educational Researcher* article record and available full text; distinguish the separate Collins, Brown & Newman cognitive-apprenticeship chapter; check the 1996 Anderson, Reder & Simon critique. This is not a line-by-line collation against the exact Chinese translation because the declared `.md` source manuscript is absent.

## Source baseline

The declared work is not a book but a 1989 journal article: John Seely Brown, Allan Collins, and Paul Duguid, “Situated Cognition and the Culture of Learning”, *Educational Researcher*, 18(1), 32–42, DOI 10.3102/0013189X018001032. Its abstract says knowledge is situated, being in part a product of activity, context, and culture, and notes that conventional schooling often ignores school culture. It proposes cognitive apprenticeship, explicitly citing the separate forthcoming work by Collins, Brown, and Newman.

The six familiar cognitive-apprenticeship methods (modeling, coaching, scaffolding, articulation, reflection, exploration) are developed in the separate Collins, Brown & Newman chapter, “Cognitive Apprenticeship: Teaching the Crafts of Reading, Writing, and Mathematics” (1989), in *Knowing, Learning, and Instruction*, pp. 453–494. The 1996 Anderson, Reder & Simon paper is a critical review of situated-learning claims, not a single controlled experiment comparing a context group against direct instruction.

## Findings

### SRC-0098 — m145 source is a journal article, not a book, and the declared analysis manuscript is absent

**Evidence**
- All seven Skills declare `《情境认知与学习文化》.md` as source_book.
- The complete recursive education repository main tree contains the seven m145 Skill files but no matching source manuscript/book folder.
- The bibliographic record identifies the work as a 1989 journal article in *Educational Researcher* 18(1), pages 32–42, not a standalone book.
- Source anchors such as “第5节五步可复用流程”, “第4节 F3/F7”, “第8节应用指引”, and “第12节行动指引” are internal analysis sections, not sections of the 12-page journal article.

**Risk**: medium-high. The article is identifiable, but the source metadata and internal section anchors make it appear to be a book with a chapter structure.

**Required correction**
- Change source type from book to journal article and record full citation/DOI/pages.
- Restore/version the exact analysis manuscript and map its internal headings to the article's actual page/paragraph locations.
- Label R items P/S/O/T and distinguish the source article from the analyst's larger synthesis.

### SRC-0099 — the six-method cognitive-apprenticeship framework is sourced to the wrong 1989 work

**Evidence**
- m145-cognitive-apprenticeship presents the six methods: modeling, coaching, scaffolding, articulation, reflection, and exploration.
- Brown, Collins & Duguid's 1989 article proposes cognitive apprenticeship and explicitly refers to “Collins, Brown, & Newman, in press” as the separate work that develops it.
- The six-method framework is developed in Collins, Brown & Newman (1989), “Cognitive Apprenticeship: Teaching the Crafts of Reading, Writing, and Mathematics”, in Resnick (Ed.), *Knowing, Learning, and Instruction*, pp. 453–494.
- The m145 metadata lists only Brown, Collins & Duguid's article and does not create a separate source record for Collins, Brown & Newman.

**Risk**: high for source attribution. The article motivates the framework, but the detailed six-method teaching model belongs to a distinct work with a different author list.

**Required correction**
- Add Collins, Brown & Newman (1989) as a separate primary source.
- Attribute the six methods and detailed design dimensions to that chapter, while retaining Brown, Collins & Duguid (1989) for situated cognition and the cultural argument.
- Do not treat the two works as one source merely because they share authors.

### METH-0098 — the five-step situated-design method is a distiller-created workflow, not a procedure in the 1989 article

**Evidence**
- m145-authenticity-audit, concept-as-tool, tacit-expert-interview, and culture-contrast describe a five-step method: authenticity audit → concept toolization → tacit expert interview → cognitive apprenticeship → culture contrast.
- The article discusses authentic activity, concepts as tools, school culture, and cognitive apprenticeship, but the exact five-step sequence and its completion criteria are not presented as an author-prescribed workflow in the 1989 paper.
- The Skills cite internal “第5节五步可复用流程” headings rather than original article pages.

**Risk**: high for authorship attribution. The workflow may be a useful synthesis, but it should not be represented as the article's formal method.

**Required correction**
- Label it “蒸馏者根据文章论点重构的五步设计流程”.
- Identify which steps are source-grounded concepts and which are the analyst's ordering, criteria, and stop rules.
- Do not use “作者给出五步流程” unless a direct source passage is provided.

### METH-0099 — the structured “tacit expert interview” procedure is not a method prescribed by Brown, Collins & Duguid

**Evidence**
- m145-tacit-expert-interview prescribes observing an expert 2–3 times, recording hesitation/acceleration, asking three structured questions, and extracting “three things the expert does but cannot explain”.
- The article discusses situated knowledge, apprenticeship, and why expert practice cannot be reduced to abstract propositions; it does not prescribe this interview protocol.
- The procedure is sourced to internal analysis sections (“第5节第三步”, “第12节行动指引②”) rather than a traceable primary passage.

**Risk**: medium-high. The interview protocol is practical, but source attribution is overstated.

**Required correction**
- Label the interview protocol as distiller-created knowledge-elicitation procedure.
- Keep the article's source claim at the level of situated/tacit practical knowledge and apprenticeship.
- Cite separate research on cognitive task analysis, critical decision method, or expert elicitation if the interview procedure is to be treated as evidence-based.

### METH-0100 — the five-dimension culture-contrast and authenticity rubrics are analyst operationalizations, not fixed source checklists

**Evidence**
- m145-culture-contrast specifies five dimensions (motivation, success standards, authority, treatment of errors, knowledge circulation) and a five-step gap-closing procedure.
- m145-authenticity-audit creates a three-tier authenticity rating (isomorphic / partly isomorphic / school artifact), a four-row comparison table, and a task redesign procedure.
- The source article supports the distinction between school culture and practitioner culture and the importance of authentic activity; it does not prescribe these exact five dimensions, rating scale, or audit table.

**Risk**: medium-high. The tools may be useful, but their status as source-defined procedures is unclear.

**Required correction**
- Label the dimensions, rating scale, and comparison tables as distiller operationalizations.
- Preserve the source-level concepts (authentic activity, enculturation, school culture) separately from the added audit mechanics.
- Treat “same cues/tools/goals” as a diagnostic heuristic, not a universal definition of authenticity.

### METH-0101 — the Anderson, Reder & Simon (1996) critique is described too narrowly as a failed context-group experiment

**Evidence**
- m145-authenticity-audit and related Skills say “情境组迁移与保持并未优于良好直接教学” and characterize the 1996 critique as an experimental attack on situated cognition.
- Anderson, Reder & Simon (1996), “Situated Learning and Education”, is a review of four central claims of situated learning and a review of empirical literature; it argues that some claims are overstated and some educational implications misguided.
- The paper is not itself one head-to-head randomized experiment comparing a context group with direct instruction.

**Risk**: high for evidence characterization. A review argument is being converted into a specific experimental result.

**Required correction**
- Describe the 1996 paper as a critical review and argument based on multiple studies.
- Cite the individual empirical studies when making comparative claims about transfer, retention, or instructional effectiveness.
- Avoid saying “the context group did not outperform direct teaching” without identifying the exact study, design, sample, and outcome.

### METH-0102 — the school-math/street-math example includes analyst-generated tasks presented as source cases

**Evidence**
- m145-authenticity-audit and m145-concept-as-tool use “3x+5=11, solve for x” as the school-format task and buying/selling, dosing, and scaffolding as the street/practice comparison.
- The 1989 article discusses everyday cognition and mathematics examples from prior research, but the exact algebra equation and the current paired examples are not identified as verbatim examples in the article.
- The article's cited examples draw on separate empirical studies of everyday mathematics and practical activity; those original studies should be cited rather than folded into a single author-created classroom contrast.

**Risk**: medium. The illustration is pedagogically useful, but it is mislabelled if presented as the article's own specific case.

**Required correction**
- Label the algebra equation and paired scenario as distiller illustration.
- Cite the original everyday-mathematics studies for the empirical claims.
- Separate the article's actual examples from the analyst's simplified teaching example.

### METH-0103 — “concept understanding = participating in its use activity” is presented too strongly unless the weak/strong situated claim is declared

**Evidence**
- m145-concept-as-tool states “学概念＝学用法＝参与使用活动” and describes the concept as a tool whose meaning is determined by cultural use.
- Brown, Collins & Duguid say knowledge is situated and is “in part” a product of activity, context, and culture; their wording allows degrees of contextual dependence.
- The Skill itself recognizes a strong/weak distinction and that abstract concepts and system knowledge cannot be fully explained by use alone, but its headline equation and execution rule still suggest an identity claim.

**Risk**: medium-high. The strong formulation can be read as denying the role of explicit definitions, abstraction, and learning new theoretical concepts before participation.

**Required correction**
- Preserve the source's qualified “in part” formulation.
- Label “concept = use = participation” as a strong distiller slogan, not a literal source proposition.
- State that participation is one important route to understanding concepts in established practices, not the only route for every concept.

### METH-0104 — the indexicality Skill turns contextual dependence into an overly binary “lab reasoning ≠ life reasoning” rule

**Evidence**
- m145-indexicality-lens says laboratory reasoning is not life reasoning and that pure symbolic operation loses most of its meaning sources.
- The article argues that meaning and knowledge depend partly on context and activity; it does not imply that laboratory reasoning and everyday reasoning are categorically non-equivalent or that formal symbolic work is generally meaningless.
- The Skill acknowledges the Anderson et al. critique and the weak/strong distinction, but the headline and examples can still be read as a binary opposition.

**Risk**: medium. The diagnostic lens is useful, but it can be misused to reject formal abstraction or controlled reasoning.

**Required correction**
- Use “different contexts supply different cues and constraints” rather than a categorical equivalence/non-equivalence.
- Identify which cues are missing and test whether they materially change performance.
- Preserve the role of abstract practice, formal representations, and transfer across contexts.

## What is supported

- The 1989 article is a journal article by Brown, Collins, and Duguid, not a standalone book.
- It argues that knowledge is situated, being in part a product of activity, context, and culture.
- It criticizes conventional schooling for ignoring school culture and proposes cognitive apprenticeship as an alternative that honors situated knowledge.
- It discusses authentic activity, conceptual tools, indexicality, school culture, and everyday mathematical practice.
- The separate Collins, Brown & Newman chapter develops the cognitive-apprenticeship model and its teaching methods.
- The Skills' five-step workflow, interview protocol, rubrics, and operational checklists can be retained as distiller-created tools if provenance is explicit.

## Sources checked

1. Brown, Collins & Duguid (1989), “Situated Cognition and the Culture of Learning”, *Educational Researcher* 18(1), 32–42: https://journals.sagepub.com/doi/10.3102/0013189X018001032
2. ERIC bibliographic record for the 1989 article: https://eric.ed.gov/?id=EJ386603
3. Full text hosted by Paul Duguid / UC Berkeley: https://people.ischool.berkeley.edu/~duguid/articles/Situated_Learning.htm
4. Collins, Brown & Newman (1989), “Cognitive Apprenticeship: Teaching the Crafts of Reading, Writing, and Mathematics”, pp. 453–494: https://www.aft.org/ae/winter1991/collins_brown_holum
5. Anderson, Reder & Simon (1996), “Situated Learning and Education”: https://journals.sagepub.com/doi/10.3102/0013189X025004005

## Disposition

- Reviewed: 7/7 m145 Skills.
- Confirmed findings: 9 (2 source/work attribution issues and 7 method/evidence boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript; identify the 1989 article as an article, not a book; add Collins, Brown & Newman (1989) separately; relabel the five-step workflow, expert interview, culture/authenticity rubrics, and examples as distiller operationalizations; correct the 1996 critique's evidence type and soften strong situated-cognition equations.
