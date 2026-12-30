[README.md](https://github.com/user-attachments/files/37006192/README.md)
# Data-Centric Helmet Detection

A prototype mistook ordinary hats for safety helmets. I added 285 images of ordinary hats to address that failure, then checked what else changed in the dataset.

**The new examples were also much larger.** The median ordinary-hat box covered 16.19% of the image, versus 1.63% for heads without safety helmets in the base collection. That 9.94× difference makes object size a potential confounder when testing whether the detector learned to distinguish headwear.

[Technical report](docs/technical-report.md) · [Source records](docs/provenance.md) · [Distribution plots (PDF)](assets/fig09.pdf) · [Summary statistics](data/fig09_summary.csv)

## HelmetHead-2085

| Collection | Images | Helmet | No Helmet | Total boxes |
|---|---:|---:|---:|---:|
| Base | 1,800 | 3,395 | 1,037 | 4,432 |
| Ordinary hats | 285 | 0 | 303 | 303 |
| **Total** | **2,085** | **3,395** | **1,340** | **4,735** |

![No Helmet annotations increased from 1,037 to 1,340 while Helmet remained at 3,395.](assets/fig03.jpeg)

## What I built

- Drew head-level bounding boxes independently, including 3,248 boxes on images originally distributed for vest detection.
- Recovered the source of all 1,800 base images using file hashes, archived download records and Meta Kaggle.
- Compared box size, position and scene density across sources to design a more informative detector evaluation.

**Status:** Dataset analysis complete. The No Helmet share rose from 23.4% to 28.3%; whether this reduces false helmet predictions remains untested. This repository shares aggregate evidence, not photographs, individual labels or model weights.
