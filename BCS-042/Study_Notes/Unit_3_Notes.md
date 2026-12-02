# Unit 3: Analysis of Simple Algorithms

## 3.1 Topic Introduction

This unit focuses on the analysis of simple algorithms, including computation of greatest common divisor, polynomial evaluation, matrix multiplication, exponent evaluation, and searching and sorting algorithms. The unit builds on the asymptotic notation and recurrence relations from Units 1 and 2 to analyze the time complexity of fundamental algorithms.

## 3.2 Euclid Algorithm for GCD

### 3.2.1 Basic Concepts

**Computing Execution Time:**
- Count the number of basic operations
- Determine the cost of each operation
- Total cost = (number of operations) × (cost per operation)

**Example for Looping Construct:**
```
a = b;           c1      1
for i = 0 to n-1 c2     n+1
x = x + 2;       c3     n

Total cost = 1×c1 + (n+1)×c2 + n×c3 = (c1 + c2) + n(c2 + c3)
           = proportional to n
```

### 3.2.2 Euclid's Algorithm for GCD

**Problem:** Find the Greatest Common Divisor (GCD) of two non-negative, non-zero integers m and n.

**Algorithm: Euclid's Method**

```
function gcd(m, n)
{
    while n ≠ 0
    {
        r = m mod n
        m = n
        n = r
    }
    return m
}
```

**Example:** Find GCD(662, 414)

```
662 = 414 × 1 + 244   (1)
414 = 244 × 1 + 170   (2)
244 = 170 × 1 + 74    (3)
170 = 74 × 2 + 22     (4)
74 = 22 × 3 + 8       (5)
22 = 8 × 2 + 6        (6)
8 = 6 × 1 + 2         (7)
6 = 2 × 3 + 0         (8)

GCD(662, 414) = 2
```

**Complexity Analysis:**

- **Worst case:** If n = 1, there will be m iterations and complexity will be O(m)
  If m = 1, there will be n iterations and complexity will be O(n)
- **Average case:** By Euclid's algorithm it is observed that GCD(m, n) = GCD(n, m mod n)
  Since m mod n = r such that m = nq + r, it follows that r < n, so m > 2r.
  After every two iterations, the larger number is reduced by at least a factor of 2.
  So there are at most O(log n) iterations.
- **Complexity will be O(log n)**, where n is either the larger or the smaller number.

**Check Your Progress:**
1. Find GCD(595, 252) by Euclid's algorithm.
2. Why does Euclid's algorithm stop when remainder becomes 0?

### 3.3 Horner's Rule for Polynomial Evaluation

**Problem:** Evaluate a polynomial p(x) = aₙxⁿ + aₙ₋₁xⁿ⁻¹ + ... + a₁x + a₀ at a given point x.

**Horner's Simplification:**
- The polynomial can be rewritten as p(x) = ((aₙx + aₙ₋₁)x + aₙ₋₂)x + ... + a₁)x + a₀
- This reduces the number of multiplications required

**Example:** p(x) = 3x⁴ + 2x³ - 5x + 7 can be written as:
- p(x) = ((3x + 2)x + 0)x - 5)x + 7

### 3.3.1 Algorithm: Horner's Method (Pseudo-code)

**Step I. Pseudo code for polynomial evaluation using Horner method, Horner(a, n, x)**
// a is an array of n elements which are coefficient of polynomial of degree n

1. Assign value of polynomial p = coefficient of nth term in the polynomial
2. set i = n-1
3. compute p = p × x + a[i]
4. i = i - 1
5. if i ≥ 0 go to step 3
6. final polynomial value at x is p

### 3.3.2 Algorithm: Evaluate_Horner

**Input:** An array a[0..n] of coefficient of a polynomial of degree n and a point x
**Output:** The value of polynomial at given point x

1. p = a[n]
2. for i = n-1 down to 0
      p = p × x + a[i]
3. return p

**Complexity Analysis:**
- First step is one initial assignment that takes constant time: Θ(1)
- For loop in the algorithm runs for n iterations, where each iteration costs Θ(1) as it includes one multiplication, one addition, and one assignment
- **Hence total time complexity of the algorithm will be Θ(n) for a polynomial of degree n**

