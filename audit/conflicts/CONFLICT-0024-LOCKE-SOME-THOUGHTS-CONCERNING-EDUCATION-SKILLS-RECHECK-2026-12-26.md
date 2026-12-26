# CONFLICT-0024 — Locke Some Thoughts Concerning Education Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m143, John Locke, *Some Thoughts Concerning Education* (1693), 7 Skills  
Paths reviewed:
- `skills/cangjie-m143-autonomy-handover/SKILL.md`
- `skills/cangjie-m143-blank-slate-diagnosis/SKILL.md`
- `skills/cangjie-m143-four-tier-priority/SKILL.md`
- `skills/cangjie-m143-habit-opportunity-design/SKILL.md`
- `skills/cangjie-m143-honor-lever/SKILL.md`
- `skills/cangjie-m143-rule-minimization/SKILL.md`
- `skills/cangjie-m143-seven-step-loop/SKILL.md`

Review method: read all seven Skills; inspect complete education repository main tree; compare Locke's 1693 text against the public-domain full text; distinguish *Some Thoughts Concerning Education* from *An Essay Concerning Human Understanding*; verify the modern studies cited for habit formation, marshmallow-test replication, environmental reliability, and praise. This is not a page-by-page collation against the exact Chinese translation because the declared `.md` analysis manuscript and edition are absent.

## Source baseline

Locke's *Some Thoughts Concerning Education* was first published in 1693. In §1 he says that nine out of ten people are what they are, good or evil, useful or not, by their education; he also explicitly acknowledges differences in natural constitution and genius. In §134 he lists four educational endowments as **virtue, wisdom, breeding, and learning**, in that order; §135 places virtue first and most necessary. The opening “a sound mind in a sound body” is a separate framing proposition, not the first item in this four-part list. The “blank slate” doctrine is most directly associated with *An Essay Concerning Human Understanding* (1690), Book II, Chapter I, and should not be conflated with the education treatise's “nine out of ten” claim.

The modern evidence used by the Skills must be sourced separately. Lally et al. (2009/2010) studied 96 volunteers; 39 participants had good-fitting habit curves, with a median of 66 days to 95% of the modeled asymptote and a range of 18–254 days. Missing one opportunity did not materially affect the process; the paper does not establish a three-day failure rule. Watts, Duncan, and Quan (2018) found the marshmallow-test association with later achievement was reduced by about two-thirds after controls, not eliminated. Kidd, Palmeri, and Aslin (2013) separately tested environmental reliability. These are different studies and different claims.

## Findings

### SRC-0085 — m143 declared source manuscript and exact Chinese edition are not traceable

**Evidence**
- All seven m143 Skills declare `约翰·洛克《教育漫话》.md`.
- The complete recursive education repository main tree contains the seven m143 Skill files but no matching source manuscript/book folder.
- Source anchors use internal analysis headings such as “4.2概念”, “7.1论点”, “9.2模型”, “附录工具”, “十、终极一句话”, rather than stable original section/page locators.
- The exact Chinese translation, translator, publisher, year, and edition mapping are not specified.

**Risk**: medium-high. Exact quotation and analysis provenance cannot be independently reproduced.

**Required correction**
- Restore/version the exact source manuscript and identify the precise Chinese edition/translation.
- Map internal analysis headings to Locke's numbered sections (e.g. §1, §134–§135, §200).
- Mark R items P/S/O/T; distinguish original text from modern evidence and distiller synthesis.

### SRC-0086 — “blank slate” is imported from Locke's epistemology and conflated with the 1693 education treatise

**Evidence**
- m143-blank-slate-diagnosis labels “白板/Tabula Rasa” as a core concept in *Some Thoughts Concerning Education* and uses it as the source for a broad “experience writes the person” diagnostic.
- The famous blank-slate discussion is directly developed in *An Essay Concerning Human Understanding* (1690), Book II, Chapter I; *Some Thoughts* §1 instead makes a claim about the influence of education while explicitly acknowledging natural constitutions and differences in genius.
- The education treatise's “nine out of ten” statement is not equivalent to a claim that all human differences are written by education or that innate dispositions can be suspended during diagnosis.

**Risk**: high. A distinct epistemological thesis is being used to strengthen an educational causal claim beyond the 1693 text.

**Required correction**
- Add *An Essay Concerning Human Understanding* as a separate source for tabula rasa.
- In *Some Thoughts*, cite §1 for the “nine out of ten” education claim and preserve Locke's explicit qualification about natural constitution/genius.
- Do not infer “all traits are acquired” from the education treatise.

### SRC-0087 — modern and later historical cases are presented as “book applications” in a 1693 work

**Evidence**
- m143-blank-slate-diagnosis presents the 1970s Genie case and the 2018 marshmallow-test replication as “书中的应用”.
- m143-habit-opportunity-design uses Lally et al. (2009/2010) as a case from Locke's analysis.
- m143-honor-lever uses Cimpian and modern praise studies as “书中的应用”.
- m143-four-tier-priority and m143-autonomy-handover present John Stuart Mill's education by James Mill and Benjamin Franklin's thirteen virtues as if they were Locke's own book cases or direct demonstrations of Locke's method.
- All these cases postdate 1693; some are modern empirical studies and others are later biographies/autobiographies.

