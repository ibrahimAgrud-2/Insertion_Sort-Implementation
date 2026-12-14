# Insertion Sort Implementation

## About the Project

This project was developed as a practical exercise after a course lesson explaining sorting algorithms and their underlying logic.

After learning how Insertion Sort works, I wanted to translate that understanding directly into code. Although the implementation is small, it helped me understand the algorithm's step-by-step behavior and how its logic is applied in practice.

## How Insertion Sort Works
![Insertion Sort Visualization]([images/insertion-sort.gif](https://www.lavivienpost.net/wp-content/uploads/2022/01/insertion-600.gif))
Insertion Sort works similarly to sorting playing cards in your hand. It builds a sorted section of the array one element at a time.

The algorithm follows these steps:

1. **Start with the second element:** The first element is considered a sorted section by itself.
2. **Select the current element:** Store the element being processed in a temporary variable called `key`.
3. **Compare with previous elements:** Move backward through the sorted section and compare each element with the `key`.
4. **Shift larger elements:** If an element is greater than the `key`, move it one position to the right.
5. **Insert the key:** Place the `key` into the position left available.
6. **Repeat:** Continue until every element has been inserted into its correct position.

### Example

Consider the following array:

```text
[5, 2, 4, 6, 1, 3]
```

The algorithm processes the elements one by one:

```text
Initial:  [5, 2, 4, 6, 1, 3]
Step 1:   [2, 5, 4, 6, 1, 3]
Step 2:   [2, 4, 5, 6, 1, 3]
Step 3:   [2, 4, 5, 6, 1, 3]
Step 4:   [1, 2, 4, 5, 6, 3]
Step 5:   [1, 2, 3, 4, 5, 6]
```

At each step, the sorted section grows until the entire array is ordered.

<!-- Add your GIF or image here -->
![Insertion Sort Visualization](assets/insertion-sort.gif)

## Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

- **Space Complexity:** O(1) — sorting is performed in place without creating another array.
- **Stability:** Stable — equal elements preserve their relative order.

## What I Learned

This exercise helped me move beyond understanding an algorithm theoretically and implement its logic in code. It was a small project, but a useful step in strengthening my understanding of sorting algorithms.
