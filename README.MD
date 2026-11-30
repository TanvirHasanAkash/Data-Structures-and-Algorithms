<div align="center">

# Data Structures and Algorithms

Implementation, usage, and documentation of all data structures and algorithms.

</div>

## Data Structures

Categorized list of all the data structures.

### Primitive and Foundational Linear Structures
- Primitive Types (Integers, Floats, Characters, Booleans, Pointers/References)
- Static Array
- Dynamic Array (ArrayList / Vector)
- Bit Array (Bitset / Bitmap)
- Matrix / Multidimensional Array
- Sparse Matrix (CSR, CSC, COO)
- String (Immutable & Mutable Character Arrays, Rope)
- Singly Linked List
- Doubly Linked List
- Circular Linked List
- Unrolled Linked List
- XOR Linked List
- Skip List
- Stack
- Queue
- Circular Queue (Ring Buffer)
- Double-Ended Queue (Deque)
- Monotonic Stack
- Monotonic Queue

### Hash-Based and Associative Structures
- Hash Table (Separate Chaining & Open Addressing variants)
- Hash Set
- Hash Map / Dictionary
- Linked Hash Map / Ordered Dictionary
- Cuckoo Hash Table
- Hopscotch Hash Table
- Robin Hood Hash Table
- Consistent Hashing Ring

### Basic and Balanced Trees
- General Tree (N-ary Tree)
- Binary Tree
- Binary Search Tree (BST)
- Threaded Binary Tree
- AVL Tree
- Red-Black Tree
- Splay Tree
- Treap (Tree + Heap)
- Scapegoat Tree
- AA Tree
- Weight-Balanced Tree (BB[α] Tree)
- Tango Tree
- Cartesian Tree

### Heaps and Priority Queues
- Binary Heap (Min-Heap & Max-Heap)
- D-ary Heap
- Min-Max Heap
- Leftist Heap
- Skew Heap
- Binomial Heap
- Fibonacci Heap
- Pairing Heap
- Brodal Queue
- Strict Fibonacci Heap
- Soft Heap
- Radix Heap

### Multi-Way and Disk-Optimized Search Trees
- 2-3 Tree
- 2-3-4 Tree
- B-Tree
- B+ Tree
- B* Tree
- Log-Structured Merge-Tree (LSM-Tree)
- Fractal Tree Index

### String and Prefix Structures
- Trie (Prefix Tree)
- Compressed Trie (Radix Tree / Patricia Trie)
- Ternary Search Tree (TST)
- Suffix Tree
- Suffix Array
- Suffix Automaton (DAWG - Directed Acyclic Word Graph)
- Aho-Corasick Automaton
- Burrows-Wheeler Transform / FM-Index
- Palindromic Tree (Eertree)

### Range Query and Interval Structures
- Prefix Sum Array / Difference Array
- Sparse Table
- Disjoint Sparse Table
- Fenwick Tree (Binary Indexed Tree)
- Segment Tree
- Persistent Segment Tree
- 2D Segment Tree / 2D Fenwick Tree
- Merge Sort Tree
- Wavelet Tree
- Wavelet Matrix
- Interval Tree
- Augmented Binary Search Tree (Order Statistic Tree)

### Disjoint Set and Graph Representations
- Disjoint Set Union (Union-Find)
- Adjacency Matrix
- Adjacency List
- Incidence Matrix
- Edge List
- Compressed Sparse Row (CSR) Graph
- Link/Cut Tree (Dynamic Tree)
- Euler Tour Tree
- Top Tree

### Spatial and Multidimensional Structures
- k-d Tree (k-dimensional Tree)
- Quadtree
- Octree
- R-Tree
- R+ Tree
- R* Tree
- Hilbert R-Tree
- Ball Tree
- VP-Tree (Vantage-Point Tree)
- Cover Tree
- BSP Tree (Binary Space Partitioning)
- Bounding Volume Hierarchy (BVH)
- Range Tree
- M-Tree

### Probabilistic and Succinct Structures
- Bloom Filter
- Counting Bloom Filter
- Cuckoo Filter
- Quotient Filter
- Xor Filter
- Count-Min Sketch
- HyperLogLog
- MinHash
- SimHash
- T-Digest
- KLL Sketch
- Succinct Bit Vector (Rank/Select)
- Louds (Level-Order Unary Degree Sequence)

### Functional, Persistent and Cache-Oblivious Structures
- Persistent Linked List
- Persistent Stack / Queue
- Finger Tree
- Hash Array Mapped Trie (HAMT)
- Relaxed Radix Balanced Tree (RRB-Tree)
- Zipper
- Cache-Oblivious B-Tree (van Emde Boas layout)
- van Emde Boas Tree (vEB Tree)
- X-Fast Trie
- Y-Fast Trie
- Fusion Tree

## Algorithms

Categorized list of all algorithms.

### Tier 1: Foundations & Basic Array/String Processing
- Linear Search
- Binary Search
- Ternary Search
- Exponential Search
- Interpolation Search
- Jump Search
- Two Pointers Technique
- Sliding Window (Fixed and Variable Size)
- Prefix Sum (1D and 2D)
- Difference Array
- Kadane’s Algorithm (Maximum Subarray Sum)
- Boyer–Moore Majority Vote Algorithm
- Dutch National Flag Algorithm (3-Way Partitioning)
- Fisher–Yates Shuffle
- Reservoir Sampling

