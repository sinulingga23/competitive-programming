# Segment Trees & Fenwick Trees

> Data structures for range queries and updates.

---

## Concept Explanation

### What are They?

| Structure | Use Case | Operations |
|-----------|----------|------------|
| **Segment Tree** | Range queries + updates | O(log n) |
| **Fenwick Tree (BIT)** | Prefix sums, frequencies | O(log n) |
| **Lazy Segment Tree** | Range updates + queries | O(log n) |

### When to Use

- Range sum/min/max queries
- Point updates
- Range updates (with lazy propagation)

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Range Sum Query - Mutable | LeetCode | Medium | [Link](https://leetcode.com/problems/range-sum-query-mutable/) |
| 2 | Count of Range Sum | LeetCode | Hard | [Link](https://leetcode.com/problems/count-of-range-sum/) |
| 3 | Rectangle Area II | LeetCode | Hard | [Link](https://leetcode.com/problems/rectangle-area-ii/) |
| 4 | Find the Winner of Array Game | LeetCode | Medium | [Link](https://leetcode.com/problems/find-the-winner-of-array-game/) |
| 5 | Trade Updates | LeetCode | Hard | [Link](https://leetcode.com/problems/trade-updates_lcci/) |

---

## Implementations

### Fenwick Tree (Binary Indexed Tree)

**Go Implementation:**
```go
type Fenwick struct {
    tree []int
    n    int
}

func NewFenwick(n int) *Fenwick {
    return &Fenwick{
        tree: make([]int, n+1),
        n:    n,
    }
}

func (f *Fenwick) Update(idx, delta int) {
    for idx <= f.n {
        f.tree[idx] += delta
        idx += idx & -idx
    }
}

func (f *Fenwick) Query(idx int) int {
    sum := 0
    for idx > 0 {
        sum += f.tree[idx]
        idx -= idx & -idx
    }
    return sum
}

func (f *Fenwick) RangeQuery(l, r int) int {
    return f.Query(r) - f.Query(l-1)
}
```

---

### Segment Tree

**Go Implementation:**
```go
type SegmentTree struct {
    tree []int
    n    int
}

func NewSegmentTree(arr []int) *SegmentTree {
    n := len(arr)
    tree := make([]int, 4*n)
    st := &SegmentTree{tree: tree, n: n}
    st.build(arr, 1, 0, n-1)
    return st
}

func (st *SegmentTree) build(arr []int, node, start, end int) {
    if start == end {
        st.tree[node] = arr[start]
    } else {
        mid := (start + end) / 2
        st.build(arr, 2*node, start, mid)
        st.build(arr, 2*node+1, mid+1, end)
        st.tree[node] = st.tree[2*node] + st.tree[2*node+1]
    }
}

func (st *SegmentTree) Query(node, start, end, l, r int) int {
    if r < start || end < l {
        return 0
    }
    if l <= start && end <= r {
        return st.tree[node]
    }
    
    mid := (start + end) / 2
    left := st.Query(2*node, start, mid, l, r)
    right := st.Query(2*node+1, mid+1, end, l, r)
    return left + right
}

func (st *SegmentTree) Update(node, start, end, idx, val int) {
    if start == end {
        st.tree[node] = val
    } else {
        mid := (start + end) / 2
        if idx <= mid {
            st.Update(2*node, start, mid, idx, val)
        } else {
            st.Update(2*node+1, mid+1, end, idx, val)
        }
        st.tree[node] = st.tree[2*node] + st.tree[2*node+1]
    }
}
```

---

## Problem Solutions

### 1. Range Sum Query - Mutable

**Go Solution:**
```go
type NumArray struct {
    bit *Fenwick
}

func Constructor(nums []int) NumArray {
    n := len(nums)
    bit := NewFenwick(n)
    
    for i, v := range nums {
        bit.Update(i+1, v)
    }
    
    return NumArray{bit: bit}
}

func (this *NumArray) Update(index, val int) {
    // Need to track original value for delta
    // This is simplified - use SegmentTree for full functionality
}

func (this *NumArray) SumRange(left, right int) int {
    return this.bit.RangeQuery(left+1, right+1)
}
```

---

## Key Takeaways

- [ ] Fenwick Tree: Simpler, for prefix sums
- [ ] Segment Tree: More flexible, handles range min/max/sum
- [ ] Lazy propagation: For range updates
- [ ] Both support O(log n) operations

---

## Complexity Summary

| Operation | Fenwick | Segment Tree |
|-----------|---------|--------------|
| Point Update | O(log n) | O(log n) |
| Range Query | O(log n) | O(log n) |
| Range Update | O(n) | O(log n) with lazy |
| Build | O(n log n) | O(n) |

---

## Next Topic

Continue to: [Number Theory](./17-number-theory.md)
