# maybe

book 10, for age 12. [not-implemented: planned, for the author to read first]

## the one idea

"I can't tell you about one, but I can tell you about a thousand."

## for you, before the book

A cone falls through a pine tree. At each branch it bounces left or right, as fairly as a coin. Where will this one land? Nobody can say. Where will a thousand land? That we can say quite well.

Take two branches. There are four equally likely paths: LL, LR, RL, RR. One ends far left, one far right, and two end in the middle. So the chances are $\frac14$, $\frac12$, $\frac14$. The middle is not lucky. **There are simply more ways to get there.**

Any one exact path has its chance halved at every branch:

```math
P(\text{one exact path past } m \text{ branches}) = \frac{1}{2^m}
```

```sel
path(m) = 1 / 2^m
```

$P$ means "the chance of", from 0, never, to 1, always. We multiply because each bounce ignores the ones before. That is called being **independent**, and only then may you multiply. Book 12 will need this.

With four branches there are 16 paths, and they end up 1, 4, 6, 4, 1. That is the start of the famous hill shape.

How sure can we be about many? Drop $N$ cones past one branch. The fraction going left will typically miss $\frac12$ by about

```math
\frac{1}{2\sqrt N}
```

```sel
miss(N) = 1 / (2 * sqrt(N))
```

For 100 cones that is 0.05, so expect 50 or so, give or take 5. For 10,000 it is 0.005. To be ten times surer you need a hundred times as many. Certainty is expensive, but you can buy it.

## the common wrong idea

"Five lefts in a row, so a right is due." The branch has no memory. The next bounce is still half and half. Nor does the tree make up for the streak later: the streak is just drowned by what comes after. In fact the **count** usually drifts further from exactly half as you go on, about 5 for 100 cones and 50 for 10,000. It is the **fraction** that settles.

## the pages

The object is one pine tree, as in babys-first-tensors' plan for probabilities.

1. One cone, one branch. Left or right? *Toy:* guess, then drop it.
2. Try ten. Did you get exactly five? *Toy:* drop ten, a few times over.
3. Two branches, four paths. *Toy:* trace all four with a finger.
4. The middle has two ways in. *Toy:* light up every path to one spot.
5. Four branches, sixteen paths: 1, 4, 6, 4, 1. *Toy:* guess the shape, then drop a hundred.
6. A thousand cones. Shake again, and there is the same hill. *Toy:* shake twice, and lay one hill over the other.
7. Five lefts in a row. What next? *Toy:* bet, many times, only after five lefts. It is still half and half.
8. The last cone falls in the dark. Nobody knows where. *Toy:* drop it.

## what must be true

- every bounce is an independent fair choice. the toy never steers a cone to make a neater hill.
- after four branches the expected shares are 1, 4, 6, 4 and 1 sixteenths.
- each toy can replay a fixed seed for testing. over 100,000 test cones each share is within `0.01` of that.
- page 7 counts real drops that followed five lefts, and shows how many there were.
- the words say "about" for what many cones do, and never promise a result for one.
- the card says a real tree is not fair like this. it is a model.
- nothing is won or lost, and nothing looks like a gambling game.

## afterwards

The child can say why the middle fills up. You can say what "independent" means, and why streaks owe you nothing. Next: [quarter turn](11-quarter-turn.md).
