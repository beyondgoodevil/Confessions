---
id: M-0208
date: 2025-11-05
title: "Elementary Chess Endgames: Mating the Lone King, Opposition and Underpromotion"
tags: [chess, endgames]
summary: "The basic endgames every player needs, chiefly from Yasser Seirawan's Play Winning Chess. In the endgame the king becomes a fighting piece, and the lone king is mated with queen or rook by shrinking its box and using the face-off of the kings. King and pawn endings turn on the opposition and the rule of the square, and underpromotion to a rook or knight sometimes beats promoting to a queen."
source: "Yasser Seirawan with Jeremy Silman, Play Winning Chess (Microsoft Press/Tempus, 1990), ch. 2 'The First Principle: Force' (sections 'The King Plays in the Endgame', 'Material Advantage in the Endgame', 'When Less Is More'); king-and-pawn endings (opposition, rule of the square) supplemented from standard endgame theory, with the example lines worked out here; Scripture KJV"
aliases: [Chess Endgames, King and Queen vs King, King and Rook vs King, Opposition, Rule of the Square, Underpromotion, Box Method]
---

> "Better is the end of a thing than the beginning thereof." (Ecclesiastes 7:8)

> "But he that shall endure unto the end, the same shall be saved." (Matthew 24:13)

> "Let us not be weary in well doing: for in due season we shall reap, if we faint not." (Galatians 6:9)

Yasser Seirawan's reason for studying the endgame is a simple one: "It's no use playing a good opening and gaining a material advantage in the middlegame if you don't know how to win from there!" The endgame has its own rules. The king becomes a fighting piece, a few basic mates have to be known by heart, and when only kings and pawns are left everything turns on the **opposition** and on counting squares. This note works through those rules, from the mates of the lone king to underpromotion.

All diagrams have White at the bottom. Yellow squares show the last move or the area being discussed, and a red square marks a king in check or trapped.

## 1. The King Comes Out

In the opening and the middlegame the king is, in Seirawan's words, "for the most part a liability", hidden behind its pawns after castling. In the endgame most of the pieces have gone, and "once the board has been cleared of King-eating piranhas, his majesty can safely take a stroll". The king then becomes "a fighting piece of great power". The rule that follows is to bring the king into play as soon as it is safe to do so, and it is "particularly safe when only pawns are left".

Two techniques matter more than any others at this stage, king and queen against king and king and rook against king. With these alone, Seirawan says, you "should be able to win almost every game if you are ahead by a Rook or more". They come up all the time, and they should be practised until they are automatic.

## 2. King and Queen against King: The Box Method

Two facts govern this ending. The queen cannot mate on her own, so the king has to walk over and help, and mate is possible only at the edge of the board. Seirawan's method follows from them. The queen traps the enemy king in a box, and then makes the box smaller with quiet moves, never with pointless checks. Once the king is pinned to the edge, the attacker brings his own king across and mates. It is not the fastest method, but it is the easiest.

```chess
fen: 8/8/3k4/8/8/8/8/KQ6 w - - 0 1
caption: King and queen against king by the box method: shrink the box with quiet queen moves, then bring the king.
start: 1
1.Qb5 {The queen cuts off the fifth rank and the b-file: the king is boxed in on files c–h, ranks 6–8. [%csl Yc6,Yc7,Yc8,Yd6,Yd7,Yd8,Ye6,Ye7,Ye8,Yf6,Yf7,Yf8,Yg6,Yg7,Yg8,Yh6,Yh7,Yh8]} Ke6 2.Qc5 {Not 2.Qc6+?, which lets the king out with 2...Ke5. No useless checks.} Kf6 3.Qd5 Kg6 4.Qe5 Kf7 5.Qd6 Kg7 6.Qe6 Kh7 7.Qg4 {The king is stuck on h6, h7 and h8. Now the white king walks over. [%cal Ba1f6] [%csl Yh6,Yh7,Yh8]} Kh6 8.Kb2 Kh7 9.Kc3 Kh8 {Careful: 10.Qg6?? here would be stalemate. [%cal Rg4g6]} 10.Kd4 Kh7 11.Ke5 Kh8 12.Kf6 Kh7 13.Qg7# {The queen, protected by the king, covers every flight square.}
```

