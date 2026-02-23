# Linked Lists

> Linear data structure where elements are stored in nodes with pointers.

---

## Concept Explanation

### What is a Linked List?

A **linked list** is a linear data structure where each element (node) contains:
- Data (the value)
- Pointer (reference) to next node

**Types:**
1. **Singly Linked List**: Each node points to next
2. **Doubly Linked List**: Each node points to both next and previous

### Why Use Linked Lists?

- **Dynamic size**: Can grow/shrink easily
- **O(1) insertion/deletion** at beginning
- **No memory waste**: No pre-allocation
- **Sequential access**: Good for traversal

---

## Common Operations

| Operation | Time Complexity |
|-----------|-----------------|
| Access by index | O(n) |
| Insert at beginning | O(1) |
| Insert at end | O(n) |
| Delete at beginning | O(1) |
| Search | O(n) |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Reverse Linked List | LeetCode | Easy | [Link](https://leetcode.com/problems/reverse-linked-list/) |
| 2 | Merge Two Sorted Lists | LeetCode | Easy | [Link](https://leetcode.com/problems/merge-two-sorted-lists/) |
| 3 | Linked List Cycle | LeetCode | Easy | [Link](https://leetcode.com/problems/linked-list-cycle/) |
| 4 | Reorder List | LeetCode | Medium | [Link](https://leetcode.com/problems/reorder-list/) |
| 5 | Remove Nth Node From End | LeetCode | Medium | [Link](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) |
| 6 | Copy List with Random Pointer | LeetCode | Medium | [Link](https://leetcode.com/problems/copy-list-with-random-pointer/) |
| 7 | Add Two Numbers | LeetCode | Medium | [Link](https://leetcode.com/problems/add-two-numbers/) |
| 8 | LRU Cache | LeetCode | Medium | [Link](https://leetcode.com/problems/lru-cache/) |

---

## Problem Solutions

### 1. Reverse Linked List

**Description:** Reverse a singly linked list.

**Example:**
```
Input: 1->2->3->4->5
Output: 5->4->3->2->1
```

**C Solution:**
```c
struct ListNode {
    int val;
    struct ListNode* next;
};

struct ListNode* reverseList(struct ListNode* head) {
    struct ListNode* prev = NULL;
    struct ListNode* current = head;
    
    while (current != NULL) {
        struct ListNode* next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }
    return prev;
}
```

**Go Solution:**
```go
type ListNode struct {
    Val  int
    Next *ListNode
}

func reverseList(head *ListNode) *ListNode {
    var prev *ListNode
    current := head
    
    for current != nil {
        next := current.Next
        current.Next = prev
        prev = current
        current = next
    }
    return prev
}
```

---

### 2. Merge Two Sorted Lists

**Description:** Merge two sorted linked lists into one sorted list.

**Example:**
```
Input: l1 = [1,2,4], l2 = [1,3,4]
Output: [1,1,2,3,4,4]
```

**Go Solution:**
```go
func mergeTwoLists(l1, l2 *ListNode) *ListNode {
    dummy := &ListNode{Val: 0}
    current := dummy
    
    for l1 != nil && l2 != nil {
        if l1.Val < l2.Val {
            current.Next = l1
            l1 = l1.Next
        } else {
            current.Next = l2
            l2 = l2.Next
        }
        current = current.Next
    }
    
    if l1 != nil {
        current.Next = l1
    } else {
        current.Next = l2
    }
    
    return dummy.Next
}
```

---

### 3. Linked List Cycle

**Description:** Detect if a cycle exists in linked list.

**Algorithm:** Floyd's Tortoise and Hare

**C Solution:**
```c
bool hasCycle(struct ListNode *head) {
    if (head == NULL || head->next == NULL) {
        return false;
    }
    
    struct ListNode* slow = head;
    struct ListNode* fast = head;
    
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            return true;
        }
    }
    return false;
}
```

**Go Solution:**
```go
func hasCycle(head *ListNode) bool {
    if head == nil || head.Next == nil {
        return false
    }
    
    slow, fast := head, head
    
    for fast != nil && fast.Next != nil {
        slow = slow.Next
        fast = fast.Next.Next
        
        if slow == fast {
            return true
        }
    }
    return false
}
```

---

### 4. Remove Nth Node From End

**Description:** Remove nth node from end of list.

**Example:**
```
Input: head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]
```

**Go Solution:**
```go
func removeNthFromEnd(head *ListNode, n int) *ListNode {
    dummy := &ListNode{Val: 0, Next: head}
    first, second := dummy, dummy
    
    // Move first n+1 steps ahead
    for i := 0; i <= n; i++ {
        first = first.Next
    }
    
    // Move both until first reaches end
    for first != nil {
        first = first.Next
        second = second.Next
    }
    
    // Remove nth node
    second.Next = second.Next.Next
    
    return dummy.Next
}
```

---

### 5. Add Two Numbers

**Description:** Add two numbers represented as linked lists (digits in reverse order).

**Example:**
```
Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807
```

**Go Solution:**
```go
func addTwoNumbers(l1, l2 *ListNode) *ListNode {
    dummy := &ListNode{Val: 0}
    current := dummy
    carry := 0
    
    for l1 != nil || l2 != nil || carry != 0 {
        sum := carry
        if l1 != nil {
            sum += l1.Val
            l1 = l1.Next
        }
        if l2 != nil {
            sum += l2.Val
            l2 = l2.Next
        }
        
        carry = sum / 10
        current.Next = &ListNode{Val: sum % 10}
        current = current.Next
    }
    
    return dummy.Next
}
```

---

### 6. LRU Cache

**Description:** Design LRU cache with O(1) operations.

**Go Solution:**
```go
type LRUCache struct {
    capacity int
    cache    map[int]*list.Element
    list     *list.List
}

type pair struct {
    key, value int
}

func Constructor(capacity int) LRUCache {
    return LRUCache{
        capacity: capacity,
        cache:    make(map[int]*list.Element),
        list:     list.New(),
    }
}

func (this *LRUCache) Get(key int) int {
    if elem, ok := this.cache[key]; ok {
        this.list.MoveToFront(elem)
        return elem.Value.(pair).value
    }
    return -1
}

func (this *LRUCache) Put(key int, value int) {
    if elem, ok := this.cache[key]; ok {
        elem.Value = pair{key, value}
        this.list.MoveToFront(elem)
    } else {
        elem := this.list.PushFront(pair{key, value})
        this.cache[key] = elem
        
        if this.list.Len() > this.capacity {
            back := this.list.Back()
            this.list.Remove(back)
            delete(this.cache, back.Value.(pair).key)
        }
    }
}
```

---

## Key Takeaways

- [ ] Use dummy node to simplify edge cases
- [ ] Floyd's algorithm for cycle detection
- [ ] Two pointers: one fast, one slow
- [ ] Reversal: prev, current, next pattern
- [ ] LRU Cache: HashMap + Doubly LinkedList

---

## Complexity Summary

| Operation | Array | Linked List |
|-----------|-------|-------------|
| Access | O(1) | O(n) |
| Search | O(n) | O(n) |
| Insert (begin) | O(n) | O(1) |
| Insert (end) | O(1) | O(n)* |
| Delete | O(n) | O(1)** |

*With tail pointer
**With node reference

---

## Next Topic

Continue to: [Trees](./08-trees.md)
