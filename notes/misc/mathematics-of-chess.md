---
id: M-0111
date: 2025-06-09
title: "The Mathematics of Chess: Zermelo, Shannon, Eight Queens and the Knight's Tour"
tags: [mathematics, chess]
summary: "Chess is a finite game, and so in principle a solvable one. This note follows Zermelo's proof that chess has a definite value, Shannon's estimate of why that value can never be found by brute force, and the endgame tablebases that have solved the game from the end for up to seven pieces. It then turns to the puzzles the board has inspired, the eight queens, the knight's tour and the mutilated chessboard, and closes with an assessment of what a determined but unknowable game suggests."
source: "Bill Martin, 'The Difficult Ways of God and Caissa: Chess, Theodicy, and Determinism in Gadamer', and Bernd Graefrath, 'To Know the Past One Must First Know the Future: Raymond Smullyan and the Mysteries of Retrograde Analysis', in Benjamin Hale, ed., Philosophy Looks at Chess (Open Court, 2008), chs. 1 and 6; web: Wikipedia, 'Solving chess', 'Eight queens puzzle', 'Knight's tour', 'Endgame tablebase'; John Tromp, 'The number of legal chess positions is ~4.8 × 10^44' (TalkChess, 2021); Lichess, '7-piece Syzygy tablebases are complete' (2018); Brendan McKay, 'Knight's Tours of an 8×8 Chessboard' (ANU TR-CS-97-03, 1997); Scripture KJV and Apocrypha"
aliases: [Mathematics of Chess, Zermelo's Theorem, Shannon Number, Eight Queens Puzzle, Knight's Tour, Mutilated Chessboard, Endgame Tablebase, Wheat and Chessboard]
---

> "But thou hast ordered all things in measure and number and weight." (Wisdom of Solomon 11:20)

> "He telleth the number of the stars; he calleth them all by their names." (Psalm 147:4)

> "O the depth of the riches both of the wisdom and knowledge of God! how unsearchable are his judgments, and his ways past finding out!" (Romans 11:33)

Chess is a finite game. It has 64 squares and 32 pieces, and its rules guarantee that every game comes to an end. In principle, then, it is a mathematical object that could be **solved**, in the sense that the result of perfect play from the starting position could be known. Ernst Zermelo proved in 1913 that such a result exists, and Claude Shannon showed in 1950 why it will never be computed by brute force. Alongside these questions about the game, the board itself has served for centuries as a playground for combinatorics, the branch of mathematics that counts arrangements. This note takes the two strands in turn: first the size and solvability of chess, then the eight queens, the knight's tour and the mutilated chessboard.

## 1. The Wheat and the Chessboard

The oldest piece of chess mathematics is a legend. The inventor of the game asks his king for a reward of one grain of wheat on the first square, two on the second, four on the third, and so on, doubling each time. The king laughs at so small a request. The total, however, is a geometric series:

$$1 + 2 + 4 + \dots + 2^{63} = \sum_{k=0}^{63} 2^k = 2^{64} - 1 = 18{,}446{,}744{,}073{,}709{,}551{,}615.$$

That is about 18 quintillion grains, far more wheat than the world has ever grown. The moral of the story is that exponential growth defeats intuition, and the same doubling, as section 3 shows, is the reason chess cannot be solved by brute force.

## 2. Zermelo's Theorem: Chess Is Determined

Zermelo's paper of 1913, "On an application of set theory to the theory of the game of chess", concerns finite games for two players in which both have **perfect information** and nothing is left to chance. For any such game, he showed, exactly one of three things holds:

1. White has a strategy that forces a win.
2. Black has a strategy that forces a win.
3. Both sides can force at least a draw.

Chess meets the conditions. Both players see everything on the board, there are no dice, and the draw rules (repetition and the fifty-move rule) make every game finite.

The idea behind the proof is usually taught today as **backward induction**, although Zermelo's own argument was set-theoretic. One labels every position starting from the end, in three steps:

1. Positions in which the game is over receive their result: win, loss or draw.
2. A position in which it is your move is a win if some move leads to a position that is a win for you, and a loss if every move leads to a loss. Otherwise it is a draw.
3. Because the game is finite, the labelling can be carried all the way back to the starting position, which therefore has a definite value.

