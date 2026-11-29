---
id: B-0002
date: 2025-01-05
title: "Modal Logic: Necessity and Possibility"
tags: [philosophy, logic, metaphysics]
summary: "An introduction to modal logic from Gensler's Introduction to Logic: the box and diamond, possible worlds, and the difference between necessary, contingent and impossible statements. It explains the ambiguity between box-inside and box-outside readings and the arguments that trade on it, the systems T, S4, B and S5, and quantified modal logic. A final part draws on Sider's chapter in Riddles of Existence to ask what necessity and possibility actually are."
author: Harry J. Gensler; Theodore Sider
source: "Gensler, Introduction to Logic, 2nd ed. (Routledge, 2010), chs. 10–11; Conee and Sider, Riddles of Existence (OUP, 2005), ch. 9"
---

Modal logic is the logic of arguments that turn on words such as "necessary", "possible", "must" and "can't". It works by adding two symbols to propositional logic, the box for necessity and the diamond for possibility. This note follows Gensler's treatment in chapters 10 and 11 of his *Introduction to Logic*, and then turns to Sider's chapter in *Riddles of Existence*, which asks what makes modal statements true in the first place.

## 1. Box and Diamond

The two operators are easiest to grasp through the picture of possible worlds:

| Symbol | Read                  | In possible-worlds talk              |
| ------ | --------------------- | ------------------------------------ |
| ◇A     | it's possible that A  | A is true in **some** possible world |
| A      | A                     | A is true in the **actual** world    |
| □A     | it's necessary that A | A is true in **all** possible worlds |

The three claims differ in strength. □A is stronger than A, which is stronger than ◇A, so one can infer □A ∴ A ∴ ◇A, but never backwards. "Possible" here means logically possible, that is, not self-contradictory. Running a mile in two minutes is physically impossible but logically possible. "Necessary" means that it would be self-contradictory to deny it, as with 2+2=4 or "All bachelors are unmarried". A **possible world** is a consistent and complete story of how things might have been, and the actual world is the story that is true.

The two operators can be defined in terms of each other. □A = ¬◇¬A, since to be necessary is to be not possibly false, and ◇A = ¬□¬A, since to be possible is to be not necessarily false.

## 2. Translations

Several common English expressions have standard translations:

| English                     | Symbols      |
| --------------------------- | ------------ |
| A is impossible             | ¬◇A (or □¬A) |
| A is consistent with B      | ◇(A ∧ B)     |
| A entails B                 | □(A → B)     |
| A is inconsistent with B    | ¬◇(A ∧ B)    |
| A is a contingent statement | ◇A ∧ ◇¬A     |
| A is a contingent truth     | A ∧ ◇¬A      |

Statements may be necessary, impossible or contingent, but *truths* can only be necessary or contingent. Entailment, too, is stronger than a plain if-then. "Rain entails precipitation" holds in every world, whereas "If it's Saturday I don't teach" just happens to be so.

## 3. The Ambiguity That Matters

The most useful lesson of the chapter concerns a sentence like "If you're a bachelor, then you must be unmarried", which has two readings:

|               | Box inside | Box outside |
| ------------- | --- | --- |
| Symbols       | B → □U | □(B → U) |
| Says          | given that you're a bachelor, "you're unmarried" is *in itself* necessary. Nobody could ever marry you | the *connection* is necessary: no world where you're a bachelor and married |
| Medieval name | necessity of the **consequent** | necessity of the **consequence** |
| True?         | false (and rude) | trivially true |

The English form "if A then *must* B" nearly always *means* the box-outside reading but *sounds* like the box-inside one. Gensler observes that several "intriguing but fallacious philosophical arguments" depend on this confusion.

The clearest case is the argument from divine foreknowledge to fatalism:

1. Necessarily, if God knows I'll do X, I'll do X. → □(K → X). True.
2. God knows I'll do X. → K
3. ∴ I *necessarily* do X. → □X ??

The conclusion does not follow. From □(K → X) and K you get X, not □X. To get □X you would need the box-inside premise (K → □X), which is the very thing in dispute, or else □K. This is the formal version of the argument in [[Free Will and Divine Foreknowledge]] sec. 3. The old sea-battle argument makes the same slip. "Necessarily (there will be a battle tomorrow or there won't)" is □(P ∨ ¬P), and it does not give you □P ∨ □¬P. Gensler sets "it's necessary that it's heads or tails" against "either necessarily heads or necessarily tails" as a pair of exercises.

