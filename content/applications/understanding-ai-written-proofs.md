---
title: "Why People Cannot Yet Understand AI-Written Proofs: Limits, Division into Concepts, and Understanding as a Group"
description: "A machine check shows that a proof holds, not why it holds. Starting from human limits, this article discusses how a group can understand a proof together, and what the division into concepts contributes."
author: "SL"
version: "0.2"
created: "2026-12-25"
updated: "2026-12-25"
published: "2026-12-25"
publish: true
kind: article
lang: en
source: applications/understanding-ai-written-proofs.md
sourceUpdated: "2026-12-25"
---

> One person has limits, so a large proof has to be understood by a group together. How it is divided into concepts decides whether the group can share the work and still connect the parts.

In this article, “people” means many people taken together, not any single reader.

## 1. Two kinds of knowing

In November 2026, a proof of the Riemann Hypothesis by Levent Alpöge, working with Claude, passed machine checking. A [reorganised version](https://github.com/lsernau/grh-lean) released the same month states that the proof has passed machine checks only and that no mathematician has read it through. Its more readable edition runs to about 300,000 lines.

Two kinds of knowing are involved.

| What is known | What provides it |
| --- | --- |
| That it holds | The machine check, provided that the statement to be proved is written correctly and the checker is reliable |
| Why it holds | Someone who can state the main line and the reason for each step, and can say what else changes when a condition changes |

The machine provides the first. The second does not follow automatically. This article is about the second.

## 2. The limits of one person

**Position.** The activity undertaken is the intersection of the ordered purposes and the feasible range. Purposes determine what the agent wants to do. Constraints determine what they can do (see Section 6 of [Activity](../philosophy/activity-and-purpose.md)). Reading a proof is an activity of this kind.

**Purpose.** Understanding is itself a kind of purpose. It is self-amplifying: each gain in understanding brings new things one wants to understand (see [Human Purposes](../philosophy/human-purposes.md)).

**Constraints.** A part that one person can understand has to meet three conditions at once.

1. The reader can already use the concepts it needs, or is one step away from them.
2. What must be held in mind at one time fits.
3. The reader can afford the time it takes.

Constraints determine the farthest point a reader can reach. Purposes determine how deeply they read within that range. A program of a few hundred lines can be read line by line by someone who knows its field. A proof of 300,000 lines that draws on many areas of mathematics is different.

**Conjecture.** Reading such a proof line by line with understanding lies outside the feasible range of any one person.

**Conjecture.** Readers stop mostly because they are stuck, or because they have reached the edge of what they can master. Stopping does not show that they do not want to understand.

> **To be added.** How purposes and rewards affect reading, and what kinds of human limits there are.

## 3. From one person to a group

A proof that does not fit in one person has to be understood by a group together.

**Definition.** *One person understands a part* when they can state its conclusion and the reasons for it, and know where the main line uses it.

**Definition.** *A group understands a proof* when three conditions hold together.

1. Every part is understood by at least one person.
2. For every two connected parts, someone can explain how the conclusion of the earlier one is used in the later one.
3. Someone can state the whole main line.

Two shortfalls can then be told apart.

- Everyone knows only the main line. The third condition holds and the first fails. The group knows that the proof holds, but still not why.
- Every part is understood by someone, but nobody can connect the parts. The second condition fails.

**Conjecture.** A part that nobody understands is one of two kinds. Either nobody has the knowledge it needs, or some people do but the part bears on none of their purposes, so nobody reads it. The first kind calls for a different division or a new concept. The second calls for a link between the part and questions that some people already have.

In existing research, Habgood-Coote and Tanswell use the classification of finite simple groups to argue that the epistemic status of that theorem can only be accounted for socially[^1]. The present article asks a different question: how should a proof be divided so that a group can carry this understanding?

**Conjecture.** In a large proof written by people, each part was understood by at least one author when it was written. An AI-written proof may contain parts that no person has ever understood.

## 4. Division into concepts

**Conjecture.** The difficulty people have with large AI-written proofs is related to two things: how the concepts are divided, and how they relate to one another.

To divide a proof is to decide where to cut it and how the pieces connect afterwards. Given the definitions in Section 3, a good division meets two conditions.

1. **Inside a part,** the concepts, the amount and the time required fall within one person's feasible range.
2. **Between parts,** little has to be passed across, and the people on both sides understand it.

> **To be added.** What a concept is, how concepts form and are divided, and what kinds of relation hold between them.

### Counts for one proof

The object is the more readable edition of the reorganised version described above. Its `New` part has 306 files and 7,149 theorems. With the mathematics it uses grouped into nine fields, the counts are as follows.

| Observation | Count |
| --- | --- |
| Theorems that directly use at most one field | 84% |
| Files that use more than three fields | 41 (13.4%), of which 23 are in one folder dealing with congruences and denominators |
| Theorems whose statements contain names coined in this proof | 80% |
| Definitions coined in this proof | 1,881, of which 33% are used only in their own file and 6% in at least ten other files |

The counts match names and are approximate. How the fields are grouped also affects them.

**Inference.** As far as fields are concerned, a single step mostly stays within one specialist's knowledge. The difficulty gathers in two places: the few spots that need several fields at once, and the names current only inside this proof, which nobody has learned beforehand.

## 5. One way of writing

**Conjecture.** The following way of writing brings more of the parts within someone's feasible range.

1. **State the main line first, using established concepts only.** Readers with different specialities then share a way in, and know where their own part is used.
2. **Then open further layers by speciality.** Each reader needs to go deep only in the part closest to them.
3. **Introduce only a few new concepts at a time,** and say which established concept each one attaches to.

For a given reader, everything in the proof falls into one of three classes.

| For this reader | Treatment |
| --- | --- |
| Already in use | Give the name only |
| One step away | Open it, explain it, and add a small example |
| Far away | Seal it, stating what it does and who vouches for it |

> **To be added.** How new and established concepts are combined, with examples from the history of mathematics.

In existing research, several texts already set out the main line of this proof. Banks organises the whole in the language of lattices, derives several sections in full and outlines the three main theorems[^2]. Eto introduces the reorganised version to mathematicians outside number theory with illustrations[^3]. Zhou and colleagues treat understanding as compression for a particular reader[^4]. In the parts consulted, no comparison of the effects of different divisions was found.

## 6. What would count against this

| Claim | Condition that would refute it |
| --- | --- |
| The bound on line-by-line reading comes mainly from human limits | People who read short programs line by line can still do so with a program of several hundred thousand lines spanning several fields |
| Much of the difficulty lies in coined names | Fewer than 30% of the places where readers get stuck fall on such names |
| The division into concepts affects a group's understanding | For the same stretch of proof, groups given a division by concept and a division by file order do equally well |
| The definition in Section 3 is sufficient | A group meets all three conditions and still cannot say what else changes when a condition changes |

**Objection 1: the machine has already checked it, so people need not understand it.** This holds for someone who only cites the result. Changing a condition, generalising the result or using the method elsewhere requires knowing why it holds.

**Objection 2: readers merely trust the sealed parts.** This holds. Each sealed part therefore needs to state who vouches for it, and within the group it has to be open to someone else.

## 7. How to test this

The test has three rounds. The first compares several ways of writing the same passage; the second opens a hard part according to the reader's speciality; in the third, each member of a group reads one part and the group then answers together. The first two look at one person, the third at a group. The full design is in the [appendix](#appendix) and has not been carried out.

## 8. Sources and status

- This article is an application of theory: it uses the philosophical theory on this site to interpret a present-day problem. Where a passage is marked “To be added”, the corresponding theory has not yet been published on this site.
- The question and the claims come from SL's research. Claude assisted with the counts, the organisation and the wording. Claude is a model made by Anthropic and was also involved in the proof discussed here and in its reorganised version.
- The counts in Section 4 were produced by scripts. The mathematical descriptions of the proof have not been checked by a number theorist.
- The conjectures in Sections 2 to 5 have not been tested with human readers.
- The description of the proof's status follows the notes of the reorganised version as of 25 November 2026.

<a id="appendix"></a>

## Appendix: reading test protocol

The design below has not been carried out.

### 1. Conjectures to be tested

| Code | Conjecture | Round |
| --- | --- | --- |
| H1 Names | Readers get stuck mostly on names coined within the proof, rather than on missing knowledge of the fields involved | Round 1 |
| H2 Old first, then new | A version using established concepts only lets readers state the main line better; a version that adds a few new concepts lets readers more often name a method they can take away | Round 1 |
| H3 Opening by speciality | Readers understand more of a hard part when it is opened according to their speciality than when it is not | Round 2 |
| H4 Understanding a little more | Whether a reader is willing to read the next passage depends on whether this one actually added to their understanding | Round 1 |
| H5 Division by concept | A proof divided by concept lets a group understand it together better than one divided by file order | Round 3 |

### 2. Materials

**Round 1** uses the main inequality, the step at which an upper and a lower bound are compared and the main terms cancel. The same content appears in four versions:

| Code | Version | Source |
| --- | --- | --- |
| A | Original form | `grh/src/New/Reduction/MainInequality.lean` in the reorganised version, with its notes |
| B | Main line using established concepts only | To be written, and checked by a number theorist |
| C | Established concepts plus a few new ones | The relevant passages in Sections 4 and 8 of Banks |
| D | Illustrated account | The relevant passage in Eto |

Before use, each source is checked to contain this passage, and the excerpts are kept to a similar length, about two to four pages each. Excerpts are used as they stand, with only page numbers added.

**Round 2** uses the part that handles congruences and denominators, which draws on five fields at once. The material has two layers: the first states the main line using established concepts only, and the second opens the hard points field by field. Both layers have to be written and checked by specialists.

**Round 3** uses a longer stretch of the proof, cut in two ways: (a) by concept, and (b) by file order into pieces of similar length.

### 3. Readers

| Group | Field | Takes part in |
| --- | --- | --- |
| 1 | Analytic number theory | Round 1 (H1, H2, H4) |
| 2 | Algebraic number theory (Galois representations, Selmer groups) | Round 2 (H3) |
| 3 | p-adic Hodge theory | Round 2 (H3) |
| 4 | Mathematicians outside number theory | Round 1 (H1, H2) |

The test starts with a pilot of three or four people per group, twelve to sixteen in all. Each group in Round 3 consists of three or four people with different specialities. Graduate students and faculty can both take part; each person's field and seniority are recorded.

### 4. Round 1: which way of writing lets which readers understand

1. **Before reading, five minutes.** Readers state the fields they know and what they are reading for, and answer five short questions on the established concepts used in the main line, such as Gram determinants, the product formula and Hadamard's inequality.
2. **Reading, twenty minutes per version.** Each person reads two versions, for example B and C, or A and D, in alternating order. Where they get stuck, they mark the sentence with one letter: **N** (an unfamiliar name), **K** (missing knowledge of a field) or **I** (cannot see how the step follows). When they stop, they record whether they were stuck or had read enough.
3. **After reading, ten minutes per version.** They answer the questions in part 5, then say whether they would read the next passage and give one sentence of reason.
4. **One week later, ten minutes.** Without the materials, they state the main line again.

The whole takes about seventy-five minutes. Paper or an annotatable PDF is used, and the original marks and answers are kept.

### 5. What counts as understanding

Scoring follows the proof-comprehension assessment model of Mejia-Ramos and colleagues[^5], written for this passage as five items:

| Item | Question | Score |
| --- | --- | --- |
| Main line | State the steps in one's own words, checked against a five-step list prepared in advance | 0–5 |
| Reasons | Why the main terms cancel; why the independent short vectors must number at least half the dimension | 0–2 each |
| Structure | Which parts are results taken from elsewhere (Theorems A, B and C), and which step this passage carries out itself | 0–2 |
| Take-away | Whether there is a method usable on a problem of one's own, and which | 1 if named and correctly described |
| Variation | What changes in the conclusion if one estimate is weaker by a logarithmic factor | 0–2 |

Two people score independently without knowing which version was read, and their rate of agreement is reported. A reader's own sense of having understood is not scored: research has found that a feeling of sudden insight can make unrelated claims seem truer[^6].

### 6. Round 2: opening a hard part by speciality

1. All readers first read the same first layer.
2. Each group is split in half. One half opens the second layer that matches their speciality; the other half opens one that does not.
3. Marks, questions and scoring follow Round 1. The two halves are compared on their second-layer scores.

### 7. Round 3: which division lets a group understand

1. Some groups read division (a), others division (b). Within a group, each person reads one part.
2. Each person first answers questions on their own part.
3. The whole group then answers two kinds of question: how adjacent parts connect, and which parts change when a condition changes.
4. Three numbers are recorded: the share of parts understood by someone, the share of interfaces that someone can connect, and the share of changed-condition questions answered correctly.

### 8. Predictions written in advance

| Conjecture | Prediction | Counts as wrong if |
| --- | --- | --- |
| H1 | More than half of the marks are N, and most of these fall on names coined within the proof | Fewer than 30% are N, or most fall on standard terms |
| H2 | Readers of B score higher on the main line than readers of A or of C | There is no difference, or the reverse |
| H2 | Readers of C name a method they can take away more often than readers of B | There is no difference, or the reverse |
| H3 | The half whose layer matches their speciality scores higher on the second layer | There is no difference, or the reverse |
| H4 | Readers with higher scores after reading are more willing to read the next passage | The two are unrelated, or the reverse |
| H5 | Groups given the division by concept score higher on all three numbers than groups given file order | There is no difference on any of the three, or the reverse |

With few participants, only the direction is read and no statistical conclusion is drawn. If the direction agrees with the predictions, the scale is increased.

### 9. Conditions for carrying it out

- **Running and scoring:** best done by people unconnected with Anthropic, for the reason given in Section 8.
- **Informed consent:** the content, the time required and the anonymisation are explained beforehand, and participants may withdraw at any time.
- **Authors of the materials:** text by Banks, Eto and others is used with attribution and under each source's licence.
- **Prior exposure:** having read any one account affects the reading of another, so it is recorded before reading.

### 10. Limits

- Rounds 1 and 2 each test one passage; the results need not carry over to the whole proof.
- Readers willing to give more than an hour are already interested in the subject, so they are not fully representative.
- The scoring model was designed for undergraduate mathematics; whether it suits research-level proofs has not been tested.

[^1]: Habgood-Coote, J., & Tanswell, F. S. (2023). [Group Knowledge and Mathematical Collaboration: A Philosophical Examination of the Classification of Finite Simple Groups](https://doi.org/10.1017/epi.2021.26). *Episteme*, 20(2), 281–307.

[^2]: Banks, W. D. (2026). [The Alpöge–Claude Proof of the Riemann Hypothesis](https://arxiv.org/abs/2612.09198). arXiv:2612.09198.

[^3]: Eto (2026). Hexagon 2612.00107.

[^4]: Zhou, Z., Terzopoulos, D., & Wu, Y. N. (2026). [Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis](https://arxiv.org/abs/2612.13303). arXiv:2612.13303.

[^5]: Mejia-Ramos, J. P., Fuller, E., Weber, K., Rhoads, K., & Samkoff, A. (2012). [An assessment model for proof comprehension in undergraduate mathematics](https://doi.org/10.1007/s10649-011-9349-7). *Educational Studies in Mathematics*, 79, 3–18.

[^6]: Laukkonen, R. E., Kaveladze, B. T., Tangen, J. M., & Schooler, J. W. (2020). [The dark side of Eureka: Artificially induced Aha moments make facts feel true](https://doi.org/10.1016/j.cognition.2019.104122). *Cognition*, 196, 104122.
