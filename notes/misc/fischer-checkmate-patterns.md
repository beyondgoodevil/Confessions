---
id: M-0071
date: 2025-04-25
title: "Bobby Fischer's Checkmate Patterns: Back-Rank Mates, Displacing Defenders and Pawn Cover"
tags: [chess, checkmate-patterns, tactics]
summary: "Bobby Fischer Teaches Chess is a programmed-instruction course that drills a few mating patterns until they can be seen at a glance. It covers the elements of checkmate, the back-rank mate and Fischer's way of counting 'power' at the mating square, the defences against it, the displacing of defenders and sacrifices that break the king's pawn cover. Fischer illustrates each pattern from his own games against Weinstein, Seidman, Bisguier, Pilnik and Sherwin."
source: "Bobby Fischer, Stuart Margulies and Donn Mosenfelder, Bobby Fischer Teaches Chess (Bantam, 1972), 'A Word from Bobby Fischer', Introduction, chs. 1–5 and their summaries; game scores of Fischer–Bisguier and Fischer–Sherwin (US Ch 1957/58), Seidman–Fischer (US Ch 1957/58), Fischer–Weinstein and Fischer–Seidman (US Ch 1960/61) and Fischer–Pilnik (Santiago 1959) from chessgames.com; the other boards are illustrative positions built for this note; Scripture KJV"
aliases: [Bobby Fischer Teaches Chess, Back-Rank Mate, Checkmate Patterns, Programmed Instruction, Luft]
---

> "Whoso diggeth a pit shall fall therein." (Proverbs 26:27)

> "Let not him that girdeth on his harness boast himself as he that putteth it off." (1 Kings 20:11)

> "Watch ye, stand fast in the faith, quit you like men, be strong." (1 Corinthians 16:13)

*Bobby Fischer Teaches Chess* (1972), which Fischer wrote with Stuart Margulies and Donn Mosenfelder, two experts in programmed instruction, teaches one thing: how to see mating combinations. Fischer explains the choice simply: "Since checkmating is the object of the game, I think it is the most basic thing to learn. The checkmate is the 'knockout' of Chess." The book drills a small number of patterns, chiefly the back-rank mate and its defences, the displacing of defenders and sacrifices against the pawn cover, until the reader recognises them "sometimes in just a few seconds". This note follows the book chapter by chapter, with Fischer's examples from his own games.

The boards for Fischer's games use the real game scores, taken from chessgames.com, and show the positions he discusses in the book. The other boards are clean positions I built to show each pattern. Every board is interactive, so the moves can be stepped through or shown in the 3D view.

## 1. The Method: Programmed Instruction

The book is a "program" made up of small steps called frames. Each frame shows a position and asks the reader to do something: tick yes or no, write a sentence, or, most often, draw an arrow showing the move. The answer is on the next right-hand page, and on reaching the end the reader turns the book round and works back through the other pages. Fischer explains why he chose this form: "Ordinarily, Chess books place you in a passive role... My book presents material as a tutor would and requires you to actively use the new ideas immediately by answering questions."

Programmed instruction came out of the behaviourist research on learning in the 1950s, associated with B. F. Skinner's "teaching machines", and rests on small steps, an active response and immediate feedback. Margulies and Mosenfelder were professionals in the field, and the book's front matter says that their Effective Listening course was once voted the outstanding programmed course in the country. Each frame builds on the one before, and nothing is asked that has not been taught. No board is needed, Fischer says, "only this book and a few minutes to spare now and then".

## 2. The Elements of Checkmate (Chapter 1)

The first chapter begins with the three ways in which a king can escape from check:

1. **Capturing** the checking piece (with the king only if the piece is unprotected).
2. **Interposing** a piece between the checker and the king.
3. **Fleeing** to a square that isn't attacked.

If none of these is possible, the king is checkmated. If the king is not in check but its side has no legal move at all, the position is stalemate, which is a draw.

The rest of the chapter trains the eye. Many frames look like mate but are not, because some distant piece can capture or interpose, and Fischer insists that "You have to watch all of the pieces on the board." A pinned piece, on the other hand, cannot come to the rescue. "Whenever a piece is pinned to the King, it loses most of its powers. Always examine pins carefully because they are the seeds of many combinations." One frame shows a mate in which Black's queen, bishop and knight are all pinned. The attacking king can also take part, since "One King can help trap the other", and in endings it becomes "a very valuable offensive piece", taking away flight squares while a rook or queen gives check.

