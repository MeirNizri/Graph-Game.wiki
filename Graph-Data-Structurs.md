This project contains three types of data structures:

### **Node**
Represents a node in the graph, the data structure fields are:
<br> **Key** - Each node has a unique numeric key that cannot be changed.
<br> **Location** - The location of the node in the graph. The location is represented using the Point3D class.
However, in the graph GUI we will only use two dimensions to represent the node.
<br> **Weight** (double), **Tag** (int), and **Info** (String) - auxiliary fields used for graph algorithms.     
<br> The methods defined on the node are:
<br> **get** and **set** for each of the node's fields.

### **Edge**
Represents an Edge in the graph. The data structure fields are:
<br> **src** - The source node key from which the edge starts.
<br> **dest** - The destination node key in which the edge is ending.
<br> **Weight** - The cost of moving in the edge. this value is non-negative double
<br> **Tag** (int), and **Info** (String) - auxiliary fields used for graph algorithms.   
<br> The methods defined on the edge are:
<br> **get** and **set** for each of the edge's fields.

### **Graph**
Represents a Graph. The data structure fields are:
<br> **nodes** - HashMap of Nodes. The key is the key of each node and the value is the node containing that key.
<br> **adjacencyMap** - HashMap of HashMaps. The key is the key of each node and the value is a HashMap containing all the
edged exiting out of that node. Within this HashMap, the key is the destination key of each edge and the value is the edge itself.
<br> **numEdges** - Contains the number of edged in any given situation in the graph
<br> **mc** - mode count. Only when something changes in the graph this fiels updates. Its purpose is to track changes.   
<br> The methods defined on the graph are:
<br> **get Node** - Gets a key and returns the corresponding node. If node does not exist returns null.
<br> **get Edge** - Gets a source key and a destination key and returns the edge between them. If the edge does not exist null returns.
<br> **Add Node** - Gets a node and adds it to the graph. If the node already exists in the graph, a runtime exception will be returned.
<br> **Connection** - Receives a destination key, source key, and weight. Connects edge between the two nodes with the weight it received. If the edge already exists in the graph, or the source and destination key do not exist in the graph, or are the same - an appropriate runtime exception will be returned.
<br> **Remove Node** - Removes the node and all edges that exit or reach it. If the node does not exist returns null.
<br> **Remove Edge** - Removes the edge. If the edge does not exist returns null.
<br> **getV** - Returns a collection of all nodes in the graph. If the graph is empty returns null.
<br> **getE** - Gets a get a key of source node, and returns a collection of all edges coming out of it. if aren't any return null.
<br> **Node Size** - Returns the number of nodes in the entire graph.
<br> **Edge Size** - Returns the number of edges in the entire graph.