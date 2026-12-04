# J2 · Bench 4 · MASLD / MASH


Accepted methods are TERRA, Novae, CellWorld. Each accepted method completed all frozen folds for this assay and 12 epochs per fold.

TERRA, Novae + PerturbMLP and CellWorld use frozen public encoders and fitted residual heads in the common measured panel. TERRA zeroes the KO target when present in its input panel. Encoder coverage counts may include repeated encodings of a source.

The model is trained on OMIX010136 and tested on SCP3359. Primary expression and composition scores compare nine equally weighted healthy-source predictions with nine equally weighted measured MASH donors. Crossed comparisons are descriptive and average first within source donor.

Composition JSD uses carried-forward source labels and unit observation weights against the measured target proportions. It represents the source-composition persistence control across these baselines.

Endpoint effect scores use log1p(100 × measured-panel expression fraction). Top-K genes are ranked by the measured effect after predictions are fixed. Direction includes the zero sign. JSD uses base-2 logarithms. Moran agreement and ligand–receptor colocalization are reported as separate measured structure components. The coverage table records unsupported metrics and partial unit coverage.

Where provided, ZeroDrift is measured in the method's own latent coordinates. Numeric comparisons across latent coordinate systems require a shared scale.

Inputs use `SpaWorld-H3-fourbench-novae78-20261204-r1`. Fit data are from `SpaWorld-J-blueprint-baselines-20261204-v1`. The fold table records random seeds, panel sizes, held-out observations, and input/output checksums.

Fold completion provenance is 0 prior results, 1 node1 completions, 2 node2 completions, and 0 other completions after the prior run was paused. A completion on either node can continue training from a prior checkpoint.

See [scores](scores.tsv), [metric coverage](coverage.tsv), [fold verification](folds.tsv), [expression effect plot](effects.png), and [acceptance record](acceptance.json).
