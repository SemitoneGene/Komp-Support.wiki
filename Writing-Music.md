# Writing Music

Komp has been designed around using an Apple Pencil to write and interact with music notaion.

A general guideline is to use the Apple Pencil to write music notation and touch to navigate the score.

Komp interprets what you write and turns it into music notation on the fly. There is no concept of an active measure. You simpy write where you want music notation to appear and Komp will do the rest.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/891D8f5rcNQ/0.jpg)](https://www.youtube.com/watch?v=891D8f5rcNQ "Writing Music")

# Notes

**Noteheads and stems**: Use a short diagonal line for the notehead, followed by a straight vertical line for the stem. It is possible to draw a filled circular notehead if you choose to do so, but you may find it easier to quickly draw a quick diagonal line instead.

**Half notes and whole notes**: Draw a complete oval or circle.

**Flags**: Draw a flag onto the end of the stem, either as a separate stroke from the stem or as part of the same stroke. Add additional flags to turn an eighth note into a sixteenth note, etc. Komp can recognize note values as short as a 128th note. 

**Beamed notes**: Draw a line across notes to create a beam. Make sure your line connect the first and last stems of the group, otherwise you may miss notes. You can beam any notes with a stem or flag, and they will turn into beamed notes. 

It’s possible to add notes within a beam group even after Komp has converted your ink into notation by drawing them in the appropriate positions.

**Leger lines**: Draw a short, straight horizontal line above or below the staff. It isn't necessary that the distance between each leger line precisely equal a space; Komp will interpret the pitches based on the number of leger lines drawn and not their distance from the staff. If you write a note that floats well above or below the staff with no leger lines, Komp will attempt to figure its pitch based on its distance from the staff.

**Augmentation dots**: These are best drawn by a simple tap to the right of a note. Depending on how precisely you tap, it appear as tiny as one pixel prior to Komp recognizing it, but don’t worry, it’s there. Both single- and double-augmented dots are supported.

**Chords**: Simply add more notes above or below the initial note. This can be done before or after Komp has recognized your manuscript.

**Tuplets**: For many tuplets, simply write the music naturally, beaming notes together, and Komp will infer from context whether a tuplet is present. In most cases it is not even necessary to draw the numeral. For instance, Komp will assume that, in 4/4 time, three eighth notes beamed together is a triplet, and five sixteenth notes beams together is a quintuplet.

# Rests

**Quarter Rests**: These can be drawn as a zigzag line in the more conventional style. However, if you find that shape difficult to draw, simply draw an S and Komp will recognize it as a quarter rest.

**Eighth Rests**: These look like the numeral 7, drawn in one motion. Add additional strokes in the middle for smaller durations, as small as a 128th.

**Half Rests**: A simple horizontal stroke resting above the third line of the staff.

**Whole Rests**: A simple horizontal stroke hanging below the fourth line of the staff. 

# Accidentals

**Sharps**: These are drawn with four separate strokes in a grid.

**Flats**: Drawn like a lowercase b, either in a single motion or as two separate strokes.

**Double-flats**: Drawn with two flats (lowercase b).

**Double-sharps**: Drawn like the letter X, in two strokes.

**Naturals**: Drawn in two strokes, like an L and then an upside-down L.

# Slurs and Ties

**Ties**: Draw an arc between two notes of the same pitch.

**Slurs**: Draw an arc above or below two or more notes of different pitch. Komp will place the slur according to customary engraving rules. 

**Tying chords**:  Tying chords can require a bit more finesse than tying a single note.  To tie a single note that is part of a chord, draw a line from one notehead to the other without much arc like this.

# Articulations

# Pickup Bars

# Repeats

# Time

# Key Signatures

# Clefs

# Barlines

# Note Durations

# Erasing

# Layout