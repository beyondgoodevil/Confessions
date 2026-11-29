---
id: B-0021
date: 2026-09-06
title: Valid vs Sound Arguments
tags: [philosophy, logic]
summary: "The basic vocabulary of logic from the first chapter of Gensler's Introduction to Logic. It explains what an argument is, what it means for one to be valid or sound, why validity depends on form, the three ways of attacking an argument, and the difference between deductive and inductive reasoning."
author: Harry J. Gensler
source: "Introduction to Logic, 2nd ed. (Routledge, 2010), ch. 1"
---

This is first-chapter material from Harry Gensler's *Introduction to Logic*, but everything else in logic depends on it, and people (me included) mix the words up constantly. The chapter sets out what an argument is, what it means for an argument to be valid and what more it takes to be sound, why validity is a matter of form, and how an argument can be attacked. It ends by separating deductive from inductive reasoning, to which the word "valid" does not apply.

## 1. Arguments

An **argument** is a set of premises together with a conclusion. The premises are the evidence, and the conclusion is what they are supposed to support. **Logic** is the analysis and appraisal of arguments. In setting arguments out, the sign ∴ means "therefore".

## 2. Validity

The central idea of the chapter is validity, which Gensler defines as follows.

> **Valid**: it would be contradictory (impossible) for the premises to be all true and the conclusion false.

The definition says nothing at all about whether the premises are in fact true. It says only that the conclusion follows from them. It also assumes that the words keep the same meaning all the way through the argument; if a word shifts its sense between premise and conclusion, the argument commits equivocation.

Gensler offers a test question which about half his students get wrong. The two arguments below look almost the same.

|                                   |                                   |
| --------------------------------- | --------------------------------- |
| If you overslept, you'll be late. | If you overslept, you'll be late. |
| You aren't late.                  | You didn't oversleep.             |
| ∴ You didn't oversleep.           | ∴ You aren't late.                |
| **valid**                         | **invalid**                       |

The first is valid. The second fails because you could be late for some other reason, for instance because your car wouldn't start, so the premises can be true while the conclusion is false.

## 3. Form

Validity comes from the **form** of an argument, not from its content. This can be seen by replacing the particular statements with letters.

| Valid       | Invalid     |
| ----------- | ----------- |
| If A then B | If A then B |
| Not-B       | Not-A       |
| ∴ Not-A     | ∴ Not-B     |

Any argument with the form on the left is valid, whatever A and B stand for: "If you're in France you're in Europe; you're not in Europe; so you're not in France." Put the same content into the form on the right and the argument breaks down, for from "you're not in France" it does not follow that "you're not in Europe", since you might be in Italy. The valid form is called modus tollens and the invalid one denying the antecedent (see [[Propositional Logic Cheat Sheet]]). Because validity depends only on form, logic is "topic-neutral": the same forms work for cooking, physics and theology alike.

## 4. Soundness

Validity is not enough to make an argument good, because a valid argument can start from false premises. Soundness adds the missing condition.

> **Sound**: valid **and** every premise true.

The conclusion of a sound argument is always true. An argument can therefore be unsound in two ways: it can be valid but have a false premise, or its conclusion can fail to follow.

| False premise                   | Doesn't follow              |
| ------------------------------- | --------------------------- |
| All logicians are millionaires. | All millionaires eat well.  |
| Gensler is a logician.          | Gensler eats well.          |
| ∴ Gensler is a millionaire.     | ∴ Gensler is a millionaire. |
| valid, unsound                  | invalid                     |

Putting the two conditions together gives four combinations.

|             | premises all true                   | a premise false                     |
| ----------- | ----------------------------------- | ----------------------------------- |
| **valid**   | sound, conclusion must be true      | unsound, conclusion could be either |
| **invalid** | unsound, conclusion could be either | unsound, conclusion could be either |

Only the top-left box guarantees anything about the conclusion. In the other three it may be true or false.

## 5. How to Attack an Argument

It follows from these definitions that there are three ways, and only three, of attacking an argument.

1. Show that a **premise is false**.
2. Show that the **conclusion doesn't follow**, so that the argument is invalid.
3. Show that a premise is **very uncertain**. This is weaker, but an argument is only as strong as its premises.

Two consequences are worth remembering. First, refuting an argument **doesn't refute its conclusion**. The conclusion might still be true, and there might be a better argument for it; to show that a view is false you need an argument of your own against it. Second, once someone has given a valid argument, "well, my opinion is different" is no reply. You have to pick out a premise and challenge it. Gensler's example is Michelle Obama on the "Bradley effect" in 2008: her argument was valid, so the only question was whether premise 2 was true.

This is useful for the apologetics notes. Most of the fallacies usually listed are really ways of failing the first or second test while appearing not to.

## 6. Usage

Logic uses these words more strictly than ordinary speech does. **Statements** are true or false, while **arguments** are valid or invalid, sound or unsound. Phrases such as "that's a valid point" or "a false argument" are fine in ordinary speech but wrong in logic.

## 7. Deductive and Inductive Arguments

The vocabulary so far belongs to deductive arguments. A deductive argument claims that its conclusion follows necessarily, while an inductive argument claims only that it follows probably, and the two are judged by different standards.

| Deductive | Inductive |
| --- | --- |
| conclusion claimed to follow *necessarily* | conclusion claimed to follow *probably* |
| All who live in France live in Europe. Pierre lives in France. ∴ Pierre lives in Europe. | Most who live in France speak French. Pierre lives in France. That's all we know. ∴ Pierre (probably) speaks French. |
| valid / invalid | strong / weak |

An inductive argument can have true premises and a false conclusion without anything having gone wrong: Pierre might turn out to be the Polish ambassador's son. For this reason "valid" applies only to deductive arguments.

## 8. Questions to Follow Up

Two questions lead on from the chapter. Gensler says that untrained intuitions about validity are unreliable but can be trained, which is interesting alongside the question of what makes the laws of logic valid in the first place (see [[Philosophy of Logic: What Grounds the Laws of Logic]]). And circular arguments are technically *valid*, since "if P then P" cannot have a true premise and a false conclusion. Why, then, are they bad? Because they give no one a reason to accept the conclusion (see [[The Fallacy of Circular Reasoning]]).

### Conclusion

An argument is valid when its premises could not all be true with its conclusion false, and sound when it is valid and its premises are in fact true. Validity depends on form, which is why logic applies to any subject. An argument can be attacked only by challenging a premise or by showing that the conclusion does not follow, and defeating an argument does not by itself show its conclusion false. The terms valid and sound belong to deductive arguments; inductive arguments are instead strong or weak.

## Related

- [[A Map of the Fallacies: Kreeft's Seven Families]]
- [[Hamblin's Fallacies: The Standard Treatment and Formal Dialectic]]
- [[Propositional Logic Cheat Sheet]]
- [[Modal Logic: Necessity and Possibility]]
- [[Philosophy of Logic: What Grounds the Laws of Logic]]
- [[The Classic Laws of Logic]]
- [[The Fallacy of Circular Reasoning]]
- [[Hasty Generalization Fallacy]]
