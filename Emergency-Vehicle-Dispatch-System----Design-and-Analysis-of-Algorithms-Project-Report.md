Design and Analysis of Algorithms Project Report:

Emergency Vehicle Dispatch System

The project is built on Dijkstra's shortest path algorithm using min heap.

Below is the pseudo-code of the procedure:

1. Construct a Min Heap with object (vertex, distance and path) as nodes.
2. Iterating through the nodes, extract minimum node, calculate the distance between the
other linked nodes and update in the Min Heap.
3. Delete the minimum node and Re-heapify.
4. Continue the steps 2 and 3 until all nodes are visited and return the min node.

Below is the example 