The line is Seirawan's, though the starting position, with the white king on a1, is my reconstruction. In the first phase, 1.Qb5 Ke6 2.Qc5 Kf6 3.Qd5 Kg6 4.Qe5 Kf7 5.Qd6 Kg7 6.Qe6 Kh7 7.Qg4, each queen move takes away a rank or a file. Seirawan points out that White "does not lose track of his goals by uselessly checking". The check 2.Qc6+?, for example, would let the king out with 2...Ke5. If Black tries 4...Kh6, then 5.Qg3 traps the king on the h-file at once. In the second phase the white king walks across while the black king shuffles in its corner: 7...Kh6 8.Kb2 Kh7 9.Kc3 Kh8 10.Kd4 Kh7 11.Ke5 Kh8 12.Kf6 Kh7 13.Qg7#.

```chess
fen: 7k/8/8/8/6Q1/2K5/8/8 w - - 0 10
caption: The trap to avoid. Black isn't in check but has no legal move, so it's a draw.
{With the king on h8, 10.Qg6?? throws the win away.} 10.Qg6?? {Stalemate: g8, g7 and h7 are all covered. [%csl Rg8,Rg7,Rh7]}
```

The danger in this ending is stalemate. When the box becomes very small, the attacker must always check that the defending king still has a move.

## 3. King and Rook against King

The rook is weaker than the queen, so the king has to do more of the work. Seirawan gives a principle for each side. White should bring his king as close as possible to the black king, one square apart, and only then use the rook. Black should keep his king in the middle of the board, where mate is impossible. The key position is what Seirawan calls the "face-off" and other books call the opposition: the two kings stand directly opposite each other with one square between them. In that position a rook check along the edge is mate, or at least forces the king back a row. "A Rook check is always strong when the Kings face off, because the checked King is thereby forced to relinquish ground."

```chess
fen: 8/8/8/3k4/8/8/8/KR6 w - - 0 1
caption: King and rook against king (Seirawan's line, from my reconstruction of his starting position). Kings first; the rook only cuts off ranks and files.
start: 13
1.Kb2 Kd4 {1...Kc4 would be met by 2.Rd1!, trapping the king on the a- to c-files.} 2.Kc2 Ke4 3.Kc3 Ke5 4.Kc4 Ke4 5.Re1+ {A rook check is strong when the kings face off: the king has to give ground.} Kf5 6.Kd4 Kf6 7.Re5 {The cage: the black king is confined to files f–h, ranks 6–8. [%csl Yf6,Yf7,Yf8,Yg6,Yg7,Yg8,Yh6,Yh7,Yh8]} Kg6 8.Ke4 Kf6 9.Kf4 {Not the hasty 9.Rf5+?, which lets the king run with ...Ke6.} Kf7 10.Kf5 Kg7 11.Re7+ {The king has reached the edge. Mate now needs the face-off.} Kf8 12.Kf6 {The kings face off. Black must step aside, since e8 is covered by the rook. [%csl Yf6,Yf8]} Kg8 13.Kg6 Kf8 14.Re6 {A waiting move: the rook 'steps back a bit'.} Kg8 15.Re8# {The king covers f7, g7 and h7; the rook covers the eighth rank.}
```

Seirawan's main line continues from the cage with 7...Kg6 8.Ke4 Kf6 9.Kf4 Kf7 10.Kf5 Kg7 11.Re7+ Kf8 12.Kf6. Here 9.Rf5+? would be "hasty", since it lets the king run with ...Ke6. After 11.Re7+ the king has reached the edge, and mate now needs the face-off. The finish is 12...Kg8 13.Kg6 Kf8 14.Re6, a waiting move in which the rook "steps back a bit", and after the forced 14...Kg8 comes 15.Re8#.

```chess
fen: 8/4R3/7k/5K2/8/8/8/8 w - - 0 12
caption: The waiting move (Seirawan's side line after 11...Kh6): lose a move with the rook and the king must walk into the face-off.
12.Rd7 {Any square along the 7th rank will do. The king's only move is h5. [%csl Rg6,Rg5,Rh7,Rg7]} Kh5 13.Rh7#
```

