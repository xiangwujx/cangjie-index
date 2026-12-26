# CONFLICT-0041 — Jean Piaget Science of Education and the Psychology of the Child Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m161, Jean Piaget, *Science of Education and the Psychology of the Child* (English edition 1970; translated from *Psychologie et pédagogie*), 7 Skills  
Paths reviewed:
- `skills/cangjie-m161-action-symbol-ladder/SKILL.md`
- `skills/cangjie-m161-disequilibrium-engine/SKILL.md`
- `skills/cangjie-m161-four-factor-attribution/SKILL.md`
- `skills/cangjie-m161-image-vs-operation/SKILL.md`
- `skills/cangjie-m161-maturity-training-match/SKILL.md`
- `skills/cangjie-m161-reinvention-principle/SKILL.md`
- `skills/cangjie-m161-structure-diagnosis/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the 1970 English edition's bibliographic record and actual two-part/ten-chapter structure; verify the four development factors, physical/logico-mathematical experience, active method/reinvention, figurative/operative distinction, and the book's statement that sound teaching methods can accelerate development. Check the source of the famous reinvention quotation and distinguish Bruner's enactive–iconic–symbolic representation modes from Piaget's concepts. This is not a page-by-page collation against the exact Chinese translation because the declared `Y.md` manuscript and exact Chinese edition are absent.

## Source baseline

The source is Jean Piaget's *Science of Education and the Psychology of the Child* (Orion Press, 1970), translated by Derek Coltman from *Psychologie et pédagogie*. It is 186 pages and has two parts:
- Part I, “Education and Teaching Since 1935”, eight chapters.
- Part II, “The New Methods: Their Psychological Foundations”, two chapters.

The m161 locators “4.1”, “4.2”, “7.1”, “9.1”, and “六.第一步/第四环/第七步” are internal analysis-file sections, not original book chapter headings.

Piaget identifies four interacting factors in cognitive development: maturation, action/experience with the physical environment, social transmission, and equilibration. Physical and social experience are distinct factors and should not be collapsed without saying so. Piaget also argues that sound methods and a responsive environment can increase efficiency and accelerate development; he does not advocate passive waiting for maturation.

Piaget distinguishes figurative aspects (perceptions/images representing states) from operative aspects (actions and transformations, including reversible operations). These are complementary components of cognition: images are not sufficient for understanding transformations, but they are not simply useless or to be discarded.

The well-known sentence about prematurely teaching a child something they could have discovered is cited as Piaget's “Piaget's Theory” in *Carmichael's Manual of Child Psychology*, p. 715, not as a page in the 186-page *Science of Education and the Psychology of the Child*. The source record must not use “p. 715” as if it were in this book.

The action–image–symbol/enactive–iconic–symbolic sequence is most directly associated with Jerome Bruner's modes of representation in *The Process of Education* (1960). It can be integrated with Piaget's account of action and operations, but should not be attributed to Piaget as an original three-step ladder.

## Findings

### SRC-0173 — m161 declared source manuscript and chapter locators are not traceable to the exact 1970 edition

**Evidence**
- All seven m161 Skills declare `让·皮亚杰《教育科学与儿童心理学》.md`.
- The complete recursive education repository main tree contains the seven m161 Skill files but no matching source manuscript/book folder.
- The locators “4.1”, “4.2”, “7.1”, “9.1”, and “六.第一步/第四环/第七步” are internal analysis headings; the 1970 English book's actual structure is Part I (8 chapters) and Part II (2 chapters).
- The Skills do not consistently identify the English edition, translator (Derek Coltman), original French title, or exact Chinese translation/publisher/year.

**Risk**: high for source traceability and quotation verification.

**Required correction**
- Restore/version the exact `Y.md` and identify the Chinese edition.
- Record the 1970 English edition and Derek Coltman's translation from *Psychologie et pédagogie*.
- Map every internal analysis heading to the actual part/chapter/page; label R items P/S/O/T.

### SRC-0174 — the reinvention quotation's page-715 locator belongs to a different Piaget source, not this 186-page book

**Evidence**
- m161-reinvention-principle cites the famous “each time one prematurely teaches…” sentence under *Science of Education and the Psychology of the Child* and internal headings 4.2/1.4/9.1/7.2.
- The English edition of *Science of Education and the Psychology of the Child* is 186 pages; it cannot contain page 715.
- A source record for the quotation identifies it as Piaget's “Piaget's Theory” in *Carmichael's Manual of Child Psychology*, p. 715.
- The wording is widely circulated with other attributions and page references; it should be anchored to the exact primary source, not transferred to a different Piaget book.

**Risk**: high for exact quotation provenance.

**Required correction**
- Add Piaget's “Piaget's Theory” in *Carmichael's Manual of Child Psychology* as the quotation's separate source and record its edition/page.
- If retaining *Science of Education and the Psychology of the Child* as the conceptual source for active methods, cite the actual passages in its Part II chapters.
- Keep the current Chinese wording labelled as a translation/paraphrase unless matched to the exact edition.

### METH-0198 — the action–image–symbol ladder is a Piaget–Bruner synthesis, not a Piaget-authored three-stage representation model

**Evidence**
- m161-action-symbol-ladder presents “动作—表象—符号” as a general path and attributes its developmental basis to Piaget.
- The triad strongly corresponds to Bruner's enactive, iconic, and symbolic modes of representation, described in *The Process of Education* (1960).
- Piaget contributes the account of action, internalization, operations, and the relation between figurative and operative aspects; he does not provide this exact three-step instructional ladder in the 1970 book.
- The Skill's own boundary says Bruner's system is similar but different, yet the core title and procedure do not identify the triad as a Bruner-derived integration.

**Risk**: high for theory attribution. A useful teaching sequence may be mistaken for Piaget's original model.

**Required correction**
- Label the ladder as a distiller synthesis: Piaget's action/operation account integrated with Bruner's enactive–iconic–symbolic modes.
- Add Bruner (1960) as a separate source.
- Do not say the exact action–image–symbol ladder is a Piaget original.

### METH-0199 — the image–operation Skill makes complementary cognitive aspects sound like mutually exclusive levels

**Evidence**
- m161-image-vs-operation says “直观只能提供图像，逻辑理解必须进入运算” and that “only operation guarantees objective grasp”.
- Piaget distinguishes figurative and operative aspects: figurative aspects represent states; operative aspects transform them. He describes them as complementary components of every cognitive act.
- Images and perceptions are not useless or simply an illusion; they can supply the states that operations relate and transform. The problem is treating a static image as sufficient for understanding a transformation.
- The Skill's “image vs operation” shorthand is useful, but the categorical wording risks implying that figurative representation should be bypassed rather than coordinated with operative thought.

**Risk**: medium-high. It can encourage an unnecessary opposition between visualization and reasoning.

**Required correction**
- Say “图像提供状态表征，运算处理状态之间的转换；图像本身不足以证明掌握转换关系”.
- Preserve the complementarity of figurative and operative aspects.
- Use reversibility and coordinated transformation as evidence of operational understanding, not simply “looking versus doing”.

### METH-0200 — the disequilibrium Skill turns a useful mechanism into an absolute rule that all restructuring requires deliberately created conflict

**Evidence**
- m161-disequilibrium-engine says “没有失衡，就没有重构” and that accommodation occurs only after the old schema fails; it instructs teachers to deliberately create a contradiction.
- Piaget's four-factor account includes maturation, physical experience, social transmission, and equilibration; development is not reducible to teacher-created cognitive conflict.
- Disequilibrium/perturbation can arise through ordinary action, experience, social interaction, or an unexpected result; not every learning episode requires a deliberately engineered contradiction.
- The Skill itself says conflict is only one phase and requires subsequent activity/reconstruction, but the title and core claim still make conflict sound universally necessary.

**Risk**: high for instructional overreach. Teachers may manufacture conflict when the learner instead needs clear modeling, practice, feedback, or missing prerequisite experience.

**Required correction**
- Use “可通过扰动/不匹配促使重新调节” rather than “没有失衡就没有重构” as a universal law.
- Treat designed conflict as one optional intervention when an identifiable prior schema is active.
- Preserve alternative routes: maturation, physical/logico-mathematical experience, social transmission, and gradual coordination.

### METH-0201 — the four-factor attribution Skill collapses four development factors into three diagnostic causes

**Evidence**
- m161-four-factor-attribution identifies four factors: maturation, physical experience, social experience, and equilibration.
- Its R block and operational triage then reduce “why cannot” to three types: structural immaturity, experience deficit, and schema error; physical and social experience are combined into one “experience” category.
- Piaget distinguishes physical experience (acting on objects and abstracting their properties) from social transmission (learning through people, language, instruction, and culture). Their interventions are not interchangeable.
- The Skill's own I section says four variables can be handled separately, but its actual triage does not preserve that separation.

**Risk**: medium-high. A diagnostic tool loses one of the distinctions it claims to preserve.

**Required correction**
- Keep four factors in the diagnostic record.
- If a three-way first-pass triage is retained, label it as a simplification and split the “experience” category into physical and social transmission during follow-up.
- Do not treat equilibration as a directly observable diagnosis; infer it cautiously from patterns across tasks.

### METH-0202 — the reinvention principle expands a conditional warning into a blanket rejection of externally taught knowledge

**Evidence**
- m161-reinvention-principle says “任何由外部灌入的结论都只是言语的幻影” and presents reinvention as the only route to real understanding.
- The source sentence is conditional: it concerns **prematurely** teaching a child something they could have discovered themselves.
- Piaget's active-method argument supports learner activity and teacher-designed situations; it does not mean that all explanation, modeling, explicit instruction, cultural transmission, or conventional knowledge is invalid.
- The Skill's own boundary exempts conventional facts and urgent situations, but the main theory statement remains absolute.

**Risk**: high. The principle can be misused as discovery-only pedagogy and can withhold necessary instruction.

**Required correction**
- Preserve the condition “prematurely teaching what the learner could discover at the current level”.
- Distinguish learner construction of logical relations from direct transmission of conventions, vocabulary, facts, safety rules, and efficient procedures.
- State that teachers provide materials, guidance, questions, feedback, and explicit instruction when needed; reinvention is not abandonment.

### METH-0203 — the maturity–training Skill overstates “training before structure only produces imitation” and conflicts with Piaget's account of acceleration

**Evidence**
- m161-maturity-training-match says that before the structure exists, training “only creates verbal imitation” and emphasizes waiting for maturity.
- In *Science of Education and the Psychology of the Child*, Piaget says the environment can play a decisive role and that sound methods can increase efficiency and even accelerate development (English edition, p. 173).
- The Skill's own I section later says that activity and cooperation can catalyze development and that “stage provides possibility, teaching shapes reality”; this conflicts with the absolute R/I statement.
- Piaget's point is that learning materials and training must be assimilable and suited to the learner's structures, not that instruction before a fully formed stage is always useless or harmful.

**Risk**: high for timing decisions. The Skill could be used to justify withholding instruction or waiting passively.

**Required correction**
- Replace the absolute claim with “training effects depend on the learner's current structures and the type of task; appropriately designed activity and social transmission can support development”.
- Keep maturity as one factor, not a veto on teaching.
- Use task-specific evidence to decide whether to teach, scaffold, model, or wait.

### METH-0204 — the structure-diagnosis Skill uses “can say = image; can do = operation” as an invalid shortcut

**Evidence**
- m161-structure-diagnosis frames the key contrast as “能用言语复述，还是能进行可逆运算” and elsewhere says “会说是图像、会做才是运算”.
- Piaget's figurative/operative distinction is not equivalent to verbal repetition versus observable performance. A learner can verbally describe an operation, and can perform a memorized routine without possessing a reversible operational structure.
- Operational understanding requires coordinated transformations, reversibility, conservation, and transfer across relevant tasks; a single verbal answer or action is not sufficient.
- The Skill correctly warns that its three probes are a distiller combination rather than a standardized Piaget scale, but the slogan remains too coarse for diagnostic use.

**Risk**: high if used to classify learners or set teaching limits from one task.

**Required correction**
- Replace the binary slogan with “言语复述、程序执行和可逆运算是不同证据，须用多个任务交叉验证”.
- Require explanation of transformations, reverse operations, conservation, and transfer.
- Record domain/task specificity; do not infer a global cognitive stage from one probe.

### METH-0205 — several m161 A1 examples are distiller constructions, not empirical teaching cases in the source book

**Evidence**
- m161-action-symbol-ladder's fraction-folding example is explicitly a distiller construction.
- m161-disequilibrium-engine's fraction conflict example is a distiller construction; its liquid-conservation example is a classic Piaget task, but the exact original source is marked “待核”.
- m161-four-factor-attribution's fraction diagnosis is a distiller construction; the four-factor model is source-grounded.
- m161-image-vs-operation's conservation task is a simplified classic example with exact original source “待核”; the fraction-design example is an operationalization.
- m161-maturity-training-match's conservation teaching example is an analysis application, not a verified original teaching record.
- m161-reinvention-principle's fold/cut fraction example is a distiller construction.
- m161-structure-diagnosis's three-probe combination and fraction pretest are distiller operationalizations, not a Piaget standardized instrument.
- Several Skills correctly disclose these limitations in individual A1 entries, but the section heading “书中的应用” and source_chapter fields still blur author examples, research tasks, and new teaching designs.

**Risk**: medium-high for source-example integrity and assessment validity.

**Required correction**
- Rename A1 sections to separate “原著研究/论证”, “经典Piaget任务（另引原始研究）”, and “蒸馏者构造示例”.
- Add original sources for conservation and reversibility tasks rather than relying on the general education book.
- Do not describe the three-probe diagnostic or fraction teaching design as Piaget's standardized method.

## What is supported

- The 1970 book is a translation of *Psychologie et pédagogie* and has two parts with ten chapters.
- Piaget's four interacting factors—maturation, physical experience/activity, social transmission, and equilibration—are source-grounded.
- The distinction between physical and logico-mathematical experience is source-grounded.
- The book argues for active methods, learner activity, and the importance of developmental readiness while also recognizing that sound methods can accelerate development.
- The figurative/operative distinction is Piagetian, but the two aspects are complementary.
- The three-probe diagnosis, action–image–symbol ladder, conflict-design sequence, and fraction examples can be retained as distiller applications if their provenance and limits are explicit.

## Sources checked

1. Piaget, *Science of Education and the Psychology of the Child* (Orion Press, 1970), translated by Derek Coltman; bibliographic record: https://iucat.iu.edu/iun/3813043
2. Actual table of contents, two parts and ten chapters: https://openlibrary.org/books/OL21328260M/Science_of_education_and_the_psychology_of_the_child
3. Piaget, “Piaget's Theory” in *Carmichael's Manual of Child Psychology*, p. 715, as the source for the reinvention quotation: https://files.eric.ed.gov/fulltext/ED104739.pdf
4. Piaget's statement on the importance of sound methods and possible acceleration, *Science of Education and the Psychology of the Child*, p. 173: https://files.eric.ed.gov/fulltext/ED104552.pdf
5. Bruner, *The Process of Education* (1960), enactive/iconic/symbolic modes: https://archive.org/details/processofeducati00brun
6. Piaget's figurative/operative distinction and complementarity: https://www.scribd.com/document/389157760/Bloomsbury-Library-of-Educational-Thought-Bailey-Richard-Kohler-Richard-Piaget-Jean-Jean-Piaget-Bloomsbury-Academic-2014-pdf
7. Piaget's four development factors, secondary synthesis with explicit source attribution: https://stickbyatlas.com/docs/resources/ed-psych/May-20-Piaget.pdf

## Disposition

- Reviewed: 7/7 m161 Skills.
- Confirmed findings: 10 (2 source/quotation issues and 8 conceptual/method/example issues).
- Original education repository: unchanged.
- Next action: restore the exact source manuscript/Chinese edition; correct the source locator for the reinvention quotation; label the action–image–symbol ladder as a Piaget–Bruner synthesis; preserve complementarity of image and operation; separate four development factors; soften the conflict and maturity absolutes; and refine diagnostic criteria beyond “say vs do”.
