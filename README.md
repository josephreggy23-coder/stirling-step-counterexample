<!-- umbrella-banner -->
<p align="center"><img src=".github/banner-figure.png" alt="A Stirling Recurrence Step That Breaks Half-Plane Stability" width="100%"></p>
<!-- /umbrella-banner -->

# A Stirling recurrence step that does not preserve stability

One explicit polynomial showing that the recurrence steps do not preserve the left half-plane. This does not refute Deb-Sokal Conjecture 7.5. Lean checks everything except the Routh-Hurwitz criterion.

At n = 4, `p = x(100x² + 2x + 100)` has its nonzero roots in the open left half-plane. The step sends it to `x(11000x³ + 1044x² + 4214x + 500)`, whose cubic factor fails the Routh-Hurwitz condition because 1044 · 4214 < 11000 · 500.

In [StepCounterexample.lean](StepCounterexample.lean):

- `step_p`: the image of `p` under the n = 4 step
- `p_stable`: the nonzero roots of `p` have negative real part
- `routh_fails`: the inequality 1044 · 4214 < 11000 · 500

Links:

- Paper: [paper.pdf](paper.pdf)
- Verify: `lake exe cache get && lake env lean StepCounterexample.lean` (Lean and Mathlib are both pinned to v4.36.0)
- Collection: [lean-conjecture-notes](https://github.com/josephreggy23-coder/lean-conjecture-notes)

Not peer reviewed. Priority is not asserted; corrections are welcome through issues.
