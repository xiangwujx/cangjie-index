# CONFLICT-0034 — Ambrose et al. How Learning Works Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m154, Susan A. Ambrose, Michael W. Bridges, Michele DiPietro, Marsha C. Lovett, and Marie K. Norman, *How Learning Works: Seven Research-Based Principles for Smart Teaching* (2010), 7 Skills  
Paths reviewed:
- `skills/cangjie-m154-development-climate-fit/SKILL.md`
- `skills/cangjie-m154-mastery-three-conditions/SKILL.md`
- `skills/cangjie-m154-motivation-three-plug/SKILL.md`
- `skills/cangjie-m154-prior-knowledge-probe/SKILL.md`
- `skills/cangjie-m154-self-regulated-handover/SKILL.md`
- `skills/cangjie-m154-structure-mapping/SKILL.md`
- `skills/cangjie-m154-targeted-practice-feedback/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the full 2010 book text, including Principles 1–7 and Appendices B/F; check the book's references for Ausubel, Novak, Zimmerman, Lave & Wenger, Deci/Ryan, Gagné, and Roediger; verify the date of retrieval-practice research. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` source manuscript and exact translation are absent.

## Source baseline

*How Learning Works: Seven Research-Based Principles for Smart Teaching* (2010) is by five authors: Susan A. Ambrose, Michael W. Bridges, Michele DiPietro, Marsha C. Lovett, and Marie K. Norman.

The seven principles in the Skills are substantially grounded in the book:
1. Students' prior knowledge can help or hinder learning.
2. How students organize knowledge influences how they learn and apply what they know.
3. Students' motivation determines, directs, and sustains what they do to learn.
4. To develop mastery, students must acquire component skills, practice integrating them, and know when to apply what they have learned.
5. Goal-directed practice coupled with targeted feedback enhances the quality of students' learning.
6. Students' current level of development interacts with the social, emotional, and intellectual climate of the course to impact learning.
7. To become self-directed learners, students must learn to monitor and adjust their approaches to learning.

The full text explicitly cites Ausubel for advance organizers, Novak & Cañas for concept maps, and Zimmerman for the self-directed-learning cycle. It does not cite Lave & Wenger, Deci/Ryan, or Gagné by name in the searched full text. It does cite intrinsic, attainment, and instrumental value, as well as expectancies; the motivation chapter is therefore more differentiated than “quantity only”.

Roediger & Karpicke's retrieval-practice study was published in 2006, before the 2010 book. The book's Principle 5 is about goal-directed practice and targeted feedback, not “repeat one more problem”; retrieval practice can be integrated with that principle rather than treated as an opponent.

## Findings

### SRC-0150 — m154 declared analysis manuscript and exact Chinese edition are not traceable

**Evidence**
- All seven m154 Skills declare `《聪明教学7原理》.md`.
- The complete recursive education repository main tree contains the seven m154 Skill files but no matching source manuscript/book folder.
- The 2010 English edition has five named authors; the Skills generally use “Susan A. Ambrose et al.” without consistently recording all five authors, the Chinese translator/publisher/year, or exact page mapping.
- Internal anchors such as “第六节具名对手”, “第七节实操”, “五步③燃”, and “第七章原理句B级” are analysis-manuscript locations, not stable primary-book locators.

**Risk**: medium-high for reproducibility and exact attribution.

**Required correction**
- Restore/version the exact source manuscript and identify the Chinese translation/edition.
- Record all five authors and the 2010 English bibliographic record.
- Map internal headings to original chapters/pages; label R items P/S/O/T.

### SRC-0151 — external theories are merged into the Ambrose source layer without consistently separating their provenance

**Evidence**
- m154 Skills use Gagné's learning hierarchy/transfer, Lave & Wenger's situated-learning critique, Deci & Ryan's self-determination theory, and Roediger's retrieval-practice research as comparison or extension frameworks.
- The full 2010 book does cite Ausubel (advance organizers), Novak & Cañas (concept maps), and Zimmerman (self-regulated learning), but the searchable full text does not cite Gagné, Lave & Wenger, or Deci/Ryan; Roediger is also absent from the book's reference list.
- These external frameworks may be appropriate additions, but they are not all “named opponents” or frameworks explicitly contained in the source book.

