# primes

book 2, for age 5. [not-implemented: planned, for the author to read first]

## the one idea

"Some numbers won't make a box."

## for you, before the book

Take 12 acorns and lay them in equal rows. You can make 2 rows of 6, or 3 rows of 4. Both are neat boxes. Now try 7. Two rows leave one over. Three rows leave one over. However you try, 7 only makes one long line. **A prime is a number, 2 or more, that makes no box.**

Grown-ups say it with divisors, the numbers that divide $n$ exactly. A prime has just two: 1 and itself.

```math
n \text{ is prime} \iff \sum_{d=1}^{n} [\,d \text{ divides } n\,] = 2
```

```sel
divides(n, d) = select(mod(n, d) < 0.5, 1, 0)
prime(n) = (+[d: 1..n] divides(n, d)) = 2
```

The square bracket is 1 when what is inside is true and 0 when it is not, so the sum just counts divisors. For 7 it counts 1 and 7. For 12 it counts 1, 2, 3, 4, 6 and 12.

Now the part that matters most later. Break 12 into a box, then break the sides, until nothing will break. Start with $2 \times 6$ and you reach $2 \times 2 \times 3$. Start with $3 \times 4$ and you reach $3 \times 2 \times 2$. **The same primes, whichever way you go.** That is true of every number from 2 up. It is called unique factorisation, and it means primes are to multiplying what atoms are to matter. Book 12 is built on it.

You also need not try every row. If 7 made a box, its shorter side would be at most $\sqrt 7$, about 2.6. So trying 2 is enough.

## the common wrong idea

"Primes are the odd numbers." No: 9 is odd and makes a 3 by 3 box, and 2 is even and prime. The other slip is counting 1 as a prime. It has only one divisor. We also want to leave it out: if 1 were prime, 12 could be broken up endlessly many ways, as $2 \times 2 \times 3 \times 1 \times 1\dots$

## the pages

The object is a pile of acorns, as in babys-first-tensors' draft on primes.

1. Six acorns in a heap. *Toy: slide them into two rows. A box!*
2. Seven. One pokes out. *Toy: try two rows, then three. Something is always left over.*
3. Seven makes one long line. We call it prime. *Toy: make the line.*
4. Eight makes a box, and turned on its side it is the same box. *Toy: turn it.*
5. Nine is odd, and still a box. *Toy: three rows of three.*
6. Eleven. Try everything! *Toy: two, three, four rows. No box.*
7. Twelve breaks into boxes two ways, and ends as 2, 2 and 3 both times. *Toy: pick which way to break it.*
8. The acorns are put to bed, primes in long beds. *Toy: sort 2 to 12 into box beds and line beds.*

## what must be true

- up to 12, the toy calls exactly 2, 3, 5, 7 and 11 prime.
- the toy never calls 0 or 1 prime. one long row is never called a box.
- a box has at least 2 rows and at least 2 in each. a box and the same box turned count once.
- every way of breaking 12 on page 7 ends in 2, 2 and 3.
- the book never says "odd" when it means "prime", and never says there is a biggest prime.

## afterwards

The child can test a small number by building it. You can say why 1 is left out. Next: [always one more](03-always-one-more.md).
