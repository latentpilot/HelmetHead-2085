[technical-report.md](https://github.com/user-attachments/files/37007577/technical-report.md)
# HelmetHead-2085 | Technical report

[Printable PDF](technical-report.pdf) · [Overview](../README.md) · [Provenance](provenance.md) · [Statistics](../data/fig09_summary.csv)

The ordinary-hat extension improved numerical class balance but changed object scale and framing. The median area ratio was 16.1888 / 1.6284 = 9.94. This is an area ratio, not a width ratio or a performance gain.

## 1. Task and sampling

A box represents a head, not a person’s entire body. **Helmet** indicates a safety helmet. **No Helmet** includes bare heads and ordinary hats. Ordinary hats are hard negatives for Helmet but labelled targets for No Helmet, not background. The labels do not establish equipment fit or regulatory compliance.

The base and extension contain 2,085 distinct file digests. Byte-level uniqueness does not exclude near-duplicates. The extension deliberately targets a prototype error; its class frequencies do not estimate workplace prevalence.

![Figure 2: Object labels and image composition](../assets/fig02.jpeg)

*Figure 2.* Both classes occur in 126 images. Image counts therefore cannot substitute for head counts. [Figure 3](../assets/fig03.jpeg) shows the 303 additional No Helmet boxes.

## 2. Scene density

The median image contains one annotated head, but the mean is 2.27. A manually confirmed group photograph accounts for the maximum of 42 and was retained. Only 37 images contain ten or more labelled heads.

![Figure 4: Frequency and cumulative distributions of heads per image](../assets/fig04.jpeg)

*Figure 4.* The histogram pools counts of ten or more; the cumulative distribution retains the full range.

![Figure 5: Per-image distributions and means by source](../assets/fig05.jpeg)

*Figure 5.* Mean density ranges from 1.06 to 2.56 heads per image. The hat subset’s box collapses to a line because both quartiles equal one.

## 3. What changed beyond class balance?

Pooling all No Helmet boxes masks the distinction between the original examples and the extension. The three-way comparison below separates them without introducing a third training class.

| Box-level statistic | Helmet | Base No Helmet | Ordinary hats |
|---|---:|---:|---:|
| Boxes | 3,395 | 1,037 | 303 |
| Median image area covered | 1.58% | 1.63% | 16.19% |
| Median pixel width / height | 0.821 | 0.846 | 0.860 |
| Horizontal centre IQR | 0.316 | 0.357 | 0.070 |
| Vertical centre IQR | 0.177 | 0.166 | 0.140 |
| Median distance to image centre | 0.279 | 0.302 | 0.198 |

**Scale.** Even the lower quartile of ordinary-hat area (8.47%) exceeded the upper quartile of Base No Helmet (4.28%). Median aspect ratios were similar.

**Position.** Horizontal medians were close to 0.5, but the middle half of ordinary-hat centres occupied just 7.05% of image width, versus 35.72% for Base No Helmet. The horizontal interquartile range was 80.3% narrower.

**Scene composition.** One labelled head appeared in 271 of 285 extension images (95.09%) versus 839 of 1,800 base images (46.61%). These are image-level proportions, not shares of boxes.

[Figure 9 — six empirical cumulative distributions (PDF)](../assets/fig09.pdf)

For normalized YOLO centre coordinates `(x, y)` and dimensions `(w, h)` in a `W × H` image, area percentage is `100wh`, pixel aspect ratio is `wW / (hH)` and centre distance is `sqrt((x−0.5)² + (y−0.5)²)`. The origin is top left. IQR is Q3 minus Q1. Compute ratios from the unrounded CSV, not the displayed table. Panels a–e weight boxes equally; panel f weights images equally.

<details>
<summary>Figures 6–8 · Geometry, location and scale by detection class</summary>

![Figure 6: Box geometry distributions on logarithmic horizontal axes](../assets/fig06.jpeg)

![Figure 7: Head centres in a 20 by 20 grid, normalized within class on a shared colour scale](../assets/fig07.jpeg)

![Figure 8: Box dimensions, vertical position and original pixel area](../assets/fig08.jpeg)

Pixel-area bins use original image dimensions, not resized model inputs.

</details>

## 4. Evaluation plan — not yet run

Group near-duplicate scenes before splitting. Reserve separate construction and ordinary-hat test sets. Compare base-only training against base plus training-only hats with matched initialization, update budgets, augmentation settings and seeds.

Choose a shared confidence threshold on validation data. Count each held-out ordinary-hat head once if a Helmet prediction overlaps it at IoU ≥ 0.50. Divide by all held-out ordinary-hat heads. Also report No Helmet recall on hats and Helmet recall on construction images: predicting nothing must not count as success.

Break results down by box size and horizontal position, reporting sample counts. Source and headwear type vary together, so these descriptive differences do not establish that a model uses size or position as a shortcut.
