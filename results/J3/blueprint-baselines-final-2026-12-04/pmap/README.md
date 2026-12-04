# J3 · Bench 1 · Perturb-Map


Accepted methods are Moscot, NRDO. Each accepted method completed all frozen folds for this assay and 12 epochs per fold.

Moscot fits action-conditioned predictions from landmark transport. Perturb-FISH uses expression-only transport. The NRDO-inspired project baseline uses an action-conditioned continuous-field operator and uses an expression-only reaction operator without spatial neighborhoods.

Three mice are held out separately. Repeated Visium spot endpoints are averaged within mouse.

Endpoint effect scores use log1p(100 × measured-panel expression fraction). Top-K genes are ranked by the measured effect after predictions are fixed. Direction includes the zero sign. JSD uses base-2 logarithms. Moran agreement and ligand–receptor colocalization are reported as separate measured structure components. The coverage table records unsupported metrics and partial unit coverage.

Where provided, ZeroDrift is measured in the method's own latent coordinates. Numeric comparisons across latent coordinate systems require a shared scale.

Inputs use `SpaWorld-H3-Bench1-formal-v1`. Fit data are from `SpaWorld-J-blueprint-baselines-20261204-v1`. The fold table records random seeds, panel sizes, held-out observations, and input/output checksums.

Fold completion provenance is 6 prior results, 0 node1 completions, 0 node2 completions, and 0 other completions after the prior run was paused. A completion on either node can continue training from a prior checkpoint.

See [scores](scores.tsv), [metric coverage](coverage.tsv), [fold verification](folds.tsv), [expression effect plot](effects.png), and [acceptance record](acceptance.json).
