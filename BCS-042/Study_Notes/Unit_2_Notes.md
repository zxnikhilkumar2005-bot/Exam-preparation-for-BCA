# Unit 2: Asymptotic Bounds and Divide and Conquer

## 2.1 Topic Introduction

This unit builds on the foundation of asymptotic notations introduced in Unit 1. It provides a deeper understanding of asymptotic bounds, efficiency analysis of algorithms, and comparative analysis of different algorithms. Additionally, it covers the divide-and-conquer technique in detail with various algorithmic applications.

## 2.2 Asymptotic Notations (Detailed)

Asymptotic notations are mathematical tools used to describe the running time of an algorithm as the input size n approaches infinity. They provide a way to classify functions according their growth rates.

### 2.2.1 Theta (Θ) Notation (Tight Bound)

**Formal Definition:** Let g(n) be a given function. Then the set of functions f(n) defined as:

Θ(g(n)) = {f(n): if there exist positive constants c1, c2 and n0 such that 0 ≤ c1·g(n) ≤ f(n) ≤ c2·g(n) for all n ≥ n0}

**Interpretation:** 
- Provides both upper and lower bounds
- A function f(n) is Θ(g(n)) if it grows at the same rate as g(n)
- This is called a **tight bound** because it sandwiched f(n) between two multiples of g(n)

**Example:** Show that 10n² + 4n + 2 = Θ(n²)
- Need to find c1, c2, n0 such that: c1·n² ≤ 10n² + 4n + 2 ≤ c2·n² for all n ≥ n0
- For the lower bound: 10n² + 4n + 2 ≥ 10n² for all n ≥ 0, so c1 = 10, n0 = 0
- For the upper bound: 10n² + 4n + 2 ≤ 10n² + 4n² + 2n² = 16n² for n ≥ 1, so c2 = 16, n0 = 1
- Therefore, 10n² + 4n + 2 = Θ(n²) with c1 = 10, c2 = 16, n0 = 1

### 2.2.2 Big Oh (O) Notation (Upper Bound)

**Formal Definition:** O(g(n)) = {f(n): if there exist positive constants c and n0 such that 0 ≤ f(n) ≤ c·g(n) for all n ≥ n0}

**Interpretation:**
- Expresses the **upper bound** i.e., the maximum (worst) steps required to solve a problem
- f(n) = O(g(n)) means f(n) grows no faster than g(n) asymptotically
- Used to describe worst-case time complexity

**Example:** Show that 3n² + 4n + 6 = O(n²)
- Need to find c, n0 such that: 3n² + 4n + 6 ≤ c·n² for all n ≥ n0
- 3n² + 4n + 6 ≤ 3n² + 4n² + 6n² = 13n² for n ≥ 1
- Therefore, c = 13, n0 = 1 works
- So, 3n² + 4n + 6 = O(n²)

### 2.2.3 Big Omega (Ω) Notation (Lower Bound)

**Formal Definition:** Ω(g(n)) = {f(n): if there exist positive constants c and n0 such that 0 ≤ c·g(n) ≤ f(n) for all n ≥ n0}

**Interpretation:**
- Expresses the **lower bound** i.e., the minimum (at least) steps required to solve a problem
- f(n) = Ω(g(n)) means f(n) grows at least as fast as g(n) asymptotically
- Used to describe best-case time complexity

**Example:** Show that 3n² + 4n + 6 = Ω(n²)
- Need to find c, n0 such that: c·n² ≤ 3n² + 4n + 6 for all n ≥ n0
- 3n² + 4n + 6 ≥ 3n² for all n ≥ 0
- Therefore, c = 3, n0 = 0 works
- So, 3n² + 4n + 6 = Ω(n²)

### 2.2.4 Small o (o) Notation (Strict Upper Bound)

**Definition:** o(g(n)) = {f(n): for any positive constant c > 0, there exists n0 such that 0 ≤ f(n) < c·g(n) for all n ≥ n0}

**Interpretation:** f(n) grows **strictly slower** than g(n). The bound is not tight. For any constant c, f(n) < c·g(n) for sufficiently large n.

**Example:** n = o(n²)
- For any c > 0, we need n < c·n² for large n
- This is true: 1 < c·n for n > 1/c
- Therefore, n = o(n²)

