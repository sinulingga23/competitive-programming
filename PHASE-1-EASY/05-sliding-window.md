# Sliding Window

> Efficient technique for array/string problems involving contiguous subarrays.

---

## Concept Explanation

### What is Sliding Window?

**Sliding Window** is a technique where we maintain a "window" that slides through a data structure, adjusting its start and end positions to find optimal solutions.

### Types of Sliding Windows

1. **Fixed Size**: Window length is constant
2. **Variable Size**: Window length can grow/shrink based on conditions

### When to Use

- Finding subarrays with certain properties
- Maximum/minimum sum of k consecutive elements
- Longest substring with k distinct characters

---

## Common Patterns

### Fixed Window Size

**Algorithm:**
```
1. Calculate sum of first k elements
2. Slide window by removing leftmost and adding next
3. Track maximum/minimum
```

### Variable Window Size

**Algorithm:**
```
1. Expand right pointer
2. Check if window satisfies condition
3. If yes, try to shrink from left while maintaining condition
4. Track answer
```

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Maximum Average Subarray | LeetCode | Easy | [Link](https://leetcode.com/problems/maximum-average-subarray-i/) |
| 2 | Maximum Number of Vowels | LeetCode | Medium | [Link](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) |
| 3 | Longest Substring Without Repeating | LeetCode | Medium | [Link](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| 4 | Minimum Size Subarray Sum | LeetCode | Medium | [Link](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| 5 | Count Number of Nice Subarrays | LeetCode | Medium | [Link](https://leetcode.com/problems/count-number-of-nice-subarrays/) |

---

## Problem Details & Solutions

### 1. Maximum Average Subarray

**Description:** Find maximum average value of any contiguous subarray of length k.

**Example:**
```
Input: nums = [1,12,-5,-6,50,3], k = 4
Output: 12.75
Explanation: Subarray [12,-5,-6,50] has maximum average
```

**C Solution (Fixed Window):**
```c
double findMaxAverage(int* nums, int numsSize, int k) {
    // Calculate sum of first k elements
    double sum = 0;
    for (int i = 0; i < k; i++) {
        sum += nums[i];
    }
    
    double maxSum = sum;
    
    // Slide the window
    for (int i = k; i < numsSize; i++) {
        sum += nums[i] - nums[i - k];  // Add new, remove old
        if (sum > maxSum) {
            maxSum = sum;
        }
    }
    
    return maxSum / k;
}
```

**Go Solution:**
```go
func findMaxAverage(nums []int, k int) float64 {
    // Calculate sum of first k elements
    sum := 0
    for i := 0; i < k; i++ {
        sum += nums[i]
    }
    
    maxSum := sum
    
    // Slide the window
    for i := k; i < len(nums); i++ {
        sum += nums[i] - nums[i-k]
        if sum > maxSum {
            maxSum = sum
        }
    }
    
    return float64(maxSum) / float64(k)
}
```

---

### 2. Maximum Number of Vowels

**Description:** Find maximum number of vowels in any substring of length k.

**Example:**
```
Input: s = "abciiidef", k = 3
Output: 3
Explanation: "cii" has 3 vowels
```

**Go Solution:**
```go
func maxVowels(s string, k int) int {
    vowels := map[rune]bool{'a': true, 'e': true, 'i': true, 'o': true, 'u': true}
    
    // Count vowels in first window
    count := 0
    for i := 0; i < k; i++ {
        if vowels[rune(s[i])] {
            count++
        }
    }
    
    maxCount := count
    
    // Slide window
    for i := k; i < len(s); i++ {
        if vowels[rune(s[i])] {
            count++
        }
        if vowels[rune(s[i-k])] {
            count--
        }
        if count > maxCount {
            maxCount = count
        }
    }
    
    return maxCount
}
```

---

### 3. Longest Substring Without Repeating

**Description:** Find length of longest substring without repeating characters.

**Example:**
```
Input: s = "abcabcbb"
Output: 3
Explanation: "abc" has length 3
```

**C Solution (Variable Window):**
```c
#include <string.h>

int lengthOfLongestSubstring(char* s) {
    int n = strlen(s);
    int freq[256] = {0};  // Character frequency
    
    int left = 0;
    int maxLen = 0;
    
    for (int right = 0; right < n; right++) {
        // Expand window
        freq[s[right]]++;
        
        // Shrink window if duplicate found
        while (freq[s[right]] > 1) {
            freq[s[left]]--;
            left++;
        }
        
        // Update maximum
        int currentLen = right - left + 1;
        if (currentLen > maxLen) {
            maxLen = currentLen;
        }
    }
    
    return maxLen;
}
```

**Go Solution:**
```go
func lengthOfLongestSubstring(s string) int {
    charIndex := make(map[rune]int)
    left := 0
    maxLen := 0
    
    for right, c := range s {
        if idx, ok := charIndex[c]; ok && idx >= left {
            left = idx + 1
        }
        charIndex[c] = right
        
        if right-left+1 > maxLen {
            maxLen = right - left + 1
        }
    }
    
    return maxLen
}
```

---

### 4. Minimum Size Subarray Sum

**Description:** Find minimum length of contiguous subarray with sum >= target.

**Example:**
```
Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: Subarray [4,3] has sum 7, length 2
```

**Go Solution:**
```go
func minSubArrayLen(target int, nums []int) int {
    left := 0
    sum := 0
    minLen := len(nums) + 1  // Initialize with large value
    
    for right := 0; right < len(nums); right++ {
        sum += nums[right]
        
        // Shrink window while sum >= target
        for sum >= target {
            currentLen := right - left + 1
            if currentLen < minLen {
                minLen = currentLen
            }
            sum -= nums[left]
            left++
        }
    }
    
    if minLen == len(nums)+1 {
        return 0
    }
    return minLen
}
```

---

### 5. Count Number of Nice Subarrays

**Description:** Count subarrays with exactly k odd numbers.

**Example:**
```
Input: nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: Subarrays with 3 odd numbers: [1,1,2,1], [1,2,1,1]
```

**Go Solution:**
```go
func numberOfSubarrays(nums []int, k int) int {
    // Use atMost(k) - atMost(k-1) pattern
    
    return atMost(nums, k) - atMost(nums, k-1)
}

func atMost(nums []int, k int) int {
    left := 0
    oddCount := 0
    result := 0
    
    for right := 0; right < len(nums); right++ {
        if nums[right]%2 == 1 {
            oddCount++
        }
        
        for oddCount > k {
            if nums[left]%2 == 1 {
                oddCount--
            }
            left++
        }
        
        result += right - left + 1
    }
    
    return result
}
```

---

## Key Takeaways

- [ ] Sliding window reduces O(n²) to O(n)
- [ ] Two types: fixed size and variable size
- [ ] Fixed: calculate initial, then slide
- [ ] Variable: expand right, shrink left when invalid
- [ ] Common pattern: atMost(k) - atMost(k-1)

---

## Complexity Analysis

| Type | Time | Space |
|------|------|-------|
| Sliding Window | O(n) | O(1) to O(n) |
| Brute Force | O(n²) or O(n³) | O(1) |

---

## Next Topic

Continue to: [Basic Sorting](./06-basic-sorting.md)
