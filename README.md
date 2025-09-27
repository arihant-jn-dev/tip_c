# Complete STL Reference - Master Index

## 📚 Documentation Structure

This comprehensive STL documentation is organized into six main files covering everything you need for SDE2 and Senior SDE level interviews:

### 1. [STL_Containers_Guide.md](./STL_Containers_Guide.md) 📦
**Complete reference for all STL containers**
- **Sequence Containers**: Vector, Deque, List, Array
- **Associative Containers**: Set, Multiset, Map, Multimap  
- **Unordered Containers**: Unordered Set/Map, Hash functions
- **Container Adaptors**: Stack, Queue, Priority Queue
- **Time/Space complexities** for all operations
- **When to use which container** guidelines
- **Memory considerations** and performance tips

### 2. [STL_Algorithms_Guide.md](./STL_Algorithms_Guide.md) ⚡
**Essential algorithms and their applications**
- **Non-modifying Algorithms**: Search, count, find operations
- **Modifying Algorithms**: Transform, replace, remove operations
- **Sorting & Partitioning**: Sort variants, nth_element, partitions
- **Binary Search**: lower_bound, upper_bound, equal_range
- **Set Operations**: Union, intersection, difference
- **Heap Operations**: make_heap, push_heap, pop_heap
- **Numeric Algorithms**: accumulate, partial_sum, inner_product
- **Advanced Patterns**: Iterator combinators, parallel algorithms

### 3. [STL_Utilities_Advanced.md](./STL_Utilities_Advanced.md) 🚀
**Advanced C++ features and utilities**
- **String Operations**: Parsing, tokenization, pattern matching
- **Pair & Tuple**: Multi-value containers and structured bindings
- **Smart Pointers**: unique_ptr, shared_ptr, weak_ptr, RAII
- **Function Objects**: Lambdas, std::function, custom functors
- **Type Traits**: Template metaprogramming, SFINAE, perfect forwarding
- **Iterator Categories**: Custom iterators, iterator adapters
- **Memory Management**: Allocators, memory pools, scope guards
- **Chrono & Time**: High-precision timing, benchmarking
- **Random Generation**: Modern random number generation
- **Modern C++ Features**: Move semantics, CRTP, expression templates

### 4. [STL_Problem_Solving_Patterns.md](./STL_Problem_Solving_Patterns.md) 🎯
**Problem-solving patterns and interview questions**
- **Algorithmic Patterns**: Frequency counting, prefix sums, monotonic stacks
- **Two Pointer Technique**: Same/opposite direction patterns
- **Sliding Window**: Fixed and variable size windows
- **Heap Problems**: Top-K, median finding, meeting rooms
- **Map/Set Patterns**: Complement finding, range mapping, LRU cache
- **Stack/Queue Applications**: Expression evaluation, BFS patterns
- **String Processing**: Pattern matching, transformations, KMP
- **Interview Questions**: Easy, Medium, Hard level problems with solutions
- **Complexity Analysis**: Time/space trade-offs and optimizations
- **Best Practices**: Code organization, performance tips, error handling

### 5. [STL_Iterators_and_Definitions.md](./STL_Iterators_and_Definitions.md) 🔍
**Complete guide to iterators and core STL concepts**
- **Iterator Categories**: Input, Output, Forward, Bidirectional, Random Access
- **Iterator Operations**: Distance, advance, next, prev functions
- **Iterator Adapters**: Reverse, insert, stream, move iterators
- **Range-based Operations**: Modern C++ range syntax and patterns
- **Iterator Patterns**: Safe element removal, finding, custom iterators
- **Iterator Invalidation**: When and why iterators become invalid
- **Performance Considerations**: Iterator efficiency and best practices

### 6. [Non_STL_Data_Structures.md](./Non_STL_Data_Structures.md) 🌳
**Essential data structures not in STL but crucial for interviews**
- **Linked Lists**: Singly, doubly linked lists with advanced operations
- **Binary Trees**: Tree traversals, operations, and algorithms
- **Binary Search Trees**: BST operations, validation, and applications
- **Heaps**: Array-based heap implementation and heap operations
- **Tries**: Prefix trees for string processing and autocomplete
- **Graphs**: Adjacency list/matrix, DFS, BFS, shortest paths
- **Union-Find**: Disjoint set with path compression and union by rank
- **Segment Trees**: Range queries and updates with lazy propagation
- **Fenwick Trees**: Binary indexed trees for prefix sum operations
- **Advanced Trees**: AVL trees and other self-balancing structures

---

## 🎯 Quick Reference by Use Case

### For Competitive Programming
- **Fast I/O**: Vector, unordered_map/set for O(1) operations
- **Range Queries**: Prefix sums, segment trees, fenwick trees
- **Graph Problems**: Adjacency lists, BFS/DFS, shortest paths
- **Sorting**: sort(), partial_sort(), nth_element()
- **Binary Search**: lower_bound(), upper_bound(), binary_search()
- **String Processing**: Tries, KMP algorithm, string hashing