This procedure is **minimax**: each side chooses the move that is best on the assumption that the other side will reply with its best.

What the theorem does not tell us is which of the three outcomes is the true one. Most strong players and theorists believe that chess is a draw with perfect play, but this has not been proved and may never be. The smaller game of checkers has been settled: Jonathan Schaeffer's team proved in 2007 that it is a draw with perfect play, but chess is vastly larger. Bill Martin, in *Philosophy Looks at Chess*, quotes the description of such games as "games of no chance", that is, "finite, two-person, full-information games such as chess, checkers, go", which can in principle be solved "right down to the last piece".

## 3. Shannon and the Size of Chess

Claude Shannon's paper "Programming a Computer for Playing Chess" (1950) founded computer chess, and it also gave the first serious estimate of how large the game is. A typical position offers about 30 legal moves, and a typical game lasts about 40 moves for each side, which gives roughly $30^{80} \approx 10^{120}$ possible games. This figure, the **Shannon number**, is a rough estimate of the size of the **game tree**, the branching set of all possible sequences of moves. It is not the number of distinct positions, which is far smaller. Shannon put that at about $10^{43}$. In 2021 John Tromp sampled random positions and checked each one for legality, arriving at about $4.8 \times 10^{44}$ legal positions. For comparison, the number of atoms in the observable universe is usually put at around $10^{80}$. The game tree is unimaginably larger than that, and even the set of positions is far beyond anything that could be stored.

Shannon also distinguished two ways a program might search. **Type A** programs examine every move to a fixed depth, which is brute force. **Type B** programs search selectively, looking only at plausible moves, as human players do. Deep Blue was largely a Type A program with selective extensions. Modern neural-network engines are closer to Type B, since they "see" which moves are worth looking at. The question of what such programs understand is taken up in [[Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue]].

## 4. Endgame Tablebases: Chess Solved from the End

Zermelo's induction cannot be carried out from the starting position, but it can be carried out in the endgame. One begins from every possible mate with a few pieces on the board and works backwards, a method called **retrograde analysis**, labelling every position as a win, draw or loss together with the exact distance to mate. All positions with up to seven pieces, counting the kings, have now been solved in this way. The Lomonosov tables, computed in Moscow in 2012, were the first, and the Syzygy tables of 2018 compressed them to about 18 TB. Work on eight-piece tables is in progress. The longest forced mate found in the seven-piece tables takes 549 moves. No human could find it, and many of these wins look to a human like random shuffling.

The same backward reasoning underlies the retrograde problems of Raymond Smullyan, the subject of Bernd Graefrath's chapter "To Know the Past One Must First Know the Future". In these puzzles one is given a position and asked to deduce what must have happened to reach it, for instance which piece was captured or whether castling is still legal. Graefrath draws two lessons from Smullyan. The first is a "cognitive optimism", the confidence that careful reasoning can unravel apparently impossible puzzles. The second is the limit of that optimism, since some puzzles have no answer.

## 5. The Eight Queens

The eight queens puzzle, posed by Max Bezzel in 1848, asks for eight queens to be placed on the board so that no two attack each other. That means no two may share a rank, a file or a diagonal.

```chess
fen: 2Q5/5Q2/3Q4/1Q6/7Q/4Q3/6Q1/Q7 w - - 0 1
caption: One of the 92 solutions: a1, b5, c8, d6, e3, f7, g2, h4. Every rank, file and diagonal has at most one queen.
{Each queen's lines are clear of the others, e.g. the long diagonal from a1. [%cal Ga1h8,Ba1a8,Ya1h1]}
```

Franz Nauck gave the full count in 1850: there are 92 solutions. If rotations and reflections of the board are counted as the same, there are 12 fundamental solutions. Eleven of these have eight variants each, and one, which is symmetric under a half turn, has only four, so that $11 \times 8 + 4 = 92$. Gauss took an interest in the problem, but the claim that he was the first to solve it appears to be wrong.

