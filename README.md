# ruin

An interactive bench for the gambler's ruin problem, written as a companion to OU M343 (Applications of Probability).

**Live page:** https://nihilisticiconoclast.github.io/ruin/

Two players share a pot of £a. Player 1 starts with £j and wins each £1 bet with probability p. Player 2 wins with probability q, and with probability r = 1 − p − q the bet is a draw and the stake is returned. The game ends when one player holds the whole pot.

## What it does

- Computes every quantity exactly: ruin probability, expected duration and its standard deviation, the median, and the expected duration conditioned on winning or on ruin. It uses first-step analysis, solved as tridiagonal linear systems, plus a forward sweep of the transition matrix for the full distribution of the duration.
- Simulates games in the browser and sets the results beside the exact values, with intervals.
- Draws the walk field: the exact probability P(Xₙ = i) as a heatmap, simulated paths on top, one game played out live, and the absorbed probability accumulating in bands above and below.
- Explains eight results, each updating with the current settings:
  1. First-step analysis and the auxiliary equation
  2. Draws change the duration (by a factor of 1/(p+q)) but never the outcome
  3. De Moivre's martingale ρ^Xₙ and optional stopping
  4. Wald's identity: the edge is charged per bet
  5. Bold play beats timid play in a subfair game (Dubins–Savage)
  6. The infinitely rich opponent: certain ruin with an infinite expected wait
  7. Conditioned on winning, the (p, q) and (q, p) walks have identical laws
  8. The quasi-stationary distribution and the geometric tail rate λ = r + 2√(pq)·cos(π/a)

## Build

None. `index.html` is a single self-contained page. It links the house Tunnel style (`tokens.css`, `tunnel-figure.js`) from the [cuddly-lamp](https://github.com/nihilisticiconoclast/cuddly-lamp) CDN and KaTeX from cdnjs. If either CDN fails to load, the page still works, with fallback styling and the maths shown as raw TeX.
