# CONFLICT-0021 — Dewey Democracy and Education Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m140, John Dewey, *Democracy and Education*, 7 Skills  
Paths reviewed:
- `skills/cangjie-m140-anti-preparationism/SKILL.md`
- `skills/cangjie-m140-embryonic-society-design/SKILL.md`
- `skills/cangjie-m140-experience-loop/SKILL.md`
- `skills/cangjie-m140-experience-redesign-seven-step/SKILL.md`
- `skills/cangjie-m140-five-question-filter/SKILL.md`
- `skills/cangjie-m140-miseducation-alert/SKILL.md`
- `skills/cangjie-m140-theory-translation/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare 1916 *Democracy and Education* text with the 1938 *Experience and Education* distinction and check the chronology of High Tech High, Sudbury Valley, Tao Xingzhi's Chinese adaptation, and the 1922 school-system history. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` source manuscript and exact edition are absent.

## Source baseline

*Democracy and Education* (1916) supports the critique of education as preparation for a remote future, the reconstruction of experience, the school as a simplified/purified/better-balanced social environment, and democracy as associated living. It also discusses continuity through renewal in social life and the interaction of activity with environment.

*Experience and Education* (1938) later makes the principles of continuity and interaction central to its account of educative/miseducative experience and explicitly defines miseducative experience as one that arrests or distorts the growth of further experience. Those later formulations must be separately sourced when quoted or treated as the formal test. High Tech High, Sudbury Valley School, Tao Xingzhi's later work, and the 1922 school-system history are later cases, not examples in the 1916 book.

## Findings

### SRC-0064 — m140 declared source manuscript and exact edition are not traceable

**Evidence**
- All seven m140 Skills declare `约翰·杜威《民主主义与教育》.md`.
- The complete recursive education repository main tree contains the seven m140 Skill files but no matching source manuscript/book folder.
- Source anchors use internal analysis labels such as “1.1全书哲学级定调”, “4.2概念六”, “7.2核心短句”, “9.2模型”, “附录工具一/三/四”, and “11.3实践计划”, rather than stable original book chapter/page locators.
- The exact English/Chinese edition, translator, publisher, year, and page mapping are not consistently identified.

**Risk**: medium-high. The source chain and page-level quotations cannot be reproduced.

**Required correction**
- Restore/version the exact source manuscript and identify the precise 1916/translated edition.
- Map internal analysis headings to actual source chapters/pages.
- Label each R item P/S/O/T and distinguish source text from later works and the distiller's tools.

### SRC-0065 — m140 imports the 1938 miseducation framework and later case studies into the 1916 book's source/application layer

**Evidence**
- m140-miseducation-alert quotes the definition of “miseducative experience” and treats continuity/interaction as its audit framework while declaring only *Democracy and Education* as source_book. The Skill itself notes that *Experience and Education* (1938) explicitly clarifies the miseducation criterion, but the R block still presents the definition as if it were a source quotation from the 1916 book.
- m140-experience-loop lists High Tech High as a “书中的应用” although the institution is a later contemporary school model.
- m140-miseducation-alert lists Sudbury Valley School as a “书中的应用” although the school was founded decades after the 1916 publication.
- m140-theory-translation presents Tao Xingzhi's later reinterpretation, Dewey's 1919–1921 China visit, and the 1922 school system as “书中的应用” under a 1916 book source. These events postdate the book.

**Risk**: high. This mixes primary text, later author works, later institutions, and modern/Chinese historical transfer cases.

**Required correction**
- Add *Experience and Education* (1938) as a separate primary source for the miseducation definition and formal continuity/interaction framework.
- Move High Tech High and Sudbury Valley to “后世案例/迁移应用”, with independent evidence.
- Move Tao Xingzhi, Dewey's China visit, and the 1922 school-system history to a separate Chinese reception/history section, not “书中的应用”.
- Do not attribute any post-1916 case or statement to the 1916 book.

### METH-0064 — the experience-loop Skill reduces Dewey's experience theory to “action + tangible consequence” and reduces pragmatism to “truth is effect”