**Risk**: medium-high. The reader cannot distinguish the book's own framework from the distiller's later cross-theory additions.

**Required correction**
- Add separate source records for Gagné, Lave & Wenger, Deci & Ryan, and Roediger & Karpicke where their ideas are used.
- Distinguish sources explicitly cited by Ambrose et al. (Ausubel, Novak, Zimmerman) from external critique/extension.
- Do not label an external framework as “书中具名对手” unless it appears in the book's text or references.

### METH-0150 — the motivation Skill falsely says the book names SDT as an opponent and reduces the book's model to motivation “quantity only”

**Evidence**
- m154-motivation-three-plug says “本书列为具名对手” for self-determination theory (SDT) and states that the three-factor model describes only the quantity, not quality, of motivation.
- The full book text does not contain “self-determination theory”, “Deci”, or “Ryan” in the searchable text/references.
- The motivation chapter does discuss attainment value, intrinsic value, instrumental value, intrinsic/extrinsic motivation, and expectancies; it explicitly says intrinsic and extrinsic value are rarely a simple dichotomy and can reinforce one another.
- Thus, the book does not name SDT as an opponent, and the “quantity only” characterization understates the motivational distinctions actually discussed.

**Risk**: high for source attribution and conceptual accuracy.

**Required correction**
- Label SDT as a distiller-introduced comparison, not a named opponent in the book.
- Replace “only motivation quantity” with a more precise statement: the book's core diagnostic framework emphasizes value, expectancies, and supportive environment; it does not fully develop SDT's autonomy/controlled-motivation distinction.
- Preserve the book's distinctions among attainment, intrinsic, and instrumental value.

### METH-0151 — the practice Skill misdates retrieval-practice research and mischaracterizes the book's Principle 5 as repetition

**Evidence**
- m154-targeted-practice-feedback says the 2010 book treated practice as “再做一题式演练” and that learning science after 2010 revised the principle through retrieval practice.
- Roediger & Karpicke's “Test-Enhanced Learning” was published in 2006, four years before the Ambrose book.
- Ambrose et al.'s Principle 5 explicitly says “goal-directed practice coupled with targeted feedback”; the chapter discusses appropriately challenging, goal-aligned practice and feedback. It does not define practice as mere repetition.
- Retrieval practice is one form of goal-directed practice and can complement feedback; it is not necessarily an opponent to the book's principle.

**Risk**: high for chronology and fair characterization of the source.

**Required correction**
- Correct the timeline: retrieval-practice evidence predates the 2010 book.
- Describe the book accurately as goal-directed practice plus targeted feedback, not repetition.
- Present retrieval practice as a compatible evidence-based practice type; if the book omits it, describe that as a specific coverage gap, not as a post-2010 discovery.

### METH-0152 — the prior-knowledge Skill calls chapter-opening stories “advance organizers” without establishing the technical criteria

**Evidence**
- m154-prior-knowledge-probe says the book's opening case stories are “奥苏贝尔式先行组织者”.
- The book explicitly discusses advance organizers in Chapter 2 and cites Ausubel; however, a case story or engaging opening example is not automatically an advance organizer in Ausubel's technical sense.
- An advance organizer is a deliberately structured, more inclusive introductory framework that links new material to relevant prior cognitive structures. A story can serve that function, but the Skill does not show that the opening cases meet the definition in every instance.
- The Skill's own seven-question diagnostic and three-breakpoint checklist are useful operationalizations, not necessarily the book's exact question set.

**Risk**: medium. A technical term is used too loosely and may blur the distinction between a case hook and an advance organizer.

**Required correction**
- Label the chapter-opening story as an “可能具有先行组织者功能的案例引入” unless its structural role is demonstrated.
- Use Ausubel's technical criteria: prior knowledge activation, inclusive framework, explicit relation to new material.
- Label the seven-question diagnostic and three-breakpoint checklist as distiller tools.

### METH-0153 — the development-climate Skill presents an external Lave–Wenger critique as a book application and speculates about Norman's intent

