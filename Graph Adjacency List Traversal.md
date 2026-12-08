## 01. Graph Adjacency List Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-adjacency-list-1587115620/1?source=explore)

### Problem Description

**Task:** Given an undirected graph with V nodes represented by 2d array edges[][], create and return an adjacency list of the graph. 0-based indexing is followed everywhere.Example 1:Input: V = 5, edges = [[0,1], [0,4], [4,1], [4,3], [1,3], [1,2], [3,2]]

#### Examples

##### Example 1

- **Output:**
```text
[[1, 4], [0, 2, 3, 4], [1, 3], [1, 2, 4], [0, 1, 3]] Node 0 is connected to 1 and 4.Node 1 is connected to 0,2,3 and 4.Node 2 is connected to 1 and 3.Node 3 is connected to 1,2 and 4.Node 4 is connected to 0,1 and 3.
```

##### Example 2

- **Input:**
```text
V = 4, edges = [[0,3], [0,2], [2,1]]
```
- **Output:**
```text
[[2,3], [2], [0,1], [0]]
```
- **Explanation:** Node 0 is connected to 2 and 3.Node 1 is only connected to 2.Node 2 is connected to 0 and 1.Node 3 is only connected to 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 22:44:24
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public ArrayList<ArrayList<Integer>> printGraph(int V, int[][] edges) {

        ArrayList<ArrayList<Integer>> adj = new ArrayList<>();

        // Create an empty list for each vertex
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }

        // Add edges to the adjacency list
        for (int i = 0; i < edges.length; i++) {
            int u = edges[i][0];
            int v = edges[i][1];

            adj.get(u).add(v);
            adj.get(v).add(u);
        }

        return adj;
    }
}
```

*Generated on: 08/12/2026, 22:44:58*