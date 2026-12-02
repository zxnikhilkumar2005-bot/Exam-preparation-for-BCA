# Unit 4: Dynamic Programming and Backtracking

## 4.1 Topic Introduction

This unit covers two important algorithm design techniques: Dynamic Programming and Backtracking. These techniques are used to solve complex problems by breaking them down into simpler sub-problems. Dynamic programming is particularly useful for optimization problems with overlapping sub-problems, while backtracking is used for problem-solving where we need to explore all possible solutions and backtrack when a path doesn't lead to a solution.

## 4.2 Dynamic Programming

### 4.2.1 Basic Concept

**Dynamic Programming (DP)** is a method for solving complex problems by breaking them down into simpler sub-problems. It is applicable when the sub-problems are overlapping, meaning the same sub-problem is solved multiple times.

**Key Principle:** Multistage graph problem can be solved by finding the optimal solution for each sub-problem and storing the results to avoid recomputation.

**Comparison with Divide and Conquer:**
- Divide and Conquer: Sub-problems are independent, solved once, and their results are combined
- Dynamic Programming: Sub-problems are overlapping, solved once, and results are stored for future reference (memoization)

### 4.2.2 Dynamic Programming vs. Greedy Method

| Aspect | Dynamic Programming | Greedy Method |
|--------|-------------------|---------------|
| **Sub-problems** | Overlapping, solved once and stored | Independent, solved once |
| **Optimality** | Guarantees optimal solution (for suitable problems) | Does not always guarantee optimal solution |
| **Approach** | Bottom-up or top-down with memoization | Make locally optimal choice at each stage |
| **Complexity** | Often higher due to storage overhead | Often lower, simpler to implement |
| **Examples** | Fibonacci, knapsack (0/1), shortest path | Fractional knapsack, activity selection |

### 4.2.3 Principle of Optimality

A problem has the **principle of optimality** if an optimal solution to the problem contains within it optimal solutions to sub-problems. That is, if we make a choice, the remaining sub-problem must be solved optimally.

**Formal Statement:** A policy (or decision sequence) is optimal if, regardless of the initial state and decisions, the remaining decisions must constitute an optimal policy with regard to the state resulting from those initial decisions.

### 4.2.4 Fibonacci Sequence (Classic DP Example)

**Problem:** Compute the nth Fibonacci number: F(n) = F(n-1) + F(n-2), with F(0) = 0, F(1) = 1

**Methods:**

1. **Recursive Method (No DP):**
   - T(n) = T(n-1) + T(n-2) + Θ(1)
   - Exponential time: Θ(φⁿ) where φ ≈ 1.618 (golden ratio)
   - Very inefficient due to repeated sub-problem computation

2. **Top-Down with Memoization:**
   - Store already computed values in a table
   - Each Fibonacci number computed once
   - Time complexity: Θ(n)

3. **Bottom-Up Approach:**
   - Compute F(0), F(1), then F(2), F(3), ..., F(n) iteratively
   - Store results in an array
   - Time complexity: Θ(n), Space complexity: Θ(1) (if only keeping last two values)

**Example:** Compute F(5)
- F(0) = 0, F(1) = 1
- F(2) = F(1) + F(0) = 1 + 0 = 1
- F(3) = F(2) + F(1) = 1 + 1 = 2
- F(4) = F(3) + F(2) = 2 + 1 = 3
- F(5) = F(4) + F(3) = 3 + 2 = 5

### 4.2.5 0/1 Knapsack Problem (Dynamic Programming)

**Problem:** Given n items, each with weight wᵢ and value vᵢ, and a knapsack with capacity M. Select items to maximize total value while not exceeding capacity. Each item can be taken or not taken (0/1 decision).

**DP Approach:**
- Let c[i][w] = maximum value that can be obtained using items 1 to i with capacity w
- Recurrence relation:
  - If wᵢ > w: c[i][w] = c[i-1][w] (cannot include item i)
  - If wᵢ ≤ w: c[i][w] = max(vᵢ + c[i-1][w-wᵢ], c[i-1][w]) (take or not take item i)

**Example:** Items with (weight, value): (2, 3), (3, 4), (4, 5), (5, 6), Capacity M = 7

