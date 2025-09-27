# Non-STL Data Structures - Essential for Interviews

## Table of Contents
1. [Linked Lists](#linked-lists)
2. [Binary Trees](#binary-trees)
3. [Binary Search Trees](#binary-search-trees)
4. [Heaps (Priority Queues)](#heaps-priority-queues)
5. [Tries (Prefix Trees)](#tries-prefix-trees)
6. [Graphs](#graphs)
7. [Union-Find (Disjoint Set)](#union-find-disjoint-set)
8. [Segment Trees](#segment-trees)
9. [Fenwick Tree (Binary Indexed Tree)](#fenwick-tree-binary-indexed-tree)

---

## Linked Lists

### Definition
A linear data structure where elements (nodes) are stored in sequence, with each node containing data and a pointer to the next node.

### Basic Structure
```cpp
// Singly Linked List Node
struct ListNode {
    int val;
    ListNode* next;
    
    ListNode() : val(0), next(nullptr) {}
    ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode* next) : val(x), next(next) {}
};

// Doubly Linked List Node
struct DoublyListNode {
    int val;
    DoublyListNode* prev;
    DoublyListNode* next;
    
    DoublyListNode(int x) : val(x), prev(nullptr), next(nullptr) {}
};
```

### Essential Operations
```cpp
class LinkedList {
private:
    ListNode* head;
    int size;
    
public:
    LinkedList() : head(nullptr), size(0) {}
    
    // Insert at beginning - O(1)
    void push_front(int val) {
        ListNode* new_node = new ListNode(val);
        new_node->next = head;
        head = new_node;
        size++;
    }
    
    // Insert at end - O(n) without tail pointer
    void push_back(int val) {
        ListNode* new_node = new ListNode(val);
        
        if(!head) {
            head = new_node;
        } else {
            ListNode* curr = head;
            while(curr->next) {
                curr = curr->next;
            }
            curr->next = new_node;
        }
        size++;
    }
    
    // Insert at position - O(n)
    void insert(int pos, int val) {
        if(pos == 0) {
            push_front(val);
            return;
        }
        
        ListNode* curr = head;
        for(int i = 0; i < pos - 1 && curr; i++) {
            curr = curr->next;
        }
        
        if(curr) {
            ListNode* new_node = new ListNode(val);
            new_node->next = curr->next;
            curr->next = new_node;
            size++;
        }
    }
    
    // Delete node with value - O(n)
    void remove(int val) {
        if(!head) return;
        
        if(head->val == val) {
            ListNode* temp = head;
            head = head->next;
            delete temp;
            size--;
            return;
        }
        
        ListNode* curr = head;
        while(curr->next && curr->next->val != val) {
            curr = curr->next;
        }
        
        if(curr->next) {
            ListNode* temp = curr->next;
            curr->next = curr->next->next;
            delete temp;
            size--;
        }
    }
    
    // Search - O(n)
    bool contains(int val) {
        ListNode* curr = head;
        while(curr) {
            if(curr->val == val) return true;
            curr = curr->next;
        }
        return false;
    }
    
    // Display - O(n)
    void display() {
        ListNode* curr = head;
        while(curr) {
            cout << curr->val << " -> ";
            curr = curr->next;
        }
        cout << "NULL" << endl;
    }
    
    // Reverse list - O(n)
    void reverse() {
        ListNode* prev = nullptr;
        ListNode* curr = head;
        
        while(curr) {
            ListNode* next_temp = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next_temp;
        }
        
        head = prev;
    }
    
    // Find middle element (Floyd's algorithm) - O(n)
    ListNode* find_middle() {
        if(!head) return nullptr;
        
        ListNode* slow = head;
        ListNode* fast = head;
        
        while(fast->next && fast->next->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        
        return slow;
    }
    
    // Detect cycle - O(n)
    bool has_cycle() {
        if(!head || !head->next) return false;
        
        ListNode* slow = head;
        ListNode* fast = head;
        
        while(fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
            
            if(slow == fast) return true;
        }
        
        return false;
    }
    
    ~LinkedList() {
        while(head) {
            ListNode* temp = head;
            head = head->next;
            delete temp;
        }
    }
};
```

### Advanced Linked List Problems
```cpp
// Merge two sorted linked lists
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

// Remove nth node from end
ListNode* remove_nth_from_end(ListNode* head, int n) {
    ListNode dummy(0);
    dummy.next = head;
    
    ListNode* fast = &dummy;
    ListNode* slow = &dummy;
    
    // Move fast n+1 steps ahead
    for(int i = 0; i <= n; i++) {
        fast = fast->next;
    }
    
    // Move both until fast reaches end
    while(fast) {
        fast = fast->next;
        slow = slow->next;
    }
    
    // Remove the nth node
    ListNode* temp = slow->next;
    slow->next = slow->next->next;
    delete temp;
    
    return dummy.next;
}

// Add two numbers represented as linked lists
ListNode* add_two_numbers(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);
    ListNode* current = &dummy;
    int carry = 0;
    
    while(l1 || l2 || carry) {
        int sum = carry;
        if(l1) {
            sum += l1->val;
            l1 = l1->next;
        }
        if(l2) {
            sum += l2->val;
            l2 = l2->next;
        }
        
        carry = sum / 10;
        current->next = new ListNode(sum % 10);
        current = current->next;
    }
    
    return dummy.next;
}
```

---

## Binary Trees

### Definition
A hierarchical data structure where each node has at most two children, referred to as left and right child.

### Basic Structure
```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    
    TreeNode() : val(0), left(nullptr), right(nullptr) {}
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode* left, TreeNode* right) : val(x), left(left), right(right) {}
};
```

### Essential Operations
```cpp
class BinaryTree {
private:
    TreeNode* root;
    
    // Helper function for recursive operations
    void destroy_tree(TreeNode* node) {
        if(node) {
            destroy_tree(node->left);
            destroy_tree(node->right);
            delete node;
        }
    }
    
    TreeNode* insert_helper(TreeNode* node, int val) {
        if(!node) return new TreeNode(val);
        
        // For general binary tree, we can insert anywhere
        // This implementation creates a complete binary tree
        queue<TreeNode*> q;
        q.push(node);
        
        while(!q.empty()) {
            TreeNode* temp = q.front();
            q.pop();
            
            if(!temp->left) {
                temp->left = new TreeNode(val);
                return node;
            } else {
                q.push(temp->left);
            }
            
            if(!temp->right) {
                temp->right = new TreeNode(val);
                return node;
            } else {
                q.push(temp->right);
            }
        }
        
        return node;
    }
    
public:
    BinaryTree() : root(nullptr) {}
    
    void insert(int val) {
        if(!root) {
            root = new TreeNode(val);
        } else {
            root = insert_helper(root, val);
        }
    }
    
    // Tree Traversals
    
    // Inorder: Left -> Root -> Right
    void inorder(TreeNode* node, vector<int>& result) {
        if(node) {
            inorder(node->left, result);
            result.push_back(node->val);
            inorder(node->right, result);
        }
    }
    
    // Preorder: Root -> Left -> Right
    void preorder(TreeNode* node, vector<int>& result) {
        if(node) {
            result.push_back(node->val);
            preorder(node->left, result);
            preorder(node->right, result);
        }
    }
    
    // Postorder: Left -> Right -> Root
    void postorder(TreeNode* node, vector<int>& result) {
        if(node) {
            postorder(node->left, result);
            postorder(node->right, result);
            result.push_back(node->val);
        }
    }
    
    // Level order traversal (BFS)
    vector<vector<int>> level_order() {
        vector<vector<int>> result;
        if(!root) return result;
        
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
    
    // Calculate height/depth
    int height(TreeNode* node) {
        if(!node) return 0;
        return 1 + max(height(node->left), height(node->right));
    }
    
    // Count total nodes
    int count_nodes(TreeNode* node) {
        if(!node) return 0;
        return 1 + count_nodes(node->left) + count_nodes(node->right);
    }
    
    // Check if tree is balanced
    bool is_balanced(TreeNode* node) {
        if(!node) return true;
        
        int left_height = height(node->left);
        int right_height = height(node->right);
        
        return abs(left_height - right_height) <= 1 && 
               is_balanced(node->left) && 
               is_balanced(node->right);
    }
    
    // Find maximum path sum
    int max_path_sum_helper(TreeNode* node, int& global_max) {
        if(!node) return 0;
        
        int left_sum = max(0, max_path_sum_helper(node->left, global_max));
        int right_sum = max(0, max_path_sum_helper(node->right, global_max));
        
        int current_max = node->val + left_sum + right_sum;
        global_max = max(global_max, current_max);
        
        return node->val + max(left_sum, right_sum);
    }
    
    int max_path_sum() {
        int global_max = INT_MIN;
        max_path_sum_helper(root, global_max);
        return global_max;
    }
    
    // Diameter of tree
    int diameter_helper(TreeNode* node, int& diameter) {
        if(!node) return 0;
        
        int left_height = diameter_helper(node->left, diameter);
        int right_height = diameter_helper(node->right, diameter);
        
        diameter = max(diameter, left_height + right_height);
        
        return 1 + max(left_height, right_height);
    }
    
    int diameter() {
        int diameter = 0;
        diameter_helper(root, diameter);
        return diameter;
    }
    
    TreeNode* get_root() { return root; }
    
    ~BinaryTree() {
        destroy_tree(root);
    }
};
```

### Iterative Traversals
```cpp
// Iterative inorder traversal
vector<int> inorder_iterative(TreeNode* root) {
    vector<int> result;
    stack<TreeNode*> st;
    TreeNode* current = root;
    
    while(current || !st.empty()) {
        // Go to leftmost node
        while(current) {
            st.push(current);
            current = current->left;
        }
        
        // Process current node
        current = st.top();
        st.pop();
        result.push_back(current->val);
        
        // Move to right subtree
        current = current->right;
    }
    
    return result;
}

// Iterative preorder traversal
vector<int> preorder_iterative(TreeNode* root) {
    vector<int> result;
    if(!root) return result;
    
    stack<TreeNode*> st;
    st.push(root);
    
    while(!st.empty()) {
        TreeNode* node = st.top();
        st.pop();
        result.push_back(node->val);
        
        // Push right first, then left (so left is processed first)
        if(node->right) st.push(node->right);
        if(node->left) st.push(node->left);
    }
    
    return result;
}

// Iterative postorder traversal
vector<int> postorder_iterative(TreeNode* root) {
    vector<int> result;
    if(!root) return result;
    
    stack<TreeNode*> st;
    TreeNode* last_visited = nullptr;
    TreeNode* current = root;
    
    while(current || !st.empty()) {
        if(current) {
            st.push(current);
            current = current->left;
        } else {
            TreeNode* peek_node = st.top();
            
            // If right child exists and hasn't been processed yet
            if(peek_node->right && last_visited != peek_node->right) {
                current = peek_node->right;
            } else {
                result.push_back(peek_node->val);
                last_visited = st.top();
                st.pop();
            }
        }
    }
    
    return result;
}
```

---

## Binary Search Trees

### Definition
A binary tree where for each node, all nodes in the left subtree have values less than the node's value, and all nodes in the right subtree have values greater than the node's value.

### BST Operations
```cpp
class BST {
private:
    TreeNode* root;
    
    TreeNode* insert_helper(TreeNode* node, int val) {
        if(!node) return new TreeNode(val);
        
        if(val < node->val) {
            node->left = insert_helper(node->left, val);
        } else if(val > node->val) {
            node->right = insert_helper(node->right, val);
        }
        // Equal values are ignored (no duplicates)
        
        return node;
    }
    
    TreeNode* find_min(TreeNode* node) {
        while(node && node->left) {
            node = node->left;
        }
        return node;
    }
    
    TreeNode* remove_helper(TreeNode* node, int val) {
        if(!node) return node;
        
        if(val < node->val) {
            node->left = remove_helper(node->left, val);
        } else if(val > node->val) {
            node->right = remove_helper(node->right, val);
        } else {
            // Node to be deleted found
            
            // Case 1: No children (leaf node)
            if(!node->left && !node->right) {
                delete node;
                return nullptr;
            }
            // Case 2: One child
            else if(!node->left) {
                TreeNode* temp = node->right;
                delete node;
                return temp;
            }
            else if(!node->right) {
                TreeNode* temp = node->left;
                delete node;
                return temp;
            }
            // Case 3: Two children
            else {
                TreeNode* temp = find_min(node->right);
                node->val = temp->val;
                node->right = remove_helper(node->right, temp->val);
            }
        }
        
        return node;
    }
    
    bool search_helper(TreeNode* node, int val) {
        if(!node) return false;
        
        if(val == node->val) return true;
        else if(val < node->val) return search_helper(node->left, val);
        else return search_helper(node->right, val);
    }
    
    bool validate_bst_helper(TreeNode* node, long min_val, long max_val) {
        if(!node) return true;
        
        if(node->val <= min_val || node->val >= max_val) return false;
        
        return validate_bst_helper(node->left, min_val, node->val) &&
               validate_bst_helper(node->right, node->val, max_val);
    }
    
public:
    BST() : root(nullptr) {}
    
    void insert(int val) {
        root = insert_helper(root, val);
    }
    
    void remove(int val) {
        root = remove_helper(root, val);
    }
    
    bool search(int val) {
        return search_helper(root, val);
    }
    
    bool validate_bst() {
        return validate_bst_helper(root, LONG_MIN, LONG_MAX);
    }
    
    // Find kth smallest element
    int kth_smallest(int k) {
        stack<TreeNode*> st;
        TreeNode* current = root;
        
        while(current || !st.empty()) {
            while(current) {
                st.push(current);
                current = current->left;
            }
            
            current = st.top();
            st.pop();
            
            if(--k == 0) return current->val;
            
            current = current->right;
        }
        
        return -1; // k is out of bounds
    }
    
    // Convert BST to sorted array
    void inorder_to_array(TreeNode* node, vector<int>& result) {
        if(node) {
            inorder_to_array(node->left, result);
            result.push_back(node->val);
            inorder_to_array(node->right, result);
        }
    }
    
    vector<int> to_sorted_array() {
        vector<int> result;
        inorder_to_array(root, result);
        return result;
    }
    
    // Lowest Common Ancestor in BST
    TreeNode* lowest_common_ancestor(int p, int q) {
        TreeNode* current = root;
        
        while(current) {
            if(p < current->val && q < current->val) {
                current = current->left;
            } else if(p > current->val && q > current->val) {
                current = current->right;
            } else {
                return current; // Found LCA
            }
        }
        
        return nullptr;
    }
    
    TreeNode* get_root() { return root; }
};
```

---

## Tries (Prefix Trees)

### Definition
A tree-like data structure used to store a dynamic set of strings, where each node represents a single character. Commonly used for autocomplete, spell checkers, and IP routing.

### Trie Implementation
```cpp
class TrieNode {
public:
    unordered_map<char, TrieNode*> children;
    bool is_end_of_word;
    
    TrieNode() : is_end_of_word(false) {}
};

class Trie {
private:
    TrieNode* root;
    
    void delete_trie(TrieNode* node) {
        if(!node) return;
        
        for(auto& [ch, child] : node->children) {
            delete_trie(child);
        }
        delete node;
    }
    
    void collect_words(TrieNode* node, string& prefix, vector<string>& result) {
        if(!node) return;
        
        if(node->is_end_of_word) {
            result.push_back(prefix);
        }
        
        for(auto& [ch, child] : node->children) {
            prefix.push_back(ch);
            collect_words(child, prefix, result);
            prefix.pop_back();
        }
    }
    
public:
    Trie() {
        root = new TrieNode();
    }
    
    // Insert word - O(m) where m is length of word
    void insert(const string& word) {
        TrieNode* current = root;
        
        for(char ch : word) {
            if(current->children.find(ch) == current->children.end()) {
                current->children[ch] = new TrieNode();
            }
            current = current->children[ch];
        }
        
        current->is_end_of_word = true;
    }
    
    // Search for exact word - O(m)
    bool search(const string& word) {
        TrieNode* current = root;
        
        for(char ch : word) {
            if(current->children.find(ch) == current->children.end()) {
                return false;
            }
            current = current->children[ch];
        }
        
        return current->is_end_of_word;
    }
    
    // Check if any word starts with prefix - O(m)
    bool starts_with(const string& prefix) {
        TrieNode* current = root;
        
        for(char ch : prefix) {
            if(current->children.find(ch) == current->children.end()) {
                return false;
            }
            current = current->children[ch];
        }
        
        return true;
    }
    
    // Get all words with given prefix
    vector<string> get_words_with_prefix(const string& prefix) {
        vector<string> result;
        TrieNode* current = root;
        
        // Navigate to prefix end
        for(char ch : prefix) {
            if(current->children.find(ch) == current->children.end()) {
                return result; // Empty result
            }
            current = current->children[ch];
        }
        
        // Collect all words from this node
        string temp_prefix = prefix;
        collect_words(current, temp_prefix, result);
        
        return result;
    }
    
    // Delete word - O(m)
    bool delete_word(const string& word) {
        function<bool(TrieNode*, int)> delete_helper = [&](TrieNode* node, int index) -> bool {
            if(index == word.length()) {
                if(!node->is_end_of_word) return false;
                node->is_end_of_word = false;
                return node->children.empty();
            }
            
            char ch = word[index];
            if(node->children.find(ch) == node->children.end()) {
                return false;
            }
            
            bool should_delete_child = delete_helper(node->children[ch], index + 1);
            
            if(should_delete_child) {
                delete node->children[ch];
                node->children.erase(ch);
                return !node->is_end_of_word && node->children.empty();
            }
            
            return false;
        };
        
        return delete_helper(root, 0);
    }
    
    // Count total words in trie
    int count_words() {
        function<int(TrieNode*)> count_helper = [&](TrieNode* node) -> int {
            if(!node) return 0;
            
            int count = node->is_end_of_word ? 1 : 0;
            
            for(auto& [ch, child] : node->children) {
                count += count_helper(child);
            }
            
            return count;
        };
        
        return count_helper(root);
    }
    
    // Find longest common prefix
    string longest_common_prefix() {
        string lcp = "";
        TrieNode* current = root;
        
        while(current->children.size() == 1 && !current->is_end_of_word) {
            auto it = current->children.begin();
            lcp += it->first;
            current = it->second;
        }
        
        return lcp;
    }
    
    ~Trie() {
        delete_trie(root);
    }
};

// Usage examples
void trie_examples() {
    Trie trie;
    
    // Insert words
    vector<string> words = {"apple", "app", "apricot", "banana", "band", "bandana"};
    for(const string& word : words) {
        trie.insert(word);
    }
    
    // Search
    cout << trie.search("app") << endl;        // true
    cout << trie.search("appl") << endl;       // false
    
    // Prefix search
    cout << trie.starts_with("app") << endl;   // true
    cout << trie.starts_with("ban") << endl;   // true
    
    // Get all words with prefix
    auto app_words = trie.get_words_with_prefix("app");
    for(const string& word : app_words) {
        cout << word << " ";  // apple app apricot
    }
    cout << endl;
    
    // Count words
    cout << "Total words: " << trie.count_words() << endl;
}
```

---

## Graphs

### Definition
A collection of vertices (nodes) connected by edges. Can be directed or undirected, weighted or unweighted.

### Graph Representations
```cpp
// Adjacency List Representation (most common)
class Graph {
private:
    int vertices;
    vector<vector<int>> adj_list;
    bool is_directed;
    
public:
    Graph(int v, bool directed = false) : vertices(v), is_directed(directed) {
        adj_list.resize(v);
    }
    
    // Add edge - O(1)
    void add_edge(int u, int v) {
        adj_list[u].push_back(v);
        if(!is_directed) {
            adj_list[v].push_back(u);
        }
    }
    
    // Remove edge - O(degree of vertex)
    void remove_edge(int u, int v) {
        adj_list[u].erase(remove(adj_list[u].begin(), adj_list[u].end(), v), adj_list[u].end());
        if(!is_directed) {
            adj_list[v].erase(remove(adj_list[v].begin(), adj_list[v].end(), u), adj_list[v].end());
        }
    }
    
    // DFS traversal - O(V + E)
    void dfs(int start, vector<bool>& visited) {
        visited[start] = true;
        cout << start << " ";
        
        for(int neighbor : adj_list[start]) {
            if(!visited[neighbor]) {
                dfs(neighbor, visited);
            }
        }
    }
    
    void dfs_traversal(int start) {
        vector<bool> visited(vertices, false);
        dfs(start, visited);
        cout << endl;
    }
    
    // BFS traversal - O(V + E)
    void bfs_traversal(int start) {
        vector<bool> visited(vertices, false);
        queue<int> q;
        
        visited[start] = true;
        q.push(start);
        
        while(!q.empty()) {
            int vertex = q.front();
            q.pop();
            cout << vertex << " ";
            
            for(int neighbor : adj_list[vertex]) {
                if(!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        cout << endl;
    }
    
    // Check if path exists between two vertices
    bool has_path(int start, int end) {
        if(start == end) return true;
        
        vector<bool> visited(vertices, false);
        queue<int> q;
        
        visited[start] = true;
        q.push(start);
        
        while(!q.empty()) {
            int vertex = q.front();
            q.pop();
            
            for(int neighbor : adj_list[vertex]) {
                if(neighbor == end) return true;
                
                if(!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        
        return false;
    }
    
    // Detect cycle in undirected graph
    bool has_cycle_undirected() {
        vector<bool> visited(vertices, false);
        
        for(int i = 0; i < vertices; i++) {
            if(!visited[i]) {
                if(has_cycle_util_undirected(i, visited, -1)) {
                    return true;
                }
            }
        }
        
        return false;
    }
    
private:
    bool has_cycle_util_undirected(int v, vector<bool>& visited, int parent) {
        visited[v] = true;
        
        for(int neighbor : adj_list[v]) {
            if(!visited[neighbor]) {
                if(has_cycle_util_undirected(neighbor, visited, v)) {
                    return true;
                }
            } else if(neighbor != parent) {
                return true; // Back edge found
            }
        }
        
        return false;
    }
    
public:
    // Detect cycle in directed graph
    bool has_cycle_directed() {
        vector<int> color(vertices, 0); // 0: white, 1: gray, 2: black
        
        for(int i = 0; i < vertices; i++) {
            if(color[i] == 0) {
                if(has_cycle_util_directed(i, color)) {
                    return true;
                }
            }
        }
        
        return false;
    }
    
private:
    bool has_cycle_util_directed(int v, vector<int>& color) {
        color[v] = 1; // Gray
        
        for(int neighbor : adj_list[v]) {
            if(color[neighbor] == 1) { // Back edge to gray vertex
                return true;
            } else if(color[neighbor] == 0 && has_cycle_util_directed(neighbor, color)) {
                return true;
            }
        }
        
        color[v] = 2; // Black
        return false;
    }
    
public:
    // Topological sort (for DAG)
    vector<int> topological_sort() {
        vector<int> in_degree(vertices, 0);
        
        // Calculate in-degrees
        for(int i = 0; i < vertices; i++) {
            for(int neighbor : adj_list[i]) {
                in_degree[neighbor]++;
            }
        }
        
        queue<int> q;
        for(int i = 0; i < vertices; i++) {
            if(in_degree[i] == 0) {
                q.push(i);
            }
        }
        
        vector<int> result;
        
        while(!q.empty()) {
            int vertex = q.front();
            q.pop();
            result.push_back(vertex);
            
            for(int neighbor : adj_list[vertex]) {
                in_degree[neighbor]--;
                if(in_degree[neighbor] == 0) {
                    q.push(neighbor);
                }
            }
        }
        
        if(result.size() != vertices) {
            return {}; // Graph has cycle, no topological sort possible
        }
        
        return result;
    }
    
    // Find shortest path (unweighted graph) using BFS
    vector<int> shortest_path_unweighted(int start, int end) {
        vector<int> distance(vertices, -1);
        vector<int> parent(vertices, -1);
        queue<int> q;
        
        distance[start] = 0;
        q.push(start);
        
        while(!q.empty()) {
            int vertex = q.front();
            q.pop();
            
            if(vertex == end) break;
            
            for(int neighbor : adj_list[vertex]) {
                if(distance[neighbor] == -1) {
                    distance[neighbor] = distance[vertex] + 1;
                    parent[neighbor] = vertex;
                    q.push(neighbor);
                }
            }
        }
        
        if(distance[end] == -1) return {}; // No path exists
        
        // Reconstruct path
        vector<int> path;
        int current = end;
        while(current != -1) {
            path.push_back(current);
            current = parent[current];
        }
        
        reverse(path.begin(), path.end());
        return path;
    }
    
    // Print graph
    void print_graph() {
        for(int i = 0; i < vertices; i++) {
            cout << "Vertex " << i << ": ";
            for(int neighbor : adj_list[i]) {
                cout << neighbor << " ";
            }
            cout << endl;
        }
    }
};

// Weighted Graph using adjacency list
class WeightedGraph {
private:
    int vertices;
    vector<vector<pair<int, int>>> adj_list; // {neighbor, weight}
    bool is_directed;
    
public:
    WeightedGraph(int v, bool directed = false) : vertices(v), is_directed(directed) {
        adj_list.resize(v);
    }
    
    void add_edge(int u, int v, int weight) {
        adj_list[u].push_back({v, weight});
        if(!is_directed) {
            adj_list[v].push_back({u, weight});
        }
    }
    
    // Dijkstra's shortest path algorithm - O((V + E) log V)
    vector<int> dijkstra(int start) {
        vector<int> distance(vertices, INT_MAX);
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq; // {distance, vertex}
        
        distance[start] = 0;
        pq.push({0, start});
        
        while(!pq.empty()) {
            int current_dist = pq.top().first;
            int u = pq.top().second;
            pq.pop();
            
            if(current_dist > distance[u]) continue;
            
            for(auto& [v, weight] : adj_list[u]) {
                int new_dist = distance[u] + weight;
                
                if(new_dist < distance[v]) {
                    distance[v] = new_dist;
                    pq.push({new_dist, v});
                }
            }
        }
        
        return distance;
    }
    
    // Bellman-Ford algorithm (handles negative weights) - O(VE)
    vector<int> bellman_ford(int start) {
        vector<int> distance(vertices, INT_MAX);
        distance[start] = 0;
        
        // Relax edges V-1 times
        for(int i = 0; i < vertices - 1; i++) {
            for(int u = 0; u < vertices; u++) {
                if(distance[u] == INT_MAX) continue;
                
                for(auto& [v, weight] : adj_list[u]) {
                    if(distance[u] + weight < distance[v]) {
                        distance[v] = distance[u] + weight;
                    }
                }
            }
        }
        
        // Check for negative cycles
        for(int u = 0; u < vertices; u++) {
            if(distance[u] == INT_MAX) continue;
            
            for(auto& [v, weight] : adj_list[u]) {
                if(distance[u] + weight < distance[v]) {
                    throw runtime_error("Graph contains negative cycle");
                }
            }
        }
        
        return distance;
    }
};
```

---

## Union-Find (Disjoint Set)

### Definition
A data structure that keeps track of a set of elements partitioned into disjoint subsets. Supports union and find operations efficiently.

### Union-Find Implementation
```cpp
class UnionFind {
private:
    vector<int> parent;
    vector<int> rank;
    int components;
    
public:
    UnionFind(int n) : components(n) {
        parent.resize(n);
        rank.resize(n, 0);
        
        // Initialize each element as its own parent
        for(int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
    
    // Find with path compression - O(α(n)) amortized
    int find(int x) {
        if(parent[x] != x) {
            parent[x] = find(parent[x]); // Path compression
        }
        return parent[x];
    }
    
    // Union by rank - O(α(n)) amortized
    bool union_sets(int x, int y) {
        int root_x = find(x);
        int root_y = find(y);
        
        if(root_x == root_y) return false; // Already in same set
        
        // Union by rank
        if(rank[root_x] < rank[root_y]) {
            parent[root_x] = root_y;
        } else if(rank[root_x] > rank[root_y]) {
            parent[root_y] = root_x;
        } else {
            parent[root_y] = root_x;
            rank[root_x]++;
        }
        
        components--;
        return true;
    }
    
    // Check if two elements are in same set - O(α(n))
    bool connected(int x, int y) {
        return find(x) == find(y);
    }
    
    // Get number of connected components - O(1)
    int get_components() {
        return components;
    }
    
    // Get size of component containing x
    int get_component_size(int x) {
        unordered_map<int, int> component_sizes;
        for(int i = 0; i < parent.size(); i++) {
            component_sizes[find(i)]++;
        }
        return component_sizes[find(x)];
    }
};

// Applications of Union-Find

// 1. Kruskal's Minimum Spanning Tree
struct Edge {
    int u, v, weight;
    
    bool operator<(const Edge& other) const {
        return weight < other.weight;
    }
};

vector<Edge> kruskal_mst(int vertices, vector<Edge>& edges) {
    sort(edges.begin(), edges.end());
    
    UnionFind uf(vertices);
    vector<Edge> mst;
    
    for(const Edge& edge : edges) {
        if(uf.union_sets(edge.u, edge.v)) {
            mst.push_back(edge);
            
            if(mst.size() == vertices - 1) break; // MST complete
        }
    }
    
    return mst;
}

// 2. Number of Islands problem
int num_islands(vector<vector<char>>& grid) {
    if(grid.empty()) return 0;
    
    int rows = grid.size();
    int cols = grid[0].size();
    
    UnionFind uf(rows * cols);
    int water_cells = 0;
    
    // Convert 2D to 1D index
    auto get_index = [&](int r, int c) { return r * cols + c; };
    
    vector<pair<int, int>> directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
    
    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            if(grid[i][j] == '0') {
                water_cells++;
                continue;
            }
            
            // Connect with adjacent land cells
            for(auto [di, dj] : directions) {
                int ni = i + di, nj = j + dj;
                
                if(ni >= 0 && ni < rows && nj >= 0 && nj < cols && grid[ni][nj] == '1') {
                    uf.union_sets(get_index(i, j), get_index(ni, nj));
                }
            }
        }
    }
    
    return uf.get_components() - water_cells;
}
```

---

## Heaps (Priority Queues)

### Definition
A complete binary tree that satisfies the heap property: in a max-heap, parent nodes are greater than or equal to their children; in a min-heap, parent nodes are less than or equal to their children.

### Array-based Heap Implementation
```cpp
class MaxHeap {
private:
    vector<int> heap;
    
    int parent(int i) { return (i - 1) / 2; }
    int left_child(int i) { return 2 * i + 1; }
    int right_child(int i) { return 2 * i + 2; }
    
    void heapify_up(int index) {
        while(index > 0 && heap[parent(index)] < heap[index]) {
            swap(heap[parent(index)], heap[index]);
            index = parent(index);
        }
    }
    
    void heapify_down(int index) {
        int largest = index;
        int left = left_child(index);
        int right = right_child(index);
        
        if(left < heap.size() && heap[left] > heap[largest]) {
            largest = left;
        }
        
        if(right < heap.size() && heap[right] > heap[largest]) {
            largest = right;
        }
        
        if(largest != index) {
            swap(heap[index], heap[largest]);
            heapify_down(largest);
        }
    }
    
public:
    // Insert element - O(log n)
    void insert(int val) {
        heap.push_back(val);
        heapify_up(heap.size() - 1);
    }
    
    // Extract maximum - O(log n)
    int extract_max() {
        if(heap.empty()) throw runtime_error("Heap is empty");
        
        int max_val = heap[0];
        heap[0] = heap.back();
        heap.pop_back();
        
        if(!heap.empty()) {
            heapify_down(0);
        }
        
        return max_val;
    }
    
    // Get maximum - O(1)
    int get_max() {
        if(heap.empty()) throw runtime_error("Heap is empty");
        return heap[0];
    }
    
    // Check if empty - O(1)
    bool empty() { return heap.empty(); }
    
    // Get size - O(1)
    int size() { return heap.size(); }
    
    // Build heap from array - O(n)
    void build_heap(vector<int>& arr) {
        heap = arr;
        
        // Start from last non-leaf node and heapify down
        for(int i = heap.size() / 2 - 1; i >= 0; i--) {
            heapify_down(i);
        }
    }
    
    // Heap sort - O(n log n)
    vector<int> heap_sort() {
        vector<int> result;
        MaxHeap temp_heap = *this; // Copy heap
        
        while(!temp_heap.empty()) {
            result.push_back(temp_heap.extract_max());
        }
        
        reverse(result.begin(), result.end()); // For ascending order
        return result;
    }
};

// Min Heap (similar implementation with reversed comparisons)
class MinHeap {
private:
    vector<int> heap;
    
    int parent(int i) { return (i - 1) / 2; }
    int left_child(int i) { return 2 * i + 1; }
    int right_child(int i) { return 2 * i + 2; }
    
    void heapify_up(int index) {
        while(index > 0 && heap[parent(index)] > heap[index]) {
            swap(heap[parent(index)], heap[index]);
            index = parent(index);
        }
    }
    
    void heapify_down(int index) {
        int smallest = index;
        int left = left_child(index);
        int right = right_child(index);
        
        if(left < heap.size() && heap[left] < heap[smallest]) {
            smallest = left;
        }
        
        if(right < heap.size() && heap[right] < heap[smallest]) {
            smallest = right;
        }
        
        if(smallest != index) {
            swap(heap[index], heap[smallest]);
            heapify_down(smallest);
        }
    }
    
public:
    void insert(int val) {
        heap.push_back(val);
        heapify_up(heap.size() - 1);
    }
    
    int extract_min() {
        if(heap.empty()) throw runtime_error("Heap is empty");
        
        int min_val = heap[0];
        heap[0] = heap.back();
        heap.pop_back();
        
        if(!heap.empty()) {
            heapify_down(0);
        }
        
        return min_val;
    }
    
    int get_min() {
        if(heap.empty()) throw runtime_error("Heap is empty");
        return heap[0];
    }
    
    bool empty() { return heap.empty(); }
    int size() { return heap.size(); }
};
```

### Using STL Priority Queue
```cpp
// Max heap (default)
priority_queue<int> max_pq;
max_pq.push(10);
max_pq.push(5);
max_pq.push(15);
cout << max_pq.top() << endl; // Prints 15

// Min heap
priority_queue<int, vector<int>, greater<int>> min_pq;
min_pq.push(10);
min_pq.push(5);
min_pq.push(15);
cout << min_pq.top() << endl; // Prints 5

// Custom comparator for objects
struct Person {
    string name;
    int age;
};

auto cmp = [](const Person& a, const Person& b) {
    return a.age > b.age; // Min heap based on age
};

priority_queue<Person, vector<Person>, decltype(cmp)> person_pq(cmp);
```

---

## Segment Trees

### Definition
A binary tree used for storing intervals or segments, allowing querying which segments contain a given point efficiently. Commonly used for range queries and updates.

### Segment Tree Implementation
```cpp
class SegmentTree {
private:
    vector<int> tree;
    int n;
    
    void build(vector<int>& arr, int node, int start, int end) {
        if(start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2 * node, start, mid);
            build(arr, 2 * node + 1, mid + 1, end);
            tree[node] = tree[2 * node] + tree[2 * node + 1]; // Sum operation
        }
    }
    
    void update_helper(int node, int start, int end, int idx, int val) {
        if(start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if(idx <= mid) {
                update_helper(2 * node, start, mid, idx, val);
            } else {
                update_helper(2 * node + 1, mid + 1, end, idx, val);
            }
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }
    }
    
    int query_helper(int node, int start, int end, int l, int r) {
        if(r < start || end < l) {
            return 0; // Outside range
        }
        if(l <= start && end <= r) {
            return tree[node]; // Completely inside range
        }
        
        int mid = (start + end) / 2;
        int left_sum = query_helper(2 * node, start, mid, l, r);
        int right_sum = query_helper(2 * node + 1, mid + 1, end, l, r);
        return left_sum + right_sum;
    }
    
public:
    SegmentTree(vector<int>& arr) {
        n = arr.size();
        tree.resize(4 * n); // Safe size for segment tree
        build(arr, 1, 0, n - 1);
    }
    
    // Update single element - O(log n)
    void update(int idx, int val) {
        update_helper(1, 0, n - 1, idx, val);
    }
    
    // Range sum query - O(log n)
    int query(int l, int r) {
        return query_helper(1, 0, n - 1, l, r);
    }
};

// Lazy Propagation Segment Tree (for range updates)
class LazySegmentTree {
private:
    vector<long long> tree, lazy;
    int n;
    
    void push(int node, int start, int end) {
        if(lazy[node] != 0) {
            tree[node] += lazy[node] * (end - start + 1);
            
            if(start != end) { // Not a leaf node
                lazy[2 * node] += lazy[node];
                lazy[2 * node + 1] += lazy[node];
            }
            
            lazy[node] = 0;
        }
    }
    
    void update_range_helper(int node, int start, int end, int l, int r, int val) {
        push(node, start, end);
        
        if(start > r || end < l) return;
        
        if(start >= l && end <= r) {
            lazy[node] += val;
            push(node, start, end);
            return;
        }
        
        int mid = (start + end) / 2;
        update_range_helper(2 * node, start, mid, l, r, val);
        update_range_helper(2 * node + 1, mid + 1, end, l, r, val);
        
        push(2 * node, start, mid);
        push(2 * node + 1, mid + 1, end);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
    
    long long query_helper(int node, int start, int end, int l, int r) {
        if(start > r || end < l) return 0;
        
        push(node, start, end);
        
        if(start >= l && end <= r) {
            return tree[node];
        }
        
        int mid = (start + end) / 2;
        long long left_sum = query_helper(2 * node, start, mid, l, r);
        long long right_sum = query_helper(2 * node + 1, mid + 1, end, l, r);
        return left_sum + right_sum;
    }
    
public:
    LazySegmentTree(int size) {
        n = size;
        tree.resize(4 * n, 0);
        lazy.resize(4 * n, 0);
    }
    
    // Range update - O(log n)
    void update_range(int l, int r, int val) {
        update_range_helper(1, 0, n - 1, l, r, val);
    }
    
    // Range query - O(log n)
    long long query(int l, int r) {
        return query_helper(1, 0, n - 1, l, r);
    }
};
```

---

## Fenwick Tree (Binary Indexed Tree)

### Definition
A data structure that can efficiently calculate prefix sums in O(log n) time and update values in O(log n) time. Also known as Binary Indexed Tree (BIT).

### Fenwick Tree Implementation
```cpp
class FenwickTree {
private:
    vector<int> tree;
    int n;
    
public:
    FenwickTree(int size) {
        n = size;
        tree.resize(n + 1, 0); // 1-indexed
    }
    
    FenwickTree(vector<int>& arr) {
        n = arr.size();
        tree.resize(n + 1, 0);
        
        for(int i = 0; i < n; i++) {
            update(i, arr[i]);
        }
    }
    
    // Update element at index i by adding delta - O(log n)
    void update(int i, int delta) {
        i++; // Convert to 1-indexed
        
        while(i <= n) {
            tree[i] += delta;
            i += i & (-i); // Add last set bit
        }
    }
    
    // Get prefix sum from 0 to i - O(log n)
    int prefix_sum(int i) {
        i++; // Convert to 1-indexed
        int sum = 0;
        
        while(i > 0) {
            sum += tree[i];
            i -= i & (-i); // Remove last set bit
        }
        
        return sum;
    }
    
    // Get range sum from l to r - O(log n)
    int range_sum(int l, int r) {
        return prefix_sum(r) - (l > 0 ? prefix_sum(l - 1) : 0);
    }
    
    // Set element at index i to val - O(log n)
    void set(int i, int val) {
        int current = range_sum(i, i);
        update(i, val - current);
    }
};

// 2D Fenwick Tree
class FenwickTree2D {
private:
    vector<vector<int>> tree;
    int rows, cols;
    
public:
    FenwickTree2D(int r, int c) : rows(r), cols(c) {
        tree.resize(r + 1, vector<int>(c + 1, 0));
    }
    
    // Update element at (r, c) by adding delta - O(log r * log c)
    void update(int r, int c, int delta) {
        r++; c++; // Convert to 1-indexed
        
        for(int i = r; i <= rows; i += i & (-i)) {
            for(int j = c; j <= cols; j += j & (-j)) {
                tree[i][j] += delta;
            }
        }
    }
    
    // Get prefix sum from (0,0) to (r,c) - O(log r * log c)
    int prefix_sum(int r, int c) {
        r++; c++; // Convert to 1-indexed
        int sum = 0;
        
        for(int i = r; i > 0; i -= i & (-i)) {
            for(int j = c; j > 0; j -= j & (-j)) {
                sum += tree[i][j];
            }
        }
        
        return sum;
    }
    
    // Get range sum from (r1,c1) to (r2,c2) - O(log r * log c)
    int range_sum(int r1, int c1, int r2, int c2) {
        return prefix_sum(r2, c2) 
             - (r1 > 0 ? prefix_sum(r1 - 1, c2) : 0)
             - (c1 > 0 ? prefix_sum(r2, c1 - 1) : 0)
             + (r1 > 0 && c1 > 0 ? prefix_sum(r1 - 1, c1 - 1) : 0);
    }
};

// Applications of Fenwick Tree

// Count inversions in array
int count_inversions(vector<int>& arr) {
    // Coordinate compression
    vector<int> sorted_arr = arr;
    sort(sorted_arr.begin(), sorted_arr.end());
    sorted_arr.erase(unique(sorted_arr.begin(), sorted_arr.end()), sorted_arr.end());
    
    FenwickTree ft(sorted_arr.size());
    int inversions = 0;
    
    for(int i = arr.size() - 1; i >= 0; i--) {
        int pos = lower_bound(sorted_arr.begin(), sorted_arr.end(), arr[i]) - sorted_arr.begin();
        inversions += ft.prefix_sum(pos - 1);
        ft.update(pos, 1);
    }
    
    return inversions;
}
```

---

## Advanced Tree Structures

### AVL Tree (Self-balancing BST)
```cpp
struct AVLNode {
    int val, height;
    AVLNode* left;
    AVLNode* right;
    
    AVLNode(int x) : val(x), height(1), left(nullptr), right(nullptr) {}
};

class AVLTree {
private:
    AVLNode* root;
    
    int get_height(AVLNode* node) {
        return node ? node->height : 0;
    }
    
    int get_balance(AVLNode* node) {
        return node ? get_height(node->left) - get_height(node->right) : 0;
    }
    
    void update_height(AVLNode* node) {
        if(node) {
            node->height = 1 + max(get_height(node->left), get_height(node->right));
        }
    }
    
    AVLNode* rotate_right(AVLNode* y) {
        AVLNode* x = y->left;
        AVLNode* T2 = x->right;
        
        x->right = y;
        y->left = T2;
        
        update_height(y);
        update_height(x);
        
        return x;
    }
    
    AVLNode* rotate_left(AVLNode* x) {
        AVLNode* y = x->right;
        AVLNode* T2 = y->left;
        
        y->left = x;
        x->right = T2;
        
        update_height(x);
        update_height(y);
        
        return y;
    }
    
    AVLNode* insert_helper(AVLNode* node, int val) {
        // Standard BST insertion
        if(!node) return new AVLNode(val);
        
        if(val < node->val) {
            node->left = insert_helper(node->left, val);
        } else if(val > node->val) {
            node->right = insert_helper(node->right, val);
        } else {
            return node; // Duplicate values not allowed
        }
        
        // Update height
        update_height(node);
        
        // Get balance factor
        int balance = get_balance(node);
        
        // Left Left Case
        if(balance > 1 && val < node->left->val) {
            return rotate_right(node);
        }
        
        // Right Right Case
        if(balance < -1 && val > node->right->val) {
            return rotate_left(node);
        }
        
        // Left Right Case
        if(balance > 1 && val > node->left->val) {
            node->left = rotate_left(node->left);
            return rotate_right(node);
        }
        
        // Right Left Case
        if(balance < -1 && val < node->right->val) {
            node->right = rotate_right(node->right);
            return rotate_left(node);
        }
        
        return node;
    }
    
public:
    AVLTree() : root(nullptr) {}
    
    void insert(int val) {
        root = insert_helper(root, val);
    }
    
    void inorder(AVLNode* node) {
        if(node) {
            inorder(node->left);
            cout << node->val << " ";
            inorder(node->right);
        }
    }
    
    void display() {
        inorder(root);
        cout << endl;
    }
};
```

This comprehensive guide now covers all the essential non-STL data structures including definitions, implementations, and practical applications. Each structure is explained with both theoretical concepts and working code examples that are commonly tested in technical interviews.
