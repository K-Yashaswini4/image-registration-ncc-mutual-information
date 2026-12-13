# Image Registration with NCC, Joint Entropy and QMI

MATLAB code for intensity-based image alignment. The first script recovers an unknown rotation by searching over angles. It scores each candidate with three similarity measures: normalized cross-correlation, joint entropy and quadratic mutual information. The second script estimates an affine transform from manually selected control points.

Course assignment, CS 663 (Digital Image Processing), IIT Bombay.

## Rotation recovery (`HW1_Q5new.m.txt`)

Image J2 is rotated by 28.5 degrees to give J3. J3 is then rotated back by every angle from -45 to 45 degrees in 1-degree steps, and each result is compared with the reference image J1 using:

- **Normalized cross-correlation (NCC)**, which is maximized at alignment;
- **Joint entropy (JE)** of the joint intensity histogram, which is minimized at alignment;
- **Quadratic mutual information (QMI)**, which is maximized at alignment.

Plotting each measure against the angle shows where it reaches its optimum. The joint histogram at the best angle is also plotted. The experiment shows the main advantage of the histogram-based measures: they still find the right angle when the two images have different intensity mappings, a case in which NCC fails.

Outputs: `all parameters.jpg` (the three measures against angle), `joint histogram.jpg` and `all images.jpg` (J1, J2 and J3).

## Affine registration from control points (`Q6_a.m.txt`)

Twelve corresponding points are selected in the two images with `ginput`. They form an over-determined linear system $Ap = b$, which is solved for the six affine parameters with the pseudo-inverse. The first image is then warped into the frame of the second with `imwarp` for comparison.

## Running

Rename the scripts from `.m.txt` to `.m`, place the input images in the same folder (adjusting the `imread` paths if needed) and run them in MATLAB. The Image Processing Toolbox is required.