### 2.2.5 Small Omega (ω) Notation (Strict Lower Bound)

**Definition:** ω(g(n)) = {f(n): for any positive constant c > 0, there exists n0 such that 0 ≤ c·g(n) < f(n) for all n ≥ n0}

**Interpretation:** f(n) grows **strictly faster** than g(n). The bound is not tight.

## 2.3 Concept of Efficiency Analysis

**Efficiency of an algorithm** is measured in terms of:
1. **Time Complexity:** The amount of time an algorithm takes to complete as a function of input size n
2. **Space Complexity:** The amount of memory space an algorithm uses as a function of input size n

**Time Complexity Measurement:**
- Count the number of key operations (comparisons, assignments, arithmetic operations)
- For sorting and searching: number of comparisons is the key operation
- Usually analyze worst-case unless otherwise specified

**Space Complexity Considerations:**
- Auxiliary space: Extra space used by the algorithm
- Input space: Space required for the input itself
- Total space = Auxiliary space + Input space

## 2.4 Comparison of Efficiencies of Algorithms

When comparing algorithms, we consider their growth rates from slowest to fastest:

**Common Growth Rates (in increasing order):**
1. **O(1)** - Constant time: Running time does not depend on n
   - Example: Accessing an array element, fixed number of operations
2. **O(log n)** - Logarithmic time: Running time grows logarithmically with n
   - Example: Binary search, operations on balanced binary trees
3. **O(n)** - Linear time: Running time grows linearly with n
   - Example: Linear search, simple loops
4. **O(n log n)** - Linearithmic time: Slightly faster than quadratic
   - Example: Merge sort, heap sort, quick sort (average case)
5. **O(n²)** - Quadratic time: Running time grows as square of n
   - Example: Bubble sort, selection sort, insertion sort (worst case)
6. **O(n³)** - Cubic time: Running time grows as cube of n
   - Example: Matrix multiplication (naive algorithm)
7. **O(2ⁿ)** - Exponential time: Running time doubles with each additional element
   - Example: Recursive Fibonacci without memoization
8. **O(n!)** - Factorial time: Running time grows factorially with n
   - Example: Traveling salesman problem (brute force)

**Comparative Analysis Example:**
- Binary search (O(log n)) is dramatically better than linear search (O(n)) for large inputs
- Merge sort (O(n log n)) is significantly better than bubble sort (O(n²)) for large inputs
- For small n, constant factors may make simpler algorithms faster despite worse asymptotic complexity

## 2.5 Divide and Conquer Approach

The divide-and-conquer strategy is one of the most well-known and fundamental algorithm design techniques.

### 2.5.1 Three Sequential Steps

1. **Divide:** Break the given big problem into a number of sub-problems that are similar to the original problem but smaller in size. A sub-problem may be further divided into its sub-problems. A boundary stage arrives when either a direct solution of a sub-problem at some stage is available or it is not further divided.

2. **Conquer:** Conquer (solve) each sub-problem independently by recursive calls. If the sub-problem size is small enough (say, n ≤ c for some constant c), solve directly using a brute-force approach that takes constant time: Θ(1).

3. **Combine:** Combine the solutions of the sub-problems to generate the solution of the original problem.

### 2.5.2 General Recurrence Relation

An algorithm following the divide-and-conquer strategy has the following general recurrence:

T(n) = a·T(n/b) + f(n)

Where:
- a = number of sub-problems in the recursion
- n/b = size of each sub-problem (assuming equal division)
- f(n) = cost of dividing the problem + cost of combining sub-solutions

**Additional parameters:**
- : Cost of dividing the problem of size n
- : Cost of combining the sub-solutions

### 2.5.3 Binary Search

**Algorithm:** Search for an element x in a sorted array of size n.

**Analysis:**
- The array is divided into two halves at each step, but only one half is searched in the next iteration
- Recurrence: T(n) = T(n/2) + Θ(1) (a=1, b=2, f(n)=1)
- Using Master Method: a=1, b=2, log_b a = log₂ 1 = 0, f(n) = Θ(n⁰) = Θ(1)
- This falls into Case 2: T(n) = Θ(n⁰ · log^(0+1) n) = Θ(log n)

