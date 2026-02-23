# Backtracking

> Explore all possibilities by trying and undoing choices.

---

## Concept Explanation

### What is Backtracking?

**Backtracking** explores all possibilities by:
1. Making a choice
2. Recursively exploring
3. Undoing the choice (backtrack)

### When to Use

- Generate all combinations/permutations
- Solve constraint satisfaction problems
- Sudoku, N-Queens, Word Search

### Template

```go
func backtrack(nums []int) {
    // Base case
    if condition met {
        add to result
        return
    }
    
    for each choice {
        // Make choice
        backtrack(nums)
        // Undo choice (backtrack)
    }
}
```

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Subsets | LeetCode | Medium | [Link](https://leetcode.com/problems/subsets/) |
| 2 | Subsets II | LeetCode | Medium | [Link](https://leetcode.com/problems/subsets-ii/) |
| 3 | Permutations | LeetCode | Medium | [Link](https://leetcode.com/problems/permutations/) |
| 4 | Permutations II | LeetCode | Medium | [Link](https://leetcode.com/problems/permutations-ii/) |
| 5 | Combination Sum | LeetCode | Medium | [Link](https://leetcode.com/problems/combination-sum/) |
| 6 | N-Queens | LeetCode | Hard | [Link](https://leetcode.com/problems/n-queens/) |

---

## Problem Solutions

### 1. Subsets

**Description:** Generate all subsets of a set.

**Go Solution:**
```go
func subsets(nums []int) [][]int {
    result := [][]int{}
    path := []int{}
    
    var backtrack func(start int)
    backtrack = func(start int) {
        // Copy path to result
        subset := make([]int, len(path))
        copy(subset, path)
        result = append(result, subset)
        
        for i := start; i < len(nums); i++ {
            path = append(path, nums[i])
            backtrack(i + 1)
            path = path[:len(path)-1]
        }
    }
    
    backtrack(0)
    return result
}
```

---

### 2. Subsets II (with duplicates)

**Go Solution:**
```go
func subsetsWithDup(nums []int) [][]int {
    sort.Ints(nums)
    result := [][]int{}
    path := []int{}
    
    var backtrack func(start int)
    backtrack = func(start int) {
        subset := make([]int, len(path))
        copy(subset, path)
        result = append(result, subset)
        
        for i := start; i < len(nums); i++ {
            // Skip duplicates
            if i > start && nums[i] == nums[i-1] {
                continue
            }
            
            path = append(path, nums[i])
            backtrack(i + 1)
            path = path[:len(path)-1]
        }
    }
    
    backtrack(0)
    return result
}
```

---

### 3. Permutations

**Description:** Generate all permutations.

**Go Solution:**
```go
func permute(nums []int) [][]int {
    result := [][]int{}
    used := make([]bool, len(nums))
    path := []int{}
    
    var backtrack func()
    backtrack = func() {
        if len(path) == len(nums) {
            permutation := make([]int, len(path))
            copy(permutation, path)
            result = append(result, permutation)
            return
        }
        
        for i := 0; i < len(nums); i++ {
            if used[i] {
                continue
            }
            
            used[i] = true
            path = append(path, nums[i])
            backtrack()
            path = path[:len(path)-1]
            used[i] = false
        }
    }
    
    backtrack()
    return result
}
```

---

### 4. Permutations II (with duplicates)

**Go Solution:**
```go
func permuteUnique(nums []int) [][]int {
    sort.Ints(nums)
    result := [][]int{}
    used := make([]bool, len(nums))
    path := []int{}
    
    var backtrack func()
    backtrack = func() {
        if len(path) == len(nums) {
            permutation := make([]int, len(path))
            copy(permutation, path)
            result = append(result, permutation)
            return
        }
        
        for i := 0; i < len(nums); i++ {
            if used[i] {
                continue
            }
            
            // Skip duplicates at same level
            if i > 0 && nums[i] == nums[i-1] && !used[i-1] {
                continue
            }
            
            used[i] = true
            path = append(path, nums[i])
            backtrack()
            path = path[:len(path)-1]
            used[i] = false
        }
    }
    
    backtrack()
    return result
}
```

---

### 5. Combination Sum

**Description:** Find all combinations that sum to target.

**Go Solution:**
```go
func combinationSum(candidates []int, target int) [][]int {
    result := [][]int{}
    path := []int{}
    
    var backtrack func(start, remaining int)
    backtrack = func(start, remaining int) {
        if remaining == 0 {
            combination := make([]int, len(path))
            copy(combination, path)
            result = append(result, combination)
            return
        }
        
        if remaining < 0 {
            return
        }
        
        for i := start; i < len(candidates); i++ {
            path = append(path, candidates[i])
            backtrack(i, remaining-candidates[i])
            path = path[:len(path)-1]
        }
    }
    
    backtrack(0, target)
    return result
}
```

---

### 6. N-Queens

**Description:** Place N queens on NxN board without attacks.

**Go Solution:**
```go
func solveNQueens(n int) [][]string {
    result := [][]string{}
    col := make([]bool, n)
    diag1 := make([]bool, 2*n)  // row + col
    diag2 := make([]bool, 2*n)  // row - col + n
    board := make([]string, n)
    
    var solve func(row int)
    solve = func(row int) {
        if row == n {
            // Copy board
            boardCopy := make([]string, n)
            copy(boardCopy, board)
            result = append(result, boardCopy)
            return
        }
        
        for c := 0; c < n; c++ {
            d1 := row + c
            d2 := row - c + n
            
            if col[c] || diag1[d1] || diag2[d2] {
                continue
            }
            
            // Place queen
            bytes := make([]byte, n)
            for i := range bytes {
                bytes[i] = '.'
            }
            bytes[c] = 'Q'
            board[row] = string(bytes)
            
            col[c] = true
            diag1[d1] = true
            diag2[d2] = true
            
            solve(row + 1)
            
            // Backtrack
            col[c] = false
            diag1[d1] = false
            diag2[d2] = false
        }
    }
    
    solve(0)
    return result
}
```

---

## Key Takeaways

- [ ] Three keys: choose, explore, unchoose
- [ ] Use visited/used array to avoid duplicates
- [ ] Sort for duplicate handling
- [ ] Optimize: pruning (early termination)

---

## Complexity Summary

| Problem | Time | Space |
|---------|------|-------|
| Subsets | O(n * 2^n) | O(n) |
| Permutations | O(n * n!) | O(n) |
| Combinations | O(C(n,k)) | O(k) |

---

## Phase 3 Complete!

This concludes Phase 3. Continue to Phase 4 (Interview Prep):

- [Blind 75](./PHASE-4-INTERVIEW-PREP/20-blind-75.md)
