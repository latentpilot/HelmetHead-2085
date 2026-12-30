# HelmetHead-2085 | Safety Helmet Detection

HelmetHead-2085 is a manually annotated computer vision dataset for safety helmet detection in construction and industrial environments. It contains 2,085 images and 4,735 independently annotated bounding boxes across two classes: Helmet and No Helmet.
The project focuses on data-centric AI through multi-source dataset curation, manual annotation, data quality assurance, and exploratory data analysis. An additional collection of 285 ordinary-hat images was curated to address false-positive detections caused by visually similar headwear.

[Technical report](docs/technical-report.md) · [Sources](docs/provenance.md) · [Statistics](data/fig09_summary.csv)

## Annotations and availability

Each YOLO row describes one head: `class_id x_center y_center width height`, with coordinates normalized to the image. Ordinary hats are labelled **No Helmet**, not background. The three analysis groups are not three training classes.

| Research subset | Images | Helmet | No Helmet | Boxes |
|---|---:|---:|---:|---:|
| Base | 1,800 | 3,395 | 1,037 | 4,432 |
| Ordinary hats | 285 | 0 | 303 | 303 |
| **Total** | **2,085** | **3,395** | **1,340** | **4,735** |

This release includes nine figures and aggregate statistics. The counts describe the research collection. Photographs and per-image YOLO files are not included. [Source records and rights status](docs/provenance.md).

![No Helmet annotations increased from 1,037 to 1,340.](assets/fig03.png)

## What the data show

- I traced all 1,800 base images to three Kaggle releases and independently drew the head boxes.
- The middle 50% of ordinary-hat centres spanned only 7.05% of image width, versus 35.72% for base No Helmet boxes.
- The extension increased the No Helmet share from 23.4% to 28.3%. Whether it reduces false helmet predictions remains untested. [See the six distribution plots](assets/fig09.pdf).
