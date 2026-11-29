---
id: B-0024
date: 2025-07-15
title: Deviant Logics
tags: [philosophy, logic]
summary: "A survey, following Gensler's Introduction to Logic, of logics that drop one standard assumption of classical logic: many-valued logic (more than true and false), paraconsistent logic (some contradictions true), intuitionist logic (no excluded middle) and relevance logic (a stricter if-then). For each it sets out what is rejected, why, and the standard replies. It ends with Gensler's verdict and my own, which bears on how the apologetics notes should speak of 'the laws of logic'."
author: Harry J. Gensler
source: "Introduction to Logic, 2nd ed. (Routledge, 2010), ch. 17"
---

A logic is called **deviant** when it rejects something classical logic takes for granted. Since Aristotle the assumptions have been that every statement is true or false, that none is both, and that these are the only two values. Each logic below gives up one of these assumptions, or else the standard if-then. The subject matters for the apologetics notes, because [[TAG]] leans on "the laws of logic", and someone will always ask "which logic?"

## 1. Overview

The four families can be compared at a glance:

| Logic          | Rejects | Slogan                       | Main name                        |
| -------------- | --- | ---------------------------- | -------------------------------- |
| Many-valued    | bivalence | more than two truth values   | Łukasiewicz; fuzzy logic (Zadeh) |
| Paraconsistent | explosion (and, for dialetheists, non-contradiction) | some contradictions are true | Graham Priest                    |
| Intuitionist   | excluded middle, double negation | truth = provability          | Brouwer, Heyting                 |
| Relevance      | material implication | "if" needs a real connection | Anderson and Belnap              |

## 2. Many-Valued Logic

Classical logic allows only the values 1 and 0, a principle called **bivalence**. Gensler notes that this is compatible with truth-value *gaps* for meaningless or vague sentences; logic simply does not concern itself with those. A three-valued logic adds ½, "half-true", which might stand for the unknowable, the vague, the unproved, the meaningless, or statements about a future not yet settled. Negation then works like this:

| P   | ¬P  |
| --- | --- |
| 0   | 1   |
| ½   | ½   |
| 1   | 0   |

AND takes the lower value and OR the higher, and an if-then is true if the consequent is at least as true as the antecedent. The result is that P ∨ ¬P and ¬(P ∧ ¬P) are sometimes only **half-true**, namely when P = ½, so excluded middle and non-contradiction stop being laws. **Fuzzy logic** goes further, with infinitely many values from 0.00 to 1.00. Then even modus ponens can fail, since A at .9 and A→B at .9 can leave B below .9. Fuzzy logic is used in engineering, as in Gensler's example of a clothes-dryer whose heat is turned down *to the degree* that the shirts are dry.

The main reply is that the same result can be had in ordinary logic by putting the degree into the *predicate* ("dry to degree n") instead of into truth, so it is not clear that anything about truth has been shown. Critics also find many-valued logics weird, arbitrary and of little use for real arguments.

## 3. Paraconsistent Logic and Dialetheism

Aristotle's **law of non-contradiction** (LNC) states that the same property cannot both belong and not belong to the same thing at the same time in the same respect. In *Metaphysics* Gamma he held it to be certain but unprovable, and argued that anyone who denies it uses it in the act of denying. It has nonetheless had its opponents. Heraclitus, according to Aristotle, denied it. Hegel and Marx held that contradictions in reality drive history, though the standard criticism is that this mixes up *conflicting forces* (hot and cold, capital and labour) with *logical* contradictions. Most important today is **Graham Priest**, whose dialetheism holds that *some* statements, though not all, are both true and false.

The candidate true contradictions, with the stock answers to them, are these:

| Claim | Stock answer                         |
| --- | ------------------------------------ |
| "We do and do not step into the same river" | different senses of "same river"     |
| "God is spirit and is not spirit" (Pseudo-Dionysius) | apophatic: not spirit *in our sense* |
| "The moving ball is here and not here" |                                      |
| "Sara is a child and not a child" | child in age, not in sophistication  |
| "This sentence is false" (liar) | the hard one                         |

Most logicians reply that these are not real cases of "A and not-A", because the two A's mean different things. Standard logic assumes that P means the same throughout. "I went to Paris and I didn't go to Paris", said by someone who landed at the airport and saw nothing, is really P ∧ ¬Q. The example from Dionysius is interesting to find in a logic textbook. Apophatic theology is not asserting a contradiction; it is denying that our concepts apply to God the way they apply to creatures (see [[Essence-Energies Distinction]]).

The deeper issue is **explosion**. In classical logic A and ¬A together prove any B at all (A; so A ∨ B; ¬A; so B), so accepting one contradiction means accepting everything. Gensler calls this "contradictitis". The paraconsistent move is to reject explosion by rejecting **disjunctive syllogism** (A ∨ B, ¬A ∴ B). If A is both true and false, the premises can be true while B is false, and this lets a contradiction be quarantined.

Three objections are standard. First, it is unclear what is left of "not": if ¬A need not have the opposite value from A, it is no longer negation. Second, the move lets sloppy thinkers off the hook ("Yes I contradicted myself, I'm using the new logic"). Third, giving up disjunctive syllogism is a huge cost, since "A or B did it. Not A. So B" is how every detective works.

