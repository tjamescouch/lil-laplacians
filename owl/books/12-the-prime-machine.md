# the prime machine

book 12, for age 14. [not-implemented: planned, for the author to read first]

## the one idea

"Primes multiply to make every number, once each."

## for you, before the book

Take only the primes 2 and 3. Give each its own endless sum:

```math
\left(1+\tfrac12+\tfrac14+\cdots\right)\left(1+\tfrac13+\tfrac19+\cdots\right) = 2 \times \tfrac32 = 3
```

Both totals come from book 4's $\frac1{1-x}$, with $x=\frac12$ and $x=\frac13$. Now multiply out the brackets: pick one piece from each and multiply. You get $1, \frac12, \frac13, \frac14, \frac16, \frac18, \frac19, \frac1{12}\dots$: one over every number built from 2s and 3s. Each appears **exactly once**, because a number breaks into primes in only one way (book 2). $\frac1{12}$ can only be $\frac14\times\frac13$.

Let in all the primes, and you get every number. Euler saw this in 1737. To keep the total finite, raise everything to a power $s$ above 1:

```math
\sum_{n=1}^{\infty}\frac1{n^s} \;=\; \prod_{p \text{ prime}} \frac{1}{1-p^{-s}}, \qquad s>1
```

On the left, every whole number $n$, added. On the right, every prime $p$, multiplied: $\prod$ is the multiplying twin of $\Sigma$, and $p^{-s}$ means $1/p^s$. **Adding on one side, primes on the other.** Here is the right side with just four primes:

```math
P(s) = \prod_{p \in \{2,3,5,7\}} \frac{1}{1-p^{-s}}
```

```sel
primes = [2, 3, 5, 7]
P(s) = *[i] 1 / (1 - primes[i]^(-s))
```

$P(2)$ is about 1.595. With all the primes, it closes in on $\pi^2/6$, about 1.645. (Yes, that $\pi$. Euler found that too.)

Last, a gift. Let $s$ slide down to 1. The left side becomes book 5's snail and passes every height. A finite list of primes gives a finite product. So the list cannot be finite: the primes never run out, proved again.

## the common wrong idea

"12 gets made twice, as 2 × 6 and as 3 × 4." The machine only holds primes, so 6 and 4 are not parts you can use. There is one recipe for 12: two 2s and a 3. If any number had two recipes, the two sides would not match.

## the pages

The object is one machine, with a dial for each prime.

1. One dial, for 2. It makes 1, 2, 4, 8. *Toy: turn it.*
2. Add a dial for 3. Now it makes 6 and 12 too. *Toy: set both dials, and read what comes out.*
3. Make 12. Is there another way? *Toy: search every setting. There is only one.*
4. It can't make 5. What does it need? *Toy: add a dial for 5, then for 7, and see which numbers up to 10 light.*
5. Swap each number for one over it, squared. Add up the whole row. *Toy: 1, a quarter, a ninth. The total grows.*
6. Now multiply, one total per prime dial. *Toy: add primes. The two totals close in on each other.*
7. Take off the squares, and the row climbs forever. Could a few dials keep up? *Toy: add dials. Any fixed set gets passed.*
8. So there is always another dial. The machine hums, and the lils sleep. *Toy: add one more.*

## what must be true

- with dials 2, 3, 5 and 7, every number from 1 to 10 has exactly one setting, and 11 has none.
- with 2 and 3 only, and no squares, the endless total is 3. with squares it is `4/3 * 9/8 = 3/2`.
- at `s = 2`, the primes 2, 3, 5 and 7 give `1.595052`, and the full total is `1.644934`, both to six decimals.
- the product over any finite set of primes stays below the full total, when `s` is above 1.
- the two sides are called equal only for `s` above 1. at `s = 1` the book says both grow past every height, not that they are equal.
- the card dates the idea to euler's paper [presented in 1737](https://pollack.uga.edu/eulerprime.pdf), and says he argued more loosely than we would now.

## afterwards

The reader can say why each number appears once. You have met the most important formula in this series. Next: [zeta](13-zeta.md).
