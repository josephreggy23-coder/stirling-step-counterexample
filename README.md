<!-- umbrella-banner -->
<p align="center"><img src=".github/banner.png" alt="Stirling Step: verify track" width="100%"></p>

# A Stirling recurrence step that does not preserve stability

One explicit polynomial showing that the recurrence steps do not preserve the left half-plane. This does not refute Deb-Sokal Conjecture 7.5. Lean checks everything except the Routh-Hurwitz criterion.

- Paper: [paper.pdf](paper.pdf)
- Verify: `lake exe cache get && lake env lean StepCounterexample.lean`
- Collection: [leanconjectures](https://github.com/josephreggy23-coder/leanconjectures)

Not peer reviewed. Priority is not asserted; corrections are welcome through issues.
