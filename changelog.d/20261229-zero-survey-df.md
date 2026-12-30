### Fixed
- **No p-values from a survey design without degrees of freedom** (as many strata as PSUs, with
  `lonely_psu="adjust"`). `DifferenceInDifferences`, `TwoWayFixedEffects` (static and event study) and
  `LinearRegression` used the normal distribution, and `SunAbraham` a t-distribution with 1 degree of
  freedom. The variance is not identified for inference in such a design, so t-statistics, p-values
  and confidence intervals are now NaN, with a warning that names the reason, as in `StackedDiD`.
  Estimates and standard errors do not change.
