this class implements the interface edge data. 

### parameters:

int src - return the id of the source node of this edge.  
int dest -return  the id of the destination node of this edge   
double weight - return  the weight of this edge (positive value). 
String info - return the remark (meta data) associated with this edge. 
int tag - Integer value (for use in the algorithems).  
### The methods of the class are:  

**getSrc()** - return the src of the edge (integer key).  

**getDest()**- return the dest of the edge (integer key).  

**getWeight()**- return the weight of the edge.  

**getInfo()**- return the remark (meta data) associated with this edge.  

**setInfo(String s)**- Allows changing the remark (meta data) associated with this edge.  

****getTag()****- retrun the tag of the edge.  

**setTag(int t)**- Allow setting the "tag" value for temporal marking an edge(common practice for marking by algorithms)  
