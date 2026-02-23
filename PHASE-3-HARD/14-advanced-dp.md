# Advanced Dynamic Programming

> Complex DP patterns: bitmask, digit, tree DP, and optimization techniques.

---

## Concept Explanation

### Types of Advanced DP

1. **Bitmask DP**: Use bitmask as state (2^n states)
2. **Digit DP**: Count numbers with certain properties
3. **Tree DP**: DP on tree structures
4. **DP Optimization**: Divide & Conquer, Monotonic Queue

### When to Use

| Type | Use Case |
|------|----------|
| Bitmask | Subset selection, traveling salesman |
| Digit | Numbers with constraints |
| Tree | Tree path problems |
| Interval | Matrix chain, palindrome |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Number of Ways to Wear Different Hats | LeetCode | Hard | [Link](https://leetcode.com/problems/number-of-ways-to-wear-different-hats/) |
| 2 | Shortest Path Visiting All Nodes | LeetCode | Hard | [Link](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) |
| 3 | Count Numbers with Unique Digits | LeetCode | Medium | [Link](https://leetcode.com/problems/count-numbers-with-unique-digits/) |
| 4 | House Robber III | LeetCode | Medium | [Link](https://leetcode.com/problems/house-robber-iii/) |
| 5 | Strange Printer | LeetCode | Hard | [Link](https://leetcode.com/problems/strange-printer/) |
| 6 | Minimum Difficulty of Job Schedule | LeetCode | Hard | [Link](https://leetcode.com/problems/minimum-difficulty-of-a-job-schedule/) |
| 7 | Video Stitching | LeetCode | Medium | [Link](https://leetcode.com/problems/video-stitching/) |
| 8 | Minimum Number of Refueling Stops | LeetCode | Hard | [Link](https://leetcode.com/problems/minimum-number-of-refueling-stops/) |

---

## Problem Solutions

### 1. Number of Ways to Wear Different Hats

**Description:** Each person can wear one hat, each hat to one person.

**Go Solution:**
```go
func numberWays(hats [][]int) int {
    n := len(hats)
    const MOD = 1e9 + 7
    
    // Build hat to people mapping
    hatToPeople := make([][]int, 41)
    for i := 0; i < n; i++ {
        for _, h := range hats[i] {
            hatToPeople[h] = append(hatToPeople[h], i)
        }
    }
    
    // dp[hat][mask] = ways
    dp := make([][]int, 41)
    for i := range dp {
        dp[i] = make([]int, 1<<n)
    }
    dp[0][0] = 1
    
    for hat := 1; hat <= 40; hat++ {
        for mask := 0; mask < 1<<n; mask++ {
            dp[hat][mask] = dp[hat-1][mask]  // Skip this hat
            
            // Assign this hat to someone
            for _, person := range hatToPeople[hat] {
                if mask&(1<<person) == 0 {
                    dp[hat][mask|1<<person] = (dp[hat][mask|1<<person] + dp[hat-1][mask]) % MOD
                }
            }
        }
    }
    
    return dp[40][(1<<n)-1]
}
```

---

### 2. Shortest Path Visiting All Nodes

**Description:** Find shortest path visiting all nodes in graph.

**Go Solution:**
```go
func shortestPathLength(graph [][]int) int {
    n := len(graph)
    target := (1 << n) - 1
    
    // BFS with state (node, visitedMask)
    queue := [][2]int{}
    visited := make([][]bool, n)
    
    for i := 0; i < n; i++ {
        visited[i] = make([]bool, 1<<n)
        mask := 1 << i
        queue = append(queue, [2]int{i, mask})
        visited[i][mask] = true
    }
    
    steps := 0
    
    for len(queue) > 0 {
        size := len(queue)
        for i := 0; i < size; i++ {
            state := queue[0]
            queue = queue[1:]
            
            node, mask := state[0], state[1]
            
            if mask == target {
                return steps
            }
            
            for _, next := range graph[node] {
                nextMask := mask | (1 << next)
                if !visited[next][nextMask] {
                    visited[next][nextMask] = true
                    queue = append(queue, [2]int{next, nextMask})
                }
            }
        }
        steps++
    }
    
    return steps
}
```

---

### 3. Count Numbers with Unique Digits

**Description:** Count numbers with all unique digits.

**Go Solution:**
```go
func countNumbersWithUniqueDigits(n int) int {
    if n == 0 {
        return 1
    }
    
    result := 10  // n=1
    
    for i := 2; i <= n; i++ {
        // For position i:
        // First digit: 9 (1-9)
        // Remaining: 9 * 9 * 8 * ...
        curr := 9
        for j := 0; j < i-1; j++ {
            curr *= (9 - j)
        }
        result += curr
    }
    
    return result
}
```

---

### 4. House Robber III

**Description:** Rob houses in binary tree (no adjacent).

**Go Solution:**
```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func rob(root *TreeNode) int {
    result := robHelper(root)
    return max(result[0], result[1])
}

func robHelper(node *TreeNode) [2]int {
    if node == nil {
        return [2]int{0, 0}
    }
    
    left := robHelper(node.Left)
    right := robHelper(node.Right)
    
    // [not rob, rob]
    notRob := max(left[0], left[1]) + max(right[0], right[1])
    rob := node.Val + left[0] + right[0]
    
    return [2]int{notRob, rob}
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

### 5. Strange Printer

**Description:** Minimum turns for strange printer.

**Go Solution:**
```go
func strangePrinter(s string) int {
    n := len(s)
    if n == 0 {
        return 0
    }
    
    // Remove consecutive duplicates
    chars := []byte{}
    for i := 0; i < n; i++ {
        if i == 0 || s[i] != s[i-1] {
            chars = append(chars, s[i])
        }
    }
    n = len(chars)
    
    dp := make([][]int, n)
    for i := range dp {
        dp[i] = make([]int, n)
    }
    
    // Initialize: print single char = 1 turn
    for i := 0; i < n; i++ {
        dp[i][i] = 1
    }
    
    // Fill DP table
    for length := 2; length <= n; length++ {
        for i := 0; i+length <= n; i++ {
            j := i + length - 1
            
            dp[i][j] = dp[i][j-1] + 1
            
            for k := i; k < j; k++ {
                if chars[k] == chars[j] {
                    dp[i][j] = min(dp[i][j], dp[i][k]+dp[k+1][j-1])
                }
            }
        }
    }
    
    return dp[0][n-1]
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

## Key Takeaways

- [ ] Bitmask DP: State space 2^n, use BFS or DP
- [ ] Digit DP: Build number digit by digit
- [ ] Tree DP: Post-order traversal, two states
- [ ] Intervals DP: dp[i][j] = min(dp[i][k] + dp[k][j])

---

## Complexity Summary

| DP Type | States | Time |
|---------|--------|------|
| Bitmask | 2^n | O(n * 2^n) |
| Digit | 10 * n | O(n * 10) |
| Tree | O(n) | O(n) |

---

## Next Topic

Continue to: [Advanced Graphs](./15-advanced-graphs.md)
