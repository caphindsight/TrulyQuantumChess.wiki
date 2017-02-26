All kings of weird quantum situations that can be modeled with pieces of quantum chess.

# Superpositions
In quantum chess, pieces can occupy superpositions of squares. On the quantum chessboard below, the white queen is on D1 *and* F5 *at the same time*
[[screenshots/018.png]]

### How can a piece be on two squares simultaneously?
There isn't a complicated explanation which would make things clear :)

Superpositions simply exist. Their existence is one of the fundamental laws of nature.
Our world *is* like that.

In everyday life we don't see superpositions much, because they tend to quickly get evaporated because of the violent interactions with the environment. But in principle, you *can* preserve superpositions and work with them! That's what they are trying to do in order to get the q[quantum computer](https://en.wikipedia.org/wiki/Quantum_computing) working.

### How would we perceive superpositions?
How would we, as human being, perceive quantum superpositions? Well, until we do, there couldn't be a clear answer :)

What we do know already is how our equipment (measuring devices like microscopes) perceive superpositions. From this we have experimental evidence that the existence superpositions *does* influence the system.

### How can we interpret superpositions of chess pieces?
Well, we can adjust two kinds of interpretations:

1. We can say, as we did before, that the white queen is on two squares simultaneously. That would be true, but it is hardly a satisfactory explanation.
2. We can say that the white queen is either on D1 or on F5 – we just don't know yet. *This isn't correct in all cases*, meaning that until the exact position of the white queen is decided, both positions play a significant part in the development of the game. The position of the white queen *is not* predetermined.

But this second interpretation offers a beautiful insight on how superpositions behave in some situations. Sometimes a specific situation arises in the game, when the quantum chessboard can no longer exist in superposition consistently. Whenever this happens, a *measurement* occurs.

Measurements *assign* positions to some quantum pieces, following the rules of the game described in this document. The choice is always made randomly, based on the probability, which is shown for each piece by the special *probability-meter*.

For example, on the quantum chessboard above the white queen has a 50% chance of revealing itself on either D1 or F5 upon measurement. However until it happens, it will happily sustain itself in the quantum superposition.

Again: *the probabilistic interpretation is only correct when the measurement happens*. Besides measurements, quantum superpositions exist on their own.

### Schrodinger's queen
Suppose that on the quantum chessboard above, the blacks decide to play `black bishop C8 : F5 takes queen`. Will this trigger a measurement to decide whether the queen is captured or not?

No. The amount of inconsistency caused by this move isn't enough to destroy the quantum superposition (the exact criteria of which can be find below in this document).

Instead, bishop will capture half queen:

[[screenshots/019.png]]

The white queen is now in the quantum superposition of being *dead and alive*, just like Schrodinger's cat!
The game goes on, leaving whites in frustration of whether they have a queen or not. Just like with any superposition, ofcourse, the fate of this issue is *undetermined at this point*. Whenever the measurement will occur, whites will find themselves in posession of the queen with 50% chance :)

# Measurements
Measurements, as was mentioned earlier, assign positions to superposed pieces. What needs to happen in order for measurement to occur? We have a pretty well-formed criterion of this:

> Whenever any square of the chessboard appears in a superposition of being occupied by different pieces (belonging to the same player, or to different players), a measurement occurs in order to determine which piece occupies the board.
> Measurements are designed to be of minimal influence on the existing superposition. They will only resolve conflicts between pieces for any square of the chessboard, leaving untouched any superposition which doesn't pose such conflicts.

### Examples of measurements
For example, say whites decide to have their revenge on the black bishop on F5. They play `white queen D1 F3` which doesn't trigger a measurement, of course, but only moves half-queen to F3. The blacks play `black pawn A7 A6` and whites decide to take a stab: `white queen F3 : F4 takes bishop`.

Before the final move, the board looks like this:

[[screenshots/020.png]]

Now comes the interesting part. The square F5 appears to be shared by a superposition of pieces: the white queen and the black bishop. We know from the criterion above that this isn't allowed. A measurement will be triggered by the quantum chess engine in order to randomly assign the piece to the square F5. There could be two equal-chance possibilities here.

The first is: the capture succeeds. In this case the queen is no longer dead-and-alive: it would be unfair to the whites to require them to take a 50% chance *each time* their queen makes a capture. Once something is decided by the measurement it *becomes* true. In this case, the white queen *is put into existence by measurement*:

[[screenshots/021.png]]

The second is: the capture fails, revealing that the whites don't have a queen. It isn't correct to say that they didn't have a queen all along, though. The measurement has just happened, it *decided* that the queen is already captured just now. In this case the board looks like this:

[[screenshots/022.png]]

### Non-capture measurements
Captures with superposed pieces aren't the only example of a situation where a conflict occurs and triggers measurement.

Another common way to measure superpositions is by making a move on the superposed square. Say for example that whites are uncomfortable with playing half a queen. They want the existence of their queen to be decided momentarily. Luckily, there's a move which accomplishes this: `white king E1 D1`.

After this move, D1 is in superposition: it is simultaneously occupied by the white queen (which was there from the start, in this case the move with the king failed) and by the white king (this can only happen if there's no queen at D1, in this case the move with the king succeeded). As we can see, this move measures the position of the white queen!

The two possible outcomes are:

[[screenshots/024.png]]

[[screenshots/023.png]]

Note that in the first case the queen is determined to exist, and the white king *hasn't moved at all*. The whites have spent their turn to act on measuring the superposition.

In the second case, the white queen is rendered dead. The white king *has moved* to D1.