A solution can be checked with simple arithmetic. Number the files and ranks from 1 to 8 and write each queen's square as $(c, r)$. Two queens share a diagonal exactly when they have the same difference $c - r$ or the same sum $c + r$, so a placement works when the ranks form a permutation and all the differences and all the sums are distinct. In the solution shown above, the ranks are 1, 5, 8, 6, 3, 7, 2, 4, the differences are 0, −3, −5, −2, 2, −1, 5, 4, and the sums are 2, 7, 11, 10, 8, 13, 9, 12. All are distinct. The puzzle generalises to the **n-queens problem** on an n-by-n board, which is a standard exercise for **backtracking** algorithms: one places a queen column by column and backs up whenever no safe square remains.

## 6. The Knight's Tour

The knight's tour asks for a knight to visit every square of the board exactly once. A tour is called **closed**, or re-entrant, if the last square is a knight's move from the first, so that the tour could begin again.

```chess
fen: 8/8/8/8/8/8/8/N7 w - - 0 1
solo: true
trail: true
start: 0
caption: A complete knight's tour found by Warnsdorff's rule, starting from a1: always move to the square with the fewest onward moves. Press play to watch the knight visit all 64 squares.
{From the corner the knight has only 2 moves; from a central square it has 8. Warnsdorff's rule visits the awkward squares first. [%cal Ga1b3,Ga1c2]} 1.Nb3 2.Nc1 3.Na2 4.Nb4 5.Na6 6.Nb8 7.Nd7 8.Nf8 9.Nh7 10.Ng5 11.Nh3 12.Ng1 13.Ne2 14.Ng3 15.Nh1 16.Nf2 17.Nd1 18.Nb2 19.Na4 20.Nb6 21.Na8 22.Nc7 23.Ne8 24.Ng7 25.Nh5 26.Nf6 27.Ng8 28.Nh6 29.Ng4 30.Nh2 31.Nf1 32.Nd2 33.Nb1 34.Nc3 35.Ne4 36.Nc5 37.Ne6 38.Nd8 39.Nb7 40.Na5 41.Nc6 42.Na7 43.Nc8 44.Ne7 45.Nd5 46.Nf4 47.Nd3 48.Ne1 49.Ng2 50.Nh4 51.Nf3 52.Nd4 53.Nf5 54.Ne3 55.Nc2 56.Na3 57.Nb5 58.Nd6 59.Nc4 60.Ne5 61.Nf7 62.Nh8 63.Ng6
```

The problem is much older in Indian and Arabic sources than in European ones, and Euler was among the many who studied it, in a memoir written in 1759 and published in 1766. The simplest practical method is **Warnsdorff's rule**, proposed by H. C. von Warnsdorf in 1823: always move to the square from which the knight will have the fewest onward moves. The rule visits the hard-to-reach squares, the corners and edges, first, before they can be cut off. It is a simple greedy heuristic, and on an 8×8 board it almost always finds a tour. How many closed tours there are was settled by Brendan McKay in 1997, who computed 13,267,364,410,532, or 26,534,728,821,064 if a tour and its reverse are counted separately.

A short argument about colour explains one limit on closed tours. A knight always moves to a square of the opposite colour, so a closed tour must alternate colours and therefore needs an even number of squares. For this reason no closed tour exists on a board with an odd number of squares, such as 5×5. In the language of graph theory, the **knight's graph** (whose points are the squares and whose lines are knight moves) is bipartite, and a knight's tour is a **Hamiltonian path** in it, a path that passes through every point once.

## 7. The Mutilated Chessboard

The mutilated chessboard puzzle removes two opposite corners, a1 and h8, and asks whether the remaining 62 squares can be covered exactly by 31 dominoes, each covering two adjacent squares.

```chess
fen: 8/8/8/8/8/8/8/8 w - - 0 1
caption: The mutilated chessboard: remove a1 and h8 (both dark squares). Every domino covers one light and one dark square, but 30 dark and 32 light remain, so 31 dominoes can't cover the board.
{[%csl Ra1,Rh8]}
```

