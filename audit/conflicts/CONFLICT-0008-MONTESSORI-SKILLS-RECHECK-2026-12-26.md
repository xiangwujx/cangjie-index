# Montessori Skills Recheck — 2026-12-26

## Scope

Reviewed all seven Skills in education cluster m125 (Maria Montessori, 《蒙台梭利教学法》): control-of-error, environment-mismatch-diagnosis, observation-first-loop, prepared-environment, sensitive-period-timing, sensory-foundation-first, teacher-withdrawal. Checked the complete recursive main-branch tree of the education repository (1,794 paths; truncated=false). No path matches the declared source filename 《蒙台梭利教学法》@.md, the Chinese book title, or Maria Montessori's name.

## Findings

### SRC-0033 — m125 attributes “the environment as the third teacher” to Montessori (high)

m125-prepared-environment labels as 【原文】: “环境不是容器而是‘第三位教师’（与儿童、成人并列）”. This phrase is strongly associated with the Reggio Emilia approach and Loris Malaguzzi, not a verbatim Montessori formulation. Research and professional sources explicitly identify “third teacher” as Reggio Emilia's description of the environment; the environment is positioned as the third teacher alongside children and adults/parents. Montessori's prepared environment is a related but distinct concept. Similarity of emphasis does not justify transferring the phrase or quote attribution.

Remediation: remove 【原文】 and attribution to Montessori; label it as a comparative borrowing from Reggio Emilia, with a source citation, or replace with Montessori's own “prepared environment” vocabulary. Clearly distinguish Montessori's prepared environment from Reggio Emilia's “third teacher”.

### SRC-0034 — all seven m125 Skills label analyst paraphrases as original quotations (high)

Each m125 Skill's R section presents a synthesized formulation as 【原文】, including:
- “将反馈机制物理化内置于教具……评价权从外部权威让渡给客观事物本身”;
- “偏离行为源于环境压抑而非儿童本性”;
- an eight-step “观察优先” loop;
- “环境不是容器而是第三位教师”;
- a sensitive-period “窗口内顺流、窗口外逆水” maxim;
- “抽象符号的学习必须以具体感知为地基”;
- “教师从知识传递者重构为环境准备者＋行为观察者＋时机判断者”.

Their locators point to analysis-source headings, case reconstructions, and the missing 《蒙台梭利教学法》@.md, not exact primary wording/page references. These are interpretations or operational summaries, not verified verbatim quotations.

Remediation: relabel all analyst formulations as 【转述·推断】 or 【分析者操作化】; retain 【原文】 only when exact wording and edition/page can be verified. Restore the analysis source and map claims to the actual primary text.

### METH-0017 — m125's environment-first diagnosis overstates environmental causation (medium)

m125-environment-mismatch-diagnosis says “偏离行为源于环境压抑而非儿童本性” and describes confusion, aggression, dependency, and procrastination as potential environmental-mismatch symptoms. It then uses a change of environment followed by improved attention/order as a practical confirmation rule. The Skill does include a later caveat against explaining everything through the environment and says observation evidence is required; however, the opening formulation is categorical and the example does not establish that the environment is the cause of each listed behavior.

Remediation: turn “environment first” into a hypothesis-generating check, not a default causal verdict. Require competing hypotheses (developmental variation, task difficulty, relational conflict, health/sensory factors, safety, institutional conditions), repeated observations, and a testable environmental change. Do not use normalization as a diagnostic label for an individual child.

## Controls and strengths observed

- m125-sensitive-period-timing explicitly warns against treating sensitive periods as hard critical periods and avoids promising exact month-age cutoffs.
- m125-environment-mismatch-diagnosis includes a caveat against “everything is the environment” and excludes clinical/medical diagnosis.
- m125-teacher-withdrawal lists conditions where adult withdrawal is inappropriate, including safety-critical tasks and learners without the necessary initial capability.
- m125-sensory-foundation-first notes that its concrete-to-abstract principle is a sequencing heuristic and does not apply when the learner already has the relevant perceptual foundation.

## Disposition

Added SRC-0033, SRC-0034, and METH-0017 to the central register. No original education-library Skills were modified.
