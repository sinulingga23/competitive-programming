# Advanced Graphs

> Complex graph algorithms: shortest paths, minimum spanning trees, network flow.

---

## Concept Explanation

### Advanced Graph Algorithms

| Algorithm | Purpose | Time |
|-----------|---------|------|
| Dijkstra | Single-source shortest path | O(E log V) |
| Bellman-Ford | Negative weights | O(VE) |
| Floyd-Warshall | All-pairs shortest | O(V³) |
| Prim | Minimum Spanning Tree | O(E log V) |
| Kruskal | MST (edge sorting) | O(E log V) |
| Ford-Fulkerson | Max Flow | O(E * maxflow) |

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Network Delay Time | LeetCode | Medium | [Link](https://leetcode.com/problems/network-delay-time/) |
| 2 | Cheapest Flights Within K Stops | LeetCode | Medium | [Link](https://leetcode.com/problems/cheapest-flights-within-k-stops/) |
| 3 | Minimum Cost to Reach Destination | LeetCode | Hard | [Link](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time/) |
| 4 | Clone Graph | LeetCode | Medium | [Link](https://leetcode.com/problems/clone-graph/) |
| 5 | Longest Path in DAG | LeetCode | Hard | [Link](https://leetcode.com/problems/longest-path-in-dag/) |
| 6 | Course Schedule IV | LeetCode | Medium | [Link](https://leetcode.com/problems/course-schedule-iv/) |

---

## Problem Solutions

### 1. Network Delay Time (Dijkstra)

**Description:** Time for signal to reach all nodes.

**Go Solution:**
```go
import "container/heap"

func networkDelayTime(times [][]int, n int, k int) int {
    // Build adjacency list
    graph := make([][][2]int, n+1)
    for _, t := range times {
        graph[t[0]] = append(graph[t[0]], [2]int{t[1], t[2]})
    }
    
    // Min-heap: (time, node)
    h := &MinHeap{}
    heap.Init(h)
    heap.Push(h, [2]int{0, k})
    
    dist := make([]int, n+1)
    for i := range dist {
        dist[i] = math.MaxInt64
    }
    dist[k] = 0
    
    for h.Len() > 0 {
        cur := heap.Pop(h).([2]int)
        time, node := cur[0], cur[1]
        
        if time > dist[node] {
            continue
        }
        
        for _, neighbor := range graph[node] {
            nextNode, cost := neighbor[0], neighbor[1]
            newDist := time + cost
            
            if newDist < dist[nextNode] {
                dist[nextNode] = newDist
                heap.Push(h, [2]int{newDist, nextNode})
            }
        }
    }
    
    maxDist := 0
    for i := 1; i <= n; i++ {
        if dist[i] == math.MaxInt64 {
            return -1
        }
        maxDist = max(maxDist, dist[i])
    }
    
    return maxDist
}

type MinHeap [][2]int

func (h MinHeap) Len() int { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i][0] < h[j][0] }
func (h MinHeap) Swap(i, j int) { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x interface{}) {
    *h = append(*h, x.([2]int))
}
func (h *MinHeap) Pop() interface{} {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

---

### 2. Cheapest Flights Within K Stops

**Description:** Find cheapest flight with at most K stops.

**Go Solution (Bellman-Ford):**
```go
func findCheapestPrice(n int, flights [][]int, src int, dst int, k int) int {
    const INF = math.MaxInt64
    
    dist := make([]int, n)
    for i := range dist {
        dist[i] = INF
    }
    dist[src] = 0
    
    // Relax k+1 times (k stops = k+1 edges)
    for i := 0; i <= k; i++ {
        newDist := make([]int, n)
        copy(newDist, dist)
        
        updated := false
        for _, f := range flights {
            from, to, price := f[0], f[1], f[2]
            
            if dist[from] != INF && dist[from]+price < newDist[to] {
                newDist[to] = dist[from] + price
                updated = true
            }
        }
        
        dist = newDist
        if !updated {
            break
        }
    }
    
    if dist[dst] == INF {
        return -1
    }
    return dist[dst]
}
```

---

### 3. Minimum Cost to Reach Destination in Time

**Go Solution:**
```go
func minCost(maxTime int, edges [][]int, passingFees []int) int {
    n := len(passingFees)
    const INF = math.MaxInt64
    
    // Build graph
    graph := make([][][2]int, n)
    for _, e := range edges {
        u, v, t := e[0], e[1], e[2]
        graph[u] = append(graph[u], [2]int{v, t})
        graph[v] = append(graph[v], [2]int{u, t})
    }
    
    // dp[node][time] = min cost
    dp := make([]int, maxTime+1)
    for i := range dp {
        dp[i] = INF
    }
    dp[0] = 0
    
    for t := 1; t <= maxTime; t++ {
        for _, e := range edges {
            u, v, time := e[0], e[1], e[2]
            
            if time <= t {
                // u -> v
                if dp[t-time] != INF {
                    dp[t] = min(dp[t], dp[t-time]+passingFees[v])
                }
                // v -> u
                if dp[t-time] != INF {
                    dp[t] = min(dp[t], dp[t-time]+passingFees[u])
                }
            }
        }
    }
    
    result := INF
    for t := 0; t <= maxTime; t++ {
        result = min(result, dp[t])
    }
    
    if result == INF {
        return -1
    }
    return result
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

### 4. Longest Path in DAG

**Description:** Find longest path in directed acyclic graph.

**Go Solution:**
```go
func longestPathInDAG(n int, edges [][]int, start int) int {
    // Build graph and in-degree
    graph := make([][]int, n)
    inDegree := make([]int, n)
    
    for _, e := range edges {
        u, v := e[0], e[1]
        graph[u] = append(graph[u], v)
        inDegree[v]++
    }
    
    // Topological sort
    dist := make([]int, n)
    for i := range dist {
        dist[i] = 1  // Each node has at least itself
    }
    
    queue := []int{}
    for i := 0; i < n; i++ {
        if inDegree[i] == 0 {
            queue = append(queue, i)
        }
    }
    
    for len(queue) > 0 {
        u := queue[0]
        queue = queue[1:]
        
        for _, v := range graph[u] {
            if dist[v] < dist[u]+1 {
                dist[v] = dist[u] + 1
            }
            inDegree[v]--
            if inDegree[v] == 0 {
                queue = append(queue, v)
            }
        }
    }
    
    return dist[start]
}
```

---

## Key Takeaways

- [ ] Dijkstra: Priority queue, no negative weights
- [ ] Bellman-Ford: k+1 iterations for k stops
- [ ] Floyd-Warshall: All pairs, can handle negatives
- [ ] Topological sort: Kahn's algorithm for DAG

---

## Complexity Summary

| Algorithm | Time | Space |
|-----------|------|-------|
| Dijkstra | O(E log V) | O(V) |
| Bellman-Ford | O(VE) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| BFS | O(V + E) | O(V) |

---

## Next Topic

Continue to: [Segment Trees](./16-segment-trees.md)
