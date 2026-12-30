# always one more

book 3, for age 6. [not-implemented: planned, for the author to read first]

## the one idea

"Whatever number you say, I can say one more."

## for you, before the book

What does it mean for something to go on forever? Not that anyone has seen the end. It means there is a **move that always works**. For counting the move is "add one". Name any number, and I add one to it. No biggest number can survive that.

Do the primes go on forever too? They thin out: there are 4 up to 10, but only 25 up to 100. Perhaps they stop. They do not, and the move that shows it is very old. It is in Euclid.

Say you think 2, 3 and 5 are all the primes. Multiply them and add one:

```math
2 \times 3 \times 5 + 1 = 31
```

```sel
new = 2 * 3 * 5 + 1
```

Divide 31 by 2, by 3 or by 5, and there is always 1 left over, because we put it there. So no prime on your list divides 31. But every number from 2 up is built from primes, as book 2 showed. So 31 needs a prime you did not list. Whatever list you bring, the same move beats it:

```math
N = p_1 \, p_2 \cdots p_k + 1
```

Here $p_1$ to $p_k$ are the primes on your list, $k$ is how many you have, and $N$ is the number that catches you out.

Notice what the argument does not do. It never lists all the primes. It takes any finished list and shows it was not finished. That is how you prove something about forever in a few lines.

## the common wrong idea

"Infinity is a very, very big number." It is not a number on the line at all: if it were, you could add one. The grown-up version is thinking that $N$ is itself always prime. Here it is, but $2\cdot3\cdot5\cdot7\cdot11\cdot13+1 = 30031 = 59 \times 509$. The proof only promises that $N$ has a new prime **in** it.

## the pages

The object is a staircase, going up into cloud.

1. A lil on the first stair. One. *Toy: climb a stair, and the number grows by one.*
2. Ten stairs. Is that the top? *Toy: tap, and there is one more.*
3. You choose the biggest number you know. *Toy: pick a number up to 999. The next stair appears.*
4. There is no top. That is what forever means. *Toy: hold to climb. The count keeps going.*
5. Some stairs are prime, and glow. They get further apart, mostly. *Toy: climb to 30 and watch them light.*
6. A lil has a bag with 2, 3 and 5. "That's all of them!" *Toy: multiply them, add one, land on 31.*
7. 31 glows, and was not in the bag. *Toy: try 2, 3 and 5 on it. One is always left over.*
8. The staircase goes on, and the lil goes to bed. *Toy: turn down the lamp. The stairs are still there.*

## what must be true

- whatever number is on screen, one more tap shows that number plus 1.
- up to 30, the stairs that glow are exactly 2, 3, 5, 7, 11, 13, 17, 19, 23 and 29.
- 31 leaves 1 when divided by 2, by 3 and by 5.
- the card says that the product plus one need not be prime, and gives 30031.
- the book says "mostly" about gaps growing, since 29 and 31 are close together. it never calls infinity a number.
- if the toy stops counting for any reason, it says that the toy stopped, not the numbers.

## afterwards

The child can win "who knows the biggest number". You can prove the primes never end. Next: [half of what's left](04-half-of-whats-left.md).
