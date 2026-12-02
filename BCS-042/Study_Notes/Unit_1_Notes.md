# Unit 1: Basics of an Algorithm

## 1.1 Topic Introduction

An algorithm is a fundamental concept in computer science and mathematics. It provides a step-by-step procedure to solve a computational problem. The study of algorithms involves understanding how to define them, how to express them using pseudo-code, and how to analyze their efficiency in terms of time and space complexity. This unit forms the foundation for all subsequent algorithmic studies.

## 1.2 Definition

**Algorithm:** A well-defined computational procedure that takes input and produces output. It is a finite sequence of instructions or steps (inputs) to achieve some particular output.

**Properties of an Algorithm:**
1. **Input:** Zero or more quantities are externally supplied
2. **Output:** At least one quantity is produced
3. **Finiteness:** The algorithm terminates after a finite number of steps
4. **Definiteness:** Each step is precisely defined and unambiguous
5. **Effectiveness:** Each step is basic enough to be carried out, in principle, by a person using only pencil and paper
6. **Independence:** The algorithm is generally language-independent

## 1.3 Pseudo-code Conventions

Pseudo-code is a convenient and informal way to express algorithms. It combines the clarity of English with the structure of programming languages. The following conventions must be used:

1. **Assignment:** Use the `=` operator for assignments (e.g., `x = 0`)
2. **Input/Output:** Use `read`/`write` or `input`/`output` statements
3. **Selection:** Use `if`, `else if`, `else` statements with proper indentation
4. **Repetition:** Use `for` and `while` loops with clear termination conditions
5. **Comments:** Use `/* ... */` for comments
6. **Comments on conventions:** Always end `for` loops with `end-for` and `while` loops with `end-while`

**Example: Finding the maximum of three numbers**

```
   /* find the maximum of three numbers */
   input: a, b, c
   output: max
   
   if a >= b and a >= c then
      max = a
   else if b >= a and b >= c then
      max = b
   else
      max = c
   end-if
```

## 1.4 Analysis and Complexity of Algorithms

**Efficiency Analysis:** The analysis of algorithms involves determining the resources (time and space) required by an algorithm as a function of the input size.

**Three Cases of Analysis:**
1. **Best Case:** The minimum time/space required for any input of size n
2. **Worst Case:** The maximum time/space required for any input of size n
3. **Average Case:** The expected time/space over all possible inputs of size n

*Unless otherwise stated, we always find and write the complexity of an algorithm in the worst case.*

## 1.5 Asymptotic Notations

Asymptotic notations describe the rate of growth of an algorithm's running time as the input size n approaches infinity. There are three basic notations:

### 1.5.1 Theta (Θ) Notation

**Definition:** Θ(g(n)) = {f(n): there exist positive constants c1, c2 and n0 such that 0 ≤ c1·g(n) ≤ f(n) ≤ c2·g(n) for all n ≥ n0}

**Meaning:** Provides both upper and lower bounds. A function f(n) is Θ(g(n)) if it grows at the same rate as g(n). This is called a **tight bound**.

**Example:** 3n + 3 = Θ(n)
- c1 = 3, c2 = 6, n0 = 1
- 3n ≤ 3n + 3 ≤ 6n for all n ≥ 1

### 1.5.2 Big Oh (O) Notation

**Definition:** O(g(n)) = {f(n): there exist positive constants c and n0 such that 0 ≤ f(n) ≤ c·g(n) for all n ≥ n0}

**Meaning:** Expresses the **upper bound** i.e., the maximum (worst) steps required to solve a problem. It gives an asymptotic upper limit on the growth rate of the function.

**Example:** 3n² + 4n + 6 = O(n²)
- c = 13, n0 = 1
- 3n² + 4n + 6 ≤ 13n² for all n ≥ 1

### 1.5.3 Big Omega (Ω) Notation

**Definition:** Ω(g(n)) = {f(n): there exist positive constants c and n0 such that 0 ≤ c·g(n) ≤ f(n) for all n ≥ n0}

**Meaning:** Expresses the **lower bound** i.e., the minimum (at least) steps required to solve a problem. It gives an asymptotic lower limit on the growth rate.

**Example:** 3n² + 4n + 6 = Ω(n²)
- c = 3, n0 = 1
- 3n² ≤ 3n² + 4n + 6 for all n ≥ 1

