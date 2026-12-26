# CONFLICT-0027 — Bowlby Attachment and Loss Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m146, John Bowlby, *Attachment and Loss* trilogy, 7 Skills  
Paths reviewed:
- `skills/cangjie-m146-base-four-questions/SKILL.md`
- `skills/cangjie-m146-defensive-process-lens/SKILL.md`
- `skills/cangjie-m146-internal-working-model/SKILL.md`
- `skills/cangjie-m146-mourning-sequence/SKILL.md`
- `skills/cangjie-m146-reading-detachment/SKILL.md`
- `skills/cangjie-m146-secure-base-lens/SKILL.md`
- `skills/cangjie-m146-three-conditions-separation/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare the trilogy's volume boundaries and key claims against NLM/WorldCat/Google Books records and accessible primary-text excerpts. Checked the four phases of mourning, defensive exclusion, separation response, secure base, internal working models, and the historical pathway to the Platt Report. This is not a page-by-page collation against the exact Chinese translation because the declared `LY.md` manuscript and exact translated editions are absent.

## Source baseline

Bowlby's *Attachment and Loss* is a three-volume work:
- Vol. I, *Attachment* (1969; 2nd ed. 1982): the child's tie to the mother/attachment figure, attachment behavior, secure base, and internal working models.
- Vol. II, *Separation: Anxiety and Anger* (1973): separation anxiety, fear, and responses to separation, including the protest/despair/detachment observations.
- Vol. III, *Loss: Sadness and Depression* (1980; 2nd ed. 1982): mourning, depression, and defensive processes. The four phases of mourning and the developed account of defensive exclusion belong here.

The historical change in British hospital visiting was a joint pathway: Bowlby's research helped change professional opinion; James Robertson's films and advocacy made children's distress visible; the Platt Committee's 1959 report recommended unrestricted parental visiting and accommodation for parents. It should not be attributed to Bowlby alone.

## Findings

### SRC-0105 — m146 declared `LY.md` source manuscript and exact volume editions are not traceable

**Evidence**
- All seven m146 Skills declare `约翰·鲍尔比《依恋与丧失：依恋三部曲》LY.md`.
- The complete recursive education repository main tree contains the seven m146 Skill files but no matching `LY.md`, book folder, or source text.
- The cards correctly identify relevant volumes (Vol. I/II/III), but do not consistently specify first vs second editions, publication years, translation details, or page mapping.
- Internal anchors such as “第二节六句其五”, “第三节模型四”, “表6-2 J7”, and “第十节四问” are analysis-manuscript locations, not original volume/chapter/page references.

**Risk**: medium-high. The trilogy's broad source mapping is visible, but precise quotation and edition verification cannot be reproduced.

**Required correction**
- Restore/version the exact `LY.md`.
- Record each volume as a separate source item with its edition/year and Chinese translation.
- Map all claims to the exact volume, chapter, and page; label R items P/S/O/T.

### SRC-0106 — the hospital-visiting reform is attributed too exclusively to Bowlby and not to the full research/advocacy/policy chain

**Evidence**
- m146-reading-detachment says Bowlby's observations directly changed Britain's hospital-visiting system.
- Historical sources show that Bowlby's separation research contributed to changing professional opinion, while James Robertson's films (especially *A Two-Year-Old Goes to Hospital*) demonstrated the distress to a wider audience; Robertson and colleagues presented evidence to the Platt Committee, whose 1959 report recommended unrestricted visiting and accommodation for parents.
- Later historians emphasize that the Platt Report and advocacy by the National Association for the Welfare of Children in Hospital were important in implementation. The reform was not a single-author or single-book outcome.

**Risk**: medium-high for historical attribution.

**Required correction**
- Describe Bowlby as a major theoretical/research contributor, not the sole direct cause.
- Name James Robertson's observational films and advocacy, the Platt Committee/1959 report, and later implementation groups.
- Distinguish research influence, policy recommendation, and actual hospital-practice change.

### METH-0105 — the four-question and “three conditions” frameworks are distiller operationalizations, not Bowlby's formal diagnostic tests

**Evidence**
- m146-base-four-questions explicitly labels its four questions as “转述·推断” and says they compress five models into one diagnostic entry.
- m146-three-conditions-separation presents “可预期、可解释、可重逢” as a three-part separation test and states that missing any one condition causes the response to move toward despair or detachment.
- The trilogy discusses secure base, separation, predictability, reunion, and caregiving, but the exact four-question checklist and three-condition pass/fail rule are not established as Bowlby's validated diagnostic instruments.
- The “三可” rule is a useful planning heuristic, but its deterministic conclusion exceeds the source evidence.

**Risk**: high if used as a diagnostic or causal rule; lower if used as a structured planning prompt.

**Required correction**
- Label both as distiller-created checklists.
- Replace “缺一件就会走向绝望或疏离” with “缺项可能增加不确定性/压力，需结合分离时长、照护替代、关系质量、气质和环境判断”.
- State explicitly that the four questions and three conditions are not standardized clinical measures.

### METH-0106 — the separation sequence is overgeneralized and detachment is equated too directly with defense rather than treated as a context-dependent response

**Evidence**
- m146-reading-detachment says separation follows a predictable protest → despair → detachment sequence and states “疏离不是恢复，而是防御”; it further says suddenly quiet children are often the most seriously harmed.
- Bowlby's work describes observed response patterns in children separated from attachment figures; it does not establish that every child follows the same sequence or that every quiet/less expressive child is in a defensive detachment state.
- The Skill itself acknowledges individual differences and non-sequential cases, but its headline and core conclusion still overstate the inference.
- Detachment, defensive exclusion, and later adaptation are related but distinct constructs across Vols. II and III; they should not be treated as synonyms.

**Risk**: high for false-positive labeling and pathologizing temperament or ordinary adaptation.

**Required correction**
- Use the sequence as one possible observed pattern, not a universal law.
- Do not infer defensive detachment from quietness alone; require context, prior attachment behavior, separation duration, reunion behavior, and alternative explanations.
- Distinguish separation response (Vol. II) from defensive exclusion (Vol. III).

### METH-0107 — the mourning model overstates that prohibiting crying/talking causes chronic or delayed pathology

**Evidence**
- m146-mourning-sequence correctly cites Vol. III and notes that the phases are not clear-cut and individuals may oscillate.
- It also says blocked mourning (“不许哭、不许提、无人可依”) will turn into chronic or delayed pathology and treats suppression as the main cause.
- Bowlby describes pathological mourning and defensive processes, including defensive exclusion, but the relationship between social inhibition, individual attachment history, loss circumstances, and pathological outcomes is more complex than a single prohibition→pathology chain.
- Cultural variation in mourning and differences in bereavement context require caution; the Skill itself acknowledges its evidence base is largely Western and clinical.

**Risk**: medium-high. A support principle is turned into a causal claim that may pathologize culturally varied grief expression.

**Required correction**
- State that social prohibition can obstruct expression/support and may contribute to difficulties; do not present it as a sufficient or necessary cause of pathological mourning.
- Preserve the source's non-linear phase description and individual variation.
- Separate supportive practice recommendations from clinical claims about pathological grief.

### METH-0108 — the internal working model's “three default settings” are a distiller summary, not Bowlby's exact three-part model

**Evidence**
- m146-internal-working-model presents three defaults: “我是否值得被爱、他人是否可靠、求助是否会被回应”.
- Bowlby's internal working model concerns organized expectations/models of the self and attachment figure, including availability/responsiveness and the likely consequences of seeking care; the Skill's three-question format is a useful modern operationalization.
- The R block labels it as “转述·推断”, but the title/summary sometimes describes these as the model's exact components.

**Risk**: medium. A helpful shorthand may be mistaken for a canonical three-factor structure or measurement instrument.

**Required correction**
- Label the three questions as an operationalization of self/other/relationship expectations.
- Keep the source-level construct broader and avoid presenting the three questions as Bowlby's exhaustive formal taxonomy.
- Do not infer a stable internal working model from one behavior or one relationship.

### METH-0109 — secure base is expanded from an attachment figure to “person/place/time” and transferred to teams without a clear analogy boundary

**Evidence**
- m146-secure-base-lens defines a base through “人、地点、可歇之处” and applies it to leaders, teams, partners, and organizations.
- Bowlby's secure base is primarily a function of the attachment figure/relationship from which a child can explore and to which the child can return; physical settings and predictable routines can support this function but are not identical to the attachment figure.
- The team/leadership application is an analogy, not a validated extension of infant attachment theory to organizational leadership.
- The Skill itself acknowledges the limits of adult/organizational transfer but its core description still treats the concepts as directly interchangeable.

**Risk**: medium-high for category expansion.

**Required correction**
- Separate attachment figure, environmental base, and predictable routine as distinct supports.
- Label team/leadership/partner applications as analogy/transfer and identify what evidence would validate them in that domain.
- Do not infer attachment security from the presence of a comfortable location or a responsive manager alone.

### METH-0110 — defensive-process indicators are too nonspecific to support the implied inference of defensive exclusion

**Evidence**
- m146-defensive-process-lens activates on “我不在乎”, “我没感觉”, “记不清”, “一提就岔开” and interprets these as possible defensive exclusion.
- Bowlby discusses defensive exclusion in Vol. III as a theoretical account of information being excluded from further processing, especially in relation to attachment and loss.
- The same observable behaviors can arise from ordinary forgetting, language limitations, fatigue, cultural communication style, neurodevelopmental differences, depression, medication, or deliberate privacy. The Skill does not provide a validated measure or differential assessment.
- The Skill's boundary warns against diagnosis and forced disclosure, but its “找切断的信息” exercise can still encourage users to infer hidden trauma or defense from ambiguous signals.

**Risk**: high in clinical, educational, and organizational use if treated as an explanation rather than a hypothesis.

**Required correction**
- Treat defensive exclusion as one hypothesis, not a default explanation for quietness or memory gaps.
- Require context, longitudinal pattern, corroborating evidence, and alternative explanations before applying the concept.
- Remove the instruction to write down “three sentences one does not want to remember” as a general-purpose exercise; use it only with consent and appropriate professional support.

## What is supported

- The three-volume source structure is clear: Attachment (Vol. I), Separation (Vol. II), Loss (Vol. III).
- The four mourning phases are in Vol. III; the three separation responses are discussed in Vol. II.
- Secure base and internal working models belong to the attachment theory developed in Vol. I.
- Defensive exclusion is developed in Vol. III and should be distinguished from separation detachment.
- Bowlby and Robertson's research influenced hospital visiting reform, with Robertson's films/advocacy and the Platt Report central to the policy pathway.
- The Skills' four-question, three-condition, and organizational transfer tools may be retained as distiller-created applications if their non-clinical, non-diagnostic status is explicit.

## Sources checked

1. NLM Catalog, *Attachment and Loss*, 2nd edition (1982), volume 1 record: https://www.ncbi.nlm.nih.gov/nlmcatalog/8412414
2. Google Books, *Attachment and Loss*, Vol. I, 1969 bibliographic record: https://books.google.com/books?id=QE3uAAAAMAAJ
3. Google Books, *Loss: Sadness and Depression*, Vol. III, 2nd ed. (1982): https://books.google.com/books/about/Loss.html?id=8bYkAQAAMAAJ
4. Bowlby, *Loss: Sadness and Depression*, four phases of mourning excerpt: https://timothydavidson.com/Library/Books/Bowlby-Attachment/John-Bowlby-Loss-Sadness-And-Depression-Attachment-and-Loss-1982.pdf
5. Cambridge, “Bowlby's Trilogy”, on volume boundaries and defensive exclusion: https://www.cambridge.org/core/journals/bjpsych-advances/article/bowlbys-trilogy/6B3BE749EE3A30C5C9D613AB5F766FAD
6. Historical study of hospital visiting reform, Bowlby/Robertson/Platt Report: https://pmc.ncbi.nlm.nih.gov/articles/PMC3752975/
7. PubMed historical article on changes in children's hospital care: https://pubmed.ncbi.nlm.nih.gov/9644334/

## Disposition

- Reviewed: 7/7 m146 Skills.
- Confirmed findings: 8 (2 source/history issues and 6 construct/diagnostic-boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact `LY.md` and volume-specific translations; label the four-question and three-condition tools as distiller checklists; distinguish separation response, defensive exclusion, and mourning; correct the hospital-reform attribution; and prevent clinical/organizational overextension.
