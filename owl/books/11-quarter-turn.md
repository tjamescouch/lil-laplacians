# quarter turn

book 11, for age 13. [not-implemented: planned, for the author to read first]

## the one idea

"Multiplying can turn you round."

## for you, before the book

Put yourself on the number line at 3, facing away from 0. Multiply by −1 and you are at −3. You could call that a jump. Or call it a **half turn** about 0. Do it twice and you are back, which is why minus times minus is plus.

So what would be half of that: something which, done twice, makes −1? A quarter turn. It takes you off the line, up onto the flat page. We call it $i$.

```math
i \times i = -1
```

That is the whole mystery of the "square root of minus one". No number on the line does it, because it is not on the line. A point on the page is $x+yi$: $x$ along and $y$ up.

Try it. Turn $3+2i$ a quarter: $(3+2i)\,i=3i+2i^2=-2+3i$. Draw both points and you will see the right angle. In general:

```math
(a+bi)(c+di) = (ac-bd) + (ad+bc)\,i
```

```sel
mul(p, q) = [p[0] * q[0] - p[1] * q[1], p[0] * q[1] + p[1] * q[0]]
```

In the sel, a point is a pair, `[along, up]`. It looks fussy, but it says something simple: **lengths multiply, and turns add.** Check with $1+i$, which has length $\sqrt2$ and points at 45°. Its square is $2i$: length 2, pointing at 90°.

An arrow of length 1 turned by angle $a$ is book 9's lamp. It has a short name:

```math
e^{ia} = \cos a + i \sin a
```

```sel
turn(a) = [cos(a), sin(a)]
```

Read $e^{ia}$ as "turn by $a$". The notation fits, because $e^{ia}e^{ib}=e^{i(a+b)}$: turns add.

## the common wrong idea

"Imaginary numbers aren't real, so they're pretend." The name is bad luck. They are no more pretend than −3, which also cannot be a number of apples. They are what you get when numbers may turn as well as stretch, and engineers use them daily for anything that goes round or waves.

## the pages

The object is one arrow, pinned at the middle of a page.

1. An arrow along the line. Times 2 makes it longer. *Toy: stretch it.*
2. Times −1 swings it right round. *Toy: do it twice, and it is home.*
3. What move, done twice, is a half turn? *Toy: guess an angle, do it twice, and see.*
4. A quarter turn. We call it $i$. *Toy: press $i$ four times. Up, back, down, home.*
5. Now every spot on the page is a number. *Toy: drag the arrow's tip, and read along and up.*
6. Multiply two arrows: lengths multiply, turns add. *Toy: choose two arrows. Guess the third.*
7. Keep the length at 1, and multiplying only turns. *Toy: the arrow goes round, and book 9's wave appears beside it.*
8. Multiply by a turn that shrinks, and the arrow spirals in to sleep. *Toy: press again and again.*

## what must be true

- pressing `i` once takes `(x, y)` to `(-y, x)`. pressing it four times brings back the start exactly.
- `(3+2i) * i` is `-2+3i`, and `(1+i)^2` is `2i`.
- the product arrow's length is the product of the lengths, and its angle the sum of the angles, up to whole turns, to within `1e-6`.
- positive angles turn anticlockwise, as in book 9.
- on page 3, both a quarter turn left and a quarter turn right work. the card says so, and says we choose left for `i`.
- on page 8 the arrow shortens at every press, and never lands exactly on the middle.
- the book never says "impossible number", and never says `i` is bigger or smaller than another number.

## afterwards

The child can multiply by $i$ with one finger. You can say what $i$ is in two words. Next: [the prime machine](12-the-prime-machine.md).