### Tier 2: Sorting Algorithms
- Bubble Sort
- Selection Sort
- Insertion Sort
- Shell Sort
- Merge Sort
- Quick Sort
- Heap Sort
- Counting Sort
- Radix Sort
- Bucket Sort
- Timsort
- Introsort
- Cycle Sort
- Comb Sort
- Pancake Sorting

### Tier 3: Recursion, Backtracking and Bit Manipulation
- Euclidean Algorithm (GCD) & Extended Euclidean Algorithm
- Binary Exponentiation (Exponentiation by Squaring)
- Brian Kernighan’s Algorithm (Set Bit Counting)
- Bitmasking & Subset Generation
- Gray Code Generation
- Tower of Hanoi
- N-Queens Backtracking
- Sudoku Solver Backtracking
- Knight’s Tour
- Permutations and Combinations Generation
- Subset Sum Backtracking
- Rat in a Maze
- Graph Coloring (Backtracking)
- Hamiltonian Path Backtracking

### Tier 4: Greedy Algorithms
- Activity Selection / Interval Scheduling
- Fractional Knapsack
- Huffman Coding
- Job Sequencing with Deadlines
- Minimum Coin Change (Greedy Canonical Systems)
- Egyptian Fraction
- Optimal Merge Pattern
- Assign Mice to Holes
- Gas Station / Circular Tour

### Tier 5: Divide and Conquer
- Karatsuba Multiplication
- Strassen’s Matrix Multiplication
- Closest Pair of Points
- Merge Sort Inversion Count
- Quickselect (Hoare’s Selection Algorithm)
- Median of Medians (Deterministic Selection)
- Cooley–Tukey Fast Fourier Transform (FFT)
- Number Theoretic Transform (NTT)

