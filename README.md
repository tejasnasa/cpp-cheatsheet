# C++ CP & DSA Cheatsheet

> A comprehensive **C++17** reference for competitive programming — from language fundamentals to CF Grandmaster-level (2000+) algorithms.

[![MkDocs Material](https://img.shields.io/badge/MkDocs-Material-blueviolet?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue?logo=cplusplus)](https://en.cppreference.com/w/cpp/17)
[![Live Site](https://img.shields.io/badge/site-cppsheet.tejasnasa.me-cyan)](https://cppsheet.tejasnasa.me)

---

## 🌐 Live Site

**[cppsheet.tejasnasa.me](https://cppsheet.tejasnasa.me)**

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) — full-text search, dark/light mode, one-click code copy, and MathJax rendering out of the box.

---

## 📖 About

This cheatsheet is designed to be your **single tab during a contest**: every algorithm, every data structure, and every C++ trick organised so you can find what you need in seconds.

Every page follows the same convention:

- **Explanation paragraph** above each block — brief, dense, no fluff
- **Inline comments only for non-obvious lines** — code stays readable
- **Complexity table** at the top of each section — best / average / worst / space / stability
- **Copy button** on every code block — one click, paste into your IDE
- **Admonitions** (`note`, `tip`, `warning`) — call out gotchas and edge cases

---

## 🗂️ Repository Structure

```
cpp-cheatsheet/
├── mkdocs.yml                        # MkDocs Material configuration
├── pyproject.toml                    # Python dependencies (uv)
├── docs/
│   ├── index.md                      # Homepage / tier coverage map
│   ├── resources.md                  # Curated books, tools & platforms
│   ├── assets/
│   │   └── favicon.ico
│   ├── stylesheets/
│   │   └── extra.css                 # Custom theme overrides
│   ├── javascripts/
│   │   └── mathjax.js                # MathJax config for Big-O rendering
│   ├── 01-language-fundamentals.md
│   ├── 02-stl-containers.md
│   ├── 03-stl-algorithms-utilities.md
│   ├── 04-sorting-algorithms.md
│   ├── 05-searching-algorithms.md
│   ├── 06-recursion-backtracking-dnc.md
│   ├── 07-linked-lists.md
│   ├── 08-stacks-queues-deques.md
│   ├── 09-trees-bst.md
│   ├── 10-advanced-trees.md
│   ├── 11-graphs-basics.md
│   ├── 12-graphs-shortest-paths.md
│   ├── 13-graphs-advanced.md
│   ├── 14-greedy-algorithms.md
│   ├── 15-dynamic-programming.md
│   ├── 16-number-theory-math.md
│   ├── 17-string-algorithms.md
│   ├── 18-advanced-data-structures.md
│   ├── 19-bit-manipulation.md
│   ├── 20-geometry.md
│   ├── 21-game-theory.md
│   ├── 22-cp-tricks-templates.md
│   └── 23-cpp20-cpp23-features.md
└── cp-handbook.pdf                   # Competitive Programmer's Handbook (local copy)
```

---

## 🏆 Tier Coverage

### T1 · Foundations — Files 01–06
*Target: LeetCode Easy/Medium, CF Div2 A–B*

| File | Title | Key Topics |
|------|-------|-----------|
| 01 | Language Fundamentals | `auto`/`decltype`, references & move semantics, structured bindings, `constexpr`/`if constexpr`, templates & SFINAE, fold expressions, lambdas, type traits, `__builtin_*`, `__int128`, spaceship `<=>`, smart pointers |
| 02 | STL Containers | `vector`, `deque`, `list`, `array`, `set`, `multiset`, `map`, `multimap`, `unordered_map`, `unordered_set`, `stack`, `queue`, `priority_queue`, `bitset`, policy-based DS (`__gnu_pbds::tree`) |
| 03 | STL Algorithms & Utils | `sort`, `binary_search`, `lower_bound`, `upper_bound`, `accumulate`, `iota`, `transform`, `rotate`, `unique`, `next_permutation`, `pair`, `tuple`, `optional`, `variant` |
| 04 | Sorting Algorithms | Bubble, Selection, Insertion, Merge, Quick (randomised), Heap, Counting, Radix, Bucket, Shell — complexity table & stability notes |
| 05 | Searching Algorithms | Linear, Binary (iterative & recursive), Ternary, Exponential, Jump, Interpolation, parametric binary search patterns |
| 06 | Recursion, Backtracking & D&C | Base cases, tail recursion, N-Queens, Sudoku solver, permutations/subsets, closest pair, Master theorem |

### T2 · Core DSA — Files 07–09, 11, 14, 19
*Target: FAANG interviews, CF Div2 C*

| File | Title | Key Topics |
|------|-------|-----------|
| 07 | Linked Lists | Singly/doubly, reversal, Floyd's cycle detection, merge sorted lists, LRU cache, palindrome, clone with random pointer |
| 08 | Stacks, Queues & Deques | Monotonic stack/deque, NGE, largest rectangle in histogram, sliding window max, trapping rain water, valid parentheses |
| 09 | Trees & BST | BFS/DFS traversals, diameter, LCA (naive), BST insert/delete/search, AVL rotations, Morris traversal, path sum problems |
| 11 | Graphs Basics | Adjacency list/matrix, BFS (multi-source, 0-1), DFS, topological sort (Kahn's + DFS), bipartite check, flood fill |
| 14 | Greedy Algorithms | Activity selection, fractional knapsack, Huffman coding, job scheduling, interval merging, jump game I & II |
| 19 | Bit Manipulation | AND/OR/XOR tricks, GCC builtins (`__builtin_popcount/clz/ctz`), bitmask subset enumeration, XOR basis, `std::bitset` DP optimisation |

### T3 · Advanced — Files 10, 12, 13, 15, 18
*Target: CF Div2 D, FAANG Hard*

| File | Title | Key Topics |
|------|-------|-----------|
| 10 | Advanced Trees | Segment tree (point/range update, lazy propagation, persistent), Fenwick/BIT (1D & 2D), Trie, XOR trie, Sparse table, Implicit treap |
| 12 | Graphs: Shortest Paths | Dijkstra, Bellman-Ford, SPFA, Floyd-Warshall, 0-1 BFS, Johnson's, Dial's, A* (concept) |
| 13 | Graphs: Advanced | SCC (Kosaraju, Tarjan), bridges & articulation points, Euler path/circuit, DSU, 2-SAT, HLD, centroid decomposition, max flow (Dinic's) |
| 15 | Dynamic Programming | 1D/2D DP, knapsack variants, LIS O(n log n), LCS, edit distance, interval DP, bitmask DP, digit DP, DP on trees, CHT, Li Chao tree |
| 18 | Advanced Data Structures | DSU with rollback, Sparse Table (RMQ), sqrt decomposition, Mo's algorithm (standard & on trees), Li Chao tree, Cartesian tree, Persistent seg tree |

### T4 · CP Competitive — Files 16, 17, 21
*Target: CF Div1 C–D, ICPC regionals*

| File | Title | Key Topics |
|------|-------|-----------|
| 16 | Number Theory & Math | GCD/LCM, Sieve, Miller-Rabin, Pollard's rho, modular arithmetic, fast power, CRT (Garner's), Euler totient, Möbius, combinatorics, FFT/NTT, matrix exponentiation |
| 17 | String Algorithms | KMP, Z-function, Rabin-Karp, string hashing, suffix array (SA-IS), suffix automaton, Aho-Corasick, Manacher's, Booth's, Duval's |
| 21 | Game Theory | Nim, Sprague-Grundy theorem, MEX, staircase Nim, Wythoff's game, Green Hackenbush, game on graphs |

### T5 · Elite 2000+ — Files 20, 22, 23
*Target: CF 2000+, IOI*

| File | Title | Key Topics |
|------|-------|-----------|
| 20 | Geometry | Point/vector ops, line intersection, convex hull (Graham, Andrew's monotone chain), rotating calipers, closest pair, Shoelace area, Pick's theorem, half-plane intersection |
| 22 | CP Tricks & Templates | Custom CP template, fast I/O macros, HLD, centroid decomposition, virtual tree, CHT, Li Chao tree, max/min-cost flow, interactive problem patterns, stress testing |
| 23 | C++20/23 Features | Ranges, `std::views`, concepts & `requires`, coroutines, `std::format`, `std::span`, `std::expected`, `std::mdspan`, `std::print` |

---

## ⚙️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Site generator | [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) ≥ 9.7.6 |
| Syntax highlighting | `pymdownx.highlight` + `pymdownx.superfences` (JetBrains Mono) |
| Math rendering | `pymdownx.arithmatex` + MathJax 3 CDN |
| Admonitions | `admonition` + `pymdownx.details` |
| Search | Built-in MkDocs search with autocomplete & shareable links |
| HTML minification | `mkdocs-minify-plugin` |
| Package manager | [uv](https://github.com/astral-sh/uv) (Python ≥ 3.14) |
| C++ standard | C++17 base; C++20/23 isolated in file 23 |

---

*Built with ❤️ for competitive programmers — by [Tejas Nasa](https://github.com/tejasnasa)*
