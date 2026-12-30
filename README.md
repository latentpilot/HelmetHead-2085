# HelmetHead-2085 | Safety Helmet Detection

I built HelmetHead-2085 to detect whether each person in a construction scene is wearing a safety helmet. I manually drew **4,735 head-level bounding boxes across 2,085 images** and used Python to reconstruct the collection, verify its sources and analyse the annotations.

[Technical report](docs/technical-report.md) · [Data sources](docs/provenance.md) · [Summary statistics](data/fig09_summary.csv) · [Distribution plots (PDF)](assets/fig09.pdf)

## Why ordinary hats matter

An early detector sometimes mistook ordinary hats for safety helmets. To study that error, I collected and annotated 285 additional images of people wearing ordinary hats. These examples are hard negatives for the helmet class: they look similar to protective headwear but still require a `no_helmet` box.

| Collection | Images | `helmet` | `no_helmet` | Total boxes |
|---|---:|---:|---:|---:|
| Base collection | 1,800 | 3,395 | 1,037 | 4,432 |
| Ordinary hats | 285 | 0 | 303 | 303 |
| **Total** | **2,085** | **3,395** | **1,340** | **4,735** |

![The ordinary-hat extension increased the no_helmet share from 23.4% to 28.3% while the helmet count stayed at 3,395.](assets/fig03.png)

## Annotation and provenance

Each YOLO row describes one head: `class_id x_center y_center width height`. Coordinates and dimensions are normalized to the image. Class `0` is `helmet`; class `1` is `no_helmet`, including bare heads and ordinary hats. In 126 images, both classes appear together.

I matched all 1,800 base images to three local archives using SHA-256 file hashes, then verified the dataset and version IDs against Meta Kaggle. The largest source was originally labelled for safety vests. I drew 3,248 new head boxes on 1,267 of its images rather than converting the vest labels.

## What changed besides class balance?

The extension added 29.2% more `no_helmet` boxes, but it also changed how people appeared in the images.

| Measure | Base collection | Ordinary hats |
|---|---:|---:|
| Median image area covered by a `no_helmet` box | 1.63% | 16.19% |
| Horizontal span of the middle 50% of `no_helmet` box centres | 35.72% | 7.05% |
| Images with one annotated head | 46.61% | 95.09% |

The median ordinary-hat box occupied **9.94 times** the image area of a typical base `no_helmet` box, calculated from unrounded medians. The new examples were also more centrally framed. A detector could use size or position as a clue instead of learning the difference between headwear types.

<details>
<summary>Compare box size, position and scene density across groups</summary>

![Six cumulative distributions comparing head size, shape, location and image-level annotation density.](assets/fig09.png)

Panels (a)–(e) compare individual boxes. Panel (f) counts each image once.

</details>

## Evaluation status

These findings describe the data, not a gain in accuracy. The next experiment will compare training with and without ordinary hats on the same held-out scenes. The key question is whether fewer hats are mistaken for helmets **without missing more real helmets**, especially for small or off-centre heads.

## Data availability

The linked report, figures and aggregate statistics document the research collection. They do not include the photographs or individual YOLO files. See [source records and redistribution status](docs/provenance.md) for the recorded licences and unresolved permissions.