## 4. How Proofs Work

In rough outline, modal proofs work by tagging each line with a world: no tag for the actual world, W for some other world, WW for another, and so on. Two rules then do most of the work:

- **Drop a diamond**: from ◇A go to A in a *new* world. Possible means true somewhere, so one names the somewhere.
- **Drop a box**: from □A go to A in *any* world you like, since necessary means true everywhere.

After that the proof is ordinary propositional reductio inside each world. For example, to see why □A ∴ ◇A is valid, assume ¬◇A, i.e. □¬A. Dropping both boxes into the actual world gives A and ¬A, which is a contradiction.

## 5. Four Systems

Logicians mostly agree about modal arguments until one modal operator sits inside another (□□A, ◇□A). Then the verdict depends on how freely the drop-box rule may be used. Gensler's picture is "galactic travel": dropping a diamond from world 1 into world 2 gives you a **ticket** 1 ⇒ 2, and the systems differ on how tickets can be used.

| System | Drop a box into...                  | Extra thing it proves           |
| ------ | ----------------------------------- | ------------------------------- |
| **T**  | a world you hold a direct ticket to | just □A → A                     |
| **S4** | also via a chain of tickets         | □A → □□A                        |
| **B**  | also backwards along a ticket       | A → □◇A                         |
| **S5** | any world from any world            | all of the above, plus ◇A → □◇A |

T is the weakest and S5 the strongest. S4 and B lie in between, and neither contains the other. S5 says that whatever is necessary anywhere is necessary everywhere, and whatever is possible is necessarily possible, and most philosophers use it for logical or metaphysical necessity. The choice matters in practice, because Plantinga's modal ontological argument needs S5. "Possibly, a necessary being exists" (◇□G) gives □G only in S5; in B you get as far as G. The whole dispute therefore turns on the possibility premise and on which system is right.

## 6. Quantified Modal Logic

I only skimmed chapter 11. Mixing □ with "all" and "some" brings in the distinction between ***de dicto* and *de re*** necessity. A *de dicto* claim, such as □(all bachelors are unmarried), says that a statement is necessary. A *de re* claim says that this thing is necessarily F, that it has the property essentially. *De re* necessity amounts to **Aristotelian essentialism**, the view that things have some properties necessarily and others accidentally. Quine thought this was nonsense, while Gensler thinks it defensible. The distinction bears on the talk of essence in the theology notes, since "Socrates is necessarily human" is a *de re* claim.

## 7. Other "Modal" Logics Built the Same Way

The same machinery serves other logics once the box is read differently. In deontic logic □ means obligatory and ◇ permissible, and here □A → A fails, because what ought to be need not be (see [[Is Ought]]). In epistemic or belief logic □ means known or believed, and in temporal logic □ means always and ◇ sometimes.

## 8. What Are Necessity and Possibility?

Sider's chapter in *Riddles of Existence* (ch. 9) raises the question the logic leaves open. The logic tells you how □ and ◇ behave, but not what makes a □-statement true. Hume's point was that you can observe that a stone falls, but never that it *must*.

Sider begins by sorting the senses of "possible":

| Kind            | "Must" means             | Example                                     |
| --------------- | ------------------------ | ------------------------------------------- |
| epistemic       | for all I know           | "It's possible they won; I don't follow it" |
| moral (deontic) | required                 | "You must not murder"                       |
| **natural**     | given the laws of nature | a dropped stone must fall                   |
| **absolute**    | no matter what           | bachelors must be unmarried                 |

Absolute possibility is the widest kind, since breaking the laws of nature is absolutely possible (you can imagine the stone hovering), and absolute necessity is accordingly the narrowest. Sider's "absolute" necessity is roughly what Gensler calls logical necessity; others call it "metaphysical". Philosophy cares about the absolute kind because it is after **essences**, what is true of a thing in every possible case, and that is why thought experiments about cases that never happen are fair.

### Natural necessity: what is a law?