| i \ w | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|-------|---|---|---|---|---|---|---|---|
| 0 (no items) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 (item 1: w=2, v=3) | 0 | 0 | 3 | 3 | 3 | 3 | 3 | 3 |
| 2 (items 1,2: w=3, v=4) | 0 | 0 | 3 | 4 | 4 | 7 | 7 | 7 |
| 3 (items 1,2,3: w=4, v=5) | 0 | 0 | 3 | 4 | 5 | 7 | 8 | 8 |
| 4 (items 1-4: w=5, v=6) | 0 | 0 | 3 | 4 | 5 | 7 | 8 | 9 |

**Optimal solution:** From the table, c[4][7] = 9, which is achieved by including items 2 and 3 (weights 3+4=7, values 4+5=9).

**Table Interpretation:**
- Row i represents the first i items considered
- Column w represents the knapsack capacity
- c[i][w] gives the maximum value achievable
- To find which items are included, trace back from c[4][7]:
  - c[4][7] = 9, item 4 has weight 5 ≤ 7, but c[3][7] = 8 < 9, so item 4 IS included
  - After including item 4 (weight 5), remaining capacity = 7 - 5 = 2
  - c[3][2] = 3, item 3 has weight 4 > 2, so item 3 is NOT included
  - c[2][2] = 3, item 2 has weight 3 > 2, so item 2 is NOT included
  - c[1][2] = 3, item 1 has weight 2 ≤ 2, and c[0][0] = 0, so item 1 IS included
- **Selected items:** Item 1 (weight 2, value 3) and Item 4 (weight 5, value 6)
- **Total weight:** 2 + 5 = 7 ≤ capacity 7
- **Total value:** 3 + 6 = 9

### 4.2.6 Longest Common Subsequence (LCS)

**Problem:** Given two sequences, find the longest subsequence present in both of them. A subsequence is a sequence that appears in the same relative order, but not necessarily contiguous.

**DP Approach:**
- Let L[i][j] = length of LCS of sequences X[1..i] and Y[1..j]
- Recurrence relation:
  - If X[i] = Y[j]: L[i][j] = 1 + L[i-1][j-1]
  - If X[i] ≠ Y[j]: L[i][j] = max(L[i-1][j], L[i][j-1])

**Example:** X = "ABCD", Y = "ACBD"

| i \ j | 0 | 1(A) | 2(C) | 3(B) | 4(D) |
|-------|---|------|------|------|------|
| 0 (no X) | 0 | 0 | 0 | 0 | 0 |
| 1(A) | 0 | 1 | 1 | 1 | 1 |
| 2(AB) | 0 | 1 | 1 | 2 | 2 |
| 3(ABC) | 0 | 1 | 2 | 2 | 2 |
| 4(ABCD) | 0 | 1 | 2 | 2 | 3 |

**LCS length:** 3 (e.g., "ABD" or "ACD")

### 4.3 Backtracking

### 4.3.1 Basic Concept

**Backtracking** is a general algorithmic technique for solving problems recursively by trying to build a solution incrementally, one piece at a time, removing those solutions that fail to satisfy the constraints of the problem at any point in time.

**Key Idea:** 
- Build a solution incrementally
- Check if the current partial solution violates any constraints
- If it does, "backtrack" (undo the last step) and try a different path
- Continue until a complete solution is found or all possibilities are exhausted

### 4.3.2 Components of Backtracking

1. **Candidate Set (C):** Set of nodes, edges in a graph, or given values from which a solution is created
2. **Solution Set (S):** Structure containing those candidate values which are considered and chosen to reach a solution (S ⊆ C)
3. **Solution Function:** Tests whether a given set of candidates gives a solution (not necessarily optimal)
4. **Selection Function:** Chooses the best candidate from C to be added to the solution set S
5. **Feasibility Function:** Tests if a set S can be extended to a solution (not necessarily optimal)
6. **Objective Function:** Gives the value of the solution

### 4.3.3 N-Queens Problem

**Problem:** Place n queens on an n × n chessboard so that no two queens threaten each other. A queen can attack horizontally, vertically, or diagonally.

