# STL Algorithms Guide - Essential Functions for Competitive Programming

## Table of Contents
1. [Non-modifying Algorithms](#non-modifying-algorithms)
2. [Modifying Algorithms](#modifying-algorithms)
3. [Sorting & Related Operations](#sorting--related-operations)
4. [Binary Search Operations](#binary-search-operations)
5. [Set Operations](#set-operations)
6. [Heap Operations](#heap-operations)
7. [Numeric Operations](#numeric-operations)
8. [Advanced Patterns](#advanced-patterns)

---

## Non-modifying Algorithms

### 1. Search Operations
```cpp
#include <algorithm>

vector<int> v = {1, 2, 3, 4, 5, 3, 6};

// Find first occurrence
auto it = find(v.begin(), v.end(), 3);
if(it != v.end()) {
    cout << "Found at index: " << it - v.begin() << endl;
}

// Find with condition
auto it2 = find_if(v.begin(), v.end(), [](int x) { return x > 4; });

// Find first mismatch between two sequences
vector<int> v2 = {1, 2, 3, 7, 5};
auto [it1, it3] = mismatch(v.begin(), v.end(), v2.begin()); // C++17

// Count occurrences
int count = count(v.begin(), v.end(), 3);  // Returns 2
int count_if = count_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

// Check if all/any/none satisfy condition
bool all_positive = all_of(v.begin(), v.end(), [](int x) { return x > 0; });
bool any_even = any_of(v.begin(), v.end(), [](int x) { return x % 2 == 0; });
bool none_negative = none_of(v.begin(), v.end(), [](int x) { return x < 0; });

// Adjacent find - find first adjacent pair that are equal
vector<int> v3 = {1, 2, 2, 3, 4};
auto adj_it = adjacent_find(v3.begin(), v3.end());

// Search for subsequence
vector<int> pattern = {3, 4, 5};
auto sub_it = search(v.begin(), v.end(), pattern.begin(), pattern.end());
```

### 2. Comparison Operations
```cpp
// Check if two ranges are equal
vector<int> v1 = {1, 2, 3, 4, 5};
vector<int> v2 = {1, 2, 3, 4, 5};
bool are_equal = equal(v1.begin(), v1.end(), v2.begin());

// Lexicographical comparison
bool is_less = lexicographical_compare(v1.begin(), v1.end(), v2.begin(), v2.end());

// For each element
for_each(v.begin(), v.end(), [](int& x) { x *= 2; }); // Modify each element
for_each(v.begin(), v.end(), [](const int& x) { cout << x << " "; }); // Print
```

---

## Modifying Algorithms

### 1. Copy Operations
```cpp
vector<int> source = {1, 2, 3, 4, 5};
vector<int> dest(5);

// Basic copy
copy(source.begin(), source.end(), dest.begin());

// Copy with condition
vector<int> evens;
copy_if(source.begin(), source.end(), back_inserter(evens), 
        [](int x) { return x % 2 == 0; });

// Copy n elements
vector<int> first_three(3);
copy_n(source.begin(), 3, first_three.begin());

// Backward copy (for overlapping ranges)
copy_backward(source.begin(), source.end()-1, source.end());
```

### 2. Fill & Generate Operations
```cpp
vector<int> v(10);

// Fill with value
fill(v.begin(), v.end(), 42);

// Fill n elements
fill_n(v.begin(), 5, 100);

// Generate values
generate(v.begin(), v.end(), []() { return rand() % 100; });

// Generate n values
generate_n(v.begin(), 5, []() { return rand() % 10; });

// Initialize with incremental values
iota(v.begin(), v.end(), 1); // Fills with 1, 2, 3, 4, ...
```

### 3. Transform Operations
```cpp
vector<int> v1 = {1, 2, 3, 4, 5};
vector<int> v2 = {10, 20, 30, 40, 50};
vector<int> result(5);

// Transform single range
transform(v1.begin(), v1.end(), result.begin(), 
          [](int x) { return x * x; });

// Transform two ranges
transform(v1.begin(), v1.end(), v2.begin(), result.begin(),
          [](int a, int b) { return a + b; });

// In-place transform
transform(v1.begin(), v1.end(), v1.begin(), 
          [](int x) { return x * 2; });
```

### 4. Replace Operations
```cpp
vector<int> v = {1, 2, 3, 2, 4, 2, 5};

// Replace all occurrences
replace(v.begin(), v.end(), 2, 99); // Replace all 2s with 99

// Replace with condition
replace_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }, 0);

// Replace and copy to new container
vector<int> result(v.size());
replace_copy(v.begin(), v.end(), result.begin(), 2, 99);
```

### 5. Remove Operations (Erase-Remove Idiom)
```cpp
vector<int> v = {1, 2, 3, 2, 4, 2, 5};

// Remove specific value (doesn't actually remove, returns new end)
auto new_end = remove(v.begin(), v.end(), 2);
v.erase(new_end, v.end()); // Actually remove

// One-liner erase-remove idiom
v.erase(remove(v.begin(), v.end(), 2), v.end());

// Remove with condition
v.erase(remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());

// Remove consecutive duplicates
vector<int> v2 = {1, 1, 2, 2, 2, 3, 3, 4};
sort(v2.begin(), v2.end()); // unique only removes consecutive duplicates
auto new_end2 = unique(v2.begin(), v2.end());
v2.erase(new_end2, v2.end());
```

---

## Sorting & Related Operations

### 1. Sorting
```cpp
vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};

// Basic sort (ascending)
sort(v.begin(), v.end());

// Sort with custom comparator
sort(v.begin(), v.end(), greater<int>()); // Descending

// Sort with lambda
sort(v.begin(), v.end(), [](int a, int b) { return a > b; });

// Partial sort - only sort first n elements
partial_sort(v.begin(), v.begin() + 3, v.end()); // First 3 elements sorted

// Nth element - partition around nth position
nth_element(v.begin(), v.begin() + 4, v.end()); // 5th smallest at index 4

// Stable sort - preserves relative order of equal elements
stable_sort(v.begin(), v.end());

// Check if sorted
bool is_sorted_asc = is_sorted(v.begin(), v.end());
auto unsorted_pos = is_sorted_until(v.begin(), v.end());
```

### 2. Partitioning
```cpp
vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8, 9};

// Partition - move elements satisfying condition to front
auto partition_point = partition(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

// Stable partition - preserves relative order
stable_partition(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

// Check if partitioned
bool is_partitioned_even = is_partitioned(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

// Find partition point
auto part_point = partition_point(v.begin(), v.end(), [](int x) { return x < 5; });
```

---

## Binary Search Operations

### 1. Binary Search (requires sorted range)
```cpp
vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8, 9};

// Binary search - returns true if found
bool found = binary_search(v.begin(), v.end(), 5);

// Lower bound - first position where element can be inserted
auto lb = lower_bound(v.begin(), v.end(), 5); // Points to first element >= 5

// Upper bound - first position after all equal elements
auto ub = upper_bound(v.begin(), v.end(), 5); // Points to first element > 5

// Equal range - returns pair of lower_bound and upper_bound
auto [first, last] = equal_range(v.begin(), v.end(), 5);

// Custom comparator for binary search
vector<pair<int, string>> pairs = {{1, "one"}, {2, "two"}, {3, "three"}};
auto it = lower_bound(pairs.begin(), pairs.end(), make_pair(2, ""), 
                     [](const auto& a, const auto& b) { return a.first < b.first; });
```

---

## Set Operations (on sorted ranges)

```cpp
vector<int> v1 = {1, 2, 3, 4, 5};
vector<int> v2 = {3, 4, 5, 6, 7};
vector<int> result;

// Set union
set_union(v1.begin(), v1.end(), v2.begin(), v2.end(), back_inserter(result));

// Set intersection
result.clear();
set_intersection(v1.begin(), v1.end(), v2.begin(), v2.end(), back_inserter(result));

// Set difference
result.clear();
set_difference(v1.begin(), v1.end(), v2.begin(), v2.end(), back_inserter(result));

// Set symmetric difference
result.clear();
set_symmetric_difference(v1.begin(), v1.end(), v2.begin(), v2.end(), back_inserter(result));

// Check if one set includes another
bool includes_all = includes(v1.begin(), v1.end(), v2.begin(), v2.end());
```

---

## Heap Operations

```cpp
vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};

// Make heap (max heap by default)
make_heap(v.begin(), v.end());

// Add element to heap
v.push_back(10);
push_heap(v.begin(), v.end());

// Remove max element
pop_heap(v.begin(), v.end()); // Moves max to end
v.pop_back(); // Actually remove

// Sort heap
sort_heap(v.begin(), v.end()); // Converts heap to sorted array

// Check if heap
bool is_heap_valid = is_heap(v.begin(), v.end());

// Find first non-heap element
auto heap_end = is_heap_until(v.begin(), v.end());

// Min heap
make_heap(v.begin(), v.end(), greater<int>());
```

---

## Numeric Operations

```cpp
#include <numeric>

vector<int> v = {1, 2, 3, 4, 5};

// Accumulate (sum by default)
int sum = accumulate(v.begin(), v.end(), 0);
int product = accumulate(v.begin(), v.end(), 1, multiplies<int>());

// Inner product (dot product)
vector<int> v2 = {2, 3, 4, 5, 6};
int dot_product = inner_product(v.begin(), v.end(), v2.begin(), 0);

// Partial sum (prefix sum)
vector<int> prefix_sum(v.size());
partial_sum(v.begin(), v.end(), prefix_sum.begin());

// Adjacent difference
vector<int> differences(v.size());
adjacent_difference(v.begin(), v.end(), differences.begin());

// Reduce (C++17) - parallel version of accumulate
int sum_parallel = reduce(v.begin(), v.end(), 0);

// Transform reduce (C++17)
int sum_of_squares = transform_reduce(v.begin(), v.end(), 0, plus<>(), 
                                     [](int x) { return x * x; });

// Exclusive scan (C++17) - like partial_sum but excludes current element
vector<int> exclusive_prefix(v.size());
exclusive_scan(v.begin(), v.end(), exclusive_prefix.begin(), 0);

// Inclusive scan (C++17) - like partial_sum
vector<int> inclusive_prefix(v.size());
inclusive_scan(v.begin(), v.end(), inclusive_prefix.begin());
```

---

## Advanced Patterns & Interview Tips

### 1. Iterator Patterns
```cpp
// Back inserter - automatically grows container
vector<int> source = {1, 2, 3, 4, 5};
vector<int> dest;
copy(source.begin(), source.end(), back_inserter(dest));

// Insert iterator - inserts at specific position
set<int> s = {1, 3, 5};
copy(source.begin(), source.end(), inserter(s, s.end()));

// Ostream iterator - output to stream
copy(source.begin(), source.end(), ostream_iterator<int>(cout, " "));
```

### 2. Lambda Expressions & Function Objects
```cpp
// Capture by value and reference
int threshold = 5;
auto predicate = [threshold](int x) { return x > threshold; };
auto modifier = [&threshold](int x) { threshold += x; return x * 2; };

// Generic lambda (C++14)
auto generic_less = [](const auto& a, const auto& b) { return a < b; };

// Common function objects
sort(v.begin(), v.end(), greater<int>());     // Descending sort
sort(v.begin(), v.end(), less<int>());        // Ascending sort (default)
```

### 3. Algorithm Combinations for Complex Problems
```cpp
// Find kth largest element
vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};
nth_element(v.begin(), v.begin() + k - 1, v.end(), greater<int>());
int kth_largest = v[k-1];

// Remove duplicates from unsorted vector
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());

// Count frequency of each element
map<int, int> freq;
for_each(v.begin(), v.end(), [&freq](int x) { freq[x]++; });

// Or using transform and insert
transform(v.begin(), v.end(), inserter(freq, freq.end()),
          [](int x) { return make_pair(x, 1); });

// Find most frequent element
auto max_freq = max_element(freq.begin(), freq.end(),
    [](const auto& a, const auto& b) { return a.second < b.second; });

// Two pointers technique with algorithms
vector<int> two_sum(vector<int>& nums, int target) {
    vector<pair<int, int>> indexed_nums;
    for(int i = 0; i < nums.size(); i++) {
        indexed_nums.push_back({nums[i], i});
    }
    
    sort(indexed_nums.begin(), indexed_nums.end());
    
    int left = 0, right = indexed_nums.size() - 1;
    while(left < right) {
        int sum = indexed_nums[left].first + indexed_nums[right].first;
        if(sum == target) {
            return {indexed_nums[left].second, indexed_nums[right].second};
        } else if(sum < target) {
            left++;
        } else {
            right--;
        }
    }
    return {};
}
```

### 4. Performance Tips
```cpp
// Use move semantics with algorithms
vector<string> source = {"hello", "world", "cpp"};
vector<string> dest;
transform(make_move_iterator(source.begin()), 
          make_move_iterator(source.end()),
          back_inserter(dest),
          [](string&& s) { return s + "!"; });

// Parallel algorithms (C++17)
#include <execution>
sort(execution::par, v.begin(), v.end());
for_each(execution::par_unseq, v.begin(), v.end(), [](int& x) { x *= 2; });

// Reserve space when using back_inserter
vector<int> result;
result.reserve(source.size());
copy(source.begin(), source.end(), back_inserter(result));
```

### 5. Common Interview Patterns
```cpp
// Sliding window maximum using deque
deque<int> dq; // Stores indices
vector<int> sliding_window_maximum(vector<int>& nums, int k) {
    vector<int> result;
    for(int i = 0; i < nums.size(); i++) {
        // Remove elements outside window
        while(!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }
        
        // Remove smaller elements
        while(!dq.empty() && nums[dq.back()] <= nums[i]) {
            dq.pop_back();
        }
        
        dq.push_back(i);
        
        if(i >= k - 1) {
            result.push_back(nums[dq.front()]);
        }
    }
    return result;
}

// Quick select for kth element
int quick_select(vector<int>& arr, int k) {
    nth_element(arr.begin(), arr.begin() + k, arr.end());
    return arr[k];
}

// Custom sorting for intervals
vector<vector<int>> intervals = {{1,3}, {2,6}, {8,10}, {15,18}};
sort(intervals.begin(), intervals.end(), 
     [](const vector<int>& a, const vector<int>& b) {
         return a[0] < b[0]; // Sort by start time
     });
```

This comprehensive guide covers all the essential STL algorithms you'll need for competitive programming and technical interviews. Master these patterns and you'll be well-equipped for SDE2 and Senior SDE level problems!
