---
id: B-0029
date: 2025-10-08
title: Propositional Logic Cheat Sheet
tags: [philosophy, logic]
summary: "A one-page reference to propositional logic, following Gensler's Introduction to Logic. It sets out the connectives and their truth tables, the two ways of testing validity, the valid forms worth memorising (modus ponens, modus tollens, disjunctive syllogism and others) and the two invalid forms that resemble them. It ends with the standard equivalences, the laws of logic in symbols, the principle of explosion and the limits of the system."
author: Harry J. Gensler
source: "Introduction to Logic, 2nd ed. (Routledge, 2010), chs. 6–7"
---

Propositional logic deals with arguments whose validity depends on the words "not", "and", "or", "if-then" and "if and only if". Capital letters stand for whole statements, and the logic never looks inside them. This note is meant as a single page to look things up on, so it keeps the tables and forms a reader needs for reference and explains each briefly.

## 1. Symbols

The five connectives are written as follows, with Gensler's own notation in the last column:

| Symbol | Read               | Name          | Gensler writes |
| ------ | ------------------ | ------------- | -------------- |
| ¬P     | not P              | negation      | ∼P             |
| P ∧ Q  | P and Q            | conjunction   | (P · Q)        |
| P ∨ Q  | P or Q (or both)   | disjunction   | (P ∨ Q)        |
| P → Q  | if P then Q        | conditional   | (P ⊃ Q)        |
| P ↔ Q  | P if and only if Q | biconditional | (P ≡ Q)        |

In P → Q, P is the **antecedent** and Q the **consequent**. "Or" is inclusive unless you say otherwise. Translation from English has three common traps. "P only if Q" is P → Q, not the other way round. "P unless Q" is P ∨ Q. And "Not both P and Q" is ¬(P ∧ Q), which is *not* the same as "both not", (¬P ∧ ¬Q).

## 2. Truth Tables

Each connective is defined by its truth table, with 1 for true and 0 for false:

| P   | Q   | P ∧ Q | P ∨ Q | P → Q | P ↔ Q |
| --- | --- | ----- | ----- | ----- | ----- |
| 0   | 0   | 0     | 0     | 1     | 1     |
| 0   | 1   | 0     | 1     | 1     | 0     |
| 1   | 0   | 0     | 1     | 0     | 0     |
| 1   | 1   | 1     | 1     | 1     | 1     |

A conjunction is true only when both parts are, and a disjunction is false only when both parts are. A conditional is false **only** when its antecedent is true and its consequent false, so P → Q is the same as ¬(P ∧ ¬Q). This "material" if-then is odd, because it is automatically true whenever P is false: "If pigs fly then I'm rich" comes out true. Relevance logicians object strongly to this (see [[Deviant Logics]]).

## 3. Testing Validity

The truth-table test writes out every row. An argument is valid if no row has all premises 1 and the conclusion 0. Here is modus tollens checked in this way:

| P   | Q   | P → Q | ¬Q  | ∴ ¬P |
| --- | --- | ----- | --- | ---- |
| 0   | 0   | 1     | 1   | 1    |
| 0   | 1   | 1     | 0   | 1    |
| 1   | 0   | 0     | 1   | 0    |
| 1   | 1   | 1     | 0   | 0    |

Only row 1 has both premises true, and there the conclusion is true, so the form is valid.

A quicker method is the truth-assignment test. You try to *make* the premises 1 and the conclusion 0. If you are forced into a contradiction, the argument is valid; if you manage it, you have found a counterexample. Two further terms belong here. A **tautology** is true in every row, for example P ∨ ¬P, and a **contradiction** is false in every row, for example P ∧ ¬P.

## 4. The Valid Forms to Know

These are the forms worth memorising:

| Name                           | Form                                  | Example |
| ------------------------------ | ------------------------------------- | --- |
| **Modus ponens** (MP)          | P → Q, P ∴ Q                          | If it rains the match is off. It's raining. So it's off. |
| **Modus tollens** (MT)         | P → Q, ¬Q ∴ ¬P                        | ...The match isn't off. So it isn't raining. |
| **Disjunctive syllogism** (DS) | P ∨ Q, ¬P ∴ Q                         | Either the butler or the maid. Not the butler. So the maid. |
| **Conjunctive syllogism**      | ¬(P ∧ Q), P ∴ ¬Q                      | Can't be both in Rome and in Paris. In Rome. So not in Paris. |
| **Hypothetical syllogism**     | P → Q, Q → R ∴ P → R                  | chain of if-thens |
| **Simplification**             | P ∧ Q ∴ P                             | |
| **Reductio**                   | assume P, derive a contradiction ∴ ¬P | |

