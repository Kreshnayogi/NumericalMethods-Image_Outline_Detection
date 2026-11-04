# Edge Detection Program Using Taylor Series

A Python implementation for image edge detection leveraging numerical methods—specifically first-order central difference approximations derived from **Taylor series expansions**—alongside custom **NTSC grayscale conversion**.

---

## 📸 Visual Results

| Original Image (`cow.jpg`) | Grayscale Image | Detected Edges (Threshold = 20) |
| :---: | :---: | :---: |
| ![Original Image](cow.jpg) | ![Grayscale Image](cow_grayscale.jpg) | ![Detected Edges](cow_edges.jpg) |

---

## 🚀 Features

* **Custom Grayscale Conversion:** Converts input images to grayscale using the human-perceived NTSC weighted formula ($0.2989 \times R + 0.5870 \times G + 0.1140 \times B$).
* **Taylor Series Derivative Approximation:** Computes first-order spatial derivatives ($dx$ and $dy$) using central differences without relying on pre-built edge detection libraries (such as Canny or Sobel).
* **Safe Integer Handling:** Explicitly casts 8-bit unsigned integers (`np.uint8`) to standard Python integers during derivative calculations to prevent underflow wrap-around errors (e.g., $-5$ wrapping around to $251$).
* **Gradient Thresholding:** Calculates gradient magnitude ($\sqrt{dx^2 + dy^2}$) against a set threshold ($20$) to produce a binary edge map ($255$ for white edges, $0$ for black background).

---

## 🛠️ Tech Stack & Dependencies

* **Python 3**
* **OpenCV (`cv2`)** — For reading and handling image files
* **NumPy (`numpy`)** — For array initialization and mathematical calculations
* **Matplotlib (`matplotlib.pyplot`)** — For visualizing the grayscale and edge results

---

## 📂 Code Architecture

The script ([`OutlineDetection.py`](OutlineDetection.py)) consists of:

1. **`rgb_to_gray(rgb_image)`**: 
   * Allocates an 8-bit grayscale array (`dtype=np.uint8`).
   * Iterates through pixels to calculate luminance using NTSC weights.

2. **`edge_detection(gray_image)`**: 
   * Sets a threshold value of `20` and initializes an empty edge array.
   * Iterates over interior pixels (excluding the 1-pixel border to satisfy neighborhood stencil bounds).
   * Computes first-order spatial derivatives via central difference Taylor series expansion:
     $$dx = \frac{I(y, x+1) - I(y, x-1)}{2}, \quad dy = \frac{I(y+1, x) - I(y-1, x)}{2}$$
   * Computes gradient magnitude $\sqrt{dx^2 + dy^2}$ and applies thresholding.

3. **Execution Pipeline**:
   * Reads the input image (`cow.jpg`).
   * Converts it to grayscale using `rgb_to_gray()`.
   * Runs edge detection using `edge_detection()`.
   * Displays the grayscale image and resulting edge map cleanly with hidden axes using Matplotlib.

---

## 📊 Results Summary

* **Original Image:** $612 \times 464$ pixel image of a cow (`cow.jpg`).
* **Grayscale Image:** Luminance-converted representation of the original image.
* **Edges Image:** Clear object boundary identification produced by the Taylor series approximation program.