Several frames offer three or four tempting checks of which only one mates, and the lesson is to choose the check that leaves no flight square. A discovered check, in which a rook moves and uncovers a check from the piece behind it, can be especially strong, because the rook's move may cut off the king's flight squares at the same time. Finally, Fischer treats mating promotions. One usually promotes to a queen, but "on rare occasions, however, promoting to a weaker piece [e.g., Knight] is a better play", for instance when only a knight's check gives mate (see [[Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion]]).

## 3. The Back-Rank Mate (Chapter 2)

Fischer calls the back-rank mate "The most common of all mating combinations". It is a mate on the first or last rank, where the king is shut in by its own pawns.

```chess
fen: 6k1/5ppp/8/8/8/8/5PPP/4R1K1 w - - 0 1
caption: The basic back-rank mate. The pawns meant to shelter the king leave it no flight square.
1.Re8#
```

The defender's usual resource is to interpose, and Fischer distinguishes useful from useless interpositions. When the checking rook is supported, putting a piece in the way is useless, because the piece is simply taken with check and the mate goes on. A useful interposition is one made on a square that the defender also controls, so that the capture can be met by a recapture.

This leads to Fischer's central test, which is whether the attacker has enough "power" to mate on the back rank. The method is to count the attackers of the mating square against its defenders. If "White has the power to mate—four against three", the combination works: White captures, Black recaptures, and White's last piece gives mate. With "Two against two" there is no mate. Only pieces that give check when they land on the square count. A bishop or knight that attacks the back-rank square but does not give check from it "don't really" count for this combination. A pawn about to promote does count, since it lands as a queen.

```chess
fen: 2rr2k1/5ppp/8/8/3Q4/8/5PPP/3R2K1 w - - 0 1
caption: Counting power on d8: White attacks it twice (queen and rook), Black defends it once (the c8-rook; the d8-rook is the target).
start: 0
{Two against one. [%cal Rd4d8,Bc8d8]} 1.Qxd8+! Rxd8 2.Rxd8#
```

Fischer illustrates the pattern from his own games. Against Bisguier in the US Championship of 1957/58 in New York, he had to decide whether to take Black's queen. He did not, because Black would have recaptured with his rook, giving check, and forced mate, since White would have had "only useless interpositions". Fischer instead moved his rook four squares to the left, and won.

```chess
caption: Fischer vs Bisguier, US Championship 1957/58, New York (round 5). Black offers his queen.
start: 66
1.e4 e6 2.d4 d5 3.Nc3 Bb4 4.e5 b6 5.a3 Bxc3+ 6.bxc3 Qd7 7.Qg4 f5 8.Qg3 Ba6 9.Bxa6 Nxa6 10.Ne2 O-O-O 11.a4 Kb7 12.O-O Qf7 13.c4 Ne7 14.Bg5 dxc4 15.Qc3 Nd5 16.Qxc4 Ra8 17.Bd2 f4 18.Ra3 g5 19.a5 c6 20.axb6 axb6 21.Qb3 Nac7 22.c4 Rxa3 23.Qxa3 Ra8 24.Qb3 Ne7 25.Nc3 Qf5 26.Qb4 Nc8 27.Na4 f3 28.Nc5+ Kb8 29.Nd7+ Kb7 30.Qb3 Qg4 31.Nc5+ Kb8 32.g3 Qxd4 33.Be3 Qa1 {Would you capture Black's queen? 34.Rxa1?? Rxa1+ and every interposition is useless: 35.Bc1 Rxc1+ 36.Qd1 Rxd1#. [%cal Rf1a1,Ra8a1]} 34.Rb1 {Fischer moved the rook four squares to the left instead, and won.} Ra3 35.Nd7+ Kb7 36.Qd1 Qa2 37.Nxb6 Nxb6 38.Rxb6+ Kc8 39.Qxf3 Qxc4 40.Qf8+ Kd7 41.Qxa3
```

Against Weinstein in the US Championship of 1960/61, Fischer took a pawn with his queen, and the reader is asked why Black could not take the queen with his rook. The answer is that a rook check would follow, the knight would have to take, and rook takes knight would be mate: "The Black Rook could not leave the back rank." Weinstein, realising that he was "busted", resigned.

