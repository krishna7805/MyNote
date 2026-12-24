# Graph in Java
## Complete Guide with Examples & Visualizations

---

## Table of Contents
1. [What is a Graph?](#what-is-a-graph)
2. [Graph Representations](#graph-representations)
3. [Graph Traversals](#graph-traversals)
4. [Common Algorithms](#common-algorithms)
5. [Common Problems](#common-problems)

---

# What is a Graph?

A **Graph** is a collection of **vertices (nodes)** connected by **edges**.

**Visual Representation:**
```
Undirected Graph:          Directed Graph:
    A --- B                    A → B
    |     |                    ↓   ↓
    C --- D                    C → D

Weighted Graph:
    A --5-- B
    |       |
    3       2
    |       |
    C --4-- D
```

**Types of Graphs:**

1. **Directed vs Undirected**
   - Directed: Edges have direction (A → B)
   - Undirected: Edges have no direction (A — B)

2. **Weighted vs Unweighted**
   - Weighted: Edges have weights/costs
   - Unweighted: All edges have same weight

3. **Cyclic vs Acyclic**
   - Cyclic: Contains at least one cycle
   - Acyclic: No cycles (DAG - Directed Acyclic Graph)

4. **Connected vs Disconnected**
   - Connected: Path exists between any two vertices
   - Disconnected: Some vertices unreachable

---

# Graph Representations

## 1. Adjacency Matrix

```java
class GraphMatrix {
    private int[][] adjMatrix;
    private int vertices;
    
    public GraphMatrix(int vertices) {
        this.vertices = vertices;
        adjMatrix = new int[vertices][vertices];
    }
    
    // Add edge - O(1)
    public void addEdge(int src, int dest) {
        adjMatrix[src][dest] = 1;
        adjMatrix[dest][src] = 1;  // For undirected graph
    }
    
    // Add weighted edge
    public void addWeightedEdge(int src, int dest, int weight) {
        adjMatrix[src][dest] = weight;
        adjMatrix[dest][src] = weight;
    }
    
    // Check if edge exists - O(1)
    public boolean hasEdge(int src, int dest) {
        return adjMatrix[src][dest] != 0;
    }
    
    // Display
    public void display() {
        for (int i = 0; i < vertices; i++) {
            for (int j = 0; j < vertices; j++) {
                System.out.print(adjMatrix[i][j] + " ");
            }
            System.out.println();
        }
    }
}

// Visual:
// Graph:  0 — 1
//         |   |
//         2 — 3
//
// Matrix:   0  1  2  3
//        0 [0  1  1  0]
//        1 [1  0  0  1]
//        2 [1  0  0  1]
//        3 [0  1  1  0]
```

**Pros:** Fast edge lookup O(1)  
**Cons:** Space O(V²), Slow to iterate neighbors

## 2. Adjacency List

```java
class GraphList {
    private List<List<Integer>> adjList;
    private int vertices;
    
    public GraphList(int vertices) {
        this.vertices = vertices;
        adjList = new ArrayList<>();
        
        for (int i = 0; i < vertices; i++) {
            adjList.add(new ArrayList<>());
        }
    }
    
    // Add edge - O(1)
    public void addEdge(int src, int dest) {
        adjList.get(src).add(dest);
        adjList.get(dest).add(src);  // For undirected graph
    }
    
    // Get neighbors - O(1)
    public List<Integer> getNeighbors(int vertex) {
        return adjList.get(vertex);
    }
    
    // Display
    public void display() {
        for (int i = 0; i < vertices; i++) {
            System.out.print(i + ": ");
            for (int neighbor : adjList.get(i)) {
                System.out.print(neighbor + " ");
            }
            System.out.println();
        }
    }
}

// Visual:
// Graph:  0 — 1
//         |   |
//         2 — 3
//
// List:
// 0: [1, 2]
// 1: [0, 3]
// 2: [0, 3]
// 3: [1, 2]
```

**Pros:** Space O(V+E), Fast neighbor iteration  
**Cons:** Slower edge lookup O(degree)

## 3. Edge List (Weighted Graphs)

```java
class Edge {
    int src, dest, weight;
    
    public Edge(int src, int dest, int weight) {
        this.src = src;
        this.dest = dest;
        this.weight = weight;
    }
}

class GraphEdgeList {
    private List<Edge> edges;
    
    public GraphEdgeList() {
        edges = new ArrayList<>();
    }
    
    public void addEdge(int src, int dest, int weight) {
        edges.add(new Edge(src, dest, weight));
    }
    
    public List<Edge> getEdges() {
        return edges;
    }
}
```

---

# Graph Traversals

## 1. BFS (Breadth First Search)

```java
public void BFS(int start) {
    boolean[] visited = new boolean[vertices];
    Queue<Integer> queue = new LinkedList<>();
    
    visited[start] = true;
    queue.offer(start);
    
    while (!queue.isEmpty()) {
        int vertex = queue.poll();
        System.out.print(vertex + " ");
        
        // Visit all neighbors
        for (int neighbor : adjList.get(vertex)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
}

// Visual:
// Graph:    0
//          /|\
//         1 2 3
//        /|
//       4 5
// 
// BFS from 0: 0 1 2 3 4 5 (level by level)
```

**Use Cases:**
- Shortest path in unweighted graph
- Level order traversal
- Check if graph is bipartite

## 2. DFS (Depth First Search)

```java
// Recursive DFS
public void DFS(int vertex, boolean[] visited) {
    visited[vertex] = true;
    System.out.print(vertex + " ");
    
    // Visit all neighbors
    for (int neighbor : adjList.get(vertex)) {
        if (!visited[neighbor]) {
            DFS(neighbor, visited);
        }
    }
}

public void DFSTraversal(int start) {
    boolean[] visited = new boolean[vertices];
    DFS(start, visited);
}

// Iterative DFS
public void DFSIterative(int start) {
    boolean[] visited = new boolean[vertices];
    Stack<Integer> stack = new Stack<>();
    
    stack.push(start);
    
    while (!stack.isEmpty()) {
        int vertex = stack.pop();
        
        if (!visited[vertex]) {
            visited[vertex] = true;
            System.out.print(vertex + " ");
            
            // Push all neighbors
            for (int neighbor : adjList.get(vertex)) {
                if (!visited[neighbor]) {
                    stack.push(neighbor);
                }
            }
        }
    }
}

// Visual:
// Graph:    0
//          /|\
//         1 2 3
//        /|
//       4 5
// 
// DFS from 0: 0 1 4 5 2 3 (go deep first)
```

**Use Cases:**
- Detect cycle
- Topological sorting
- Find connected components
- Path finding

---

# Common Algorithms

## 1. Detect Cycle (Undirected Graph)

```java
public boolean hasCycle() {
    boolean[] visited = new boolean[vertices];
    
    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            if (detectCycle(i, visited, -1)) {
                return true;
            }
        }
    }
    return false;
}

private boolean detectCycle(int vertex, boolean[] visited, int parent) {
    visited[vertex] = true;
    
    for (int neighbor : adjList.get(vertex)) {
        if (!visited[neighbor]) {
            if (detectCycle(neighbor, visited, vertex)) {
                return true;
            }
        } else if (neighbor != parent) {
            return true;  // Cycle found
        }
    }
    return false;
}
```

## 2. Detect Cycle (Directed Graph)

```java
public boolean hasCycleDirected() {
    boolean[] visited = new boolean[vertices];
    boolean[] recStack = new boolean[vertices];
    
    for (int i = 0; i < vertices; i++) {
        if (detectCycleUtil(i, visited, recStack)) {
            return true;
        }
    }
    return false;
}

private boolean detectCycleUtil(int vertex, boolean[] visited, boolean[] recStack) {
    if (recStack[vertex]) return true;  // Back edge
    if (visited[vertex]) return false;
    
    visited[vertex] = true;
    recStack[vertex] = true;
    
    for (int neighbor : adjList.get(vertex)) {
        if (detectCycleUtil(neighbor, visited, recStack)) {
            return true;
        }
    }
    
    recStack[vertex] = false;
    return false;
}
```

## 3. Topological Sort (DFS)

```java
public List<Integer> topologicalSort() {
    boolean[] visited = new boolean[vertices];
    Stack<Integer> stack = new Stack<>();
    
    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            topologicalSortUtil(i, visited, stack);
        }
    }
    
    List<Integer> result = new ArrayList<>();
    while (!stack.isEmpty()) {
        result.add(stack.pop());
    }
    return result;
}

private void topologicalSortUtil(int vertex, boolean[] visited, Stack<Integer> stack) {
    visited[vertex] = true;
    
    for (int neighbor : adjList.get(vertex)) {
        if (!visited[neighbor]) {
            topologicalSortUtil(neighbor, visited, stack);
        }
    }
    
    stack.push(vertex);
}

// Visual:
// Graph: 0 → 1 → 3
//        ↓    ↓
//        2 ←  
//
// Topological order: 0 2 1 3 (or 0 1 2 3)
```

## 4. Shortest Path (Dijkstra's Algorithm)

```java
public int[] dijkstra(int start) {
    int[] dist = new int[vertices];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;
    
    PriorityQueue<Node> pq = new PriorityQueue<>((a, b) -> a.dist - b.dist);
    pq.offer(new Node(start, 0));
    
    boolean[] visited = new boolean[vertices];
    
    while (!pq.isEmpty()) {
        Node current = pq.poll();
        int vertex = current.vertex;
        
        if (visited[vertex]) continue;
        visited[vertex] = true;
        
        for (Edge edge : graph.get(vertex)) {
            int neighbor = edge.dest;
            int newDist = dist[vertex] + edge.weight;
            
            if (newDist < dist[neighbor]) {
                dist[neighbor] = newDist;
                pq.offer(new Node(neighbor, newDist));
            }
        }
    }
    
    return dist;
}

class Node {
    int vertex, dist;
    Node(int vertex, int dist) {
        this.vertex = vertex;
        this.dist = dist;
    }
}
```

## 5. Minimum Spanning Tree (Prim's)

```java
public List<Edge> primMST() {
    boolean[] inMST = new boolean[vertices];
    PriorityQueue<Edge> pq = new PriorityQueue<>((a, b) -> a.weight - b.weight);
    List<Edge> mst = new ArrayList<>();
    
    // Start from vertex 0
    inMST[0] = true;
    for (Edge edge : graph.get(0)) {
        pq.offer(edge);
    }
    
    while (!pq.isEmpty() && mst.size() < vertices - 1) {
        Edge edge = pq.poll();
        
        if (inMST[edge.dest]) continue;
        
        mst.add(edge);
        inMST[edge.dest] = true;
        
        for (Edge e : graph.get(edge.dest)) {
            if (!inMST[e.dest]) {
                pq.offer(e);
            }
        }
    }
    
    return mst;
}
```

---

# Common Problems

## Problem 1: Number of Islands

```java
public int numIslands(char[][] grid) {
    if (grid == null || grid.length == 0) return 0;
    
    int count = 0;
    int rows = grid.length;
    int cols = grid[0].length;
    
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    
    return count;
}

private void dfs(char[][] grid, int i, int j) {
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] == '0') {
        return;
    }
    
    grid[i][j] = '0';  // Mark as visited
    
    // Visit all 4 directions
    dfs(grid, i + 1, j);
    dfs(grid, i - 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i, j - 1);
}

// Grid:
// 1 1 0 0
// 1 0 0 1
// 0 0 1 1
// Output: 3 islands
```

## Problem 2: Clone Graph

```java
public Node cloneGraph(Node node) {
    if (node == null) return null;
    
    Map<Node, Node> map = new HashMap<>();
    return clone(node, map);
}

private Node clone(Node node, Map<Node, Node> map) {
    if (map.containsKey(node)) {
        return map.get(node);
    }
    
    Node newNode = new Node(node.val);
    map.put(node, newNode);
    
    for (Node neighbor : node.neighbors) {
        newNode.neighbors.add(clone(neighbor, map));
    }
    
    return newNode;
}
```

## Problem 3: Course Schedule

```java
public boolean canFinish(int numCourses, int[][] prerequisites) {
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < numCourses; i++) {
        graph.add(new ArrayList<>());
    }
    
    for (int[] pre : prerequisites) {
        graph.get(pre[1]).add(pre[0]);
    }
    
    int[] visited = new int[numCourses];
    
    for (int i = 0; i < numCourses; i++) {
        if (hasCycle(graph, i, visited)) {
            return false;
        }
    }
    
    return true;
}

private boolean hasCycle(List<List<Integer>> graph, int course, int[] visited) {
    if (visited[course] == 1) return true;   // Cycle
    if (visited[course] == 2) return false;  // Already checked
    
    visited[course] = 1;  // Mark as visiting
    
    for (int next : graph.get(course)) {
        if (hasCycle(graph, next, visited)) {
            return true;
        }
    }
    
    visited[course] = 2;  // Mark as visited
    return false;
}

// prerequisites = [[1,0],[2,0],[3,1],[3,2]]
// 0 → 1 → 3
// 0 → 2 → 3
// Can finish: true (no cycle)
```

## Problem 4: Word Ladder

```java
public int ladderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> wordSet = new HashSet<>(wordList);
    if (!wordSet.contains(endWord)) return 0;
    
    Queue<String> queue = new LinkedList<>();
    queue.offer(beginWord);
    int level = 1;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        
        for (int i = 0; i < size; i++) {
            String word = queue.poll();
            
            if (word.equals(endWord)) return level;
            
            char[] chars = word.toCharArray();
            for (int j = 0; j < chars.length; j++) {
                char original = chars[j];
                
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == original) continue;
                    
                    chars[j] = c;
                    String newWord = new String(chars);
                    
                    if (wordSet.contains(newWord)) {
                        queue.offer(newWord);
                        wordSet.remove(newWord);
                    }
                }
                chars[j] = original;
            }
        }
        level++;
    }
    
    return 0;
}

// beginWord = "hit", endWord = "cog"
// wordList = ["hot","dot","dog","lot","log","cog"]
// hit → hot → dot → dog → cog
// Output: 5
```

## Problem 5: All Paths from Source to Target

```java
public List<List<Integer>> allPathsSourceTarget(int[][] graph) {
    List<List<Integer>> result = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    path.add(0);
    
    dfs(graph, 0, path, result);
    return result;
}

private void dfs(int[][] graph, int node, List<Integer> path, List<List<Integer>> result) {
    if (node == graph.length - 1) {
        result.add(new ArrayList<>(path));
        return;
    }
    
    for (int next : graph[node]) {
        path.add(next);
        dfs(graph, next, path, result);
        path.remove(path.size() - 1);
    }
}

// graph = [[1,2],[3],[3],[]]
// 0 → 1 → 3
// 0 → 2 → 3
// Output: [[0,1,3],[0,2,3]]
```

---

## Time Complexity Summary

| Algorithm | Time Complexity | Space |
|-----------|----------------|-------|
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |
| Dijkstra | O((V + E) log V) | O(V) |
| Topological Sort | O(V + E) | O(V) |
| Cycle Detection | O(V + E) | O(V) |
| MST (Prim's) | O(E log V) | O(V) |

---

## Quick Reference

```java
// Adjacency List
List<List<Integer>> graph = new ArrayList<>();

// Add edge
graph.get(src).add(dest);

// BFS
Queue<Integer> queue = new LinkedList<>();
queue.offer(start);

// DFS (Recursive)
void dfs(int vertex, boolean[] visited) {
    visited[vertex] = true;
    for (int neighbor : graph.get(vertex)) {
        if (!visited[neighbor]) {
            dfs(neighbor, visited);
        }
    }
}

// DFS (Iterative)
Stack<Integer> stack = new Stack<>();
stack.push(start);
```

---

**Key Takeaways:**
- 🎯 **BFS** - Shortest path, level order
- 🎯 **DFS** - Cycle detection, topological sort
- 🎯 **Dijkstra** - Shortest path with weights
- 🎯 **Adjacency List** - Best for sparse graphs
- 🎯 **Adjacency Matrix** - Best for dense graphs
- 🎯 Used in **social networks**, **maps**, **web crawling**
