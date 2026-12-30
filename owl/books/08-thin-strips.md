# thin strips

book 8, for age 11. [not-implemented: planned, for the author to read first]

## the one idea

"Cut it into thin strips, and add them up."

## for you, before the book

How big is a shape with a sloping or curved top? Cut it into strips so thin that each is nearly a rectangle.

Try a ramp of height $t$, from $t=0$ to $4$. It is a triangle, so we know the answer: 8. Use 4 strips. If each is as tall as its left edge, they add to $0+1+2+3=6$, too small. If each is as tall as its right edge, $1+2+3+4=10$, too big. With 8 strips you get 7 and 9. The truth is trapped, and the trap closes on 8.

```math
\int_0^4 t \, dt = 8
```

```sel
area = int[t: 0..4] t
```

$\int$ is a stretched S, for sum. $dt$ is the width of one very thin strip, and $t$ in front of it is that strip's height.

Now widen the shape by one thin strip. The area grows by height times width. So **the area's slope is the height**: books 7 and 8 undo each other.

One area matters for zeta. Under the curve $1/t$, the piece from 1 to 2 has the same area as the piece from 2 to 4: twice as wide, half as tall. So doubling always adds the same amount. The area turns multiplying into adding, and it has a name, the logarithm:

```math
\ln(n) = \int_1^n \frac{1}{t}\,dt, \qquad \ln(ab) = \ln(a) + \ln(b)
```

```sel
ln(n) = int[t: 1..n] 1 / t
```

$\ln(2)$ is about 0.693, so $\ln(4)$ is about 1.386, exactly twice that. And book 5's snail, at $1+\frac12+\dots+\frac1n$, is this same area done in fat strips. That is why it climbs forever, and so slowly.

## the common wrong idea

"Strips only ever give a rough answer, so the area is rough." Any one set of strips is rough. The area is the single number that every too-small total stays under and every too-big total stays over. For the ramp, only 8 fits, exactly.

## the pages

The object is one garden bed with a sloping edge, covered with planks.

1. A square bed is easy. Count the squares. *Toy:* lay square tiles.
2. This bed has a slanting edge. Squares stick out. *Toy:* try to tile it.
3. Use planks that stay inside. Too small! *Toy:* four planks make 6.
4. Use planks that poke out. Too big! *Toy:* four planks make 10.
5. Thinner planks. The answer is caught in between. *Toy:* slide from 4 planks to 64 and watch the gap close.
6. Now a curved edge. The same trick works. *Toy:* draw an edge, then trap its area.
7. A sinking curve: from 1 to 2, and from 2 to 4, hold the same. *Toy:* stretch one piece double and squash it to half. It fits the other.
8. The bed is planted, and the lils sleep beside it. *Toy:* water it, strip by strip.

## what must be true

- for the ramp from 0 to 4, `n` planks give `8 - 8/n` inside and `8 + 8/n` outside. so 6 and 10 for 4, and 7 and 9 for 8.
- the inside total is never above the true area, and the outside total never below it, for any edge the child draws.
- on page 6 each plank uses the lowest or highest point of the edge above it, not just its corners.
- on page 7 the two areas agree to within `1e-6`, at about `0.693147`.
- the words never say the area is "about" 8. a number of planks gives about 8. the area is 8.
- the card says `ln` is the logarithm with base e, about 2.718, the place where this area reaches 1.

## afterwards

The child can trap an answer between too small and too big. You can say what an integral is, and what a logarithm is without mentioning powers. Next: [round and round](09-round-and-round.md).