Gensler sorts his rules into two piles, which helps in using them. The S-rules simplify one premise into two smaller pieces:

- P ∧ Q ∴ P, Q
- ¬(P ∨ Q) ∴ ¬P, ¬Q
- ¬(P → Q) ∴ P, ¬Q

The I-rules infer a conclusion from two premises; they are conjunctive syllogism, disjunctive syllogism, MP and MT. His proof method is reductio every time: assume the opposite of the conclusion, then apply S- and I-rules until you reach a contradiction.

## 5. The Two Invalid Look-Alikes

Two invalid forms look like modus ponens and modus tollens and are easily mistaken for them:

| Name                         | Form           | Why it fails |
| ---------------------------- | -------------- | --- |
| **Affirming the consequent** | P → Q, Q ∴ P   | Q could be true for another reason. "If it rained the street's wet. The street's wet. So it rained." (Street cleaner.) |
| **Denying the antecedent**   | P → Q, ¬P ∴ ¬Q | same problem. "It didn't rain, so the street isn't wet." |

An easy way to remember the difference is that with an if-then you may affirm the front (MP) or deny the back (MT); the other two moves are the fallacies. Affirming the consequent is, however, roughly how scientific confirmation works ("if the theory is true we'd see X; we see X"). That is acceptable as *induction*, but it is not deductive proof, a point that connects to [[The Underdetermination of Data Thesis in the Context of Evolution]].

## 6. Equivalences Worth Knowing

A handful of equivalences come up constantly:

- **Double negation**: ¬¬P = P
- **De Morgan**: ¬(P ∧ Q) = ¬P ∨ ¬Q, and ¬(P ∨ Q) = ¬P ∧ ¬Q
- **Contraposition**: P → Q = ¬Q → ¬P
- **Conditional as "or"**: P → Q = ¬P ∨ Q

One pair is *not* equivalent: P → Q and its converse Q → P. Confusing the two lies behind a great many bad arguments.

## 7. The Laws in Symbols

The three classical laws of thought can be written as formulas: identity as P → P, non-contradiction as ¬(P ∧ ¬P), and excluded middle as P ∨ ¬P. All three are tautologies on the standard tables (see [[The Classic Laws of Logic]]). Whether the standard tables are the right ones is the subject of [[Deviant Logics]].

## 8. Explosion

In classical logic anything follows from a contradiction:

1. P (premise)
2. ¬P (premise)
3. P ∨ Q (from 1)
4. Q (from 2 and 3, disjunctive syllogism)

Q can be anything at all. That is why a single contradiction is fatal to a system in classical logic, and why the saying that "a worldview with a contradiction in it proves everything and so nothing" is more than rhetoric.

## 9. Limits

Propositional logic has two main limits. It cannot see inside statements, so "All men are mortal, Socrates is a man ∴ Socrates is mortal" appears only as P, Q ∴ R, which looks invalid; handling it needs quantifiers (∀, ∃). Nor can it handle "must" and "might", which is the business of [[Modal Logic: Necessity and Possibility]].

### Conclusion

Propositional logic defines five connectives by truth tables and tests arguments either by checking every row or by trying to build a counterexample. A few valid forms, chiefly modus ponens, modus tollens and disjunctive syllogism, do most of the work, and the two fallacies to watch for are affirming the consequent and denying the antecedent. The material conditional and the principle of explosion are the features most often questioned, and the system's blindness to the inside of statements and to necessity is what quantified and modal logic set out to remedy.

## Related

- [[Stoic Logic: Chrysippus, the Five Indemonstrables and the Debate Over 'If']]
- [[Valid vs Sound Arguments]]
- [[Modal Logic: Necessity and Possibility]]
- [[Deviant Logics]]
- [[The Classic Laws of Logic]]
- [[The Fallacy of Circular Reasoning]]
