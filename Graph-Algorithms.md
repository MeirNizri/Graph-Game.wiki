This package contains two types of classes:

## **Graph algotithms**. 
We chose to allow this graph to be public, So anyone who runs algorithms on the graph can also access this graph.
<br> The methods defined on the graph algorithms are:    
<br> **init** - Gets a graph and initializes the algorithm graph to contain this graph.
<br> **Save** - saves the graph to a text file. Performs through serialization.
<br> **Load** - Initializes the graph from a text file. Performs through serialization.
<br> **Is Connect** - Checks whether the graph is strongly connected,i.e. there is a valid path from EVREY node to eachother node.
NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).  If connected returns truth, else returns false.
<br> **Shortest path distance** - Gets two keys of two nodes, and returns the shortest path length between them. Is done using the Dijkstra's algorithm. If no valid path returns -1.
<br> **Shortest path** - Gets two keys of two nodes and returns the shortest path between them as an ordered List of nodes:. If no such path - returns null.
<br> **TSP** - Gets a target List of nodes, and returns a  relatively short path which visit each node in the targets List. Note: this is NOT the classical traveling salesman problem, as you can visit a node more than once, and there is no need to return to source node. just a simple path going over all nodes in the list. If no such path returns null.
<br> **copy** - Returns a deep copy of the graph.

## **graph functions**.
represents set of static functions for graph GUI. Such as: find edge from point, find node from point, calculate distance from node, find range of x and y of graph.