### For System Design Interviews
- **Caching**: unordered_map with list (LRU), priority_queue (LFU)
- **Rate Limiting**: queue with timestamps, circular buffer
- **Data Processing**: map for counting, set for deduplication
- **Memory Management**: Smart pointers, custom allocators
- **Tree Structures**: Tries for autocomplete, B-trees for databases

### For Algorithm Interviews
- **Two Pointers**: Array/string problems, O(1) space solutions
- **Sliding Window**: Substring problems, subarray optimization
- **Heap Operations**: Top-K problems, median maintenance
- **Stack/Queue**: Expression parsing, level-order traversal
- **Hash Tables**: O(1) lookup, frequency analysis
- **Tree Algorithms**: Tree traversals, BST operations, balanced trees
- **Graph Algorithms**: DFS/BFS, shortest paths, cycle detection
- **Union-Find**: Connected components, minimum spanning tree

---

## 📊 Complexity Quick Reference

| Container | Access | Insert | Delete | Search | Space |
|-----------|--------|--------|--------|--------|-------|
| vector | O(1) | O(1)* | O(n) | O(n) | O(n) |
| deque | O(1) | O(1) | O(n) | O(n) | O(n) |
| list | O(n) | O(1) | O(1) | O(n) | O(n) |
| set/map | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| unordered_set/map | O(1)* | O(1)* | O(1)* | O(1)* | O(n) |

*Amortized time complexity

| Algorithm | Best Case | Average | Worst Case |
|-----------|-----------|---------|------------|
| sort() | O(n log n) | O(n log n) | O(n log n) |
| binary_search() | O(1) | O(log n) | O(log n) |
| find() | O(1) | O(n/2) | O(n) |
| heap operations | O(1) | O(log n) | O(log n) |

| Data Structure | Insert | Delete | Search | Space |
|----------------|--------|--------|--------|-------|
| Linked List | O(1) | O(1)* | O(n) | O(n) |
| Binary Tree | O(log n)* | O(log n)* | O(log n)* | O(n) |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(n) |
| Heap | O(log n) | O(log n) | O(n) | O(n) |
| Trie | O(m) | O(m) | O(m) | O(ALPHABET_SIZE * N * M) |
| Union-Find | O(α(n)) | N/A | O(α(n)) | O(n) |
| Segment Tree | O(log n) | O(log n) | O(log n) | O(n) |
| Fenwick Tree | O(log n) | N/A | O(log n) | O(n) |

*Depends on tree balance; m = string length, α = inverse Ackermann function

---

## 🛠️ Essential Headers to Include

```cpp
// Core STL
#include <vector>
#include <array>
#include <deque>
#include <list>
#include <stack>
#include <queue>
#include <priority_queue>

// Associative containers
#include <set>
#include <map>
#include <unordered_set>
#include <unordered_map>

// Algorithms
#include <algorithm>
#include <numeric>

// Utilities
#include <string>
#include <sstream>
#include <utility>  // pair
#include <tuple>
#include <functional>
#include <memory>   // smart pointers
#include <chrono>
#include <random>
#include <type_traits>

// I/O and others
#include <iostream>
#include <iomanip>
#include <fstream>
```

---

## 🚀 Getting Started Roadmap

### Week 1: Foundation
1. Master **vector**, **string**, **map**, **set** basics
2. Learn **iterators** and their categories
3. Understand **2D vectors** and matrix operations
4. Practice basic two-pointer and sliding window problems

### Week 2: Intermediate Patterns  
1. Understand **stack**, **queue**, **priority_queue** applications
2. Learn **unordered_map/set** for O(1) operations
3. Master **linked lists** and **binary trees**
4. Practice heap-based problems and BFS/DFS patterns

### Week 3: Advanced Data Structures
1. Master **tries**, **graphs**, and **Union-Find**
2. Learn **segment trees** and **fenwick trees**
3. Understand **BST operations** and tree algorithms
4. Practice complex string processing and tree problems

### Week 4: Advanced Techniques & Interview Prep
1. Master **prefix sums**, **monotonic stacks**
2. Learn **smart pointers**, **lambda functions**, **move semantics**
3. Practice **iterator invalidation** and performance optimization
4. Solve problems from all difficulty levels

### Week 5: Interview Preparation
1. Focus on **time/space complexity** analysis
2. Practice **explaining your approach** clearly
3. Review **edge cases** and **error handling**
4. Mock interviews with algorithm implementation

---

## 💡 Pro Tips for Interviews

### Before the Interview
- **Know your complexities**: Memorize time/space complexity of common operations
- **Practice on whiteboard**: Many interviews still use physical/virtual whiteboards
- **Prepare examples**: Have concrete examples ready for each data structure