**Risk**: high. Source chronology and case provenance are misrepresented.

**Required correction**
- Move all later cases to “后世案例/现代证据/迁移应用”.
- Cite each study or biography independently.
- Do not describe later figures or experiments as “书中应用” or as direct empirical validation of Locke.

### METH-0085 — the four-tier priority model misstates Locke's explicit four educational endowments

**Evidence**
- m143-four-tier-priority states Locke's order is “身体→德行→礼仪→学问”.
- Locke §134 explicitly lists four things: “virtue, wisdom, breeding and learning”; §135 says virtue is first and most necessary.
- The opening “sound mind in a sound body” is a separate framing statement in §1. It is not one of the four endowments in §134. The Skill omits wisdom and inserts health/body as a tier, while translating breeding as manners/礼仪.
- The model's red-light veto, reverse repair sequence, and use in team management are the distiller's operationalization.

**Risk**: high for source fidelity. The central value hierarchy is changed by omission and insertion.

**Required correction**
- Preserve Locke's four-part list: virtue → wisdom → breeding → learning.
- Discuss health/body as a separate foundational condition, not as a substitute for wisdom within the four-part list.
- Label the red-light filter and reverse-repair procedure as distiller-created.

### METH-0086 — the Lally 66-day finding is misreported and turned into a hard three-day habit rule

**Evidence**
- m143-habit-opportunity-design says Lally's study found an “average” of about 66 days, that single missed days are harmless, and that consecutive multi-day interruption is fatal; it sets a three-day reset rule.
- Lally et al. studied 96 volunteers; the median time to reach 95% of modeled automaticity asymptote was 66 days among 39 participants whose curves fitted well, with a range of 18–254 days.
- The paper says missing one opportunity did not materially affect habit formation. It does not establish that three consecutive missed days are fatal or require restarting from day one.
- The paper discusses another study in which a week-long lapse was associated with reduced likelihood of future performance; that is not a universal three-day rule.

**Risk**: high. A heterogeneous, small-sample result is converted into a rigid universal threshold and false failure condition.

**Required correction**
- Use “median 66 days in the subset with good model fit; range 18–254 days”, not “average 66 days”.
- Remove the three-day fatal/reset rule.
- Describe habit formation as individual, behavior- and context-dependent; one missed opportunity is not equivalent to a week-long lapse.

### METH-0087 — m143 conflates the Watts marshmallow replication with the Kidd environmental-reliability experiment

**Evidence**
- m143-blank-slate-diagnosis attributes the conclusion “the real cause is environmental trust rather than willpower” to Watts et al. (2018).
- Watts, Duncan, and Quan (2018) found that the association between delay time and later achievement was reduced by about two-thirds after controlling for family background, early cognitive ability, and home environment; it was not “almost eliminated” and the study did not directly test environmental trust as the causal mechanism.
- Kidd, Palmeri, and Aslin (2013) separately showed that children's waiting decisions were moderated by beliefs about environmental reliability.
- The Skill combines these two studies into a single causal conclusion and then maps it to Locke's consistency principle.

**Risk**: high. Two different research designs and conclusions are merged into an unsupported causal statement.

**Required correction**
- Cite Watts et al. (2018) for the attenuated association after controls.
- Cite Kidd et al. (2013) for environmental reliability affecting waiting behavior.
- Do not claim either study proves that environmental trust is the “real cause” or validates Locke's theory directly.

### METH-0088 — the cited Cimpian–Mu–Weisman “2017 meta-analysis of 150 studies” is not bibliographically traceable and effort praise is overgeneralized

**Evidence**
- m143-honor-lever claims “Cimpian, Mu & Weisman (2017) 元分析150余篇研究” proves process praise is robustly superior to trait praise.
- The Skill does not give a title, journal, DOI, or complete author list for this alleged meta-analysis; the cited record could not be matched to the stated bibliographic description.
- The established Mueller & Dweck (1998) study reports six experiments showing negative consequences of intelligence praise relative to effort praise in the tested conditions; this is not a 150-study meta-analysis.
- Later research notes that effort praise can also have limited or adverse effects, especially when it implies low ability or is used without attention to strategies and context; “effort praise always wins” is not a universal rule.

**Risk**: high for citation integrity and overgeneralization.

**Required correction**
- Supply the exact bibliographic record for the alleged 2017 meta-analysis or remove that attribution.
- Cite the actual studies used (e.g. Mueller & Dweck 1998) and distinguish single experiments, reviews, and meta-analyses.
- Replace “praise effort, never traits” with context-sensitive process feedback that recognizes strategy, progress, effort quality, and learner interpretation.

### METH-0089 — Genie is incorrectly called a “natural experiment” and used to infer a general critical-period rule

