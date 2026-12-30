# fair shares

book 1, for age 3. [not-implemented: planned, for the author to read first]

## the one idea

"Everyone gets the same."

## for you, before the book

You know this one, but two ideas from much later are hiding in it.

Take 7 berries and 3 friends. Go round giving one each. Everyone has 1, then 2, and then a single berry is left, not enough for another round. So 7 is 3 lots of 2, with 1 over. As a programmer you know the pair: `7 / 3` rounded down, and `7 % 3`.

```math
n = d\,q + r, \qquad q = \lfloor n/d \rfloor, \qquad 0 \le r < d
```

```sel
q(n, d) = floor(n / d)
r(n, d) = mod(n, d)
```

Here $n$ is how many berries, $d$ how many friends, $q$ what each one gets, and $r$ what is left over. The rule $r < d$ says you stopped only when you had to. When $r = 0$ the shares come out exactly, and the whole of book 2 is about when that can happen.

The second idea is the average. Suppose three friends already hold 1, 2 and 6 berries. Pour them all into one bowl, 9 berries, and share again: 3 each. That is all an average is: **the fair share, if everyone pooled what they had.**

```math
\text{average} = \frac{1 + 2 + 6}{3} = 3
```

Nobody needs to have been holding 3 to begin with, and here nobody was. Keep this picture. Book 6, the one the series is named after, asks a single question about it: how far am I from my neighbours' average?

## the common wrong idea

"It's fair if everyone gets some." One pile each is not enough: the piles must match. Its twin is that a leftover means you made a mistake. It does not. Seven berries simply will not go into three equal whole piles.

## the pages

1. Two lils and two berries. One for you, one for me. *Toy: drag a berry to each lil.*
2. Four berries arrive. Round we go, and round again. *Toy: deal four berries. Each lil's pile grows.*
3. One lil has three, one has one. Is that the same? *Toy: move one berry to make it fair.*
4. A third lil sits down, with six berries. *Toy: deal six among three.*
5. Seven berries. One is left over, and nobody did anything wrong. *Toy: deal seven. The last one stays in the bowl.*
6. The leftover berry goes to a passing bird. *Toy: give it away, and the piles match.*
7. Three towers of 1, 2 and 6 blocks. *Toy: move blocks until the towers are level, at 3.*
8. Everyone has the same. Goodnight. *Toy: tap each lil to sleep.*

## what must be true

- dealing `n` berries among `d` lils ends with `floor(n/d)` each and `n mod d` in the bowl, for every `n` from 0 to 12 and `d` from 1 to 4.
- no berry appears or vanishes: piles plus bowl always make `n`.
- the toy says "the same" only when every pile is equal.
- levelling 1, 2 and 6 ends at 3, 3 and 3.
- the book never calls a leftover wrong, and never cuts a berry. fractions wait for book 4.

## afterwards

The child can share a handful fairly and say what is left. You can say what an average is without mentioning division. Next: [primes](02-primes.md).
