---
id: M-0362
date: 2026-07-18
title: "Chess Tactics and Opening Traps: Pins, Forks and Discoveries"
tags: [chess, tactics]
summary: "Seirawan's first principle of chess is force, and this note begins with the point values of the pieces and their limits. It then explains the basic tactics, the pin, the fork and the discovered attack, along with the skewer, deflection, overloading and the in-between move. The classic opening traps are grouped by type, against the weak f7 and f2 pawns, against undefended pieces and against the king's cover, with Seirawan's and Chernev's warnings against playing for traps."
source: "Yasser Seirawan with Jeremy Silman, Play Winning Chess (Microsoft Press/Tempus, 1990), ch. 2 'The First Principle: Force'; Irving Chernev, Logical Chess: Move by Move (Batsford algebraic ed., 1998; first pub. 1957), Introduction; Bobby Fischer, Stuart Margulies and Donn Mosenfelder, Bobby Fischer Teaches Chess (Bantam, 1972), Introduction; Scripture KJV"
aliases: [Chess Tactics, Pin, Fork, Discovered Attack, Skewer, Scholar's Mate, Legall's Mate, Fool's Mate, Opening Traps]
---

> "Surely in vain the net is spread in the sight of any bird." (Proverbs 1:17)

> "He made a pit, and digged it, and is fallen into the ditch which he made." (Psalm 7:15)

> "For which of you, intending to build a tower, sitteth not down first, and counteth the cost?" (Luke 14:28)

Yasser Seirawan's first principle of chess is **force**, by which he means having more fighting material than the opponent, either overall or in one part of the board. There are two ways to get it. One is to mass your pieces where the enemy's are not, and the other is to win his pieces outright. The second is what **tactics** are for. They are short forcing sequences, such as pins, forks and discoveries, that win material because the opponent cannot answer two threats at once. **Traps** are tactics that lie in wait for the opponent to blunder into them. This note sets out the values of the pieces, the basic tactics, and the classic opening traps, together with the warnings that Seirawan and Irving Chernev give against relying on them.

## 1. Counting Force: The Point Values

Force is measured by the conventional values of the pieces, which Seirawan gives in a table.

| Piece  | Points                             |
| ------ | ---------------------------------- |
| Pawn   | 1                                  |
| Knight | 3                                  |
| Bishop | 3                                  |
| Rook   | 5                                  |
| Queen  | 9                                  |
| King   | Infinite: losing it loses the game |

Knights and bishops are called **minor pieces**, and rooks and queens **major pieces**. The values help in judging the typical imbalances that arise in play, and Seirawan gives several examples. A queen (9) against two rooks (10) favours the rooks. A knight (3) against three pawns (3) is even. A rook and pawn (6) against a bishop and knight (6) is even on points, but the two minor pieces are usually better, "especially when many other pieces are on the board", because they are more active. A rook (5) against a bishop and two pawns (5) is about equal.

The numbers are not the whole story. They are "a guide, but use your own eyes as well", and Seirawan shows one position in which three pawns beat a minor piece and another in which the piece crushes them. Blind counting he calls the "numbers racket". His cautionary tale is Grandmaster David Janowski (1868–1927), who loved the bishop pair so much that his opponents learned to offer it to him at a price. Frank Marshall said that Janowski "could follow the wrong path with more determination than any man I met", and Americans took to calling the two bishops "the two Jans". The lesson is to prefer principles to preferences.

## 2. The Pin

A **pin** occurs when a piece cannot move, or should not, because moving would expose a more valuable piece behind it. In a relative pin the pinned piece can legally move, but something behind it will be lost. After 1.e4 e5 2.Nf3 d6 3.Nc3 Bg4, the knight on f3 is pinned to the queen on d1. If White plays 4.d4? exd4 5.Nxd4??, then 5...Bxd1 wins the queen. Better is 4.h3, "putting the question" to the bishop, and after 4...Bxf3 5.Qxf3 the exchange ends the pin.

```chess
caption: A relative pin. After 3...Bg4 the f3-knight can legally move, but the queen behind it would fall, as 5.Nxd4?? shows.
start: 6
1.e4 e5 2.Nf3 d6 3.Nc3 Bg4 {The bishop pins the f3-knight to the queen on d1. Better now is 4.h3, putting the question to the bishop. [%cal Rg4d1] [%csl Yf3]} 4.d4 exd4 5.Nxd4?? {The pinned knight moves... [%cal Rg4d1]} Bxd1 {...and the queen is gone.}
```

In an absolute pin the piece is pinned against the king, so it cannot legally move at all. This is the strongest kind of pin, and the pinned piece is a sitting duck: attack it again, often with a pawn, and it falls. The queen herself can be caught this way. After 1.e4 d5 2.exd5 Qxd5 3.Nc3, which attacks the queen, the worst retreat is 3...Qc6??, because 4.Bb5 pins the queen to the king along the line b5–c6–d7–e8. The queen (9) is lost for a bishop (3), "a gain of 6 points!"

```chess
caption: An absolute pin: after 4.Bb5 the queen can't leave the b5–e8 diagonal without exposing her king.
1.e4 d5 2.exd5 Qxd5 3.Nc3 {The knight hits the queen, so she has to move.} Qc6?? 4.Bb5 {The queen is pinned to the king: 9 points for 3. [%cal Rb5e8] [%csl Rc6]}
```

Pins also punish greed. Seirawan shows an endgame in which Black has a rook against White's bishop and pawn and should simply activate his king and rook. Instead he grabs a pawn with ...Rxd5??, and Bb3 pins the rook to his king and wins it. His moral is that when someone offers you a free pawn, you should "study the board carefully to figure out what trick he has in mind."

## 3. The Fork

A **fork**, or double attack, is a single piece attacking two or more enemy pieces at once, so that the opponent can save only one of them. Any piece can fork. The queen is the best at it, since she attacks in eight directions, and a pawn forking two pieces is the cheapest. But the knight is so good at forking that Seirawan nicknames it "Mr. Fork". Because it jumps, its attack cannot be blocked, and its odd L-shaped move lets it attack pieces that do not stand on a common line. The classic case is a royal fork, in which a knight checks the king while attacking the queen or a rook. The king must move, and the queen or rook is lost for a knight.

```chess
fen: r3k2r/1p3ppp/8/1N6/8/8/5PPP/6K1 w - - 0 1
caption: A knight fork: Nc7+ checks the king and attacks the rook at the same time.
start: 1
1.Nc7+ {Check, and the rook on a8 is attacked too. [%cal Rc7e8,Rc7a8]} Kd7 2.Nxa8 {The king had to move, so the rook falls.}
```

Beginners who suffer this, Seirawan says, often start to fear knights and swap them off at any price.

## 4. Discovered Attacks and Other Tactics

In a **discovered attack** one piece moves out of the way and uncovers an attack by a piece standing behind it. Since the moving piece can make a threat of its own, two threats arise at once. When the uncovered attack is on the king, it is a discovered check. When the moving piece and the uncovered piece both give check, it is a double check. No block or capture can stop both checks, so the king must move, and if it cannot, it is mate. Chernev's games use this several times.

Seirawan's beginner chapter stops there, but every tactics book adds a few other standard devices. The **skewer** is the reverse of a pin: a valuable piece in front is attacked, moves away, and the piece behind it is taken, the classic case being a rook that checks a king with the queen behind it on the same line. Removing the defender, or deflection, means capturing or luring away the piece that guards a key square; Fischer's book calls this "displacing defenders". A decoy forces an enemy piece onto a fatal square, often by means of a sacrifice. Overloading exploits a defender that has two jobs and cannot do both. Finally, the in-between move (*zwischenzug*) replaces the expected recapture with a forcing move, a check or a bigger threat, after which the recapture follows. Chernev flags several of these as "a fine 'in-between' move".

## 5. Playing for Traps (Don't)

Seirawan is blunt on this point: "Don't play for traps!" Every move should improve your position whatever the opponent does. One should never play a move that leaves only two outcomes, in which either "Your opponent doesn't see your trap and loses horribly", or "He sees your trap and counters in such a way that your position falls apart."

Chernev makes the deeper point in his introduction: "The master does not search for combinations. He creates the conditions that make it possible for them to appear!" Tactics grow out of good positions, with sound development, control of the centre, open lines and a safe king. With that warning given, Seirawan sorts the traps into three types: those aimed at weak pawns, those aimed at undefended pieces, and those that batter the king's bodyguards.

## 6. Trap Type 1: The Weak f7 and f2 Pawns

In the opening the f7-pawn, or f2 for White, is protected only by the king, while the pawns in front of it on d7 and e7 are protected by several pieces. That makes it the natural target. The simplest example is Scholar's mate, 1.e4 e5 2.Bc4 Nc6 3.Qh5 Nf6?? 4.Qxf7#, in which the queen and bishop combine on f7.

```chess
caption: Scholar's mate. Queen and bishop combine against f7, which only the king defends.
1.e4 e5 2.Bc4 Nc6 3.Qh5 {Threatening Qxf7#. The right defence is 3...g6. [%cal Rh5f7,Rc4f7] [%csl Yf7]} Nf6?? 4.Qxf7#
```

The defence is 3...g6, not ...Nf6, and if White persists with 4.Qf3, threatening f7 again, 4...Nf6 blocks. Seirawan will not recommend Scholar's mate. Against an opponent who sees it, as most will, the queen has come out too early and will lose time running from Black's developing pieces, which offends against his second principle, time.

Legall's mate is subtler. After 1.e4 e5 2.Nf3 d6 3.Bc4 Bg4, pinning the f3-knight, 4.Nc3 g6? allows 5.Nxe5!!, and as Seirawan writes, "White seems to have gone berserk!" But the pin is fake. If 5...Bxd1?, then 6.Bxf7+ Ke7 7.Nd5# follows. In the final mating net the d5-knight gives check, d7 is covered by the e5-knight, e6 and e8 by the f7-bishop, and f6 by the d5-knight, while d8 and f8 are blocked by Black's own queen and bishop.

```chess
caption: Legall's mate. The 'pin' on f3 is only relative, so White breaks it and mates.
1.e4 e5 2.Nf3 d6 3.Bc4 Bg4 {The bishop pins the f3-knight to the queen. [%cal Rg4d1]} 4.Nc3 g6? 5.Nxe5!! {White seems to have gone berserk! 5...dxe5 6.Qxg4 only loses a pawn. [%cal Gc4f7,Ge5f7]} Bxd1? {Black eats the queen...} 6.Bxf7+ Ke7 7.Nd5# {...and gets heartburn. The e5-knight covers d7, the bishop covers e6 and e8. [%cal Gd5e7,Ge5d7,Gf7e6]}
```

Black's best course after 5.Nxe5 is to "limit his losses" with 5...dxe5 6.Qxg4, remaining just a pawn down. Taking the queen is fatal: "Black ate too much and got heartburn." The lesson is that a pin of a knight against the queen is only a relative pin, and if the knight's move creates a bigger threat, the pin does not hold.

## 7. Trap Type 2: Undefended Pieces

The second type of trap exploits a piece that nobody is guarding. In the Excommunicated Bishop, the game goes 1.e4 e5 2.Nf3 Nc6 3.Bc4 d6 4.Nc3 Bg4 5.O-O. Legall's 5.Nxe5 would not work in this position, because 5...Nxe5 both stops the mate and defends the g4-bishop. Black now plays 5...Nge7??, when 5...Nf6 was better because it defends g4. White replies 6.Bxf7+! Kxf7 7.Ng5+. The knight gives check and at the same time uncovers the queen's attack on the undefended bishop down the d1–g4 diagonal, "a perfect example of a discovered attack". After 7...Ke8 8.Qxg4 White is a pawn up.

```chess
caption: The Excommunicated Bishop: a discovered attack on an undefended piece.
start: 13
1.e4 e5 2.Nf3 Nc6 3.Bc4 d6 4.Nc3 Bg4 5.O-O {Legall's 5.Nxe5 wouldn't work here: 5...Nxe5 stops the mate and guards g4.} Nge7?? {5...Nf6 was needed, defending the bishop.} 6.Bxf7+ Kxf7 7.Ng5+ {The knight checks and uncovers the queen's attack on the undefended g4-bishop. [%cal Rg5f7,Gd1g4] [%csl Rg4]} Ke8 8.Qxg4 {White is a pawn up.}
```

The Queen That Never Came Home works the same way. After 1.e4 d5 2.exd5 Qxd5 3.Nc3 Qd8 4.d4 e6 5.Bd3, Black plays 5...Qxd4??, thinking that White has overlooked a pawn. Then 6.Bb5+! gives check with the bishop and uncovers the d1-queen's attack on d4. Black is in check and so cannot save his queen. Nor does 6...Nc6 help, because after 7.Qxd4 the knight is pinned to the king and cannot recapture.

```chess
caption: The Queen That Never Came Home: snatching a pawn with the queen meets a discovered attack.
start: 11
1.e4 d5 2.exd5 Qxd5 3.Nc3 Qd8 4.d4 e6 5.Bd3 Qxd4?? {Black thinks White has overlooked a pawn.} 6.Bb5+ {Check, and the d1-queen now attacks d4. [%cal Rb5e8,Gd1d4] [%csl Rd4]} Nc6 7.Qxd4 {The c6-knight is pinned, so it can't recapture.}
```

The lesson is to be very careful about snatching pawns with the queen in the opening, or she can be "caught dipping her hand into the cookie jar".

## 8. Trap Type 3: The Battering Ram

The third type of trap breaks open the king's cover. The fastest mate possible is Fool's mate. Seirawan's version arises from the Bird Opening: 1.f4 e5 2.g4?? Qh4#. In his words, "For no reason whatsoever White has opened up his own King to attack on the e1–h4 diagonal." The better-known version is 1.f3 e5 2.g4?? Qh4#.

```chess
caption: Fool's mate (Seirawan's version, from the Bird Opening).
1.f4 e5 2.g4?? {For no reason whatsoever White opens up his own king.} Qh4# {[%cal Rh4e1]}
```

The From's Gambit trap begins 1.f4 e5 2.fxe5 d6 3.exd6 Bxd6. Black has given a pawn for development, which is what a **gambit** is. White should now play 4.Nf3, which develops a piece and stops ...Qh4+. Instead 4.Nc3?? allows 4...Qh4+ 5.g3 (forced) Qxg3+!! 6.hxg3 Bxg3#. The bishop mates along the g3–e1 diagonal, and every escape square is either covered, as f2 is, or blocked by White's own pieces.

```chess
caption: The From's Gambit trap. Black gives a pawn for development, and 4.Nc3?? walks into mate.
1.f4 e5 2.fxe5 d6 3.exd6 Bxd6 4.Nc3?? {4.Nf3 was needed, developing and stopping ...Qh4+. [%cal Rd8h4]} Qh4+ 5.g3 Qxg3+!! 6.hxg3 Bxg3# {[%cal Rg3e1]}
```

The lesson, as Seirawan puts it, is that "the King is not safe in his starting position", so one should castle early.

The last example is what Seirawan calls a cheap check, the smothered mate in the Caro-Kann: 1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Nxe4 Nd7 5.Qe2 Ngf6?? 6.Nd6#. The knight cannot be taken because the e7-pawn is pinned by the queen down the e-file, and the king is hemmed in by its own pieces, which is what makes it a **smothered mate**.

```chess
caption: The Caro-Kann trap: a smothered mate on d6. Seirawan calls 5.Qe2 a 'cheap check': if Black sees it, the queen is just badly placed.
1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Nxe4 Nd7 5.Qe2 {Hoping for 5...Ngf6??. After 5...Ndf6 White's queen blocks the f1-bishop and has left d4. [%cal Ge4d6]} Ngf6?? 6.Nd6# {The e7-pawn is pinned by the queen, and the king is boxed in by its own pieces. [%cal Gd6e8,Ge2e7]}
```

The trap is cheap because if Black sees it and plays 5...Ndf6, White's 5.Qe2 is simply a bad move. It has taken a defender away from d4 and blocked the f1-bishop. Seirawan's moral is one of the best in the book: "Never make a move with the thought, 'I hope he doesn't see it.'"

## 9. The Traps at a Glance

The traps can be compared on the moves, the tactic involved and the lesson each teaches.

| Trap                       | Moves | Tactic                     | Lesson |
| -------------------------- | --- | -------------------------- | --- |
| Scholar's mate             | 1.e4 e5 2.Bc4 Nc6 3.Qh5 Nf6?? 4.Qxf7# | Attack on f7               | Defend f7; don't bring the queen out early |
| Legall's mate              | 1.e4 e5 2.Nf3 d6 3.Bc4 Bg4 4.Nc3 g6? 5.Nxe5!! Bxd1? 6.Bxf7+ Ke7 7.Nd5# | Breaking a relative pin    | A pin on a knight can be ignored if the threat is bigger |
| Excommunicated Bishop      | ...5.O-O Nge7?? 6.Bxf7+ Kxf7 7.Ng5+ Ke8 8.Qxg4 | Discovered attack          | Don't leave pieces undefended |
| Queen That Never Came Home | ...5.Bd3 Qxd4?? 6.Bb5+ | Discovered attack plus pin | Don't grab pawns with the queen |
| Fool's mate                | 1.f4 e5 2.g4?? Qh4# | Open diagonal to the king  | Don't weaken the king's pawns |
| From's Gambit trap         | 1.f4 e5 2.fxe5 d6 3.exd6 Bxd6 4.Nc3?? Qh4+ 5.g3 Qxg3+ 6.hxg3 Bxg3# | Queen sacrifice            | Develop with tempo; block threats |
| Caro-Kann smothered mate   | 1.e4 c6 2.d4 d5 3.Nc3 dxe4 4.Nxe4 Nd7 5.Qe2 Ngf6?? 6.Nd6# | Pin plus smothered mate    | Don't play "hope chess" |

## 10. Assessment

*Mine.*

The real lesson of these traps is calculation, not memorisation. Every one of them works because one side did not look, whether at f7, at an undefended bishop or at what a check uncovers. The habit to build is a blunder check before every move: what does my move leave hanging, what checks and captures does my opponent have, and what is he threatening? One should count the cost before building the tower (Luke 14:28).

Chernev's remark is the key one. Tactics are not separate from strategy, because a well-developed position produces combinations. The beginner hunts for tricks, while the master builds the conditions and the tricks appear.

Greed is the common thread. Black takes the queen in Legall's mate, the queen takes the d4-pawn, the rook takes d5, and each time the player who grabs is caught: "he made a pit... and is fallen into the ditch which he made" (Ps 7:15). And "in vain the net is spread in the sight of any bird" (Prov 1:17), since a trap only works on someone who is not watching.

Seirawan's moral is a good one off the board too. Hope chess, making a move in the hope that the opponent will not see its flaw, is the chess version of acting on what you hope no one will notice. The honest move, one that is good even if the opponent sees everything, is almost always the better move.

## Related

- [[Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion]]
- [[Bobby Fischer's Checkmate Patterns: Back-Rank Mates, Displacing Defenders and Pawn Cover]]
- [[Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue]]
- [[The Mathematics of Chess: Zermelo, Shannon, Eight Queens and the Knight's Tour]]
