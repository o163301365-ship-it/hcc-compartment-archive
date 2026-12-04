# Compartment composition and within-compartment predictability

Arrays and tables for the patient-held-out histology comparison on eight pretreatment hepatocellular carcinoma cases from Zenodo record 19123188 (doi:10.5281/zenodo.19123188).

The source slides and count matrices stay in that record. This archive adds the cyclic split, the fixed 2000-gene order, the saved prediction arrays, and the gene-wise tables.

## Cyclic split

`cyclic_split.csv` has one row per fold. Patient order is 71, 72, 73, 74, 83, 84, 85, 86. The test patient is the current position, the validation patient is the next position, and the other six train. Fold 8 tests patient 86 and validates on patient 71. Training, validation, and test patients do not overlap. The eight training sets do overlap, so the folds are not eight independent replications.

## Genes

`genes.csv` lists 2000 symbols. `gene_index` 0 is the first axis of every prediction array. The order is the order used to train and score the models. It was not reselected inside this cohort.

## Predictions

Each file is `float32` with shape `(2000, 80, 64)`.

| Directory | Contents |
| --- | --- |
| `predictions/A0/seed42` | Paired model used for the gene tables. Training seed 42. |
| `predictions/A0/seed43` | Same paired model, training seed 43. No matched shuffle. |
| `predictions/A0/seed44` | Same paired model, training seed 44. No matched shuffle. |
| `predictions/shuffle/seed42` | Within-compartment shuffle. Training seed is 42. This seed is the permutation seed. |
| `predictions/shuffle/seed43` | Same training seed 42, permutation seed 43. |
| `predictions/shuffle/seed44` | Same training seed 42, permutation seed 44. |

There are 14 slides: 71_2, 71_3, 72_2, 72_3, 73_2, 73_3, 74_2, 74_3, 83_2, 84_1, 84_2, 85_2, 86_2, 86_3. One array is one slide. Empty cells are present in the array and are not tissue. Measured expression grids are not copied here; the gene tables store the correlations computed against them.

## Gene tables

Raw-count scale, `log(1+x)` of counts, A0 training seed 42 against the three shuffle predictions:

| File | Contents |
| --- | --- |
| `tables/per_patient_gene.csv` | One row per patient and gene. |
| `tables/gene_delta_summary.csv` | Per-gene counts of positive patient-level differences. |
| `tables/gene_class.csv` | Exploratory class of each gene. |
| `tables/class_counts.csv` | 215, 695, 411, 479, plus 200 genes that are not estimable. |
| `tables/class_sensitivity.csv` | Nearby patient and standard-deviation thresholds. |
| `tables/patient_summary.csv` | Per-patient gene medians and null counts. |

Class names in the tables:

| Name in the table | Meaning |
| --- | --- |
| 区内配对型 | Exploratory within-compartment pairing |
| 混合型 | Exploratory mixed |
| 区域组成主导型 | Composition-dominated |
| 当前不可预测型 | No detectable predictability under this cohort and rule |
| 不可估计 | Correlation undefined |
| 证据不足 | Fewer than six estimable patients |

Library-size rescoring uses the same saved predictions and the same three shuffle models. Only the measurements change, to `log(1 + count / total_UMI * 10000)` with the total taken over all genes in the spot. Those tables are `tables/libnorm_per_patient_gene.csv`, `tables/libnorm_gene_class.csv`, `tables/libnorm_class_counts.csv`, and `tables/libnorm_summary.json`. The model was not retrained on the normalized values. This rescoring gives 99, 117, 765, and 819 in the four classes, 1245 genes with a positive eight-patient median advantage, and 60 genes positive in all eight patients.

## Mask counts

`mask_counts.csv` counts the saved integer masks. Code 0 is empty, 1 tumor, 2 adjacent liver, 3 stroma, and 4 mixed. Tissue is codes 1+2+3. Mixed is 0 on all 14 slides. Per-cell class fractions were not saved, so 60% and 70% purity are not recounted here.