**Evidence**
- m143-blank-slate-diagnosis calls the Genie case a natural experiment and uses it to conclude that language and socialization have an irreversible critical period.
- Genie was a single, highly atypical case involving severe deprivation, trauma, health complications, and subsequent interventions; it was not a controlled natural experiment that isolates one causal variable.
- Her outcomes cannot establish a universal irreversible boundary for language, personality, or socialization, nor directly validate Locke's 17th-century educational thesis.

**Risk**: high. A single case is used as causal proof and may encourage deterministic judgments about later learners.

**Required correction**
- Describe Genie as a case study, not a natural experiment.
- Separate deprivation effects, language acquisition, trauma, neurological/health factors, and post-rescue intervention.
- Do not infer universal irreversibility or use the case as direct proof of Locke's claims.

### METH-0090 — the “≤3 rules / 100% execution” constraint is an analyst heuristic, not Locke's numeric rule

**Evidence**
- m143-rule-minimization and m143-seven-step-loop require no more than three rules, require each rule to be executable 100% of the time, and delete any rule that fails a strict test.
- Locke argues for a small number of important rules and consistent observance; he does not specify a universal maximum of three or a 100% execution requirement.
- The Skills themselves recognize that safety-critical domains may need more detailed rules, which shows the number is context-dependent.

**Risk**: medium-high. A useful simplicity heuristic is presented as a universal author-backed rule and may conflict with safety, legal, or procedural requirements.

**Required correction**
- Label “≤3” as an optional working heuristic.
- Replace “100% execution” with a feasibility/reliability test and explicit exception handling.
- Distinguish simple household/character rules from technical, safety, and compliance procedures.

### METH-0091 — the seven-step loop and autonomy-handover criterion are distiller-created systematizations, not Locke's explicit seven-step method

**Evidence**
- m143-seven-step-loop calls its sequence a complete Locke method and presents seven steps from blank-slate diagnosis to autonomy transfer.
- The seven-step sequence combines ideas scattered across the book with modern habit design, rule engineering, feedback templates, and withdrawal tests.
- m143-autonomy-handover calls “whether it makes me no longer need it” the unique criterion of maturity, and uses a 90-day habit/30-day withdrawal test.
- Locke emphasizes self-government, reason, habit, and the tutor's role, but the exact seven-step pipeline and unique withdrawal test are not prescribed in the 1693 text.

**Risk**: high for authorship attribution and overgeneralization. The model may be useful, but it is not a source-certified Locke procedure.

**Required correction**
- Label the seven-step loop and autonomy handover as distiller reconstructions/operationalizations.
- Separate Locke's own educational aims and methods from modern habit/withdrawal testing.
- Do not use “unique criterion” for professional, safety, or long-term support relationships where continued external assistance may remain appropriate.

## What is supported

- Locke's §1 statement that nine out of ten are shaped by education is present in the 1693 text, alongside an explicit qualification about natural constitution and genius.
- Locke §134 lists virtue, wisdom, breeding, and learning; §135 places virtue first.
- Locke gives substantial weight to habit, self-government, reason, and the love of praise/commendation, while criticizing reliance on corporal punishment.
- Locke recommends few important rules and consistency, but does not set a universal three-rule limit.
- The Skills' modern examples and operational procedures may be retained if clearly separated from the 1693 source and evaluated with their own evidence.

## Sources checked

1. John Locke, *Some Thoughts Concerning Education* (1693), full text: https://www.johnlocke.net/p/some-thoughts-concerning-education.html
2. Online Library of Liberty, *The Works of John Locke*, vol. 8, §§133–135: https://dev.oll.libertyfund.org/titles/locke-the-works-vol-8-some-thoughts-concerning-education-posthumous-works-familiar-letters/read
3. Watts, Duncan & Quan (2018), “Revisiting the Marshmallow Test”: https://www.psychologicalscience.org/journals/psychological-science/0956797618761661/
4. Kidd, Palmeri & Aslin (2013), “Rational snacking”: https://www.sciencedirect.com/science/article/pii/S0010027712001849
5. Lally et al. (2009/2010), “How are habits formed: Modelling habit formation in the real world”: https://onlinelibrary.wiley.com/doi/10.1002/ejsp.674
6. Mueller & Dweck (1998), “Praise for intelligence can undermine children's motivation and performance”: https://pubmed.ncbi.nlm.nih.gov/9686450/
7. Amemiya & Wang (2018), “Why Effort Praise Can Backfire in Adolescence”: https://onlinelibrary.wiley.com/doi/full/10.1111/cdep.12284

## Disposition

- Reviewed: 7/7 m143 Skills.
- Confirmed findings: 10 (3 source/chronology issues and 7 construct/evidence/method issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript and translation; separate the 1690 *Essay* from the 1693 education treatise; correct Locke's four-part hierarchy; repair the Lally and marshmallow-study statistics; remove unsupported Cimpian meta-analysis attribution; and label the seven-step loop and operational thresholds as distiller-created.
