# round and round

book 9, for age 12. [not-implemented: planned, for the author to read first]

## the one idea

"Going round and round, seen from the side, goes up and down."

## for you, before the book

Put a lamp on the rim of a big wheel, one metre from the middle. Turn the wheel steadily and look at it edge-on. The lamp only seems to rise and fall. Draw its height as time passes and you get a wave. **A wave is a circle, unrolled.**

```math
\text{lamp at angle } a: \quad (\cos a,\ \sin a)
```

```sel
lamp(a) = [cos(a), sin(a)]
```

$\sin a$ is how high the lamp is, and $\cos a$ is how far to the side. That is all those words mean. Start at the right, level with the middle, and go anticlockwise. At each quarter turn the height is 0, 1, 0, −1, and 0 again.

Mathematicians measure $a$ by how far the lamp has travelled along the rim. A full turn is $2\pi$, about 6.283 metres, so a quarter turn is $\pi/2$.

Now ask book 6's question. Take the heights at 30°, 90° and 150°: they are $\frac12$, $1$ and $\frac12$. The Laplacian in the middle is $\frac12+\frac12-2=-1$, which is minus the height there. That is no accident. For equal steps $s$ to each side:

```math
\sin(a+s) + \sin(a-s) - 2\sin a = -(2 - 2\cos s)\,\sin a
```

```sel
bend(a, s) = sin(a + s) + sin(a - s) - 2 * sin(a)
```

The bracket depends only on the step, not on where you stand. So everywhere on a wave, **the pull back to the middle is in proportion to how far out you are.** A swing or a guitar string pulls back in just that way, or very nearly. That is why the world is full of waves.

## the common wrong idea

"Twice the angle, twice the height." At 30° the height is 0.5, but at 60° it is about 0.87, not 1. The lamp rises fast at the side of the wheel, and hardly at all near the top. That uneven rise is the round shape of the wave.

## the pages

The object is one big wheel with one lamp.

1. The wheel turns, and the lamp goes round. *Toy: turn it by hand.*
2. Go and look from the side. Now the lamp only goes up and down. *Toy: swing the view from front to edge-on.*
3. Draw the height as it turns. A wave! *Toy: turn the wheel, and the wave draws itself.*
4. Halfway up is not halfway round to the top. *Toy: guess where the lamp is at half height, then check: 30°.*
5. How far does the lamp travel in one turn? A bit over six metres. *Toy: unroll the rim along the ground.*
6. Faster wheel, tighter wave. Bigger wheel, taller wave. *Toy: change one, then the other.*
7. The higher the lamp, the harder the wave bends back. *Toy: slide three dots along it. The gap to the neighbours' average grows with height.*
8. The wheel slows, and the lamp stops at the bottom. *Toy: let it go round one last time.*

## what must be true

- the lamp at angle `a` is at `(cos a, sin a)` to within `1e-6`, and always exactly one metre from the middle.
- turning is anticlockwise from the right, and the wave uses the same angle as the wheel.
- half height on the way up is at 30°, not 45°.
- a full turn unrolls to `6.283` metres, to three decimals. the book never says pi is exactly 3.14 or 22/7.
- on page 7, bend divided by height is the same all along the wave, wherever the height is not 0.
- the picture shows height against time. the words never say the lamp travels along the wave.
- the wheel never turns by itself faster than once in 4 seconds.

## afterwards

The child can sketch a wave from a wheel. You can say what sine is, and why waves turn up everywhere. Next: [maybe](10-maybe.md).
