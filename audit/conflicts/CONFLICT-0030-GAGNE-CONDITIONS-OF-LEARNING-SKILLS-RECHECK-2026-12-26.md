# CONFLICT-0030 — Gagné Conditions of Learning Skills Recheck (2026-12-26)

## Scope

Repository: `xiangwujx/cangjie-edu-skills` (main)  
Cluster: m149, Robert M. Gagné, *The Conditions of Learning and Theory of Instruction* (1985, 4th ed.), 7 Skills  
Paths reviewed:
- `skills/cangjie-m149-condition-matrix/SKILL.md`
- `skills/cangjie-m149-five-step-design/SKILL.md`
- `skills/cangjie-m149-learning-hierarchy/SKILL.md`
- `skills/cangjie-m149-nine-events-checklist/SKILL.md`
- `skills/cangjie-m149-outcome-classifier/SKILL.md`
- `skills/cangjie-m149-task-analysis/SKILL.md`
- `skills/cangjie-m149-transfer-test/SKILL.md`

Review method: read all seven Skills; inspect the complete education repository main tree; compare against the 1985 fourth edition bibliographic record and accessible book excerpts, including the five learned capabilities, intellectual-skills hierarchy, internal/external conditions, and nine events. Also compare the objective-writing format with Mager and Gagné–Briggs formats. This is not a page-by-page collation against the exact Chinese translation because the declared `LY.md` manuscript and exact edition/translation are absent.

## Source baseline

The exact 1985 fourth-edition title is *The Conditions of Learning and Theory of Instruction* (Holt, Rinehart and Winston). It presents five varieties of learned capability: intellectual skills, cognitive strategies, verbal information, motor skills, and attitudes. It distinguishes internal conditions from external instructional events; describes learning hierarchies for intellectual skills; and includes the nine events of instruction in the 1985 fourth edition.

The intellectual-skills hierarchy represents prerequisite relations among skills. It does not mean that an upper skill literally contains a lower skill as a set. For objective writing, the familiar three-part condition–performance–criterion format is associated with Robert Mager; Gagné and Briggs developed a distinct five-component format (situation, learned capability, object, action, tools/constraints).

## Findings

### SRC-0125 — m149 declared `LY.md` source manuscript and exact 1985 fourth-edition Chinese translation are not traceable

**Evidence**
- All seven m149 Skills declare `罗伯特·米尔斯·加涅《学习的条件》LY.md`.
- The complete recursive education repository main tree contains the seven m149 Skill files but no matching `LY.md`, book folder, or source text.
- The 1985 fourth-edition full title is *The Conditions of Learning and Theory of Instruction*, but the Skills record only the shortened Chinese title and do not consistently specify edition, translator, publisher, year, or page mapping.
- Most `source_chapter` anchors point to internal analysis models/tables (e.g. “表5”, “表10”, “表13”), not original chapter/page locators.

**Risk**: medium-high. The source is identifiable, but the exact edition and page-level provenance cannot be reproduced.

**Required correction**
- Restore/version the exact `LY.md` and identify the precise Chinese edition/translation.
- Record the full 1985 fourth-edition title and map internal analysis anchors to original chapters/pages.
- Label R items P/S/O/T and keep distiller models separate from source text.

### METH-0125 — the learning-hierarchy arrows are defined as “inclusion” rather than prerequisite dependence

**Evidence**
- m149-learning-hierarchy says “上位技能由下位技能组合而成” and defines the arrows as “逻辑包含关系”.
- Gagné's learning hierarchy is a prerequisite analysis: a higher intellectual skill requires prior learning of certain subordinate skills. It is not a set-theoretic inclusion relation in which the upper skill literally contains the lower skill.
- The Skill correctly distinguishes the hierarchy from developmental age stages, but the arrow semantics remain inaccurate.

**Risk**: high for task analysis. If arrows mean inclusion rather than prerequisite dependence, the resulting map may be misread as a taxonomy or part-whole diagram.