**Example:** Evaluate p(x) = 3x⁴ + 2x³ - 5x + 7 at x = 2 using Horner's rule:

**Step 1:** p = a[4] = 3
**Step 2:** i = 3: p = 3 × 2 + 2 = 8
**Step 3:** i = 2: p = 8 × 2 + 0 = 16  (a[2] = 0, coefficient of x² is 0)
**Step 4:** i = 1: p = 16 × 2 + (-5) = 27
**Step 5:** i = 0: p = 27 × 2 + 7 = 61

**Result:** p(2) = 61

**Brute Force Method:** Direct computation of aₙxⁿ + aₙ₋₁xⁿ⁻¹ + ... + a₁x + a₀
- Requires computing each power xⁱ separately
- For polynomial of degree n: n multiplications for powers + n multiplications for coefficients + n additions = 2n + n = 3n operations
- For n = 4 (degree 4 polynomial): 3 × 4 = 12 operations

**Comparison:**
- Horner's method: n multiplications + n additions = 2n operations
- Brute force: ~3n operations
- **Horner's method is more efficient**, requiring approximately half the operations

### 3.3.3 Left to Right Binary Exponentiation

### 3.3.4 Right to Left Binary Exponentiation

### 3.4 Matrix (n × n) Multiplication

### 3.4.1 Basic Concept

**Problem:** Multiply two n × n matrices A and B and store the result in matrix C.

**Standard Algorithm:**
- For each element cᵢⱼ of the product matrix C:
  cᵢⱼ = Σ(k=0 to n-1) aᵢₖ · bₖⱼ
- This involves n multiplications and n-1 additions for each of the n² elements

**Step I: Pseudo code for Matrix multiplication (3×3 example)**

```
1. Multiply first row first element of first matrix with first column first element of second matrix.
2. Similarly perform this multiplication for first row of first matrix and first column of second matrix.
   Now take the sum of these values.
3. The sum obtained will be first element of product matrix C.
   i.e c₁₁ = a₁₁ × b₁₁ + a₁₂ × b₂₁ + a₁₃ × b₃₁
4. Similarly compute all remaining elements of product matrix C.
   C = A × B
```

### 3.4.2 Algorithm: Matrix_Multiply

```
Input: Two n × n matrices A and B
Output: One n × n matrix C = A × B

Matrix_Multiply(A, B, C, n)
{
    for i = 0 to n-1    // outermost loop
        for j = 0 to n-1   // middle loop
        {
            C[i][j] = 0    // assignment statement
            for k = 0 to n-1   // innermost loop
            {
                C[i][j] = C[i][j] + A[i][k] × B[k][j]  // multiplication and addition
            }
        }
}
```

### 3.4.3 Complexity Analysis

- **First step:** For loop executed n times: Θ(n)
- **Second nested for loop:** Runs n times: Θ(n)
- **Assignment statement inside second for loop:** Takes constant time: Θ(1)
- **Third for loop (innermost):** Runs n times: Θ(n)
- **Assignment statement inside third for loop:** Takes constant time: Θ(1) (includes one multiplication, one addition, and one assignment)

**Hence, total time complexity of the algorithm will be Θ(n³) for matrix multiplication of order n × n.**

**Check Your Progress:**
1. Write a program in C to find multiplication of two matrices A[3×3] and B[3×3].
2. Find the time complexity of the matrix multiplication algorithm.

### 3.5 Exponent Evaluation

### 3.5.1 Left to Right Binary Exponentiation

**Problem:** Compute aⁿ where n is a positive integer.

**Algorithm: Left to Right Binary Exponentiation**

```
Step I: Pseudo code

Input: aⁿ and binary string of length s for exponent n as an array A[s]
Output: Final value of aⁿ

1. result = a
2. for i = s-2 down to 0
      result = result × result
      if A[i] = 1 then
         result = result × a
3. return result (i.e., aⁿ)
```

**Example:** Compute a¹⁷

- n = 17, binary = 10001, so s = 5
- A = [1, 0, 0, 0, 1] (from most significant to least)

