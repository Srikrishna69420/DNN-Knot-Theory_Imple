# Deep neural networks for knot theory

A project applying image processing to knot diagrams. It contains two separate experiments:

1. **Trefoil classifier** — a fully connected neural network classifying images as trefoil or not-trefoil.
2. **Crossing-candidate detector** — an image-processing pipeline that thresholds a knot image, skeletonizes it, builds a pixel-neighbour graph, and counts candidate crossings.

The project was carried out under Prof. Rama Mishra at IISER Pune as a summer student project.

## Method overview

### Trefoil classifier
Images are converted to grayscale, resized to 64×64, normalized to [0, 1], and flattened. A five-layer dense network uses ReLU hidden layers and a sigmoid output, trained with binary cross-entropy plus L2 regularization.

### Crossing candidates
The detector applies inverted Otsu thresholding, skeletonization, 8-neighbour graph construction, and degree-based candidate detection with spatial de-duplication. The output is a candidate count, not a mathematical proof of the knot's crossing number.

## Original code and reproducibility

Both original scripts and all image data remain in their original directories. The modular implementation avoids running training or interactive prompts merely by importing modules. It is a cleaned port, not guaranteed to reproduce the exact legacy numerical output; see [reproducibility notes](docs/REPRODUCIBILITY.md).

