# Time Complexity & Space Complexity

> Understanding algorithmic efficiency is the foundation of competitive programming.

---

## Concept Explanation

### What is Time Complexity?

Time complexity measures how the execution time of an algorithm grows as input size increases. It helps us compare algorithms without running them.

### Big-O Notation

| Notation | Name | Example |
|----------|------|---------|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Simple loop |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Nested loops |
| O(2^n) | Exponential | Recursive Fibonacci |
| O(n!) | Factorial | Permutations |

### Space Complexity

Space complexity measures memory usage relative to input size:
- **O(1)**: Constant extra space
- **O(n)**: Linear extra space (e.g., creating new array)

### Why It Matters

1. **Interview requirement**: Companies expect you to analyze complexity
2. **Performance**: O(n²) vs O(n log n) can mean seconds vs hours
3. **Scalability**: Your code must work on large inputs

---

## Common Patterns & Their Complexities

### Array Operations

| Operation | Time | Space |
|-----------|------|-------|
| Access by index | O(1) | - |
| Search | O(n) | - |
| Insert at end | O(1) amortized | - |
| Insert at beginning | O(n) | - |
| Remove from end | O(1) | - |

### Hash Table Operations

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Search | O(1) | O(n) |

### Tree Operations

| Operation | Time |
|-----------|------|
| Search (BST) | O(log n) average |
| Insert (BST) | O(log n) average |
| Traversal | O(n) |

---

## How to Analyze Code

### Step-by-Step Process

1. **Identify the input size** (n)
2. **Find the basic operations** (comparisons, assignments)
3. **Count nested loops**
4. **Look for recursive patterns**
5. **Apply Big-O rules**

### Example Analysis

```c
// C Example
int sum = 0;                    // O(1)
for (int i = 0; i < n; i++) {   // O(n)
    sum += arr[i];              // O(1) per iteration
}
// Total: O(n)
```

```go
// Go Example
sum := 0                        // O(1)
for i := 0; i < n; i++ {       // O(n)
    sum += arr[i]               // O(1) per iteration
}
// Total: O(n)
```

### Big-O Rules

1. **Drop constants**: O(2n) → O(n)
2. **Drop lower terms**: O(n² + n) → O(n²)
3. **Different inputs = different variables**: O(n + m)
4. **Amortized analysis**: O(1) amortized

---

## Practice Problems

### Time/Space Analysis

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Running Time of Algorithms | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/running-time-of-algorithms/problem) |
| 2 | Big Sorting | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/big-sorting/problem) |
| 3 | Complexity Analysis | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/complexity-analysis-challenge/problem) |

---

## Key Takeaways

- [ ] O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2^n) < O(n!)
- [ ] Always analyze the worst-case complexity
- [ ] Consider space complexity, especially for large inputs
- [ ] Amortized analysis is used for operations that are usually O(1) but occasionally O(n)
- [ ] Know complexity of built-in operations in your language

---

## Next Topic

Continue to: [Arrays & Strings](./02-arrays-strings.md)
