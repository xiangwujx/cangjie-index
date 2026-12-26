# Gardner / Kellogg Art-Development Skills Recheck — 2026-12-26

## Scope
Reviewed m168 (Chen Heqin), m173 (Howard Gardner), and m174 (Howard Gardner), seven Skills in each cluster, with emphasis on developmental sequences, age claims, evidence provenance, and author attribution. This is a targeted review, not a full-library audit.

## Findings

### SRC-0028 — Named analysis sources for m168/m173/m174 are not delivered in the education repository tree (medium)

The m168 cards cite 《儿童心理之研究》; m173 cites 《艺术与人的发展》; m174 cites 《艺术般的涂鸦》. The education repository main branch's complete recursive tree (1,794 paths, truncated=false) contains no paths matching these book titles or their authors. Cards also use internal parsing structures as chapter anchors, including “第三节F1发展程序框架”, “第五节五步可复用流程”, “三领域章【转述·推断：归属】”, “档案章【转述·推断：归属】”, and “第5节涂鸦观察法”. These are analysis-source locations, not independently verifiable primary-book chapter/page references.

Remediation: restore/archive the analysis files with explicit provenance; split primary-source chapter/page references from analysis-source section references; verify each empirical and historical claim against the specified edition.

### METH-0013 — m174 four-stage drawing sequence requires explicit Kellogg/Gardner attribution split (high)

The m174 cluster is indexed to Howard Gardner's 《艺术般的涂鸦》 and presents the four stages as a Gardner framework: placement, shape, design, pictorial. The four-stage sequence is explicitly documented in Rhoda Kellogg's chapter “Understanding Children's Art”; the ERIC-hosted 1983 volume contents identify Rhoda Kellogg as the author of that chapter (printed pp. 67 onward), and the chapter itself names the four stages. See https://files.eric.ed.gov/fulltext/ED227515.pdf (contents lines 101–114; chapter begins at line 110). Additional scholarship describes the four-stage taxonomy as Kellogg's, not Gardner's: https://www.sciencedirect.com/science/article/abs/pii/S0885201416301198.

This does not prove Gardner never discusses or adapts Kellogg's sequence. The audit issue is that the current cards do not clearly distinguish: (a) Kellogg's original empirical taxonomy and archive; (b) Gardner's interpretation, critique, or adaptation in Artful Scribbles; and (c) the distiller's five-step observation workflow. The card cangjie-m174-four-stage-observation calls the sequence a Gardner source-book framework while its case labels the data foundation as Kellogg's archive. The m174 archive card likewise attributes the “million drawings” archive to Gardner's book without clearly preserving Kellogg's authorship and original research provenance.

Remediation:
1. Attribute the placement/shape/design/pictorial taxonomy and the million-drawing archive to Rhoda Kellogg wherever that is the original source.
2. Cite Gardner separately for his own discussion, critique, or synthesis, with exact chapter/page.
3. Mark the five-step scribble-observation loop as analyst-built, not Gardner's original procedure.
4. Do not present the four stages as a universal diagnostic scale; retain the cards' own cautions about individual variation, oscillation, and cultural limits.

## Safeguards observed
- m168 developmental-sequence mapping explicitly warns that Chen Heqin's n=1 case cannot establish population norms or age deadlines.
- m173 stage-mapping audit explicitly rejects mechanical mapping of Piagetian stages onto artistic expression and labels its examples as analysis-draft reconstructions.
- m174 oscillation-permission explicitly says the sequence is a descriptive chronology, not a rigid ladder, and warns against treating genuine regression as harmless oscillation.

## Disposition
Added SRC-0028 and METH-0013 to the central register. No original education-library Skills were modified.
