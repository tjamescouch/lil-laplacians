# the slow climb

book 5, for age 8. [not-implemented: planned, for the author to read first]

## the one idea

"Smaller and smaller steps can still take you as high as you like."

## for you, before the book

Book 4's pieces shrank, and the total settled at 1. So do shrinking steps always settle? A snail climbs a beanstalk: 1 metre, then $\frac12$, then $\frac13$, then $\frac14$.

```math
H_N = \sum_{n=1}^{N} \frac1n = 1 + \frac12 + \frac13 + \cdots + \frac1N
```

```sel
H(N) = +[n: 1..N] 1 / n
```

$H_N$ is the snail's height after $N$ steps. After 4 steps it is $\frac{25}{12}$, about 2.08. After 8 it is about 2.72. It is slowing down badly. Does it stop?

Group the steps:

```math
1 + \frac12 + \underbrace{\frac13 + \frac14}_{\text{over } \frac12} + \underbrace{\frac15 + \frac16 + \frac17 + \frac18}_{\text{over } \frac12} + \cdots
```

$\frac13+\frac14$ beats $\frac14+\frac14=\frac12$. The next four each beat or match $\frac18$, so they beat $\frac12$ too. The next eight do it again. Every group takes twice as many steps, but **every group climbs at least another half metre**, and there is always another group. So the snail passes any height. It is slow, though: passing 10 metres takes 12,367 steps.

Now square the bottoms:

```math
\sum_{n=1}^{4} \frac{1}{n^2} = 1 + \frac14 + \frac19 + \frac1{16} = \frac{205}{144} \approx 1.42
```

```sel
Q = +[n: 1..4] 1 / n^2
```

This one does settle, below 2, however long you go on. So steps that shrink to nothing are not enough. **They must shrink fast enough.** Between $\frac1n$ and $\frac1{n^2}$ lies an edge, and zeta lives on it.

## the common wrong idea

"The steps shrink to nothing, so the total must stop." The snail is the counterexample. It is a tempting mistake because at any moment the snail looks stuck. Shrinking to nothing is needed for a sum to settle, but it does not guarantee it.

## the pages

The object is one beanstalk and the snail on it.

1. The snail climbs one whole metre. *Toy: take step one.*
2. Then a half, a third, a quarter. *Toy: three more steps. It is just past 2.*
3. Each step is smaller. Will the snail stop? *Toy: guess a height it will never pass.*
4. Two small steps together beat a half. *Toy: lay a third and a quarter beside a half.*
5. Then four together, then eight. *Toy: gather the next group. It is always over a half.*
6. So your guess gets passed. *Toy: run the steps until the snail passes the guess, and see how many it took.*
7. A second snail's steps are the squares: 1, a quarter, a ninth. *Toy: run both. The second never reaches 2.*
8. One snail sleeps on a leaf. The other is still, slowly, climbing. *Toy: look up.*

## what must be true

- the snail first passes 2 at step 4, 3 at step 11, 4 at step 31, 5 at step 83 and 10 at step 12,367.
- each group of steps from `2^k + 1` to `2^(k+1)` adds at least `1/2`, for `k` from 0 to 12.
- the second snail stays below 2 at every step the toy can take.
- guesses on page 3 stop at 10, and the card says why: passing 20 would take more than 270 million steps.
- the book never says the first snail "reaches infinity". it passes every height you name.
- the card may say the grouping is usually credited to nicole oresme, around 1350, linking [a source](https://en.wikipedia.org/wiki/Harmonic_series_(mathematics)).

## afterwards

The child can tell two kinds of "forever" apart. You can prove that the harmonic sum has no ceiling. Next: [neighbours](06-neighbours.md).
