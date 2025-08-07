### Project Chosen:

* Name: dijkstra-algorithm
* Repo: [https://github.com/Akshay090/dijkstra-algorithm](https://github.com/Akshay090/dijkstra-algorithm)

### Project Overview:

This is a simple implementation of Dijkstra's algorithm using C. The program computes the shortest path from a source vertex to all other vertices in a weighted graph.

### Code Structure:

* **dijkstra.c**: main file containing the algorithm and logic
* **Functions:**

  * `void dijkstra(int G[MAX][MAX], int n, int startnode)`: Implements Dijkstra's algorithm using arrays to track visited nodes, distances, and predecessors.
  * `main()`: Accepts number of vertices and the adjacency matrix from the user, then calls `dijkstra()`.

### Function Documentation:

#### `void dijkstra(int G[MAX][MAX], int n, int startnode)`

* **Inputs:**

  * `G`: 2D adjacency matrix representing the graph
  * `n`: number of vertices
  * `startnode`: the starting vertex for Dijkstra's algorithm
* **Working:**

  * Initializes a cost matrix from the adjacency matrix (0 weight becomes INFINITY)
  * Uses arrays `distance`, `visited`, and `pred` to track:

    * `distance[i]`: shortest known distance from startnode to i
    * `visited[i]`: whether node i is processed
    * `pred[i]`: predecessor of node i in the shortest path
  * Loops through all vertices and selects the unvisited node with the smallest distance
  * Updates distances of neighbors if a shorter path is found
  * Finally, prints the shortest distance and path from the startnode to every other node

### Example Output:

```
Enter no. of vertices: 4
Enter the adjacency matrix:
0 1 4 0
1 0 2 6
4 2 0 3
0 6 3 0
Enter the starting node: 0

Distance of node1=1
Path=1<-0
Distance of node2=3
Path=2<-1<-0
Distance of node3=6
Path=3<-2<-1<-0
```
