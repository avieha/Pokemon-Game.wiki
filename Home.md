# Welcome to the Pokemon Game wiki!

![1920px-International_Pokémon_logo](https://user-images.githubusercontent.com/73400995/102604407-cc7c5980-412c-11eb-8c3a-5bc60de2a973.png)


This project is made of two parts. at the first part we've implemented a directed weighted graph, and at the second part 
we've used the directed weighted graph as the infrastructure to run the "Pokemon" game.

## Java Classes
* [API](#api)
* [gameClient](#gameClient)

## API
* NodeData- this class implements the interface of "node_data" and it represent the nodes in the graph.
every node have a key, weight, info, tag and a location. NodeData contains the following methods:
simple constructor with a given key,method that returns given node's key, methods to set\get the node's location,tag(used in algorithms),info and weight, 'equals' and 'toString' unique methods to the NodeData.

* GeoLocation (inner class in NodeData) - this inner class implements the interface "geo_location" that represents a 3D location object, which contains x,y,z values, and also can build an empty new location object or create one with given values, class also contains an option to calculate the *distance* between given different locatin to ours.

* DWGraph_DS- this class represents the graph and it has an inner class "EdgeData".
this class contains the following methods:
a method that returns a specific node according to a given id, a methods that returns and edge(if exsists) to a given source and destination, a method to add a new node to the graph(if not exists already), a method to connect two nodes with given weight(or just update an exist edge with new weight),method to get a collection of all nodes in the graph, method to get all edges that goes out from  a specific node, method for removing a node from the graph(and all edges goes in/out of him), remove an edge from the graph,and methods to get general details about the graph- number of nodes, number of edges and modification counter, unique 'toString' and 'equals' methods.

* EdgeData -  (inner class in DWGraph_DS) implements the interface "edge_data" and represents the edges which connect the nodes, every edge have a positive weight, a source- the node the edge came from, a destination- the node the edge goes to, info and tag(used basically for algorithms).

* DWGraph_Algo - this class allows you to conduct several algorithms on the graph, you can init a directed weighted graph to this object and run some functions like:

      Copy - make a deep copy of the graph

      isConnected - check if the graph is strongly connected(you can go from every node to every node) using a BFS algorithm and the reversing alll 
       the graph and run agaim the BFS from the same node.

      ShortestPathDist - return the shortest path (by the edges weight) between 2 nodes.

      ShortestPath - return a list of nodes of the shortest path. 

      Save - save a file of the graph in a Json form. in this method we used the GSON library of google

      Load - load a saved Json file and create a new graph. in this method we used the GSON library of google

* Vertex - (inner class in DWGraph_Algo) an inner class that attaches a node with a double weight value to make easy the use of the dijkstra algorithm in the methods, useful for maintaining the shortest path from src to this node.

## gameClient

* 

*

*

*

*