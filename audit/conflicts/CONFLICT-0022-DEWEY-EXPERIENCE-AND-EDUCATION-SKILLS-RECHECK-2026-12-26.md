# CONFLICT-0022 — Dewey Experience and Education Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m141, John Dewey, *Experience and Education* (1938), 7 Skills  
Paths reviewed:
- `skills/cangjie-m141-collateral-learning-audit/SKILL.md`
- `skills/cangjie-m141-either-or-diagnosis/SKILL.md`
- `skills/cangjie-m141-experience-knowledge-loop/SKILL.md`
- `skills/cangjie-m141-freedom-ladder/SKILL.md`
- `skills/cangjie-m141-growth-audit/SKILL.md`
- `skills/cangjie-m141-participation-order/SKILL.md`
- `skills/cangjie-m141-two-standard-filter/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare against the 1938 text and publisher/library table of contents. Particular attention was paid to chapter numbering, the two criteria of experience, collateral learning, social control, and the nature of freedom. This is not a page-by-page collation against the exact Chinese translation because the declared `LY.md` manuscript and exact translation are absent.

## Source baseline

*Experience and Education* (1938) has eight chapters:
1. Traditional vs. Progressive Education
2. The Need of a Theory of Experience
3. Criteria of Experience
4. Social Control
5. The Nature of Freedom
6. The Meaning of Purpose
7. Progressive Organization of Subject-Matter
8. Experience—The Means and Goal of Education

The two criteria of experience are continuity and interaction. Chapter 4 treats social control through the shared activity of a group, including the role of rules in games and the teacher as leader of group activities; it does not prescribe a universal student rule-making/appeal/voting system. Chapter 5 distinguishes freedom of movement from freedom of intelligence. Chapter 7 concerns organization of subject matter, not Chapter 5 or 6.

## Findings

### SRC-0070 — m141 declared `LY.md` source manuscript and exact translation are not traceable

**Evidence**
- All seven m141 Skills declare `约翰·杜威《经验与教育》LY.md`.
- The complete recursive education repository main tree contains the seven m141 Skill files but no matching `LY.md`, book folder, or source text.
- Source anchors repeatedly cite internal structures such as “第二节总纲”, “第三节M3/M4”, “第六节表6-1/6-2”, “第七节理性批判”, and “附录工具”, rather than stable original page locators.
- The exact English/Chinese edition, translator, publisher, year, and page mapping are not consistently declared.

**Risk**: medium-high. The source chain and exact quotation labels cannot be independently reproduced.

**Required correction**
- Restore/version the exact `LY.md` and identify the precise 1938 edition/Chinese translation.
- Map internal analysis headings to actual chapters/pages.
- Label R items P/S/O/T and distinguish the author's text from distiller-created frameworks.

### SRC-0071 — m141 chapter locators for freedom and subject matter do not match the 1938 book's chapter structure

**Evidence**
- m141-freedom-ladder cites “第七章《自由的性质》”; in the 1938 book, “The Nature of Freedom” is Chapter 5.
- m141-participation-order cites “第七章《自由的性质》” for social control; in the 1938 book, “Social Control” is Chapter 4 and “The Nature of Freedom” is Chapter 5.
- m141-experience-knowledge-loop cites Chapter 5 “教材的组织” and Chapter 6 “经验与系统知识”; the 1938 book's “Progressive Organization of Subject-Matter” is Chapter 7 and “Experience—The Means and Goal of Education” is Chapter 8.
- The official contents record confirms the eight-chapter structure and titles.

**Risk**: high for source navigation and page-level verification. A reader following these chapter references will land in the wrong chapters.

**Required correction**
- Correct the source_chapter fields to Chapters 4, 5, 7, and 8 as appropriate.
- Separate original chapter numbers from the internal analysis section numbers.
- Re-check all page anchors against the exact Chinese edition once supplied.

### METH-0072 — “collateral learning is more persistent than content learning” is stronger than the source's qualified statement

**Evidence**
- m141-collateral-learning-audit says “最持久的学习，往往是附带学到的东西” and later summarizes this as “态度比内容更持久”.
- Dewey states that collateral learning in the formation of enduring attitudes and likes/dislikes “may be and often is much more important” than the particular spelling/geography/history lesson.
- The original statement concerns the importance and durability of dispositions in many cases; it does not establish that collateral learning is always more persistent than content learning or provide a universal comparison rule.

**Risk**: medium. The insight is source-grounded, but its comparative wording is too categorical.

**Required correction**
- Preserve the qualification “may be and often is more important”.
- Distinguish importance, durability, and measurable persistence; do not collapse them into one universal ranking.
- Keep the Skill's observation/retrospective audit as a proposed operationalization, not a standardized assessment method from Dewey.

### METH-0073 — the freedom ladder is a distiller-created three-level model, not Dewey's explicit ladder

**Evidence**
- m141-freedom-ladder correctly notes that “自由分层” is an analyst-organized model, not an original Dewey scale.
- It organizes activity freedom → choice freedom → intellectual freedom into a three-stage ladder and states that only the third is freedom in the educational sense.
- Dewey distinguishes physical freedom of movement from freedom of intelligence (observation and judgment directed toward worthwhile purposes); the source does not prescribe the exact three-stage ladder or a mandatory progression through those levels.

**Risk**: medium. The model is useful for design, but the ladder structure may be mistaken for a source-defined developmental sequence.

**Required correction**
- Label the three levels as a distiller heuristic, not Dewey's own formal taxonomy.
- Preserve Dewey's core distinction between external movement and intellectual freedom without implying every learner must progress through exactly three stages.
- Avoid scoring a learner's freedom level without task/context evidence.

### METH-0074 — the participation-order Skill converts Dewey's social control into a fixed student rule-making and adjudication procedure

**Evidence**
- m141-participation-order states that members must participate in rule-making, division of labor, and adjudication; it also suggests that if the manager always adjudicates, the community has not yet formed.
- Dewey's Chapter 4 says the primary source of social control resides in the nature of work done as a social enterprise in which individuals have an opportunity to contribute and share responsibility. He also says the teacher remains responsible for selecting activities and acts as a leader of group activities.
- The text does not require every rule or sanction to be voted on or adjudicated by students; the teacher's responsibility and guidance remain integral.

**Risk**: medium-high. A contemporary governance design is presented too closely as the author's social-control model and can weaken the teacher's legitimate responsibility.

**Required correction**
- Label shared rule-making, student adjudication, appeal, and participation sequences as contemporary operationalizations.
- Preserve the source's distinction between authoritarian external control and the control inherent in shared activity.
- Include the teacher's responsibility to design activities, guide the group, and protect safety and educational purpose.

### METH-0075 — the experience-knowledge loop and its seven-step design process are distiller-created procedures

**Evidence**
- m141-experience-knowledge-loop presents current experience → systematic knowledge → redesigned experience as a loop, then expands it into seven steps.
- The source supports the relation between learners' present experience and organized subject matter, especially Chapter 7, but the exact seven-step procedure and its completion criteria are not prescribed by Dewey.
- The Skill's source anchors cite internal “表4-1七步设计流程” rather than original book pages.

**Risk**: medium-high for authorship attribution. The sequence may be retained as a design tool but not represented as Dewey's formal method.

**Required correction**
- Label the seven-step sequence as distiller operationalization of Dewey's account of subject matter and experience.
- Cite Chapter 7 for subject-matter organization and Chapter 8 for experience as means and goal.
- Separate source principles from the analyst's step ordering and completion rules.

### METH-0076 — content and power standards in the growth audit are critical supplements, not Dewey's own two additional criteria

**Evidence**
- m141-growth-audit explicitly adds a “内容标准” and “权力标准” to the continuity/interaction criteria.
- The Skill correctly admits that Dewey did not supply these two independent standards and labels them as a critical supplement developed by the analysis text.
- Its A1 and execution sections nevertheless sometimes describe the added standards as if they were part of the source's own diagnostic method.

**Risk**: medium. The critical supplement is legitimate, but source and critique must remain distinguishable.

**Required correction**
- Keep the two added standards but label them consistently as the distiller's critique/extension.
- Separate what Dewey says about growth and experience from the later content/power critique.
- Do not cite the added standards as Dewey's own criteria.

### METH-0077 — the two-standard filter turns continuity and interaction into a rigid binary checklist

**Evidence**
- m141-two-standard-filter says the two standards are both required and classifies an experience as “non-educative” whenever either criterion is missing.
- Dewey does treat continuity and interaction as intimately connected criteria for judging experience, but he also emphasizes context, the interaction of objective conditions and internal conditions, and the difficulty of isolating one criterion from the other.
- The Skill itself warns that the criteria are descriptive and not a ready-made scoring form, but its execution section still applies a binary checklist.

**Risk**: medium-high. The filter may create false precision and turn a philosophical criterion into a mechanical scorecard.

**Required correction**
- Use the two criteria as an integrated interpretive framework, not a simple pass/fail score.
- Distinguish an experience that is weakly educative from one that positively arrests or distorts future experience (miseducative).
- Record the contextual evidence and uncertainty behind each judgment.

## What is supported

- The 1938 book explicitly presents continuity and interaction as criteria of experience.
- Collateral learning in attitudes/dispositions may be more important than the immediate subject matter in many cases.
- Social control can arise from shared activity and common responsibility; the teacher remains a leader of group activities.
- Dewey distinguishes freedom of movement from freedom of intelligence.
- Subject matter should be progressively organized and connected with the learner's experience.
- The content/power standards, freedom ladder, student governance procedures, and seven-step loop can be useful extensions if labelled as distiller-created.

## Sources checked

1. Google Books, *Experience and Education* (1938), contents and bibliographic record: https://books.google.com/books/about/Experience_And_Education.html?id=JhjPK4FKpCcC
2. BiblioVault, Later Works of John Dewey, Volume 13, table of contents: https://bibliovault.org/BV.book.epl?ISBN=9780809314256
3. Full text, Chapter 4 “Social Control” and Chapter 5 “The Nature of Freedom”: https://ruby.fgcu.edu/Courses/ndemers/Colloquium/ExperiencEducationDewey.pdf
4. MIT media lab excerpt, Chapter 5 “The Nature of Freedom”: https://lcl.media.mit.edu/resources/readings/experience-and-education.pdf
5. TALON teaching and learning network, chapter structure: https://taloncloud.ca/Book-Experience-and-Education

## Disposition

- Reviewed: 7/7 m141 Skills.
- Confirmed findings: 8 (2 source-traceability/chapter-locator issues and 6 conceptual/method attribution issues).
- Original education repository: unchanged.
- Next action: restore the exact `LY.md` and Chinese translation; correct chapter locators; label the freedom ladder, participation procedure, experience-knowledge loop, and content/power standards as operationalizations/critical extensions; soften the collateral-learning comparison and binary two-standard scoring.
