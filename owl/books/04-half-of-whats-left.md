# half of what's left

book 4, for age 7. [not-implemented: planned, for the author to read first]

## the one idea

"I can give away half of what's left forever, and only ever give away one cookie."

## for you, before the book

Take one cookie. Put half on a plate. Then put half of what is left, a quarter, on the plate. Then an eighth. You never run out of moves, and the plate never holds more than one cookie. So an endless list of pieces can have a perfectly ordinary total.

After three moves the plate holds $\frac12+\frac14+\frac18=\frac78$. What is missing is $\frac18$, the same size as the last piece. That is always so:

```math
S_N = \sum_{k=1}^{N} \frac{1}{2^k} = 1 - \frac{1}{2^N}
```

```sel
S(N) = +[k: 1..N] 1 / 2^k
```

The big $\Sigma$ is a `for` loop that adds: $k$ runs from 1 to $N$, and $S_N$ is the running total. After 10 moves it is $\frac{1023}{1024}$.

What do we mean by the endless sum? No one adds forever. We mean **the number the running totals close in on**. Name any gap, however small, and after some point every total is closer to 1 than that. So we write:

```math
\sum_{k=1}^{\infty} \frac{1}{2^k} = 1
```

The same trick works for any shrinking factor $x$ between $-1$ and $1$. Start from 1 and keep multiplying by $x$:

```math
1 + x + x^2 + x^3 + \cdots = \frac{1}{1-x}, \qquad -1 < x < 1
```

Check it with $x = \frac12$: the right side is 2, and the left is our cookie plus a whole one. Keep this formula. In book 13 we will push $x$ somewhere it is not allowed, and learn something.

## the common wrong idea

"Add endlessly many things and you must get something endless." Not if they shrink fast enough. Its opposite is just as common: "so it only nearly makes 1." Each running total falls short. The endless sum is not one of them: it is the number they close in on, and that is exactly 1.

## the pages

The object is one round cookie, as in babys-first-tensors' plan for infinities.

1. One cookie, one plate. *Toy:* snap it in half and give half away.
2. Half is left. Snap that. *Toy:* a quarter goes on the plate.
3. And again. *Toy:* an eighth. The plate shows seven eighths.
4. What is missing is the same size as the last piece. *Toy:* lay the last piece over the gap. It fits.
5. Will the plate ever spill over? *Toy:* guess, then keep snapping.
6. Pick a tiny crumb. Can we get closer than that? *Toy:* choose a crumb, and count the snaps until the gap is smaller.
7. Now give away a third of what is left, each time. *Toy:* a slower road to the same full plate.
8. Endless pieces, one cookie, and bed. *Toy:* zoom in on the last gap. There is always a next piece.

## what must be true

- after `N` halvings the plate holds `1 - 1/2^N`, for every `N` from 1 to 20.
- the plate never shows a whole cookie or more after a finite number of snaps, even where rounding would print 1.
- on page 6 the snap count is the smallest `N` with `1/2^N` below the chosen crumb.
- on page 7 the plate holds `1 - (2/3)^N`.
- the words separate "never full after any snap" from "the endless sum is exactly 1".
- the book does not claim a real cookie can be halved forever. the card says crumbs and atoms stop you.

## afterwards

The child can say why the plate never spills. You can say what an endless sum means. Next: [the slow climb](05-the-slow-climb.md).
