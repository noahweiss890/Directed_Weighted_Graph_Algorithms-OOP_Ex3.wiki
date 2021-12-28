## **TSP and ClosestNodeFinder**

***
The Traveling Sales-Man Problem is an NP-hard problem, finding the shortest path that visits all the nodes in the list. Unlike the typical TSP algorithms, if needed, our algorithm can revisit nodes and does not need to finish the path at the starting node. Finding the most optimal solution to this issue could take a run time of up to O(n!) where n is the number of nodes in the graph. We used a somewhat greedy method that uses a helper function to locate the closest node on the list from our starter node. TSP returns a list of the node IDs in the path, and the overall distance/cost of the path.

**TSP** 

TSP goes through each node in the given list of nodes and performs the following actions: 
First, we remove the current node/city from the list, in order to send the shortened list to our helper function. If at this point, there is only one node left in the list, break from the loop and find the shortest path from our current node to the last node left in the list. Otherwise, the function calls its helper function closestNodeFinder. (see closestNodeFinder for information on the function) If the result of closestNodeFinder is -1, then there is no path from our current node to any node on the list, so we break from the while loop and continue with the next city in the list as our starter node. Otherwise (closestNodeFinder actually returned a path and cost), we add the path and cost and update our current node to be the next closest node in the path. Once we have found a path hitting all the nodes in the list, we check if starting with the starter node that we did is actually the shortest path. If so, at the end of the for loop, that path will be returned, along with the cost. 

**ClosestNodeFinder**

This TSP helper function finds the closest node in the given list to the current node. We start by performing the same Dijkstra algorithm as shortest path until we find a node that is in the given node list. If we have gone through all the nodes in the graph and have still not found any nodes in the list, or we have popped a value who's weight is infinity, but have not yet reached a node in the list, then the function returns an empty list and -1. If a path and cost were found, then the same methods as shortest_path are performed in order to return the path and cost.