```chess
caption: Fischer vs Weinstein, US Championship 1960/61 (round 1). The final position: Black resigned after 33.Qxh6.
start: 65
1.e4 e6 2.d4 d5 3.Nc3 Bb4 4.e5 Ne7 5.a3 Bxc3+ 6.bxc3 c5 7.a4 Nbc6 8.Nf3 Qa5 9.Qd2 Bd7 10.Bd3 c4 11.Be2 O-O-O 12.Ba3 f6 13.O-O Nf5 14.Rfe1 Be8 15.g4 Nfe7 16.Bf1 Bd7 17.Bh3 h6 18.Bd6 Rdf8 19.Rab1 Rf7 20.exf6 gxf6 21.Bg3 Ng6 22.Rb5 Qa6 23.Reb1 b6 24.Qc1 Qxa4 25.R5b2 Qa3 26.Qe3 Kb7 27.Nh4 Nxh4 28.Bxh4 e5 29.dxe5 fxe5 30.Rxb6+ Ka8 31.R6b5 Be6 32.Bg3 e4 33.Qxh6 {Fischer has just taken a pawn with his queen. Why can't Black take the queen with the h8-rook? 33...Rxh6 34.Rb8+ Nxb8 35.Rxb8# - the black rook can't leave the back rank. The queen also attacks the rook on h8 and the bishop on e6, so Weinstein resigned. [%cal Rb5b8,Gh6h8,Gh6e6] [%csl Ra8]}
```

His game against Seidman in the same championship shows the defender's side. "I have to be careful not to think my King is safe," Fischer writes. Grabbing a pawn would have allowed a back-rank mate, since his king's only flight square was covered by Black's other rook, and so he made luft instead.

```chess
caption: Fischer vs Seidman, US Championship 1960/61 (round 6). Fischer: "I have to be careful not to think my King is safe."
start: 50
1.e4 e5 2.Nf3 Nc6 3.Bb5 a6 4.Ba4 Nf6 5.O-O Be7 6.Re1 b5 7.Bb3 O-O 8.c3 d5 9.exd5 e4 10.dxc6 exf3 11.Qxf3 Bg4 12.Qg3 Bd6 13.f4 g5 14.d4 Kh8 15.Re5 gxf4 16.Bxf4 Nh5 17.Rxh5 Bxh5 18.Nd2 Re8 19.Rf1 Re2 20.Bd1 Rxd2 21.Bxh5 f6 22.Re1 Bxf4 23.Qxf4 Rxb2 24.Re8+ Qxe8 25.Bxe8 Rxe8 {White to move. Grabbing the c7-pawn (arrow 1) loses at once: 26.Qxc7?? Re1# (arrow 2). The queen no longer guards f1, and the flight square f2 (arrow 3) is covered by the other rook on b2. [%cal Gf4c7,Re8e1,Bg1f2] [%csl Rf2]} 26.h3 {Luft: the king now has h2, which the g2-pawn shields from the b2-rook, so ...Re1+ would only be a check.} b4 27.cxb4 Rxb4 28.Qxf6+ Kg8 29.Qg5+ Kh8 30.Qf4 Ra4 31.Qf7 Rg8 32.Qxc7 Rxa2 33.Qe5+ Rg7 34.g4 h6 35.Qb8+ Rg8 36.c7
```

## 4. Back-Rank Defences and Variations (Chapter 3)

The simplest defence against the back-rank mate is to give the king **luft**, or "air", in advance, by pushing a pawn in front of the king (h6, or h3 for White) to make a flight square. Fischer shows positions in which advancing the pawn is the only defence, because exchanging rooks loses and moving the other rook lets the attacker mate.

```chess
fen: 6k1/5pp1/7p/8/8/8/5PPP/4R1K1 w - - 0 1
caption: With luft the same check is harmless: the pawn on h6 gives the king h7.
1.Re8+ Kh7 {The king walks out.}
```

A second defence lies in choosing the right recapture. When a defender is taken with check, the defender should recapture with the piece that keeps the back rank covered. In one frame, if White plays queen takes queen, "Recapture with the Bishop would enable White's Rook to mate", so the rook has to recapture. The attacker, for his part, sometimes finds that "power does not work directly, but is effective only if the combination is preceded by a move that eliminates a back-rank defender". A capture or sacrifice first removes the guard, and the back-rank mate follows. Rooks that do not protect each other on the back rank, so-called disconnected rooks, are a standing weakness.

The same pattern also works sideways, along a file at the edge of the board, when the king stands on the edge hemmed in by its own pieces and is checked along the file. Fischer's example comes from his game against Pilnik at Santiago in 1959. Queen takes knight with check, the king takes the queen, and the rook moves one square across to give mate.

