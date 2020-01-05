This class represents a directional weighted graph.

this class implements the interface graph. 
we use 3 hashMap to build a new data structrue of graph.
 
**first hashMap contains the nodes(vertex):** 
* HashMap<id, node_data> HashNode.  

**second and Third contains the edges:**  
* hashMap<src, HashMap<dest, edge_data>>  


## The functions of DGraph : 
**getNode (int key)** - return the node_data by the node_id, null if none.  
  
**getEdge(int src, int dest)** - run in O(1) time. return the data of the edge (src,dest), null if none.  
  
addNode(node_data n) - add the Node that the user entered to the graph .    

**connect(int src,int dest,double w)** - Between node src to node dest connect an edge with weight w .  
-if src == dest, will not do nothing.  
-if this edge already exist so just will update the weight to w .   

**getV()** - return a collection representing all the nodes in the graph <node_data> .    

**getE(int node_id)** - return a collection representing all the edges getting out of the given node .   
 
**removeNode(int key)**- remove the Node by the key that the user entered, and removes all edges which starts or ends at this node.  

**removeEdge(int src, int dest)** - remove the Edge between the to Nodes that the user entered there keys.   
 
**nodeSize()** - return the number of nodes in the graph   

**edgeSize()** - return the number of edges in the graph 

**getMC ()** - return the Mc (testing changes in the graph)

