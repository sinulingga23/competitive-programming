# Trees

> Hierarchical data structure with nodes connected by edges.

---

## Concept Explanation

### What is a Tree?

A **tree** is a hierarchical structure consisting of:
- **Root**: Top node
- **Parent/Child**: Nodes connected by edges
- **Leaf**: Node without children
- **Height**: Longest path from root to leaf
- **Depth**: Distance from root to node

### Types of Trees

1. **Binary Tree**: Each node has at most 2 children
2. **Binary Search Tree (BST)**: Left < root < Right
3. **AVL Tree**: Self-balancing BST
4. **Trie**: Prefix tree for strings
5. **Heap**: Complete binary tree (min-heap/max-heap)

---

## Tree Traversals

| Method | Order | Use Case |
|--------|-------|----------|
| **Inorder** | Left-Root-Right | BST (sorted) |
| **Preorder** | Root-Left-Right | Copy tree |
| **Postorder** | Left-Right-Root | Delete tree |
| **Level Order** | BFS | Level by level |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Maximum Depth of Binary Tree | LeetCode | Easy | [Link](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| 2 | Same Tree | LeetCode | Easy | [Link](https://leetcode.com/problems/same-tree/) |
| 3 | Invert Binary Tree | LeetCode | Easy | [Link](https://leetcode.com/problems/invert-binary-tree/) |
| 4 | Validate BST | LeetCode | Medium | [Link](https://leetcode.com/problems/validate-binary-search-tree/) |
| 5 | Level Order Traversal | LeetCode | Medium | [Link](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| 6 | Lowest Common Ancestor | LeetCode | Medium | [Link](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) |
| 7 | Binary Tree Max Path Sum | LeetCode | Hard | [Link](https://leetcode.com/problems/binary-tree-maximum-path-sum/) |
| 8 | Serialize/Deserialize BST | LeetCode | Medium | [Link](https://leetcode.com/problems/serialize-and-deserialize-bst/) |
| 9 | Kth Smallest in BST | LeetCode | Medium | [Link](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |
| 10 | Word Search II | LeetCode | Hard | [Link](https://leetcode.com/problems/word-search-ii/) |

---

## Problem Solutions

### 1. Maximum Depth of Binary Tree

**Description:** Find maximum depth (height) of binary tree.

**Example:**
```
Input: [3,9,20,null,null,15,7]
Output: 3
```

**C Solution:**
```c
struct TreeNode {
    int val;
    struct TreeNode* left;
    struct TreeNode* right;
};

int maxDepth(struct TreeNode* root) {
    if (root == NULL) {
        return 0;
    }
    
    int leftDepth = maxDepth(root->left);
    int rightDepth = maxDepth(root->right);
    
    return 1 + (leftDepth > rightDepth ? leftDepth : rightDepth);
}
```

**Go Solution:**
```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func maxDepth(root *TreeNode) int {
    if root == nil {
        return 0
    }
    
    leftDepth := maxDepth(root.Left)
    rightDepth := maxDepth(root.Right)
    
    if leftDepth > rightDepth {
        return leftDepth + 1
    }
    return rightDepth + 1
}
```

---

### 2. Validate Binary Search Tree

**Description:** Check if tree is valid BST.

**Algorithm:** Use min/max bounds for each subtree.

**Go Solution:**
```go
func isValidBST(root *TreeNode) bool {
    return validate(root, math.MinInt64, math.MaxInt64)
}

func validate(node *TreeNode, min, max int) bool {
    if node == nil {
        return true
    }
    
    if node.Val <= min || node.Val >= max {
        return false
    }
    
    return validate(node.Left, min, node.Val) && 
           validate(node.Right, node.Val, max)
}
```

---

### 3. Level Order Traversal

**Description:** Return level-by-level node values.

**Example:**
```
Input: [3,9,20,null,null,15,7]
Output: [[3],[9,20],[15,7]]
```

**Go Solution:**
```go
func levelOrder(root *TreeNode) [][]int {
    if root == nil {
        return nil
    }
    
    result := [][]int{}
    queue := []*TreeNode{root}
    
    for len(queue) > 0 {
        levelSize := len(queue)
        level := make([]int, levelSize)
        
        for i := 0; i < levelSize; i++ {
            node := queue[0]
            queue = queue[1:]
            
            level[i] = node.Val
            
            if node.Left != nil {
                queue = append(queue, node.Left)
            }
            if node.Right != nil {
                queue = append(queue, node.Right)
            }
        }
        result = append(result, level)
    }
    
    return result
}
```

---

### 4. Lowest Common Ancestor

**Description:** Find lowest common ancestor of two nodes.

**Go Solution:**
```go
func lowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
    if root == nil {
        return nil
    }
    
    if root == p || root == q {
        return root
    }
    
    left := lowestCommonAncestor(root.Left, p, q)
    right := lowestCommonAncestor(root.Right, p, q)
    
    if left != nil && right != nil {
        return root
    }
    
    if left != nil {
        return left
    }
    return right
}
```

---

### 5. Binary Tree Max Path Sum

**Description:** Find maximum path sum (any node to any node).

**Example:**
```
Input: [-10,9,20,null,null,15,7]
Output: 42
Explanation: Path 15->20->7 = 42
```

**Go Solution:**
```go
func maxPathSum(root *TreeNode) int {
    maxSum := math.MinInt64
    
    func dfs(node *TreeNode) int {
        if node == nil {
            return 0
        }
        
        left := max(0, dfs(node.Left))
        right := max(0, dfs(node.Right))
        
        maxSum = max(maxSum, left+right+node.Val)
        
        return max(left, right) + node.Val
    }
    
    dfs(root)
    return maxSum
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

### 6. Kth Smallest in BST

**Description:** Find kth smallest element in BST.

**Go Solution:**
```go
func kthSmallest(root *TreeNode, k int) int {
    count := 0
    result := 0
    
    var inorder func(node *TreeNode)
    inorder = func(node *TreeNode) {
        if node == nil {
            return
        }
        
        inorder(node.Left)
        count++
        if count == k {
            result = node.Val
            return
        }
        inorder(node.Right)
    }
    
    inorder(root)
    return result
}
```

---

### 7. Word Search II (Trie + DFS)

**Description:** Find all words from list in 2D grid.

**Go Solution:**
```go
type TrieNode struct {
    children map[rune]*TrieNode
    word     string
}

func findWords(board [][]byte, words []string) []string {
    // Build Trie
    root := &TrieNode{children: make(map[rune]*TrieNode)}
    for _, word := range words {
        node := root
        for _, c := range word {
            if _, ok := node.children[c]; !ok {
                node.children[c] = &TrieNode{children: make(map[rune]*TrieNode)}
            }
            node = node.children[c]
        }
        node.word = word
    }
    
    result := []string{}
    rows, cols := len(board), len(board[0])
    
    var dfs func(r, c int, node *TrieNode)
    dfs = func(r, c int, node *TrieNode) {
        if r < 0 || r >= rows || c < 0 || c >= cols {
            return
        }
        
        char := rune(board[r][c])
        if nextNode, ok := node.children[char]; ok {
            if nextNode.word != "" {
                result = append(result, nextNode.word)
                nextNode.word = ""  // Avoid duplicates
            }
            
            board[r][c] = '#'  // Mark visited
            dfs(r+1, c, nextNode)
            dfs(r-1, c, nextNode)
            dfs(r, c+1, nextNode)
            dfs(r, c-1, nextNode)
            board[r][c] = byte(char)  // Restore
        }
    }
    
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            dfs(r, c, root)
        }
    }
    
    return result
}
```

---

## Key Takeaways

- [ ] DFS for depth-related problems
- [ ] BFS for level-order problems
- [ ] BST validation: use min/max bounds
- [ ] LCA: check left, right, and current
- [ ] Trie for prefix/word search problems

---

## Complexity Summary

| Operation | BST | Array |
|-----------|-----|-------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

---

## Next Topic

Continue to: [Graphs](./09-graphs.md)
