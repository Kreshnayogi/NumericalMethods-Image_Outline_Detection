# Image Edge Detection Using Taylor Series

A from-scratch Python implementation of image edge detection using **central finite-difference approximations** derived from Taylor series expansions—alongside a manual **NTSC weighted grayscale** converter—without relying on built-in edge detectors such as Canny or Sobel.

## Visual Output (`612 × 464` Sample)

| Original (`cow.jpg`) | Grayscale (`rgb_to_gray`) | Detected Edges (`threshold = 20`) |
| :---: | :---: | :---: |
| ![Original Image](cow.jpg) | ![Grayscale Image](cow_grayscale.jpg) | ![Detected Edges](cow_edges.jpg) |

## Approach

Implemented an end-to-end in [`OutlineDetection.py`](OutlineDetection.py):

- **Manual Grayscale Conversion (`rgb_to_gray`):** Converts each pixel to an 8-bit grayscale value (`np.uint8`) using NTSC perceptual luminance weights (`0.2989`, `0.5870`, `0.1140`).
- **Taylor Series Central-Difference Gradients (`edge_detection`):** Approximates first-order spatial derivatives across interior pixels (`1..H-2`, `1..W-2`) via central differences:
  ```text
  dx = (I[y, x+1] - I[y, x-1]) / 2
  dy = (I[y+1, x] - I[y-1, x]) / 2
  ```
  Explicitly casts `np.uint8` values to Python `int` before subtracting to avoid unsigned underflow wrap-around (e.g., `-5` wrapping to `251`).
- **Gradient Thresholding:** Computes gradient magnitude `sqrt(dx² + dy²)` per pixel and outputs a binary edge map (`255` if `magnitude > 20`, else `0`).

## Tech Stack

`Python 3` · `NumPy` · `OpenCV` · `Matplotlib`

## Quick Start

```bash
pip install opencv-python numpy matplotlib
```

- **Run the edge detector:** Update `rgb_image_path` on line 58 of [`OutlineDetection.py`](OutlineDetection.py) to `'cow.jpg'` (included in the repo), then run:
  ```bash
  python OutlineDetection.py
  ```
- **View report:** See [`Numerical Method Report - Kreshnayogi 496686.pdf`](Numerical%20Method%20Report%20-%20Kreshnayogi%20496686.pdf) for the full write-up.

---

**Author:** Kreshnayogi Dava Berliansyach
