# Sorting Algorithms: an Empirical Benchmark

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Jupyter](https://img.shields.io/badge/notebook-jupyter-orange)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/sorting-algorithms-benchmark/blob/main/sorting_benchmark.ipynb)

How fast is Bubble Sort compared to Quick Sort, really? And does the measured running time agree with the textbook complexity?

This project implements **six sorting algorithms in Python**, times them on inputs from 100 to 1,000,000 elements, and compares the measurements with their theoretical complexity. It includes the algorithm explanations with worked examples, correctness tests, a reproducible benchmark harness and publication-style figures.

<p align="center">
  <img src="figures/01_all_algorithms.png" alt="Running time of all six algorithms, linear and logarithmic axes" width="100%">
</p>

## Results at a glance

| Algorithm | Fitted growth *t ∝ n^k* | Time, n = 10,000 | Time, n = 1,000,000 |
|---|---|---|---|
| Bubble Sort | n^2.06 | 2.51 s | not measured |
| Insertion Sort | n^2.05 | 1.04 s | not measured |
| Shell Sort | n^1.26 | 14.6 ms | 5.59 s |
| Quick Sort | n^1.13 | 7.2 ms | 1.39 s |
| Merge Sort | n^1.13 | 10.6 ms | 2.02 s |
| `sorted()` (Timsort, C) | n^1.11 | 1.0 ms | 197 ms |

*Median of 3 to 5 runs on random integers. A perfect n log n algorithm gives k ≈ 1.10 over these size ranges, so Quick Sort, Merge Sort and `sorted()` are all consistent with n log n.*

**Main findings**

- **Quadratic vs. the rest.** Bubble and Insertion Sort grow as n² (fitted exponents 2.06 and 2.05). At 10,000 elements they are roughly 150 to 350 times slower than Quick Sort.
- **n log n is not "almost linear".** Quick Sort, Merge Sort and `sorted()` all measure *k* ≈ 1.1, exactly what n log n predicts. On a plain plot the curve is easy to mistake for a straight line.
- **Quick Sort is fastest on random data, but fragile.** It beats Merge Sort by about 1.5×, yet with a last-element pivot it is roughly **50× slower** on already sorted or reversed input. Merge Sort stays within about 25% of its random-input time on every input.
- **Input order can matter more than complexity.** Insertion Sort is about 500× faster on sorted input than on random input, while Bubble Sort without an early exit stays quadratic even on sorted data.
- **In practice, use the built-in.** `sorted()` sorted a million elements in about 0.2 s, roughly 7× faster than the best pure-Python implementation.

<p align="center">
  <img src="figures/02_scaling.png" alt="Scaling of the four fast algorithms up to one million elements" width="100%">
</p>

<p align="center">
  <img src="figures/05_input_order.png" alt="Heatmaps showing the effect of input order on each algorithm" width="100%">
</p>

More figures: [each algorithm with its fitted power law](figures/03_individual_algorithms.png) and [normalised running times](figures/04_normalised_times.png).

## The algorithms

| Algorithm | Best | Average | Worst | Extra memory | Stable |
|---|---|---|---|---|---|
| Bubble Sort (no early exit) | O(n²) | O(n²) | O(n²) | O(1) | yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | yes |
| Shell Sort (gaps n/2, n/4, …, 1) | O(n log n) | depends on gaps | O(n²) | O(1) | no |
| Quick Sort (last-element pivot) | O(n log n) | O(n log n) | O(n²) | O(log n) | no |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | yes |
| `sorted()` (Timsort) | O(n) | O(n log n) | O(n log n) | O(n) | yes |

The notebook explains each algorithm in plain language, with step-by-step examples for Shell Sort, Quick Sort and Merge Sort.

## Experiments

1. **All six algorithms, same inputs.** 14 sizes from 100 to 10,000 elements, 5 repeats each.
2. **Scaling.** Shell Sort, Quick Sort, Merge Sort and `sorted()` from 1,000 to 1,000,000 elements, 3 repeats each.
3. **Input order.** Random, sorted, reversed, nearly sorted and few-unique-values inputs of 3,000 elements, 5 repeats each.

Besides plotting times, the notebook estimates the exponent *k* in *t ≈ c · n^k* with a log-log fit and compares it with the value expected for n² and for n log n over the same range of sizes.

## Methodology

- **Timing** uses `time.perf_counter()` in a benchmark harness *outside* the algorithms, with the garbage collector paused during each measurement.
- **Fairness.** Every algorithm sorts a fresh copy of the *same* input. Inputs come from a seeded random generator, so runs are reproducible.
- **Statistics.** Each point is the median of several runs; shaded bands show the inter-quartile range.
- **Data.** Random integers in [0, 1,000,000), so duplicates are rare.
- **Correctness.** Every algorithm is checked against `sorted()` on edge cases and random inputs before any timing is done.

## Getting started

```bash
git clone https://github.com/YOUR-USERNAME/sorting-algorithms-benchmark.git
cd sorting-algorithms-benchmark

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab sorting_benchmark.ipynb
```

Run all cells (about 2 minutes). Figures are written to `figures/` and the raw timings to `results/`. The sizes and number of repeats can be changed in the *Experiment configuration* cell, for a quicker or more precise run. You can also use the Colab badge above to run it without installing anything.

Tested with Python 3.12. The committed results were produced on a Linux virtual machine (Intel Xeon). Absolute times will differ on your machine; the exponents and ratios should not.

## Repository structure

```
.
├── sorting_benchmark.ipynb   # the project: explanations, code, experiments, conclusions
├── figures/                  # PNG figures generated by the notebook
├── results/                  # raw timings (CSV) and the complexity summary
├── original/                 # the original Portuguese coursework version, kept for reference
├── requirements.txt
├── LICENSE
└── README.md
```

## From coursework to this version

This started as a first-year university assignment, written in Portuguese. The original is preserved in [`original/`](original/). This version is a revision and extension of it. The main changes:

- **Bug fix.** In the original, the Bubble Sort and Shell Sort experiments accidentally called `insertion_sort`, so their plots showed Insertion Sort's timings. All six algorithms are now measured by their own code, and verified by tests.
- **Merge Sort complexity corrected.** The original read a linear trend into Merge Sort. Over the sizes tested, n log n looks almost linear; the revised analysis compares the fitted exponent with the one an n log n curve actually produces.
- **Comparable experiments.** All algorithms now share the same input sizes and data distribution, and the timing code is separated from the algorithms.
- **More robust measurements.** Repeated runs with medians and quartile bands replace single measurements.
- **New experiment** on input order, which exposes Quick Sort's worst case and Insertion Sort's best case.
- **Translation to English**, cleaner code structure, and figures.

## Limitations and ideas for extension

- Timings come from pure-Python code, so interpreter overhead inflates every hand-written algorithm relative to `sorted()`, which runs in C.
- Only time is measured. Counting comparisons and swaps would give a machine-independent view.
- Natural next steps: Heap Sort, Quick Sort with a random or median-of-three pivot, Bubble Sort with early exit, other Shell Sort gap sequences, and implementations in a compiled language for comparison.

## Authors

Bruno Sousa and Micael Machado Pereira.

## License

Released under the [MIT License](LICENSE).
