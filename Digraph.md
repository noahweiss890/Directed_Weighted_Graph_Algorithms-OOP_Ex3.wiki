# **Digraph**

***
We created the Digraph class which implements the GraphInterface provided to us for this assignment.  

A Digraph consists of the following: 
*  a dictionary of nodes
*  a dictionary of edges 
*  mc - mode counter which increases each time the graph is changed at all

A Digraph can return the number of nodes and edges it has, as well as returning the mc. 
A Digraph can also do the following functions:
* _add edge_: This function adds an edge to the graph by adding to the dictionary of edges, updating the out edges of the source node id given and the in edges of the dest node.
        id given, and incrementing mc by one.
        It returns true if the edge to be added does not already exist in the graph and can therefore be successfully added and returns false otherwise.
* _add node_: This function adds a node to the graph by updating the dictionary of nodes and incrementing mc by one.
        It returns true if the node does not already exist on the graph and can therefore be successfully added, and returns false otherwise.
* _remove edge_: This function removes an edge from the graph by updating the edge's source and dest nodes. It does so by deleting said edge from the node's in and out edges. It also increments mc by one. The function returns true if the edge to be removed is an edge in the graph and can therefore be successfully removed, and returns false otherwise. 
* _get all v_: This function returns the dictionary of all the nodes in the graph.
* _all in edges of node_: This function returns the dictionary of all the in edges of the given node.
* _all out edges of_node_: This function returns the dictionary of all the out edges of the given node. 

**Notes:**
* This class uses nodes and edges which are classes of their own with characteristics and functions of their own.
* This class will be used as the graph of the GraphAlgo class.