```
Iteration 1: i = 3
    result = a × a = a²
    A[3] = 0, so no multiplication by a

Iteration 2: i = 2
    result = a² × a² = a⁴
    A[2] = 0, so no multiplication by a

Iteration 3: i = 1
    result = a⁴ × a⁴ = a⁸
    A[1] = 0, so no multiplication by a

Iteration 4: i = 0
    result = a⁸ × a⁸ = a¹⁶
    A[0] = 1, so result = a¹⁶ × a = a¹⁷

Final result: a¹⁷
```

**Complexity Analysis:**
- Number of squarings: s-1 (where s is the length of the binary string)
- Number of extra multiplications by a: f(n), where f(n) depends on the number of 1s in the binary representation of n
- Total multiplications: in the range of (s-1) to 2(s-1)
- Since n can be represented in binary using maximum of s bits: n = 2ˢ, which implies s = O(log₂ n)
- **Complexity of the algorithm will be O(log₂ n)**

**Right to Left Binary Exponentiation:**

```
Step I: Pseudo code

Input: aⁿ and binary string of length s
Output: Final value of aⁿ

1. Set x = a
2. if A[0] = 1 then set result = a
   else set result = 1
3. Initialize i = 1
4. compute x = x × x
5. if A[i] = 1 then compute result = result × x
6. Increment i by 1 as i = i + 1 and if i ≤ s-1 then go to step 4
7. return computed value as result
```

**Example:** Compute a¹⁷ using right to left binary exponentiation

- n = 17, binary = 10001, s = 5
- A = [1, 0, 0, 0, 1]

```
Initial: x = a, result = a (since A[0] = 1)

Iteration 1: i = 1
    x = a × a = a²
    A[1] = 0, so result remains a

Iteration 2: i = 2
    x = a² × a² = a⁴
    A[2] = 0, so result remains a

Iteration 3: i = 3
    x = a⁴ × a⁴ = a⁸
    A[3] = 0, so result remains a

Iteration 4: i = 4
    x = a⁸ × a⁸ = a¹⁶
    A[4] = 1, so result = result × x = a × a¹⁶ = a¹⁷

Final result: a¹⁷
```

**Complexity Analysis:**
- Total number of multiplications in the algorithm for computing aⁿ will be in the range of (s-1) to 2(s-1)
- Where s is the length of the binary string equivalent to exponent n
- f(n) represents the number of multiplications in terms of exponent n
- **Complexity of the algorithm will be O(log₂ n)**

**Comparison of Binary Exponentiation Methods:**

| Method | Number of Multiplications | Complexity |
|--------|--------------------------|------------|
| Brute force (n-1 multiplications) | n-1 | O(n) |
| Left to right binary | s-1 to 2(s-1) | O(log n) |
| Right to left binary | s-1 to 2(s-1) | O(log n) |

For a¹⁷:
- Brute force: 16 multiplications
- Binary exponentiation: 5 multiplications (in example)

### 3.6 Searching Algorithms

### 3.6.1 Linear Search

**Definition:** Linear searching is the algorithmic process of finding a particular data item/key element in a large collection of data items. The search process returns the value as true/false whether the searching item/element is found/present in data set or not.

**Algorithm:**
1. Start at the first item/element in the list
2. Compare with the key
3. If the key is not at the current position, move to the next item sequentially
4. Continue until either the key is found or the whole list is exhausted
5. If the list is exhausted without finding the key, conclude it is not present

**Example:** Data set: {7, 17, 3, 9, 25, 18}, Search for key = 25

```
Compare 25 with:
- 7 (not match, move to next)
- 17 (not match, move to next)
- 3 (not match, move to next)
- 9 (not match, move to next)
- 25 (match found at position 5)
```

**Complexity Analysis:**

- **Best Case:** Key found in the first position
  - Only 1 comparison required
  - **Complexity: Θ(1)**

- **Worst Case:** Key at the last position or not present in the list
  - n comparisons required (compare with every element)
  - **Complexity: Θ(n)**

- **Average Case:** On average, key found about halfway into the list
  - Approximately n/2 comparisons
  - **Complexity: Θ(n)** (simplifies to linear)

**Check Your Progress:**
1. What is the best case complexity of linear search? Why?
2. What is the worst case complexity of linear search? Why?

