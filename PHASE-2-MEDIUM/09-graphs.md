# Graphs

> Non-linear data structure with vertices (nodes) and edges.

---

## Concept Explanation

### What is a Graph?

A **graph** consists of:
- **Vertices (V)**: Nodes
- **Edges (E)**: Connections between nodes

### Types of Graphs

1. **Directed vs Undirected**
2. **Weighted vs Unweighted**
3. **Cyclic vs Acyclic**

### Graph Representations

| Method | Space | Access |
|--------|-------|--------|
| Adjacency Matrix | O(V²) | O(1) |
| Adjacency List | O(V + E) | O(degree) |

---

## Core Algorithms

### 1. BFS (Breadth-First Search)
- Uses queue
- Finds shortest path in unweighted graph
- Level-by-level traversal

### 2. DFS (Depth-First Search)
- Uses stack (or recursion)
- Detects cycles
- Topological sorting

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Number of Islands | LeetCode | Medium | [Link](https://leetcode.com/problems/number-of-islands/) |
| 2 | Clone Graph | LeetCode | Medium | [Link](https://leetcode.com/problems/clone-graph/) |
| 3 | Course Schedule | LeetCode | Medium | [Link](https://leetcode.com/problems/course-schedule/) |
| 4 | Pacific Atlantic Water Flow | LeetCode | Medium | [Link](https://leetcode.com/problems/pacific-atlantic-water-flow/) |
| 5 | Rotting Oranges | LeetCode | Medium | [Link](https://leetcode.com/problems/rotting-oranges/) |
| 6 | Minimum Genetic Mutation | LeetCode | Medium | [Link](https://leetcode.com/problems/minimum-genetic-mutation/) |
| 7 | Find if Path Exists in Graph | LeetCode | Medium | [Link](https://leetcode.com/problems/find-if-path-exists-in-graph/) |
| 8 | Shortest Path in Binary Matrix | LeetCode | Medium | [Link](https://leetcode.com/problems/shortest-path-in-binary-matrix/) |

---

## Problem Solutions

### 1. Number of Islands

**Description:** Count number of islands (connected 1s) in 2D grid.

**Example:**
```
Input: grid = [
  ["1","1","1"],
  ["0","1","0"],
  ["1","1","1"]
]
Output: 1
```

**C Solution:**
```c
void dfs(char** grid, int row, int col, int rows, int cols) {
    if (row < 0 || row >= rows || col < 0 || col >= cols || grid[row][col] == '0') {
        return;
    }
    
    grid[row][col] = '0';  // Mark as visited
    
    dfs(grid, row + 1, col, rows, cols);
    dfs(grid, row - 1, col, rows, cols);
    dfs(grid, row, col + 1, rows, cols);
    dfs(grid, row, col - 1, rows, cols);
}

int numIslands(char** grid, int gridSize, int* gridColSize) {
    int count = 0;
    
    for (int i = 0; i < gridSize; i++) {
        for (int j = 0; j < gridColSize[i]; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j, gridSize, gridColSize[i]);
            }
        }
    }
    return count;
}
```

**Go Solution:**
```go
func numIslands(grid [][]byte) int {
    if len(grid) == 0 {
        return 0
    }
    
    count := 0
    rows, cols := len(grid), len(grid[0])
    
    var dfs func(r, c int)
    dfs = func(r, c int) {
        if r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0' {
            return
        }
        
        grid[r][c] = '0'
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)
    }
    
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            if grid[r][c] == '1' {
                count++
                dfs(r, c)
            }
        }
    }
    
    return count
}
```

---

### 2. Clone Graph

**Description:** Deep copy a graph.

**C Solution:**
```c
struct Node {
    int val;
    struct Node** neighbors;
    int neighborsSize;
};

struct Node* cloneGraph(struct Node* s) {
    if (s == NULL) return NULL;
    
    // BFS with queue - simplified
    // Use hash map to track visited/cloned nodes
}
```

**Go Solution:**
```go
type Node struct {
    Val       int
    Neighbors []*Node
}

func cloneGraph(node *Node) *Node {
    if node == nil {
        return nil
    }
    
    visited := make(map[int]*Node)
    
    var clone func(*Node) *Node
    clone = func(n *Node) *Node {
        if cloned, ok := visited[n.Val]; ok {
            return cloned
        }
        
        newNode := &Node{Val: n.Val}
        visited[n.Val] = newNode
        
        for _, neighbor := range n.Neighbors {
            newNode.Neighbors = append(newNode.Neighbors, clone(neighbor))
        }
        
        return newNode
    }
    
    return clone(node)
}
```

---

### 3. Course Schedule

**Description:** Check if prerequisites can be satisfied (detect cycle).

**Algorithm:** Topological Sort (Kahn's Algorithm)

**Go Solution:**
```go
func canFinish(numCourses int, prerequisites [][]int) bool {
    // Build adjacency list and in-degree
    graph := make([][]int, numCourses)
    inDegree := make([]int, numCourses)
    
    for _, prereq := range prerequisites {
        course := prereq[0]
        prereqCourse := prereq[1]
        graph[prereqCourse] = append(graph[prereqCourse], course)
        inDegree[course]++
    }
    
    // Add all nodes with 0 in-degree to queue
    queue := make([]int, 0)
    for i := 0; i < numCourses; i++ {
        if inDegree[i] == 0 {
            queue = append(queue, i)
        }
    }
    
    // Process courses
    count := 0
    for len(queue) > 0 {
        course := queue[0]
        queue = queue[1:]
        count++
        
        for _, next := range graph[course] {
            inDegree[next]--
            if inDegree[next] == 0 {
                queue = append(queue, next)
            }
        }
    }
    
    return count == numCourses
}
```

---

### 4. Rotting Oranges

**Description:** Find minimum time for all oranges to rot.

**Go Solution:**
```go
type Point struct {
    r, c, time int
}

func orangesRotting(grid [][]int) int {
    if len(grid) == 0 {
        return 0
    }
    
    rows, cols := len(grid), len(grid[0])
    queue := []Point{}
    fresh := 0
    
    // Initialize queue with rotten oranges
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            if grid[r][c] == 2 {
                queue = append(queue, Point{r, c, 0})
            } else if grid[r][c] == 1 {
                fresh++
            }
        }
    }
    
    directions := [][]int{{-1,0}, {1,0}, {0,-1}, {0,1}}
    maxTime := 0
    
    for len(queue) > 0 {
        p := queue[0]
        queue = queue[1:]
        
        for _, d := range directions {
            nr, nc := p.r+d[0], p.c+d[1]
            if nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1 {
                grid[nr][nc] = 2
                fresh--
                queue = append(queue, Point{nr, nc, p.time + 1})
                maxTime = p.time + 1
            }
        }
    }
    
    if fresh == 0 {
        return maxTime
    }
    return -1
}
```

---

### 5. Shortest Path in Binary Matrix

**Description:** Find shortest path from top-left to bottom-right.

**Go Solution:**
```go
func shortestPathBinaryMatrix(grid [][]int) int {
    if len(grid) == 0 || grid[0][0] == 1 {
        return -1
    }
    
    n := len(grid)
    if n == 1 {
        return 1
    }
    
    queue := [][2]int{{0, 0}}
    grid[0][0] = 1  // Mark as visited
    steps := 1
    
    directions := [][2]int{
        {-1,-1}, {-1,0}, {-1,1},
        {0,-1},          {0,1},
        {1,-1},  {1,0},  {1,1},
    }
    
    for len(queue) > 0 {
        size := len(queue)
        for i := 0; i < size; i++ {
            curr := queue[0]
            queue = queue[1:]
            
            for _, d := range directions {
                nr, nc := curr[0]+d[0], curr[1]+d[1]
                
                if nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 0 {
                    if nr == n-1 && nc == n-1 {
                        return steps + 1
                    }
                    grid[nr][nc] = 1
                    queue = append(queue, [2]int{nr, nc})
                }
            }
        }
        steps++
    }
    
    return -1
}
```

---

## Key Takeaways

- [ ] BFS: Shortest path in unweighted graph
- [ ] DFS: Cycle detection, connected components
- [ ] Topological Sort: Kahn's algorithm with queue
- [ ] Union-Find: Another cycle detection method
- [ ] Remember 4 directions (or 8) for grid problems

---

## Complexity Summary

| Algorithm | Time | Space |
|-----------|------|-------|
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |
| Dijkstra | O(E log V) | O(V) |

---

## Next Topic

Continue to: [Dynamic Programming Basics](./10-dynamic-programming-basics.md)