**Evidence**
- m140-experience-loop says “答不出做错了会怎样，就还没有后果回路”, and frames a real deliverable/real audience/real cost as the defining criterion of experience.
- It further says “知识是解决问题的工具” and “真理的标准是效果”.
- Dewey's 1916 account emphasizes the active and passive sides of experience, the relation between action and undergoing, the continuity and reconstruction of experience, and the growth of meaning and capacity to direct subsequent experience. Not every educative experience requires a tangible product, public audience, or measurable external penalty.
- The phrase “truth is the effect” compresses Dewey's pragmatism into a crude instrumentalist slogan and loses the role of inquiry, warranted assertion, and the wider consequences of experience.

**Risk**: high for conceptual reduction. It can exclude reflective, observational, aesthetic, and exploratory learning that has no immediate public product.

**Required correction**
- Define experience through the interaction of doing/undergoing, meaning, context, and continuity—not solely through tangible output or cost.
- Treat “real consequence” as a useful design test for some learning projects, not a universal definition.
- Replace “truth is the effect” with a more precise account of inquiry and the consequences that warrant or revise beliefs.

### METH-0065 — the five-question filter and seven-step redesign are distiller-created tools, not Dewey's formal procedures

**Evidence**
- m140-five-question-filter presents a five-question decision filter (social function, perplexity, continuity, consequence, growth) as a “强制过滤表” and says only learning passing all five is worth investing in.
- m140-experience-redesign-seven-step presents a seven-step sequence from social function to growth audit as a reusable method, and describes it as if it were the book's method.
- Their anchors point to internal analysis headings and appended tools, not to an author-prescribed five-question or seven-step procedure in the 1916 book.
- Both tools combine several Deweyan principles with later 1938 concepts and the distiller's own stop rules.

**Risk**: high for authorship attribution and decision rigidity. The tools may be useful but should not be treated as source-certified tests.

**Required correction**
- Label both as distiller operationalizations derived from Dewey's principles.
- Replace “五问皆过才值得投资” with a context-sensitive diagnostic, allowing basic research, pure mathematics, and exploratory study whose social use is delayed or uncertain.
- Identify which criteria come from 1916, which from 1938, and which are added by the distiller.

### METH-0066 — the miseducation alert turns a normative principle into an arbitrary six-month measurement rule and a remote-indicator veto

**Evidence**
- m140-miseducation-alert requires “当天达标率 + 六个月后追踪指标” and says the remote indicator should prevail when short- and long-term measures diverge.
- The six-month interval, selected indicators (initiative, transfer, attitude to the unknown), and “远期优先/一票否决” rule are not specified by Dewey in the 1916 book or as a universal measurement protocol in the 1938 text.
- The Skill's own boundary section says “growth” and “miseducation” lack a fully operational measurement definition and remote indicators must be designed by the user.

**Risk**: medium-high. A useful long-term audit is made to look like a universal evidence-based measurement rule.

**Required correction**
- Label six months and the indicator set as optional evaluation design choices.
- Require baseline, comparison, measurement reliability, context, and alternative explanations before concluding that a program is miseducative.
- Do not automatically privilege a remote indicator if it is weak, confounded, or unrelated to the intended learning outcome.

### METH-0067 — the “embryonic society” Skill adds a teacher “last vote”, appeal rules, and power-allocation mechanisms not established as Dewey's original institutional design

**Evidence**
- m140-embryonic-society-design correctly uses Dewey's “simplified, purified, and better-balanced” social environment and democratic associated life.
- It then prescribes an institutional package: weak-member experience first, equal voting weight, appeal channels, error as non-punitive material, and the teacher as “environment designer + last vote”.
- These may be useful contemporary governance choices, but the 1916 source does not establish this exact rule set or the teacher's final vote as a Deweyan standard.
- The teacher's authority and responsibility in Dewey's broader account require contextual interpretation; a universal final-vote rule may undermine the participation and shared interests the Skill seeks to protect.

**Risk**: medium-high. A proposed governance design is attributed too closely to Dewey and may create a contradiction between equal participation and a privileged final vote.

**Required correction**
- Label the voting, appeal, speaking-order, and “last vote” rules as distiller-designed governance mechanisms.
- Explain when teacher intervention is justified (safety, legal responsibility, unequal power, lack of experience) and how it remains accountable.
- Do not equate democratic education with a fixed voting procedure.

