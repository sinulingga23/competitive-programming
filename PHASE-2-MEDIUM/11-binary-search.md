# Binary Search

> Efficient search algorithm for sorted data - O(log n).

---

## Concept Explanation

### What is Binary Search?

**Binary Search** repeatedly divides sorted array in half to find target.

### When to Use

- Sorted data
- Find minimum/maximum satisfying condition
- Search space with monotonic property

### Types

1. **Standard**: Find exact element
2. **Lower Bound**: First >= target
3. **Upper Bound**: First > target
4. **Binary Search on Answer**: Find optimal value

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Binary Search | LeetCode | Easy | [Link](https://leetcode.com/problems/binary-search/) |
| 2 | Search Insert Position | LeetCode | Easy | [Link](https://leetcode.com/problems/search-insert-position/) |
| 3 | Find First and Last Position | LeetCode | Medium | [Link](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) |
| 4 | Search in Rotated Array | LeetCode | Medium | [Link](https://leetcode.com/problems/search-in-rotated-sorted-array/) |
| 5 | Find Minimum in Rotated Array | LeetCode | Medium | [Link](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) |
| 6 | Median of Two Sorted Arrays | LeetCode | Hard | [Link](https://leetcode.com/problems/median-of-two-sorted-arrays/) |

---

## Problem Solutions

### 1. Standard Binary Search

**C Solution:**
```c
int binarySearch(int* nums, int numsSize, int target) {
    int left = 0;
    int right = numsSize - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}
```

**Go Solution:**
```go
func binarySearch(nums []int, target int) int {
    left, right := 0, len(nums)-1
    
    for left <= right {
        mid := left + (right-left)/2
        
        if nums[mid] == target {
            return mid
        } else if nums[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }
    return -1
}
```

---

### 2. Search Insert Position

**Example:**
```
Input: nums = [1,3,5,6], target = 5
Output: 2

Input: nums = [1,3,5,6], target = 2
Output: 1
```

**Go Solution:**
```go
func searchInsert(nums []int, target int) int {
    left, right := 0, len(nums)
    
    for left < right {
        mid := left + (right-left)/2
        
        if nums[mid] < target {
            left = mid + 1
        } else {
            right = mid
        }
    }
    
    return left
}
```

---

### 3. Search in Rotated Array

**Description:** Search in sorted array rotated at pivot.

**Example:**
```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
```

**Go Solution:**
```go
func search(nums []int, target int) int {
    left, right := 0, len(nums)-1
    
    for left <= right {
        mid := left + (right-left)/2
        
        if nums[mid] == target {
            return mid
        }
        
        // Left half is sorted
        if nums[left] <= nums[mid] {
            if target >= nums[left] && target < nums[mid] {
                right = mid - 1
            } else {
                left = mid + 1
            }
        } else {  // Right half is sorted
            if target > nums[mid] && target <= nums[right] {
                left = mid + 1
            } else {
                right = mid - 1
            }
        }
    }
    
    return -1
}
```

---

### 4. Find Minimum in Rotated Array

**Go Solution:**
```go
func findMin(nums []int) int {
    left, right := 0, len(nums)-1
    
    for left < right {
        mid := left + (right-left)/2
        
        if nums[mid] > nums[right] {
            left = mid + 1
        } else {
            right = mid
        }
    }
    
    return nums[left]
}
```

---

### 5. Median of Two Sorted Arrays

**Description:** Find median of two sorted arrays.

**Example:**
```
Input: nums1 = [1,3], nums2 = [2]
Output: 2.00000

Input: nums1 = [1,2], nums2 = [3,4]
Output: 2.50000
```

**Go Solution:**
```go
func findMedianSortedArrays(nums1, nums2 []int) float64 {
    // Ensure nums1 is shorter
    if len(nums1) > len(nums2) {
        nums1, nums2 = nums2, nums1
    }
    
    m, n := len(nums1), len(nums2)
    left, right := 0, m
    
    for left <= right {
        partition1 := (left + right) / 2
        partition2 := (m+n+1)/2 - partition1
        
        var maxLeft1, minRight1 int
        if partition1 == 0 {
            maxLeft1 = math.MinInt64
        } else {
            maxLeft1 = nums1[partition1-1]
        }
        
        if partition1 == m {
            minRight1 = math.MaxInt64
        } else {
            minRight1 = nums1[partition1]
        }
        
        var maxLeft2, minRight2 int
        if partition2 == 0 {
            maxLeft2 = math.MinInt64
        } else {
            maxLeft2 = nums2[partition2-1]
        }
        
        if partition2 == n {
            minRight2 = math.MaxInt64
        } else {
            minRight2 = nums2[partition2]
        }
        
        if maxLeft1 <= minRight2 && maxLeft2 <= minRight1 {
            if (m+n)%2 == 0 {
                return float64(max(maxLeft1, maxLeft2)+min(minRight1, minRight2)) / 2.0
            } else {
                return float64(max(maxLeft1, maxLeft2))
            }
        } else if maxLeft1 > minRight2 {
            right = partition1 - 1
        } else {
            left = partition1 + 1
        }
    }
    
    return 0.0
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

## Binary Search on Answer

**Template:**
```go
func binarySearchOnAnswer(lo, hi int) int {
    for lo < hi {
        mid := lo + (hi-lo)/2
        if condition(mid) {
            hi = mid  // Can do better
        } else {
            lo = mid + 1  // Need bigger
        }
    }
    return lo
}
```

**Example: Find square root:**
```go
func mySqrt(x int) int {
    left, right := 0, x
    
    for left <= right {
        mid := left + (right-left)/2
        
        if mid*mid <= x {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }
    return right
}
```

---

## Key Takeaways

- [ ] Use `mid = left + (right-left)/2` to avoid overflow
- [ ] Check `left <= right` or `<` based on problem
- [ ] For rotated arrays: determine which half is sorted
- [ ] Binary search on answer: find minimum/maximum satisfying condition

---

## Next Topic

Continue to: [Greedy Algorithms](./12-greedy-algorithms.md)
