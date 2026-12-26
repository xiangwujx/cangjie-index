# CONFLICT-0015 — Goodlad A Place Called School Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m134, John I. Goodlad, 7 Skills  
Paths reviewed:
- `skills/cangjie-m134-evaluation-depth-audit/SKILL.md`
- `skills/cangjie-m134-goal-focus-audit/SKILL.md`
- `skills/cangjie-m134-reform-root-audit/SKILL.md`
- `skills/cangjie-m134-sameness-alert/SKILL.md`
- `skills/cangjie-m134-simultaneous-renewal/SKILL.md`
- `skills/cangjie-m134-subject-integration-check/SKILL.md`
- `skills/cangjie-m134-talk-ratio-mirror/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare source identity, sample design, and core claims against ERIC bibliographic records, Google Books, contemporary reporting, and Goodlad's later work on educational renewal. This is not a page-by-page collation against the exact Chinese translation or English 1984 copy because the declared source manuscript and exact edition are absent.

## Source baseline

*A Place Called School: Prospects for the Future* was published in 1984 by John I. Goodlad. ERIC describes it as a discussion based on “A Study of Schooling,” involving on-the-scene investigations across 38 schools, with chapters 2–8 discussing collected data and later chapters expanding recommendations. A separate ERIC-hosted excerpt reports the study's explicit methodological limitation: a random sample representing all kinds of U.S. schools was considered impossible; investigators instead sought maximum diversity and representativeness in a small sample. It reports 8,624 parents, 1,350 teachers, 17,163 students, and detailed observations in 1,016 classrooms.

The “simultaneous renewal” concept is clearly associated with Goodlad's later school-university partnership / teacher-education renewal work, including *Educational Renewal: Better Teachers, Better Schools* (1994), rather than being safely attributable as a developed framework to the 1984 book alone.

## Findings

### SRC-0044 — m134 declared source manuscript and exact edition are not traceable

**Evidence**
- All seven m134 Skills declare the source file `约翰·古德莱德《一个称作学校的地方》.md`.
- The complete recursive education repository main tree contains the seven m134 Skill files but no matching Goodlad source manuscript/book folder.
- The Skills refer to internal analysis headings such as “第3节F1–F6框架”, “第4节核心概念表”, “第5节五步程序”, “第8节模型1–5”. These are not the book's chapter/section numbering.
- The exact Chinese translation, translator, publisher, year, and page mapping are not consistently identified.

**Risk**: medium-high. The absence does not prove the claims false, but the source chain cannot be independently reproduced.

**Required correction**
- Restore/version the exact analysis manuscript and identify the exact English/Chinese editions.
- Separate original book chapter/page anchors from internal analysis headings.
- Mark each R item P/S/O/T; do not certify original quotations without exact edition/page evidence.

### SRC-0045 — m134 simultaneous-renewal Skill attributes a later Goodlad framework to the 1984 book

**Evidence**
- m134-simultaneous-renewal declares `《一个称作学校的地方》` as its sole source book and cites its “前景篇”.
- The Skill's central concept concerns simultaneous renewal of schools and teacher-education programs, the school-university partnership model, and NNER.
- Bibliographic records and later scholarship place this developed framework in Goodlad's subsequent work: *Educational Renewal: Better Teachers, Better Schools* (1994); contemporary 1994 reporting identifies simultaneous renewal as the key concept of the school/teacher-education reform effort.
- NNER was launched in 1986 to test these ideas. Its development should not be retrojected as an already mature program in the 1984 book.

**Risk**: high. This is a source-work attribution problem, not merely a missing page locator.

**Required correction**
- Add *Educational Renewal* (1994) and the relevant earlier papers/occasional papers as separate sources.
- Distinguish the 1984 diagnosis from the later simultaneous-renewal proposal and NNER implementation history.
- Remove the claim that the 1984 book itself contains the full later framework unless a specific passage is produced.

### METH-0029 — the five-step “school audit procedure” is an analyst reconstruction presented as Goodlad's formal procedure

**Evidence**
- Multiple m134 Skills claim that Goodlad established a five-step school-audit procedure, with goal clarity, classroom mode, subject integration, evaluation depth, and renewal as steps.
- These cards cite internal analysis headings (“第5节五步程序①–⑤”) rather than identifiable chapters/pages in the 1984 book.
- ERIC's description of the book gives its actual chapter organization: chapters 2–8 analyze data across goals, academics, classrooms, access to knowledge, teachers/teaching, what schools teach, and institutional differences; later chapters expand recommendations. The current evidence does not establish the five-step audit as a formal author-prescribed method.

**Risk**: high for authorship attribution. The five dimensions may be a useful synthesis of the book, but are not yet verified as Goodlad's own formal audit procedure.

**Required correction**
- Label the five-step structure as “蒸馏者根据全书主题重构的审计框架”.
- Do not state that Goodlad “把它列为五步程序” unless the exact source is supplied.
- Keep individual diagnostic dimensions and the overall analyst-created sequence separate.

### METH-0030 — the “talk-ratio mirror” turns classroom observations into a quantitative ratio not established by the cited source

**Evidence**
- m134-talk-ratio-mirror says Goodlad measured teacher/student speaking-time distribution and turns this into an executable “话语占比” metric with “独占/平衡/参与不足” classifications.
- The source descriptions support systematic classroom observations and findings about frontal teaching, students listening, seatwork, quizzes, and a narrow range of classroom activities.
- The checked sources do not establish a standardized teacher-talk/student-talk time ratio as Goodlad's own measure or a universal threshold for “balance”.

**Risk**: medium-high. A modern observation tool is being presented as a direct measurement method used by the source author.

**Required correction**
- Label talk-time percentage as an operationalization added by the Skill author.
- Preserve Goodlad's original observation categories and distinguish them from newly constructed time-ratio indicators.
- Avoid “balanced” as a normative verdict without context; a short explanation or safety instruction may legitimately be teacher-led.

### METH-0031 — the four-critic matrix and “NNER thirty-year evaluation” are cross-source synthesis, not Goodlad's own method in the 1984 book

**Evidence**
- m134-reform-root-audit and m134-simultaneous-renewal present Apple, Fullan, Cuban, and Ravitch as a four-route critique framework.
- The same Skills connect this framework to Goodlad's school-reform diagnosis and describe an NNER “thirty-year effect” evaluation.
- These are later scholarly/analyst comparisons and historical assessments; they are not demonstrated as a four-part procedure authored by Goodlad in *A Place Called School*.
- The NNER implementation began in 1986, so its multi-decade history necessarily postdates the 1984 book.

**Risk**: medium-high. The cross-author critique can be valuable, but its authorship, chronology, and evidence type must be clear.

**Required correction**
- Mark the four-critic matrix as a comparative review framework assembled by the distiller.
- Cite each critic's own work for their claims; do not attribute their critiques to Goodlad.
- Treat NNER history as a later implementation case, and distinguish program history, evaluation studies, and retrospective commentary.

### METH-0032 — claims about national school uniformity exceed the study's sampling design if read as statistical national estimates

**Evidence**
- m134-sameness-alert describes the study as evidence that schools across the country exhibit highly similar persistent patterns.
- The ERIC-hosted excerpt of Goodlad's own book explains that a random sample representing all U.S. school types was impossible; the team deliberately sought maximum diversity and representativeness in a small sample of 38 schools.
- The study's breadth (1,016 classroom observations and large respondent counts) is substantial, but it is not a probability sample supporting straightforward national prevalence estimates.

**Risk**: medium. The qualitative finding of recurring similarities is supported, but readers should not mistake it for a statistically representative national estimate.

**Required correction**
- Describe the result as recurring patterns observed across a diverse multi-region sample, not as a statistically representative estimate of all U.S. schools.
- Preserve the distinction between large observation volume and probability-sampling representativeness.

### METH-0033 — m134 goal-focus numerical limits are modern operational rules, not Goodlad's source prescription

**Evidence**
- m134-goal-focus-audit instructs users to reduce core goals to “不超过3–5条” and to continue merging if more than five remain.
- This is a practical constraint introduced by the Skill, not established in the cited source claims about diffuse goals or school purposes.
- The Skill does identify the step as an executable procedure, but does not label the numeric threshold as an analyst-created rule.

**Risk**: medium. The rule may help teams prioritize, but risks turning a contextual facilitation heuristic into a source-backed universal requirement.

**Required correction**
- Label “3–5条” as an optional working heuristic.
- Do not treat more than five goals as proof of poor focus; examine hierarchy, coherence, and institutional purpose.

## What is supported

- The 1984 book is based on a broad, multi-method study of 38 diverse schools and more than 1,000 classrooms.
- Goodlad documents recurring patterns in classroom teaching/learning and discusses goals, curriculum, evaluation, teachers, school organization, and improvement.
- The study's sampling design explicitly sought maximum diversity rather than a random sample of all U.S. schools.
- Goodlad's later work developed simultaneous renewal and school-university partnerships; these ideas should be source-separated from the 1984 study.
- The seven Skills contain useful diagnostic and operational ideas, but several need to be relabelled as synthesis, operationalization, or later-source transfer.

## Sources checked

1. ERIC, *A Place Called School: Prospects for the Future* (1984): https://eric.ed.gov/?id=ED236137
2. Goodlad, *A Place Called School* excerpt including sample-design statement and study counts: https://files.eric.ed.gov/fulltext/ED240726.pdf
3. Google Books, *A Place Called School* (1984), bibliographic data and contents preview: https://books.google.com/books/about/A_place_called_school.html?id=02lHAAAAMAAJ
4. Goodlad, *Educational Renewal: Better Teachers, Better Schools* (1994): https://books.google.com/books?id=q8-cAAAAMAAJ
5. NCCRESt bibliographic record for *Educational Renewal* (1994): https://nccrest.edreform.net/resource/13859/
6. Education Week (1994), “Business as Usual”, describing simultaneous renewal as the school/teacher-education partnership concept: https://www.edweek.org/education/business-as-usual/1994/05
7. RAND report describing NNER's 1986 launch and its simultaneous-renewal strategy: https://www.rand.org/content/dam/rand/pubs/monographs/2006/RAND_MG506.pdf

## Disposition

- Reviewed: 7/7 m134 Skills.
- Confirmed findings: 7 (2 source/chronology issues and 5 method attribution/boundary issues).
- Original education repository: unchanged.
- Next action: obtain the exact `《一个称作学校的地方》.md` analysis manuscript and specified edition; separate 1984 source claims from 1990/1994 renewal work and later comparative critiques; mark all distiller-created procedures as S/O/T rather than P.
