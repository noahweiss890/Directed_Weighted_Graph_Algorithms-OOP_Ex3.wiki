## **CenterPoint and eccenctricity**
***

**CenterPoint**

This function finds the node that has the shortest distance to it's farthest node. It uses a helper function eccentricity to determine the center node. The function returns the center node's ID and the min-max distance. The function originally declares the the center node to be none, and the min-max distance to be infinity, and changes it if an answer is found. We start by going through every node in the graph and calling the eccentricity helper function in order to determine the highest of the shortest distances when starting with each node. The starting node and the min weight that we have already found is sent to the function. (see eccentricity for information on the function) If we have received infinity from the eccentricity function, then the graph is not connected. A graph cannot have a center point if it is not a connected graph, therefore we return None, infinity. If the helper function returns -1, this means that when starting from that node, the eccentricity is higher than the min weight we already have and therefore, cannot be the minimum of the longest paths. If we have found an eccentricity that is smaller than the min weight, our center node and min weight are updated. After we have checked the eccentricity of each node, we return the node with the lowest, longest path, and the cost of that path. 

**eccentricity**

This is a helper function for centerPoint to find out the eccentricity from the given node. Meaning, the longest path/largest cost to another node when starting with the given node. We begin with the same Dijkstra algorithm used in shortest_path and closestNodeFinder. If a node with weight infinity is pulled out of pq, the graph is not connected and therefore does not have a center point. The function returns infinity. If the weight of the popped node is larger than the min weight, the function returns -1. Otherwise, the function returns the weight of the last node left in the pq, as that is the node with the largest cost from the given node. 


