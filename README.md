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

## Build

None. `index.html` is a single self-contained page. It links the house Tunnel style (`tokens.css`, `tunnel-figure.js`) from the [cuddly-lamp](https://github.com/nihilisticiconoclast/cuddly-lamp) CDN and KaTeX from cdnjs. If either CDN fails to load, the page still works, with fallback styling and the maths shown as raw TeX.