**Evidence**
- m154-development-climate-fit uses Lave & Wenger's social-cultural critique and states that Marie K. Norman's anthropological background means the author “knows the gap” but does not develop it.
- Marie K. Norman is indeed an anthropologist, but the full 2010 book's searchable text/references do not cite Lave or Wenger.
- The Skill's critique—that classroom climate is co-produced through participation, identity, and community practice—is a legitimate external lens, but it is not established as an internal argument or case in Ambrose et al.
- An author's academic background does not establish that the author consciously recognized, deliberately omitted, or implicitly accepted a particular critique.

**Risk**: medium-high for source attribution and inference about authorial intent.

**Required correction**
- Label Lave & Wenger as an external comparison/critique, not a book case or named opponent.
- Remove claims about what Norman “knows” or intentionally leaves unresolved unless supported by direct text.
- Preserve the useful extension as a distiller critique of how course climate is co-produced.

### METH-0154 — the self-directed-learning principle's quote is marked B-level secondary despite being directly verifiable in the primary book

**Evidence**
- m154-self-regulated-handover marks the Principle 7 sentence as “B级” and cites a Douban excerpt/secondary note.
- The full 2010 book contains the five-step “Cycle of Self-Directed Learning” in Figure 7.1 and the surrounding text: assess the task, evaluate one's knowledge/skills, plan, apply/monitor strategies, reflect and adjust.
- The same book's Appendix F includes the Exam Wrapper material associated with Marsha C. Lovett.
- The Skill's substantive five-step description is therefore source-grounded, but its source grade and locator understate the primary evidence.

**Risk**: low-to-medium. This is an under-verification label rather than a false claim, but it makes the audit metadata inconsistent with available primary evidence.

**Required correction**
- Upgrade the Principle 7 source status to A-level after recording the exact Chapter 7 page and Figure 7.1 locator.
- Keep Zimmerman (2001) as the research lineage cited by the book, not as a replacement for the primary-book citation.
- Retain the Exam Wrapper's Appendix F locator and distinguish Lovett's tool from the broader self-regulated-learning cycle.

## What is supported

- The seven Ambrose principles are accurately represented at the high level.
- The book's five authors and 2010 publication record are identifiable.
- The motivation chapter includes attainment, intrinsic, and instrumental value, expectancies, and supportive environment.
- Principle 5 is goal-directed practice plus targeted feedback.
- The book explicitly includes the five-stage self-directed-learning cycle in Figure 7.1 and an Exam Wrapper appendix.
- Appendix B describes concept maps and explicitly credits Novak & Cañas (2008).
- The Skills' three-plug diagnostic, seven-question prior-knowledge probe, social-cultural climate critique, and practice-feedback workflow may be retained as distiller tools if their provenance is explicit.

## Sources checked

1. Full text, Ambrose et al. (2010), *How Learning Works*: https://firstliteracy.org/wp-content/uploads/2015/07/How-Learning-Works.pdf
2. Principle 5, “Goal-Directed Practice Coupled with Targeted Feedback”: same full text, Chapter 5.
3. Principle 7, Figure 7.1, “Cycle of Self-Directed Learning”: same full text, Chapter 7, pp. 191–192.
4. Appendix B, concept maps and Novak & Cañas (2008): same full text, pp. 227–230.
5. Roediger & Karpicke (2006), “Test-Enhanced Learning”: https://doi.org/10.1111/j.1467-9280.2006.01693.x
6. Ausubel (1960), “The Use of Advance Organizers in the Learning and Retention of Meaningful Verbal Material”: https://doi.org/10.1037/h0046669
7. Zimmerman (2001), “Theories of Self-Regulated Learning and Academic Achievement”: cited in the book's references.

## Disposition

- Reviewed: 7/7 m154 Skills.
- Confirmed findings: 7 (2 source/provenance issues and 5 attribution/method issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript/translation; separate external theories from Ambrose et al.'s own cited framework; correct the SDT and retrieval-practice chronology; tighten the technical use of advance organizer; relabel Lave–Wenger as external critique; and upgrade the Principle 7 primary-source locator.
