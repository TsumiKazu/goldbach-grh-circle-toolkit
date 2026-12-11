# Attribution for `QuadraticInertPrimeKit`

- **Contributor and license.** `TsumiKazu`, Apache-2.0.
- **Module and example.** [QuadraticInertPrimeKit.lean](../../lean/GoldbachCircleToolkit/QuadraticInertPrimeKit.lean) and [QuadraticInertPrimeKitDemo.lean](../../lean/Examples/QuadraticInertPrimeKitDemo.lean).
- **Sources.** The base-change argument is the standard one: push the order along
  `Z -> ZMod p`, identify the kernel with the principal ideal `(p)`, and use that the
  base-changed algebra is a field exactly when the discriminant is not a square modulo `p`
  (`QuadraticAlgebra.isField_iff_not_isSquare_discr`). The per-coordinate computation of
  `mapRingHom` (`re` and `im` projections, and the resulting kernel description) is proved
  here from the definition; `Mathlib` states `norm_mapRingHom` and `trace_mapRingHom` but not
  the coordinate pair.
- **Relation to existing repository content.** This module pairs with the merged
  `QuadraticNormPrimeKit`, which proves that a *prime norm* forces a prime element. The two
  together cover both ways a rational prime can behave in a quadratic order: split/ramified
  (norm `p`) and inert (norm `p^2`). The inert case is not covered by
  `QuadraticNormPrimeKit` because the element in question is the rational prime itself, whose
  norm is `p^2`, not `p`.
- **Implementation note.** Current `Mathlib` provides a `Field` instance on
  `QuadraticAlgebra (ZMod p) a b` under `[Fact (¬ IsSquare (discr a b))]`, but does *not*
  propagate the derived classes (`NoZeroDivisors`, `IsDomain`, `IsLeftCancelMulZero`) for that
  base-changed algebra, so `mul_eq_zero` and `mul_left_cancel₀` are unavailable. The proof
  therefore uses the structure projection `IsField.mul_inv_cancel` directly, which bypasses
  typeclass search. Axioms used are the three standard ones.
- **Model and harness.** `deepseek-flash` through `deepseek-harness` assisted the formalization.
  The pinned Lean `4.36.0` compiler together with the `#print axioms` audit provides the
  verification evidence.