**Backtracking Approach:**
1. Place a queen in the first row, first column
2. Move to the next row, try to place a queen in a column where it's not attacked
3. If a safe position is found, move to the next row
4. If no safe position is found in the current row, backtrack to the previous row and move the queen to the next safe position
5. Repeat until all n queens are placed or all possibilities are exhausted

**Example:** 4-Queens problem (n = 4)

```
Solution 1:
.Q..
...Q
Q...
..Q.

Solution 2:
..Q.
Q...
...Q
.Q..
```

### 4.3.4 Maze Problem (Rat in a Maze)

**Problem:** A rat starts from the source position (0,0) in a square maze of order n and needs to reach the destination position (n-1, n-1). The rat can move in two directions: forward and down.

**Maze Representation:**
- 1: Open cell (rat can move through)
- 0: Blocked cell (rat cannot move through)

**Backtracking Algorithm:**
1. Check if the current cell is valid (within bounds, not blocked, not already visited)
2. Mark the current cell as part of the solution path
3. Try moving forward (right)
4. If forward move doesn't lead to solution, try moving down
5. If neither move leads to solution, backtrack (unmark the current cell)
6. Repeat until destination is reached or all possibilities exhausted

**Example:** 4×4 maze:
```
1 0 0 0
1 1 0 1
0 1 0 0
1 1 1 1
```

**Solution path:** (0,0) → (1,0) → (2,1) → (3,1) → (3,2) → (3,3)

### 4.4 Summary

- **Dynamic Programming:** Used for problems with overlapping sub-problems, guarantees optimal solution, uses memoization or tabulation
- **Backtracking:** Used for problems where we need to explore all possible solutions, useful for constraint satisfaction problems
- **Fibonacci:** Classic DP example, Θ(n) with bottom-up, Θ(φⁿ) with naive recursion
- **0/1 Knapsack:** DP approach with table, O(n × M) time complexity
- **LCS:** DP approach, O(m × n) time complexity where m and n are sequence lengths
- **N-Queens:** Backtracking approach, exponential time in worst case
- **Maze/Rat in a Maze:** Backtracking approach, explores valid paths

### 4.5 Important Exam Questions

#### 2-Mark Questions:

1. **What is the principle of optimality?** [Dec 2021]
2. **What is the difference between divide and conquer and dynamic programming?** [Jun 2023]
3. **What is the time complexity of Fibonacci using recursion?** [Jun 2024]
4. **What is backtracking?** [Dec 2021]
5. **What is the N-Queens problem?** [Jun 2023]

#### 5-Mark Questions:

1. **Explain the dynamic programming approach for the 0/1 knapsack problem with an example.** [Dec 2021]
2. **Describe the Fibonacci sequence computation using dynamic programming (both top-down and bottom-up).** [Jun 2023]
3. **Explain the longest common subsequence problem with its dynamic programming solution.** [Jun 2024]
4. **Describe the backtracking approach for the N-Queens problem.** [Dec 2021]
5. **Explain the rat in a maze problem with backtracking algorithm.** [Jun 2025]

#### 10-Mark/Long Answer Questions:

1. **Explain the dynamic programming technique with the 0/1 knapsack problem. Derive the recurrence relation and explain the table-filling process.** [Dec 2021]
2. **Describe the principle of optimality and explain how it is applied to the Fibonacci sequence computation.** [Jun 2023]
3. **Explain the longest common subsequence problem with its dynamic programming algorithm, recurrence relation, and complexity analysis.** [Jun 2024]
4. **Describe the backtracking approach for the N-Queens problem with a suitable example. How does it differ from the brute force method?** [Dec 2021]
5. **Explain the rat in a maze problem with backtracking. Derive the algorithm and discuss its time complexity.** [Jun 2025]

#### Frequently Repeated PYQ Topics:

- Dynamic programming vs. greedy method comparison (Very High Frequency)
- Fibonacci sequence with DP (Very High Frequency)
- 0/1 knapsack problem with DP table (High Frequency)
- Longest common subsequence (High Frequency)
- Backtracking vs. brute force (High Frequency)
- N-Queens problem (Medium Frequency)
- Rat in a maze problem (Medium Frequency)
- Principle of optimality (Medium Frequency)
- Comparison of DP, divide and conquer, and greedy methods (Medium Frequency)
