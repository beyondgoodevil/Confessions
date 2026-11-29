---
id: M-0381
date: 2026-10-20
title: "Beethoven's Fifth: A Symphony From Four Notes"
tags: [music, composers, musical-form]
summary: "How Beethoven builds a whole symphony out of a four-note motto, from the ambiguous opening through a first movement grown from one cell to a finale that turns C minor into C major. The note also looks at the scherzo's likeness to the finale of Mozart's G minor Symphony, at how listeners from Hoffmann to Ives heard the work, and at Adorno's argument that radio turns it into a set of quotations. The musical examples are playable."
source: "Robert Greenberg, How to Listen to and Understand Great Music (The Teaching Company, 2006), Lectures 31–32; Joseph Kerman and Gary Tomlinson, Listen, 8th ed. (Bedford/St. Martin's, 2015), ch. 15 (pp. 208–13); Robert Philip, The Classical Music Lover's Companion to Orchestral Music (Yale, 2018), pp. 73–74; The Cambridge Companion to Beethoven, ed. Glenn Stanley (Cambridge, 2000): Cooper ch. 3, Kamien ch. 5, Marston ch. 6, Botstein ch. 10, Notley ch. 14, Burnham ch. 16; Theodor W. Adorno, 'The Radio Symphony' (1941), in Essays on Music, ed. Richard Leppert (California, 2002), pp. 251–70; music examples transcribed from the LilyPond examples in Wikipedia, 'Symphony No. 5 (Beethoven)', which also reports Nottebohm's sketchbook find; horn-call pitches from Botstein"
aliases: [Beethoven's Fifth, Beethoven Symphony No. 5, Symphony No. 5 in C minor, Fate Motif, Thus Fate Knocks at the Door, The Radio Symphony]
---

Beethoven's Fifth Symphony is built almost entirely out of four notes. Robert Philip calls the motto "almost nothing", and yet it is turned into a whole first movement, comes back in every later movement, and drives a story that runs from the darkness of C minor to the triumph of C major. This note follows the motto through the symphony, with the main examples set out so that they can be played, and then turns to how the work was heard: by E. T. A. Hoffmann and the Romantics, by an American diarist and Charles Ives, and by Theodor Adorno, who thought radio was destroying it.

### 1. The Motto and Its Legends

> [!definition] Motto (motive)
> A short, recognisable musical idea, here **three quick repeated notes and a long one** (short-short-short-LONG), that a composer develops by changing its pitches, instruments, loudness and context while keeping its rhythm.

```abc
caption: The opening (Allegro con brio). Two statements of the motto, each held under a fermata.
instrument: strings
M:2/4
L:1/8
Q:1/2=108
K:Cm
!ff!z G G G | !fermata!E4 | z F F F | D4- | !fermata!D4 |]
```

The opening is ambiguous on purpose. It never sounds the tonic, the home note C, and because of the rests and the fermatas (pauses held at the player's discretion) the listener cannot even tell where the beat falls. Hoffmann thought that the listener assumes the key is E-flat major until the bass finally plays C in bar 7 (Kamien). The pauses mattered to Beethoven. Cooper reports that he lengthened the second fermata "during" the first performance, after the parts had already gone to the publisher.

The famous gloss on the motto, "Thus Fate knocks at the door", comes from Anton Schindler, whom Philip calls Beethoven's "unreliable" pupil; Schindler is known for forgeries. Robert Greenberg mentions that Beethoven once said the motto came from birdsong. Whichever story is true, the name "Fate motive" stuck. A later coincidence gave the motto another meaning. Short-short-short-long is Morse code for the letter V, and in the Second World War it was adopted as the symbol of Victory against the Nazis. Philip's point in recalling this is that it is not what makes the symphony powerful.

### 2. A Whole Movement From One Cell

The first movement is in **sonata form**, the standard plan for a Classical first movement. An exposition presents two key areas, a development breaks the material up and moves through other keys, and a recapitulation brings everything back in the home key, here followed by a huge coda. What is new is how much of this grows from the motto. Greenberg lists Beethoven's innovations as the use of forms only as far as they serve expression, pervasive motivic development, a continuous dramatic narrative, and rhythm used as a narrative element in its own right, apart from pitch.

The first theme consists of four sequences of the motto, and the bridge to the second key grows straight out of it. The second group is launched by the two horns in bars 59–62, which play three B-flats and then E-flat, F, and a B-flat an octave lower (Botstein). This is the motto stretched out into a fanfare, and it introduces the lyrical second theme in E-flat major. Greenberg calls that theme a "fourth-generation descendent" of the motto, and Philip notes that even beneath it the motto keeps hammering in the bass.

```abc
caption: The horn call (bars 59–62), pitches as Botstein describes them: the motto's three short notes now open out into E-flat, F and B-flat.
instrument: horn
M:2/4
L:1/8
Q:1/2=108
K:Eb
!ff!z B B B | e4 | f4 | B,4 |]
```

In the development the motto is imitated and sequenced, and then the horn call is taken apart. Joseph Kerman describes this **fragmentation**: the call's two middle notes are echoed back and forth between winds and strings, then shrink to a single note, building a hush before the recapitulation that becomes "almost unbearable." When the recapitulation arrives, the third fermata of the opening is filled by a short, free oboe cadenza marked Adagio, the one moment of rest in the movement. The second theme now returns in C major, which ought to be the triumph, but it comes too early, and the coda turns back to the minor (Kerman, Greenberg). Greenberg calls the coda a second development. It even builds a "new-sounding theme" from the truncated horn call, and the movement ends with hammered cadences in the motto's rhythm.

Hoffmann noticed all of this as early as 1810. Beethoven, he said, related "all secondary ideas and all transition passages" through the rhythm of that simple motto (quoted by Kamien).

### 3. From C Minor to C Major

The other three movements answer the first. Kerman offers a rule of thumb for following them: whenever the key of C minor returns it recalls the struggle, and whenever a loud theme arrives in C major it foretells the triumph.

The slow movement, an Andante con moto in A-flat major, is a set of double variations, in which two themes are varied in turn. The first is a warm, dance-like melody in the cellos. The second suddenly swerves into C major with trumpets blazing, in a rhythm like a slowed-down motto (Philip). Each time it fades away, because Beethoven is not yet ready to resolve things.

The third movement is a scherzo in C minor, taking the place of the Classical minuet. It opens with a quiet rising phrase in the cellos and basses:

```abc
caption: The scherzo's opening, cellos and basses (pianissimo).
instrument: cello
M:3/4
L:1/4
Q:3/4=96
K:Cm clef=bass
!pp!G,, | (C, E, G, | C2 E | D2 ^F,) | G,3- | G,3 |]
```

Then the horns hammer out the motto's rhythm, now in triple time:

```abc
caption: The horn theme of the scherzo (bars 19–26): short-short-short-LONG again.
instrument: horn
M:3/4
L:1/4
Q:3/4=96
K:Cm
!ff!G G G | G3 | G G G | G3 | G G G | [EG]3 | ([GB] [FA]) [EG] | [B,F]3 |]
```

The trio, in C major, is a scrambling, almost comic fugue that starts in the basses. As Greenberg puts it, "C major is making fun of C minor." When the scherzo returns it has been drained of its energy: the strings play pizzicato, the oboe is brittle, and everything is stealthy. It does not end. Instead it sinks to a held A-flat chord marked ppp while the timpani tap out the motto, and then a huge crescendo bursts straight into the finale (Philip, Kerman).

The finale, in C major, is a march, and three trombones, a piccolo and a contrabassoon join the orchestra for the first time in the symphony (Philip). Botstein traces the trombones and contrabassoon to Haydn's *The Seasons*. Even here the motto returns, as scurrying four-note cells. Near the end of the development the C minor music of the scherzo comes back quietly, which Greenberg calls "a quiet acknowledgment of what has been overcome." Then come the recapitulation and a coda that ends with forty bars of nothing but tonic and dominant chords.

The joining of the third and fourth movements without a break, together with the sharing of themes across movements, had a large effect on later listeners. In the nineteenth century these features were taken as proof that Beethoven had turned the multi-movement symphony into an organic whole (Botstein). Marston calls the Fifth the *locus classicus*, the standard example, of a work in a minor key that closes in the major.

### 4. Mozart in the Scherzo?

Adorno points out the "striking similarity" between the scherzo of the Fifth and the finale of Mozart's Symphony No. 40 in G minor. The two can be played one after the other:

```abc
caption: Mozart, Symphony No. 40, finale, opening (Allegro assai).
instrument: strings
M:2/2
L:1/4
Q:1/2=120
K:Gm
!p!D | (G) B d g | (b2 a) !f!^c/ |]
```

The shape is the same: a rising arpeggio from the fifth of the key up through the triad, then a step down and a leap to the leading note. Mozart's version is in G minor and Beethoven's in C minor, so Beethoven's is the same figure a fifth lower. Wikipedia reports that Gustav Nottebohm found bars of this Mozart finale copied out by Beethoven in a sketchbook for the Fifth, so the resemblance is probably not an accident. For Adorno the likeness shows how general such triad-based themes are. What makes each one individual is a short, memorable rhythm.

### 5. How It Was Heard

Hoffmann's review of 1810 made the Fifth the founding text of Romantic music criticism. For Hoffmann, music is "the most romantic of all arts", revealing "an unknown realm" separate from the world of the senses. Haydn is childlike and Mozart leads into the realm of spirits, but Beethoven "sets in motion the machinery of awe, of fear, of terror, of pain" (quoted by Burnham). Burnham's point is that Hoffmann taught listeners to hear Beethoven's teeming variety as grounded in a hidden unity, in the way one senses the unity of creation.

Not everyone heard this at once. Kerman quotes a New York diarist at the American premiere in 1841, who found the Fifth "generally unintelligible to me, except the Andante." Three years later the same man could not imagine how he had missed it, and called it "the transcendent affair it is." Charles Ives heard the opening "oracle" as "the soul of humanity at the door of the divine mysteries", and put the motto at the centre of a theme in his *Concord Sonata* (Notley). And in the Second World War, as noted above, the motto became the Morse V (Philip).

### 6. Adorno: What Radio Does to the Fifth

In "The Radio Symphony" (1941) Adorno uses the first movement of the Fifth to argue that broadcasting damages Beethoven more than it damages Wagner. His argument begins from the way the movement is made. It is a kind of "creation ex nihilo", in which a motif that is "actually nothing in itself" has to be posited with such force at the start that it becomes the substance of everything that follows. The motif is a "cell" that represents the whole even when it appears as "a mere monad."

Radio in the 1940s compressed the dynamic range, squeezing everything from pianissimo to fortissimo into a medium band between piano and forte. Without that range, Adorno argues, the motto's repetitions stop being a process and become mere ornament, "and the whole movement is on the verge of relapsing into time." Radio also encourages what might be called quotation listening. Symphonic themes are like the quotable maxims in a play, general because they are built on the triad but made precise by a short rhythm, and radio picks them out, so that it "has transformed Beethoven's Fifth Symphony into a set of quotations from theme songs." Adorno compares the listener to the elderly ladies who liked *Hamlet* except that it was full of quotations. The same thing happens to colour. Heard on its own, as radio encourages, the oboe cadenza sounds "poor"; it works only against the austere background of the strings.

For Adorno, then, the greatness of the Fifth lies in its structure in time, and anything that turns it into a string of memorable moments destroys the very thing it is. The disco version and the T-shirts that Burnham mentions would have proved his point.

### 7. Story or Pure Music?

Greenberg treats the Fifth from two angles at once, as **absolute music**, a matter of motives and keys, and as metaphorical drama, darkness overcome. Philip hears in it "a spirit of endurance against the odds." My own view is that the two readings are not really in competition. The "story" is made of musical facts: a motto that will not go away, a key that keeps returning, and a major mode that arrives too early in the first movement and properly only in the last. One can follow the drama without any programme, and that is probably why the Fifth became the model of what instrumental music could mean.

### Conclusion

The Fifth turns a four-note rhythm into a whole symphony. In the first movement the motto generates the themes, the bridge, the horn call, the fragmentation and the coda. Across the work it keeps returning, in the slow movement's trumpets, the scherzo's horns, the timpani of the transition and the finale's scurrying figures, while the key moves from C minor to a C major that arrives too soon in the first movement and finally wins in the last. Its reception, from Hoffmann's "machinery of awe" to Adorno's worry that radio turns it into quotations, follows from that same quality: maximum meaning built from almost nothing.

## Related

- [[How Jazz Is Built: The Twelve-Bar Blues and AABA Form]]
- [[Wagner's Ring: Myth, Music Drama and the Leitmotif]]
- [[Bach's Metaphysics of Music: Luther, Leibniz and Spinoza]]
- [[Enlightenment as Myth: Horkheimer, Adorno and Baudrillard]]
