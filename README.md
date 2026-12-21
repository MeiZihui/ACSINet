# ACSINet

**An adaptive context and cross-scale interaction network for medical image segmentation**

Zihui Mei, Han Gao, Haojie Jia, Xiangdong Guo and Jiansheng Wu  
School of Computer and Software Engineering, University of Science and Technology Liaoning, Anshan, China

ACSINet combines convolutions and Kolmogorov–Arnold networks in a U-shaped encoder–decoder. We study how spatial detail from shallow layers and semantic information from deeper layers can be combined to segment glands, breast lesions, colorectal polyps and skin lesions.

## Validation results

Each entry gives the mean ± standard deviation across five independent runs. The image counts cover the full set used in each experiment, including training and validation images. Dataset names link to the original publications or challenge page.

| Dataset | Target | Images used | Dice (%) | IoU (%) |
| --- | --- | ---: | ---: | ---: |
| [GlaS](https://doi.org/10.1016/j.media.2016.08.008) | Colorectal glands | 165 | 94.70 ± 0.22 | 89.93 ± 0.41 |
| [BUSI](https://doi.org/10.1016/j.dib.2019.104863) | Breast lesions | 647 | 83.50 ± 0.49 | 72.05 ± 0.62 |
| [CVC-ClinicDB](https://doi.org/10.1016/j.compmedimag.2015.02.007) | Colorectal polyps | 612 | 92.49 ± 0.33 | 86.09 ± 0.52 |
| [ISIC2018](https://challenge.isic-archive.com/data/) | Skin lesions | 2694 | 90.64 ± 0.26 | 83.05 ± 0.44 |

For each run, we randomly assigned 80% of the images to training and 20% to validation. The same seed controlled the split and training. Configurations compared under a given seed used the same images. We selected checkpoints using validation Dice and evaluated them on the same validation set.

## How the network combines features

- **Adaptive Context Encoding (ACE)** uses efficient multi-scale attention to combine directional context with local features at each of the four encoder stages.
- **Cross-Scale Interaction Bridge (CSIB)** applies spatial modulation and channel recalibration at each level. A single set of learned scale weights combines the four levels at each target resolution.
- **Difference-guided Spatial Skip Fusion (DSSF)** generates a spatial gate from the decoder features and their absolute differences from the skip features. The gate assigns complementary weights to the two inputs at each location.

## Using the aggregate results

The accompanying data package contains two UTF-8 CSV files. It covers the experiments conducted for this study. Cross-study comparisons from Tables 2 and 3 are excluded.

| File | Contents |
| --- | --- |
| `Datasets.csv` | Four rows from Table 1 with the modality, image count and target for each dataset. |
| `Experiments.csv` | 248 records from Tables 4–10. Each record gives the mean and standard deviation for one configuration, dataset and metric within a table. |

To find the values shown above, filter `Experiments.csv` to `Table = 4` and `Configuration = ACSINet`. For a comparison of skip fusion strategies on BUSI, filter to `Table = 9` and `Dataset = BUSI`.

| Manuscript table | Experiment |
| --- | --- |
| 4 | Removal of ACE, CSIB or DSSF |
| 5–6 | BCE, Dice loss and their weighted combination |
| 7–8 | Reproduced U-KAN baseline, module replacements and mechanism controls |
| 9–10 | Skip connections, region overlap and boundary quality |

`Row` counts data rows from 1 within each manuscript table. Some configurations recur across tables. These entries refer to the same experiments and should not be pooled as extra runs. In Table 4, removing DSSF also removes the corresponding skip inputs. The configuration labeled `DSSF w/o Difference` retains the skip inputs in the final fusion.

Dice, IoU and Boundary-F1 are percentages, with standard deviations in percentage points. Higher scores indicate closer agreement. Boundary-F1 uses exact pixel matching. HD95 and ASSD are distances in pixels, for which lower values indicate closer contours.

## Data and code availability

The results are rounded aggregate statistics. Individual runs cannot be reconstructed from the means and standard deviations. The package excludes training logs, split assignments, predictions, implementation code and trained model weights. The original images and annotations are distributed by the dataset providers under their respective terms.

## Contact

For questions about the study or the reported results, contact [Jiansheng Wu](mailto:ssewu@163.com).