**Required correction**
- Change arrow semantics to “prerequisite/support relation” (A is required for B under this task analysis).
- Distinguish prerequisite dependence from logical inclusion, temporal order, and developmental stage.
- Allow alternative prerequisite paths where different learners/tasks can reach the same target through different subskills.

### METH-0126 — the condition–behavior–standard objective format is attributed to Gagné without distinguishing Mager's format from Gagné–Briggs' format

**Evidence**
- m149-task-analysis presents “条件＋行为＋标准” as the core objective-writing formula and attributes it to Gagné's method.
- The three-part condition–performance–criterion format is classically associated with Robert Mager's performance objectives.
- Gagné and Briggs' own format is more differentiated: situation, learned capability, object, action, and tools/constraints.
- The Skill does not identify Mager or Gagné–Briggs as separate sources, and its examples follow the three-part Mager-style structure.

**Risk**: high for method attribution. A useful objective-writing format is assigned to the wrong source and hides a meaningful distinction between two instructional-design traditions.

**Required correction**
- Add Mager's *Preparing Instructional Objectives* as a separate source for condition–performance–criterion.
- Add Gagné & Briggs for their five-component objective format.
- If the three-part format is retained as a simplified synthesis, label it as such rather than “Gagné's exact method”.

### METH-0127 — the nine-events source note understates that the 1985 fourth edition itself includes the nine events

**Evidence**
- m149-nine-events-checklist says the nine events mainly come from the *Principles of Instructional Design* system and are not in the original *Conditions of Learning* text.
- The Skill's source_book is the 1985 fourth edition, whose full title includes “and Theory of Instruction”; accessible excerpts from that edition include the instructional events and their relation to internal learning processes.
- The warning is valid for earlier editions, but it is too broad when applied to the cited 1985 fourth edition.
- The Skill also does not distinguish the nine-event treatment in Gagné's 1985 book from later Gagné, Briggs & Wager editions of *Principles of Instructional Design*.

**Risk**: medium-high. Readers may incorrectly conclude that the nine events are not present in the cited 1985 edition.

**Required correction**
- State precisely: the nine events are included in the 1985 fourth edition; earlier editions differ; later *Principles of Instructional Design* editions further elaborate the design framework.
- Add the exact 1985 chapter/page locators and separate later editions as supporting sources.
- Preserve the Skill's valid caution that the nine events are not a ritual checklist and their operations vary by learning outcome.

### METH-0128 — the internal/external condition matrix makes a useful distinction but turns it into an overly static “cannot replace” rule

**Evidence**
- m149-condition-matrix states internal conditions decide whether the learner can learn and external conditions only “connect” internal conditions but cannot replace them.
- Gagné distinguishes internal capabilities/prerequisites from external instructional events, but those internal conditions are themselves learned capabilities that can be built through prior instruction and practice.
- The Skill's own step 2 says that when an internal prerequisite is missing, the teacher should supplement the lower-level skill first. This means external instruction can help create the internal condition needed for the next target.
- The matrix also groups motivation and prior capability together as internal conditions, but these have different diagnostic status and should not be treated as equally stable prerequisites.

**Risk**: medium. The distinction is useful, but the wording can make internal conditions appear fixed and external instruction powerless to change them.

**Required correction**
- State that external events cannot substitute for a prerequisite capability at the moment of the target performance, but instruction can develop that capability over time.
- Separate prior learned capabilities from motivational/attentional states.
- Keep the diagnosis dynamic: internal conditions can change through instruction, practice, feedback, and environment.

### METH-0129 — the transfer-test procedure's exact variation count and prompt-fading sequence are distiller heuristics, not Gagné's prescribed protocol

**Evidence**
- m149-transfer-test requires 3–5 isomorphic variations, a fixed prompt-fading sequence, and a no-prompt new-context test.
- Gagné's theory treats transfer/generalization as an instructional outcome and emphasizes conditions that support retention and transfer.
- The exact number of variations, the three-step prompt-fading schedule, and the “surface changes while structure remains” test are useful contemporary operationalizations, but are not established as a fixed protocol in the cited book.
- The Skill itself labels the core formulation as “转述·推断”, but its execution rules can be mistaken for author-prescribed quantities.

