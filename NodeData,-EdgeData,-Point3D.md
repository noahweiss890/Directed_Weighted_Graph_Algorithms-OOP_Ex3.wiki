## **NodeData**
***
 Our graph is comprised of nodes and edges. Our nodes of type NodeData. 

Each NodeData has the following features:
* ID
* geographic position
* weight
* dictionary of InEdges
* dictionary of OutEdges

 The InEdges dictionary holds the source of the edge as the key, and the weight of the edge as the value

The OutEdges dictionary holds the destination of the edge as the key, and the weight of the edge as the value

**Functions**
Each NodeData can perform the following functions:
* set_pos : sets the position of the node
* set_weight : sets the weight of the node
* add_in_edge : receives an edge and adds the weight of the edge to the node's inEdges dictionary at the key: given edge's source
* add_out_edge : receives an edge and adds the weight of the edge to the node's outEdges dictionary at the key: given edge's destination
* remove_in_edge : pops the value from the nodes inEdges dictionary  at the key: given edge's source.
* remove_out_edge : pops the value from the nodes outEdges dictionary  at the key: given edge's dest.


## **EdgeData**
***
The edges of the graph are of type EdgeData which is comprised of a source node ID, a destination node ID, and a weight. 

**Functions**
Each EdgeData can perform the following function:
* set_weight : sets the weight of the edge


## **Point3D**
***
Each node in the graph's position is comprised of Point3Ds. Each Point3D has x, y and z coordinates and can return the 2D version of the Point3D.