### During the Interview
- **Clarify requirements**: Ask about input constraints, edge cases
- **Start simple**: Begin with brute force, then optimize
- **Think out loud**: Explain your thought process
- **Test your code**: Walk through examples, check edge cases

### Common Mistakes to Avoid
- Using `map` when `unordered_map` would be better (and vice versa)
- Forgetting to check iterator validity (`it != container.end()`)
- Off-by-one errors in binary search and two-pointer techniques
- Not considering integer overflow in sum calculations
- Using `vector.erase()` in loops without updating iterators

---

## 📈 Practice Problems by Pattern

### Essential Easy Problems (Master First)
1. Two Sum → Hash map pattern
2. Valid Parentheses → Stack pattern  
3. Maximum Subarray → Kadane's algorithm
4. Merge Two Sorted Lists → Two pointers
5. Contains Duplicate → Set/hash set usage

### Important Medium Problems
1. 3Sum → Two pointers with sorting
2. Group Anagrams → Hash map with transformation
3. Top K Frequent Elements → Heap usage
4. Longest Substring Without Repeating → Sliding window
5. Container With Most Water → Two pointers optimization

### Challenging Hard Problems
1. Median of Two Sorted Arrays → Binary search on answer
2. Sliding Window Maximum → Monotonic deque
3. Merge k Sorted Lists → Priority queue/heap
4. Word Ladder → BFS with set
5. LRU Cache → Hash map + doubly linked list

---

## 🔧 Debugging and Testing Tips

### Common Debug Strategies
```cpp
// 1. Print intermediate states
cout << "Debug: left=" << left << ", right=" << right << endl;

// 2. Validate assumptions
assert(left <= right);
assert(!container.empty());

// 3. Check boundary conditions
if (index >= 0 && index < vec.size()) {
    // Safe to access vec[index]
}

// 4. Use meaningful test cases
vector<int> empty_case = {};
vector<int> single_case = {42};  
vector<int> duplicate_case = {1, 1, 1, 1};
vector<int> sorted_case = {1, 2, 3, 4, 5};
vector<int> reverse_case = {5, 4, 3, 2, 1};
```

### Performance Profiling
```cpp
// Time measurement
auto start = chrono::high_resolution_clock::now();
your_algorithm();
auto end = chrono::high_resolution_clock::now();
auto duration = chrono::duration_cast<chrono::microseconds>(end - start);
cout << "Time: " << duration.count() << " microseconds" << endl;

// Memory usage estimation
cout << "Container size: " << container.size() << endl;
cout << "Memory usage: ~" << container.size() * sizeof(element_type) << " bytes" << endl;
```

---

## 🎯 What's New in This Updated Version

### ✅ Added Comprehensive Iterator Guide
- **Complete iterator definitions** and categories explanation
- **Iterator operations** like distance, advance, next, prev
- **Iterator adapters** including reverse, insert, stream iterators
- **Iterator invalidation** rules and safe usage patterns
- **Custom iterator** implementation examples

### ✅ Enhanced Container Coverage
- **2D Vector handling** with matrix operations and common patterns
- **Grid traversal techniques** for competitive programming
- **Memory considerations** and performance optimizations
- **Advanced vector operations** like transpose and multiplication

### ✅ Added Non-STL Data Structures
- **Linked Lists**: Singly and doubly linked with advanced operations
- **Binary Trees**: Complete implementation with all traversal methods
- **Binary Search Trees**: Full BST operations and validation
- **Heaps**: Array-based implementation vs STL priority_queue
- **Tries**: Prefix trees for string processing and autocomplete
- **Graphs**: Adjacency list representation with DFS/BFS/shortest paths
- **Union-Find**: With path compression and union by rank
- **Segment Trees**: Range queries with lazy propagation
- **Fenwick Trees**: Binary indexed trees for prefix operations
- **AVL Trees**: Self-balancing BST implementation

### ✅ Expanded Complexity Analysis
- **Detailed time/space complexity** tables for all data structures
- **Performance comparisons** between STL and custom implementations
- **Iterator performance** characteristics and optimization tips

---

This comprehensive STL documentation now covers **everything** you need to excel in SDE2 and Senior SDE interviews. Start with the containers guide, understand iterators deeply, master the algorithms, then move through the advanced utilities and non-STL structures. Finally, practice with the problem-solving patterns. Each file builds upon the previous ones to create a complete understanding of both STL and fundamental data structures.

The documentation now includes:
- **6 comprehensive files** covering all aspects
- **Detailed definitions** and explanations for all concepts
- **Working code examples** for every data structure and algorithm
- **Interview-focused content** with real problem patterns
- **Performance analysis** and optimization techniques

Happy coding! 🚀
