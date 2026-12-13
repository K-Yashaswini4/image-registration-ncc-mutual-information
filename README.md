# 🧭 Image Registration: NCC, Joint Entropy & QMI

MATLAB implementations of **intensity-based image alignment**. A rotated image is re-aligned by searching over angles and scoring each candidate with three similarity measures, and a second experiment fits an **affine transform** from hand-picked control points using least squares.

> Course assignment · CS 663 (Digital Image Processing), IIT Bombay

---

## 1️⃣ Rotation recovery with similarity measures (`HW1_Q5new.m.txt`)

1. Take two images J1 and J2; rotate J2 by **28.5°** to get J3.
2. For every θ ∈ [−45°, 45°] in 1° steps, rotate J3 by θ and compare with J1 using:
   - **Normalised Cross-Correlation (NCC)**: peaks at alignment
   - **Joint Entropy (JE)**: from the joint intensity histogram, minimised at alignment
   - **Quadratic Mutual Information (QMI)**: maximised at alignment
3. Plot each measure against θ and pick the optimum. The joint histogram at the best angle is also visualised.

This shows why histogram-based measures (JE, QMI) still work when the two images have **different intensity mappings**, where NCC fails.

| Output | |
|---|---|
| `all parameters.jpg` | NCC / JE / QMI vs. rotation angle |
| `joint histogram.jpg` | Joint histogram at the optimal angle |
| `all images.jpg` | J1, J2 and the rotated J3 |

## 2️⃣ Affine registration from control points (`Q6_a.m.txt`)

1. Select **12 corresponding points** in two images with `ginput`.
2. Stack them into an over-determined linear system **A·p = b** and solve for the 6 affine parameters with the **pseudo-inverse**.
3. Warp image 1 onto image 2's frame with `imwarp` and compare.

## ▶️ Running

Rename the scripts to `.m`, put your images in the same folder (update the `imread` paths), and run in MATLAB (Image Processing Toolbox required).

## 🧰 Tech

`MATLAB` · `Image Processing Toolbox`