### 3.7 Sorting Algorithms

Sorting techniques are broadly classified into two categories:
- **Internal Sort:** Complete data set to be sorted is available in the computer's main memory
- **External Sort:** Used when the collection of complete data cannot reside in main memory but must reside in secondary storage (e.g., on a disk)

This unit discusses only internal sorting algorithms.

### 3.7.1 Bubble Sort

**Definition:** Bubble sort is a simple sorting algorithm that repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order. The pass through the list is repeated until the list is sorted.

**Algorithm:**

```
// a is an array or the list of n elements to be sorted in ascending order
function bubbleSort(a, n)
{
    for i = 0 to n-2    // outer loop (n-1 passes)
    {
        for j = 0 to n-2-i    // inner loop (comparisons decrease)
        {
            if a[j] > a[j+1]    // if adjacent elements are in wrong order
            {
                swap(a[j], a[j+1])  // swap them
            }
        }
    }
}
```

**Complexity Analysis:**

- **Worst Case:** When the given data set is in descending order that needs to be sorted in ascending order
  - Outer loop will be executed n-1 times
  - Total number of exchanges: 3 × (1 + 2 + ... + n-1) = 3 × n(n-1)/2 = O(n²)
  - Total number of key comparisons: 1 + 2 + ... + n-1 = n(n-1)/2 = O(n²)
  - **Complexity in worst case: Θ(n²)**

- **Average Case:** Consider all possible initial data arrangements
  - Outer loop executed n-1 times
  - Number of exchanges: O(n²)
  - Number of key comparisons: O(n²)
  - **Complexity: Θ(n²)**

**Example:** Sort {23, 18, 37, 8, 11, 15} using bubble sort:

```
Initial: 23 18 37 8 11 15

Pass 1:
- Compare 23 and 18: 23 > 18, swap → 18 23 37 8 11 15
- Compare 23 and 37: 23 < 37, no swap → 18 23 37 8 11 15
- Compare 37 and 8: 37 > 8, swap → 18 23 8 37 11 15
- Compare 37 and 11: 37 > 11, swap → 18 23 8 11 37 15
- Compare 37 and 15: 37 > 15, swap → 18 23 8 11 15 37
After pass 1: 18 23 8 11 15 37 (largest element 37 bubbled to end)

Pass 2:
- Compare 18 and 23: 18 < 23, no swap → 18 23 8 11 15 37
- Compare 23 and 8: 23 > 8, swap → 18 8 23 11 15 37
- Compare 23 and 11: 23 > 11, swap → 18 8 11 23 15 37
- Compare 23 and 15: 23 > 15, swap → 18 8 11 15 23 37
After pass 2: 18 8 11 15 23 37

Pass 3:
- Compare 18 and 8: 18 > 8, swap → 8 18 11 15 23 37
- Compare 18 and 11: 18 > 11, swap → 8 11 18 15 23 37
- Compare 18 and 15: 18 > 15, swap → 8 11 15 18 23 37
After pass 3: 8 11 15 18 23 37

Pass 4:
- Compare 8 and 11: 8 < 11, no swap → 8 11 15 18 23 37
After pass 4: 8 11 15 18 23 37 (sorted)

Final sorted array: {8, 11, 15, 18, 23, 37}
```

### 3.7.2 Insertion Sort

**Definition:** Insertion sort is a simple sorting algorithm that builds the final sorted array one item at a time. It works by taking one element at a time and inserting it into its correct position among the previously sorted elements.

**Algorithm:**

```
// a is an array or the list of n elements to be sorted in ascending order
function insertionSort(a, n)
{
    for i = 1 to n-1    // outer loop
    {
        key = a[i]    // the element to be inserted
        j = i - 1
        
        // Shift elements of a[0..i-1] that are greater than key to one position ahead
        while j ≥ 0 and a[j] > key
        {
            a[j + 1] = a[j]    // shift element right
            j = j - 1
        }
        
        a[j + 1] = key    // insert key at correct position
    }
}
```

**Complexity Analysis:**