The answer is no. Every domino covers one light and one dark square, so 31 dominoes would cover 31 of each. But a1 and h8 are the same colour, both dark, so the mutilated board has 32 light squares and 30 dark ones, and the covering is impossible. The puzzle is famous because trying cases is hopeless, while one well-chosen **invariant**, here the count of colours, settles it in a line. It is the same fact about colour that rules out closed knight's tours on odd boards, and it illustrates how often good mathematics consists in finding the right thing to count.

## 8. The Numbers at a Glance

The main figures from the sections above are gathered here for reference.

| Quantity                         | Value                                        | Source                          |
| -------------------------------- | -------------------------------------------- | ------------------------------- |
| Wheat on the chessboard          | $2^{64}-1 \approx 1.8 \times 10^{19}$ grains | Geometric series                |
| Typical legal moves per position | about 30                                     | Shannon (1950)                  |
| Game-tree size (Shannon number)  | about $10^{120}$ games                       | Shannon (1950)                  |
| Legal positions                  | about $4.8 \times 10^{44}$                   | Tromp (2021)                    |
| Endings solved                   | all with ≤ 7 pieces                          | Lomonosov (2012), Syzygy (2018) |
| Longest 7-piece forced mate      | 549 moves                                    | Lomonosov tables                |
| Eight-queens solutions           | 92 (12 fundamental)                          | Nauck (1850)                    |
| Closed knight's tours            | 13,267,364,410,532                           | McKay (1997)                    |

## 9. Assessment

Zermelo's theorem seems to me a good image of the relation between necessity and knowledge. The value of the starting position is fixed, and has been since the rules were set, yet no finite mind will ever compute it. The game is completely determinate in itself and completely open to us. "How unsearchable are his judgments, and his ways past finding out!" (Rom 11:33).

Bill Martin makes a related point about the composer of a chess problem. The composer works backwards from the solution, so the problem comes "front-loaded with its own 'local theodicy'": to the composer, nothing in the position is absurd. Tablebases make that composer's view literal, since from the end every bizarre shuffle in a 549-move mate has its reason. Christians say that God sees the world in something like this way, though not as a solver grinding through a tree. He is the one who declares "the end from the beginning" (Isa 46:10) without that knowledge forcing the players' moves. The theological questions are pursued in [[Free Will and Divine Foreknowledge]] and [[The Problem of Evil and Theodicy]].

The size of the game deserves reflection too. A figure of $4.8 \times 10^{44}$ positions is finite, which is why chess is determined and why the threefold-repetition rule can exist at all. It also echoes Nietzsche's argument for eternal recurrence from a finite number of states (see [[Nietzsche: Eternal Recurrence]]). But finitude is no comfort at that scale. Chess sits between the infinite and the manageable, big enough to be inexhaustible for any creature and small enough to be "solved" in principle, and that is part of why it is such a good game.

The puzzles show something further, which the Fathers and the medieval *quadrivium* (the four mathematical arts of the curriculum) took for granted: number is woven into creation (Wis 11:20). Even a game board, a human artefact, turns out to have structure that nobody put there on purpose. Nobody designed the knight's move so that its graph would be bipartite, or the board so that a1 and h8 would be the same colour. That mathematics was found, not invented.

None of this, finally, tells anyone how to play 1.e4. The mathematics settles the game in principle and leaves every actual game wide open, which is the subject of [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]] and [[Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion]].

### Conclusion

Chess is a finite game of perfect information, and Zermelo's theorem shows that it therefore has a definite value: a forced win for one side or a draw. Shannon's estimates explain why that value lies out of reach, with a game tree of about $10^{120}$ games and some $4.8 \times 10^{44}$ legal positions, although tablebases have solved every ending with seven pieces or fewer by working back from mate. The board has also given rise to classic puzzles, in which counting solutions, finding a heuristic such as Warnsdorff's rule, or noticing an invariant such as square colour does the decisive work. The game is determined in principle and open in practice.

## Related

- [[Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue]]
- [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]]
- [[Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion]]
- [[Bobby Fischer's Checkmate Patterns: Back-Rank Mates, Displacing Defenders and Pawn Cover]]
- [[Free Will and Divine Foreknowledge]]
- [[The Problem of Evil and Theodicy]]
- [[Nietzsche: Eternal Recurrence]]
