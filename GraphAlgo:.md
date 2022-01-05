In this class you can find methods that work on the graph. In this class you can see a number of different algorithms that help this class.

### get_graph(self) -> GraphInterface:
This method returns the underlying graph of which this class works


### shortest_path(self, id1: int, id2: int) -> (float, list):
We will explain in two parts

float:

This method computes the length of the shortest path between src to dest

if no such path --> returns -1

src - start node

dest - end (target) node

Method uses Dijkstra's algorithm The explanation of the algorithm can be seen on The main page

List shortestPath(int src, int dest)

list:

This method computes the the shortest path between src to dest - as an ordered List of nodes:

src--> n1-->n2-->...dest

if no such path --> returns null;

src - start node

dest - end (target) node

### TSP(self, node_lst: List[int]) -> (List[int], float):
The travelling salesman problem (also called the travelling salesperson problem or TSP) asks the following question: "Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city exactly once and returns to the origin city?" It is an NP-hard problem in combinatorial optimization, important in theoretical computer science and operations research.

The travelling purchaser problem and the vehicle routing problem are both generalizations of TSP.Learn more

This method Computes a list of consecutive nodes which go over all the nodes in cities.

the sum of the weights of all the consecutive (pairs) of nodes (directed) is the "cost" of the solution .

The function checks for each vertex where it is best to go. This is a greedy method

node_lst - list

The method returns an orderly list of vertices and the sum