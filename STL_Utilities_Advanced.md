# STL Utilities & Advanced Features

## Table of Contents
1. [String Operations](#string-operations)
2. [Pair & Tuple](#pair--tuple)
3. [Smart Pointers](#smart-pointers)
4. [Function Objects & Functors](#function-objects--functors)
5. [Type Traits & Utilities](#type-traits--utilities)
6. [Iterator Categories](#iterator-categories)
7. [Memory Management](#memory-management)
8. [Chrono & Time](#chrono--time)
9. [Random Number Generation](#random-number-generation)
10. [Advanced C++ Features for Interviews](#advanced-c-features-for-interviews)

---

## String Operations

### 1. Basic String Operations
```cpp
#include <string>
#include <sstream>

string s = "Hello World";

// Access
s[i];                           // Direct access
s.at(i);                        // Safe access
s.front(), s.back();            // First and last character

// Modification
s.push_back('!');               // Add character at end
s.pop_back();                   // Remove last character
s.append(" C++");               // Append string
s += " Programming";            // Concatenate

// Insertion & Deletion
s.insert(5, " Beautiful");      // Insert at position
s.erase(5, 10);                // Erase 10 chars from position 5
s.clear();                      // Clear all

// Search
size_t pos = s.find("World");          // Find substring
size_t pos2 = s.find('o');             // Find character
size_t pos3 = s.find("o", 5);          // Find starting from position 5
size_t rpos = s.rfind("o");            // Find last occurrence

// Check if found
if(pos != string::npos) {
    cout << "Found at position: " << pos << endl;
}

// Find first/last of any character in set
string vowels = "aeiou";
size_t vowel_pos = s.find_first_of(vowels);
size_t consonant_pos = s.find_first_not_of(vowels);

// Substring
string sub = s.substr(6, 5);           // From position 6, length 5
string suffix = s.substr(6);           // From position 6 to end

// Replace
s.replace(6, 5, "Universe");           // Replace 5 chars from pos 6

// Case conversion (not built-in, but common pattern)
transform(s.begin(), s.end(), s.begin(), ::tolower);
transform(s.begin(), s.end(), s.begin(), ::toupper);

// String to number conversion
string num_str = "123";
int num = stoi(num_str);               // String to int
long l = stol(num_str);                // String to long
double d = stod("123.45");             // String to double

// Number to string
string int_str = to_string(123);
string double_str = to_string(123.45);
```

### 2. String Stream Operations
```cpp
#include <sstream>

// String stream for parsing
string line = "apple,banana,orange";
stringstream ss(line);
string token;
vector<string> tokens;

while(getline(ss, token, ',')) {       // Split by comma
    tokens.push_back(token);
}

// String stream for formatting
stringstream formatter;
formatter << "Value: " << 42 << ", Percentage: " << 85.5 << "%";
string formatted = formatter.str();

// Parse mixed data types
string data = "John 25 85.5";
stringstream parser(data);
string name;
int age;
double score;
parser >> name >> age >> score;

// Reset stringstream
ss.str("");                            // Clear content
ss.clear();                            // Clear flags
```

### 3. String Algorithms
```cpp
// Palindrome check
bool is_palindrome(const string& s) {
    return equal(s.begin(), s.begin() + s.size()/2, s.rbegin());
}

// Remove whitespace
string trim(string s) {
    s.erase(s.begin(), find_if(s.begin(), s.end(), 
            [](unsigned char ch) { return !isspace(ch); }));
    s.erase(find_if(s.rbegin(), s.rend(), 
            [](unsigned char ch) { return !isspace(ch); }).base(), s.end());
    return s;
}

// String tokenization
vector<string> split(const string& s, char delimiter) {
    vector<string> tokens;
    stringstream ss(s);
    string token;
    while(getline(ss, token, delimiter)) {
        tokens.push_back(token);
    }
    return tokens;
}

// Join strings
string join(const vector<string>& strings, const string& delimiter) {
    if(strings.empty()) return "";
    
    string result = strings[0];
    for(size_t i = 1; i < strings.size(); i++) {
        result += delimiter + strings[i];
    }
    return result;
}
```

---

## Pair & Tuple

### 1. Pair Operations
```cpp
#include <utility>

// Creation
pair<int, string> p1(1, "one");
pair<int, string> p2 = {2, "two"};
auto p3 = make_pair(3, "three");

// Access
cout << p1.first << ", " << p1.second << endl;

// Comparison (lexicographic)
pair<int, int> p4 = {1, 5};
pair<int, int> p5 = {1, 3};
cout << (p4 > p5) << endl;            // true (5 > 3)

// Swapping
swap(p1, p2);

// Pair in containers
vector<pair<int, string>> pairs = {{1, "one"}, {2, "two"}};
sort(pairs.begin(), pairs.end());     // Sort by first element

// Custom comparison for pairs
sort(pairs.begin(), pairs.end(), 
     [](const auto& a, const auto& b) {
         return a.second < b.second;   // Sort by second element
     });

// Using pairs for coordinates
pair<int, int> point = {3, 4};
int distance_squared = point.first * point.first + point.second * point.second;
```

### 2. Tuple Operations (C++11)
```cpp
#include <tuple>

// Creation
tuple<int, string, double> t1(1, "hello", 3.14);
auto t2 = make_tuple(2, "world", 2.71);

// Access
get<0>(t1);                           // Access by index
get<int>(t1);                         // Access by type (if unique)

// Structured binding (C++17)
auto [id, name, value] = t1;

// Tuple size and element type
constexpr size_t size = tuple_size_v<decltype(t1)>;
using first_type = tuple_element_t<0, decltype(t1)>;

// Comparison
tuple<int, string> ta = {1, "apple"};
tuple<int, string> tb = {1, "banana"};
cout << (ta < tb) << endl;            // true

// Tuple concatenation
auto combined = tuple_cat(t1, make_tuple(4, 5));

// Apply function to tuple elements (C++17)
auto sum = apply([](int a, int b, int c) { return a + b + c; }, 
                 make_tuple(1, 2, 3));

// Forward as tuple
template<typename F, typename... Args>
auto call_with_tuple(F&& f, Args&&... args) {
    return apply(forward<F>(f), forward_as_tuple(args...));
}
```

---

## Smart Pointers (C++11)

### 1. Unique Pointer
```cpp
#include <memory>

// Creation
unique_ptr<int> ptr1 = make_unique<int>(42);
unique_ptr<int[]> arr_ptr = make_unique<int[]>(10);

// Access
cout << *ptr1 << endl;
cout << ptr1.get() << endl;           // Get raw pointer

// Transfer ownership
unique_ptr<int> ptr2 = move(ptr1);    // ptr1 becomes nullptr

// Release ownership
int* raw_ptr = ptr2.release();        // ptr2 becomes nullptr
delete raw_ptr;                       // Manual cleanup needed

// Reset
ptr2.reset(new int(100));            // Delete old, assign new
ptr2.reset();                        // Delete and set to nullptr

// Custom deleter
auto deleter = [](int* p) { 
    cout << "Deleting " << *p << endl; 
    delete p; 
};
unique_ptr<int, decltype(deleter)> custom_ptr(new int(42), deleter);

// Use in containers
vector<unique_ptr<int>> ptr_vector;
ptr_vector.push_back(make_unique<int>(1));
ptr_vector.push_back(make_unique<int>(2));
```

### 2. Shared Pointer
```cpp
// Creation
shared_ptr<int> sptr1 = make_shared<int>(42);
shared_ptr<int> sptr2 = sptr1;        // Shared ownership

// Reference count
cout << sptr1.use_count() << endl;    // Returns 2

// Weak reference to break cycles
weak_ptr<int> wptr = sptr1;
if(auto locked = wptr.lock()) {       // Convert to shared_ptr
    cout << *locked << endl;
}

// Custom deleter
shared_ptr<int> custom_sptr(new int(42), [](int* p) {
    cout << "Custom delete" << endl;
    delete p;
});

// Aliasing constructor (share ownership but point to different object)
struct Point { int x, y; };
shared_ptr<Point> point_ptr = make_shared<Point>();
shared_ptr<int> x_ptr(point_ptr, &point_ptr->x);
```

### 3. Weak Pointer
```cpp
// Used to break circular references
class Node {
public:
    shared_ptr<Node> next;
    weak_ptr<Node> parent;
    int data;
};

shared_ptr<Node> create_list() {
    auto node1 = make_shared<Node>();
    auto node2 = make_shared<Node>();
    
    node1->next = node2;
    node2->parent = node1;              // Weak reference prevents cycle
    
    return node1;
}

// Check if weak_ptr is valid
weak_ptr<int> weak_ref;
if(weak_ref.expired()) {
    cout << "Object has been deleted" << endl;
}
```

---

## Function Objects & Functors

### 1. Built-in Function Objects
```cpp
#include <functional>

vector<int> v = {3, 1, 4, 1, 5};

// Arithmetic functors
transform(v.begin(), v.end(), v.begin(), negate<int>());
sort(v.begin(), v.end(), greater<int>());     // Descending sort

// Logical functors
vector<bool> flags = {true, false, true};
bool all_true = all_of(flags.begin(), flags.end(), logical_not<bool>());

// Comparison functors
priority_queue<int, vector<int>, greater<int>> min_heap;
```

### 2. Custom Function Objects
```cpp
// Function object class
class Multiply {
private:
    int factor;
public:
    Multiply(int f) : factor(f) {}
    int operator()(int x) const { return x * factor; }
};

vector<int> v = {1, 2, 3, 4, 5};
transform(v.begin(), v.end(), v.begin(), Multiply(3));

// Predicate function object
class DivisibleBy {
private:
    int divisor;
public:
    DivisibleBy(int d) : divisor(d) {}
    bool operator()(int x) const { return x % divisor == 0; }
};

auto it = find_if(v.begin(), v.end(), DivisibleBy(3));
```

### 3. std::function and Lambdas
```cpp
#include <functional>

// std::function can hold any callable
function<int(int, int)> op;

op = [](int a, int b) { return a + b; };      // Lambda
op = plus<int>();                             // Function object
op = [](int a, int b) -> int { return a * b; }; // Another lambda

cout << op(3, 4) << endl;

// Higher-order functions
function<int(int)> make_multiplier(int factor) {
    return [factor](int x) { return x * factor; };
}

auto double_it = make_multiplier(2);
cout << double_it(5) << endl;                 // Output: 10

// Storing different callables
vector<function<int()>> generators;
generators.push_back([]() { return 42; });
generators.push_back([]() { return rand(); });

// std::bind for partial application
auto bound_func = bind(multiplies<int>(), placeholders::_1, 10);
cout << bound_func(5) << endl;                // Output: 50
```

---

## Type Traits & Utilities (C++11/14/17)

### 1. Type Checking
```cpp
#include <type_traits>

// Type properties
static_assert(is_integral_v<int>);
static_assert(is_floating_point_v<double>);
static_assert(is_pointer_v<int*>);
static_assert(is_array_v<int[10]>);

// Type relationships
static_assert(is_same_v<int, int32_t>);
static_assert(is_base_of_v<Base, Derived>);
static_assert(is_convertible_v<int, double>);

// SFINAE (Substitution Failure Is Not An Error)
template<typename T>
typename enable_if_t<is_integral_v<T>, T>
safe_divide(T a, T b) {
    return b != 0 ? a / b : 0;
}

// C++17 if constexpr
template<typename T>
auto process(T value) {
    if constexpr (is_integral_v<T>) {
        return value * 2;
    } else if constexpr (is_floating_point_v<T>) {
        return value * 1.5;
    } else {
        return value;
    }
}
```

### 2. Type Modifications
```cpp
// Remove/add qualifiers
using type1 = remove_const_t<const int>;        // int
using type2 = remove_reference_t<int&>;         // int
using type3 = remove_pointer_t<int*>;           // int
using type4 = add_const_t<int>;                 // const int

// Conditional types
using type5 = conditional_t<true, int, double>; // int
using type6 = conditional_t<false, int, double>; // double

// Common type
using common = common_type_t<int, double, float>; // double

// Decay (array to pointer, function to function pointer, remove cv-qualifiers)
using decayed = decay_t<const int&>;            // int
```

### 3. Perfect Forwarding
```cpp
// Universal references and perfect forwarding
template<typename T>
void wrapper(T&& arg) {
    target_function(forward<T>(arg));
}

// Variadic template with perfect forwarding
template<typename F, typename... Args>
auto call_function(F&& f, Args&&... args) -> decltype(f(forward<Args>(args)...)) {
    return f(forward<Args>(args)...);
}

// Make functions for perfect forwarding construction
template<typename T, typename... Args>
unique_ptr<T> make_unique_custom(Args&&... args) {
    return unique_ptr<T>(new T(forward<Args>(args)...));
}
```

---

## Iterator Categories

### 1. Iterator Types & Concepts
```cpp
#include <iterator>

// Iterator categories:
// 1. Input Iterator: read-once, forward only
// 2. Output Iterator: write-once, forward only  
// 3. Forward Iterator: multi-pass input iterator
// 4. Bidirectional Iterator: can go backward
// 5. Random Access Iterator: can jump to any position

// Iterator traits
template<typename Iterator>
void advance_iterator(Iterator& it, int n) {
    using category = typename iterator_traits<Iterator>::iterator_category;
    
    if constexpr (is_same_v<category, random_access_iterator_tag>) {
        it += n;  // O(1) for random access
    } else {
        for(int i = 0; i < n; ++i) {
            ++it;  // O(n) for other iterators
        }
    }
}

// Distance calculation
template<typename Iterator>
auto calculate_distance(Iterator first, Iterator last) {
    return distance(first, last);  // Optimized based on iterator category
}

// Iterator adapters
vector<int> v = {1, 2, 3, 4, 5};

// Reverse iterator
for(auto it = v.rbegin(); it != v.rend(); ++it) {
    cout << *it << " ";  // Prints: 5 4 3 2 1
}

// Insert iterators
vector<int> dest;
copy(v.begin(), v.end(), back_inserter(dest));
copy(v.begin(), v.end(), front_inserter(deque<int>{}));

set<int> s;
copy(v.begin(), v.end(), inserter(s, s.begin()));
```

### 2. Custom Iterators
```cpp
// Simple range iterator
class Range {
private:
    int current;
    int end_val;
    
public:
    Range(int start, int end) : current(start), end_val(end) {}
    
    class iterator {
    private:
        int value;
    public:
        using iterator_category = forward_iterator_tag;
        using value_type = int;
        using difference_type = int;
        using pointer = int*;
        using reference = int&;
        
        iterator(int val) : value(val) {}
        
        int operator*() const { return value; }
        iterator& operator++() { ++value; return *this; }
        iterator operator++(int) { iterator tmp = *this; ++value; return tmp; }
        
        bool operator==(const iterator& other) const { return value == other.value; }
        bool operator!=(const iterator& other) const { return value != other.value; }
    };
    
    iterator begin() { return iterator(current); }
    iterator end() { return iterator(end_val); }
};

// Usage
for(int i : Range(1, 10)) {
    cout << i << " ";  // Prints: 1 2 3 4 5 6 7 8 9
}
```

---

## Memory Management

### 1. Allocators
```cpp
#include <memory>

// Custom allocator (simplified example)
template<typename T>
class LoggingAllocator {
public:
    using value_type = T;
    
    T* allocate(size_t n) {
        cout << "Allocating " << n << " objects of size " << sizeof(T) << endl;
        return static_cast<T*>(malloc(n * sizeof(T)));
    }
    
    void deallocate(T* p, size_t n) {
        cout << "Deallocating " << n << " objects" << endl;
        free(p);
    }
    
    template<typename U>
    bool operator==(const LoggingAllocator<U>&) const { return true; }
};

// Using custom allocator
vector<int, LoggingAllocator<int>> v;
v.push_back(1);
v.push_back(2);

// Memory pool allocator
class MemoryPool {
private:
    char* pool;
    size_t size;
    size_t offset;
    
public:
    MemoryPool(size_t pool_size) : size(pool_size), offset(0) {
        pool = new char[size];
    }
    
    ~MemoryPool() { delete[] pool; }
    
    void* allocate(size_t bytes) {
        if(offset + bytes > size) return nullptr;
        void* result = pool + offset;
        offset += bytes;
        return result;
    }
    
    void reset() { offset = 0; }
};
```

### 2. RAII and Resource Management
```cpp
// RAII wrapper for FILE*
class FileHandle {
private:
    FILE* file;
    
public:
    FileHandle(const char* filename, const char* mode) 
        : file(fopen(filename, mode)) {
        if(!file) throw runtime_error("Failed to open file");
    }
    
    ~FileHandle() {
        if(file) fclose(file);
    }
    
    // Non-copyable but movable
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
    
    FileHandle(FileHandle&& other) noexcept : file(other.file) {
        other.file = nullptr;
    }
    
    FileHandle& operator=(FileHandle&& other) noexcept {
        if(this != &other) {
            if(file) fclose(file);
            file = other.file;
            other.file = nullptr;
        }
        return *this;
    }
    
    FILE* get() { return file; }
};

// Scope guard for cleanup
template<typename F>
class ScopeGuard {
private:
    F cleanup;
    bool active;
    
public:
    ScopeGuard(F&& f) : cleanup(forward<F>(f)), active(true) {}
    
    ~ScopeGuard() {
        if(active) cleanup();
    }
    
    void dismiss() { active = false; }
    
    ScopeGuard(const ScopeGuard&) = delete;
    ScopeGuard& operator=(const ScopeGuard&) = delete;
};

template<typename F>
auto make_scope_guard(F&& f) {
    return ScopeGuard<F>(forward<F>(f));
}

// Usage
void risky_function() {
    int* ptr = new int[100];
    auto guard = make_scope_guard([ptr]() { delete[] ptr; });
    
    // Do risky operations...
    // ptr will be automatically cleaned up
}
```

---

## Chrono & Time (C++11)

### 1. Time Points and Durations
```cpp
#include <chrono>

using namespace chrono;

// Duration types
auto ms = milliseconds(500);
auto sec = seconds(2);
auto min = minutes(1);

// Duration arithmetic
auto total = sec + ms;                        // 2500ms
auto half_sec = sec / 2;                      // 1000ms

// Duration casting
auto ms_from_sec = duration_cast<milliseconds>(sec); // 2000ms

// Time points
auto now = steady_clock::now();
auto system_now = system_clock::now();

// Measure execution time
auto start = high_resolution_clock::now();
// ... code to measure ...
auto end = high_resolution_clock::now();

auto duration = duration_cast<microseconds>(end - start);
cout << "Execution time: " << duration.count() << " microseconds" << endl;

// Sleep
this_thread::sleep_for(milliseconds(100));
this_thread::sleep_until(now + seconds(1));
```

### 2. Time Utilities
```cpp
// Convert to/from time_t
auto sys_time = system_clock::now();
time_t tt = system_clock::to_time_t(sys_time);
auto back_to_sys = system_clock::from_time_t(tt);

// High precision timing
class Timer {
private:
    high_resolution_clock::time_point start_time;
    
public:
    void start() {
        start_time = high_resolution_clock::now();
    }
    
    double elapsed_seconds() {
        auto end_time = high_resolution_clock::now();
        auto duration = duration_cast<nanoseconds>(end_time - start_time);
        return duration.count() * 1e-9;
    }
};

// Benchmark function
template<typename F>
double benchmark(F&& func, int iterations = 1) {
    auto start = high_resolution_clock::now();
    
    for(int i = 0; i < iterations; ++i) {
        func();
    }
    
    auto end = high_resolution_clock::now();
    auto duration = duration_cast<nanoseconds>(end - start);
    return duration.count() / (double)iterations;
}
```

---

## Random Number Generation (C++11)

### 1. Random Engines and Distributions
```cpp
#include <random>

// Random engine
random_device rd;                             // Hardware random number generator
mt19937 gen(rd());                           // Mersenne Twister with random seed

// Or use a fixed seed for reproducible results
mt19937 gen_fixed(12345);

// Distributions
uniform_int_distribution<int> int_dist(1, 100);
uniform_real_distribution<double> real_dist(0.0, 1.0);
normal_distribution<double> normal_dist(0.0, 1.0);
exponential_distribution<double> exp_dist(1.0);
binomial_distribution<int> bin_dist(10, 0.5);

// Generate random numbers
for(int i = 0; i < 10; ++i) {
    cout << int_dist(gen) << " ";             // Random int between 1-100
}

// Random sampling
vector<int> population = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
shuffle(population.begin(), population.end(), gen);

// Random sample without replacement
vector<int> sample;
sample_n(population.begin(), 3, back_inserter(sample), gen);

// Random choice
template<typename Container>
auto random_choice(const Container& container) {
    uniform_int_distribution<size_t> dist(0, container.size() - 1);
    return container[dist(gen)];
}
```

### 2. Custom Random Utilities
```cpp
// Random number generator class
class RandomGenerator {
private:
    mutable mt19937 gen;
    
public:
    RandomGenerator() : gen(random_device{}()) {}
    RandomGenerator(unsigned seed) : gen(seed) {}
    
    int randint(int min_val, int max_val) const {
        uniform_int_distribution<int> dist(min_val, max_val);
        return dist(gen);
    }
    
    double uniform(double min_val = 0.0, double max_val = 1.0) const {
        uniform_real_distribution<double> dist(min_val, max_val);
        return dist(gen);
    }
    
    bool coin_flip(double probability = 0.5) const {
        bernoulli_distribution dist(probability);
        return dist(gen);
    }
    
    template<typename Container>
    auto choice(const Container& container) const {
        uniform_int_distribution<size_t> dist(0, container.size() - 1);
        return container[dist(gen)];
    }
    
    template<typename Iterator>
    void shuffle(Iterator first, Iterator last) const {
        std::shuffle(first, last, gen);
    }
};

// Usage
RandomGenerator rng;
cout << rng.randint(1, 10) << endl;
cout << rng.uniform() << endl;
vector<int> vec = {1, 2, 3, 4, 5};
rng.shuffle(vec.begin(), vec.end());
```

---

## Advanced C++ Features for Interviews

### 1. Template Metaprogramming
```cpp
// Compile-time factorial
template<int N>
struct Factorial {
    static constexpr int value = N * Factorial<N-1>::value;
};

template<>
struct Factorial<0> {
    static constexpr int value = 1;
};

constexpr int fact5 = Factorial<5>::value;    // Computed at compile time

// C++11 constexpr function
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}

// C++14 allows more complex constexpr
constexpr int fibonacci(int n) {
    if(n <= 1) return n;
    int a = 0, b = 1;
    for(int i = 2; i <= n; ++i) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}

// Template parameter pack
template<typename... Args>
void print(Args... args) {
    ((cout << args << " "), ...);             // C++17 fold expression
    cout << endl;
}

// Variadic template recursion (C++11 way)
template<typename T>
void print_cpp11(T&& t) {
    cout << t << endl;
}

template<typename T, typename... Args>
void print_cpp11(T&& t, Args&&... args) {
    cout << t << " ";
    print_cpp11(args...);
}
```

### 2. Move Semantics and Rvalue References
```cpp
// Move constructor and assignment
class MyClass {
private:
    int* data;
    size_t size;
    
public:
    // Constructor
    MyClass(size_t s) : size(s), data(new int[s]) {}
    
    // Copy constructor
    MyClass(const MyClass& other) : size(other.size), data(new int[size]) {
        copy(other.data, other.data + size, data);
    }
    
    // Move constructor
    MyClass(MyClass&& other) noexcept : size(other.size), data(other.data) {
        other.data = nullptr;
        other.size = 0;
    }
    
    // Copy assignment
    MyClass& operator=(const MyClass& other) {
        if(this != &other) {
            delete[] data;
            size = other.size;
            data = new int[size];
            copy(other.data, other.data + size, data);
        }
        return *this;
    }
    
    // Move assignment
    MyClass& operator=(MyClass&& other) noexcept {
        if(this != &other) {
            delete[] data;
            size = other.size;
            data = other.data;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }
    
    ~MyClass() { delete[] data; }
};

// Perfect forwarding factory
template<typename T, typename... Args>
unique_ptr<T> make_unique_perfect(Args&&... args) {
    return make_unique<T>(forward<Args>(args)...);
}

// Move-only type
class MoveOnly {
public:
    MoveOnly() = default;
    MoveOnly(const MoveOnly&) = delete;
    MoveOnly& operator=(const MoveOnly&) = delete;
    MoveOnly(MoveOnly&&) = default;
    MoveOnly& operator=(MoveOnly&&) = default;
};
```

### 3. CRTP (Curiously Recurring Template Pattern)
```cpp
// Base class for interface
template<typename Derived>
class Drawable {
public:
    void draw() const {
        static_cast<const Derived*>(this)->draw_impl();
    }
    
    void rotate(double angle) {
        static_cast<Derived*>(this)->rotate_impl(angle);
    }
};

// Derived classes
class Circle : public Drawable<Circle> {
public:
    void draw_impl() const {
        cout << "Drawing circle" << endl;
    }
    
    void rotate_impl(double angle) {
        cout << "Rotating circle by " << angle << " degrees" << endl;
    }
};

class Rectangle : public Drawable<Rectangle> {
public:
    void draw_impl() const {
        cout << "Drawing rectangle" << endl;
    }
    
    void rotate_impl(double angle) {
        cout << "Rotating rectangle by " << angle << " degrees" << endl;
    }
};

// Usage - static polymorphism, no virtual function overhead
template<typename Shape>
void render(const Drawable<Shape>& shape) {
    shape.draw();
    shape.rotate(45.0);
}
```

### 4. Expression Templates (Advanced)
```cpp
// Simplified vector expression template
template<typename E>
class VecExpression {
public:
    double operator[](size_t i) const {
        return static_cast<const E&>(*this)[i];
    }
    
    size_t size() const {
        return static_cast<const E&>(*this).size();
    }
};

class Vec : public VecExpression<Vec> {
private:
    vector<double> data;
    
public:
    Vec(size_t n) : data(n) {}
    Vec(initializer_list<double> init) : data(init) {}
    
    double& operator[](size_t i) { return data[i]; }
    double operator[](size_t i) const { return data[i]; }
    size_t size() const { return data.size(); }
    
    template<typename E>
    Vec& operator=(const VecExpression<E>& expr) {
        for(size_t i = 0; i < size(); ++i) {
            data[i] = expr[i];
        }
        return *this;
    }
};

// Addition expression
template<typename L, typename R>
class VecAdd : public VecExpression<VecAdd<L, R>> {
private:
    const L& left;
    const R& right;
    
public:
    VecAdd(const L& l, const R& r) : left(l), right(r) {}
    
    double operator[](size_t i) const {
        return left[i] + right[i];
    }
    
    size_t size() const { return left.size(); }
};

// Operator overload
template<typename L, typename R>
VecAdd<L, R> operator+(const VecExpression<L>& l, const VecExpression<R>& r) {
    return VecAdd<L, R>(static_cast<const L&>(l), static_cast<const R&>(r));
}

// Usage - no temporary objects created
Vec a = {1, 2, 3};
Vec b = {4, 5, 6};
Vec c = {7, 8, 9};
Vec result(3);
result = a + b + c;  // Efficient, no temporaries
```

This comprehensive guide covers advanced STL utilities and modern C++ features that are essential for senior-level programming interviews. These concepts demonstrate deep understanding of C++ and are often tested in SDE2+ roles.