### 1.5.4 Small o (o) Notation

**Definition:** o(g(n)) = {f(n): for any positive constant c > 0, there exists n0 such that 0 ≤ f(n) < c·g(n) for all n ≥ n0}

**Meaning:** f(n) grows strictly slower than g(n). The bound is not tight.

### 1.5.5 Small Omega (ω) Notation

**Definition:** ω(g(n)) = {f(n): for any positive constant c > 0, there exists n0 such that 0 ≤ c·g(n) < f(n) for all n ≥ n0}

**Meaning:** f(n) grows strictly faster than g(n). The bound is not tight.

## 1.6 Some Useful Theorems

1. **Transitivity:** If f(n) = O(g(n)) and g(n) = O(h(n)), then f(n) = O(h(n))
2. **Reflexivity:** f(n) = O(f(n)), f(n) = Ω(f(n)), f(n) = Θ(f(n))
3. **Symmetry:** f(n) = Θ(g(n)) if and only if g(n) = Θ(f(n))
4. **Transpose symmetry:** f(n) = O(g(n)) if and only if g(n) = Ω(f(n))

## 1.7 Recurrence Relations

A recurrence relation defines a sequence based on one or more initial terms and rules for obtaining further terms from the previous ones. They commonly arise when analyzing divide-and-conquer algorithms.

### 1.7.1 Substitution Method

1. **Guess the form of the solution**
2. **Verify by induction** - prove your guess correct
3. **Solve for constants**

**Example:** T(n) = 2T(n/2) + n
- Guess: T(n) = O(n log n)
- Prove: Show T(n) ≤ c·n log n for some constant c > 0 and all n ≥ n0

### 1.7.2 Iteration Method

Expand the recurrence repeatedly until the pattern becomes clear, then sum the resulting series.

**Example:** T(n) = T(n/2) + n
- T(n) = n + T(n/2)
- = n + n/2 + T(n/4)
- = n + n/2 + n/4 + T(n/8)
- = n(1 + 1/2 + 1/4 + ...) + T(1)
- = 2n + O(1) = O(n)

### 1.7.3 Recursion Tree Method

Draw a tree representing the recurrence and sum the costs at each level.

**Example:** T(n) = 3T(n/4) + n²
- Level 0: n²
- Level 1: 3·(n/4)² = 3n²/16
- Level 2: 3²·(n/16)² = 9n²/256
- Total: n² · (1 + 3/16 + 9/256 + ...) = O(n²)

### 1.7.4 Master Method

For recurrences of the form: T(n) = aT(n/b) + f(n) where a ≥ 1, b > 1

**Case 1:** If f(n) = O(n^(log_b(a-ε))) for some ε > 0, then T(n) = Θ(n^(log_b a))
**Case 2:** If f(n) = Θ(n^(log_b a) · log^k n), then T(n) = Θ(n^(log_b a) · log^(k+1) n)
**Case 3:** If f(n) = Ω(n^(log_b(a+ε))) for some ε > 0, and if a·f(n/b) ≤ c·f(n) for some c < 1 and large n, then T(n) = Θ(f(n))

**Example:** T(n) = 2T(n/2) + n
- a = 2, b = 2, log_b a = log₂ 2 = 1
- f(n) = n = Θ(n^1) = Θ(n^(log_b a))
- This falls into Case 2: T(n) = Θ(n log n)

**Example:** T(n) = T(n/2) + n
- a = 1, b = 2, log_b a = log₂ 1 = 0
- f(n) = n = Ω(n^(0+ε)) = Ω(n^ε) for ε = 1
- Check: 1·f(n/2) = n/2 ≤ c·n for c = 1/2 < 1
- This falls into Case 3: T(n) = Θ(n)

## 1.8 Divide and Conquer Technique

The divide-and-conquer strategy solves problems by breaking them down into smaller sub-problems, solving each sub-problem independently, and then combining their solutions.

**Three Sequential Steps:**

1. **Divide:** Break the original problem into a set of sub-problems that are similar to the original problem but smaller in size
2. **Conquer:** Solve each sub-problem individually (recursively). If the sub-problem size is small enough, solve directly
3. **Combine:** Combine the solutions of the sub-problems to get the solution of the original problem

