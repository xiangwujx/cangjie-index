# CONFLICT-0023 — Dewey Moral Principles in Education Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m142, John Dewey, *Moral Principles in Education* (1909), 7 Skills  
Paths reviewed:
- `skills/cangjie-m142-curriculum-social-index/SKILL.md`
- `skills/cangjie-m142-habit-interest-reason/SKILL.md`
- `skills/cangjie-m142-indirect-morality-guard/SKILL.md`
- `skills/cangjie-m142-method-as-ethics/SKILL.md`
- `skills/cangjie-m142-school-community/SKILL.md`
- `skills/cangjie-m142-two-ethics-paradox/SKILL.md`
- `skills/cangjie-m142-two-ideas-distinction/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare against the 1909 Project Gutenberg text and its contents/outline. Checked chapter structure, Dewey's “moral ideas” distinction, the three interrelated sources of moral training (school community, methods of instruction, course of study), and the psychological chapter's treatment of habits, impulses, judgment, and character. This is not a page-by-page collation against the exact Chinese translation because the declared `SY.md` manuscript and translation are absent.

## Source baseline

The 1909 book has an Introduction and five main sections:
I. The Moral Purpose of the School  
II. The Moral Training Given by the School Community  
III. The Moral Training from Methods of Instruction  
IV. The Social Nature of the Course of Study  
V. The Psychological Aspect of Moral Education

The book's “moral trinity” is school community, methods of instruction, and curriculum/course of study. Section I distinguishes moral ideas (ideas that take effect in conduct and improve it) from ideas about morality (which may remain inert). Section V discusses conduct, native impulses, moral ideals, character as a system of working forces, intellectual judgment/good sense, and emotional responsiveness. It does not provide the Skills' exact three-motive taxonomy or the fixed classroom governance checklists.

## Findings

### SRC-0078 — m142 declared `SY.md` analysis manuscript and exact Chinese edition are not traceable

**Evidence**
- All seven m142 Skills declare `约翰·杜威《道德教育原理》SY.md`.
- The complete recursive education repository main tree contains the seven m142 Skill files but no matching `SY.md`, book folder, or source text.
- The exact 1909 English source is identifiable, and the Skills use the correct I–V structure, but the Chinese translation, translator, publisher, year, and page mapping are not consistently identified.
- Many R anchors point to internal analysis tables/models (e.g., “表3-1”, “表4-2”, “表6-2 J9”, “表7-1”) rather than original book pages.

**Risk**: medium-high. The source book is identifiable, but the analysis layer and page-level quotation labels cannot be reproduced.

**Required correction**
- Restore/version the exact `SY.md` and identify the exact Chinese edition/translation.
- Separate original book section/page locators from internal analysis tables and models.
- Label R items P/S/O/T and do not mark synthesized slogans as original wording.

### METH-0078 — the “habit–interest–reason” triad and three motive types are distiller-created, not Dewey's formal taxonomy in this book

**Evidence**
- m142-habit-interest-reason presents habit → interest → reason as a three-part model and classifies motives as avoidance of punishment, pursuit of reward, and recognition/inner approval.
- Dewey's Section V discusses habits, native impulses, moral ideals, character, intellectual judgment, and emotional responsiveness. Section II discusses interest in community welfare as a moral habit.
- The exact three-part “habit–interest–reason” model and the three motive categories are not stated as a formal taxonomy in the 1909 book.
- The Skill itself acknowledges the psychological account is weak and inferential, but the title and execution steps present the model as a source-grounded mechanism.

**Risk**: medium-high. A plausible teaching heuristic is presented as Dewey's psychological mechanism, despite the source's limited account.

**Required correction**
- Label the triad and motive categories as distiller synthesis.
- Do not reduce all external motivation to avoidance/reward or assume “recognition” is necessarily intrinsic.
- Preserve the source's actual categories: habit, impulses, moral ideals, character, judgment, and emotional responsiveness.

### METH-0079 — m142 two-ideas distinction turns a behavioral criterion into an invalid short-term binary test

**Evidence**
- Dewey defines moral ideas as ideas of any kind that take effect in conduct and improve it; ideas about morality may remain inert.
- m142-two-ideas-distinction operationalizes this as: observe behavior for 1–2 weeks; behavior changes → moral idea; no change → idea about morality.
- A short observation window cannot establish that an idea is inert; behavior may change slowly, be context-dependent, or be blocked by opportunity, power, habit, or institutional incentives.
- Behavior change alone also does not prove that an idea has become part of character: compliance may be driven by external reward, fear, or surveillance.

**Risk**: high. The execution rule creates both false negatives and false positives.

**Required correction**
- Replace the binary rule with “current evidence of behavioral influence: present / absent / insufficient”.
- Track behavior across relevant contexts and time; distinguish internalized motives from externally enforced compliance.
- Keep Dewey's conceptual distinction without turning it into a one-to-two-week diagnostic test.

### METH-0080 — m142 school-community model adds a fixed three-condition and student-rulemaking procedure not prescribed by Dewey

**Evidence**
- m142-school-community defines a valid community through “real role, real consequence, revisable rules” and prescribes students to co-write rules, try them for two weeks, revise, and adjudicate violations.
- Dewey's Section II supports school life as a social institution, shared activity, social relations, self-direction, leadership, and habits formed through community life.
- The exact three-condition test, the two-week trial, the rule quota, and student adjudication procedure are the distiller's operationalization, not a formal procedure stated in the book.
- Dewey's account also retains adult/teacher responsibility; the Skill correctly preserves safety limits but sometimes treats student adjudication as a defining requirement.

**Risk**: medium-high. A practical governance design is over-attributed and may be mistaken for a universal Deweyan rule.

**Required correction**
- Label the three conditions and rule-making sequence as a contemporary operationalization.
- Keep the source-level principle at shared activity, social responsibility, and participation in common life.
- Allow different governance arrangements where safety, legal duties, age, or expertise require adult decision-making.

### METH-0081 — m142 indirect-morality guard turns analysis-derived boundaries into author-specific requirements

**Evidence**
- m142-indirect-morality-guard lists three non-negotiable boundaries: community does not cancel teacher authority, indirect education does not cancel goals, and social scenes are not decorative examples.
- These are sensible critical safeguards, but the Skill's own description says they are the analysis text's critical organization and that Dewey's alternative remains under-specified.
- It further instructs educators to specify “3–5 habits” for a semester, a numerical target not established by the 1909 book.

**Risk**: medium. The safeguards are useful, but source attribution and numerical precision are overstated.

**Required correction**
- Label the three guardrails as the distiller's critical synthesis, not Dewey's explicit three-rule list.
- Label “3–5 habits” as an optional planning heuristic, not a source requirement.
- Keep the distinction between Dewey's principles and the analyst's institutional safeguards visible.

### METH-0082 — m142 curriculum social-index model makes the social-context criterion too rigid for abstract subject matter

**Evidence**
- m142-curriculum-social-index says that if a knowledge point cannot be connected to a named social scene, it is not yet a social index point and should not be taught as such.
- Dewey's Section IV says school studies are means of realizing social situations and analyzes geography, history, and mathematics as ways of understanding social relations and ends.
- The source also discusses increasing levels of abstraction in geography and the social purposes of mathematics; it does not require every abstract concept to have an immediate, named stakeholder or present-day scenario.
- The Skill's examples (urban-village residents, noise and sleep) are distiller-created illustrations.

**Risk**: medium. The rule can force superficial “who is affected?” stories onto abstract or foundational knowledge.

**Required correction**
- Define social relevance at the level of a subject's broader relations, practices, institutions, and methods, not only immediate stakeholders.
- Label the urban-planning/noise examples as transfer illustrations.
- Preserve the source's account of abstraction and indirect social relevance.

### METH-0083 — m142 two-ethics paradox overstates the claim that moral failure is institutional rather than individual

**Evidence**
- The Skill says Dewey “明确把德育失败归因于制度而非教师个人”.
- Dewey criticizes isolated school duties, formal school habits, and the separation between school ethics and wider social ethics; he argues that community life, methods, and curriculum all shape moral education.
- The source does not establish an exclusive causal rule that failures are institutional and never attributable to teacher judgment or practice.
- The Skill's own examples show that concrete teaching methods and teacher actions are among the mechanisms through which institutional values are enacted.

**Risk**: medium-high. The diagnosis may shift from avoiding individual blame to denying individual agency and responsibility.

**Required correction**
- State that Dewey rejects explanations that blame teachers alone and foregrounds the school's social organization.
- Retain analysis of teacher practice as one mechanism within institutional conditions.
- Avoid “system rather than teacher” as an exclusive causal dichotomy.

### METH-0084 — “method is ethics” and “moral education only through life” are stronger slogans than the source warrants

**Evidence**
- m142-method-as-ethics labels “方法不是容器，它本身就是内容” as a Dewey original-style sentence, but marks it as a distiller paraphrase.
- The book supports the moral significance of methods: active social service/construction differs from passive individual absorption, and methods influence habits and motives.
- m142-school-community and related Skills also use “道德不能靠教，只能靠生活” as a summary. Dewey criticizes direct moral instruction as limited in influence, but does not simply eliminate instruction; the book itself distinguishes direct moral instruction and indirect moral training.
- “抢答教争先、排名教比较、分工教互助” are plausible examples, but they are not universal causal laws without observation of context.

**Risk**: medium-high. Memorable slogans can replace the more precise claim that instructional methods have moral consequences and should be judged by their social organization.

**Required correction**
- Label “method is ethics” as a distiller slogan summarizing Dewey's claim about the moral effects of methods.
- Replace “moral education only through life” with “moral education cannot rely on direct instruction alone; school life, methods, and curriculum are also formative”.
- Treat examples as hypotheses to observe, not automatic one-to-one effects.

## What is supported

- The book's five-section structure and 1909 publication are verified.
- Dewey explicitly distinguishes moral ideas from ideas about morality.
- The moral trinity is school community, methods of instruction, and course of study/curriculum.
- Section IV frames school studies as means of realizing social situations and discusses geography, history, and mathematics in relation to social life.
- Section V treats habits, impulses, character, intellectual judgment, and emotional responsiveness as relevant to moral education.
- The Skills' operational models may be retained as useful distillations if their provenance and evidential limits are clear.

## Sources checked

1. Project Gutenberg, *Moral Principles in Education* (1909), full text and contents: https://www.gutenberg.org/files/25172/25172-h/25172-h.htm
2. Project Gutenberg outline, section/subsection headings: https://dev.gutenberg.org/files/25172/25172-h/25172-h.htm
3. Google Books, 1909 bibliographic record and contents: https://books.google.com/books?id=CetEAAAAIAAJ
4. JSTOR, *John Dewey: A Reader for Teachers and Education Students*, excerpt on the moral trinity: https://www.jstor.org/stable/jj.25601155.22

## Disposition

- Reviewed: 7/7 m142 Skills.
- Confirmed findings: 8 (1 source-traceability issue and 7 method/concept boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact `SY.md` and Chinese translation; label the motive taxonomy, community three-condition test, guardrails, and method-as-ethics slogan as synthesis; replace the short-term behavior binary test; and qualify the social-index and institutional-causality claims.