```chess
caption: Fischer vs Pilnik, Santiago 1959 (round 12): a sideways back-rank mate. Pilnik resigned after 33.Qxh7+.
start: 65
1.e4 c5 2.Nf3 Nc6 3.d4 cxd4 4.Nxd4 Nf6 5.Nc3 d6 6.Bc4 e6 7.Bb3 Be7 8.O-O O-O 9.Be3 Bd7 10.f4 Nxd4 11.Bxd4 Bc6 12.Qe2 Qa5 13.f5 e5 14.Bf2 Bd8 15.Rad1 Bb6 16.g4 h6 17.h4 Nh7 18.Rd3 Kh8 19.g5 Bd4 20.Kh2 Bb5 21.Nxb5 Qxb5 22.c3 Bxf2 23.Rxf2 Qb6 24.Rg2 d5 25.Bxd5 Rad8 26.Qh5 g6 27.Qxh6 Rxd5 28.exd5 e4 29.Rdg3 Qd6 30.h5 Rg8 31.hxg6 fxg6 32.f6 Qxd5 33.Qxh7+ {Queen takes knight with check. 33...Kxh7 34.Rh3# - the rook moves one square to the right and mates along the h-file; g7 is covered by the f6-pawn. [%cal Gg3h3] [%csl Rh7]}
```

## 5. Displacing Defenders (Chapter 4)

The fourth chapter deals with defenders that stand in the way. "Sometimes a key defensive piece will hinder your attempt to force checkmate. In such situations you may be able to mate after driving that piece away." One way is to draw a defender away, forcing a guard to capture or to move, usually by means of a check, so that it no longer covers the mating square. The defence is the mirror image of the attack, as one frame puts it: "Black must not allow his Knight to be drawn away." Another way is to drive the king itself, with checks that force it off a key square, ideally into the corner, where it is smothered by its own pieces. But "driving away the King does not work" if the king gains a new escape square.

Fischer's example comes from his game as Black against Seidman in the US Championship of 1957/58. White would have liked to take Fischer's bishop and go two pawns up. But after rook takes bishop, rook takes rook and the queen's recapture, Black plays queen takes pawn with check, "driving the King into the corner", and then mates with a queen check on the back rank. Seidman saw this and played 25.c3 instead.

```chess
fen: 2r1r3/2q1bp1k/3p1p1p/3P1P2/1p2R3/8/PPP1Q1PP/1K2R3 w - - 0 25
caption: Seidman vs Fischer, US Championship 1957/58 (round 2), after 24...Kh7. The game went 25.c3 (and was drawn); this line is Fischer's explanation of why White couldn't take the bishop.
start: 0
{Taking the bishop looks like it wins two pawns...} 25.Rxe7? Rxe7 26.Qxe7 Qxc2+ {Queen takes pawn with check, driving the king into the corner.} 27.Ka1 Qc1+ 28.Rxc1 Rxc1# {The queen check on the back rank decides.}
```

## 6. Attacks on the Enemy Pawn Cover (Chapter 5)

The last chapter opens with a warning about appearances: "Sometimes your opponent's King appears completely secure with his own pieces surrounding him on all sides, when in fact he can easily be mated by a sacrifice that breaks up his defense." Every theme in the chapter is a sacrifice that demolishes the pawns in front of the king, usually queen takes pawn with check.

```chess
fen: 1n4rk/pp4pp/8/4Q3/8/8/1B4PP/5RK1 w - - 0 1
caption: A pawn-cover sacrifice with all the elements present: queen takes pawn with check, the bishop stops the king recapturing, the rook has an open file.
start: 0
{[%cal Re5g7,Gf1f8,Bb2g7]} 1.Qxg7+! Rxg7 {Forced, and now the rook is pinned by the bishop.} 2.Rf8# {The pinned rook can't come back to g8. [%cal Bb2h8]}
```

In this position 1.Qxg7+! cannot be met by the king's capture, because the bishop guards g7, so 1...Rxg7 is forced. But now the rook is pinned to its king along the long diagonal, and after 2.Rf8# it cannot come back to g8 to block.

Fischer insists that "You must be certain all of the elements in the combination are present", for otherwise the sacrifice simply throws material away, and he gives many near misses. Without the bishop, the king just takes the queen. If the defender has a flight square, or a bishop that can interpose, or if the attacking rook cannot reach the right file, the sacrifice fails. The key feature is that the attacker can reach "the vertical file leading to Black's King with one of his heavy pieces".

The chapter ends with what Fischer calls an "extremely difficult combination", from his game against Sherwin in the US Championship of 1957/58. Fischer played rook takes pawn. When Sherwin checked on the back rank, Fischer could have interposed his rook with a discovered check from his bishop. Instead, he writes, "I interposed my Queen!", which left Black facing mate. Every defence lost. Taking the queen allowed rook takes rook with a discovered check from the bishop, and taking the bishop allowed rook takes rook with check followed by pawn takes queen. Sherwin made luft, and Fischer played queen takes rook, winning a rook. Black soon resigned.