The waiting move is the technique to remember. When the defending king will not step into the face-off, the attacker loses a move with the rook along its rank or file, and the king is forced to walk into it. In another of Seirawan's lines, after 11...Kh6, White plays 12.Rd7, the king must go 12...Kh5 into the face-off, and 13.Rh7 is mate. Here too stalemate is the danger: in a side line Seirawan warns against 16.Rg2?? when 16.Rh3# was available.

## 4. King and Pawn against King: The Opposition

Seirawan's beginner chapter does not cover king and pawn endings, but they are the next thing every player learns. The results below are standard, and I have worked out the lines myself.

Two kings are in **opposition** when they stand on the same file or rank with one square between them. The side that does not have to move "has the opposition". Because kings can never stand next to each other, the player who must move has to give way, and in king and pawn endings this decides the game.

```chess
fen: 8/4k3/8/4K3/4P3/8/8/8 w - - 0 1
caption: White to move: a draw. White has to give up the opposition.
{The kings are in opposition and White must move. [%csl Ye5,Ye7]} 1.Kd5 Kd7 {Black keeps the opposition.} 2.e5 Ke7 3.e6 Ke8! 4.Kd6 Kd8 5.e7+ Ke8 6.Ke6 {Stalemate: the defending king held the square in front of the pawn.}
```

```chess
fen: 8/4k3/8/4K3/4P3/8/8/8 b - - 0 1
caption: The same position with Black to move: White wins. Black must step aside and the white king gets in front.
{Now Black has to give way. [%csl Ye5,Ye7]} 1...Kd7 2.Kf6 Ke8 3.e5 Kf8 4.e6 Ke8 5.e7 Kd7 6.Kf7 {The king controls the queening square.} Kd6 7.e8=Q
```

The two diagrams show the same position with a different side to move. With White to move it is a draw, because White has to give up the opposition: 1.Kd5 Kd7 2.e5 Ke7 3.e6 Ke8! 4.Kd6 Kd8 5.e7+ Ke8 6.Ke6 is stalemate, since Black has no legal move. With Black to move White wins, because Black must step aside and the white king gets in front of the pawn: 1...Kd7 2.Kf6 Ke8 3.e5 Kf8 4.e6 Ke8 5.e7 Kd7 6.Kf7, and the pawn queens.

A few rules of thumb follow from this. The king leads and the pawn follows, and pushing the pawn first usually just draws. The defender's aim is to stand in front of the pawn and keep the opposition. If the attacking king reaches the sixth rank in front of its pawn, for example with the white king on e6, the pawn on e5 and the black king on e8, White wins whoever is to move. With White to move, 1.Kd6 Kd8 2.e6 Ke8 3.e7 Kf7 4.Kd7 queens the pawn. With Black to move, 1...Kd8 2.Kf7 or 1...Kf8 2.Kd7 lets the pawn walk through. The rook pawn is the exception. With an a- or h-pawn, a defending king that reaches the corner cannot be driven out, and the ending is usually a draw even when the attacking king is close, because every attempt ends in stalemate.

## 5. The Rule of the Square

The rule of the square tells at a glance whether a king can catch a passed pawn without help from the other king. Draw a square from the pawn to its queening square, as wide as it is long. If the defending king can step into the square on its move, it catches the pawn. If it cannot, the pawn queens.

```chess
fen: 8/8/8/7k/2P5/8/8/K7 b - - 0 1
caption: Black to move steps into the square and catches the pawn.
{The pawn's square is c4–c8–g8–g4. [%csl Yc4,Yc5,Yc6,Yc7,Yc8,Yd4,Yd5,Yd6,Yd7,Yd8,Ye4,Ye5,Ye6,Ye7,Ye8,Yf4,Yf5,Yf6,Yf7,Yf8,Yg4,Yg5,Yg6,Yg7,Yg8]} 1...Kg5 {Inside the square.} 2.c5 Kf6 3.c6 Ke7 4.c7 Kd7 5.c8=Q+ Kxc8
```

