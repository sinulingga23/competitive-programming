# Arrays & Strings

> The most fundamental data structures in programming.

---

## Concept Explanation

### Arrays

An **array** is a contiguous memory structure storing elements of the same type.

**Key Properties:**
- Fixed size (in most languages)
- O(1) random access by index
- O(n) search in unsorted array
- Cache-friendly due to contiguous memory

**When to Use Arrays:**
- Need fast random access
- Know the size upfront
- Want cache efficiency

### Strings

A **string** is a sequence of characters. In most languages, strings are immutable (cannot be changed after creation).

**Key Operations:**
- Access: O(1)
- Concatenation: O(n) in C, O(1) amortized in Go
- Substring: O(n) typically

---

## Common Patterns

### 1. Prefix Sum

Useful for range queries.

**C Implementation:**
```c
#include <stdio.h>
#include <stdlib.h>

int* buildPrefixSum(int* arr, int n) {
    int* prefix = (int*)malloc(sizeof(int) * (n + 1));
    prefix[0] = 0;
    for (int i = 1; i <= n; i++) {
        prefix[i] = prefix[i-1] + arr[i-1];
    }
    return prefix;
}

// Query: sum from index l to r (inclusive)
// prefix[r+1] - prefix[l]
```

**Go Implementation:**
```go
func buildPrefixSum(arr []int) []int {
    prefix := make([]int, len(arr)+1)
    for i := 1; i <= len(arr); i++ {
        prefix[i] = prefix[i-1] + arr[i-1]
    }
    return prefix
}

// Query: sum from index l to r (inclusive)
// prefix[r+1] - prefix[l]
```

### 2. Two Pointer Basics

**C - Reverse Array:**
```c
void reverse(int* arr, int n) {
    int left = 0, right = n - 1;
    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
}
```

**Go - Reverse Array:**
```go
func reverse(arr []int) {
    left, right := 0, len(arr)-1
    for left < right {
        arr[left], arr[right] = arr[right], arr[left]
        left++
        right--
    }
}
```

### 3. Kadane's Algorithm (Maximum Subarray)

**C:**
```c
int maxSubArray(int* nums, int numsSize) {
    int maxSum = nums[0];
    int currentSum = nums[0];
    
    for (int i = 1; i < numsSize; i++) {
        currentSum = (nums[i] > currentSum + nums[i]) ? nums[i] : currentSum + nums[i];
        maxSum = (currentSum > maxSum) ? currentSum : maxSum;
    }
    return maxSum;
}
```

