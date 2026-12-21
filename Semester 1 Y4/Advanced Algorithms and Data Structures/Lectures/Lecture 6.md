## Graphs
- A graph $G = (V, E)$ consists of:
	- A set of vertices $V$:
		$V = \{a, b, c, d, e\}$ 
	- A set of edges $E$ between the vertices $V$:
		$E = \{(a,b), (a, d), (a, e), (b, c), (b, d), (c, d), (d, e)\}$ 
	![](Pasted%20image%2020261221165034.png)
### Versatility of graphs
- Graphs are an incredibly versatile data structure
- They are useful for modelling relationships between objects, which may be of any nature
	- Computer networks
		![](Pasted%20image%2020261221165307.png)
		Useful for reasoning about redundant connections and dataflow. 
	- Web pages/links - vertices as pages, and edges as hyper links, with natural direction - PageRank worked exactly on such a graph.
	- Graph representations in compilers - the use of control flow graphs to represent all possible execution paths through a function, and modelling this on the scale of programs to enable superlocal and global optimisations in combination with linear IR e..g, SSA.
	- Navigation - vertices become junctions and edges become roads; weighted by distance or travel time on said road (and so generally undirected unless the street is one-way)

### Types/Properties of Graphs

#### Edges and Degrees

#### Paths, Walks, and Cycles