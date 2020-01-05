This class implements the interface graph_algorithms:  

### methods:  

init(graph g)- This function get a graph from the user and init it to a type of Graph Algo.  

**init(String file_name)** -Init a graph from file (by DeSerializable).

**save (String file_name)** -Will get a name from the user and Saves the graph to a fileby this name(by Serializable).

**isConnected()** -Returns true if and only if (iff) there is a valid path from EVREY node to each other node.  
 NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).

**shortestPathDist(int src, int dest)**- Returns the length of the shortest path between src to dest  
if not found return MAX_VALUE. 

**shortestPath(int src, int dest)** - Returns the the shortest path between src to dest - as an ordered List of nodes. 
if way is not found return null.
 

**TSP (List targets)** -This function get list of integer that are the key of targets the user want to visit them in his way .TSP computes a relatively short path which visit each node in the targets List.  
if targets List is not heavy connected return null.


**copy()** -  Compute a deep copy of this graph(by Serializable & DeSerializable).

Notice:
in the function TSP(List targets) - The algorithm isn't the most effective because he always start his path rom the first node in the list, so the function maybe won't return the shortest path between all the nodes.