### METH-0068 — the theory-translation three-question model and the Tao Xingzhi narrative overstate a single-line transfer of Dewey's theory

**Evidence**
- m140-theory-translation presents the three questions (original problem domain, destination problem domain, transferable method/value layer) as a general translation model.
- It states that Tao Xingzhi “逆转” Dewey's “education is life” into “life is education” and “school is society” into “society is school”, while preserving a common “experience reconstruction” core.
- The three-question model is the distiller's framework, not a Dewey-authored model.
- The Tao Xingzhi relationship is historically more complex than a simple inversion: Tao's formulations were developed in China's own political, social, and educational context and should be supported by Tao's primary texts and scholarship rather than inferred from Dewey's 1916 book.
- The claim that the 1922 “六三三” school system directly came from Dewey's disciples and the claim that it later became paper-only due to war and Sovietization need separate historical evidence.

**Risk**: high for intellectual-history simplification and attribution.

**Required correction**
- Label the three-question translation model as a distiller framework.
- Distinguish Dewey's own propositions, Tao Xingzhi's transformation, and later Chinese educational institutions.
- Cite Tao's primary texts and reliable scholarship for the “life is education”, “society is school”, and “teaching-learning-doing unity” formulations.
- Support the 1922 curriculum/system history and later institutional changes with separate historical sources; avoid a single-cause narrative.

### METH-0069 — the “simplified, purified, balanced society” interpretation narrows purification to a blacklist of oppressive practices

**Evidence**
- m140-embryonic-society-design paraphrases purification as removing oppression, humiliation, monopolized speech, and retrospective punishment.
- Dewey's formulation in *Democracy and Education* is broader: simplify and order the factors of the desired disposition, purify and idealize existing social customs, and create a wider/better-balanced environment than the one the young would otherwise encounter.
- The Skill's list may be a defensible contemporary application, but it does not exhaust the original concept of purification/idealization.

**Risk**: medium. The application is useful but risks shrinking a broader cultural and educational principle into a narrow prohibition list.

**Required correction**
- Keep “purify and idealize social customs” as the source-level formulation.
- Label the blacklist of humiliation, domination, and retaliation as a contemporary operationalization.
- Include positive selection/idealization of cooperative, inquiry-supporting, and mutually communicative practices, not only prohibited behaviors.

## What is supported

- The 1916 book critiques education as preparation for a remote future and presents education as continuous reconstruction of experience.
- The school is described as a special social environment that simplifies, purifies/idealizes, and balances social influences.
- Democracy is treated as a mode of associated living and shared communication of experience, not merely a voting mechanism.
- *Experience and Education* (1938) is the separate source for the later explicit formulation of continuity, interaction, and miseducative experience.
- The Skills' five-question, seven-step, long-term audit, governance, and theory-translation tools may be retained as contemporary operationalizations if their provenance is clear.

## Sources checked

1. Project Gutenberg, *Democracy and Education* (1916), full text: https://www.gutenberg.org/cache/epub/852/pg852-images.html
2. Teaching American History, Dewey's Chapter 6 (1916): https://teachingamericanhistory.org/document/democracy-and-education-chapter-6/
3. Teaching American History, Dewey's Chapter 7 (1916): https://teachingamericanhistory.org/library/document/democracy-and-education-chapter-7/
4. Forage, *Democracy and Education* (1916 text), especially Chapter 1 and Chapter 7: https://forage.com/dewey/democracy-and-education/
5. Stanford Encyclopedia of Philosophy, “John Dewey”: https://plato.stanford.edu/entries/dewey/
6. Dewey, *Experience and Education* (1938), bibliographic/text source to be added with exact edition before quotation certification.

## Disposition

- Reviewed: 7/7 m140 Skills.
- Confirmed findings: 8 (2 source/version/case chronology issues and 6 conceptual/method attribution issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript and translation; add *Experience and Education* (1938) as a separate source; reclassify later case studies; relabel five-question/seven-step and governance tools as distiller operationalizations; correct the experience/pragmatism reduction and Tao Xingzhi transfer narrative.
