# reader and shelf

one reader that opens every book, and one shelf that shows them. [not-implemented: no book exists yet]

## state

- which book is open, and at which spread
- whether the grown-ups' card is open
- the toy's position on the open spread

## capabilities

- show the shelf: each finished book's cover, title, age and one idea, in reading order
- open a book from the shelf in one tap
- turn pages by button, page dot, arrow key or swipe. dragging a toy never turns the page
- open a grown-ups' card on any spread, holding that spread's formula and the toy's live numbers
- read the spread aloud, and stop when the page turns or the book closes
- print the open book, and only that book, with its cover

## interfaces

exposes:
- `#shelf` - the shelf, and what opens when the address names no book
- `#<book>/page-<n>` - one spread, such as `#zeta/page-1`. the short names are `shares`, `primes`, `more`, `half`, `climb`, `neighbours`, `steep`, `strips`, `round`, `maybe`, `turn`, `machine`, `zeta`

depends on:
- the reader proposed in babys-first-tensors [pull request 4](https://github.com/tjamescouch/babys-first-tensors/pull/4), as its starting point. [unclear: copy it here once, or share one copy between the two repositories?]

## invariants

- a book holds only its words, its pictures, its toy and its formulas. everything else is the reader's.
- adding a book changes no other book.
- a page number past either end opens the nearest page. an unknown book opens the shelf.
- opening the grown-ups' card never moves the toy.
- an unfinished book is not on the shelf.
