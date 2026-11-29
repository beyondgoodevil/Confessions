---
id: M-0378
date: 2026-10-20
title: "Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue"
tags: [philosophy, mind, chess]
summary: "Chess was long the classic test case for artificial intelligence, and after Deep Blue beat Kasparov in 1997 the question became whether a machine that plays chess also understands it. Against the background of Turing and Searle, four essays in Philosophy Looks at Chess give different answers: Miah thinks chess is the wrong test, Coutts that computers do understand it, Dreyfus and Selinger that human play is perceptual and embodied, and Hartmann that the real player is a human-machine hybrid. The note ends with AlphaZero and an Orthodox assessment of understanding as an act of persons."
source: "Benjamin Hale, ed., Philosophy Looks at Chess (Open Court, 2008), chs. 2 (Andy Miah, 'A Deep Blue Grasshopper: Playing Games with Artificial Intelligence'), 3 (Tama Coutts, 'Playing Chess in the Chinese Room'), 4 (John Hartmann, 'Garry Kasparov Is a Cyborg, or What ChessBase Teaches Us about Technology'), 5 (Evan Selinger, 'Chess-Playing Computers and Embodied Grandmasters: In What Ways Does the Difference Matter?'); web: Wikipedia, 'Deep Blue versus Kasparov, 1997, Game 6'; ChessBase and Chess.com reports on the AlphaZero Science paper (Dec 2018); Scripture KJV"
aliases: [Chess and Artificial Intelligence, Deep Blue, Chinese Room and Chess, Kasparov Is a Cyborg, Dreyfus on Chess, AlphaZero]
---

> "Eyes have they, but they see not: They have ears, but they hear not... They that make them are like unto them; so is every one that trusteth in them." (Psalm 115:5–6, 8)

> "But there is a spirit in man: and the inspiration of the Almighty giveth them understanding." (Job 32:8)

> "Thou hast made him a little lower than the angels... thou madest him to have dominion over the works of thy hands." (Psalm 8:5–6)

For fifty years **chess was the test** for machine intelligence. It was a game of perfect information, demanding enough that only "great minds" played it well, and closed enough that a machine could in principle play it perfectly. Then in 1997 IBM's **Deep Blue** beat the world champion **Garry Kasparov**, and the question changed. A machine can obviously *play* chess better than any human, but it is another matter whether it **understands** chess, and, if it does, what that tells us about understanding. The essays in *Philosophy Looks at Chess* give four different answers.

## 1. The Background: Turing and Searle

The debate begins with Turing's imitation game of 1950. If a machine conversing by text can fool a human judge into thinking it is human, Turing argued, we have no grounds to deny it intelligence, since, as Miah summarises, "After all, our only way of interacting with other humans is through language". Turing himself wrote one of the first chess programs, though there was then no computer to run it.

Searle's Chinese room of 1980 was meant to show that passing such a test is not enough. A person who speaks only English sits in a room with books of rules. Chinese characters come in through a slot, the person looks them up and copies out the characters the rules specify, and sensible Chinese answers go back out. To the people outside, the room "speaks Chinese", but the person inside understands none of it. The lesson is that running a program, which means manipulating symbols according to their syntax, is not sufficient for understanding their meaning, so there must be more to a mind than "instantiating the right program". Searle's target was **strong AI**, the thesis that the right program is a mind and that human minds are programs running on biological hardware. **Weak AI**, by contrast, holds only that computers are useful tools for *studying* minds by simulating them. Coutts gives the standard definitions of these terms; Miah's are muddled.

Two replies to Searle became classic. The **systems reply** grants that the person does not understand Chinese but says that the *whole system*, room, books and person together, does. Searle answers by letting the person memorise the books, so that there is no system apart from her, and she still does not understand. The **robot reply** puts the room inside a robot with cameras, microphones and arms, so that the symbols are connected to the world. Searle answers that this concedes that symbol manipulation is not enough, and that the robot still lacks **intentionality**, since its states are not "about" anything.

## 2. Deep Blue vs Kasparov

Kasparov won the first match in 1996 by 4–2, and Deep Blue won the 1997 rematch by 3½–2½. As Moravec puts it, in a passage Miah quotes, Kasparov won the long first game, lost the second to "masterly moves by the machine", drew three, and then in the last game "a visibly shaken and angry Kasparov resigned early". It was the first match he had ever lost.