There is a more modest use for paraconsistent logic. One need not believe in true contradictions to want a logic that copes with **inconsistent data**, such as a messy database or conflicting witness statements, without concluding everything. The reply here is that inconsistent data contains an error, so the right course is to find the most probable consistent subset and use ordinary logic on that. Among those who keep the law of non-contradiction there are two attitudes. Some take it to be a very good **convention** about how we talk. Others take it to be a **metaphysical truth** about reality, and regard dialetheism as "clever but incoherent metaphysics".

## 4. Intuitionist Logic

Intuitionist logic rejects **excluded middle** (A ∨ ¬A) and **double negation** (¬¬A → A), at least for infinite domains. Its background is a view of mathematics on which numbers are constructions of the mind and a mathematical statement is true only if we can **prove** it. Goldbach's conjecture, that every even number is the sum of two primes, has been neither proved nor disproved. The realist holds that it is true or false anyway; the intuitionist holds that if neither it nor its negation is provable, neither is true. For finite cases excluded middle is fine, since one could check them all.

The same move can be made outside mathematics. If "true" means "verified by my experience", then many things are neither true nor false, and "There is a God" and "There is no God" both come out *false*. The realist reply is that this confuses **true** with **verified**. There can be unverified truths, and the position is bad metaphysics, not a discovery about logic. The pattern is worth noting: the deviant logic follows from a prior theory of truth (truth as provability or verification), so the argument is really about truth (see [[Philosophy of Logic: What Grounds the Laws of Logic]] sec. 5).

## 5. Relevance Logic

The classical "if P then Q", or **material implication**, just means not (P and not-Q), so it is true whenever P is false or Q is true. This produces the **paradoxes of material implication**. From ¬A one may infer "if A then B": pigs don't fly, therefore if pigs fly, I'm rich. And from B one may infer "if A then B": pigs don't fly, therefore if I'm rich, pigs don't fly. Relevance logicians hold that an if-then is true only if antecedent and consequent are **relevant** to each other; at the minimum they should share a letter. On this view "(P ∧ ¬P) → Q" should not be a theorem, which makes relevance logicians natural allies of paraconsistent logic.

There are three replies. Grice argued that the paradoxes are odd to *say*, not false. A rule of conversation tells us not to make a weaker claim when we could make a stronger one, so if I know ¬P, saying "if P then Q" is misleading, but it is still true, just as "at least three of you will get presents" is when you know all five will. Second, the "paradox" can be derived by steps that each look fine (A ∴ A or B ∴ if not-A then B), and relevance logic has to reject one of those steps, which is at least as odd. Third, there are many relevance logics and they do not agree with one another.

Some have gone further and attacked modus ponens itself. One example concerns measles: "If you have red spots you have measles. You have red spots. ∴ measles." But there could be another cause. Another is McGee's case from the 1980 election: "If a Republican wins, then if it's not Reagan it'll be Anderson. A Republican will win. ∴ If it's not Reagan it'll be Anderson." The premises are believable but the conclusion is not, since it would be Carter. The reply is that both cases confuse a real if-then with a **conditional probability** ("probably measles, given spots"). Taken as a strict if-then, the measles premise is simply false if there are other causes. Gensler's closing point is that "if" comes in a whole family (material, strict entailment □(A→B), counterfactual, conditional probability, conversational suggestion), and that a great deal of the trouble comes from not saying which one is meant.

## 6. Gensler's Verdict, and Mine

Gensler holds that deviant logics are worth studying because they make us think harder, but that "most assumptions about logic that have been held since the time of Aristotle" are solid. He compares the situation to "I see a chair": philosophers can raise problems for anything, and not every alternative is equally reasonable. He makes one exception, free logic in quantified modal logic.

My own view, for now, has three parts. None of these logics is "anything goes". Each keeps most of classical logic and argues, *using* shared inferences, for dropping one piece; Priest argues for dialetheism with ordinary valid arguments. So they are not counterexamples to the claim that you need logic to argue. They do show, however, that "the laws of logic" needs to be stated carefully. A TAG-style argument should claim that *some* objective, non-arbitrary norms of inference are required, and then ask what grounds them, instead of assuming that the three classical laws are beyond question. Finally, nearly every deviant logic is driven by a theory of truth or meaning, so the real disagreement lies one level down. I still have to read Priest's *An Introduction to Non-Classical Logic*, which Gensler recommends as the best case for the other side.

### Conclusion

Each deviant logic gives up one classical assumption: bivalence for many-valued and fuzzy logic, explosion and sometimes non-contradiction for paraconsistent logic, excluded middle and double negation for intuitionism, and material implication for relevance logic. Each has standard replies, usually that the apparent counterexample trades on a shift of meaning, on a confusion of truth with verification, or on a confusion of the conditional with conditional probability. Gensler concludes that the classical assumptions are solid, and I agree that the deviant logics leave the need for logic untouched, but they show that an argument appealing to "the laws of logic" must say carefully which laws it means and what grounds them.

## Related

- [[Stoic Logic: Chrysippus, the Five Indemonstrables and the Debate Over 'If']]
- [[Philosophy of Logic: What Grounds the Laws of Logic]]
- [[Propositional Logic Cheat Sheet]]
- [[Modal Logic: Necessity and Possibility]]
- [[The Classic Laws of Logic]]
- [[TAG]]
- [[TAG: Logic and Its Justification in Other World Views - A Refutation]]
- [[Would Aliens Have to Operate on Logic]]
- [[Relativism]]
- [[Nietzsche and the Greeks]]
