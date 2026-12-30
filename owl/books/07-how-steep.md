# how steep right here?

book 7, for age 10. [not-implemented: planned, for the author to read first]

## the one idea

"Zoom in close enough, and a curvy hill looks straight."

## for you, before the book

Steepness is easy on a ramp: how far up, divided by how far along. On a curved hill it changes as you walk. So what can "how steep right **here**" mean, when "here" is one point, with no up and no along?

Take the hill whose height is $h(x)=x^2$, and stand at $x=3$, height 9. Lay a plank from here to a place ahead, and slide that place closer:

| ahead to | up | along | steepness |
|---|---|---|---|
| 4 | 16 − 9 = 7 | 1 | 7 |
| 3.1 | 9.61 − 9 = 0.61 | 0.1 | 6.1 |
| 3.01 | 9.0601 − 9 = 0.0601 | 0.01 | 6.01 |

The steepness closes in on 6. It is the same kind of "closing in" as the cookie in book 4. We never divide by zero. We ask which number the honest answers are heading for, and call that the slope.

```math
h'(x) = \lim_{d \to 0} \frac{h(x+d) - h(x)}{d}, \qquad h(x) = x^2 \;\Rightarrow\; h'(3) = 6
```

```sel
h(x) = x^2
slope(x) = '[x] h(x)
```

$d$ is how far ahead you look, "lim" means "the number this closes in on", and $h'$, said "h prime", is the slope at $x$. For this hill it is always $2x$. You can see why: $(x+d)^2-x^2=2xd+d^2$, and dividing by $d$ leaves $2x+d$. Let $d$ fade away.

You also get book 6 again. Take the slope just ahead minus the slope just behind, and you have measured how the hill bends. That is the Laplacian, in the smooth world.

## the common wrong idea

"High up means steep." The very top of a smooth hill has slope 0: a marble placed there exactly would sit still. Height is where you are. Slope is what happens if you take a step. The grown-up version is that the slope is just $0/0$, but we never put $d=0$ in.

## the pages

The object is one hill, and a plank that lies on it.

1. A straight ramp. Up one for every one along. *Toy:* tilt it, and read up and along.
2. A curved hill. Which bit is steepest? *Toy:* guess, then walk a lil along it.
3. Lay a plank between two spots. *Toy:* drag both ends.
4. Slide the far end closer. *Toy:* the steepness goes 7, then 6.1, then 6.01.
5. Look through a magnifying glass. The hill looks straight! *Toy:* zoom in at any point.
6. At the very top, the plank lies flat. *Toy:* walk over the top. Uphill, flat, downhill.
7. Draw the steepness as its own line, under the hill. *Toy:* walk, and the second line draws itself.
8. A marble rolls down and stops where it is flat. *Toy:* let it go, then bedtime.

## what must be true

- on the hill `x^2` from 3, the plank's steepness is 7, 6.1 and 6.01 for steps of 1, 0.1 and 0.01.
- the slope line on page 7 equals the true slope to within `1e-6`. it is not measured from pixels.
- uphill is positive and downhill is negative, going left to right.
- the plank's two ends never meet on page 4, and the words say "closes in on".
- the hill in the book is smooth. the card says a sharp corner has no single slope, and zooming in never straightens it.
- the marble on page 8 stops in a dip. the card says that a hilltop is flat too, but the slightest nudge ends it.

## afterwards

The child can tell steep from high. You can say what a derivative is, and why it is not $0/0$. Next: [thin strips](08-thin-strips.md).
