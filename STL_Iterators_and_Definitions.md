# STL Iterators and Core Definitions

## Table of Contents
1. [What are Iterators?](#what-are-iterators)
2. [Iterator Categories](#iterator-categories)
3. [Iterator Operations](#iterator-operations)
4. [Iterator Adapters](#iterator-adapters)
5. [Range-based Operations](#range-based-operations)
6. [Common Iterator Patterns](#common-iterator-patterns)
7. [Iterator Invalidation](#iterator-invalidation)

---

## What are Iterators?

**Definition**: Iterators are objects that provide a uniform way to access and traverse elements in containers. They act as a bridge between algorithms and containers, allowing the same algorithm to work with different container types.

Think of iterators as **generalized pointers** - they point to elements and can be moved to traverse through collections.

### Why Iterators?
```cpp
// Without iterators - container-specific code
vector<int> vec = {1, 2, 3, 4, 5};
for(int i = 0; i < vec.size(); i++) {  // Only works with vector
    cout << vec[i] << " ";
}

// With iterators - generic code
vector<int> vec = {1, 2, 3, 4, 5};
list<int> lst = {1, 2, 3, 4, 5};
set<int> s = {1, 2, 3, 4, 5};

// Same code works for all containers!
template<typename Container>
void print_container(const Container& c) {
    for(auto it = c.begin(); it != c.end(); ++it) {
        cout << *it << " ";
    }
}
```

### Basic Iterator Syntax
```cpp
vector<int> vec = {10, 20, 30, 40, 50};

// Iterator declaration
vector<int>::iterator it;           // Mutable iterator
vector<int>::const_iterator cit;    // Read-only iterator

// Iterator initialization
it = vec.begin();                   // Points to first element
it = vec.end();                     // Points one past last element

// Iterator operations
*it;                                // Dereference - get value
++it;                               // Move to next element
--it;                               // Move to previous element (bidirectional+)
it++;                               // Post-increment
it += 5;                            // Jump forward 5 positions (random access)
it1 == it2;                         // Compare iterators
it1 != it2;                         // Check inequality
```

---

## Iterator Categories

### 1. Input Iterator
**Definition**: Can read values, move forward only, single-pass
**Use Case**: Reading from input streams, one-time traversal

```cpp
// Example: Reading from input stream
istream_iterator<int> input_it(cin);
istream_iterator<int> end_of_stream;

vector<int> numbers;
copy(input_it, end_of_stream, back_inserter(numbers));

// Operations supported:
// *it (read), ++it, it++, it1 == it2, it1 != it2
```

### 2. Output Iterator  
**Definition**: Can write values, move forward only, single-pass
**Use Case**: Writing to output streams, inserting into containers

```cpp
// Example: Writing to output stream
vector<int> numbers = {1, 2, 3, 4, 5};
ostream_iterator<int> output_it(cout, " ");

copy(numbers.begin(), numbers.end(), output_it);

// Operations supported:
// *it = value, ++it, it++
```

### 3. Forward Iterator
**Definition**: Can read/write, move forward only, multi-pass
**Use Case**: Forward lists, hash tables

```cpp
forward_list<int> flist = {1, 2, 3, 4, 5};

// Operations supported:
// *it (read/write), ++it, it++, it1 == it2, it1 != it2
// Multi-pass: can traverse multiple times
for(auto it = flist.begin(); it != flist.end(); ++it) {
    *it *= 2;  // Can modify values
}
```

### 4. Bidirectional Iterator
**Definition**: Can move forward and backward, multi-pass
**Use Case**: Lists, trees (set, map)

```cpp
list<int> lst = {1, 2, 3, 4, 5};
set<int> s = {1, 2, 3, 4, 5};

// Additional operations:
// --it, it-- (can move backward)

auto it = lst.end();
--it;  // Now points to last element

// Reverse traversal
for(auto it = s.rbegin(); it != s.rend(); ++it) {
    cout << *it << " ";  // Prints in reverse order
}
```

### 5. Random Access Iterator
**Definition**: Can jump to any position, fastest iterator type
**Use Case**: Arrays, vectors, deques

```cpp
vector<int> vec = {10, 20, 30, 40, 50};
array<int, 5> arr = {10, 20, 30, 40, 50};

auto it = vec.begin();

// Additional operations:
it += 3;                    // Jump forward 3 positions
it -= 2;                    // Jump backward 2 positions
it[2];                      // Access element at offset 2
it1 - it2;                  // Distance between iterators
it1 < it2;                  // Comparison
it1 > it2;                  // Comparison

// Direct access
cout << vec.begin()[2];     // Access 3rd element
cout << *(vec.begin() + 2); // Same as above
```

---

## Iterator Operations

### Distance and Advance
```cpp
#include <iterator>

vector<int> vec = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto it1 = vec.begin();
auto it2 = vec.begin() + 5;

// Calculate distance between iterators
int dist = distance(it1, it2);  // Returns 5
cout << "Distance: " << dist << endl;

// Advance iterator by n positions
auto it = vec.begin();
advance(it, 3);  // Now points to 4th element
cout << "Element: " << *it << endl;  // Prints 4

// Next and Prev (C++11)
auto next_it = next(it, 2);     // Iterator 2 positions ahead
auto prev_it = prev(it, 1);     // Iterator 1 position back
cout << "Next: " << *next_it << endl;    // Prints 6
cout << "Prev: " << *prev_it << endl;    // Prints 3
```

### Iterator Traits
```cpp
#include <iterator>
#include <type_traits>

template<typename Iterator>
void analyze_iterator(Iterator it) {
    using traits = iterator_traits<Iterator>;
    
    cout << "Value type: " << typeid(typename traits::value_type).name() << endl;
    cout << "Iterator category: " << typeid(typename traits::iterator_category).name() << endl;
    
    // Check iterator category
    if constexpr (is_same_v<typename traits::iterator_category, random_access_iterator_tag>) {
        cout << "This is a random access iterator" << endl;
        // Can use arithmetic operations
    } else if constexpr (is_same_v<typename traits::iterator_category, bidirectional_iterator_tag>) {
        cout << "This is a bidirectional iterator" << endl;
        // Can move forward and backward
    }
}

// Usage
vector<int> vec = {1, 2, 3};
list<int> lst = {1, 2, 3};

analyze_iterator(vec.begin());  // Random access
analyze_iterator(lst.begin());  // Bidirectional
```

---

## Iterator Adapters

### 1. Reverse Iterators
```cpp
vector<int> vec = {1, 2, 3, 4, 5};

// Regular iteration
for(auto it = vec.begin(); it != vec.end(); ++it) {
    cout << *it << " ";  // Prints: 1 2 3 4 5
}

// Reverse iteration
for(auto it = vec.rbegin(); it != vec.rend(); ++it) {
    cout << *it << " ";  // Prints: 5 4 3 2 1
}

// Convert between regular and reverse iterators
auto reg_it = vec.begin() + 2;           // Points to 3
auto rev_it = make_reverse_iterator(reg_it); // Points to 2 (one before)

// Manual reverse iterator creation
reverse_iterator<vector<int>::iterator> my_rev_it(vec.end());
cout << *my_rev_it << endl;  // Prints 5 (last element)
```

### 2. Insert Iterators
```cpp
vector<int> source = {1, 2, 3, 4, 5};
vector<int> dest;
list<int> lst;
set<int> s;

// Back insert iterator - adds elements at the end
copy(source.begin(), source.end(), back_inserter(dest));
// dest is now {1, 2, 3, 4, 5}

// Front insert iterator - adds elements at the beginning
copy(source.begin(), source.end(), front_inserter(lst));
// lst is now {5, 4, 3, 2, 1} (reversed due to front insertion)

// Insert iterator - inserts at specific position
copy(source.begin(), source.end(), inserter(s, s.begin()));
// s is now {1, 2, 3, 4, 5} (set automatically sorts)

// Example: Merging two sorted vectors
vector<int> vec1 = {1, 3, 5};
vector<int> vec2 = {2, 4, 6};
vector<int> merged;

merge(vec1.begin(), vec1.end(), 
      vec2.begin(), vec2.end(), 
      back_inserter(merged));
// merged is now {1, 2, 3, 4, 5, 6}
```

### 3. Stream Iterators
```cpp
#include <iterator>
#include <sstream>

// Input stream iterator - read from stream
string input = "10 20 30 40 50";
istringstream iss(input);
istream_iterator<int> input_it(iss);
istream_iterator<int> end_of_stream;

vector<int> numbers(input_it, end_of_stream);
// numbers is now {10, 20, 30, 40, 50}

// Output stream iterator - write to stream
ostream_iterator<int> output_it(cout, " ");
copy(numbers.begin(), numbers.end(), output_it);
// Prints: 10 20 30 40 50

// Reading from standard input
cout << "Enter numbers (Ctrl+D to end): ";
istream_iterator<int> stdin_it(cin);
istream_iterator<int> stdin_end;
vector<int> user_input(stdin_it, stdin_end);
```

### 4. Move Iterators (C++11)
```cpp
vector<string> source = {"hello", "world", "cpp", "programming"};
vector<string> dest;

// Regular copy - expensive for strings
copy(source.begin(), source.end(), back_inserter(dest));

// Move iterator - transfers ownership, more efficient
vector<string> source2 = {"hello", "world", "cpp", "programming"};
vector<string> dest2;

copy(make_move_iterator(source2.begin()), 
     make_move_iterator(source2.end()), 
     back_inserter(dest2));

// source2 strings are now in undefined state (moved from)
// dest2 contains the original strings without copying
```

---

## Range-based Operations

### C++11 Range-based For Loop
```cpp
vector<int> numbers = {1, 2, 3, 4, 5};

// Traditional iterator loop
for(auto it = numbers.begin(); it != numbers.end(); ++it) {
    cout << *it << " ";
}

// Range-based for loop (syntactic sugar for above)
for(const auto& num : numbers) {
    cout << num << " ";
}

// Modifying elements
for(auto& num : numbers) {
    num *= 2;  // Double each number
}

// With index (C++20 and later, or manual implementation)
for(size_t i = 0; const auto& num : numbers) {
    cout << "Index " << i << ": " << num << endl;
    ++i;
}
```

### C++20 Ranges (Preview)
```cpp
#include <ranges>  // C++20

vector<int> numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// Filter and transform using ranges
auto even_doubled = numbers 
    | views::filter([](int n) { return n % 2 == 0; })
    | views::transform([](int n) { return n * 2; });

for(int n : even_doubled) {
    cout << n << " ";  // Prints: 4 8 12 16 20
}
```

---

## Common Iterator Patterns

### 1. Safe Element Removal
```cpp
vector<int> vec = {1, 2, 3, 4, 5, 2, 6, 2, 7};

// WRONG: Iterator invalidation
for(auto it = vec.begin(); it != vec.end(); ++it) {
    if(*it == 2) {
        vec.erase(it);  // Invalidates iterator!
        // ++it in loop header causes undefined behavior
    }
}

// CORRECT: Update iterator after erase
for(auto it = vec.begin(); it != vec.end(); ) {
    if(*it == 2) {
        it = vec.erase(it);  // erase returns next valid iterator
    } else {
        ++it;
    }
}

// BEST: Use erase-remove idiom
vec.erase(remove(vec.begin(), vec.end(), 2), vec.end());
```

### 2. Finding Elements
```cpp
vector<int> vec = {10, 20, 30, 40, 50};

// Find specific value
auto it = find(vec.begin(), vec.end(), 30);
if(it != vec.end()) {
    cout << "Found at index: " << distance(vec.begin(), it) << endl;
    cout << "Value: " << *it << endl;
} else {
    cout << "Not found" << endl;
}

// Find with condition
auto it2 = find_if(vec.begin(), vec.end(), [](int x) { return x > 35; });
if(it2 != vec.end()) {
    cout << "First element > 35: " << *it2 << endl;
}

// Find in sorted container
vector<int> sorted_vec = {1, 3, 5, 7, 9, 11, 13};
auto lb = lower_bound(sorted_vec.begin(), sorted_vec.end(), 7);
if(lb != sorted_vec.end() && *lb == 7) {
    cout << "Found 7 at index: " << distance(sorted_vec.begin(), lb) << endl;
}
```

### 3. Custom Iterators for Algorithms
```cpp
// Custom range class with iterators
class Range {
private:
    int start, end_val, step;
    
public:
    Range(int s, int e, int st = 1) : start(s), end_val(e), step(st) {}
    
    class iterator {
    private:
        int current, step;
        
    public:
        using iterator_category = forward_iterator_tag;
        using value_type = int;
        using difference_type = int;
        using pointer = int*;
        using reference = int&;
        
        iterator(int curr, int st) : current(curr), step(st) {}
        
        int operator*() const { return current; }
        
        iterator& operator++() {
            current += step;
            return *this;
        }
        
        iterator operator++(int) {
            iterator tmp = *this;
            current += step;
            return tmp;
        }
        
        bool operator==(const iterator& other) const {
            return current >= other.current;  // Handle step > 1
        }
        
        bool operator!=(const iterator& other) const {
            return !(*this == other);
        }
    };
    
    iterator begin() const { return iterator(start, step); }
    iterator end() const { return iterator(end_val, step); }
};

// Usage with STL algorithms
Range r(0, 10, 2);  // Even numbers from 0 to 8

// Works with range-based for
for(int n : r) {
    cout << n << " ";  // Prints: 0 2 4 6 8
}

// Works with STL algorithms
vector<int> vec;
copy(r.begin(), r.end(), back_inserter(vec));

int sum = accumulate(r.begin(), r.end(), 0);
cout << "Sum: " << sum << endl;  // Sum of even numbers
```

---

## Iterator Invalidation

### Understanding When Iterators Become Invalid

**Definition**: Iterator invalidation occurs when an iterator no longer points to a valid element or position in a container due to container modifications.

### Vector Invalidation Rules
```cpp
vector<int> vec = {1, 2, 3, 4, 5};
auto it1 = vec.begin() + 2;  // Points to element 3
auto it2 = vec.end();

// Operations that invalidate ALL iterators:
vec.clear();                 // All iterators invalid
vec.resize(100);             // May reallocate - all iterators invalid
vec.reserve(1000);           // May reallocate - all iterators invalid
vec.shrink_to_fit();         // May reallocate - all iterators invalid

// Push_back may invalidate if reallocation occurs
vec.reserve(10);             // Ensure no reallocation
auto safe_it = vec.begin();
vec.push_back(6);            // safe_it still valid (no reallocation)

// Erase invalidates iterators from erase point to end
vec = {1, 2, 3, 4, 5};
auto it = vec.begin() + 2;   // Points to 3
vec.erase(it);               // it and all following iterators invalid
// vec is now {1, 2, 4, 5}

// Insert invalidates all iterators if reallocation occurs
vec.insert(vec.begin() + 1, 99);  // May invalidate all iterators
```

### List Invalidation Rules
```cpp
list<int> lst = {1, 2, 3, 4, 5};
auto it1 = lst.begin();
auto it2 = ++lst.begin();    // Points to second element

// Only erase invalidates the erased iterator
lst.erase(it2);              // Only it2 is invalid, it1 still valid

// Insert and push operations don't invalidate existing iterators
lst.insert(it1, 99);         // it1 still valid
lst.push_back(6);            // All existing iterators still valid
```

### Map/Set Invalidation Rules
```cpp
map<int, string> m = {{1, "one"}, {2, "two"}, {3, "three"}};
auto it1 = m.find(1);
auto it2 = m.find(2);

// Erase only invalidates the erased iterator
m.erase(it2);                // Only it2 invalid, it1 still valid

// Insert doesn't invalidate existing iterators
m[4] = "four";               // it1 still valid
```

### Safe Iterator Usage Patterns
```cpp
// Pattern 1: Get fresh iterators after modification
vector<int> vec = {1, 2, 3, 4, 5};
for(size_t i = 0; i < vec.size(); ) {
    if(vec[i] % 2 == 0) {
        vec.erase(vec.begin() + i);  // Don't increment i
    } else {
        ++i;  // Only increment if no erase
    }
}

// Pattern 2: Use return value of erase
for(auto it = vec.begin(); it != vec.end(); ) {
    if(*it % 2 == 0) {
        it = vec.erase(it);      // Update iterator
    } else {
        ++it;
    }
}

// Pattern 3: Collect iterators, then erase in reverse
vector<vector<int>::iterator> to_erase;
for(auto it = vec.begin(); it != vec.end(); ++it) {
    if(*it % 2 == 0) {
        to_erase.push_back(it);
    }
}

// Erase in reverse order to avoid invalidation
for(auto rit = to_erase.rbegin(); rit != to_erase.rend(); ++rit) {
    vec.erase(*rit);
}
```

### Performance Considerations
```cpp
// Bad: Frequent reallocations
vector<int> vec;
for(int i = 0; i < 1000000; ++i) {
    vec.push_back(i);  // May cause many reallocations
}

// Good: Reserve space upfront
vector<int> vec;
vec.reserve(1000000);        // Allocate space once
for(int i = 0; i < 1000000; ++i) {
    vec.push_back(i);        // No reallocations, iterators stable
}

// Best: Initialize with size if possible
vector<int> vec(1000000);
iota(vec.begin(), vec.end(), 0);  // Fill with 0, 1, 2, ...
```

This comprehensive guide covers all the essential iterator concepts and definitions you need to understand STL deeply. Iterators are the backbone of the STL, connecting containers and algorithms in a powerful and flexible way.