**Examples of Divide and Conquer Algorithms:**
- **Binary Search:** Divide the array into half, conquer by searching one half, combine is trivial
- **Merge Sort:** Divide into two halves, conquer by recursively sorting, combine by merging two sorted halves
- **Quick Sort:** Divide by partitioning, conquer by recursively sorting, combine is trivial (already sorted)
- **Heap Sort:** Not strictly divide and conquer, but uses heap data structure
- **Binary Multiplication (Karatsuba):** Divide numbers into halves

## 1.9 Greedy Method

The greedy method is used to solve optimization problems. It makes the locally optimal choice at each stage with the hope of finding a global optimum.

**Characteristics:**
- Used to solve optimization problems
- Most general, straightforward method to solve a problem
- Easy to implement, and if efficient exist, are efficient
- Always makes the choice that looks best at the moment (locally optimal)
- Once a choice is rejected, it is never considered again
- **Does not always yield an optimal solution**, but for many problems they do

**Components needed to solve an optimization problem using greedy technique:**
1. **Candidate set (C):** Set of given values or candidates from which a solution is created
2. **Solution set (S):** Structure containing candidates considered and chosen (S ⊆ C)
3. **Feasibility function:** Tests if a set S can be extended to a solution
4. **Selection function:** Chooses the best candidate from C to be added to S
5. **Objective function (ObjF):** Gives the value of the solution

**Problems solved by greedy method:**
- **Knapsack (Fractional) Problem:** Select items in decreasing order of profit-to-weight ratio
- **Minimum Cost Spanning Tree (MCST):** Kruskal's algorithm and Prim's algorithm
- **Single-Source Shortest Path:** Dijkstra's algorithm

## 1.10 Summary

- An algorithm is a finite sequence of well-defined instructions
- Pseudo-code provides a language-independent way to express algorithms
- Asymptotic notations (O, Ω, Θ) describe growth rates of functions
- Recurrence relations analyze divide-and-conquer algorithms
- Three analysis cases: best, worst, and average
- Divide-and-conquer breaks problems into sub-problems, solves them, and combines solutions
- Greedy method makes locally optimal choices for optimization problems

## 1.11 Important Exam Questions

### 2-Mark Questions:

1. **Define algorithm.** What are its properties? [Dec 2021]
2. **What is asymptotic notation?** Explain Big O notation. [Dec 2021]
3. **Define Θ-notation.** How does it differ from O-notation? [Dec 2021]
4. **State the three sequential steps of divide-and-conquer algorithms.** [Dec 2021]
5. **Write any two characteristics of greedy algorithm.** [Dec 2021]

### 5-Mark Questions:

1. **Explain the analysis of an algorithm with best, worst, and average case.** [Dec 2021]
2. **Solve the recurrence relation T(n) = 2T(n/2) + n using the Master Method.** [Dec 2021]
3. **Explain the binary search algorithm with its complexity analysis.** [Dec 2021]
4. **Describe the pseudo-code conventions for writing algorithms.** [Dec 2021]
5. **Explain the linear search algorithm with best, worst, and average case complexity.** [Dec 2021]

### 10-Mark/Long Answer Questions:

1. **Explain the asymptotic notations (Big O, Big Omega, Theta) with mathematical definitions and examples.** [Dec 2021]
2. **Describe the divide-and-conquer technique with the merge sort algorithm, including its recurrence relation and time complexity.** [Dec 2021]
3. **Explain the greedy method with the knapsack (fractional) problem.** [Dec 2021]
4. **State and prove the master method for solving recurrence relations.** [Dec 2021]
5. **Compare and contrast the five fundamental algorithm design techniques: divide and conquer, greedy method, dynamic programming, backtracking, and branch and bound.** [Expected]

### Frequently Repeated PYQ Topics:

- Asymptotic notation definitions and examples (Very High Frequency)
- Recurrence relations and Master Method (High Frequency)
- Binary search algorithm and complexity (High Frequency)
- Divide and conquer with merge sort (High Frequency)
- Greedy method with knapsack problem (High Frequency)
- Algorithm properties and pseudo-code conventions (Medium Frequency)
- Linear and binary search complexity comparison (Medium Frequency)
- Big Oh, Big Omega, Theta notation comparison (Medium Frequency)
- Growth rate comparison of common functions (Medium Frequency)