### Tier 6: Dynamic Programming (DP)
- Fibonacci / Memoization & Tabulation Patterns
- Climbing Stairs / House Robber (1D Linear DP)
- 0/1 Knapsack
- Unbounded Knapsack
- Coin Change (Combinations and Minimum Coins)
- Rod Cutting
- Longest Common Subsequence (LCS)
- Longest Increasing Subsequence (LIS — O(N²) and O(N/log N)
- Longest Common Substring
- Edit Distance (Levenshtein Distance)
- Matrix Chain Multiplication
- Partition Equal Subset Sum
- Egg Dropping Puzzle
- Longest Palindromic Subsequence & Substring
- Coin Game / Optimal Strategy for a Game
- Bitmask DP (Traveling Salesperson Problem — Held–Karp Algorithm)
- DP on Trees (Tree Diameter, Subtree Size, Rerooting Technique)
- Digit DP
- Profile DP (Broken Profile / Domino Tiling)
- SOS DP (Sum over Subsets)
- Convex Hull Trick (CHT)
- Divide and Conquer DP Optimization
- Knuth’s Optimization

### Tier 7: Tree and Range Query Algorithms
- Depth-First Search (DFS — Preorder, Inorder, Postorder)
- Breadth-First Search (BFS — Level Order)
- Morris Traversal (Inorder & Preorder without Stack/Recursion)
- Lowest Common Ancestor (LCA — Binary Lifting)
- LCA via Euler Tour + Sparse Table (RMQ)
- Heavy-Light Decomposition (HLD)
- Centroid Decomposition
- Small-to-Large Merging (DSU on Tree)
- Kruskal’s Minimum Spanning Tree
- Prim’s Minimum Spanning Tree
- Borůvka’s Minimum Spanning Tree
- Disjoint Set Union (DSU — Union by Rank/Size & Path Compression)
- Segment Tree (Point Update, Range Query)
- Segment Tree with Lazy Propagation
- Persistent Segment Tree
- Merge Sort Tree
- Fenwick Tree (Binary Indexed Tree — 1D and 2D)
- Sparse Table
- Square Root Decomposition
- Mo’s Algorithm (Offline Range Queries)
- Mo’s Algorithm on Trees
- Treap / Implicit Treap Split & Merge
- Splay Tree Rotations

### Tier 8: Graph Algorithms
- Graph Depth-First Search (DFS)
- Graph Breadth-First Search (BFS)
- 0-1 BFS
- Dial’s Algorithm
- Topological Sort (Kahn’s Algorithm — BFS)
- Topological Sort (DFS-based)
- Cycle Detection in Directed and Undirected Graphs
- Bipartite Graph Check
- Flood Fill
- Dijkstra’s Shortest Path Algorithm
- Bellman–Ford Algorithm
- Shortest Path Faster Algorithm (SPFA)
- Floyd–Warshall Algorithm (All-Pairs Shortest Path)
- Johnson’s Algorithm (All-Pairs Shortest Path for Sparse Graphs)
- A* Search Algorithm
- Iterative Deepening A* (IDA*)
- Bidirectional Search
- Kosaraju’s Algorithm (Strongly Connected Components)
- Tarjan’s Algorithm (Strongly Connected Components)
- Tarjan’s Bridge-Finding Algorithm
- Tarjan’s Articulation Points (Cut Vertices) Algorithm
- Block-Cut Tree Construction
- Hierholzer’s Algorithm (Eulerian Path and Circuit)
- Fleury’s Algorithm (Eulerian Path)
- Kosaraju / Tarjan 2-SAT Solver
- Ford–Fulkerson Method (Maximum Flow)
- Edmonds–Karp Algorithm (Maximum Flow)
- Dinic’s Algorithm (Maximum Flow)
- Push–Relabel Algorithm (Maximum Flow)
- Min-Cut Max-Flow Theorem / Stoer–Wagner Minimum Cut
- Minimum Cost Maximum Flow (MCMF)
- Hungarian Algorithm (Kuhn–Munkres — Maximum Weight Bipartite Matching)
- Hopcroft–Karp Algorithm (Maximum Cardinality Bipartite Matching)
- Kuhn’s Algorithm (Bipartite Matching)
- Edmonds’ Blossom Algorithm (General Graph Matching)
- Prüfer Sequence Encoding and Decoding
- Kirchhoff’s Matrix-Tree Theorem (Spanning Tree Counting)

### Tier 9: String Processing Algorithms
- Naive Pattern Searching
- Knuth–Morris–Pratt (KMP) Algorithm
- Z-Algorithm
- Rabin–Karp Rolling Hash Algorithm
- Boyer–Moore String Search Algorithm
- Boyer–Moore–Horspool Algorithm
- Manacher’s Algorithm (Longest Palindromic Substring in O(N))
- Trie Insertion, Search, and Prefix Matching
- Aho–Corasick Automaton (Multi-Pattern Matching)
- Suffix Array Construction (Prefix Doubling & SA-IS)
- Kasai’s Algorithm (LCP Array Construction)
- Suffix Automaton (SAM)
- Ukkonen’s Algorithm (Suffix Tree Construction)
- Palindromic Tree (Eertree)
- Booth’s Algorithm (Lexicographically Minimal String Rotation)
- Duval’s Algorithm (Lyndon Factorization)

### Tier 10: Number Theory and Mathematics
- Sieve of Eratosthenes
- Segmented Sieve
- Linear Sieve (Euler’s Sieve)
- Trial Division Prime Factorization
- Pollard’s Rho Algorithm (Integer Factorization)
- Miller–Rabin Primality Test
- Fermat Primality Test
- Solovay–Strassen Primality Test
- AKS Primality Test
- Euler’s Totient Function (\phi(n))
- Modular Multiplicative Inverse
- Fermat’s Little Theorem & Euler’s Theorem
- Chinese Remainder Theorem (CRT)
- Garner’s Algorithm
- Lucas’s Theorem
- Wilson’s Theorem
- Baby-Step Giant-Step (Discrete Logarithm)
- Pohlig–Hellman Algorithm
- Tonelli–Shanks Algorithm (Modular Square Root)
- Gaussian Elimination & Gauss–Jordan Elimination
- Matrix Exponentiation
- Berlekamp–Massey Algorithm (Linear Recurrence Finder)
- Lagrange Interpolation
- Fast Walsh–Hadamard Transform (FWHT)
- Möbius Inversion
- Dirichlet Convolution
- Inclusion–Exclusion Principle
- Burnside’s Lemma & Pólya Enumeration Theorem
- Sprague–Grundy Theorem (Nim-Values / Impartial Games)
- Simplex Algorithm (Linear Programming)

### Tier 11: Computational Geometry
- Orientation of Three Ordered Points (Cross Product)
- Line Segment Intersection
- Point in Polygon (Ray Casting & Winding Number)
- Graham Scan (Convex Hull)
- Andrew’s Monotone Chain (Convex Hull)
- Jarvis March / Gift Wrapping (Convex Hull)
- Chan’s Algorithm (Output-Sensitive Convex Hull)
- Rotating Calipers (Diameter, Width, Minimum Bounding Rectangle)
- Bentley–Ottmann Algorithm (Sweep Line Segment Intersection)
- Shoelace Formula (Polygon Area)
- Pick’s Theorem
- Sutherland–Hodgman Polygon Clipping
- Half-Plane Intersection
- Voronoi Diagram (Fortune’s Algorithm)
- Delaunay Triangulation (Bowyer–Watson Algorithm)
- Welzl’s Algorithm (Smallest Enclosing Circle)

### Tier 12: Advanced, Randomized and Approximation Algorithms
- Skip List Search, Insertion, and Deletion
- Bloom Filter Insertion and Query
- Count–Min Sketch
- HyperLogLog (Cardinality Estimation)
- Karger’s Algorithm (Randomized Minimum Cut)
- Freivalds’ Algorithm (Matrix Multiplication Verification)
- Las Vegas vs. Monte Carlo Paradigms
- Simulated Annealing
- Genetic Algorithms
- Christofides Algorithm (1.5-Approximation for Metric TSP)
- Greedy Set Cover Approximation
- Consistent Hashing
- Raft / Paxos Consensus Algorithms
