<!-- umbrella-banner -->
<p align="center"><img src=".github/banner-figure.png" alt="A Stirling Recurrence Step That Breaks Half-Plane Stability" width="100%"></p>
<!-- /umbrella-banner -->

# A Stirling recurrence step that does not preserve stability

One explicit polynomial showing that the recurrence steps do not preserve the left half-plane. This does not refute Deb-Sokal Conjecture 7.5. Lean checks everything except the Routh-Hurwitz criterion.

- Paper: [paper.pdf](paper.pdf)
- Verify: `lake exe cache get && lake env lean StepCounterexample.lean` (Lean and Mathlib are both pinned to v4.36.0)
- Collection: [lean-conjecture-notes](https://github.com/josephreggy23-coder/lean-conjecture-notes)

Not peer reviewed. Priority is not asserted; corrections are welcome through issues.