Sider considers three theories of natural law. On the theory of divine legislation, God decrees the laws. Sider's objection is that God also decrees non-laws (say, that the number of trees in North America is odd), so the theory needs to say what *extra* thing He does to make something a law, and it does not. Hume's regularity theory holds that a law is just a pattern with no exceptions. This demystifies laws, but it has four problems. It leaves out the *must*. The law cannot explain the pattern if it *is* the pattern. It makes laws global, about all of space and time, when necessity seems local. And it cannot exclude accidental regularities: "no Thursday dinner party ever has more than N guests" is exceptionless and obviously not a law. Armstrong's universals theory holds that a law is one universal *necessitating* another. This fixes all four problems, but "necessitates" is left unexplained. Sider's joke compares it to a silencer: "the gun is built so the sound doesn't get out."

This is the same choice that Poellner finds in Nietzsche on causation: regularities with no "must", or a "must" nobody can explain (see [[Nietzsche: The Will to Power]] sec. 5). As for the divine theory, the objection assumes that God's willing is all of one kind. The picture in Maximus offers an answer of sorts. A law would follow from the *logoi* of natures (what methane and oxygen are), whereas the number of trees belongs to providence over particulars (see [[The Logoi of Creation in St. Maximus]]).

### Absolute necessity: two theories

David Lewis takes possible worlds literally. Every way things could have been *is* a world, as real as ours, with its own space and time, and there is no travel between them. "Actual" just means "this one". Necessary means true in all worlds and possible means true in some. The gain is that □ and ◇ are fully demystified, with no ghostly possibilities left over. The cost is that you have to believe in real flying pigs. Lewis says this is worth it for the theory, as believing in electrons is, but Sider cannot bring himself to accept it.

Ayer's conventionalism says that the necessary is what is true by definition, so that necessity comes from how we use words. It is cheap and needs no extra worlds, but it faces two problems. The first concerns the essences of individuals. Clinton could have been shorter, or never president, but he could not have been a *flower*, so "Clinton is human" is necessary. Yet a name has no definition for that to follow from. (This is the *de re* necessity of sec. 6.) The second is that philosophy would become dictionary work. If all necessity is definitional, questions about what justice or knowledge essentially is would be settled by looking words up. Conventionalists often accept this, but it is a large deflation. Gensler's objection to conventionalism about logic applies here too, since it makes necessity depend on our decisions (see [[Philosophy of Logic: What Grounds the Laws of Logic]] sec. 3.4).

Two views are missing from Sider's chapter: the middle view that possible worlds are *abstract* (maximal consistent stories in Gensler's version, Plantinga's "states of affairs"), and the old view that what is possible is grounded in what God can do. The Oxford Handbook has two chapters on this, Fine on possibilia and Sider on reductive theories, which I have not read.

## 9. Loose Ends

Two questions remain open. The first is whether possible worlds are real things, as David Lewis holds, or only stories or abstract objects, Gensler's "consistent descriptions", and where they would be grounded. There is an old answer that possibilities are grounded in God's power and ideas, which fits with [[The Logoi of Creation in St. Maximus]]. The second is the difference between logical and metaphysical necessity. "Water is H₂O" is supposed to be necessary but not known a priori (Kripke), a case Gensler's chapter does not cover.

### Conclusion

Modal logic adds the box and diamond to propositional logic and reads them through possible worlds: true in all worlds, or in some. Its most practical lesson is the difference between the necessity of the consequence and the necessity of the consequent, which disarms the foreknowledge argument for fatalism and the sea-battle argument. The systems T, S4, B and S5 differ only when operators are nested, but that difference decides Plantinga's ontological argument. The logic itself does not say what necessity is. Sider's survey of laws of nature and of Lewis's realism and Ayer's conventionalism shows that every theory so far either leaves the "must" unexplained or pays a high price for explaining it.

## Related

- [[The Logic of Palamism: Swinburne and Rojek]]
- [[Stoic Logic: Chrysippus, the Five Indemonstrables and the Debate Over 'If']]
- [[Propositional Logic Cheat Sheet]]
- [[Valid vs Sound Arguments]]
- [[Deviant Logics]]
- [[Free Will and Divine Foreknowledge]]
- [[Is Ought]]
- [[The Classic Laws of Logic]]
- [[The Problem of Universals: Realism vs Nominalism]]
- [[The Logoi of Creation in St. Maximus]]
- [[Philosophy of Logic: What Grounds the Laws of Logic]]
- [[The Ontological Argument]]
- [[The Leibnizian Cosmological Argument]]