- **Worst Case:** When the given data set is in descending order that needs to be sorted in ascending order
  - Outer loop will be executed n-1 times (i ranges from 0 to n-2)
  - Number of comparisons: 1 + 2 + ... + (n-1) = n(n-1)/2 = O(n²)
  - Number of exchanges: 3 × (1 + 2 + ... + n-1) = 3 × n(n-1)/2 = O(n²)
  - **Complexity in worst case: Θ(n²)**

- **Average Case:** Consider all possible initial data arrangements
  - Outer loop executed n-1 times
  - Number of exchanges: O(n²)
  - Number of key comparisons: ~n(n-1)/2 = O(n²) (actually slightly less on average)
  - **Complexity: Θ(n²)**

- **Best Case:** When the given data set is already in ascending order
  - Outer loop executed n-1 times
  - Inner while loop condition a[j] > key is immediately false
  - Number of comparisons: n-1 = O(n)
  - Number of exchanges: 0
  - **Complexity in best case: Θ(n)**

**Example:** Sort {15, 23, 8, 11, 18, 37} using insertion sort:

```
Initial: 15 23 8 11 18 37

i = 1, key = 23, j = 0
- a[0] = 15 > 23? No (15 < 23), while loop not entered
- a[j+1] = a[1] = 23 (no change needed)
After i=1: 15 23 8 11 18 37

i = 2, key = 8, j = 1
- a[1] = 23 > 8? Yes, shift: a[2] = a[1] = 23, j = 0
- a[0] = 15 > 8? Yes, shift: a[1] = a[0] = 15, j = -1
- a[j+1] = a[0] = 8 (insert at position 0)
After i=2: 8 15 23 11 18 37

i = 3, key = 11, j = 2
- a[2] = 23 > 11? Yes, shift: a[3] = a[2] = 23, j = 1
- a[1] = 15 > 11? Yes, shift: a[2] = a[1] = 15, j = 0
- a[0] = 8 > 11? No, while loop ends
- a[j+1] = a[1] = 11 (insert at position 1)
After i=3: 8 11 15 23 18 37

i = 4, key = 18, j = 3
- a[3] = 23 > 18? Yes, shift: a[4] = a[3] = 23, j = 2
- a[2] = 15 > 18? No, while loop ends
- a[j+1] = a[3] = 18 (insert at position 3)
After i=4: 8 11 15 18 23 37

i = 5, key = 37, j = 4
- a[4] = 23 > 37? No, while loop not entered
- a[j+1] = a[5] = 37 (no change needed)
After i=5: 8 11 15 18 23 37 (sorted)

Final sorted array: {8, 11, 15, 18, 23, 37}
```

### 3.7.3 Selection Sort

**Definition:** Selection sort is a simple sorting algorithm that divides the input list into two parts: the sublist of items already sorted, which is built up from left to right at the front of the list, and the sublist of items remaining to be sorted that occupy the rest of the list. It repeatedly selects the smallest (or largest) element from the unsorted sublist and moves it to the sorted sublist.

**Algorithm:**

```
// a is an array or the list of n elements to be sorted in ascending order
function selectionSort(a, n)
{
    for i = 0 to n-2    // outer loop (n-1 passes)
    {
        min_idx = i    // assume minimum is at current position
        for j = i+1 to n-1    // inner loop (find minimum)
        {
            if a[j] < a[min_idx]    // if current element is smaller than assumed minimum
                min_idx = j    // update minimum index
        }
        // Swap the found minimum element with the first element of unsorted part
        swap(a[i], a[min_idx])
    }
}
```

**Complexity Analysis:**

- **Worst Case:** 
  - Outer loop executed n-1 times
  - Total number of comparisons: (n-1) + (n-2) + ... + 1 = n(n-1)/2 = O(n²)
  - Total number of exchanges: n-1 (at most one swap per pass)
  - **Complexity in worst case: Θ(n²)**

- **Average Case:**
  - Outer loop executed n-1 times
  - Number of comparisons: n(n-1)/2 = O(n²)
  - Number of exchanges: n-1
  - **Complexity: Θ(n²)**

- **Best Case:** (When the array is already sorted)
  - Outer loop executed n-1 times
  - Number of comparisons: n(n-1)/2 = O(n²) (still need to find minimum)
  - Number of exchanges: 0 (no swaps needed if we check, but algorithm still runs)
  - **Complexity: Θ(n²)** (comparisons remain the same)

