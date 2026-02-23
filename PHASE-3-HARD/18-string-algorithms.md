# String Algorithms

> Efficient algorithms for string processing and pattern matching.

---

## Concept Explanation

### Key Algorithms

| Algorithm | Purpose | Time |
|-----------|---------|------|
| **KMP** | Pattern matching | O(n+m) |
| **Rolling Hash** | Fast string comparison | O(n+m) |
| **Trie** | Prefix/suffix operations | O(m) per operation |
| **Z-Algorithm** | Pattern matching | O(n+m) |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Implement Trie | LeetCode | Medium | [Link](https://leetcode.com/problems/implement-trie-prefix-tree/) |
| 2 | Longest Common Prefix | LeetCode | Easy | [Link](https://leetcode.com/problems/longest-common-prefix/) |
| 3 | Shortest Palindrome | LeetCode | Hard | [Link](https://leetcode.com/problems/shortest-palindrome/) |
| 4 | Group Anagrams | LeetCode | Medium | [Link](https://leetcode.com/problems/group-anagrams/) |
| 5 | Find All Anagrams | LeetCode | Medium | [Link](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| 6 | Minimum Window Substring | LeetCode | Hard | [Link](https://leetcode.com/problems/minimum-window-substring/) |

---

## Problem Solutions

### 1. Implement Trie

**Go Solution:**
```go
type TrieNode struct {
    children map[rune]*TrieNode
    isEnd    bool
}

type Trie struct {
    root *TrieNode
}

func Constructor() Trie {
    return Trie{
        root: &TrieNode{children: make(map[rune]*TrieNode)},
    }
}

func (this *Trie) Insert(word string) {
    node := this.root
    for _, c := range word {
        if _, ok := node.children[c]; !ok {
            node.children[c] = &TrieNode{children: make(map[rune]*TrieNode)}
        }
        node = node.children[c]
    }
    node.isEnd = true
}

func (this *Trie) Search(word string) bool {
    node := this.searchPrefix(word)
    return node != nil && node.isEnd
}

func (this *Trie) StartsWith(prefix string) bool {
    return this.searchPrefix(prefix) != nil
}

func (this *Trie) searchPrefix(prefix string) *TrieNode {
    node := this.root
    for _, c := range prefix {
        if _, ok := node.children[c]; !ok {
            return nil
        }
        node = node.children[c]
    }
    return node
}
```

---

### 2. Longest Common Prefix

**Go Solution:**
```go
func longestCommonPrefix(strs []string) string {
    if len(strs) == 0 {
        return ""
    }
    
    // Use first string as reference
    for i := 0; i < len(strs[0]); i++ {
        c := strs[0][i]
        
        for j := 1; j < len(strs); j++ {
            if i == len(strs[j]) || strs[j][i] != c {
                return strs[0][:i]
            }
        }
    }
    
    return strs[0]
}
```

---

### 3. Group Anagrams

**Go Solution:**
```go
func groupAnagrams(strs []string) [][]string {
    groups := make(map[string][]string)
    
    for _, s := range strs {
        // Create character count as key
        count := [26]int{}
        for _, c := range s {
            count[c-'a']++
        }
        
        // Convert to string key
        key := ""
        for i := 0; i < 26; i++ {
            if count[i] > 0 {
                key += string(rune('a'+i)) + string(rune('0'+count[i]))
            }
        }
        
        groups[key] = append(groups[key], s)
    }
    
    result := make([][]string, 0, len(groups))
    for _, group := range groups {
        result = append(result, group)
    }
    
    return result
}
```

---

### 4. Find All Anagrams

**Go Solution:**
```go
func findAnagrams(s, p string) []int {
    if len(s) < len(p) {
        return nil
    }
    
    result := []int{}
    pCount := [26]int{}
    sCount := [26]int{}
    
    // Initialize pattern count
    for _, c := range p {
        pCount[c-'a']++
    }
    
    // Slide window
    for i := 0; i < len(s); i++ {
        sCount[s[i]-'a']++
        
        // Remove leftmost if window too large
        if i >= len(p) {
            sCount[s[i-len(p)]-'a']--
        }
        
        // Compare counts
        if i >= len(p)-1 && sCount == pCount {
            result = append(result, i-len(p)+1)
        }
    }
    
    return result
}
```

---

### 5. Minimum Window Substring

**Go Solution:**
```go
func minWindow(s, t string) string {
    if len(s) < len(t) {
        return ""
    }
    
    // Count characters in t
    tCount := [26]int{}
    for _, c := range t {
        tCount[c-'a']++
    }
    
    // Current window count
    sCount := [26]int{}
    
    have, need := 0, 0
    for i := range tCount {
        if tCount[i] > 0 {
            need++
        }
    }
    
    result := ""
    minLen := len(s) + 1
    
    left := 0
    for right := 0; right < len(s); right++ {
        // Add right character
        idx := s[right] - 'a'
        sCount[idx]++
        if tCount[idx] > 0 && sCount[idx] == tCount[idx] {
            have++
        }
        
        // Shrink window
        for have == need {
            // Update result
            if right-left+1 < minLen {
                minLen = right - left + 1
                result = s[left : right+1]
            }
            
            // Remove left character
            leftIdx := s[left] - 'a'
            if tCount[leftIdx] > 0 && sCount[leftIdx] == tCount[leftIdx] {
                have--
            }
            sCount[leftIdx]--
            left++
        }
    }
    
    return result
}
```

---

### 6. Shortest Palindrome

**Description:** Add characters in front to make palindrome.

**KMP Approach:**
```go
func shortestPalindrome(s string) string {
    // Find longest palindromic prefix
    // Use KMP on (s + "#" + reverse(s))
    
    rev := reverse(s)
    combined := s + "#" + rev
    
    // Build LPS (longest prefix suffix) array
    lps := make([]int, len(combined))
    
    for i := 1; i < len(combined); i++ {
        len := lps[i-1]
        for len > 0 && combined[i] != combined[len] {
            len = lps[len-1]
        }
        if combined[i] == combined[len] {
            len++
        }
        lps[i] = len
    }
    
    // Characters to add
    toAdd := rev[:len(rev)-lps[len(combined)-1]]
    
    return toAdd + s
}

func reverse(s string) string {
    runes := []rune(s)
    for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
        runes[i], runes[j] = runes[j], runes[i]
    }
    return string(runes)
}
```

---

## Key Takeaways

- [ ] Trie: O(m) prefix search, m = word length
- [ ] Rolling hash: O(n+m) pattern matching
- [ ] KMP: O(n+m), no backtracking
- [ ] Anagram: character frequency is key

---

## Complexity Summary

| Operation | Trie | KMP | Rolling Hash |
|-----------|------|-----|--------------|
| Insert | O(m) | - | - |
| Search | O(m) | O(m) | O(m) |
| Build | O(total) | O(n+m) | O(n) |

---

## Next Topic

Continue to: [Backtracking](./19-backtracking.md)
