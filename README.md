# ruin

An interactive bench for the gambler's ruin problem, written as a companion to OU M343 (Applications of Probability).

**Live page:** https://nihilisticiconoclast.github.io/ruin/

Two players share a pot of £a. Player 1 starts with £j and wins each £1 bet with probability p. Player 2 wins with probability q, and with probability r = 1 − p − q the bet is a draw and the stake is returned. The game ends when one player holds the whole pot.

## What it does

- Computes every quantity exactly: ruin probability, expected duration and its standard deviation, the median, and the expected duration conditioned on winning or on ruin. It uses first-step analysis, solved as tridiagonal linear systems, plus a forward sweep of the transition matrix for the full distribution of the duration.
- Simulates games in the browser and sets the results beside the exact values, with intervals.
- Draws the walk field: the exact probability P(Xₙ = i) as a heatmap, simulated paths on top, one game played out live, and the absorbed probability accumulating in bands above and below.
- On the first tab (`#bench`), explains eight results, each updating with the current settings:
  1. First-step analysis and the auxiliary equation
  2. Draws change the duration (by a factor of 1/(p+q)) but never the outcome
  3. De Moivre's martingale ρ^Xₙ and optional stopping
  4. Wald's identity: the edge is charged per bet
  5. Bold play beats timid play in a subfair game (Dubins–Savage)
  6. The infinitely rich opponent: certain ruin with an infinite expected wait
  7. Conditioned on winning, the (p, q) and (q, p) walks have identical laws
  8. The quasi-stationary distribution and the geometric tail rate λ = r + 2√(pq)·cos(π/a)

### Second tab: the recurrence (`#recurrence`)

An explainer for linear second-order recurrence relations, the equation behind every exact number on the bench:

- **The rule:** beads on a string, each one the weighted average of its neighbours, pinned at both ends. Iterating from flat is exactly P(ruined within k bets), so the settling string is the game being played from every start at once. It settles in about a² sweeps, for the same diffusive reason that a fair game from £j lasts j(a − j) bets.
- **The guess:** try λ^i. The auxiliary quadratic has roots 1 and ρ, giving two building blocks; two pins fix the blend. The roots coincide when p = ½, which is why the fair case is a straight line. A gallery shows the same algebra in Fibonacci, an AR(2) series, the fair ruin line and the fair duration parabola.
- **Why both ends:** march the rule from one end and the growing root amplifies any launch error by (1 − ρ^a)/(1 − ρ).
- **The revelation:** from the middle, P(win) = 1/(1 + ρ^(a/2)), a logistic in z = (a/2)·ln ρ. That is why a 49% coin gives a 40% win chance in a £20 pot but 1.8% in a £200 pot. It includes a contour map over coin and pot size, a data collapse onto the logistic curve (the Elo connection), and the race between luck (σ√n) and edge (|p − q|·n).
- **The load:** the +1 per bet turns the straight line into the parabola i(a − i), the shape of a suspension-bridge cable.

### Third tab: the atlas (`#atlas`)

Three contour maps, each drawn exactly from the formulas, with hover readouts:

- **Head start** (coin × starting money): with a 49% coin, even money needs £183 of £200. Against the odds, what matters is the distance to the target in units of ℓ = 1/ln ρ, not the money already held.
- **Draws** (p × q, with r = 1 − p − q): every who-wins contour is a ray from the origin, because only q/p matters. Duration contours cut across the rays. Click to set your own ray.
- **Bold play** (share of target × coin): bold play's success probability is Salem's singular function, so its contours are fractal. A dashed line shows where £1 bets reach even money, and staircase charts show the self-similarity Q(x/8) = p³Q(x).

### Fourth tab: the first return (`#return`)

Takes the two barriers away and asks whether the walk ever gets back to where it started. Six animated pictures follow Section 8.2 of M343 Book 3, in the book's order:

1. **Two questions about one walk.** First returns (f) add up to a probability. Visits (u) add up to an average count, which is why U(s) isn't a p.g.f.
2. **Cut every walk at its first return.** All 20 six-step walks that end at home, cut and sorted into piles of 2 × 6, 2 × 2 and 4 × 1. That is u₆ = f₂u₄ + f₄u₂ + f₆u₀.
3. **The s is only a time stamp.** F(s)U(s) as a multiplication table, with everything that finishes at the same time on one diagonal.
4. **Every total is rebuilt except the first.** The diagonals refill every uₙ apart from the 1 at the start, so F(s)U(s) = U(s) − 1.
5. **Roll out the 1.** A strip of area (1 − F)·U = 1 gets longer and thinner as s rises to 1, so f = 1 exactly when Σuₙ is infinite.
6. **Only the fair walk is sure to come home.** Slide the coin: f = 1 − |p − q| and Σuₙ = 1/|p − q|.

Underneath: the same result from the geometric series 1 + f + f² + …, where Section 8.3 goes next, and what is exact. Pictures 2 to 5 are exact. The forty walks in pictures 1 and 6 are simulated from a fixed seed, so they look the same on every visit.

### Fifth tab: the chain (`#chain`)

Why n-step transition probabilities come from multiplying matrices, and how the gambler fits in. The example is a made-up weather chain with three states: sun, cloud and rain.

1. **The loom.** 300 threads, 100 starting in each state, so one thread is a 1% chance. Colour is where a thread started, and its lane is the weather that day. Under the loom are all the matrices from P⁰ to P⁷, and the multiplication for the current day worked through cell by cell. Play it, step it, drag it, or point at any cell to pick out its threads.
2. **Pause on any day.** Choose which day in between to split at. The two matrices change and the answer doesn't, which is the Chapman–Kolmogorov equations.
3. **When you don't know where you start.** The initial distribution a⁽⁰⁾ is a point you can drag round a triangle, and a⁽ⁿ⁾ = a⁽⁰⁾Pⁿ is worked out as a blend of the three rows.
4. **No memory.** The Markov property, seen in the threads: everything in one lane splits the same way next day, whatever its colour.
5. **Where it settles.** The stationary distribution π = πP, the mean return times 1/πⱼ, and a gap between two starts that halves every day because the second eigenvalue is 0.5.
6. **Two ways to remember for ever.** A chain with period 3 and a chain with two absorbing states, for what "aperiodic" and "irreducible" rule out.
7. **The gambler is a chain too.** His transition matrix, its powers and its limit. A row on the left gives the bench's walk field, and a column on the right gives the recurrence tab's sweeps.

Every matrix is computed in the browser by repeated multiplication. Threads have to be whole, so the pictures round each chance to a whole 1%.

## Build

None. `index.html` is a single self-contained page. It links the house Tunnel style (`tokens.css`, `tunnel-figure.js`) from the [cuddly-lamp](https://github.com/nihilisticiconoclast/cuddly-lamp) CDN and KaTeX from cdnjs. The fifth tab also loads the italic of Fraunces from jsDelivr. If any of these fail to load, the page still works, with fallback styling and the maths shown as raw TeX.
