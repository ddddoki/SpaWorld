# J1 · Bench 1 · Perturb-Map


Accepted methods are GEARS, CPA, CellOT. Each accepted method completed all frozen folds for this assay and 12 epochs per fold.

GEARS, CPA and CellOT use matched population-expression folds. The CPA adaptation interpolates trained embeddings for held-out perturbations using GO features. GEARS uses training co-expression and GO graphs. CellOT uses action-conditioned ICNNs.

Three mice are held out separately. Repeated Visium spot endpoints are averaged within mouse.

Endpoint effect scores use log1p(100 × measured-panel expression fraction). Top-K genes are ranked by the measured effect after predictions are fixed. Direction includes the zero sign. JSD uses base-2 logarithms. Moran agreement and ligand–receptor colocalization are reported as separate measured structure components. The coverage table records unsupported metrics and partial unit coverage.

Where provided, ZeroDrift is measured in the method's own latent coordinates. Numeric comparisons across latent coordinate systems require a shared scale. The frozen suite preserves source locations and observation mass, so composition is evaluated with fixed source labels and unit mass where these labels exist.

Inputs use `SpaWorld-H3-Bench1-formal-v1`. Fit data are from `SpaWorld-J-blueprint-baselines-20261204-v1`. The fold table records random seeds, panel sizes, held-out observations, and input/output checksums.

Fold completion provenance is 9 prior results, 0 node1 completions, and 0 other completions after the prior run was paused. A node1 completion can continue training from a prior checkpoint.

See [scores](scores.tsv), [metric coverage](coverage.tsv), [fold verification](folds.tsv), [expression effect plot](effects.png), and [acceptance record](acceptance.json).
