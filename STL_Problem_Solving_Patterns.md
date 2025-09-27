# STL Problem-Solving Patterns & Interview Questions

## Table of Contents
1. [Common Algorithmic Patterns](#common-algorithmic-patterns)
2. [Two Pointer Technique](#two-pointer-technique)
3. [Sliding Window Problems](#sliding-window-problems)
4. [Heap-based Problems](#heap-based-problems)
5. [Map/Set Usage Patterns](#mapset-usage-patterns)
6. [Stack/Queue Problems](#stackqueue-problems)
7. [String Processing Patterns](#string-processing-patterns)
8. [Interview Questions by Difficulty](#interview-questions-by-difficulty)
9. [Time/Space Complexity Analysis](#timespace-complexity-analysis)
10. [Best Practices & Tips](#best-practices--tips)

---

## Common Algorithmic Patterns

### 1. Frequency Counting Pattern
```cpp
// Pattern: Count frequency and process based on counts
template<typename T>
map<T, int> frequency_map(const vector<T>& arr) {
    map<T, int> freq;
    for(const auto& item : arr) {
        freq[item]++;
    }
    return freq;
}

// Example: Find most frequent element
int most_frequent_element(vector<int>& nums) {
    unordered_map<int, int> freq;
    for(int num : nums) {
        freq[num]++;
    }
    
    return max_element(freq.begin(), freq.end(),
        [](const auto& a, const auto& b) {
            return a.second < b.second;
        })->first;
}

// Example: Group anagrams
vector<vector<string>> group_anagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    
    for(string& str : strs) {
        string key = str;
        sort(key.begin(), key.end());
        groups[key].push_back(str);
    }
    
    vector<vector<string>> result;
    for(auto& [key, group] : groups) {
        result.push_back(move(group));
    }
    
    return result;
}
```

### 2. Prefix Sum Pattern
```cpp
// Pattern: Precompute cumulative values for range queries
class PrefixSum {
private:
    vector<long long> prefix;
    
public:
    PrefixSum(const vector<int>& nums) {
        prefix.resize(nums.size() + 1, 0);
        for(int i = 0; i < nums.size(); i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }
    
    long long range_sum(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
};

// Example: Subarray sum equals K
int subarray_sum_k(vector<int>& nums, int k) {
    unordered_map<int, int> prefix_count;
    prefix_count[0] = 1;  // Empty prefix
    
    int count = 0, sum = 0;
    for(int num : nums) {
        sum += num;
        count += prefix_count[sum - k];
        prefix_count[sum]++;
    }
    
    return count;
}

// Example: Maximum sum of subarray of size k
int max_subarray_sum_k(vector<int>& nums, int k) {
    int window_sum = accumulate(nums.begin(), nums.begin() + k, 0);
    int max_sum = window_sum;
    
    for(int i = k; i < nums.size(); i++) {
        window_sum = window_sum - nums[i - k] + nums[i];
        max_sum = max(max_sum, window_sum);
    }
    
    return max_sum;
}
```

### 3. Monotonic Stack Pattern
```cpp
// Pattern: Maintain elements in monotonic order for next/previous greater/smaller
vector<int> next_greater_element(vector<int>& nums) {
    vector<int> result(nums.size(), -1);
    stack<int> st;  // Store indices
    
    for(int i = 0; i < nums.size(); i++) {
        while(!st.empty() && nums[st.top()] < nums[i]) {
            result[st.top()] = nums[i];
            st.pop();
        }
        st.push(i);
    }
    
    return result;
}

// Example: Largest rectangle in histogram
int largest_rectangle_histogram(vector<int>& heights) {
    stack<int> st;
    int max_area = 0;
    
    for(int i = 0; i <= heights.size(); i++) {
        int h = (i == heights.size()) ? 0 : heights[i];
        
        while(!st.empty() && heights[st.top()] > h) {
            int height = heights[st.top()];
            st.pop();
            int width = st.empty() ? i : i - st.top() - 1;
            max_area = max(max_area, height * width);
        }
        st.push(i);
    }
    
    return max_area;
}

// Example: Daily temperatures
vector<int> daily_temperatures(vector<int>& temperatures) {
    vector<int> result(temperatures.size(), 0);
    stack<int> st;
    
    for(int i = 0; i < temperatures.size(); i++) {
        while(!st.empty() && temperatures[st.top()] < temperatures[i]) {
            int idx = st.top();
            st.pop();
            result[idx] = i - idx;
        }
        st.push(i);
    }
    
    return result;
}
```

---

## Two Pointer Technique

### 1. Same Direction (Fast-Slow Pointers)
```cpp
// Pattern: Two pointers moving in same direction at different speeds
int remove_duplicates(vector<int>& nums) {
    if(nums.empty()) return 0;
    
    int slow = 0;
    for(int fast = 1; fast < nums.size(); fast++) {
        if(nums[fast] != nums[slow]) {
            nums[++slow] = nums[fast];
        }
    }
    
    return slow + 1;
}

// Example: Move zeros to end
void move_zeros(vector<int>& nums) {
    int write_pos = 0;
    
    // Move non-zeros to front
    for(int read_pos = 0; read_pos < nums.size(); read_pos++) {
        if(nums[read_pos] != 0) {
            nums[write_pos++] = nums[read_pos];
        }
    }
    
    // Fill rest with zeros
    fill(nums.begin() + write_pos, nums.end(), 0);
}

// Example: Find cycle in linked list (Floyd's algorithm)
bool has_cycle(ListNode* head) {
    if(!head || !head->next) return false;
    
    ListNode* slow = head;
    ListNode* fast = head;
    
    do {
        slow = slow->next;
        fast = fast->next ? fast->next->next : nullptr;
    } while(slow && fast && slow != fast);
    
    return slow == fast;
}
```

### 2. Opposite Direction (Left-Right Pointers)
```cpp
// Pattern: Two pointers moving towards each other
vector<int> two_sum_sorted(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    
    while(left < right) {
        int sum = nums[left] + nums[right];
        if(sum == target) {
            return {left, right};
        } else if(sum < target) {
            left++;
        } else {
            right--;
        }
    }
    
    return {};
}

// Example: Container with most water
int max_area(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int max_water = 0;
    
    while(left < right) {
        int water = min(height[left], height[right]) * (right - left);
        max_water = max(max_water, water);
        
        if(height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return max_water;
}

// Example: 3Sum problem
vector<vector<int>> three_sum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for(int i = 0; i < nums.size() - 2; i++) {
        if(i > 0 && nums[i] == nums[i-1]) continue;  // Skip duplicates
        
        int left = i + 1, right = nums.size() - 1;
        int target = -nums[i];
        
        while(left < right) {
            int sum = nums[left] + nums[right];
            if(sum == target) {
                result.push_back({nums[i], nums[left], nums[right]});
                
                // Skip duplicates
                while(left < right && nums[left] == nums[left + 1]) left++;
                while(left < right && nums[right] == nums[right - 1]) right--;
                
                left++;
                right--;
            } else if(sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
    
    return result;
}
```

---

## Sliding Window Problems

### 1. Fixed Size Window
```cpp
// Pattern: Window of fixed size sliding through array
vector<double> sliding_window_average(vector<int>& nums, int k) {
    vector<double> result;
    double window_sum = accumulate(nums.begin(), nums.begin() + k, 0);
    result.push_back(window_sum / k);
    
    for(int i = k; i < nums.size(); i++) {
        window_sum = window_sum - nums[i - k] + nums[i];
        result.push_back(window_sum / k);
    }
    
    return result;
}

// Example: Maximum sum of k consecutive elements
int max_sum_k_consecutive(vector<int>& nums, int k) {
    int window_sum = accumulate(nums.begin(), nums.begin() + k, 0);
    int max_sum = window_sum;
    
    for(int i = k; i < nums.size(); i++) {
        window_sum += nums[i] - nums[i - k];
        max_sum = max(max_sum, window_sum);
    }
    
    return max_sum;
}
```

### 2. Variable Size Window
```cpp
// Pattern: Expand/contract window based on condition
int longest_substring_without_repeating(string s) {
    unordered_set<char> window;
    int left = 0, max_length = 0;
    
    for(int right = 0; right < s.length(); right++) {
        while(window.count(s[right])) {
            window.erase(s[left]);
            left++;
        }
        
        window.insert(s[right]);
        max_length = max(max_length, right - left + 1);
    }
    
    return max_length;
}

// Example: Minimum window substring
string min_window_substring(string s, string t) {
    unordered_map<char, int> target_count;
    for(char c : t) target_count[c]++;
    
    int left = 0, min_len = INT_MAX, min_start = 0;
    int required = target_count.size();
    int formed = 0;
    unordered_map<char, int> window_count;
    
    for(int right = 0; right < s.length(); right++) {
        char c = s[right];
        window_count[c]++;
        
        if(target_count.count(c) && window_count[c] == target_count[c]) {
            formed++;
        }
        
        while(left <= right && formed == required) {
            if(right - left + 1 < min_len) {
                min_len = right - left + 1;
                min_start = left;
            }
            
            char left_char = s[left];
            window_count[left_char]--;
            if(target_count.count(left_char) && 
               window_count[left_char] < target_count[left_char]) {
                formed--;
            }
            left++;
        }
    }
    
    return min_len == INT_MAX ? "" : s.substr(min_start, min_len);
}

// Example: Longest subarray with at most k distinct characters
int longest_substring_k_distinct(string s, int k) {
    if(k == 0) return 0;
    
    unordered_map<char, int> char_count;
    int left = 0, max_length = 0;
    
    for(int right = 0; right < s.length(); right++) {
        char_count[s[right]]++;
        
        while(char_count.size() > k) {
            char_count[s[left]]--;
            if(char_count[s[left]] == 0) {
                char_count.erase(s[left]);
            }
            left++;
        }
        
        max_length = max(max_length, right - left + 1);
    }
    
    return max_length;
}
```

---

## Heap-based Problems

### 1. Top K Problems
```cpp
// Pattern: Use heap to maintain top/bottom k elements
vector<int> top_k_frequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for(int num : nums) freq[num]++;
    
    // Min heap based on frequency
    auto cmp = [](const pair<int,int>& a, const pair<int,int>& b) {
        return a.second > b.second;
    };
    priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
    
    for(auto& [num, count] : freq) {
        pq.push({num, count});
        if(pq.size() > k) pq.pop();
    }
    
    vector<int> result;
    while(!pq.empty()) {
        result.push_back(pq.top().first);
        pq.pop();
    }
    
    return result;
}

// Example: Kth largest element in array
int find_kth_largest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> min_heap;  // Min heap
    
    for(int num : nums) {
        min_heap.push(num);
        if(min_heap.size() > k) {
            min_heap.pop();
        }
    }
    
    return min_heap.top();
}

// Alternative using nth_element (more efficient)
int find_kth_largest_quickselect(vector<int>& nums, int k) {
    nth_element(nums.begin(), nums.begin() + k - 1, nums.end(), greater<int>());
    return nums[k - 1];
}
```

### 2. Meeting Rooms / Interval Problems
```cpp
// Example: Meeting rooms II (minimum meeting rooms needed)
int min_meeting_rooms(vector<vector<int>>& intervals) {
    if(intervals.empty()) return 0;
    
    sort(intervals.begin(), intervals.end());  // Sort by start time
    
    priority_queue<int, vector<int>, greater<int>> end_times;  // Min heap
    
    for(auto& interval : intervals) {
        if(!end_times.empty() && end_times.top() <= interval[0]) {
            end_times.pop();  // Reuse room
        }
        end_times.push(interval[1]);
    }
    
    return end_times.size();
}

// Example: Merge intervals
vector<vector<int>> merge_intervals(vector<vector<int>>& intervals) {
    if(intervals.empty()) return {};
    
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> merged;
    
    for(auto& interval : intervals) {
        if(merged.empty() || merged.back()[1] < interval[0]) {
            merged.push_back(interval);
        } else {
            merged.back()[1] = max(merged.back()[1], interval[1]);
        }
    }
    
    return merged;
}
```

### 3. Median Finding
```cpp
// Pattern: Two heaps to maintain median
class MedianFinder {
private:
    priority_queue<int> max_heap;  // Left half (smaller elements)
    priority_queue<int, vector<int>, greater<int>> min_heap;  // Right half
    
public:
    void addNum(int num) {
        if(max_heap.empty() || num <= max_heap.top()) {
            max_heap.push(num);
        } else {
            min_heap.push(num);
        }
        
        // Balance heaps
        if(max_heap.size() > min_heap.size() + 1) {
            min_heap.push(max_heap.top());
            max_heap.pop();
        } else if(min_heap.size() > max_heap.size() + 1) {
            max_heap.push(min_heap.top());
            min_heap.pop();
        }
    }
    
    double findMedian() {
        if(max_heap.size() == min_heap.size()) {
            return (max_heap.top() + min_heap.top()) / 2.0;
        }
        return max_heap.size() > min_heap.size() ? max_heap.top() : min_heap.top();
    }
};
```

---

## Map/Set Usage Patterns

### 1. Complement/Difference Pattern
```cpp
// Pattern: Look for complement or difference using map/set
vector<int> two_sum(vector<int>& nums, int target) {
    unordered_map<int, int> complement_map;
    
    for(int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if(complement_map.count(complement)) {
            return {complement_map[complement], i};
        }
        complement_map[nums[i]] = i;
    }
    
    return {};
}

// Example: Check if array can be divided into pairs with difference k
bool can_arrange_pairs(vector<int>& arr, int k) {
    if(arr.size() % 2 != 0) return false;
    
    unordered_map<int, int> freq;
    for(int num : arr) freq[num]++;
    
    for(auto& [num, count] : freq) {
        if(count == 0) continue;
        
        int target = num + k;
        if(k == 0) {
            if(count % 2 != 0) return false;
        } else {
            if(freq[target] != count) return false;
            freq[target] = 0;
        }
    }
    
    return true;
}
```

### 2. Range/Interval Mapping
```cpp
// Example: Range sum query - mutable
class NumArray {
private:
    vector<int> tree;
    int n;
    
    void update_tree(int i, int delta) {
        for(i++; i <= n; i += i & -i) {  // Fenwick tree
            tree[i] += delta;
        }
    }
    
    int query_tree(int i) {
        int sum = 0;
        for(i++; i > 0; i -= i & -i) {
            sum += tree[i];
        }
        return sum;
    }
    
public:
    NumArray(vector<int>& nums) : n(nums.size()), tree(n + 1, 0) {
        for(int i = 0; i < n; i++) {
            update_tree(i, nums[i]);
        }
    }
    
    void update(int index, int val) {
        int delta = val - (sumRange(index, index));
        update_tree(index, delta);
    }
    
    int sumRange(int left, int right) {
        return query_tree(right) - (left > 0 ? query_tree(left - 1) : 0);
    }
};

// Example: LRU Cache
class LRUCache {
private:
    struct Node {
        int key, value;
        Node* prev;
        Node* next;
        Node(int k = 0, int v = 0) : key(k), value(v), prev(nullptr), next(nullptr) {}
    };
    
    unordered_map<int, Node*> cache;
    Node* head;
    Node* tail;
    int capacity;
    
    void add_to_head(Node* node) {
        node->prev = head;
        node->next = head->next;
        head->next->prev = node;
        head->next = node;
    }
    
    void remove_node(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    
    void move_to_head(Node* node) {
        remove_node(node);
        add_to_head(node);
    }
    
    Node* pop_tail() {
        Node* last = tail->prev;
        remove_node(last);
        return last;
    }
    
public:
    LRUCache(int cap) : capacity(cap) {
        head = new Node();
        tail = new Node();
        head->next = tail;
        tail->prev = head;
    }
    
    int get(int key) {
        if(cache.count(key)) {
            Node* node = cache[key];
            move_to_head(node);
            return node->value;
        }
        return -1;
    }
    
    void put(int key, int value) {
        if(cache.count(key)) {
            Node* node = cache[key];
            node->value = value;
            move_to_head(node);
        } else {
            Node* new_node = new Node(key, value);
            
            if(cache.size() >= capacity) {
                Node* tail_node = pop_tail();
                cache.erase(tail_node->key);
                delete tail_node;
            }
            
            cache[key] = new_node;
            add_to_head(new_node);
        }
    }
};
```

---

## Stack/Queue Problems

### 1. Expression Evaluation
```cpp
// Example: Valid parentheses
bool is_valid_parentheses(string s) {
    stack<char> st;
    unordered_map<char, char> pairs = {{')', '('}, {']', '['}, {'}', '{'}};
    
    for(char c : s) {
        if(pairs.count(c)) {  // Closing bracket
            if(st.empty() || st.top() != pairs[c]) {
                return false;
            }
            st.pop();
        } else {  // Opening bracket
            st.push(c);
        }
    }
    
    return st.empty();
}

// Example: Evaluate reverse polish notation
int eval_rpn(vector<string>& tokens) {
    stack<int> st;
    
    for(string& token : tokens) {
        if(token == "+" || token == "-" || token == "*" || token == "/") {
            int b = st.top(); st.pop();
            int a = st.top(); st.pop();
            
            if(token == "+") st.push(a + b);
            else if(token == "-") st.push(a - b);
            else if(token == "*") st.push(a * b);
            else st.push(a / b);
        } else {
            st.push(stoi(token));
        }
    }
    
    return st.top();
}
```

### 2. BFS/Level Order Problems
```cpp
// Example: Binary tree level order traversal
vector<vector<int>> level_order(TreeNode* root) {
    if(!root) return {};
    
    vector<vector<int>> result;
    queue<TreeNode*> q;
    q.push(root);
    
    while(!q.empty()) {
        int level_size = q.size();
        vector<int> level;
        
        for(int i = 0; i < level_size; i++) {
            TreeNode* node = q.front();
            q.pop();
            level.push_back(node->val);
            
            if(node->left) q.push(node->left);
            if(node->right) q.push(node->right);
        }
        
        result.push_back(level);
    }
    
    return result;
}

// Example: Rotting oranges (multi-source BFS)
int oranges_rotting(vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    queue<pair<int, int>> rotten;
    int fresh_count = 0;
    
    // Find all initially rotten oranges and count fresh ones
    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            if(grid[i][j] == 2) {
                rotten.push({i, j});
            } else if(grid[i][j] == 1) {
                fresh_count++;
            }
        }
    }
    
    if(fresh_count == 0) return 0;
    
    int minutes = 0;
    vector<pair<int, int>> directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
    
    while(!rotten.empty()) {
        int size = rotten.size();
        bool rotted_this_minute = false;
        
        for(int i = 0; i < size; i++) {
            auto [row, col] = rotten.front();
            rotten.pop();
            
            for(auto [dr, dc] : directions) {
                int new_row = row + dr, new_col = col + dc;
                
                if(new_row >= 0 && new_row < rows && new_col >= 0 && new_col < cols &&
                   grid[new_row][new_col] == 1) {
                    grid[new_row][new_col] = 2;
                    rotten.push({new_row, new_col});
                    fresh_count--;
                    rotted_this_minute = true;
                }
            }
        }
        
        if(rotted_this_minute) minutes++;
    }
    
    return fresh_count == 0 ? minutes : -1;
}
```

---

## String Processing Patterns

### 1. Pattern Matching
```cpp
// Example: Implement strStr (KMP algorithm)
vector<int> compute_lps(const string& pattern) {
    vector<int> lps(pattern.length(), 0);
    int len = 0, i = 1;
    
    while(i < pattern.length()) {
        if(pattern[i] == pattern[len]) {
            lps[i++] = ++len;
        } else {
            if(len != 0) {
                len = lps[len - 1];
            } else {
                lps[i++] = 0;
            }
        }
    }
    
    return lps;
}

int str_str(string haystack, string needle) {
    if(needle.empty()) return 0;
    
    vector<int> lps = compute_lps(needle);
    int i = 0, j = 0;  // i for haystack, j for needle
    
    while(i < haystack.length()) {
        if(haystack[i] == needle[j]) {
            i++;
            j++;
        }
        
        if(j == needle.length()) {
            return i - j;
        } else if(i < haystack.length() && haystack[i] != needle[j]) {
            if(j != 0) {
                j = lps[j - 1];
            } else {
                i++;
            }
        }
    }
    
    return -1;
}

// Example: Word pattern matching
bool word_pattern(string pattern, string s) {
    stringstream ss(s);
    vector<string> words;
    string word;
    
    while(ss >> word) {
        words.push_back(word);
    }
    
    if(pattern.length() != words.size()) return false;
    
    unordered_map<char, string> char_to_word;
    unordered_map<string, char> word_to_char;
    
    for(int i = 0; i < pattern.length(); i++) {
        char c = pattern[i];
        string& w = words[i];
        
        if(char_to_word.count(c) && char_to_word[c] != w) return false;
        if(word_to_char.count(w) && word_to_char[w] != c) return false;
        
        char_to_word[c] = w;
        word_to_char[w] = c;
    }
    
    return true;
}
```

### 2. String Transformation
```cpp
// Example: Minimum window covering all characters
string min_window(string s, string t) {
    if(s.length() < t.length()) return "";
    
    unordered_map<char, int> target_freq;
    for(char c : t) target_freq[c]++;
    
    int left = 0, min_len = INT_MAX, min_start = 0;
    int required = target_freq.size(), formed = 0;
    unordered_map<char, int> window_freq;
    
    for(int right = 0; right < s.length(); right++) {
        char c = s[right];
        window_freq[c]++;
        
        if(target_freq.count(c) && window_freq[c] == target_freq[c]) {
            formed++;
        }
        
        while(left <= right && formed == required) {
            if(right - left + 1 < min_len) {
                min_len = right - left + 1;
                min_start = left;
            }
            
            char left_char = s[left];
            window_freq[left_char]--;
            if(target_freq.count(left_char) && 
               window_freq[left_char] < target_freq[left_char]) {
                formed--;
            }
            left++;
        }
    }
    
    return min_len == INT_MAX ? "" : s.substr(min_start, min_len);
}

// Example: Edit distance (dynamic programming)
int edit_distance(string word1, string word2) {
    int m = word1.length(), n = word2.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    
    // Initialize base cases
    for(int i = 0; i <= m; i++) dp[i][0] = i;
    for(int j = 0; j <= n; j++) dp[0][j] = j;
    
    for(int i = 1; i <= m; i++) {
        for(int j = 1; j <= n; j++) {
            if(word1[i-1] == word2[j-1]) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + min({dp[i-1][j],    // Delete
                                   dp[i][j-1],     // Insert
                                   dp[i-1][j-1]}); // Replace
            }
        }
    }
    
    return dp[m][n];
}
```

---

## Interview Questions by Difficulty

### Easy Level Questions
```cpp
// 1. Two Sum
vector<int> two_sum(vector<int>& nums, int target) {
    unordered_map<int, int> num_map;
    for(int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if(num_map.count(complement)) {
            return {num_map[complement], i};
        }
        num_map[nums[i]] = i;
    }
    return {};
}

// 2. Valid Anagram
bool is_anagram(string s, string t) {
    if(s.length() != t.length()) return false;
    
    unordered_map<char, int> freq;
    for(char c : s) freq[c]++;
    for(char c : t) {
        if(--freq[c] < 0) return false;
    }
    return true;
}

// 3. Contains Duplicate
bool contains_duplicate(vector<int>& nums) {
    unordered_set<int> seen;
    for(int num : nums) {
        if(seen.count(num)) return true;
        seen.insert(num);
    }
    return false;
}

// 4. Maximum Subarray (Kadane's Algorithm)
int max_subarray(vector<int>& nums) {
    int max_sum = nums[0], current_sum = nums[0];
    
    for(int i = 1; i < nums.size(); i++) {
        current_sum = max(nums[i], current_sum + nums[i]);
        max_sum = max(max_sum, current_sum);
    }
    
    return max_sum;
}

// 5. Merge Two Sorted Lists
ListNode* merge_two_lists(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);
    ListNode* current = &dummy;
    
    while(l1 && l2) {
        if(l1->val <= l2->val) {
            current->next = l1;
            l1 = l1->next;
        } else {
            current->next = l2;
            l2 = l2->next;
        }
        current = current->next;
    }
    
    current->next = l1 ? l1 : l2;
    return dummy.next;
}
```

### Medium Level Questions
```cpp
// 1. 3Sum
vector<vector<int>> three_sum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for(int i = 0; i < nums.size() - 2; i++) {
        if(i > 0 && nums[i] == nums[i-1]) continue;
        
        int left = i + 1, right = nums.size() - 1;
        while(left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if(sum == 0) {
                result.push_back({nums[i], nums[left], nums[right]});
                while(left < right && nums[left] == nums[left+1]) left++;
                while(left < right && nums[right] == nums[right-1]) right--;
                left++;
                right--;
            } else if(sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    
    return result;
}

// 2. Longest Substring Without Repeating Characters
int length_of_longest_substring(string s) {
    unordered_set<char> char_set;
    int left = 0, max_length = 0;
    
    for(int right = 0; right < s.length(); right++) {
        while(char_set.count(s[right])) {
            char_set.erase(s[left]);
            left++;
        }
        char_set.insert(s[right]);
        max_length = max(max_length, right - left + 1);
    }
    
    return max_length;
}

// 3. Container With Most Water
int max_area(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int max_water = 0;
    
    while(left < right) {
        int water = min(height[left], height[right]) * (right - left);
        max_water = max(max_water, water);
        
        if(height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return max_water;
}

// 4. Group Anagrams
vector<vector<string>> group_anagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    
    for(string& str : strs) {
        string key = str;
        sort(key.begin(), key.end());
        groups[key].push_back(str);
    }
    
    vector<vector<string>> result;
    for(auto& [key, group] : groups) {
        result.push_back(move(group));
    }
    
    return result;
}

// 5. Top K Frequent Elements
vector<int> top_k_frequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for(int num : nums) freq[num]++;
    
    auto cmp = [](const pair<int,int>& a, const pair<int,int>& b) {
        return a.second > b.second;
    };
    priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
    
    for(auto& [num, count] : freq) {
        pq.push({num, count});
        if(pq.size() > k) pq.pop();
    }
    
    vector<int> result;
    while(!pq.empty()) {
        result.push_back(pq.top().first);
        pq.pop();
    }
    
    return result;
}
```

### Hard Level Questions
```cpp
// 1. Median of Two Sorted Arrays
double find_median_sorted_arrays(vector<int>& nums1, vector<int>& nums2) {
    if(nums1.size() > nums2.size()) {
        return find_median_sorted_arrays(nums2, nums1);
    }
    
    int m = nums1.size(), n = nums2.size();
    int left = 0, right = m;
    
    while(left <= right) {
        int partition1 = (left + right) / 2;
        int partition2 = (m + n + 1) / 2 - partition1;
        
        int max_left1 = (partition1 == 0) ? INT_MIN : nums1[partition1 - 1];
        int min_right1 = (partition1 == m) ? INT_MAX : nums1[partition1];
        
        int max_left2 = (partition2 == 0) ? INT_MIN : nums2[partition2 - 1];
        int min_right2 = (partition2 == n) ? INT_MAX : nums2[partition2];
        
        if(max_left1 <= min_right2 && max_left2 <= min_right1) {
            if((m + n) % 2 == 0) {
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2.0;
            } else {
                return max(max_left1, max_left2);
            }
        } else if(max_left1 > min_right2) {
            right = partition1 - 1;
        } else {
            left = partition1 + 1;
        }
    }
    
    return 0.0;
}

// 2. Sliding Window Maximum
vector<int> max_sliding_window(vector<int>& nums, int k) {
    deque<int> dq;  // Store indices
    vector<int> result;
    
    for(int i = 0; i < nums.size(); i++) {
        // Remove elements outside window
        while(!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }
        
        // Remove smaller elements from back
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

// 3. Merge k Sorted Lists
ListNode* merge_k_lists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) {
        return a->val > b->val;
    };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    
    for(ListNode* list : lists) {
        if(list) pq.push(list);
    }
    
    ListNode dummy(0);
    ListNode* current = &dummy;
    
    while(!pq.empty()) {
        ListNode* smallest = pq.top();
        pq.pop();
        
        current->next = smallest;
        current = current->next;
        
        if(smallest->next) {
            pq.push(smallest->next);
        }
    }
    
    return dummy.next;
}
```

---

## Time/Space Complexity Analysis

### Common Complexities in STL Operations
```cpp
// Vector Operations
vector<int> v;
v.push_back(x);           // O(1) amortized
v.insert(v.begin(), x);   // O(n) - shifts elements
v[i];                     // O(1)
sort(v.begin(), v.end()); // O(n log n)

// Map Operations (Red-Black Tree)
map<int, int> m;
m[key] = value;           // O(log n)
m.find(key);              // O(log n)
m.erase(key);             // O(log n)

// Unordered Map Operations (Hash Table)
unordered_map<int, int> um;
um[key] = value;          // O(1) average, O(n) worst
um.find(key);             // O(1) average, O(n) worst

// Set Operations
set<int> s;
s.insert(x);              // O(log n)
s.find(x);                // O(log n)
s.lower_bound(x);         // O(log n)

// Priority Queue (Heap)
priority_queue<int> pq;
pq.push(x);               // O(log n)
pq.pop();                 // O(log n)
pq.top();                 // O(1)

// Algorithm Complexities
sort(v.begin(), v.end());           // O(n log n)
binary_search(v.begin(), v.end(), x); // O(log n) - requires sorted
find(v.begin(), v.end(), x);        // O(n)
unique(v.begin(), v.end());         // O(n) - requires sorted
```

### Space Complexity Considerations
```cpp
// Space-efficient patterns

// 1. In-place algorithms
void reverse_in_place(vector<int>& nums) {
    reverse(nums.begin(), nums.end()); // O(1) space
}

// 2. Two-pointer technique (O(1) space)
bool is_palindrome(string s) {
    int left = 0, right = s.length() - 1;
    while(left < right) {
        if(tolower(s[left]) != tolower(s[right])) return false;
        left++;
        right--;
    }
    return true;
}

// 3. Sliding window (O(1) space for fixed window)
int max_sum_k_elements(vector<int>& nums, int k) {
    int window_sum = accumulate(nums.begin(), nums.begin() + k, 0);
    int max_sum = window_sum;
    
    for(int i = k; i < nums.size(); i++) {
        window_sum += nums[i] - nums[i - k];
        max_sum = max(max_sum, window_sum);
    }
    
    return max_sum;
}

// 4. Bit manipulation for space optimization
int single_number(vector<int>& nums) {
    int result = 0;
    for(int num : nums) {
        result ^= num;  // XOR cancels out duplicates
    }
    return result;
}
```

---

## Best Practices & Tips

### 1. Code Organization
```cpp
// Use meaningful variable names
int left = 0, right = nums.size() - 1;  // Better than i, j

// Prefer range-based loops
for(const auto& element : container) {   // Better than index-based
    process(element);
}

// Use STL algorithms instead of manual loops
// Instead of:
int sum = 0;
for(int i = 0; i < nums.size(); i++) {
    sum += nums[i];
}

// Use:
int sum = accumulate(nums.begin(), nums.end(), 0);

// Use auto for complex types
auto it = complicated_map.find(key);     // Better than long type names
```

### 2. Performance Optimizations
```cpp
// Reserve capacity when size is known
vector<int> result;
result.reserve(expected_size);

// Use emplace instead of push for objects
vector<pair<int, string>> pairs;
pairs.emplace_back(1, "hello");         // Better than push_back(make_pair(...))

// Prefer const references in range loops
for(const auto& item : large_objects) { // Avoids copying
    process(item);
}

// Use move semantics for expensive objects
vector<string> strings;
string expensive_string = create_large_string();
strings.push_back(move(expensive_string)); // Avoids copying
```

### 3. Error Handling
```cpp
// Check bounds before accessing
if(index >= 0 && index < vec.size()) {
    return vec[index];
}

// Use at() for bounds checking
try {
    int value = vec.at(index);  // Throws out_of_range
} catch(const out_of_range& e) {
    handle_error();
}

// Check iterator validity
auto it = container.find(key);
if(it != container.end()) {
    use_value(it->second);
}

// Validate input parameters
bool is_valid_input(const vector<int>& nums, int k) {
    return !nums.empty() && k > 0 && k <= nums.size();
}
```

### 4. Interview-Specific Tips
```cpp
// Always clarify requirements
// - Are there duplicates?
// - What's the range of input?
// - Can the input be empty?
// - Are there any constraints on space/time complexity?

// Start with brute force, then optimize
// 1. Brute force O(n²) solution
// 2. Identify bottlenecks
// 3. Apply appropriate data structure/algorithm
// 4. Optimize to target complexity

// Test with edge cases
// - Empty input
// - Single element
// - All same elements
// - Sorted/reverse sorted input
// - Maximum/minimum values

// Common optimization techniques:
// 1. Hash map for O(1) lookup
// 2. Two pointers for O(1) space
// 3. Sliding window for subarray problems
// 4. Monotonic stack/queue for next greater/smaller
// 5. Binary search for sorted arrays
// 6. Heap for top-k problems
// 7. Union-Find for connectivity problems
```

This comprehensive guide covers the most important STL patterns and problem-solving techniques you'll need for SDE2 and Senior SDE interviews. Practice these patterns and you'll be well-prepared for most algorithmic challenges!
