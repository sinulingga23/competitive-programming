# Hash Maps (Hash Tables)

> One of the most powerful data structures for O(1) lookups.

---

## Concept Explanation

### What is a Hash Map?

A **hash map** (also called hash table, dictionary, or associative array) is a data structure that implements a key-value store with O(1) average time complexity for insertions, deletions, and lookups.

### How It Works

1. **Hash Function**: Converts a key into an array index
2. **Collision Handling**: When two keys hash to the same index
   - Chaining: Use linked list at each bucket
   - Open Addressing: Find next empty slot

### Why Use Hash Maps?

- **Fast lookups**: O(1) average vs O(n) for arrays
- **Frequency counting**: Perfect for "count occurrences"
- **Two Sum pattern**: Essential for complement problems

---

## Common Patterns

### 1. Frequency Counter

**C Implementation:**
```c
#include <stdio.h>
#include <stdlib.h>

#define TABLE_SIZE 100

typedef struct {
    int key;
    int count;
    int used;
} HashEntry;

typedef struct {
    HashEntry entries[TABLE_SIZE];
} HashMap;

void init(HashMap* map) {
    for (int i = 0; i < TABLE_SIZE; i++) {
        map->entries[i].used = 0;
    }
}

int hash(int key) {
    return abs(key) % TABLE_SIZE;
}

void insert(HashMap* map, int key) {
    int idx = hash(key);
    int i = 0;
    while (i < TABLE_SIZE) {
        int curr = (idx + i) % TABLE_SIZE;
        if (!map->entries[curr].used) {
            map->entries[curr].key = key;
            map->entries[curr].count = 1;
            map->entries[curr].used = 1;
            return;
        } else if (map->entries[curr].key == key) {
            map->entries[curr].count++;
            return;
        }
        i++;
    }
}

int get(HashMap* map, int key) {
    int idx = hash(key);
    int i = 0;
    while (i < TABLE_SIZE) {
        int curr = (idx + i) % TABLE_SIZE;
        if (!map->entries[curr].used) return 0;
        if (map->entries[curr].key == key) {
            return map->entries[curr].count;
        }
        i++;
    }
    return 0;
}
```

**Go Implementation:**
```go
func frequencyCounter(arr []int) map[int]int {
    freq := make(map[int]int)
    for _, num := range arr {
        freq[num]++
    }
    return freq
}
```

### 2. Two Sum Pattern

**C:**
```c
// Return indices of two numbers that add to target
int* twoSum(int* nums, int numsSize, int target, int* returnSize) {
    // Simplified - use hash map for O(n)
    int* result = malloc(sizeof(int) * 2);
    *returnSize = 2;
    
    // Hash map implementation needed
    // ...
    return result;
}
```

**Go:**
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

### 3. Anagram Detection

