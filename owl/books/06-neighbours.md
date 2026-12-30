# neighbours

book 6, for age 9. the series is named after this one. [not-implemented: planned, for the author to read first]

## the one idea

"How different am I from my neighbours' average?"

## for you, before the book

Three lils hold up a blanket at heights 2, 9 and 4. The middle one looks left and right. Her neighbours' average is $\frac{2+4}{2}=3$, their fair share from book 1. She is at 9. So she is 6 too high, and the blanket pulls her down.

That comparison, made at every point at once, is the Laplacian. In a row it is usually written without the halves:

```math
\Delta = l + r - 2m = 2\left(\frac{l+r}{2} - m\right)
```

```sel
lap(l, m, r) = l + r - 2 * m
```

Here $m$ is my height, $l$ and $r$ are my left and right neighbours', and $\Delta$ is the answer: twice the gap from me up to their average. For our lil it is $2+4-18=-12$. **Negative: I stick up. Positive: I am in a dip. Zero: I am exactly their average.** If you have ever slid the filter `[1, -2, 1]` along an array, you have computed this.

Now let everyone move a little towards their neighbours' average, all at the same moment:

```math
m_{\text{new}} = m + a\,\Delta, \qquad 0 < a \le \tfrac12
```

```sel
step(l, m, r, a) = m + a * (l + r - 2 * m)
```

$a$ is how eager they are. Start with 0, 0, 8, 0, 0 and $a=\frac14$. One step gives 0, 2, 4, 2, 0. The bump spreads and sinks. That is how heat moves along a metal bar, and why a blurred photo looks blurred. One small question, asked everywhere, makes the whole thing smooth.

It is named after Pierre-Simon Laplace, who used it to study gravity and the planets.

## the common wrong idea

"Zero means flat." Try 2, 4, 6. The middle lil is exactly the average of her neighbours, so her Laplacian is 0, yet the blanket is on a slope. The Laplacian does not measure height, or steepness. It measures **bending**.

## the pages

The object is one long blanket, held up by a row of lils.

1. A row of lils, one sticking up. *Toy: lift any lil.*
2. She looks left and right. Where is the middle of those two? *Toy: a dotted line joins her neighbours, with a dot halfway.*
3. Too high, too low, or just right? *Toy: drag her to the dot. The gap shrinks to nothing.*
4. A straight slope: everyone is just right. *Toy: tilt the blanket. Every gap stays zero.*
5. Everyone moves a bit towards their dot, all at once. *Toy: guess the new shape, then press step.*
6. One tall bump spreads out and sinks. *Toy: step again and again.*
7. On a big square blanket you have four neighbours. *Toy: poke it, and watch the ripple smooth away.*
8. The blanket is smooth and everyone is asleep under it. *Toy: make one last bump.*

## what must be true

- 2, 9, 4 gives `-12` in the middle. 2, 4, 6 gives `0`.
- with `a = 1/4`, the row 0, 0, 8, 0, 0 becomes 0, 2, 4, 2, 0, and then 0.5, 2, 3, 2, 0.5, with 0 held beyond both ends.
- all lils move at once, from the old heights. moving them one by one gives a different answer, and is a bug.
- the toy never uses `a` above `1/2` in a row, or above `1/4` on the square blanket. beyond that the steps can overshoot and grow.
- the square blanket uses `up + down + left + right - 4 * me`.
- the card says some books give the laplacian the opposite sign.
- the card says a real blanket would swing. this rule is the one for heat, and has no bounce.

## afterwards

The child can point to where a shape bends. You can explain the word on the cover. Next: [how steep right here?](07-how-steep.md).
