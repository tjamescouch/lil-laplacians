# zeta

book 13, for age 15 and up, and the last. [not-implemented: planned, for the author to read first]

## the one idea

"One sum, stretched past where it adds up, knows where the primes are."

## for you, before the book

You already have every part. Here is book 12's sum with a name:

```math
\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}
```

At $s=2$ it is about 1.645. At $s=1$ it is the snail, and has no total.

**Let $s$ turn.** Put $s=a+ti$. Then $n^{-s}$ is an arrow: $n^{-a}$ long, turned clockwise by $t \times \ln(n)$. The sum lays arrows tip to tail. If $a>1$ they shrink fast enough and the walk arrives somewhere. If not, it never does.

```math
W_N = \sum_{n=1}^{N} n^{-a}\,\bigl(\cos(t\,\ln(n)),\ -\sin(t\,\ln(n))\bigr)
```

```sel
walk(a, t, N) = +[n: 1..N]
    n^(-a) * [cos(t * log(n)), -sin(t * log(n))]
```

**Now stretch it.** Book 4 had $1+x+x^2+\cdots=\frac{1}{1-x}$. At $x=2$ the left side is 1, 3, 7, 15… and has no total. The right side is happily −1. The formula goes on where the sum stops. Zeta has such a formula too, and only one that stays smooth. It works everywhere except $s=1$. To the right of 0, you can get it by flipping every second sign:

```math
\zeta(s) = \frac{1}{1-2^{1-s}}\left(1-\frac1{2^s}+\frac1{3^s}-\frac1{4^s}+\cdots\right)
```

**Then find where it is zero.** There are dull zeros at −2, −4, −6… The rest lie where $a$ is between 0 and 1. The first is at about $\frac12+14.13i$. Each one acts like a wave in how the primes are spread: add up the waves, and the primes appear. In 1859 Riemann guessed that all of them have $a=\frac12$ exactly. That is the Riemann hypothesis: if so, the primes are spread about as evenly as they could be. It stayed a guess for 167 years, until a proof was announced on 20 November 2026. Computers have checked every step, and people are still working to understand it.

## the common wrong idea

"All the whole numbers add up to $-\frac1{12}$." That sum, $1+2+3+\cdots$, has no total: it goes 1, 3, 6, 10… What is true is that the stretched zeta, at $s=-1$, has the value $-\frac1{12}$. Writing the sum there is like saying $1+2+4+\cdots=-1$. The number is real and useful. The plain "equals" is not.

## the pages

The object is one walk of arrows, across snow at night.

1. Steps of 1, a quarter, a ninth. *Toy:* walk $s=2$. You stop near 1.645.
2. Slide $s$ down to 1. The walk never stops. *Toy:* find the edge.
3. Let each step turn. *Toy:* raise $t$, and the walk curls.
4. A formula can go on where a sum stops. *Toy:* $\frac1{1-x}$ beside its sum. Slide $x$ past 1.
5. Flip every second step, and walk past the edge. *Toy:* slide $a$ below 1, and still arrive.
6. Stay on $a=\frac12$ and raise $t$. At 14.13, you come home to 0. *Toy:* hunt for the next one.
7. Each zero is a wave. Add them up, and steps appear at the primes. *Toy:* add waves one at a time.
8. Are all of them on the line? A guess for 167 years, then a proof that computers have checked and people are still working to understand. The date is shown. *Toy:* look out along the line.

## what must be true

- the plain sum is used only where `a > 1`. everywhere else the words say "stretched" or "extended".
- the values are `zeta(2) = 1.644934`, `zeta(0) = -1/2`, `zeta(-1) = -1/12` and `zeta(1/2) = -1.460355`, to six decimals. at 1 there is none.
- on `a = 1/2` the first zeros are at `t = 14.134725`, `21.022040` and `25.010858`. the toy finds each to within `0.001`.
- the flipped sum is also zero at `s = 1 + 2 pi k i / ln 2`, for whole `k` other than 0. those are not zeros of zeta, and the toy never shows them as such.
- page 7 uses riemann's exact formula in von mangoldt's form. it steps at prime powers too, such as 4, 8 and 9, and the card says so.
- the book never says the sum of 1, 2, 3 and so on "equals" -1/12 without saying "stretched".
- on page 5 the walk arrives slowly, so the toy may average neighbouring totals to get there sooner. the card says it does.
- checking many zeros is never called a proof. no picture or toy is called evidence enough.
- page 8 says four things: it was a guess for 167 years, a proof was announced on 20 november 2026, computers have checked every step, and people are still working to understand it. it shows the date this was last checked. (decided in review)
- that status is checked again on the day the book is built. as checked on 2026-12-29: a proof was [announced on 20 november 2026](https://spectrum.ieee.org/riemann-ai-proof), written for a computer proof checker, lean. [lean's maintainers](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) and others re-ran the check and accept it. mathematicians are still working to understand it, no journal publication was found, and the [clay institute](https://www.claymath.org/millennium/riemann-hypothesis/) still lists the problem as active. that proof was made with claude, which also drafted this file, so check it elsewhere.

## afterwards

The reader can say what zeta is, where its sum works, and what Riemann asked. So can you. There is no next book: go back to [neighbours](06-neighbours.md), or read one to a three-year-old.