**Risk**: medium. The heuristic may be useful, but a fixed number and one transfer-test structure do not fit every outcome type.

**Required correction**
- Label 3–5 variations and the prompt-fading schedule as distiller heuristics.
- Select variation count and transfer distance based on the learning outcome, task complexity, and evidence needed.
- Distinguish near transfer/common elements from far transfer and avoid assuming a single isomorphic structure is available for every skill.

### METH-0130 — task analysis overstates that every subcomponent must be independently practiced and measured

**Evidence**
- m149-task-analysis requires every decomposed component to be independently practiced and independently measured.
- Gagné's task analysis identifies prerequisite capabilities and subordinate skills needed for a target performance; it does not imply that every prerequisite can or should be isolated into a separate test or taught as a stand-alone unit.
- Some components are only observable in integrated performance, and excessive decomposition can damage the coordination that constitutes the target skill.
- The Skill acknowledges this boundary for complex abilities, but its completion standard still uses an absolute “each component” rule.

**Risk**: medium-high. The procedure can produce fragmented training and false confidence from isolated component scores.

**Required correction**
- Change the rule to “identify prerequisite components and decide which require separate practice/measurement”.
- Retain integrated performance assessment for components whose function depends on coordination.
- Document the rationale when a component is assessed only within the whole task.

## What is supported

- The 1985 fourth edition identifies five varieties of learned capability and differentiates internal from external conditions.
- The nine events of instruction are included in the 1985 fourth edition; the specific operations vary by learning outcome.
- Intellectual-skill hierarchies are used to identify prerequisite relations and sequence instruction.
- Gagné's task analysis and performance objectives support specifying observable learning outcomes.
- Transfer and retention are explicit design concerns, but exact variation counts and prompt-fading schedules are not fixed source rules.
- The m149 five-step design workflow is explicitly labelled as a distiller reconstruction and can be retained as such.

## Sources checked

1. WorldCat, *The Conditions of Learning and Theory of Instruction*, 4th ed. (1985): https://search.worldcat.org/title/The-conditions-of-learning-and-theory-of-instruction/oclc/11329574
2. Gagné (1985), *The Conditions of Learning and Theory of Instruction*, Chapter 3 excerpt: https://app.nova.edu/toolbox/instructionalproducts/edd8124/articles/1985-Gagne-CH3.pdf
3. Gagné (1985), book excerpt showing instructional events and differentiated outcome categories: https://www.scribd.com/document/747285568/The-conditions-of-learning-and-theory-of-instruction-Gagne-Robert-M-Robert-Mills-1916-2002-Gagne-Robert-1985-New-York-Holt-9780
4. Gagné's Conditions of Learning summary and reference to the 1985 fourth edition: https://www.instructionaldesign.org/theories/conditions-learning/
5. Mager's condition–performance–criterion format and Gagné–Briggs five-component format comparison: https://mason.gmu.edu/~ndabbagh/cehdclass/Resources/IDKB/objective_formats.htm
6. Gagné & Briggs performance-objective format: https://www.scribd.com/document/933421778/Instructional-Design-Principles-and-Applications-Leslie-J-Briggs-Editor-Contributing-Authors-Amy-S-Englewood-Cliffs-N-J-United-States

## Disposition

- Reviewed: 7/7 m149 Skills.
- Confirmed findings: 7 (1 source-traceability issue and 6 method/source-boundary issues).
- Original education repository: unchanged.
- Next action: restore the exact `LY.md` and Chinese translation; correct learning-hierarchy arrow semantics; separate Mager and Gagné–Briggs objective formats; specify that the nine events are included in the 1985 fourth edition; and soften static prerequisite, transfer-count, and component-measurement rules.
