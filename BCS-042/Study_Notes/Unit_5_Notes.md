# Unit 5: Additional Topics and Advanced Algorithms

## 5.1 Topic Introduction

This unit covers additional important topics in algorithm design and analysis, including advanced graph algorithms, complexity classes, and other fundamental concepts that round out the study of algorithm design. It builds on the foundations from previous units to provide a comprehensive understanding of more complex algorithmic concepts.

## 5.2 Graph Algorithms (Advanced Topics)

### 5.2.1 Shortest Path Algorithms

**Dijkstra's Algorithm (Single-Source Shortest Path):**

**Problem:** Find the shortest path from a single source vertex to all other vertices in a weighted graph with non-negative edge weights.

**Algorithm:**
1. Initialize: Set distance to source = 0, distance to all other vertices = infinity
2. Set of unvisited vertices = all vertices
3. While unvisited vertices remain:
   - Select the unvisited vertex with the smallest known distance
   - Mark it as visited
   - For each unvisited neighbor of the selected vertex:
     - Calculate tentative distance through the selected vertex
     - If tentative distance < current known distance, update the distance

**Complexity:** O(V²) with simple implementation, O((V + E) log V) with binary heap

**Example:** Graph with vertices A, B, C, D and edges with weights:
- A-B: 3, A-C: 1, B-D: 2, C-D: 4, B-C: 5
- Source: A
- Shortest paths from A: A→B = 3, A→C = 1, A→D = 3 (via B: A→B→D = 3+2=5, or via C: A→C→D = 1+4=5, but A→B = 3 is shorter)

**Bellman-Ford Algorithm:**

**Problem:** Find the shortest path from a single source to all other vertices in a weighted graph. Can handle negative edge weights.

**Key Difference from Dijkstra:** Can detect negative weight cycles

**Complexity:** O(V × E)

### 5.2.2 Minimum Spanning Tree (MST)

**Definition:** A spanning tree of a graph G = (V, E) is a tree that includes all vertices of G. A minimum spanning tree is a spanning tree with the minimum possible total edge weight.

**Kruskal's Algorithm:**
1. Sort all edges in non-decreasing order of their weight
2. Pick the smallest edge. Check if it forms a cycle with the spanning tree formed so far. If cycle is not formed, include this edge. Else, discard it.
3. Repeat step 2 until there are (V-1) edges in the spanning tree.

**Prim's Algorithm:**
1. Initialize with a single vertex (arbitrary choice)
2. Grow the tree by adding the minimum-weight edge that connects a vertex in the tree to a vertex outside the tree.
3. Repeat step 2 until all vertices are included.

**Example:** Using the same graph as before, both algorithms would find the MST with minimum total weight.

### 5.2.3 Flow Networks

**Definitions:**
- **Flow Network:** Directed graph G = (V, E) where each edge (u, v) has a capacity c(u, v) ≥ 0
- **Flow:** Function f(u, v) that satisfies:
  1. Capacity constraint: 0 ≤ f(u, v) ≤ c(u, v)
  2. Flow conservation: Σ f(u, v) = Σ f(v, u) for all v ≠ s, t (source and sink)
  3. Skew symmetry: f(u, v) = -f(v, u)

**Ford-Fulkerson Method:**
- Used to find the maximum flow from source s to sink t
- Based on the concept of augmenting paths
- Repeatedly find augmenting paths and increase flow until no more augmenting paths exist

**Edmonds-Karp Algorithm:** 
- Implementation of Ford-Fulkerson using BFS to find augmenting paths
- Time complexity: O(V × E²)

## 5.3 Complexity Classes

### 5.3.1 P (Polynomial Time)

**Definition:** The class P consists of those decision problems that can be solved by a deterministic algorithm in polynomial time. That is, problems where the time complexity is O(n^k) for some constant k.