**Number of Comparisons:**
- For an array of size n (power of 2), at most log₂n comparisons are needed
- For n = 13 elements, at most ⌈log₂13⌉ = 4 comparisons

**Example:** Array with 13 elements: {7, 14, 17, 25, 30, 48, 56, 75, 87, 94, 98, 115, 200}
- Searching for 40: Found at location 5 after 3 comparisons
- Searching for 85: Not found after examining appropriate positions

### 2.5.4 Merge Sort

**Algorithm:** Sort an n-element array in ascending order using divide and conquer.

**Steps:**
1. **Divide:** Partition A[p..r] into two subarrays A[p..q] and A[q+1..r], where q is the midpoint
2. **Conquer:** Recursively sort the two subarrays A[p..q] and A[q+1..r]
3. **Combine:** Merge the two sorted subarrays A[p..q] and A[q+1..r] into one sorted subarray A[p..r]

**Algorithm: Merge-Sort(A, p, r)**

```
If p < r then
   q = floor((p + r) / 2)
   Merge-Sort(A, p, q)
   Merge-Sort(A, q + 1, r)
   Merge(A, p, q, r)
```

**Recurrence Relation:**
- T(n) = 2T(n/2) + Θ(n) (a=2, b=2, f(n)=n)
- Using Master Method: a=2, b=2, log_b a = log₂ 2 = 1, f(n) = Θ(n¹)
- This falls into Case 2: T(n) = Θ(n^1 · log^(0+1) n) = Θ(n log n)

**Example:** Sort {80, 45, 15, 95, 55, 98, 60, 20, 70} using merge sort:
- Divide into {80, 45, 15, 95, 55} and {98, 60, 20, 70}
- Continue dividing until single elements
- Merge sorted subarrays step by step
- Final sorted array: {15, 20, 45, 55, 60, 70, 80, 95, 98}

### 2.5.5 Quick Sort

**Algorithm:** Sort an array using the divide-and-conquer approach with partitioning.

**Steps:**
1. **Divide:** Choose a pivot element and partition the array such that elements less than pivot are on the left and elements greater than pivot are on the right
2. **Conquer:** Recursively sort the two sub-arrays
3. **Combine:** The sub-arrays are already in correct positions, so no additional work needed

**Algorithm: Quick-Sort(A, p, r)**
- If p < r then
  - q = Partition(A, p, r)  // partition index
  - Quick-Sort(A, p, q - 1)
  - Quick-Sort(A, q + 1, r)

**Partitioning:** The key operation that places the pivot in its correct position and returns the pivot's final position.

**Recurrence Relations:**
- **Worst case:** T(n) = T(n-1) + T(0) + Θ(n) (when pivot is smallest or largest element)
  - This gives T(n) = Θ(n²)
- **Best case:** T(n) = 2T(n/2) + Θ(n) (when pivot divides array in equal halves)
  - This gives T(n) = Θ(n log n)
- **Average case:** T(n) = Θ(n log n) (with random pivot selection)

**Example:** Sort {15, 10, 5, 4, 25, 35, 7, 8} using quick sort:
- Choose pivot (e.g., last element 8)
- Partition: {5, 4, 7, 8, 25, 35, 15, 10} (pivot 8 in correct position)
- Recursively sort sub-arrays {5, 4, 7} and {25, 35, 15, 10}

### 2.5.6 Integer Multiplication (Karatsuba Algorithm)

**Problem:** Multiply two n-bit numbers more efficiently than the standard algorithm.

**Standard Algorithm:** Requires n² single-bit multiplications, so T(n) = Θ(n²)

**Karatsuba Algorithm:** Reduces the number of multiplications needed.

**Recurrence:** T(n) = 3T(n/2) + Θ(n)
- Using Master Method: a=3, b=2, log_b a = log₂ 3 ≈ 1.585, f(n) = Θ(n¹)
- Since f(n) = O(n^(log₂3 - ε)) for ε ≈ 0.585, this falls into Case 1
- Therefore, T(n) = Θ(n^log₂3) ≈ Θ(n^1.585)

**Improvement:** From Θ(n²) to Θ(n^1.585) - significant improvement for large n.