**Example:** Sort {37, 15, 23, 8, 11, 18} using selection sort:

```
Initial: 37 15 23 8 11 18

Pass 1: Find minimum in {37, 15, 23, 8, 11, 18} → 8 at position 4
        Swap a[0] and a[3]: 8 15 23 37 11 18

Pass 2: Find minimum in {15, 23, 37, 11, 18} (from position 1) → 11 at position 4
        Swap a[1] and a[4]: 8 11 23 37 15 18

Pass 3: Find minimum in {23, 37, 15, 18} (from position 2) → 15 at position 4
        Swap a[2] and a[4]: 8 11 15 37 23 18

Pass 4: Find minimum in {37, 23, 18} (from position 3) → 18 at position 5
        Swap a[3] and a[5]: 8 11 15 18 23 37

Pass 5: Find minimum in {23, 37} (from position 4) → 23 at position 4
        No swap needed (already in correct position)

Final sorted array: {8, 11, 15, 18, 23, 37}
```

### 3.8 Summary

- **Euclid's Algorithm:** O(log n) for GCD computation
- **Horner's Rule:** Θ(n) for polynomial evaluation of degree n (more efficient than brute force Θ(3n))
- **Matrix Multiplication:** Θ(n³) for standard algorithm, can be improved with Strassen's algorithm
- **Exponent Evaluation:** O(log n) using binary exponentiation (vs. O(n) brute force)
- **Linear Search:** Best case Θ(1), worst and average case Θ(n)
- **Bubble Sort:** Best case Θ(n), average and worst case Θ(n²)
- **Insertion Sort:** Best case Θ(n), average and worst case Θ(n²)
- **Selection Sort:** Always Θ(n²) for comparisons, Θ(n) for exchanges

### 3.9 Important Exam Questions

#### 2-Mark Questions:

1. **What is the time complexity of Euclid's algorithm for GCD?** [Dec 2021]
2. **State Horner's rule for polynomial evaluation.** [Jun 2023]
3. **What is the complexity of matrix multiplication?** [Jun 2024]
4. **What is the best case complexity of linear search?** [Dec 2021]
5. **What is the worst case complexity of bubble sort?** [Jun 2023]

#### 5-Mark Questions:

1. **Explain Euclid's algorithm for computing GCD with complexity analysis.** [Dec 2021]
2. **Describe Horner's rule for polynomial evaluation with an example. Compare its complexity with the brute force method.** [Jun 2023]
3. **Explain the standard matrix multiplication algorithm with complexity analysis. How can it be improved?** [Jun 2024]
4. **Explain the linear search algorithm with best, worst, and average case complexity.** [Dec 2021]
5. **Compare bubble sort, insertion sort, and selection sort with their best, average, and worst case complexities.** [Jun 2025]

#### 10-Mark/Long Answer Questions:

1. **Explain Euclid's algorithm for GCD with step-by-step example and complexity analysis.** [Dec 2021]
2. **Describe Horner's rule for polynomial evaluation with pseudo-code and example. How does it compare with the brute force method?** [Dec 2021]
3. **Explain the standard matrix multiplication algorithm with Θ(n³) complexity. Describe Strassen's algorithm for improved performance.** [Jun 2023]
4. **Compare linear search and binary search with their best, worst, and average case complexities.** [Jun 2024]
5. **Compare bubble sort, insertion sort, and selection sort with their time complexities. Which is the most efficient and why?** [Jun 2025]

#### Frequently Repeated PYQ Topics:

- Euclid's algorithm for GCD and complexity (Very High Frequency)
- Horner's rule for polynomial evaluation (Very High Frequency)
- Matrix multiplication complexity Θ(n³) (High Frequency)
- Linear search best, worst, average case (High Frequency)
- Bubble sort, insertion sort, selection sort comparison (High Frequency)
- Exponent evaluation with binary method O(log n) (Medium Frequency)
- Comparison of sorting algorithms (Medium Frequency)
- Recurrence relations for simple algorithms (Medium Frequency)
