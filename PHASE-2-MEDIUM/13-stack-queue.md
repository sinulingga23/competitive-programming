# Stack & Queue

> LIFO (Last In First Out) and FIFO (First In First Out) data structures.

---

## Concept Explanation

### Stack

**Stack** follows LIFO principle:
- `push()`: Add to top
- `pop()`: Remove from top
- `peek()`: View top
- `isEmpty()`: Check if empty

### Queue

**Queue** follows FIFO principle:
- `enqueue()`: Add to back
- `dequeue()`: Remove from front
- `peek()`: View front

### Monotonic Stack

A stack where elements are in monotonic (increasing/decreasing) order.

**Uses:**
- Next Greater/Smaller Element
- Largest Rectangle in Histogram
- Daily Temperatures

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Valid Parentheses | LeetCode | Easy | [Link](https://leetcode.com/problems/valid-parentheses/) |
| 2 | Daily Temperatures | LeetCode | Medium | [Link](https://leetcode.com/problems/daily-temperatures/) |
| 3 | Next Greater Element | LeetCode | Medium | [Link](https://leetcode.com/problems/next-greater-element-i/) |
| 4 | Min Stack | LeetCode | Medium | [Link](https://leetcode.com/problems/min-stack/) |
| 5 | Largest Rectangle in Histogram | LeetCode | Hard | [Link](https://leetcode.com/problems/largest-rectangle-in-histogram/) |
| 6 | Sliding Window Maximum | LeetCode | Hard | [Link](https://leetcode.com/problems/sliding-window-maximum/) |

---

## Problem Solutions

### 1. Valid Parentheses

**Go Solution:**
```go
func isValid(s string) bool {
    stack := []rune{}
    pairs := map[rune]rune{')': '(', ']': '[', '}': '{'}
    
    for _, c := range s {
        if c == '(' || c == '[' || c == '{' {
            stack = append(stack, c)
        } else {
            if len(stack) == 0 || stack[len(stack)-1] != pairs[c] {
                return false
            }
            stack = stack[:len(stack)-1]
        }
    }
    
    return len(stack) == 0
}
```

---

### 2. Daily Temperatures

**Description:** For each day, find days until warmer temperature.

**Example:**
```
Input: temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]
```

**Go Solution:**
```go
func dailyTemperatures(temperatures []int) []int {
    n := len(temperatures)
    result := make([]int, n)
    stack := []int{}  // Store indices
    
    for i := 0; i < n; i++ {
        for len(stack) > 0 && temperatures[i] > temperatures[stack[len(stack)-1]] {
            prev := stack[len(stack)-1]
            stack = stack[:len(stack)-1]
            result[prev] = i - prev
        }
        stack = append(stack, i)
    }
    
    return result
}
```

---

### 3. Next Greater Element

**Go Solution:**
```go
func nextGreaterElement(nums1 []int, nums2 []int) []int {
    // Build next greater map for nums2
    greater := make(map[int]int)
    stack := []int{}
    
    for i := len(nums2) - 1; i >= 0; i-- {
        for len(stack) > 0 && stack[len(stack)-1] <= nums2[i] {
            stack = stack[:len(stack)-1]
        }
        
        if len(stack) > 0 {
            greater[nums2[i]] = stack[len(stack)-1]
        } else {
            greater[nums2[i]] = -1
        }
        stack = append(stack, nums2[i])
    }
    
    // Get results for nums1
    result := make([]int, len(nums1))
    for i, num := range nums1 {
        result[i] = greater[num]
    }
    
    return result
}
```

---

### 4. Min Stack

**Description:** Stack with O(1) min operation.

**Go Solution:**
```go
type MinStack struct {
    stack []int
    min   []int
}

func Constructor() MinStack {
    return MinStack{
        stack: []int{},
        min:   []int{math.MaxInt64},
    }
}

func (this *MinStack) Push(val int) {
    this.stack = append(this.stack, val)
    if val < this.min[len(this.min)-1] {
        this.min = append(this.min, val)
    } else {
        this.min = append(this.min, this.min[len(this.min)-1])
    }
}

func (this *MinStack) Pop() {
    this.stack = this.stack[:len(this.stack)-1]
    this.min = this.min[:len(this.min)-1]
}

func (this *MinStack) Top() int {
    return this.stack[len(this.stack)-1]
}

func (this *MinStack) GetMin() int {
    return this.min[len(this.min)-1]
}
```

---

### 5. Largest Rectangle in Histogram

**Go Solution:**
```go
func largestRectangleArea(heights []int) int {
    stack := []int{}
    maxArea := 0
    
    for i := 0; i <= len(heights); i++ {
        h := 0
        if i < len(heights) {
            h = heights[i]
        }
        
        for len(stack) > 0 && h < heights[stack[len(stack)-1]] {
            height := heights[stack[len(stack)-1]]
            stack = stack[:len(stack)-1]
            
            width := i
            if len(stack) > 0 {
                width = i - stack[len(stack)-1] - 1
            }
            
            maxArea = max(maxArea, height*width)
        }
        stack = append(stack, i)
    }
    
    return maxArea
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

### 6. Sliding Window Maximum

**Go Solution:**
```go
func maxSlidingWindow(nums []int, k int) []int {
    if len(nums) == 0 {
        return []int{}
    }
    
    result := make([]int, 0, len(nums)-k+1)
    // Store indices
    deque := []int{}
    
    for i := 0; i < len(nums); i++ {
        // Remove indices out of window
        for len(deque) > 0 && deque[0] <= i-k {
            deque = deque[1:]
        }
        
        // Remove indices of smaller elements
        for len(deque) > 0 && nums[deque[len(deque)-1]] <= nums[i] {
            deque = deque[:len(deque)-1]
        }
        
        deque = append(deque, i)
        
        // Record max when window is full
        if i >= k-1 {
            result = append(result, nums[deque[0]])
        }
    }
    
    return result
}
```

---

## Key Takeaways

- [ ] Monotonic stack: decreasing for "next greater", increasing for "next smaller"
- [ ] For stack problems: think about "what should be on top"
- [ ] Queue for BFS: level-order traversal
- [ ] Deque for sliding window maximum

---

## Complexity Summary

| Operation | Stack | Queue | Deque |
|-----------|-------|-------|-------|
| Push/Enqueue | O(1) | O(1) | O(1) |
| Pop/Dequeue | O(1) | O(1) | O(1) |
| Peek | O(1) | O(1) | O(1) |

---

## Next Topics - Phase 3 (Hard)

This concludes Phase 2. Continue to Phase 3:

- [Advanced DP](./PHASE-3-HARD/14-advanced-dp.md)
- [Advanced Graphs](./PHASE-3-HARD/15-advanced-graphs.md)
