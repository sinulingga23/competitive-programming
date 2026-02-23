# Dynamic Programming Basics

> Optimize recursive algorithms by storing computed results.

---

## Concept Explanation

### What is Dynamic Programming?

**Dynamic Programming (DP)** is an optimization technique that:
1. Breaks problem into overlapping subproblems
2. Stores solutions to subproblems
3. Reuses stored solutions instead of recomputing

### When to Use DP

- **Optimal Substructure**: Solution can be built from subproblem solutions
- **Overlapping Subproblems**: Same subproblems solved multiple times

### DP Approaches

1. **Top-Down (Memoization)**: Recursive + cache
2. **Bottom-Up (Tabulation)**: Iterative + table

---

## Common DP Patterns

| Pattern | Problems |
|---------|----------|
| 1D DP | Climbing Stairs, House Robber |
| 2D DP | Grid paths, Edit Distance |
| Partition DP | Word Break, Partition Equal Subset |
| Interval DP | Matrix Chain Multiplication |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Climbing Stairs | LeetCode | Easy | [Link](https://leetcode.com/problems/climbing-stairs/) |
| 2 | House Robber | LeetCode | Medium | [Link](https://leetcode.com/problems/house-robber/) |
| 3 | Best Time to Buy and Sell Stock | LeetCode | Easy | [Link](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 4 | Coin Change | LeetCode | Medium | [Link](https://leetcode.com/problems/coin-change/) |
| 5 | Longest Increasing Subsequence | LeetCode | Medium | [Link](https://leetcode.com/problems/longest-increasing-subsequence/) |
| 6 | Edit Distance | LeetCode | Hard | [Link](https://leetcode.com/problems/edit-distance/) |
| 7 | Combination Sum IV | LeetCode | Medium | [Link](https://leetcode.com/problems/combination-sum-iv/) |
| 8 | Partition Equal Subset Sum | LeetCode | Medium | [Link](https://leetcode.com/problems/partition-equal-subset-sum/) |
| 9 | Target Sum | LeetCode | Medium | [Link](https://leetcode.com/problems/target-sum/) |
| 10 | House Robber II | LeetCode | Medium | [Link](https://leetcode.com/problems/house-robber-ii/) |

---

## Problem Solutions

### 1. Climbing Stairs

**Description:** Count ways to reach top with 1 or 2 steps.

**Example:**
```
Input: n = 3
Output: 3
Explanation: 1+1+1, 1+2, 2+1
```

**C Solution:**
```c
int climbStairs(int n) {
    if (n <= 2) return n;
    
    int dp[n + 1];
    dp[1] = 1;
    dp[2] = 2;
    
    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }
    
    return dp[n];
}

// Space optimized
int climbStairsOptimized(int n) {
    if (n <= 2) return n;
    
    int prev2 = 1, prev1 = 2;
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

**Go Solution:**
```go
func climbStairs(n int) int {
    if n <= 2 {
        return n
    }
    
    prev2, prev1 := 1, 2
    for i := 3; i <= n; i++ {
        curr := prev1 + prev2
        prev2 = prev1
        prev1 = curr
    }
    return prev1
}
```

---

### 2. House Robber

**Description:** Max money without robbing adjacent houses.

**Example:**
```
Input: nums = [1,2,3,1]
Output: 4
Explanation: Rob house 0 (1) and house 2 (3) = 4
```

**Go Solution:**
```go
func rob(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    if len(nums) == 1 {
        return nums[0]
    }
    
    // dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    prev2, prev1 := 0, nums[0]
    
    for i := 1; i < len(nums); i++ {
        curr := max(prev1, prev2+nums[i])
        prev2 = prev1
        prev1 = curr
    }
    
    return prev1
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

### 3. Coin Change

**Description:** Minimum coins to make amount.

**Example:**
```
Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
```

**Go Solution:**
```go
func coinChange(coins []int, amount int) int {
    dp := make([]int, amount+1)
    for i := range dp {
        dp[i] = amount + 1  // Initialize with large value
    }
    dp[0] = 0
    
    for i := 1; i <= amount; i++ {
        for _, coin := range coins {
            if coin <= i {
                dp[i] = min(dp[i], dp[i-coin]+1)
            }
        }
    }
    
    if dp[amount] > amount {
        return -1
    }
    return dp[amount]
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

### 4. Longest Increasing Subsequence

**Description:** Find length of longest increasing subsequence.

**Example:**
```
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: [2,3,7,101] or [2,3,7,18]
```

**Go Solution:**
```go
// O(n²) DP solution
func lengthOfLIS(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    
    dp := make([]int, len(nums))
    for i := range dp {
        dp[i] = 1
    }
    
    maxLen := 1
    for i := 1; i < len(nums); i++ {
        for j := 0; j < i; j++ {
            if nums[j] < nums[i] {
                dp[i] = max(dp[i], dp[j]+1)
            }
        }
        maxLen = max(maxLen, dp[i])
    }
    
    return maxLen
}

// O(n log n) Binary Search solution
func lengthOfLISOptimized(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    
    tail := make([]int, 0)
    
    for _, num := range nums {
        pos := lowerBound(tail, num)
        if pos == len(tail) {
            tail = append(tail, num)
        } else {
            tail[pos] = num
        }
    }
    
    return len(tail)
}

func lowerBound(arr []int, target int) int {
    lo, hi := 0, len(arr)
    for lo < hi {
        mid := lo + (hi-lo)/2
        if arr[mid] < target {
            lo = mid + 1
        } else {
            hi = mid
        }
    }
    return lo
}
```

---

### 5. Edit Distance

**Description:** Minimum operations to convert word1 to word2.

**Operations:** Insert, Delete, Replace

**Example:**
```
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace 'h' with 'r')
             rrose -> rose (delete 'r')
             rose -> ros (delete 'e')
```

**Go Solution:**
```go
func minDistance(word1 string, word2 string) int {
    m, n := len(word1), len(word2)
    dp := make([][]int, m+1)
    for i := range dp {
        dp[i] = make([]int, n+1)
    }
    
    // Base cases
    for i := 0; i <= m; i++ {
        dp[i][0] = i
    }
    for j := 0; j <= n; j++ {
        dp[0][j] = j
    }
    
    // Fill DP table
    for i := 1; i <= m; i++ {
        for j := 1; j <= n; j++ {
            if word1[i-1] == word2[j-1] {
                dp[i][j] = dp[i-1][j-1]
            } else {
                dp[i][j] = 1 + min(dp[i-1][j], min(dp[i][j-1], dp[i-1][j-1]))
            }
        }
    }
    
    return dp[m][n]
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

### 6. Combination Sum IV

**Description:** Count number of combinations that sum to target.

**Go Solution:**
```go
func combinationSum4(nums []int, target int) int {
    dp := make([]int, target+1)
    dp[0] = 1
    
    for i := 1; i <= target; i++ {
        for _, num := range nums {
            if num <= i {
                dp[i] += dp[i-num]
            }
        }
    }
    
    return dp[target]
}
```

---

### 7. Partition Equal Subset Sum

**Description:** Can array be partitioned into two subsets with equal sum?

**Go Solution:**
```go
func canPartition(nums []int) bool {
    sum := 0
    for _, num := range nums {
        sum += num
    }
    
    if sum%2 != 0 {
        return false
    }
    
    target := sum / 2
    dp := make([]bool, target+1)
    dp[0] = true
    
    for _, num := range nums {
        for j := target; j >= num; j-- {
            dp[j] = dp[j] || dp[j-num]
        }
    }
    
    return dp[target]
}
```

---

## Key Takeaways

- [ ] Identify: Optimal substructure + overlapping subproblems
- [ ] Start with recursion, add memoization
- [ ] Convert to bottom-up for space efficiency
- [ ] Space optimization: Keep only needed states
- [ ] Common transitions: dp[i] = dp[i-1] + dp[i-2]

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Top-Down | O(n) | O(n) |
| Bottom-Up | O(n) | O(n) |
| Optimized | O(n) | O(1) |

---

## Next Topic

Continue to: [Binary Search](./11-binary-search.md)
