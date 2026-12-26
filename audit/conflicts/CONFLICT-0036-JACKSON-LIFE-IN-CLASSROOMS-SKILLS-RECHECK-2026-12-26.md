# CONFLICT-0036 — Philip W. Jackson Life in Classrooms Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m156, Philip W. Jackson, *Life in Classrooms* (1968; 1990 reissue with new introduction), 7 Skills  
Paths reviewed:
- `skills/cangjie-m156-classroom-observation-five-steps/SKILL.md`
- `skills/cangjie-m156-four-critical-lens/SKILL.md`
- `skills/cangjie-m156-hidden-curriculum-awareness/SKILL.md`
- `skills/cangjie-m156-power-attention-lens/SKILL.md`
- `skills/cangjie-m156-praise-economy/SKILL.md`
- `skills/cangjie-m156-three-feature-scan/SKILL.md`
- `skills/cangjie-m156-waiting-audit/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the 1968 book's original structure and the 1990 reissue's new introduction; verify Jackson's three classroom facts, the four “unpublicized” features of the daily grind, his observation process, and the hidden-curriculum term history. Distinguish later critiques by Apple, Willis, Mehan, and Stigler from the 1968 source.

## Source baseline

*Life in Classrooms* was first published in 1968 by Philip W. Jackson; the 1990 Teachers College Press edition is a reissue with a new introduction. Its chapter structure is: “The Daily Grind”, “Students' Feelings about School”, “Involvement and Withdrawal in the Classroom”, “Teachers' Views”, and “The Need for New Perspectives”.

Jackson explicitly identifies three facts of classroom life: **crowds, praise, and power**. He also describes four less-publicized features of the daily grind: **delay, denial, interruption, and social distraction**. Waiting is discussed under delay and crowding; it is not a separate “time-structure chapter”.

Jackson's own account of his observation process is exploratory. He initially had no clear idea what to look for or how to proceed; he counted teacher movements/interactions, then became immersed in classroom content and later interpreted what he had seen. He describes interpretation as unpredictable, not as a fixed five-step protocol.

The book uses the term “hidden curriculum” and links it to crowds, praise, and power. Jackson had already used the term in a 1966 article; he is widely credited with coining/first formulating the term, although the broader idea has antecedents in earlier work on socialization and collateral learning.

## Findings

### SRC-0161 — m156 declared source manuscript and exact edition are not traceable

**Evidence**
- All seven m156 Skills declare `菲利普·W·杰克逊《课堂生活》@.md`.
- The complete recursive education repository main tree contains the seven m156 Skill files but no matching source manuscript/book folder.
- The Skills refer to internal headings such as “F1-F4框架”, “8.模型3表扬经济学”, “7.具名对手四人”, and “时间结构章”; these are analysis-manuscript anchors, not the original book's chapter/page structure.
- The Skills do not consistently distinguish the original 1968 edition from the 1990 reissue with a new introduction.

**Risk**: medium-high for reproducibility and source-structure accuracy.

**Required correction**
- Restore/version the exact source manuscript and specify whether the source is the 1968 first edition or the 1990 reissue.
- Map internal analysis headings to the actual chapters/pages: The Daily Grind; Students' Feelings about School; Involvement and Withdrawal in the Classroom; Teachers' Views; The Need for New Perspectives.
- Label R items P/S/O/T and do not treat internal “F1-F4” labels as original chapter structures.

### SRC-0162 — the hidden-curriculum Skill incorrectly says the concept was not Jackson's invention

**Evidence**
- m156-hidden-curriculum-awareness warns readers not to think Jackson invented the hidden-curriculum concept, saying the book merely popularized it.
- Jackson used the term in a 1966 article and explicitly used it in *Life in Classrooms* (1968), where he says crowds, praise, and power collectively form a hidden curriculum.
- Reference works commonly credit Jackson with coining or first formulating the term in 1968; other scholars note conceptual antecedents and parallel developments (including Snyder's 1971 work).
- The correct historical distinction is between the **term/first explicit formulation** and the **broader intellectual antecedents**, not a categorical claim that Jackson did not originate it.

**Risk**: medium-high for intellectual history.

**Required correction**
- Replace “not invented by Jackson” with: “Jackson is commonly credited with coining/first formulating the term; the broader idea has antecedents in earlier work on socialization, institutional routines, and collateral learning.”
- Distinguish Jackson's 1966 use, the 1968 book formulation, and later development by Snyder and critical curriculum theorists.
- Cite the 1966 article and 1968 book pages.

### METH-0161 — the five-step classroom-observation procedure is a distiller protocol, not Jackson's own observation method

**Evidence**
- m156-classroom-observation-five-steps presents: time structure → people structure → evaluation economy → power structure → hidden curriculum.
- Its R block correctly marks the five-step sequence as “转述·推断” and anchors it to internal analysis sections.
- The I section then calls it “本书概念框架的操作化落地” and the A1 section labels it a “book application”, which can be read as an author-prescribed method.
- In the 1990 reissue's introduction, Jackson says he initially had no idea what to look for or how to proceed; he began with exploratory counting/timing, later shifted from mechanical observation to content and interpretation, and describes the interpretive process as unpredictable.

**Risk**: high for method attribution. A useful observation tool is mistaken for Jackson's formal procedure and contradicts his account of how the research developed.

**Required correction**
- Label the five-step sequence as a distiller-created observation protocol derived from Jackson's concepts.
- Keep Jackson's actual research process separate: exploratory field observation, early counting/timing, immersion in content, reflective interpretation.
- Do not describe the five steps as the book's own method.

### METH-0162 — the four critical lenses are later external critiques, not “four named opponents” in the 1968 book

**Evidence**
- m156-four-critical-lens organizes Apple (politicization), Willis (resistance), Mehan (interaction), and Stigler/TIMSS (discipline/content) as four corrective lenses arising from Jackson's book.
- These scholars and works postdate the 1968 book; they cannot be “named opponents” or a four-part correction set explicitly provided by Jackson.
- The comparisons are potentially valuable: Apple develops political-economy critiques of curriculum, Willis documents student resistance, Mehan analyzes interactional order, and Stigler/Hiebert study subject-matter/cultural differences.
- The Skill's A1 section labels Apple and Willis critiques as “book applications”, while its source locator points to an internal analysis section rather than Jackson's text.

**Risk**: high for chronology and source attribution. A later critical dialogue is represented as part of the original book's own framework.

**Required correction**
- Rename the section “后续理论批评/外部比较”.
- Add separate primary source records for Apple, Willis, Mehan, and Stigler/Hiebert.
- Do not call them Jackson's named opponents or book applications unless the 1968 text explicitly cites them (which it cannot for later works).

### METH-0163 — the “praise economy/currency” model is a distiller metaphor, not Jackson's own named framework

**Evidence**
- m156-praise-economy says Jackson puts praise into an economic framework: praise is classroom currency, self-esteem is marketized, and praise inflation/scarcity determines value.
- Jackson discusses evaluation, praise/reproof, teacher/peer/self-judgment, public/private evaluation, and students' strategies for gaining approval or avoiding censure.
- The original text does not establish a formal “praise economy” model or use inflation/scarcity as its analytical mechanism. The word “currency” appears in an unrelated phrase (“wide currency in educational discussions”) about intrinsic/extrinsic motivation.
- The Skill's “inflation/shortage” and “self-esteem market” are useful distiller metaphors but are not the author's explicit theory.

**Risk**: medium-high. The metaphor can be mistaken for an original Jackson concept and overstate the economic structure of his analysis.

**Required correction**
- Label “praise economy”, “currency”, “inflation”, and “scarcity” as distiller metaphors/operationalizations.
- Attribute to Jackson only the source-grounded analysis of evaluation, praise/reproof, public/private judgment, and student adaptation.
- If applying Deci's overjustification effect, cite Deci's research separately rather than calling it a direct Jackson continuation.

### METH-0164 — the power-attention Skill shifts Jackson's “command over student attention” into “who receives teacher attention”

**Evidence**
- m156-power-attention-lens defines power as “attention allocation” and asks who receives the teacher's attention.
- Jackson does explicitly write that “at the heart of the teacher's authority is his command over the student's attention”: students are expected to attend to certain matters, and much of the teacher's energy is spent ensuring this.
- That is a claim about the teacher's authority to direct/control student attention. The distribution of teacher attention among individual students is also discussed in the crowding/delay analysis, but it is not identical to the power concept.
- The Skill combines two related but distinct mechanisms: crowding creates scarcity of teacher attention; power gives the teacher authority to direct students' attention and actions.

**Risk**: medium-high. The Skill conflates two of Jackson's three features and changes the direction of the attention relation.

**Required correction**
- Distinguish “teacher controls what students must attend to” (power/authority) from “students compete for scarce teacher attention” (crowds/delay).
- Use “attention control” for Jackson's direct power claim; label “attention allocation among students” as a distiller extension from the crowding analysis.
- Preserve the three-feature distinction: crowds, praise, power.

### METH-0165 — the waiting audit invents a separate “time-structure chapter” and overstates the source status of its audit protocol

**Evidence**
- m156-waiting-audit cites a “时间结构章【推断】” and describes a formal waiting/time audit as if it were an author-defined chapter/method.
- The 1968 book's actual Chapter 1 is “The Daily Grind”. It identifies four under-noticed features: delay, denial, interruption, and social distraction.
- The text explicitly says much student time is spent waiting, describes turn-taking and waiting for teacher help, and explains that delay is one consequence of living in a crowd.
- Jackson does not prescribe the Skill's five-step measurement protocol or a formal “waiting audit”; those are distiller operationalizations.

**Risk**: medium-high. The underlying observation is well supported, but the source chapter and method status are inaccurate.

**Required correction**
- Cite Chapter 1 “The Daily Grind”, especially the discussion of delay/waiting, rather than a non-existent “time structure chapter”.
- Label the five-step waiting audit as a distiller tool built from Jackson's observations.
- Keep “waiting may be beneficial or in vain” as the source-grounded distinction; label “effective/ineffective waiting” categories as the operationalization.

### METH-0166 — several A1 sections present external applications or internal procedures as book cases

**Evidence**
- m156-classroom-observation-five-steps calls the five-step protocol itself a book application, although it is a distiller-created procedure.
- m156-four-critical-lens labels Apple and Willis's later works as book applications, though they are post-1968 external critiques.
- m156-power-attention-lens uses a meeting-design example as “book application”; m156-waiting-audit uses a family time audit; m156-praise-economy uses praise inflation/scarcity as a model application. These are transfer scenarios, not empirical cases from Jackson's book.
- m156-three-feature-scan describes “one teacher and forty students” as a book case; Jackson's introduction describes the elementary teacher managing approximately 25 or 30 children, not a documented forty-student case in the cited passage.
- The genuine source examples include crowded classrooms, waiting for turns/teacher help, public evaluation, teacher authority, and the hidden curriculum of crowds/praise/power.

**Risk**: medium-high for source-example integrity.

**Required correction**
- Move meeting, family, praise-inflation, and five-step-protocol examples to “蒸馏者迁移案例/假设应用”.
- Keep Apple/Willis under “后续理论批评”.
- Replace the “40 students” figure with the exact source count where cited, or label it as a hypothetical example.
- Reserve “书中案例” for documented observations with original chapter/page references.

## What is supported

- Jackson explicitly identifies crowds, praise, and power as three facts of classroom life.
- He links these features collectively to the hidden curriculum.
- The book discusses delay, denial, interruption, social distraction, waiting for turns, waiting for teacher attention, public/private evaluation, praise/reproof, and unequal teacher authority.
- Jackson explicitly describes teacher authority as including command over students' attention.
- The Skills' five-step observation protocol, waiting audit, praise-economy metaphor, attention-allocation extension, and four critical lenses can be retained as distiller tools if their provenance is explicit.

## Sources checked

1. Jackson, *Life in Classrooms* (1968), reissued 1990 with new introduction; bibliographic record and original chapter structure: https://www.scribd.com/document/643284841/Philip-W-Jackson-Life-in-Classrooms-z-lib-org
2. Jackson, 1990 introduction, observation process and methodological uncertainty: same text, Introduction, pp. ix–xviii.
3. Jackson, Chapter 1, “The Daily Grind”, delay/waiting: same text, pp. 14–17.
4. Jackson, Chapter 1, three facts of classroom life and hidden curriculum: same text, pp. 33–34.
5. Jackson, Chapter 1, teacher authority and command over student attention: same text, pp. 29–31.
6. SAGE, “Hidden Curriculum”, attribution of the term to Jackson (1968): https://sk.sagepub.com/ency/edvol/curriculumstudies/chpt/hidden-curriculum
7. Historical discussion of Jackson's 1966 use and the 1968 book formulation: https://www.tandfonline.com/doi/full/10.1080/00220272.2025.2571096

## Disposition

- Reviewed: 7/7 m156 Skills.
- Confirmed findings: 8 (2 source/history issues and 6 conceptual/method/example issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript and edition; correct the hidden-curriculum term history; relabel the five-step observation protocol and four critical lenses as distiller/later-theory frameworks; distinguish crowding-related attention scarcity from power-based attention control; rename the waiting source locator to Chapter 1; and correct A1 case provenance.