**Go:**
```go
func isAnagram(s, t string) bool {
    if len(s) != len(t) {
        return false
    }
    
    freq := make(map[rune]int)
    for _, c := range s {
        freq[c]++
    }
    for _, c := range t {
        freq[c]--
        if freq[c] < 0 {
            return false
        }
    }
    return true
}
```

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Valid Anagram | LeetCode | Easy | [Link](https://leetcode.com/problems/valid-anagram/) |
| 2 | Contains Duplicate | LeetCode | Easy | [Link](https://leetcode.com/problems/contains-duplicate/) |
| 3 | First Unique Character | LeetCode | Easy | [Link](https://leetcode.com/problems/first-unique-character-in-a-string/) |
| 4 | Intersection of Two Arrays | LeetCode | Easy | [Link](https://leetcode.com/problems/intersection-of-two-arrays/) |
| 5 | Ransom Note | LeetCode | Easy | [Link](https://leetcode.com/problems/ransom-note/) |
| 6 | Number of Good Pairs | LeetCode | Easy | [Link](https://leetcode.com/problems/number-of-good-pairs/) |

---

## Problem Details & Solutions

### 1. Valid Anagram

**Description:** Given two strings s and t, return true if t is an anagram of s.

**Example:**
```
Input: s = "anagram", t = "nagaram"
Output: true

Input: s = "rat", t = "car"
Output: false
```

**C Solution:**
```c
#include <string.h>
#include <stdbool.h>

bool isAnagram(char* s, char* t) {
    if (strlen(s) != strlen(t)) return false;
    
    int count[26] = {0};
    
    for (int i = 0; s[i]; i++) {
        count[s[i] - 'a']++;
        count[t[i] - 'a']--;
    }
    
    for (int i = 0; i < 26; i++) {
        if (count[i] != 0) return false;
    }
    return true;
}
```

**Go Solution:**
```go
func isAnagram(s, t string) bool {
    if len(s) != len(t) {
        return false
    }
    
    count := make(map[rune]int)
    for _, c := range s {
        count[c]++
    }
    for _, c := range t {
        count[c]--
        if count[c] < 0 {
            return false
        }
    }
    return true
}
```

---

### 2. Contains Duplicate

**Description:** Return true if any value appears at least twice in the array.

**Example:**
```
Input: nums = [1,2,3,1]
Output: true
```

**C Solution:**
```c
#include <stdbool.h>
#include <stdlib.h>

bool containsDuplicate(int* nums, int numsSize) {
    // Use hash set - simplified
    for (int i = 0; i < numsSize; i++) {
        for (int j = i + 1; j < numsSize; j++) {
            if (nums[i] == nums[j]) return true;
        }
    }
    return false;
    // O(n²) - use hash map for O(n)
}
```

**Go Solution:**
```go
func containsDuplicate(nums []int) bool {
    seen := make(map[int]bool)
    for _, num := range nums {
        if seen[num] {
            return true
        }
        seen[num] = true
    }
    return false
}
```

---

### 3. First Unique Character

**Description:** Return the index of first non-repeating character.

**Example:**
```
Input: s = "leetcode"
Output: 0 (character 'l')
```

**C Solution:**
```c
int firstUniqChar(char* s) {
    int count[26] = {0};
    
    // Count frequency
    for (int i = 0; s[i]; i++) {
        count[s[i] - 'a']++;
    }
    
    // Find first unique
    for (int i = 0; s[i]; i++) {
        if (count[s[i] - 'a'] == 1) {
            return i;
        }
    }
    return -1;
}
```

**Go Solution:**
```go
func firstUniqChar(s string) int {
    count := make(map[rune]int)
    for _, c := range s {
        count[c]++
    }
    
    for i, c := range s {
        if count[c] == 1 {
            return i
        }
    }
    return -1
}
```

---

### 4. Intersection of Two Arrays

**Description:** Return unique elements present in both arrays.

**Example:**
```
Input: nums1 = [1,2,2,1], nums2 = [2,2]
Output: [2]
```

**Go Solution:**
```go
func intersection(nums1, nums2 []int) []int {
    set1 := make(map[int]bool)
    for _, n := range nums1 {
        set1[n] = true
    }
    
    result := make(map[int]bool)
    for _, n := range nums2 {
        if set1[n] {
            result[n] = true
        }
    }
    
    answer := make([]int, 0, len(result))
    for k := range result {
        answer = append(answer, k)
    }
    return answer
}
```

---

### 5. Ransom Note

**Description:** Check if ransom note can be built from magazine.

**Example:**
```
Input: ransomNote = "a", magazine = "b"
Output: false
```

**Go Solution:**
```go
func canConstruct(ransomNote, magazine string) bool {
    count := make(map[rune]int)
    
    for _, c := range magazine {
        count[c]++
    }
    
    for _, c := range ransomNote {
        count[c]--
        if count[c] < 0 {
            return false
        }
    }
    return true
}
```

---

### 6. Number of Good Pairs

**Description:** Count pairs (i, j) where nums[i] == nums[j] and i < j.

**Example:**
```
Input: nums = [1,2,3,1,1,3]
Output: 4
Explanation: (0,3), (0,4), (3,4), (2,5)
```

**Go Solution:**
```go
func numIdenticalPairs(nums []int) int {
    count := make(map[int]int)
    result := 0
    
    for _, num := range nums {
        result += count[num]
        count[num]++
    }
    return result
}
```

---

## Key Takeaways

- [ ] Hash maps provide O(1) average lookups
- [ ] Use frequency counter pattern for counting problems
- [ ] Two Sum: check if (target - current) exists in map
- [ ] Anagram: character frequency must match
- [ ] For ordered output, use map + sort after

---

## Complexity Analysis

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Search | O(1) | O(n) |

---

## Next Topic

Continue to: [Two Pointers](./04-two-pointers.md)
