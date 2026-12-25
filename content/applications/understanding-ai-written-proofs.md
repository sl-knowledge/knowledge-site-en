---
title: "Why People Cannot Yet Understand AI-Written Proofs: Limits, Division into Concepts, and Understanding as a Group"
description: "A machine check shows that a proof holds, not why it holds. Starting from human limits, this article discusses how the carrier of understanding shifts from one person to a group, and what the division into concepts contributes."
author: "SL"
version: "0.1"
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

**Feedback.** A deepening of understanding is sparse, slow feedback, and has a weaker hold on behaviour (see Section 2 of [Feedback, Emotion and Habit](../philosophy/feedback-emotion-and-habit.md)).

**Conjecture.** When readers get stuck, the feedback of having understood a little more breaks off, and reading stops. Stopping does not show that they do not want to understand.

## 3. The carrier of understanding shifts from one person to a group

*Cosmic Awakening* discusses the bottlenecks of carriers: “No person can read everything, so disciplines and scientific communities appear.” Each new carrier “does not eliminate the bottleneck; it moves it to the next tightest constraint” (see [Part 3](../philosophy/cosmic-awakening-03-from-stardust-to-thought.md)).

**Inference.** A large proof is an instance of the same mechanism. Machine checking relaxes the constraint of verifying every step, and the tightest constraint moves to understanding. When the proof does not fit in one person, the carrier of understanding has to become a group.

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

Condensation leaves relatively stable units called modules, and a concept is one such module (see Section 2 of [Cosmic Awakening, Part 1](../philosophy/cosmic-awakening-01-information-manifestation-and-condensation.md)). To divide a proof into concepts is to decide where to cut it and how the pieces connect afterwards.

Given the definitions in Section 3, a good division meets two conditions.

1. **Inside a part,** the concepts, the amount and the time required fall within one person's feasible range.
2. **Between parts,** little has to be passed across, and the people on both sides understand it.

**Analogy.** This resembles the modules and interfaces of the [Hierarchical Causal-Control Hypothesis](../framework/foundations/hierarchical-causal-control.md): parts combine when they are stable inside and clear at their interfaces.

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

If readers actually understand a little more after each passage, the feedback described in Section 2 is not interrupted for long.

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

## 7. Appendix: a proposed reading test

The design below has not been carried out. It has two rounds. The first looks at one person, the second at a group.

### Round 1: which way of writing lets which readers understand

**Materials.** One and the same passage: the step at which an upper and a lower bound are compared and the main terms cancel. The versions are of similar length, about two to four pages.

| Code | Version | Source |
| --- | --- | --- |
| A | Original form | `grh/src/New/Reduction/MainInequality.lean` in the reorganised version, with its notes |
| B | Main line using established concepts only | To be written, and checked by a number theorist |
| C | Established concepts plus a few new ones | The relevant passages in Sections 4 and 8 of Banks |
| D | Illustrated account | The relevant passage in Eto |

**Readers.** Analytic number theory, algebraic number theory, p-adic Hodge theory, and mathematicians outside number theory, with three or four people in each group.

**Procedure.**

1. Five minutes before reading, readers state the fields they know and what they are reading for, and answer five short questions on established concepts.
2. Each person reads two versions for twenty minutes each, in alternating order. Where they get stuck, they mark the sentence with one letter: **N** (an unfamiliar name), **K** (missing knowledge of a field) or **I** (cannot see how the step follows). When they stop, they record whether they were stuck or had read enough.
3. For ten minutes after each version, they answer the questions below and say whether they would read the next passage.
4. One week later, without the materials, they state the main line again.

**Scoring.** Following the proof-comprehension assessment model of Mejia-Ramos and colleagues[^5], five items are scored: stating the main line; saying why the main terms cancel; separating the results that come from elsewhere; naming a method that could be used elsewhere; and saying what else changes if one estimate is weakened. Two people score independently without knowing which version was read. A reader's own sense of having understood is not scored.

### Round 2: which division lets a group understand

1. Take a longer stretch of the proof and cut it in two ways: (a) by concept, and (b) by file order into pieces of similar length.
2. Form groups of three or four people with different specialities. Each person reads one part.
3. Each person first answers questions on their own part. The whole group then answers two kinds of question: how adjacent parts connect, and which parts change when a condition changes.
4. Record three numbers: the share of parts understood by someone, the share of interfaces that someone can connect, and the share of changed-condition questions answered correctly.

### Predictions written in advance

| Prediction | Counts as wrong if |
| --- | --- |
| More than half of the marks are N | Fewer than 30% are |
| Readers of B state the main line more completely than readers of A | There is no difference, or the reverse |
| Readers of C name a method they can take away more often than readers of B | There is no difference, or the reverse |
| Groups given the division by concept score higher on all three numbers than groups given file order | There is no difference on any of the three, or the reverse |

With few participants, only the direction is read and no statistical conclusion is drawn. Anyone who has already read an account of the proof is recorded beforehand. The test is best run and scored by people unconnected with Anthropic, for the reason given in the next section.

## 8. Sources and status

- This article is an application of theory: it uses the philosophical theory on this site to interpret a present-day problem.
- The question and the claims come from SL's research. Claude assisted with the counts, the organisation and the wording. Claude is a model made by Anthropic and was also involved in the proof discussed here and in its reorganised version.
- The counts in Section 4 were produced by scripts. The mathematical descriptions of the proof have not been checked by a number theorist.
- The conjectures in Sections 2, 3 and 5 have not been tested with human readers.
- The description of the proof's status follows the notes of the reorganised version as of 25 November 2026.

[^1]: Habgood-Coote, J., & Tanswell, F. S. (2023). [Group Knowledge and Mathematical Collaboration: A Philosophical Examination of the Classification of Finite Simple Groups](https://doi.org/10.1017/epi.2021.26). *Episteme*, 20(2), 281–307.

[^2]: Banks, W. D. (2026). [The Alpöge–Claude Proof of the Riemann Hypothesis](https://arxiv.org/abs/2612.09198). arXiv:2612.09198.

[^3]: Eto (2026). Hexagon 2612.00107.

[^4]: Zhou, Z., Terzopoulos, D., & Wu, Y. N. (2026). [Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis](https://arxiv.org/abs/2612.13303). arXiv:2612.13303.

[^5]: Mejia-Ramos, J. P., Fuller, E., Weber, K., Rhoads, K., & Samkoff, A. (2012). [An assessment model for proof comprehension in undergraduate mathematics](https://doi.org/10.1007/s10649-011-9349-7). *Educational Studies in Mathematics*, 79, 3–18.