Deep Blue played by brute-force search combined with selective extensions. Selinger quotes the figure of **sixty billion positions** examined in the three minutes allowed per move, against perhaps **three positions a second** for a grandmaster, and its evaluation function had been tuned with grandmasters' help. Kasparov himself reported "signs of a mind in the machine" and suspected that humans behind the scenes were feeding it ideas, a reaction Miah calls "an accidental Turing test admission".

```chess
caption: Deep Blue vs Kasparov, game 6, New York 1997: the final game of the rematch, and Kasparov's shortest loss.
start: 15
1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Nxe4 Nd7 5.Ng5 Ngf6 6.Bd3 e6 7.N1f3 h6? {Either a mix-up of move order (the usual line is 7...Bd6 and 8...h6) or, as Feng-hsiung Hsu suggested, a deliberate 'anti-computer' try.} 8.Nxe6! {The knight sacrifice was known opening theory, and Deep Blue had it in its opening book. It hits the queen and g7, and Black's king is stuck in the centre. [%cal Re6d8,Re6g7]} Qe7 9.O-O fxe6 10.Bg6+ Kd8 11.Bf4 b5 12.a4 Bb7 13.Re1 Nd5 14.Bg3 Kc8 15.axb5 cxb5 16.Qd3 Bc6 17.Bf5 exf5 18.Rxe7 Bxe7 19.c4 {Kasparov resigned after 19 moves.}
```

The final game contains an irony. The knight sacrifice 8.Nxe6 is well-known opening theory, and Deep Blue had it **in its opening book**. Kasparov's 7...h6 was either a mix-up of move order, since the usual line is 7...Bd6 and 8...h6, which he had played himself, or, as Deep Blue's architect Feng-hsiung Hsu suggested, a deliberate "anti-computer" try. Either way, the decisive moment of "man vs machine" was a line prepared by humans beating a human mistake.

## 3. Miah: Chess Is the Wrong Game

Andy Miah, in "A Deep Blue Grasshopper", argues that chess was never a good test. In Selmer Bringsjord's phrase, chess is "too easy". It is a closed system of perfect information, and beating a human at it shows one narrow, calculative capacity, not general intelligence. Even Deep Blue's makers "claim no level of intelligence within the machine".

More deeply, Deep Blue does not play a game at all. It "does not know it is playing a game", and so it cannot be strategic in the human sense; AI research, Miah complains, has neglected "what it means to play a game". He draws on Bernard Suits's definition of game-playing as "the voluntary attempt to overcome unnecessary obstacles". To play is to accept rules that forbid the efficient means *because* those rules make the activity possible, an acceptance Suits calls the **lusory attitude**. A machine follows rules, but it does not *accept* them. Miah suggests better tests: games like **soccer**, which mix closed decisions with "open", split-second and embodied ones, or Bringsjord's "storytelling" test. Deep Blue's flaw, he says, is "an inability to know when to break the rule".

My own note on this essay is that Miah's description of how Deep Blue works ("it must analyze every possible move") is a simplification, since it prunes its search heavily.

## 4. Coutts: Computers Do Understand Chess

Tama Coutts, in "Playing Chess in the Chinese Room", builds a chess version of Searle's thought experiment. Sally, who knows nothing of chess, receives positions through the slot and follows rules to write out moves in algebraic notation, moves that are legal and mostly good. Meanwhile she plays draughts, which she does understand, against someone else.

Coutts argues that the systems reply works here even if it fails for language. In the language case, memorising the rules gives Sally an "English subsystem" and a "Chinese subsystem" so different that the second cannot be explained on the model of the first. But her chess subsystem, which grinds through millions of positions, and her draughts subsystem, which picks a few promising moves and analyses them, differ only in *degree*. As he puts it, "It doesn't even seem obvious that there is a deep difference between the subsystems."

His conclusion is that "the very machine on your desk should be considered to understand chess in a way not importantly different from a person". The price is what he calls the "unargued suggestion" that a thing can have **understanding without beliefs, desires or intentionality**. The computer does not *believe* that it is playing chess; it simply understands chess. On language he offers a weak defence of the robot reply: if we found a tiny rule-following person inside every neuron of a speaker's head, we would not stop saying that the speaker has a mind.

