# Image Processing Unit 2 — Final Report

## 1. Overview and Objective
This project implements three classic image-processing filters and evaluates their computational performance under three implementation styles.

Implemented filters:
1. Gaussian filter (3x3 smoothing)
2. Sobel filter (3x3 gradient-based edge detection)
3. Median filter (3x3 non-linear denoising)

Compared implementation approaches:
- Pure Python (explicit loops, baseline)
- NumPy (vectorized operations)
- NumPy + Cython (compiled typed loops)

Primary objective:
- Verify that all three implementations produce visually consistent results.
- Quantify runtime differences and compute speedup relative to the baseline.

## 2. Input Data and Preprocessing
The same grayscale image was used for all methods and all filters.

![Original input image](image%20for%20%20project.jpeg)

Image properties recorded during execution:
- Spatial size: 1600 x 1200
- Data type: uint8
- Intensity range: [0, 255]

Preprocessing steps:
1. Load image from project directory.
2. Convert to grayscale.
3. Store as numeric array.
4. Use reflection/edge-safe handling at borders.

## 3. Mathematical Formulation of the Filters

### 3.1 Gaussian Filter (3x3)
Gaussian smoothing is a weighted local averaging operation:

G = (1/16) *

| 1 | 2 | 1 |
|---|---|---|
| 2 | 4 | 2 |
| 1 | 2 | 1 |

Interpretation:
- Central pixel has highest weight.
- Immediate neighbors contribute less.
- Diagonal neighbors contribute least.

Effect:
- Reduces high-frequency texture/noise.
- Produces a softer image.

### 3.2 Sobel Filter (3x3)
Sobel approximates first-order derivatives in x and y directions.

Sx =

| -1 | 0 | 1 |
|---:|---:|---:|
| -2 | 0 | 2 |
| -1 | 0 | 1 |

Sy =

| -1 | -2 | -1 |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | 2 | 1 |

Gradient magnitude:

G = sqrt(Sx^2 + Sy^2)

Post-processing:
- Magnitude is normalized back to [0, 255] for display.

Effect:
- Highlights abrupt intensity transitions (edges).
- Suppresses mostly uniform regions.

### 3.3 Median Filter (3x3)
Median filtering is a non-linear neighborhood statistic:
- Collect 9 values from each 3x3 window.
- Sort/select median.
- Replace center pixel by median.

Effect:
- Effective against impulse noise (salt-and-pepper style artifacts).
- Better edge preservation than simple averaging in many cases.

## 4. Implementation Strategy

### 4.1 Pure Python
Characteristics:
- Explicit nested loops over all pixels and kernel positions.
- Manual neighborhood extraction and arithmetic.
- No vectorization or compiled acceleration.

Advantages:
- Most transparent and easy to reason about.

Limitations:
- Largest interpreter overhead.
- Slowest for image-sized nested loops.

### 4.2 NumPy
Characteristics:
- Sliding-window array views.
- Bulk tensor-style operations for convolution and reductions.
- Efficient internal C implementations for core operations.

Advantages:
- Major speed increase.
- Compact, readable numeric code.

Limitations:
- Some memory overhead due to view/temporary operations.

### 4.3 NumPy + Cython
Characteristics:
- Typed arrays and typed local variables.
- Compiled loops for convolution and median selection.
- Loop optimizations (reduced Python-level overhead).

Advantages:
- Best performance for repeated per-pixel operations.
- Fine control over low-level execution.

Limitations:
- More setup and compilation complexity.
- More verbose implementation.

## 5. Benchmark Methodology
To make measurements stable and comparable, benchmarking used:
- Warm-up runs before timing.
- Multiple repeated trials per filter/method.
- Mean and standard deviation reporting.
- Fixed benchmark region: 512 x 512 crop.

Speedup metric:
- speedup_vs_python = (time of Pure Python) / (time of compared method)

Interpretation:
- Larger value means faster execution relative to Pure Python.

## 6. Performance Results

| Filter | Method | Mean Time (s) | Std (s) | Speedup vs Pure Python (x) |
|---|---:|---:|---:|---:|
| Gaussian | NumPy+Cython | 0.005042 | 0.000578 | 90.29 |
| Gaussian | NumPy | 0.010222 | 0.000391 | 44.54 |
| Gaussian | Pure Python | 0.455292 | 0.009488 | 1.00 |
| Median | NumPy+Cython | 0.016041 | 0.000095 | 26.94 |
| Median | NumPy | 0.016606 | 0.000074 | 26.03 |
| Median | Pure Python | 0.432192 | 0.012957 | 1.00 |
| Sobel | NumPy+Cython | 0.006545 | 0.000217 | 96.06 |
| Sobel | NumPy | 0.018548 | 0.000312 | 33.90 |
| Sobel | Pure Python | 0.628746 | 0.005382 | 1.00 |

Raw benchmark export:
- [artifacts/performance_table.csv](artifacts/performance_table.csv)

Key runtime findings:
1. Pure Python is consistently the slowest for all filters.
2. NumPy gives very large speedups (about 26x to 45x in this run).
3. NumPy + Cython is fastest overall, especially on Sobel and Gaussian.
4. Median shows close NumPy/Cython performance in this specific environment.

## 7. Visual Results and Interpretation

### 7.1 Gaussian Comparison (all methods)
![Gaussian comparison](artifacts/gaussian_comparison.png)

Observations:
- Output is smoother than original.
- Fine texture on the pavement is softened.
- All methods are visually consistent.

### 7.2 Sobel Comparison (all methods)
![Sobel comparison](artifacts/sobel_comparison.png)

Observations:
- Strong boundaries around the foreground object become prominent.
- Homogeneous areas become darker.
- Edge maps from all methods are consistent.

### 7.3 Median Comparison (all methods)
![Median comparison](artifacts/median_comparison.png)

Observations:
- Mild denoising effect while preserving object boundaries.
- Appearance remains close to original due to already clean image.
- All methods produce equivalent visual structure.

### 7.4 Compact Combined Figure
![Filtered examples](artifacts/filtered_examples.png)

This compact image summarizes one representative output per filter for quick report review.

## 8. Comparative Discussion
Trade-off summary:

1. Simplicity
- Pure Python is the easiest to understand for algorithm learning.

2. Productivity and speed
- NumPy offers a strong balance between concise code and performance.

3. Maximum optimization
- Cython is best when additional speed is required and compilation complexity is acceptable.

4. Output quality
- Visual outputs across methods are effectively equivalent.
- Main difference is computational efficiency, not filter correctness.



## 9. Final Conclusion
This work demonstrates that algorithmic correctness can be maintained while substantially improving execution speed through implementation strategy.

Across Gaussian, Sobel, and Median filtering, all three approaches produced consistent visual outputs, indicating that optimization did not compromise result quality. The primary difference was computational cost.

Pure Python provided the clearest educational baseline but had the highest runtime. NumPy delivered large speedups through vectorized operations, and NumPy + Cython achieved the strongest performance in the most loop-intensive cases.

In practical terms, the results support a layered development workflow: start with a clear Python reference implementation, move to NumPy for major acceleration, and apply Cython when additional performance is required for production-scale image processing.