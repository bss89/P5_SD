Commands

	Execute it in Google Collab.

-----------------------------------------------------------------------------------------------------
						FUNCTIONAL DESCRIPTION 
-----------------------------------------------------------------------------------------------------

This project implements a distributed dijkstra algorithm using Apache Spark RDD.


Each vertex represents a city.

Each edge represents a road with a positive distance.

The objective is to compute the minimum road distance from a starting city to a final one.

The process is as follows:

1. The graph is represented as an RDD containing each city and its outgoing roads.

2. A second RDD maintains the current best-known distance and predecessor for each city.

3. At each iteration, the graph RDD is joined with the distance RDD.

4. For every city, new candidate distances are generated for its neighbors.

5. All candidates are reduced, keeping only the minimum distance for each city.

6. The algorithm iterates until distances converge or a fixed number of iterations is reached.


-----------------------------------------------------------------------------------------------------
						CODE STRUCTURE
-----------------------------------------------------------------------------------------------------

- main ipynb file

