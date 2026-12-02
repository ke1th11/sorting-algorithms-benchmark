# Original coursework version (Portuguese)

`Trabalho_py.ipynb` is the first version of this project, written in Portuguese as a first-year university assignment. It is kept here for reference.

**Known issue:** in the Bubble Sort and Shell Sort cells, the measurement loop calls `insertion_sort` instead of `bubble_sort` / `shell_sort`, so those two plots show Insertion Sort timings. The Merge Sort conclusion (linear growth) is also incorrect: its complexity is O(n log n).

Both points are corrected in the main notebook, [`sorting_benchmark.ipynb`](../sorting_benchmark.ipynb).
