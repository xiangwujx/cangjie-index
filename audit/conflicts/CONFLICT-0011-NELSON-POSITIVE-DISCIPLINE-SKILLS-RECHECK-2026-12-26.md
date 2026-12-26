# Jane Nelsen / Positive Discipline Skills Recheck — 2026-12-26

## Scope

Reviewed all seven Skills in education cluster m129 (Jane Nelsen, 《正面管教》). The complete recursive main-branch tree of the education repository has 1,794 paths (truncated=false); no path matches 《正面管教》, Jane Nelsen, or the declared source file 《正面管教》.md.

## Findings

### SRC-0037 — m129 analyst summaries are repeatedly labelled as original quotations without page-level evidence (high)

The m129 cluster includes multiple formulations labelled 【原文】 that are analyst summaries or operational rules rather than demonstrably verbatim passages:
- mistaken-goal-decoder: “一切不当行为，都是孩子对归属感与价值感的错误追求” followed by the four mistaken goals;
- democratic-meeting-ritual: a five-part meeting agenda and its characterization as institutional provision of belonging/value;
- encouragement-not-praise: the generalized contrast “赞扬评价人…鼓励评价努力与策略”;
- solution-focus-3r1h: “惩罚关注过去，方案面向未来”;
- repair-over-blame: the combined summary “错误不是罪，而是学习的大好时机；修复…优于追究”.

These may summarize Nelsen's arguments, but the source locators point to internal analysis sections and no exact edition/page is supplied. The named .md source file is absent from the complete main-branch tree.

Remediation: retain 【原文】 only for wording verified against the specified edition/page. Relabel summaries and operationalized slogans as 【转述·推断】 or 【分析者操作化】.

### METH-0019 — m129 treats anecdotal workshop memories as empirical evidence of long-term punishment effects (high)

m129-connect-before-correct describes a lecture comparison in which adults recalled humiliating experiences from forty years earlier, and labels this “经验证据”; it then generalizes that punishment's cost is paid across the life course. It also reports that a child's throwing behavior disappeared after two weeks without punishment. The card does not identify a research design, sample, control, measurement, or follow-up method. A workshop memory exercise and an illustrative case can motivate reflection, but do not establish causal or population-level effects.

Remediation: label these as illustrative anecdotes or practitioner observations; remove “empirical evidence” and broad causal conclusions unless supported by identifiable studies. If retaining the two-week result, specify case source, baseline, outcome measure and follow-up.

### METH-0020 — m129's four mistaken goals risk being read as a universal explanation for all misbehavior (medium)

m129-mistaken-goal-decoder begins with the categorical statement “一切不当行为” is a mistaken pursuit of belonging and significance, and treats adult feelings/first reactions as fingerprints of the child's goal. The Skill later correctly says the model is heuristic, not clinical, that goals may be mixed, and that neurodevelopmental differences or trauma require separate assessment. The opening claim and diagnostic cues are still broader than the safeguards support.

Remediation: state that the four goals are one Adlerian interpretive framework for some recurring interaction patterns, not an exhaustive causal taxonomy. Treat adult feelings and first reactions as prompts for hypotheses, not diagnostic fingerprints; test against the child's account, context, developmental factors and alternative explanations.

## Controls and strengths observed

- connect-before-correct excludes immediate-danger cases and says connection is not appeasement.
- mistaken-goal-decoder explicitly rejects clinical labeling and warns about neurodevelopmental differences and trauma.
- kind-and-firm-matrix preserves safety and adult decision authority.
- repair-over-blame states that repair cannot replace justice for harmed parties.
- solution-focus-3r1h warns against disguising punishment as logical consequences and preserves adult authority in safety-critical matters.

## Disposition

Added SRC-0037, METH-0019 and METH-0020. No original education-library Skills were modified.
