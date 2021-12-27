## **Load and Save**

***
**Load**

The load_from_json function receives a String representing the file path and opens it as a read only file. The entire file is received as a dictionary after calling json.load. The dictionary is comprised of nodes and edges. Each node has an ID and an optional position.
We first iterate through the section of nodes and do the following: First we check if the node has a position. If the position does exist, the function creates a Point3D with those coordinates and sets it to be the position of the node on the graph. Then the IDs are added to the graph's dictionary of Nodes.
Then we iterate through the section of edges and add each edge to the graph's dictionary of edges. 
After building the entire graph, we set the GraphAlgo's graph to be the graph that we built.
The function returns true if the json was loaded successfully, and returns false otherwise.

**Save**

The save_to_json function receives a String representing the file path and saves it. First the file is opened. Then, the function uses the class GraphEncoder, which we created to format our object Graph ( which consists of other objects) into a string. json.dumps then takes that string and formats it into a json object that can be written into the given file path.
The function returns true if the file was saved successfully and false otherwise. 