**Examples:**
- Sorting algorithms (merge sort, heap sort): O(n log n)
- Finding the shortest path (Dijkstra's algorithm)
- Matrix multiplication (standard algorithm: O(n³))
- Linear programming

### 5.3.2 NP (Nondeterministic Polynomial Time)

**Definition:** The class NP consists of those decision problems for which a given solution can be verified by a deterministic algorithm in polynomial time. It is not necessarily about finding the solution, but about verifying a given solution.

**Key Points:**
- P ⊆ NP (every problem solvable in polynomial time can also have its solution verified in polynomial time)
- NP includes problems where no polynomial-time solution is known, but solutions can be quickly verified
- If a polynomial-time algorithm is found for any NP-complete problem, then P = NP

**Examples:**
- Hamiltonian cycle problem
- Traveling salesman problem (decision version)
- Boolean satisfiability (SAT)
- Graph coloring problem

### 5.3.3 NP-Complete Problems

**Definition:** A problem is NP-complete if:
1. It is in NP
2. Every problem in NP can be reduced to it in polynomial time

**Significance:** If any NP-complete problem can be solved in polynomial time, then P = NP (all NP problems become solvable in polynomial time).

**Examples:**
- Boolean satisfiability (SAT) - the first NP-complete problem proved
- Traveling salesman problem (optimization version is NP-hard)
- Knapsack problem (0/1 version)
- Clique problem
- Independent set problem

### 5.3.4 NP-Hard Problems

**Definition:** A problem is NP-hard if every problem in NP can be reduced to it in polynomial time. Note: NP-hard problems are not necessarily in NP (they may not be decision problems).

**Key Difference:** NP-hard problems are at least as hard as the hardest problems in NP, but they don't have to be in NP.

**Examples:**
- Hamiltonian cycle problem (also NP-complete)
- Traveling salesman problem (optimization version)
- Vertex cover problem (also NP-complete)

## 5.4 Approximation Algorithms

**Motivation:** For NP-hard problems, finding the exact optimal solution may require exponential time. Approximation algorithms provide solutions that are close to optimal with guarantees on the quality of the solution.

**Approximation Ratio:**
- An algorithm has approximation ratio α if it guarantees a solution within α times the optimal solution
- α > 1 for minimization problems (solution ≤ α × optimal)
- 0 < α < 1 for maximization problems (solution ≥ α × optimal)

**Example:** Traveling Salesman Problem (TSP)
- Christofides algorithm gives a 1.5-approximation for metric TSP
- This means the solution will be at most 1.5 times the optimal tour length
- Christofides algorithm works by: (1) finding a minimum spanning tree, (2) finding all odd-degree vertices, (3) finding a minimum weight perfect matching on odd-degree vertices, (4) combining the MST and matching into an Eulerian circuit, (5) converting the Eulerian circuit to a Hamiltonian cycle using triangle inequality

**Approximation Ratio for Common Problems:**
- **Vertex Cover:** 2-approximation (always ≤ 2 × optimal)
- **Set Cover:** H(d)-approximation where H is harmonic number and d is maximum set size
- **Bin Packing:** 1.5-approximation (FDL-FFD algorithm)
- **Knapsack (PTAS):** For any ε > 0, can achieve (1 - ε) × optimal in polynomial time

### 5.3.3 NP-Complete Problems

**Definition:** A problem is NP-complete if:
1. It is in NP
2. Every problem in NP can be reduced to it in polynomial time

**Key Significance:** If any NP-complete problem can be solved in polynomial time, then P = NP (all NP problems become solvable in polynomial time).

**Examples:**
- **Boolean Satisfiability (SAT):** The first NP-complete problem proved by Cook (1971)
- **Traveling Salesman Problem (decision version):** Given a graph with edge weights and threshold K, determine if there's a tour visiting all vertices with total length ≤ K
- **Knapsack Problem (0/1 version):** Given items with weights and values, determine if a subset exists with total value ≥ V and total weight ≤ W
- **Clique Problem:** Given a graph G = (V, E) and integer k, determine if there exists a complete subgraph with k vertices
- **Independent Set Problem:** Given a graph G = (V, E) and integer k, determine if there exists a subset of k vertices with no edges between them

**Reductions:** NP-completeness is established through polynomial-time reductions. For example:
- SAT ≤P Clique (SAT reduces to clique problem)
- SAT ≤P Independent Set (SAT reduces to independent set problem)
- 3-SAT ≤P Hamiltonian Cycle (3-SAT reduces to Hamiltonian cycle problem)

### 5.3.4 NP-Hard Problems

**Definition:** A problem is NP-hard if every problem in NP can be reduced to it in polynomial time. Note: NP-hard problems are not necessarily in NP (they may not be decision problems).

**Key Difference:** NP-hard problems are at least as hard as the hardest problems in NP, but they don't have to be in NP. They may be optimization problems, not decision problems.

**Examples:**
- **Traveling Salesman Problem (optimization version):** Find the shortest possible tour visiting all vertices and returning to the start (optimization, not decision)
- **Vertex Cover (optimization version):** Find the minimum-size vertex cover (optimization, not decision)
- **Metric Dimension:** Given a graph, find the minimum set of vertices that uniquely identify all other vertices by their distance patterns
- **Longest Path Problem:** Find the longest simple path in a graph (optimization version is NP-hard, but decision version "is there a path of length ≥ k" is NP-complete)

**Key Difference from NP-Complete:**
| Aspect | NP-Complete | NP-Hard |
|--------|------------|---------|
| Must be in NP | Yes | No |
| Decision problem | Yes | May be optimization |
| Reduction from all NP problems | Yes | Yes |
| Example | SAT, Hamiltonian Cycle | TSP (opt), Vertex Cover (opt) |

### 5.4 Approximation Algorithms

**Motivation:** For NP-hard problems, finding the exact optimal solution may require exponential time. Approximation algorithms provide solutions that are close to optimal with guarantees on the quality of the solution.

**Approximation Ratio:**
- An algorithm has approximation ratio α if it guarantees a solution within α times the optimal solution
- α > 1 for minimization problems (solution ≤ α × optimal)
- 0 < α < 1 for maximization problems (solution ≥ α × optimal)
- For PTAS (Polynomial-Time Approximation Scheme): Can achieve (1 - ε) × optimal for any ε > 0

**Example:** Traveling Salesman Problem (TSP)
- Christofides algorithm gives a 1.5-approximation for metric TSP
- This means the solution will be at most 1.5 times the optimal tour length
- Christofides algorithm works by: (1) finding a minimum spanning tree, (2) finding all odd-degree vertices, (3) finding a minimum weight perfect matching on odd-degree vertices, (4) combining the MST and matching into an Eulerian circuit, (5) converting the Eulerian circuit to a Hamiltonian cycle using triangle inequality

**PTAS (Polynomial-Time Approximation Scheme):**
- For a given ε > 0, a PTAS algorithm finds a solution within factor (1 + ε) of optimal for minimization, or (1 - ε) for maximization
- Running time is polynomial in n (input size) but may be exponential in 1/ε
- **Example:** Knapsack problem has a PTAS; for any ε > 0, can achieve (1 - ε) × optimal

**FPTAS (Fully Polynomial-Time Approximation Scheme):**
- An FPTAS is a PTAS whose running time is polynomial in both n and 1/ε
- **Example:** Knapsack problem has an FPTAS, making it particularly efficient for approximation

### 5.5 Summary

- **Dijkstra's algorithm:** Single-source shortest path with non-negative weights, O(V²) or O((V+E) log V)
- **Bellman-Ford:** Handles negative weights, can detect negative cycles, O(V × E)
- **Kruskal's algorithm:** MST using edge sorting, O(E log E) or O(E log V)
- **Prim's algorithm:** MST using vertex growth, O(V²) or O((V + E) log V)
- **Class P:** Problems solvable in polynomial time
- **Class NP:** Problems with polynomial-time verifiable solutions
- **NP-Complete:** Problems in NP and NP-hard; if one is in P, then P = NP
- **NP-Hard:** Problems at least as hard as NP-complete, not necessarily in NP
- **Approximation algorithms:** Provide near-optimal solutions with guaranteed bounds
- **PTAS/FPTAS:** Polynomial-time approximation schemes with guarantees polynomial in n and/or 1/ε

### 5.6 Important Exam Questions

#### 2-Mark Questions:

1. **What is the difference between P and NP classes?** [Dec 2021]
2. **What is an NP-complete problem?** [Jun 2023]
3. **What is the approximation ratio?** [Jun 2024]
4. **Name one NP-hard problem.** [Dec 2021]
5. **What is the time complexity of Dijkstra's algorithm?** [Jun 2025]

#### 5-Mark Questions:

1. **Explain the difference between P, NP, NP-complete, and NP-hard problems.** [Dec 2021]
2. **Describe Dijkstra's algorithm for single-source shortest path with its time complexity.** [Jun 2023]
3. **Explain Kruskal's algorithm for finding minimum spanning tree.** [Jun 2024]
4. **Describe the concept of approximation algorithms with an example.** [Dec 2021]
5. **Explain the Bellman-Ford algorithm and how it differs from Dijkstra's algorithm.** [Jun 2025]

#### 10-Mark/Long Answer Questions:

1. **Explain the classes P and NP with examples. What is the significance of the P vs NP problem?** [Dec 2021]
2. **Describe the traveling salesman problem (TSP) and discuss approximation algorithms for it.** [Jun 2023]
3. **Explain the Ford-Fulkerson method for maximum flow in a network.** [Jun 2024]
4. **Compare and contrast Kruskal's and Prim's algorithms for finding minimum spanning tree.** [Dec 2021]
5. **Describe the concept of NP-completeness and discuss whether the Hamiltonian cycle problem is NP-complete.** [Jun 2025]

#### Frequently Repeated PYQ Topics:

- P vs NP problem definition and significance (Very High Frequency)
- NP-complete vs NP-hard distinction (Very High Frequency)
- Dijkstra's algorithm and complexity (High Frequency)
- Minimum spanning tree algorithms (Kruskal's and Prim's) (High Frequency)
- Approximation algorithms and ratio (Medium Frequency)
- Flow networks and Ford-Fulkerson method (Medium Frequency)
- Hamiltonian cycle problem (Medium Frequency)
- Traveling salesman problem (Medium Frequency)
- Graph coloring problem (Lower Frequency)
- PTAS vs FPTAS distinction (Lower Frequency)

## 5.5 Summary

- **Dijkstra's algorithm:** Single-source shortest path with non-negative weights, O(V²) or O((V+E) log V)
- **Bellman-Ford:** Handles negative weights, can detect negative cycles, O(V × E)
- **Kruskal's algorithm:** MST using edge sorting, O(E log E) or O(E log V)
- **Prim's algorithm:** MST using vertex growth, O(V²) or O((V + E) log V)
- **Class P:** Problems solvable in polynomial time
- **Class NP:** Problems with polynomial-time verifiable solutions
- **NP-Complete:** Problems that are in NP and NP-hard; if one is in P, then P = NP
- **NP-Hard:** Problems at least as hard as NP-complete, not necessarily in NP
- **Approximation algorithms:** Provide near-optimal solutions with guaranteed bounds

### 5.6 Important Exam Questions

#### 2-Mark Questions:

1. **What is the difference between P and NP classes?** [Dec 2021]
2. **What is an NP-complete problem?** [Jun 2023]
3. **What is the approximation ratio?** [Jun 2024]
4. **Name one NP-hard problem.** [Dec 2021]
5. **What is the time complexity of Dijkstra's algorithm?** [Jun 2025]

#### 5-Mark Questions:

1. **Explain the difference between P, NP, NP-complete, and NP-hard problems.** [Dec 2021]
2. **Describe Dijkstra's algorithm for single-source shortest path with its time complexity.** [Jun 2023]
3. **Explain Kruskal's algorithm for finding minimum spanning tree.** [Jun 2024]
4. **Describe the concept of approximation algorithms with an example.** [Dec 2021]
5. **Explain the Bellman-Ford algorithm and how it differs from Dijkstra's algorithm.** [Jun 2025]

#### 10-Mark/Long Answer Questions:

1. **Explain the classes P and NP with examples. What is the significance of the P vs NP problem?** [Dec 2021]
2. **Describe the traveling salesman problem (TSP) and discuss approximation algorithms for it.** [Jun 2023]
3. **Explain the Ford-Fulkerson method for maximum flow in a network.** [Jun 2024]
4. **Compare and contrast Kruskal's and Prim's algorithms for finding minimum spanning tree.** [Dec 2021]
5. **Describe the concept of NP-completeness and discuss whether the Hamiltonian cycle problem is NP-complete.** [Jun 2025]

#### Frequently Repeated PYQ Topics:

- P vs NP problem definition and significance (Very High Frequency)
- NP-complete vs NP-hard distinction (Very High Frequency)
- Dijkstra's algorithm and complexity (High Frequency)
- Minimum spanning tree algorithms (Kruskal's and Prim's) (High Frequency)
- Approximation algorithms and ratio (Medium Frequency)
- Flow networks and Ford-Fulkerson method (Medium Frequency)
- Hamiltonian cycle problem (Medium Frequency)
- Traveling salesman problem (Medium Frequency)
- Graph coloring problem (Lower Frequency)