## 5. Dreyfus: Grandmasters See, They Don't Calculate

Hubert Dreyfus, the author of *What Computers Can't Do*, is presented and criticised in Evan Selinger's essay. After Kasparov lost, Dreyfus said that "in a world in which relevance and intelligence play a crucial role and meaning in concrete situations, the computer has always behaved miserably", and that one victory would not change that.

His central claim is that experts do not deliberate. Grandmasters "simply perceive the patterns that the chess pieces form as meaningful images and respond accordingly", and he guesses that they can "directly discriminate perhaps hundreds of thousands of types of whole positions". Following rules is for novices; experts act from **intuition** and **flow**, like athletes "in the zone". He cites two kinds of evidence. In **lightning chess** grandmasters move in under a second and still play master-level games. And in the **Kaplan experiment** the International Master Julio Kaplan added numbers at about one a second while playing five-seconds-a-move chess against a slightly weaker master, "and more than held his own". Calculation can even hold a player back. Stuart Dreyfus, Hubert's brother and a mathematician, "never got beyond the competent level", and "A truck driver is as likely as a mathematician to be among the world's best players."

Humans and computers, on this view, play chess in **different ways**. Deep Blue's victory shows that brute calculation can beat expert perception in a closed domain, not that calculation *is* expertise.

## 6. Selinger: Bodies, Bergman and Prejudice

Selinger's own essay, "Chess-Playing Computers and Embodied Grandmasters", begins with Bergman's *Seventh Seal*, in which a knight back from the Crusades plays chess with Death for his life. There chess becomes "a symbolic confrontation with the meaning of finitude". Only a being that experiences past, present and future, and its own death, plays in that sense. Following Heidegger, things are "world poor", and animals perish rather than die.

From this standpoint Selinger criticises Dreyfus. For all his talk of **embodiment**, Dreyfus's evidence is about *brains*, about hemispheres and neural nets, and he even calls Kasparov a "disembodied mind". He treats the expert body as having "no relevant biography, gender, race, or age", always in the zone. Real players, Selinger replies, are marked bodies. They perceive their opponents as old or young, male or female, nervous or confident, and this affects their play, sometimes through prejudice; he cites Jennifer Shahade on women in chess. Eros and prejudice are "hallmarks of human disposition". Computers do not play like humans partly because they are influenced by none of this.

## 7. Hartmann: Kasparov Is a Cyborg

John Hartmann, in "Garry Kasparov Is a Cyborg", argues that Dreyfus reifies the machine. Deep Blue did not "spring full-grown from the head" of its designer; it was built and tuned by people. And the more important technology is not Deep Blue, which played only fourteen games against Kasparov in its whole career, but **ChessBase** and engines like **Fritz**, which Kasparov used every day for nearly twenty years. Kasparov called ChessBase "the most important development in chess since the printing press".

Hartmann takes Heidegger's worry seriously. Modern technology "enframes" (*Gestell*) everything as raw material, and he sees this in kibitzers who paste engine lines instead of thinking and in owners who crow about "their" engine's rating. But technology can also be used well. He follows the master Tim Mirabile preparing for a game against a grandmaster with ChessBase and Fritz: finding his opponent's narrow repertoire, checking an old game, and arriving at a novelty that neither the engine nor the human would have found alone. As Jennifer Shahade puts it, "Much of using Fritz well is knowing when to turn it off."

His thesis is that such players are **cyborgs** in Donna Haraway's sense, hybrids of human and machine, much as a blind person "sees" through a cane in Don Ihde's example. Kasparov, "trained" by Fritz from about 1994, was "the first chess cyborg". The question who won in 1997 then has no simple answer, because both sides were "tangled webs of humans and nonhumans".

## 8. Since Then: The Engine Era

DeepMind's **AlphaZero**, given only the rules, learned chess by playing against itself. After about four hours of training it was estimated to be stronger than Stockfish 8, and in the match reported in *Science* in December 2018 it beat Stockfish **+155 −6 =839** over 1,000 games. Grandmasters were struck by how human its style looked, with long-term sacrifices for activity, pawn storms and positional intuition. Dreyfus's line between the "calculating machine" and the "pattern-perceiving expert" became blurred, because a neural network does, in some sense, perceive patterns.

