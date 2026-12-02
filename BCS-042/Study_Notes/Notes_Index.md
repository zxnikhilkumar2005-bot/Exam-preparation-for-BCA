# BCS-042: Introduction to Algorithm Design - Notes Index

## Subject Information
- **Subject:** BCS-042: Introduction to Algorithm Design
- **Level:** Bachelor of Computer Applications (BCA)
- **Term:** Term-End Examination
- **Duration:** 2 Hours
- **Maximum Marks:** 50

## Unit-wise Topic List

### Unit 1: Basics of an Algorithm
- Definition and properties of an algorithm
- Pseudo-code conventions for algorithm expression
- Analysis of algorithms: best, worst, and average case
- Asymptotic notations: Big O, Big Omega, Theta, small o, small omega
- Recurrence relations: substitution method, iteration method, recursion tree method, Master Method
- Divide and conquer technique: three sequential steps (divide, conquer, combine)
- Merge sort algorithm and analysis
- Quick sort algorithm (best, average, worst case)
- Greedy method: characteristics and problems (knapsack, MCST, shortest path)

### Unit 2: Asymptotic Bounds and Divide and Conquer
- Asymptotic notations (detailed definitions and examples)
- Efficiency analysis of algorithms (time and space complexity)
- Comparison of efficiencies of algorithms (growth rate comparison)
- Divide and conquer approach with general recurrence relation
- Binary search algorithm and complexity: Θ(log n)
- Merge sort algorithm: recurrence T(n) = 2T(n/2) + Θ(n), complexity Θ(n log n)
- Quick sort algorithm: best case Θ(n log n), average case Θ(n log n), worst case Θ(n²)
- Integer multiplication: Karatsuba algorithm, complexity Θ(n^log₂³) ≈ Θ(n^1.585)
- Matrix multiplication: standard algorithm Θ(n³), Strassen's algorithm Θ(n^log₂⁷) ≈ Θ(n^2.807)

### Unit 3: Analysis of Simple Algorithms
- Euclid's algorithm for GCD: complexity O(log n)
- Horner's rule for polynomial evaluation: complexity Θ(n)
- Standard matrix multiplication: complexity Θ(n³)
- Exponent evaluation: left to right and right to left binary exponentiation, complexity O(log n)
- Linear search: best case Θ(1), worst and average case Θ(n)
- Bubble sort: best case Θ(n), average and worst case Θ(n²)
- Insertion sort: best case Θ(n), average and worst case Θ(n²)
- Selection sort: always Θ(n²) for comparisons

### Unit 4: Dynamic Programming and Backtracking
- Dynamic programming vs. greedy method
- Principle of optimality
- Fibonacci sequence computation (recursive, top-down memoization, bottom-up)
- 0/1 knapsack problem with dynamic programming table
- Longest common subsequence (LCS) problem
- Backtracking technique and components
- N-Queens problem
- Rat in a maze problem

### Unit 5: Additional Topics and Advanced Algorithms
- Complexity classes: P, NP, NP-complete, NP-hard
- Approximation algorithms and approximation ratio
- Dijkstra's algorithm for single-source shortest path
- Bellman-Ford algorithm for shortest path (handles negative weights)
- Kruskal's algorithm for minimum spanning tree
- Prim's algorithm for minimum spanning tree
- Ford-Fulkerson method for maximum flow in networks
- Traveling salesman problem (TSP) and approximation algorithms

## Important Topics Overview

### High Frequency Topics (Appear Regularly in Exams):
1. Asymptotic notations (Big O, Big Omega, Theta) - definitions and examples
2. Recurrence relations and Master Method
3. Binary search algorithm and complexity
4. Merge sort algorithm and analysis
5. Quick sort best, average, worst case complexities
6. Euclid's algorithm for GCD and O(log n) complexity
7. Horner's rule for polynomial evaluation and Θ(n) complexity
8. Matrix multiplication Θ(n³) complexity
9. Linear search best, worst, average case complexities
10. Sorting algorithms comparison (bubble, insertion, selection)

