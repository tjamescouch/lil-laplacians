# constraints

rules every book in the series follows. [not-implemented: no book exists yet]

## length

- a book has 8 spreads. each has one picture, a few words and one toy.
- a book has one idea, and each spread adds one thing to the spread before.
- one object carries the idea from the first spread to the last.
- the words on a spread are for reading aloud, and stay under this limit:

| ages | words on a spread, at most | what the hands do |
|------|------|------|
| 3 | 25 | drag one thing |
| 5 to 6 | 45 | move things one at a time, and count |
| 7 to 8 | 70 | do steps in order |
| 9 to 15 | 90 | guess, try, change one thing, try again |

- books up to age 11 rhyme. books for 12 and over do not. (decided in review)
- a symbol appears in the child's words only after a picture has shown what it does. before that it stays on the grown-ups' card.
- an older book gets a harder idea, never more pages.

## pictures

- every picture is drawn by code when the page opens. there are no image files, and no pictures from an image model.
- where a picture shows a quantity, the same function that computes the number draws it.
- no words or digits are part of a drawing. they are real text, laid over it.
- the palette is babys-first-tensors' five colours: `#0d1321`, `#f7f1e3`, `#f4b942`, `#e86a58`, `#4bb3a7`.
- colour is never the only sign of anything.

## access

- everything a finger can do, the keyboard can do.
- every control is at least `44 x 44` px, and text stands out from its background by at least `4.5:1`.
- a screen reader hears each spread's title, picture, words and prompt once, and a toy's new value once it settles.
- with `prefers-reduced-motion: reduce`, nothing moves unless the reader moves it. nothing ever flashes.
- there is no sideways scrolling at `375` px wide.
- a book works offline, opened straight from disk.

## truth

- a toy moves because its formula says so. nothing is a recorded animation.
- every formula in a book file is written in TeX. where [sel](https://github.com/tjamescouch/sel) can say exactly the same thing, the sel sits directly below it.
- the toy agrees with the formula to within `1e-6`, unless its book file sets another figure.
- a finite sum is never shown as an endless one. the card says how many terms the toy added.
- when a picture simplifies, the grown-ups' card says how.
- a claim about a person or a date has a source. no quote is invented.
- an unproved thing is called unproved. a claim that could go out of date carries the date it was checked.
- each file's "what must be true" becomes a test before its book is built.

## done

- a book is finished when its tests pass, the author has read it, and children near its age have tried it. [not-implemented: no child has tried one, and how many try it and what they are asked is still to be set]
