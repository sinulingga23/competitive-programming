# Two Pointers

> An elegant technique to solve array problems in O(n) time.

---

## Concept Explanation

### What is Two Pointers?

**Two Pointers** is a technique where two pointers iterate through a data structure (usually an array or linked list) to solve problems efficiently.

### Types of Two Pointers

1. **Opposite Direction**: One at start, one at end → converge
2. **Same Direction**: Both at start → maintain a window

### Why Use It?

- Reduces O(n²) brute force to O(n)
- Works on sorted arrays
- No extra space needed

---

## Common Patterns

### 1. Opposite Direction (Left-Right)

**Use when:**
- Finding pair with certain sum in sorted array
- Reversing an array
- Palindrome checking

### 2. Same Direction (Fast-Slow)

**Use when:**
- Finding duplicates in sorted array
- Partitioning arrays
- Cycle detection in linked lists

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Valid Palindrome | LeetCode | Easy | [Link](https://leetcode.com/problems/valid-palindrome/) |
| 2 | Merge Sorted Array | LeetCode | Easy | [Link](https://leetcode.com/problems/merge-sorted-array/) |
| 3 | 3Sum Closest | LeetCode | Medium | [Link](https://leetcode.com/problems/3sum-closest/) |
| 4 | Container With Most Water | LeetCode | Medium | [Link](https://leetcode.com/problems/container-with-most-water/) |
| 5 | Remove Duplicates from Sorted Array | LeetCode | Easy | [Link](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) |

---

## Problem Details & Solutions

### 1. Valid Palindrome

**Description:** Check if string is palindrome (ignoring non-alphanumeric).

**Example:**
```
Input: s = "A man, a plan, a canal: Panama"
Output: true
Explanation: "amanaplanacanalpanama" is palindrome
```

**C Solution:**
```c
#include <ctype.h>
#include <stdbool.h>
#include <string.h>

bool isPalindrome(char* s) {
    int left = 0;
    int right = strlen(s) - 1;
    
    while (left < right) {
        // Skip non-alphanumeric from left
        while (left < right && !isalnum(s[left])) {
            left++;
        }
        // Skip non-alphanumeric from right
        while (left < right && !isalnum(s[right])) {
            right--;
        }
        
        // Compare (case insensitive)
        if (tolower(s[left]) != tolower(s[right])) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

**Go Solution:**
```go
func isPalindrome(s string) bool {
    left, right := 0, len(s)-1
    
    for left < right {
        // Skip non-alphanumeric from left
        for left < right && !isAlphanumeric(rune(s[left])) {
            left++
        }
        // Skip non-alphanumeric from right
        for left < right && !isAlphanumeric(rune(s[right])) {
            right--
        }
        
        if toLower(s[left]) != toLower(s[right]) {
            return false
        }
        left++
        right--
    }
    return true
}

func isAlphanumeric(c rune) bool {
    return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || (c >= '0' && c <= '9')
}

func toLower(c byte) byte {
    if c >= 'A' && c <= 'Z' {
        return c + 32
    }
    return c
}
```

---

### 2. Merge Sorted Array

**Description:** Merge nums2 into nums1 as sorted array (in-place).

**Example:**
```
Input: nums1 = [1,2,3,0,0,0], m = 3
       nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
```

**C Solution:**
```c
void merge(int* nums1, int m, int* nums2, int n) {
    int p1 = m - 1;      // Last element in nums1
    int p2 = n - 1;      // Last element in nums2
    int p = m + n - 1;   // Last position in nums1
    
    // Merge from the end
    while (p2 >= 0) {
        if (p1 >= 0 && nums1[p1] > nums2[p2]) {
            nums1[p] = nums1[p1];
            p1--;
        } else {
            nums1[p] = nums2[p2];
            p2--;
        }
        p--;
    }
}
```

**Go Solution:**
```go
func merge(nums1 []int, m int, nums2 []int, n int) {
    p1, p2, p := m-1, n-1, m+n-1
    
    for p2 >= 0 {
        if p1 >= 0 && nums1[p1] > nums2[p2] {
            nums1[p] = nums1[p1]
            p1--
        } else {
            nums1[p] = nums2[p2]
            p2--
        }
        p--
    }
}
```

---

### 3. 3Sum Closest

**Description:** Find three numbers that sum closest to target.

**Example:**
```
Input: nums = [-1,2,1,-4], target = 1
Output: 2
Explanation: -1 + 2 + 1 = 2 (closest to 1)
```

**C Solution:**
```c
int compare(const void* a, const void* b) {
    return (*(int*)a - *(int*)b);
}

int threeSumClosest(int* nums, int numsSize, int target) {
    qsort(nums, numsSize, sizeof(int), compare);
    
    int closest = nums[0] + nums[1] + nums[2];
    
    for (int i = 0; i < numsSize - 2; i++) {
        int left = i + 1;
        int right = numsSize - 1;
        
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            
            if (sum == target) {
                return sum;
            }
            
            if (abs(sum - target) < abs(closest - target)) {
                closest = sum;
            }
            
            if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
    return closest;
}
```

**Go Solution:**
```go
import "sort"

func threeSumClosest(nums []int, target int) int {
    sort.Ints(nums)
    closest := nums[0] + nums[1] + nums[2]
    
    for i := 0; i < len(nums)-2; i++ {
        left, right := i+1, len(nums)-1
        
        for left < right {
            sum := nums[i] + nums[left] + nums[right]
            
            if sum == target {
                return sum
            }
            
            if abs(sum-target) < abs(closest-target) {
                closest = sum
            }
            
            if sum < target {
                left++
            } else {
                right--
            }
        }
    }
    return closest
}

func abs(x int) int {
    if x < 0 {
        return -x
    }
    return x
}
```

---

### 4. Container With Most Water

**Description:** Find container that holds most water.

**Example:**
```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
```

**C Solution:**
```c
int maxArea(int* height, int heightSize) {
    int left = 0;
    int right = heightSize - 1;
    int maxArea = 0;
    
    while (left < right) {
        int h = (height[left] < height[right]) ? height[left] : height[right];
        int width = right - left;
        int area = h * width;
        
        if (area > maxArea) {
            maxArea = area;
        }
        
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    return maxArea;
}
```

**Go Solution:**
```go
func maxArea(height []int) int {
    left, right := 0, len(height)-1
    maxArea := 0
    
    for left < right {
        h := height[left]
        if height[right] < h {
            h = height[right]
        }
        width := right - left
        area := h * width
        
        if area > maxArea {
            maxArea = area
        }
        
        if height[left] < height[right] {
            left++
        } else {
            right--
        }
    }
    return maxArea
}
```

---

### 5. Remove Duplicates from Sorted Array

**Description:** Remove duplicates in-place, return new length.

**Example:**
```
Input: nums = [1,1,2]
Output: 2
Explanation: First two elements are [1,2]
```

**C Solution:**
```c
int removeDuplicates(int* nums, int numsSize) {
    if (numsSize == 0) return 0;
    
    int slow = 0;
    
    for (int fast = 1; fast < numsSize; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

**Go Solution:**
```go
func removeDuplicates(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    
    slow := 0
    for fast := 1; fast < len(nums); fast++ {
        if nums[fast] != nums[slow] {
            slow++
            nums[slow] = nums[fast]
        }
    }
    return slow + 1
}
```

---

## Key Takeaways

- [ ] Two pointers reduce O(n²) to O(n)
- [ ] Works best on sorted arrays
- [ ] Opposite direction: for palindrome, reverse, pair sum
- [ ] Same direction: for removing duplicates, sliding window
- [ ] Always move the pointer that can potentially improve the answer

---

## Complexity Analysis

| Pattern | Time | Space |
|---------|------|-------|
| Two Pointers | O(n) | O(1) |
| Brute Force | O(n²) | O(1) |

---

## Next Topic

Continue to: [Sliding Window](./05-sliding-window.md)