```chess
fen: 8/8/8/7k/2P5/8/8/K7 w - - 0 1
caption: White to move: 1.c5 shrinks the square to c5–f8, and the king on h5 is one move too late.
1.c5 {The new square is c5–c8–f8–f5. [%csl Yc5,Yc6,Yc7,Yc8,Yd5,Yd6,Yd7,Yd8,Ye5,Ye6,Ye7,Ye8,Yf5,Yf6,Yf7,Yf8]} Kg6 2.c6 Kf7 3.c7 Ke7 4.c8=Q
```

With Black to move, 1...Kg5 steps into the square, and after 2.c5 Kf6 3.c6 Ke7 4.c7 Kd7 5.c8=Q+ Kxc8 Black is in time. With White to move, 1.c5 shrinks the square to c5–f8, and h5 lies outside it. After 1...Kg6 2.c6 Kf7 3.c7 Ke7 4.c8=Q the king is one move too late. A pawn on its starting rank should be counted as if it were already on the third, because of its double step.

## 6. When Less Is More: Underpromotion

A pawn that reaches the last rank usually becomes a queen, but not always. Promotion to any other piece is called **underpromotion**, and Seirawan gives two reasons for it. The first is to avoid stalemate, which calls for a rook.

```chess
fen: 2r5/k2P4/8/1K6/8/8/8/8 w - - 0 1
caption: Underpromotion to avoid stalemate (a position of the type Seirawan shows; my reconstruction). Here the pawn is better than the rook, and the rook better than the queen.
{1.dxc8=Q?? would stalemate the king on a7: a8, b8, b7 and a6 covered by the queen, b6 by the king. [%cal Gd7c8]} 1.dxc8=R! {Now Black has a move...} Kb7 {...and White has the king and rook ending from section 3.}
```

In such a position, as Seirawan puts it, "the pawn is better than the Rook", and the rook is better than the queen. The second reason is to give a forking check, which calls for a knight.

```chess
fen: 8/k1P1q3/8/8/8/8/6K1/8 w - - 0 1
caption: Underpromotion to a knight for a forking check (my own illustration of Seirawan's second example).
{Black is a queen ahead, and promoting to a queen would only level the material.} 1.c8=N+! {Check, and the queen on e7 is attacked too. [%cal Rc8a7,Rc8e7]} Kb7 2.Nxe7 {White is a knight up.}
```

In Seirawan's version White then promotes another pawn to a queen "and the win is easy". His moral applies well beyond these endings: "Generalities are useful in chess. However, the specifics of a position determine whether a particular principle applies."

## 7. Assessment

*Mine.*

These endings should be learned until they are automatic. Seirawan's late-night scene, in which you are a queen up against your archenemy and cannot deliver mate, is every beginner's experience. The box method and the rook face-off take an evening to learn and save hundreds of half-points.

Their common enemy is stalemate. Every one of these endings has its stalemate trap: Qg6?? in the queen ending, Rg2?? in the rook ending, the rook pawn in the corner, and the over-hasty promotion to a queen. The winning side's real task is not to attack but to make sure the losing side always has a legal move until the last one.

The box method is also a little parable about useless checks. Checking feels active but usually lets the king out, and the quiet move that takes away a rank does more. "Better is the end of a thing than the beginning thereof" (Eccl 7:8): the endgame rewards patience and technique, not flourishes.

The deepest idea here is the opposition. The side that does not have to move wins, which is counter-intuitive, and it is the first place in chess where having to move is a disadvantage, the situation called *zugzwang*. The same idea runs through the whole endgame.

## Related

- [[Chess Tactics and Opening Traps: Pins, Forks and Discoveries]]
- [[Bobby Fischer's Checkmate Patterns: Back-Rank Mates, Displacing Defenders and Pawn Cover]]
- [[The Mathematics of Chess: Zermelo, Shannon, Eight Queens and the Knight's Tour]]
- [[Can a Computer Understand Chess? Turing, Searle, Dreyfus and Deep Blue]]