```chess
caption: Fischer vs Sherwin, US Championship 1957/58, New York (round 7): Fischer's "extremely difficult combination".
start: 59
1.e4 c5 2.Nf3 d6 3.d4 cxd4 4.Nxd4 Nf6 5.Nc3 a6 6.Bc4 e6 7.O-O b5 8.Bb3 b4 9.Nb1 Bd7 10.Be3 Nc6 11.f3 Be7 12.c3 bxc3 13.Nxc6 Bxc6 14.Nxc3 O-O 15.Rc1 Qb8 16.Nd5 exd5 17.Rxc6 dxe4 18.fxe4 Qb5 19.Rb6 Qe5 20.Bd4 Qg5 21.Qf3 Nd7 22.Rb7 Ne5 23.Qe2 Bf6 24.Kh1 a5 25.Bd5 Rac8 26.Bc3 a4 27.Ra7 Ng4 28.Rxa4 Bxc3 29.bxc3 Rxc3 30.Rxf7 {Rook takes pawn! If 30...Rxf7, the rook is pinned by the bishop and 31.Ra8+ mates in three (31...Rc8 32.Rxc8+ Qd8 33.Rxd8#). [%cal Gd5g8,Ga4a8]} Rc1+ {Sherwin checks on the back rank. 31.Rf1 would interpose with a discovered check from the bishop, but Fischer had something better.} 31.Qf1 {'I interposed my Queen!' Now Rxf8 is mate. 31...Rxf1 allows 32.Rxf1 with a discovered check from the bishop. [%cal Rf7f8,Gd5g8]} h5 {Sherwin makes an escape square for his king next to his queen.} 32.Qxc1 {Queen takes rook: White is a rook up, and Black soon resigned.} Qh4 33.Rxf8+ Kh7 34.h3 Qg3 35.hxg4 h4 36.Be6
```

## 7. The Patterns at a Glance

The patterns can be compared on what makes each one work and how it is defended.

| Pattern                 | What makes it work | Defence                                         |
| ----------------------- | --- | ----------------------------------------------- |
| Back-rank mate          | King hemmed in by its own pawns; open file to the back rank | Luft; keep a piece guarding the back rank       |
| Counting power          | More attackers than defenders of the mating square (only checking pieces count) | Add a defender; trade off an attacker           |
| Removing a defender     | Capture or sacrifice takes off the back-rank guard first | Recapture with the right piece                  |
| Drawing away            | A check or threat forces a guard off its post | Don't let key defenders be lured away           |
| Driving the king        | Checks force the king into the corner | Keep flight squares; don't walk into the corner |
| Pawn-cover sacrifice    | Queen takes pawn with check, the recapture is impossible or creates a pin, and a heavy piece reaches the file | Check every element; keep pieces near the king  |
| Sideways back-rank mate | The same pattern on an edge file | Same as the back-rank mate                      |

## 8. Assessment

*Mine.*

The book works because it is narrow. It takes one theme, mating combinations, mostly on the back rank, and drills it from many angles with active answers, which is exactly how pattern recognition is built. It is the best argument in the chess literature for programmed instruction: after a few hundred frames, the combination of a back rank, no luft and a rook on an open file jumps off the board.

Fischer's count of "power" is a real tool and not just a teaching device. If one counts the attackers and defenders of the key square, remembering that only checking pieces count, one can often tell in seconds whether a combination works without calculating every line.

The defender's half of the book matters as much as the attacker's. Half the frames ask why a mate fails, whether because of a useful interposition, a flight square, a pinned attacker or an unnoticed bishop. "Let not him that girdeth on his harness boast himself as he that putteth it off" (1 Kgs 20:11): many games are lost by attacking too soon, and Fischer keeps warning against the assumption that one's own king is safe.

The book has its limits. It is not a complete course, with nothing on openings, strategy or endgames beyond mates, and it uses descriptive phrases such as "Rook-takes-Rook" in place of notation. It is best paired with Seirawan for principles and Chernev for whole games (see [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]]). On a personal note, the book shows Fischer at his best, as a clear and generous teacher who uses his own games, near mistakes included, as lessons. It is a different picture from that of his troubled later years.

## Related

- [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]]
- [[Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion]]
- [[Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue]]
- [[The Mathematics of Chess: Zermelo, Shannon, Eight Queens and the Knight's Tour]]