### 2.5.7 Matrix Multiplication

**Problem:** Multiply two n × n matrices.

**Standard Algorithm (C = A × B):**
- For each element cᵢⱼ, compute: cᵢⱼ = Σ(k=0 to n-1) aᵢₖ · bₖⱼ
- Total operations: n³ multiplications + n³ - n² additions = Θ(n³)

**Recurrence for Standard Multiplication:** T(n) = 8T(n/2) + Θ(n²)
- a=8, b=2, log_b a = log₂ 8 = 3, f(n) = Θ(n²)
- Since f(n) = O(n^(3-ε)), this falls into Case 1
- T(n) = Θ(n³)

**Strassen's Algorithm:** Reduces the number of multiplications from 8 to 7.
- Recurrence: T(n) = 7T(n/2) + Θ(n²)
- a=7, b=2, log_b a = log₂ 7 ≈ 2.807, f(n) = Θ(n²)
- Since f(n) = O(n^(2.807-ε)), T(n) = Θ(n^log₂7) ≈ Θ(n²·⁸⁰⁷)

## 2.6 Summary

- Asymptotic notations (O, Ω, Θ, o, ω) describe growth rates of functions
- O = upper bound (worst case), Ω = lower bound (best case), Θ = tight bound
- Efficiency analysis measures time and space complexity
- Common growth rates from best to worst: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
- Divide and conquer has three steps: Divide, Conquer, Combine
- Recurrence relations analyze divide-and-conquer algorithms
- Master method provides a quick way to solve recurrences of form T(n) = aT(n/b) + f(n)
- Binary search: T(n) = Θ(log n)
- Merge sort: T(n) = Θ(n log n)
- Quick sort: T(n) = Θ(n log n) average, Θ(n²) worst case
- Standard matrix multiplication: T(n) = Θ(n³), Strassen's: T(n) = Θ(n^log₂⁷) ≈ Θ(n²·⁸⁰⁷)

## 2.7 Important Exam Questions

### 2-Mark Questions:

1. **What is Big O notation?** Give an example. [Dec 2021]
2. **Define Ω-notation.** [Jun 2023]
3. **State the recurrence relation for binary search.** [Jun 2024]
4. **What is the time complexity of linear search in worst case?** [Jun 2025]
5. **Name the three steps of divide-and-conquer.** [Dec 2021]

### 5-Mark Questions:

1. **Explain Big O, Big Omega, and Theta notations with mathematical definitions and examples.** [Dec 2021]
2. **Solve the recurrence T(n) = 2T(n/2) + n using the Master Method.** [Dec 2021]
3. **Explain the binary search algorithm with its complexity analysis.** [Dec 2021]
4. **Compare merge sort and quick sort with their best, average, and worst case complexities.** [Jun 2023]
5. **Describe the divide-and-conquer technique with the merge sort algorithm.** [Jun 2024]

### 10-Mark/Long Answer Questions:

1. **Explain the asymptotic notations (Big O, Big Omega, Theta) with mathematical definitions and examples. How do they differ from each other?** [Dec 2021]
2. **Describe the divide-and-conquer technique with the merge sort algorithm, including its recurrence relation and time complexity. How does it differ from quick sort?** [Dec 2021]
3. **Explain the greedy method with the knapsack (fractional) problem. How does the greedy approach work for optimization problems?** [Jun 2023]
4. **Solve the recurrence T(n) = 3T(n/2) + n using the Master Method. Compare with standard integer multiplication.** [Jun 2024]
5. **Compare and contrast the time complexities of linear search, binary search, bubble sort, merge sort, and quick sort.** [Jun 2025]

### Frequently Repeated PYQ Topics:

- Big O notation definitions and examples (Very High Frequency)
- Big Omega and Theta notation comparison (Very High Frequency)
- Recurrence relations and Master Method (High Frequency)
- Binary search algorithm and complexity (High Frequency)
- Merge sort algorithm and analysis (High Frequency)
- Quick sort best, average, worst case (High Frequency)
- Divide and conquer three steps (Medium Frequency)
- Comparing growth rates of different functions (Medium Frequency)
- Matrix multiplication complexity (Medium Frequency)
- Small o and small omega notation (Lower Frequency)
