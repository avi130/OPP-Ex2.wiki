**This class implements the interface node_data.**

### every Nodes contains:  
**int key** - The ID of the node.  
**Point3D location** - The location of the node.  
**int value** - holds the weight of the node(for the algoritm).  
**double weight** - holds the weight of the node.  
**String info** - a matadata String useful for algorithems.  
**int tag** - Integer useful for algorithems.  


### methods of this class :  

**getkey()** - Return the key (id) associated with this node. 

**getLocation()**- Return the location of this node( if none return null)  

**setLocation (Point3D p)**-  Allows changing this node's location.  

**getWeight()**- Return the weight associated with this node.  

**setWeight(double w)**-  Allows changing this node's weight.

**getInfo()**- return the remark (meta data) associated with this node.

**setInfo()**- Allows changing the remark (meta data) associated with this node.

**getTag()**- return Temporal data (aka color: e,g, white, gray, black).

**setTag(int t)**- Allow setting the "tag" value for temporal marking an node. 



Notice:
if the user will entered a node that is already existent in the graph nothing will change.
