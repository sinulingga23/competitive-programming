# Basic Sorting Algorithms

> Foundation for understanding algorithm efficiency and optimization.

---

## Concept Explanation

### Why Learn Sorting?

1. **Interview Essential**: Sorting concepts frequently appear
2. **Prerequisite**: Many algorithms require sorted data
3. **Optimization**: Understanding complexity helps choose right algorithm

### Types of Sorting Algorithms

| Algorithm | Time (Best) | Time (Avg) | Time (Worst) | Space | Stable |
|-----------|-------------|------------|--------------|-------|--------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

**Stable**: Preserves relative order of equal elements

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Bubble Sort | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/ bubble-sort/problem) |
| 2 | Insertion Sort | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/insertion-sort/problem) |
| 3 | Running Time of Algorithms | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/running-time-of-algorithms/problem) |
| 4 | Quicksort Partition | HackerRank | Medium | [Link](https://www.hackerrank.com/challenges/quicksort3/problem) |
| 5 | Big Sorting | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/big-sorting/problem) |
| 6 | Correctness and the Loop Invariant | HackerRank | Easy | [Link](https://www.hackerrank.com/challenges/correctness-invariant/problem) |

---

## Algorithm Implementations

### 1. Bubble Sort

**Algorithm:**
- Repeatedly swap adjacent elements if in wrong order
- Largest element "bubbles up" to end

**C Implementation:**
```c
void bubbleSort(int* arr, int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

// With optimization - track if any swap happened
void bubbleSortOptimized(int* arr, int n) {
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = 1;
            }
        }
        if (!swapped) break;  // Already sorted
    }
}
```

**Go Implementation:**
```go
func bubbleSort(arr []int) {
    n := len(arr)
    for i := 0; i < n-1; i++ {
        for j := 0; j < n-i-1; j++ {
            if arr[j] > arr[j+1] {
                arr[j], arr[j+1] = arr[j+1], arr[j]
            }
        }
    }
}
```

---

### 2. Selection Sort

**Algorithm:**
- Find minimum element, place at beginning
- Repeat for remaining unsorted portion

**C Implementation:**
```c
void selectionSort(int* arr, int n) {
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx]) {
                minIdx = j;
            }
        }
        // Swap
        int temp = arr[i];
        arr[i] = arr[minIdx];
        arr[minIdx] = temp;
    }
}
```

**Go Implementation:**
```go
func selectionSort(arr []int) {
    n := len(arr)
    for i := 0; i < n-1; i++ {
        minIdx := i
        for j := i + 1; j < n; j++ {
            if arr[j] < arr[minIdx] {
                minIdx = j
            }
        }
        arr[i], arr[minIdx] = arr[minIdx], arr[i]
    }
}
```

---

### 3. Insertion Sort

**Algorithm:**
- Build sorted array one element at a time
- Insert each element into correct position

**C Implementation:**
```c
void insertionSort(int* arr, int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;
        
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

**Go Implementation:**
```go
func insertionSort(arr []int) {
    for i := 1; i < len(arr); i++ {
        key := arr[i]
        j := i - 1
        
        for j >= 0 && arr[j] > key {
            arr[j+1] = arr[j]
            j--
        }
        arr[j+1] = key
    }
}
```

---

### 4. Merge Sort

**Algorithm:**
- Divide array into halves
- Sort each half recursively
- Merge sorted halves

**C Implementation:**
```c
void merge(int* arr, int left, int mid, int right) {
    int n1 = mid - left + 1;
    int n2 = right - mid;
    
    int* L = (int*)malloc(sizeof(int) * n1);
    int* R = (int*)malloc(sizeof(int) * n2);
    
    for (int i = 0; i < n1; i++) L[i] = arr[left + i];
    for (int j = 0; j < n2; j++) R[j] = arr[mid + 1 + j];
    
    int i = 0, j = 0, k = left;
    
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) {
            arr[k++] = L[i++];
        } else {
            arr[k++] = R[j++];
        }
    }
    
    while (i < n1) arr[k++] = L[i++];
    while (j < n2) arr[k++] = R[j++];
    
    free(L);
    free(R);
}

void mergeSort(int* arr, int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;
        
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }
}
```

**Go Implementation:**
```go
func mergeSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }
    
    mid := len(arr) / 2
    left := mergeSort(arr[:mid])
    right := mergeSort(arr[mid:])
    
    return merge(left, right)
}

func merge(left, right []int) []int {
    result := make([]int, 0, len(left)+len(right))
    i, j := 0, 0
    
    for i < len(left) && j < len(right) {
        if left[i] <= right[j] {
            result = append(result, left[i])
            i++
        } else {
            result = append(result, right[j])
            j++
        }
    }
    
    result = append(result, left[i:]...)
    result = append(result, right[j:]...)
    
    return result
}
```

---

### 5. Quick Sort

**Algorithm:**
- Pick pivot element
- Partition: elements < pivot left, > pivot right
- Recursively sort partitions

**C Implementation:**
```c
int partition(int* arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }
    
    int temp = arr[i + 1];
    arr[i + 1] = arr[high];
    arr[high] = temp;
    
    return i + 1;
}

void quickSort(int* arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}
```

**Go Implementation:**
```go
func quickSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }
    
    pivot := arr[len(arr)/2]
    
    var left, right, equal []int
    
    for _, v := range arr {
        if v < pivot {
            left = append(left, v)
        } else if v > pivot {
            right = append(right, v)
        } else {
            equal = append(equal, v)
        }
    }
    
    result := append(quickSort(left), equal...)
    result = append(result, quickSort(right)...)
    
    return result
}
```

---

### 6. Counting Sort

**Algorithm:**
- Count occurrences of each element
- Use counts to place elements in sorted order

**Go Implementation:**
```go
func countingSort(arr []int) []int {
    if len(arr) == 0 {
        return arr
    }
    
    // Find range
    max := arr[0]
    min := arr[0]
    for _, v := range arr {
        if v > max {
            max = v
        }
        if v < min {
            min = v
        }
    }
    
    // Count
    count := make([]int, max-min+1)
    for _, v := range arr {
        count[v-min]++
    }
    
    // Build result
    result := make([]int, 0, len(arr))
    for i, c := range count {
        for j := 0; j < c; j++ {
            result = append(result, i+min)
        }
    }
    
    return result
}
```

---

## Problem Details

### HackerRank: Running Time of Algorithm

**Description:** Calculate how many shifts insertion sort makes.

**Example:**
```
Input:
5
1 1 1 2 2

Output:
0
```

**C Solution:**
```c
#include <stdio.h>

long runningTime(int arr[], int n) {
    long shifts = 0;
    
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;
        
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
            shifts++;
        }
        arr[j + 1] = key;
    }
    
    return shifts;
}
```

---

## Key Takeaways

- [ ] Bubble/Selection/Insertion: O(n²) - simple but slow
- [ ] Merge/Quick/Heap: O(n log n) - efficient for large data
- [ ] Insertion Sort: Best for nearly sorted data
- [ ] Quick Sort: Fastest in practice, but worst case O(n²)
- [ ] Merge Sort: Stable, good for linked lists

---

## When to Use Which Sort

| Scenario | Best Sort |
|----------|-----------|
| Small arrays | Insertion |
| Nearly sorted | Insertion |
| General purpose | Quick/Merge |
| Stability needed | Merge |
| Memory constrained | Heap/Quick |
| Integer range limited | Counting |

---

## Next Topic

This concludes Phase 1 (Easy). Continue to Phase 2:

- [Linked Lists](./PHASE-2-MEDIUM/07-linked-lists.md)
- [Trees](./PHASE-2-MEDIUM/08-trees.md)
