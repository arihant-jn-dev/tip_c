# STL Containers Guide - Complete Reference

## Table of Contents
1. [Sequence Containers](#sequence-containers)
2. [Associative Containers](#associative-containers)
3. [Unordered Containers](#unordered-containers)
4. [Container Adaptors](#container-adaptors)

---

## Sequence Containers

### 1. Vector
**Use Case**: Dynamic array, most commonly used container
**Time Complexity**: 
- Access: O(1)
- Insertion/Deletion at end: O(1) amortized
- Insertion/Deletion at middle: O(n)

```cpp
#include <vector>

vector<int> v;
vector<int> v(10);          // Size 10, initialized to 0
vector<int> v(10, 5);       // Size 10, all elements = 5
vector<int> v = {1, 2, 3, 4, 5};

// Access & Modification
v[i];                       // Direct access (no bounds checking)
v.at(i);                    // Safe access (throws exception)
v.front();                  // First element
v.back();                   // Last element

// Insertion
v.push_back(x);             // Add at end
v.insert(v.begin() + i, x); // Insert at position i
v.emplace_back(args...);    // Construct in-place at end

// Deletion
v.pop_back();               // Remove last element
v.erase(v.begin() + i);     // Remove element at position i
v.erase(v.begin() + i, v.begin() + j); // Remove range [i, j)
v.clear();                  // Remove all elements

// Properties
v.size();                   // Number of elements
v.capacity();               // Allocated capacity
v.empty();                  // Check if empty
v.resize(n);                // Resize to n elements
v.reserve(n);               // Reserve capacity for n elements

// Iterators
v.begin(), v.end();         // Forward iterators
v.rbegin(), v.rend();       // Reverse iterators
```

**Pro Tips for Interviews**:
- Use `reserve()` when you know approximate size to avoid reallocations
- `emplace_back()` is more efficient than `push_back()` for complex objects
- Vector invalidates iterators on reallocation

### 2. Deque (Double-ended Queue)
**Use Case**: When you need efficient insertion/deletion at both ends
**Time Complexity**: 
- Access: O(1)
- Insertion/Deletion at ends: O(1)
- Insertion/Deletion at middle: O(n)

```cpp
#include <deque>

deque<int> dq;

// Access (same as vector)
dq[i], dq.at(i), dq.front(), dq.back()

// Insertion
dq.push_front(x);           // Add at beginning
dq.push_back(x);            // Add at end
dq.emplace_front(args...);  // Construct in-place at front
dq.emplace_back(args...);   // Construct in-place at back

// Deletion
dq.pop_front();             // Remove first element
dq.pop_back();              // Remove last element

// Other operations same as vector
```

### 3. List (Doubly Linked List)
**Use Case**: When you need frequent insertion/deletion in middle
**Time Complexity**: 
- Access: O(n)
- Insertion/Deletion anywhere: O(1) if you have iterator

```cpp
#include <list>

list<int> lst;

// No random access operator[]
lst.front(), lst.back()

// Insertion
lst.push_front(x);
lst.push_back(x);
lst.insert(it, x);          // Insert before iterator

// Deletion
lst.pop_front();
lst.pop_back();
lst.erase(it);              // Remove element at iterator
lst.remove(x);              // Remove all elements with value x
lst.remove_if(predicate);   // Remove elements satisfying condition

// List-specific operations
lst.sort();                 // Sort the list
lst.reverse();              // Reverse the list
lst.unique();               // Remove consecutive duplicates
lst.merge(other_list);      // Merge two sorted lists
lst.splice(it, other_list); // Move elements from another list
```

### 4. Array (C++11)
**Use Case**: Fixed-size array with STL interface
**Time Complexity**: O(1) for access

```cpp
#include <array>

array<int, 5> arr = {1, 2, 3, 4, 5};

// Access same as vector
arr[i], arr.at(i), arr.front(), arr.back()

// Fixed size - no insertion/deletion operations
// But has iterators and STL algorithms support
```

### 5. 2D Vector (Multidimensional Arrays)
**Use Case**: Matrix operations, grid-based problems, dynamic 2D arrays
**Time Complexity**: O(1) for access, O(n) for row insertion

```cpp
#include <vector>

// Declaration and Initialization
vector<vector<int>> matrix;                    // Empty 2D vector
vector<vector<int>> matrix(rows, vector<int>(cols)); // rows x cols matrix
vector<vector<int>> matrix(rows, vector<int>(cols, default_value)); // With default value

// Example: 3x4 matrix filled with zeros
vector<vector<int>> grid(3, vector<int>(4, 0));

// Initialization with values
vector<vector<int>> matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12}
};

// Access and Modification
matrix[i][j];                                  // Access element at row i, column j
matrix[i][j] = value;                          // Modify element
matrix.at(i).at(j);                           // Safe access with bounds checking

// Size operations
matrix.size();                                 // Number of rows
matrix[i].size();                             // Number of columns in row i
matrix.empty();                               // Check if empty

// Adding rows and columns
matrix.push_back(vector<int>(cols, value));   // Add a new row
matrix[i].push_back(value);                   // Add element to row i (increase columns)

// Resizing
matrix.resize(new_rows);                      // Resize number of rows
for(auto& row : matrix)                       // Resize each row to new_cols
    row.resize(new_cols);

// Or resize both dimensions at once
matrix.assign(new_rows, vector<int>(new_cols, default_value));

// Iteration patterns
// Method 1: Range-based for loop
for(const auto& row : matrix) {
    for(const auto& element : row) {
        cout << element << " ";
    }
    cout << endl;
}

// Method 2: Traditional loops
for(int i = 0; i < matrix.size(); i++) {
    for(int j = 0; j < matrix[i].size(); j++) {
        cout << matrix[i][j] << " ";
    }
    cout << endl;
}

// Method 3: Iterator-based
for(auto row_it = matrix.begin(); row_it != matrix.end(); ++row_it) {
    for(auto col_it = row_it->begin(); col_it != row_it->end(); ++col_it) {
        cout << *col_it << " ";
    }
    cout << endl;
}

// Common operations for competitive programming
// Fill matrix with specific value
for(auto& row : matrix) {
    fill(row.begin(), row.end(), value);
}

// Find element in 2D vector
bool found = false;
for(int i = 0; i < matrix.size() && !found; i++) {
    auto it = find(matrix[i].begin(), matrix[i].end(), target);
    if(it != matrix[i].end()) {
        cout << "Found at (" << i << ", " << distance(matrix[i].begin(), it) << ")" << endl;
        found = true;
    }
}

// Transpose matrix
vector<vector<int>> transpose(const vector<vector<int>>& matrix) {
    if(matrix.empty()) return {};
    
    int rows = matrix.size();
    int cols = matrix[0].size();
    vector<vector<int>> result(cols, vector<int>(rows));
    
    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            result[j][i] = matrix[i][j];
        }
    }
    return result;
}

// Matrix multiplication
vector<vector<int>> multiply_matrices(const vector<vector<int>>& A, 
                                     const vector<vector<int>>& B) {
    int n = A.size(), m = A[0].size(), p = B[0].size();
    vector<vector<int>> C(n, vector<int>(p, 0));
    
    for(int i = 0; i < n; i++) {
        for(int j = 0; j < p; j++) {
            for(int k = 0; k < m; k++) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
    return C;
}

// Directions for grid traversal (common in interviews)
vector<pair<int, int>> directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}}; // Up, Down, Left, Right
vector<pair<int, int>> diagonal_dirs = {{-1, -1}, {-1, 1}, {1, -1}, {1, 1}}; // Diagonal directions

// Check if position is valid
bool is_valid(const vector<vector<int>>& matrix, int row, int col) {
    return row >= 0 && row < matrix.size() && 
           col >= 0 && col < matrix[0].size();
}

// BFS/DFS in grid
void dfs_grid(vector<vector<int>>& grid, int row, int col, vector<vector<bool>>& visited) {
    if(!is_valid(grid, row, col) || visited[row][col]) return;
    
    visited[row][col] = true;
    
    for(auto [dr, dc] : directions) {
        dfs_grid(grid, row + dr, col + dc, visited);
    }
}
```

**Memory Considerations for 2D Vectors**:
- Each row is a separate vector object, allowing jagged arrays (different row sizes)
- Memory is not necessarily contiguous across rows
- For performance-critical applications, consider using 1D vector with index calculation: `matrix[i * cols + j]`

**Interview Tips for 2D Vectors**:
- Always check bounds before accessing elements
- Consider edge cases: empty matrix, single row/column
- Use range-based loops for cleaner code when possible
- Remember that `matrix.size()` gives rows, `matrix[0].size()` gives columns

---

## Associative Containers (Ordered)

### 1. Set
**Use Case**: Store unique elements in sorted order
**Time Complexity**: O(log n) for all operations
**Implementation**: Usually Red-Black Tree

```cpp
#include <set>

set<int> s;
set<int> s = {3, 1, 4, 1, 5}; // Will store {1, 3, 4, 5}

// Insertion
s.insert(x);                // Returns pair<iterator, bool>
s.emplace(args...);         // Construct in-place

// Deletion
s.erase(x);                 // Remove by value
s.erase(it);                // Remove by iterator
s.erase(it1, it2);          // Remove range

// Search
s.find(x);                  // Returns iterator (s.end() if not found)
s.count(x);                 // Returns 0 or 1 for set
s.contains(x);              // C++20 - returns bool

// Range queries
s.lower_bound(x);           // First element >= x
s.upper_bound(x);           // First element > x
s.equal_range(x);           // Range of elements equal to x

// Properties
s.size(), s.empty(), s.clear()

// Iterators give sorted order
for(auto it = s.begin(); it != s.end(); it++) {
    cout << *it << " ";
}
```

### 2. Multiset
**Use Case**: Like set but allows duplicates

```cpp
#include <set>

multiset<int> ms;

// Same operations as set, but:
ms.count(x);                // Can return > 1
ms.equal_range(x);          // Useful for finding all occurrences

// To remove all occurrences of x:
ms.erase(x);

// To remove single occurrence:
auto it = ms.find(x);
if(it != ms.end()) ms.erase(it);
```

### 3. Map
**Use Case**: Key-value pairs, sorted by key
**Time Complexity**: O(log n) for all operations

```cpp
#include <map>

map<string, int> m;
map<string, int> m = {{"apple", 5}, {"banana", 3}};

// Access & Modification
m[key];                     // Access/create if not exists
m.at(key);                  // Safe access (throws if not exists)

// Insertion
m[key] = value;             // Insert or update
m.insert({key, value});     // Insert (doesn't update if exists)
m.emplace(key, value);      // Construct in-place

// Deletion
m.erase(key);               // Remove by key
m.erase(it);                // Remove by iterator

// Search
m.find(key);                // Returns iterator
m.count(key);               // Returns 0 or 1

// Range operations (same as set)
m.lower_bound(key), m.upper_bound(key), m.equal_range(key)

// Iteration
for(auto& [key, value] : m) {  // C++17 structured binding
    cout << key << ": " << value << endl;
}

// Traditional iteration
for(auto it = m.begin(); it != m.end(); it++) {
    cout << it->first << ": " << it->second << endl;
}
```

### 4. Multimap
**Use Case**: Multiple values for same key

```cpp
#include <map>

multimap<string, int> mm;

// No operator[] because key might have multiple values
mm.insert({key, value});
mm.emplace(key, value);

// Find all values for a key
auto range = mm.equal_range(key);
for(auto it = range.first; it != range.second; it++) {
    cout << it->second << " ";
}
```

---

## Unordered Containers (Hash-based)

### 1. Unordered Set
**Use Case**: Fast lookup without ordering requirement
**Time Complexity**: O(1) average, O(n) worst case

```cpp
#include <unordered_set>

unordered_set<int> us;

// Same interface as set, but:
// - No ordering
// - No lower_bound, upper_bound
// - Average O(1) operations

// Hash function customization for custom types
struct CustomHash {
    size_t operator()(const MyType& obj) const {
        return hash<string>()(obj.str) ^ hash<int>()(obj.num);
    }
};

unordered_set<MyType, CustomHash> custom_set;
```

### 2. Unordered Map
**Use Case**: Fast key-value lookup without ordering

```cpp
#include <unordered_map>

unordered_map<string, int> um;

// Same interface as map, but:
// - No ordering
// - Average O(1) operations
// - Use when you don't need sorted iteration

// Load factor management
um.max_load_factor(0.75);   // Set maximum load factor
um.rehash(bucket_count);    // Rehash with specific bucket count
```

---

## Container Adaptors

### 1. Stack (LIFO)
**Use Case**: Last In First Out operations
**Underlying**: Usually deque, can be vector or list

```cpp
#include <stack>

stack<int> st;

// Operations
st.push(x);                 // Add to top
st.pop();                   // Remove from top (doesn't return)
st.top();                   // Access top element
st.empty();                 // Check if empty
st.size();                  // Number of elements

// Custom underlying container
stack<int, vector<int>> st_vec;
stack<int, list<int>> st_list;
```

### 2. Queue (FIFO)
**Use Case**: First In First Out operations
**Underlying**: Usually deque

```cpp
#include <queue>

queue<int> q;

// Operations
q.push(x);                  // Add to back
q.pop();                    // Remove from front
q.front();                  // Access front element
q.back();                   // Access back element
q.empty(), q.size();
```

### 3. Priority Queue (Max Heap by default)
**Use Case**: Always access maximum/minimum element
**Time Complexity**: O(log n) for push/pop, O(1) for top

```cpp
#include <queue>

priority_queue<int> pq;              // Max heap
priority_queue<int, vector<int>, greater<int>> min_pq; // Min heap

// Operations
pq.push(x);                 // Insert element
pq.pop();                   // Remove top element
pq.top();                   // Access top element
pq.empty(), pq.size();

// Custom comparator
auto cmp = [](const pair<int,int>& a, const pair<int,int>& b) {
    return a.second > b.second; // Min heap based on second element
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> custom_pq(cmp);

// For custom objects
struct Person {
    string name;
    int age;
    
    bool operator<(const Person& other) const {
        return age < other.age; // Max heap based on age
    }
};
priority_queue<Person> person_pq;
```

---

## Interview Tips & Best Practices

### 1. Container Selection Guide
- **Vector**: Default choice for most scenarios
- **Deque**: When you need efficient front insertion
- **List**: When you have frequent middle insertions with known iterators
- **Set/Map**: When you need sorted order and O(log n) operations
- **Unordered Set/Map**: When you need O(1) operations and don't care about order
- **Priority Queue**: For heap operations, scheduling, or algorithms like Dijkstra

### 2. Memory & Performance Considerations
```cpp
// Reserve capacity to avoid reallocations
vector<int> v;
v.reserve(expected_size);

// Use emplace instead of insert for better performance
v.emplace_back(constructor_args);  // Better than v.push_back(Object(args))

// Prefer range-based operations
v.erase(remove(v.begin(), v.end(), value), v.end()); // Erase-remove idiom

// Use const& in loops to avoid copying
for(const auto& element : container) { ... }
```

### 3. Common Pitfalls
- **Iterator Invalidation**: Vector/deque iterators become invalid after reallocation
- **Map vs Unordered_map**: Map for ordered iteration, unordered_map for speed
- **pop() vs top()**: Stack/queue pop() doesn't return the element
- **Multiset erase**: `ms.erase(value)` removes ALL occurrences

### 4. Advanced Usage Patterns
```cpp
// Two-pointer technique with vector
vector<int> nums = {1, 2, 3, 4, 5};
int left = 0, right = nums.size() - 1;

// Sliding window with deque
deque<int> window;

// Custom comparator with map
map<string, int, greater<string>> reverse_map; // Descending order

// Using set for range queries
set<int> s = {1, 3, 5, 7, 9};
auto it = s.lower_bound(4); // Points to 5
auto it2 = s.upper_bound(6); // Points to 7
```

This guide covers the essential STL containers you'll need for SDE2 and Senior SDE interviews. Each container has its specific use cases and performance characteristics that are crucial for solving algorithmic problems efficiently.