### Medium Frequency Topics:
11. Divide and conquer three steps
12. Greedy method with knapsack problem
13. Dynamic programming vs. greedy method
14. Principle of optimality
15. Fibonacci sequence with dynamic programming
16. 0/1 knapsack problem with DP table
17. Longest common subsequence problem
18. Backtracking approach for N-Queens problem
19. Rat in a maze problem
20. P vs NP problem definition and significance
21. NP-complete vs NP-hard distinction
22. Dijkstra's algorithm and complexity
23. Minimum spanning tree (Kruskal's and Prim's algorithms)
24. Approximation algorithms and ratio
25. Flow networks and Ford-Fulkerson method

### Lower Frequency Topics:
26. Hamiltonian cycle problem
27. Graph coloring problem
28. Strassen's algorithm for matrix multiplication
29. Christofides algorithm for TSP (1.5-approximation)
30. All-pairs shortest path (Floyd's algorithm)

## Links to Individual Unit Notes

- [Unit 1 Notes](Unit_1_Notes.md) - Basics of an Algorithm
- [Unit 2 Notes](Unit_2_Notes.md) - Asymptotic Bounds and Divide and Conquer
- [Unit 3 Notes](Unit_3_Notes.md) - Analysis of Simple Algorithms
- [Unit 4 Notes](Unit_4_Notes.md) - Dynamic Programming and Backtracking
- [Unit 5 Notes](Unit_5_Notes.md) - Additional Topics and Advanced Algorithms

## PYQ Priority Overview

### December 2021 Exam:
- Question 1: Asymptotic notation (Big O) + algorithm properties [20 marks]
- Question 2: Growth rate arrangement [3 marks]
- Question 3: Quick sort with example [10 marks]
- Question 4: Backtracking definition + two problems [6 marks]
- Question 5: Recurrence relation + Horner's evaluation [11 marks]

### June 2023 Exam:
- Unit 2: Asymptotic notations + comparison [8 marks]
- Unit 3: Horner's rule + polynomial evaluation [8 marks]
- Unit 4: Dynamic programming + Fibonacci [8 marks]
- Unit 5: P vs NP problem [6 marks]

### December 2024 Exam:
- Unit 1: Algorithm analysis + asymptotic notations
- Unit 2: Divide and conquer + merge/quick sort
- Unit 3: Matrix multiplication + complexity
- Unit 4: 0/1 knapsack problem + DP approach

### June 2025 Exam:
- Unit 1: Linear search + binary search complexity
- Unit 2: Recurrence relations + Master Method
- Unit 3: Bubble sort, insertion sort, selection sort comparison
- Unit 5: Approximation algorithms + NP-completeness

### June 2026 Exam:
- All units with emphasis on comparative analysis
- Focus on algorithm design techniques and their applications

## Study Recommendations

1. **Start with Unit 1** - Build strong foundation in algorithm definition, pseudo-code, and asymptotic notations
2. **Master the recurrence relations** - Practice Master Method extensively as it appears in almost every exam
3. **Compare sorting algorithms** - Know the best, average, and worst case for bubble, insertion, and selection sort
4. **Understand DP vs. greedy** - This is a frequently asked conceptual question (2-5 marks)
5. **Practice graph algorithms** - Dijkstra's, Prim's, and Kruskal's algorithms are high-yield topics
6. **Review complexity classes** - P, NP, NP-complete, NP-hard distinctions are important theoretical questions
7. **Work through PYQ papers** - The previous year questions follow patterns; focus on frequently repeated topics

## File Structure

```
Study_Notes/
├── Unit_1_Notes.md
├── Unit_2_Notes.md
├── Unit_3_Notes.md
├── Unit_4_Notes.md
├── Unit_5_Notes.md
├── Important_Questions.md
└── Notes_Index.md
```

## Preparation Tips

- **For 2-mark questions:** Focus on definitions and short explanations
- **For 5-mark questions:** Prepare detailed answers with examples and algorithms
- **For 10-mark questions:** Master the long-answer format with complete algorithms, recurrence relations, and complexity analysis
- **Pseudo-code:** Practice writing algorithms in pseudo-code as examiners often ask for pseudo-code representation
- **Diagrams:** Wherever applicable, include simple flowcharts or tables for algorithm explanation

---

*Last Updated: December 2026*
*Subject: BCS-042 - Introduction to Algorithm Design*
*BCA Course - University Study Notes*
