# Greedy Algorithms

> Make locally optimal choices at each step hoping for global optimum.

---

## Concept Explanation

### What is Greedy?

**Greedy** algorithms make the best immediate choice without considering future consequences.

### When Greedy Works

- **Greedy Choice Property**: Local optimal leads to global optimal
- **Optimal Substructure**: Problem has optimal subproblems

### When Greedy Fails

- When local optimum ≠ global optimum
- Always verify with counterexamples

---

## Common Greedy Patterns

| Pattern | Problems |
|---------|----------|
| Activity Selection | Meeting Rooms |
| Fractional Knapsack | Fractional Knapsack |
| Huffman Coding | Priority Queue |
| Minimum Spanning Tree | Kruskal/Prim |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Assign Cookies | LeetCode | Easy | [Link](https://leetcode.com/problems/assign-cookies/) |
| 2 | Non-overlapping Intervals | LeetCode | Medium | [Link](https://leetcode.com/problems/non-overlapping-intervals/) |
| 3 | Minimum Number of Arrows | LeetCode | Medium | [Link](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) |
| 4 | Queue Reconstruction by Height | LeetCode | Medium | [Link](https://leetcode.com/problems/queue-reconstruction-by-height/) |
| 5 | Best Time to Buy and Sell Stock II | LeetCode | Medium | [Link](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) |
| 6 | Jump Game | LeetCode | Medium | [Link](https://leetcode.com/problems/jump-game/) |

---

## Problem Solutions

### 1. Assign Cookies

**Description:** Satisfy children with greedy/size cookies.

**Example:**
```
Input: g = [1,2,3], s = [1,1]
Output: 1
```

**Go Solution:**
```go
func findContentChildren(g, s []int) int {
    sort.Ints(g)
    sort.Ints(s)
    
    i, j := 0, 0
    count := 0
    
    for i < len(g) && j < len(s) {
        if s[j] >= g[i] {
            count++
            i++
            j++
        } else {
            j++
        }
    }
    
    return count
}
```

---

### 2. Non-overlapping Intervals

**Description:** Minimum intervals to remove to make non-overlapping.

**Example:**
```
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: Remove [1,3] to keep [1,2],[2,3],[3,4]
```

**Go Solution:**
```go
func eraseOverlapIntervals(intervals [][]int) int {
    if len(intervals) == 0 {
        return 0
    }
    
    sort.Slice(intervals, func(i, j int) bool {
        return intervals[i][1] < intervals[j][1]
    })
    
    end := intervals[0][1]
    count := 1
    
    for i := 1; i < len(intervals); i++ {
        if intervals[i][0] >= end {
            count++
            end = intervals[i][1]
        }
    }
    
    return len(intervals) - count
}
```

---

### 3. Minimum Number of Arrows

**Description:** Burst all balloons with minimum arrows.

**Example:**
```
Input: points = [[10,16],[2,8],[1,6],[7,12]]
Output: 2
Explanation: One arrow at x=6, another at x=11
```

**Go Solution:**
```go
func findMinArrowShots(points [][]int) int {
    if len(points) == 0 {
        return 0
    }
    
    sort.Slice(points, func(i, j int) bool {
        return points[i][1] < points[j][1]
    })
    
    arrows := 1
    end := points[0][1]
    
    for i := 1; i < len(points); i++ {
        if points[i][0] > end {
            arrows++
            end = points[i][1]
        }
    }
    
    return arrows
}
```

---

### 4. Queue Reconstruction by Height

**Description:** Reconstruct queue by height and people in front.

**Example:**
```
Input: people = [[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]
Output: [[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]
```

**Go Solution:**
```go
func reconstructQueue(people [][]int) [][]int {
    // Sort by height descending, then by k ascending
    sort.Slice(people, func(i, j int) bool {
        if people[i][0] == people[j][0] {
            return people[i][1] < people[j][1]
        }
        return people[i][0] > people[j][0]
    })
    
    result := make([][]int, 0, len(people))
    
    for _, p := range people {
        idx := p[1]
        // Insert at position idx
        result = append(result, []int{})
        copy(result[idx+1:], result[idx:])
        result[idx] = p
    }
    
    return result
}
```

---

### 5. Best Time to Buy and Sell Stock II

**Description:** Maximum profit with unlimited transactions.

**Go Solution:**
```go
func maxProfit(prices []int) int {
    profit := 0
    
    for i := 1; i < len(prices); i++ {
        if prices[i] > prices[i-1] {
            profit += prices[i] - prices[i-1]
        }
    }
    
    return profit
}
```

---

### 6. Jump Game

**Description:** Can we reach the last index?

**Go Solution:**
```go
func canJump(nums []int) bool {
    maxReach := 0
    
    for i := 0; i < len(nums); i++ {
        if i > maxReach {
            return false
        }
        maxReach = max(maxReach, i+nums[i])
    }
    
    return true
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

## Key Takeaways

- [ ] Sort before greedy when needed
- [ ] For intervals: sort by end time
- [ ] For queues: sort by height descending
- [ ] Always verify greedy works with examples

---

## Complexity Summary

| Problem Type | Time | Space |
|--------------|------|-------|
| Activity Selection | O(n log n) | O(1) |
| Sorting | O(n log n) | O(n) |

---

## Next Topic

Continue to: [Stack & Queue](./13-stack-queue.md)
