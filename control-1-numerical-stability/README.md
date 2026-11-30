# Numerical stability of algorithms for f(a,b) = a³ − b³

Numerical Methods coursework, Universidad del Pacífico, 2026-II.

## Problem
Three algorithms (direct, factored and symmetric) compute the same value
$a^3 - b^3$ in exact arithmetic. Using first-order differential error
analysis (Stoer–Bulirsch), I separate the effect of input errors from
accumulated rounding errors, and compare the algorithms when $a \to b$
and when $a \to -b$.

## Approach
- Each algorithm written as a composition of elementary functions, with
  its Jacobians and remaining maps.
- Conditioning of the problem (relative condition number) vs. stability
  of each algorithm.
- Float64 experiment against `decimal` high-precision references, using
  two families of inputs that approach the critical regimes.

## Key result
Near $a \approx b$ the problem itself is ill-conditioned: the relative
condition number $\kappa_c = 3(|a|^3+|b|^3)/|a^3-b^3| \sim 2|a|/|a-b|$
blows up, so input errors are amplified whatever the algorithm. On top
of that, the direct algorithm (A) loses further digits to catastrophic
cancellation in $v - z$, with rounding error growing like $\kappa_c u$.
The factored (B) and symmetric (C) algorithms compute $a-b$ first, where
the subtraction is exact for close inputs, and then only add positive
terms (for $a,b>0$), so their rounding error stays $O(u)$ regardless of
$|a-b|$. B and C are therefore stable and A is not, but no algorithm can
fix an ill-conditioned problem: their total error is dominated by the
unavoidable input error. For $a \approx -b$ the problem is
well-conditioned ($\kappa_c \to 3$) and all three algorithms are accurate.

## How to run
Open the notebook in Colab (badge at the top of the notebook) and run
all cells.

## Files
- `control_1_stability.ipynb`: Python experiment (symbolic and numerical)
- `control_1.pdf`: written report (LaTeX)