**Engines now far surpass humans**, and every serious player trains with them, so Hartmann's cyborg has become the norm. Kasparov himself promoted "advanced chess", in which humans and engines play together.

## 9. The Positions at a Glance

The table sets the answers side by side.

|                      | Does the computer understand chess? | Key reason |
| -------------------- | ----------------------------------- | --- |
| **Searle** (implied) | No                                  | Symbol manipulation isn't understanding; no intentionality |
| **Miah**             | No, and chess is the wrong test     | It doesn't know it's playing a game; chess is "too easy" |
| **Coutts**           | Yes, in a limited sense             | Systems reply: chess needs no beliefs or desires; human and machine differ only in degree |
| **Dreyfus**          | No; it plays differently            | Experts perceive and intuit; machines calculate |
| **Selinger**         | Not as humans do                    | Human play is embodied, temporal, marked by culture and desire |
| **Hartmann**         | Wrong question                      | The real unit is the human–machine hybrid |

## 10. Assessment

*This assessment is mine.*

Two parts of the debate seem to me right. Coutts's narrowing of the question is honest. If "understanding chess" means reliably producing good moves for good reasons encoded in the evaluation, then engines understand chess, and better than we do, and AlphaZero makes this hard to deny. But it is worth noticing what Coutts must give up to say so: beliefs, desires, intentionality and the knowledge that it is a game. "Understanding" has been redefined as *competence*. That is itself a real result, because it shows that competence and understanding can come apart. Dreyfus, for his part, is right about what grandmasters do, and the Fathers would recognise his description. They distinguish **dianoia**, discursive reasoning that proceeds step by step, from **nous**, the intellect's direct grasp. The grandmaster who "sees" the right move offers a small, natural image of the difference, since calculation is how one checks a vision, not where the vision comes from. See [[Nous]].

Where the debate goes wrong is in losing sight of the person. The Christian answer to the question whether the system understands is that *understanding is an act of a person* (a *hypostasis*), not a property of a mechanism, however good. Natures have powers, but persons use them, know that they know, and know *whom* they are playing. Hartmann's "network of actors" erases exactly this. A network cannot repent of 7...h6, fear the clock or be gracious in defeat. See [[Action Is Not Proper to the Person]] and [[Mind and Body: Dualism, Materialism, Emergence]].

Selinger and Bergman have the deepest point. Chess matters to humans because we play it as **mortal** beings, with time, a body and a death we can think about. The knight plays Death to buy time to find God, while a machine has nothing at stake and nothing to lose. Miah's observation that the machine does not know it is playing a game is the small version of the same point.

The psalm supplies a warning about idols: "Eyes have they, but they see not... They that make them are like unto them" (Ps 115). The danger is not that engines understand too much but that we begin to imitate them, as kibitzers stop thinking, players become extensions of their tools in the manner of Heidegger's *Gestell*, and a culture learns to measure minds by output. Shahade's rule is a good one for every technology: *much of using it well is knowing when to turn it off.*

What survives is the game itself. Machines now play better chess than any human ever will, and people still play, which is the best evidence that chess was never only about the best move. It is an activity of persons, Suits's voluntary acceptance of unnecessary obstacles for the joy of it. "There is a spirit in man" (Job 32:8), and the game exists *for* that spirit.

### Conclusion

Deep Blue's victory settled whether a machine can play chess better than a human, but not whether it understands the game. Searle's argument suggests it does not, Miah that chess was the wrong test, Coutts that it does in a sense that needs no beliefs or desires, Dreyfus and Selinger that human play is perceptual, embodied and mortal in ways a machine's is not, and Hartmann that the real player is a human-machine hybrid. AlphaZero has blurred Dreyfus's line, and engines are now part of every serious player's training. On the view taken here, understanding belongs to persons, and the fact that people still play is the best sign that the game was always theirs.

## Related

- [[Nous]]
- [[Action Is Not Proper to the Person]]
- [[Mind and Body: Dualism, Materialism, Emergence]]
- [[The Argument from Reason]]
- [[Descartes: The Cogito and Mind-Body Dualism]]
- [[Heidegger and the God Beyond Being]]
- [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]]
- [[The Mathematics of Chess: Zermelo, Shannon, Eight Queens and the Knight's Tour]]
- [[Bobby Fischer's Checkmate Patterns: Back-Rank Mates, Displacing Defenders and Pawn Cover]]