**Go:**
```go
func maxSubArray(nums []int) int {
    maxSum := nums[0]
    currentSum := nums[0]
    
    for i := 1; i < len(nums); i++ {
        if nums[i] > currentSum+nums[i] {
            currentSum = nums[i]
        } else {
            currentSum += nums[i]
        }
        if currentSum > maxSum {
            maxSum = currentSum
        }
    }
    return maxSum
}
```

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Two Sum | LeetCode | Easy | [Link](https://leetcode.com/problems/two-sum/) |
| 2 | Maximum Subarray | LeetCode | Easy | [Link](https://leetcode.com/problems/maximum-subarray/) |
| 3 | Merge Sorted Array | LeetCode | Easy | [Link](https://leetcode.com/problems/merge-sorted-array/) |
| 4 | Reverse String | LeetCode | Easy | [Link](https://leetcode.com/problems/reverse-string/) |
| 5 | Best Time to Buy and Sell Stock | LeetCode | Easy | [Link](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 6 | Running Sum of 1d Array | LeetCode | Easy | [Link](https://leetcode.com/problems/running-sum-of-1d-array/) |
| 7 | Plus One | LeetCode | Easy | [Link](https://leetcode.com/problems/plus-one/) |
| 8 | Find Numbers with Even Number of Digits | LeetCode | Easy | [Link](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/) |

---

## Problem Details & Solutions

### 1. Two Sum

**Description:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to target.

**Example:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: nums[0] + nums[1] = 2 + 7 = 9
```

**C Solution (Hash Map):**
```c
#include <stdlib.h>
#include <string.h>

typedef struct {
    int key;
    int value;
} HashEntry;

typedef struct {
    HashEntry* entries;
    int size;
} HashMap;

int* twoSum(int* nums, int numsSize, int target, int* returnSize) {
    HashMap* map = (HashMap*)malloc(sizeof(HashMap));
    map->size = numsSize * 2;
    map->entries = (HashEntry*)calloc(map->size, sizeof(HashEntry));
    
    int* result = (int*)malloc(sizeof(int) * 2);
    *returnSize = 2;
    
    for (int i = 0; i < numsSize; i++) {
        int complement = target - nums[i];
        // Search in hash map - simplified version
        for (int j = 0; j < map->size; j++) {
            if (map->entries[j].key == complement && map->entries[j].value != -1) {
                result[0] = map->entries[j].value;
                result[1] = i;
                return result;
            }
        }
        // Store nums[i] - simplified (use proper hash in production)
        for (int j = 0; j < map->size; j++) {
            if (map->entries[j].value == -1) {
                map->entries[j].key = nums[i];
                map->entries[j].value = i;
                break;
            }
        }
    }
    return result;
}
```

**Go Solution:**
```go
func twoSum(nums []int, target int) []int {
    seen := make(map[int]int)
    for i, num := range nums {
        complement := target - num
        if j, ok := seen[complement]; ok {
            return []int{j, i}
        }
        seen[num] = i
    }
    return nil
}
```

---

### 2. Maximum Subarray

**Description:** Find the contiguous subarray with the largest sum.

**Example:**
```
Input: [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: [4,-1,2,1] has the largest sum = 6
```

**C Solution (Kadane's):**
```c
int maxSubArray(int* nums, int numsSize) {
    int maxSum = nums[0];
    int currentSum = nums[0];
    
    for (int i = 1; i < numsSize; i++) {
        // Either start new subarray or extend previous
        currentSum = (nums[i] > currentSum + nums[i]) ? nums[i] : currentSum + nums[i];
        maxSum = (currentSum > maxSum) ? currentSum : maxSum;
    }
    return maxSum;
}
```

**Go Solution:**
```go
func maxSubArray(nums []int) int {
    maxSum := nums[0]
    currentSum := nums[0]
    
    for i := 1; i < len(nums); i++ {
        if nums[i] > currentSum+nums[i] {
            currentSum = nums[i]
        } else {
            currentSum += nums[i]
        }
        if currentSum > maxSum {
            maxSum = currentSum
        }
    }
    return maxSum
}
```

---

### 3. Merge Sorted Array

**Description:** Merge two sorted arrays into one sorted array.

**Example:**
```
Input: nums1 = [1,2,3,0,0,0], m = 3
       nums2 = [2,5,6], n = 3
Output: nums1 = [1,2,2,3,5,6]
```

**C Solution (Three Pointers from End):**
```c
void merge(int* nums1, int m, int* nums2, int n) {
    int p1 = m - 1;      // Pointer for nums1
    int p2 = n - 1;      // Pointer for nums2
    int p = m + n - 1;   // Pointer for merged position
    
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

### 4. Reverse String

**Description:** Reverse a string in-place.

**Example:**
```
Input: s = ["h","e","l","l","o"]
Output: ["o","l","l","e","h"]
```

**C Solution:**
```c
void reverseString(char* s, int sSize) {
    int left = 0, right = sSize - 1;
    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
```

**Go Solution:**
```go
func reverseString(s []byte) {
    left, right := 0, len(s)-1
    for left < right {
        s[left], s[right] = s[right], s[left]
        left++
        right--
    }
}
```

---

### 5. Best Time to Buy and Sell Stock

**Description:** Find maximum profit with one transaction.

**Example:**
```
Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy at 1, sell at 6, profit = 5
```

**C Solution:**
```c
int maxProfit(int* prices, int pricesSize) {
    if (pricesSize == 0) return 0;
    
    int minPrice = prices[0];
    int maxProfit = 0;
    
    for (int i = 1; i < pricesSize; i++) {
        int profit = prices[i] - minPrice;
        if (profit > maxProfit) {
            maxProfit = profit;
        }
        if (prices[i] < minPrice) {
            minPrice = prices[i];
        }
    }
    return maxProfit;
}
```

**Go Solution:**
```go
func maxProfit(prices []int) int {
    if len(prices) == 0 {
        return 0
    }
    
    minPrice := prices[0]
    maxProfit := 0
    
    for i := 1; i < len(prices); i++ {
        profit := prices[i] - minPrice
        if profit > maxProfit {
            maxProfit = profit
        }
        if prices[i] < minPrice {
            minPrice = prices[i]
        }
    }
    return maxProfit
}
```

---

## Key Takeaways

- [ ] Arrays provide O(1) access but fixed size
- [ ] Prefix sums enable O(1) range queries
- [ ] Two-pointer technique reduces O(n²) to O(n)
- [ ] Kadane's algorithm solves max subarray in O(n)
- [ ] Always consider edge cases: empty array, single element

---

## Next Topic

Continue to: [Hash Maps](./03-hash-maps.md)
