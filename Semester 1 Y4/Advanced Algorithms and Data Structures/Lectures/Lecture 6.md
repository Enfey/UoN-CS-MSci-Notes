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
- The **head** of an edge $(x, y)$ is $x$ 
- The **tail** of an edge $(x, y)$ is $y$
- The **degree** of a node $n$ is the number of edges **incident** to it i.e., all edges
- The **in-degree** counts only the inward edges
- The **out-degree** counts only the outward edges

#### Paths, Walks, and Cycles
![](Pasted%20image%2020261221203810.png)
- A **walk** is a sequence of connected edges (the **tail** of an edge is identical to the **head** of the next edge in the sequence):
	$W = ((a, b), (b, c), (c, d), (d, b))$ 
- A **path** is a **walk** where vertices(more accurately, edges) are visited/used **only once**
	$P = ((a, b), (b, c), (c, d), (d, e))$ 
- A **cycle** is a **path** (technically not; the start and end vertices are the same) that starts and ends at the same vertex:
	$C = ((b, c), (c, d), (d, b))$
- Walks, paths, and cycles can be defined implicitly by their vertices e.g., $C = b, c, d$ would describe the cycle denoted above more densely.

#### Directed/Undirected
- In a **directed graph** (digraph), edges are ordered pairs $(a, b)$
- In an **undirected graph**, edges are unordered pairs $\{a, b\}$
![](Pasted%20image%2020261221204351.png)
We merely drop the arrowheads of the digraph, this is called an **underlying undirected graph**
#### Connected/Disconnected
- In a **connected graph** there is a path between every pair of vertices.
	- A connected graph must have at least $|E| ≥ |V| − 1$ (Trees: $|E| = |V| − 1)$
		![](Pasted%20image%2020261221204709.png)
		This property does not guarantee the graph is connected, as it says nothing about where those edges are placed.
		This graph requires at least $5$ edges (undirected) to achieve connection
	- A Tree is a connected acyclic graph.
- A **digraph** is is **strongly connected** if there is a path from each vertex to every other vertex, or weakly connected otherwise (if the edge directions are all the same way, usually strongly connected).
- A graph is **disconnected** if there is no path between any pair of vertices, such that any other vertex can be reached from an arbitrary vertex.
#### Weights
- An **weighted** graph attaches a numeric value to each edge or vertex, denoted $G = (V, E, w)$ 
- Edge weights, $w : E \to \mathbb{R}$, which typically denotes the **cost** of crossing that particular edge or it can represent something you wish to maximise such as bandwidth. 
	![](Pasted%20image%2020261221213225.png)
- Vertex weights, $w : V \to \mathbb{R}$, denotes the cost of visiting that particular vertex.
	![](Pasted%20image%2020261221213233.png)
- An **unweighted** graph is one where every edge has weight $1$ 
- A weight of $\infty$ typically denotes no edge ($0$ is still a valid edge; this only works for minimisation, do opposite $-\infty$ for maximisation problems)

#### Loops and Multiple edges
- A **loop** (or self-loop) is an edge from a vertex to itself, like $(a, a)$ below
	![](Pasted%20image%2020261221213501.png)
	A loop adds $2$ to that vertex's degree.
	In a directed graph this is $1$ to the in-degree and $1$ to the out-degree.
- Multiple edge graphs, commonly referred to as **multigraphs** contain **parallel** edges, two or mode edges between the same pair of vertices, in the same direction.
	- For a digraph this means repeating an instance of an ordered pair
	- In the example above this is $(b,d), (b,d)$ 
- We typically assume that graphs are **simple**. A graph that is simple has **no loops** and is **not a multigraph**
	![](Pasted%20image%2020261221213844.png)

#### Cyclic/Acyclic & DAGs
- A **cycle** is a **path** (a **walk** that visits vertices once via one edge) that starts and ends at the same node. 
- A graph is **cyclic** if it contains a cycle.
	![](Pasted%20image%2020261221214012.png)
	
- A graph is **acyclic** if it contains no such cycle. 
	![](Pasted%20image%2020261221214121.png)
	To be cyclical we would need to invert the direction of $(a, e)$
- **Directed Acyclic Graphs** are common; **Undirected Acyclic Graphs** are much much stricter and not so common. 
	- Every DAG has at least one vertex with in-degree 0 and one with out-degree 0 such that the direction is not uniform so a cycle is not just a complete path. 
	- This is the minimal condition. 
	- In the above graph this is met by $a$ and $e$, respectively
- A **Topological Order** orders $V$ such that for every directed edge $(u, v) \in E$, u comes before $v$ in the ordering, and this property is extended across the whole list
	- Such an ordering will always appear on DAGs in $O(\vert V \vert + \vert E \vert)$ time (Kahn's algorithm)
	- A cycle makes such an ordering impossible, as the edge where you loop back to the starting vertex requires an ordering that is inherently impossible e.g.,
		![](Pasted%20image%2020261221220124.png)
		Says $b, c, d, b$, $b$ would have already appeared in the topological ordering and therefore cannot appear after $d$
	- Thus an algorithm which gives you a topological ordering can be used to detect cycles too.

#### Dense/Sparse
- A **dense** graph has a number of edges close to the maximum possible for its vertices $|E| = O(|V|^2 )$ 
	- Each of the $|V|$ vertices can point to $|V|-1$ others, thus **Max Edges** = $|V| \times (|V| - 1) = |V|^2 - |V|$ for a directed simple graph, and $\frac{|V| \times (|V| - 1)}{2}$ for an undirected graph with $\vert V \vert$ vertices (counted twice, yet have no direction, so must halve).
		![](Pasted%20image%2020261221220702.png)
- A **sparse** graph has far fewer edges; $\vert E \vert = O(\vert V \vert)$ 
- Graphs must sit between two possible extremes: $\vert E \vert = Max\_Edges$ or $\vert E \vert = 0$ 

##### Quantitative Measure of Density
- Given $G = (V, E)$, we can measure the density quantitatively as: $$ρ_G = \frac{|E|}{|E\_max|}$$
	That is, the **portion of present edges out of possible edges that with respect to $G$**
- Compute the relevant terms $E\_max$ with respect to whether the graph is directed or undirected (merely halve.)
- A **family** $G_n$ is a sequence of graphs that follow the same pattern/structure, with $n$ declaring how large each one is (typically in terms of vertices).
- For such families, it can be helpful to consider the limit $\rho = \lim_{n \to \infty} \rho_{G_n}$
- For graph families, we have these definitions: 
	- $ρ = 0 → G_{n}$ is sparse
	- $ρ = c > 0 → G_{n}$ is dense
	- These only apply to graph families, as $n$ tends toward infinity. Using such definitions for arbitrary graphs without this limit would almost always yield dense as the result; there is no universal numerical threshold.
- Note that $\vert E \vert$ grows however the family pattern declares it grows; it does not stay fixed.
- The sparsity of a graph can influence algorithm choices - see later.


###### Example - Square Grid Graph Family
- Consider the square grid graph family $L_{n, n}$
- We have:
	- $|V| = n^2$
	- $\vert E_{max} \vert =  n^2 \times (n^2 - 1)$ 
	- $\vert E \vert = 2n^2 - 2n$ 
		- The reason for this is we have a total for a 3x3 for example, 2 x 3 x 2: 2 x (rows) x (lines per row), with the first two extending for column edges.
		- So we get $2 \times n \times (n-1)$, giving the above.
- ![](Pasted%20image%2020261222010612.png)
	- Density is the current edges divided by $E\_max$ 
		![](Pasted%20image%2020261222010944.png)
		makes sense.
	![](Pasted%20image%2020261222011011.png)

### Graph Implementation
- There are several ways of **representing** graphs as data structures
- We will observe two simple ones here:
	- **Adjacency list**
	- **Adjacency matrix**
- Some common operations include:
	- **Add/remove edge** $(u,v)$
	- **Add/remove vertex** $u$
	- Testing **adjacency** between $u$ and $v$ 
	- Listing neighbours of $u$ i.e., enumerating its degree
#### Adjacency List
- For each vertex $u \in V$, maintain a set $S_u$ where $S_{u} = \{v \in V \ \vert \ (u, v) \in E\}$ 
	![](Pasted%20image%2020261222011656.png)
	The choice of set means no duplicates on insertion with no imposition on ordering. Testing adjacency merely becomes set membership, and is thus $O(1)$ on average.
- **Add/remove edge** $(v, u)$: add/remove $S_v[u]$ 
- **Add vertex** $u$: add $S_u \to \emptyset$ to the list of sets.
	- Iterate for all vertices.
- **Remove vertex** $u$: $\forall w \in V$, remove $S_w[u]$, then remove $S_u$ 
	- Expensive, moreso if the graph is undirected.
- Testing adjacency between $u$ and $v$: $S_u[v]$ 
- Listing neighbours of $u$: enumerate $S_u$ 
- For weighted graphs, we use a dictionary for each vertex $u$ s.t. the value stored alongside the key $v$ denotes the edge for that direction. 
	- Undirected = edge appears twice with the same weight in both dictionaries.

#### Adjacency Matrix
- A $|V| × |V|$ matrix $M$ with $M_{u, v} = 1$ iff $(u, v) \in E$ 
	![](Pasted%20image%2020261222013124.png)
- **Add/remove edge** $(u, v)$: set $M_{u, v} = 1/0$ (cheap, constant!)
- **Add/remove vertex** $u$: change rows/columns in $M$, the table has to change size by either removing or adding a row and column for $u$.
	- This usually involves construction of a new table, and copying everything across
	- There are alternatives, e.g., lazy deletion, tidied up later to amortise the cost e.g., just mark it with a tombstone and skip, with some wasted space
		- If you don't anticipate a lot of deletions this is often cheaper
- **Testing adjacency** between $u$ and $v$: $M_{u,v}$ 
- Listing neighbours of $u$: enumerate $M_{u}$ and filter for $1$ (or not $\infty$ for weighted graph)
- For weighted graphs we use weights as entries instead of $0$ and $1$

#### Data representation choice
- The space complexity of a graph is entirely dependent on its representation
- For the two above:
	- **Adjacency list**: needs $Θ(|V| + |E|)$ space 
	- **Adjacency matrix**: needs $Θ(|V|^2)$
- It is then, fairly obvious, which representations suit sparse graphs better.
- As a rule of thumb:
	- **Sparse** $(|E| ≪ |Emax|)$ or **dynamic graphs** (frequently updated), we use **adjacency list**
		- For a sparse graph using a matrix would be wasted storage, $M_{u,v}$ is much more likely to contain no useful information i.e., be mostly $0s$, and listing neighbours reads through all those zeroes, and then discards them
		- For a dynamic graph adding a vertex just means adding an empty set, whereas this requires new matrix construction taking time proportional to $|V|^2$.
	- **Dense** $((|E| ≈ |Emax|))$ and **static** graphs (remain the same but just need to query the representation), we use an **adjacency matrix**
		- If the graph is never altered, the weaknesses of adding and removing vertices never come up.
		- Most cells are 1s, and so little space is wasted. 


### Graph Traversal
- Graph traversal is simply the **enumeration of all nodes in a graph** $G$
- Ideally, we want $O(|V|)$, in that our upper bound means we wish to visit each vertex roughly no more once.
- There are many versions of graph enumeration ones; we look at the most well known ones:
	- **Depth-First Search**
		- We visit child vertices before visiting sibiling vertices
	- **Breadth-First Search**
		- We visit sibling vertices before visiting child vertices
- It is easy to imagine such a traversal on an undirected connected acyclic graph, i.e., trees.
- The sequence in which nodes can be traversed is generally not unique, in that we can start at many arbitrary nodes and get some valid enumeration. 
- We assume $G$ is connected, and if not, then the traversal is performed independently on each connected component
	- Otherwise we would not be able to enumerate all nodes!
![](Pasted%20image%2020261222021946.png)
THIS IMAGE WILL BE VERY HELPFUL!
#### DFS vs BFS
![](Pasted%20image%2020261222021959.png)
$S$ = seen
$L$ = visited order.
- The choice of stack ensures the newest added vertices from $w$ take precedence, such that in a connected graph this explores a sequence of edges to a leaf, or the entire graph, from the first neighbour, as above.

#### BFS
![](Pasted%20image%2020261222022126.png)
- The only difference is the use of a queue, which means the newly added neighbours of $v$ are to be explored FIFO s.t. we recurse back to prior neighbours after doing 1 lookahead as they were first in? if that makes sense to future me that would be fantastic.
- This results in a 'wildfire' like traversal. 


#### Comparison of BFS and DFS properties
- DFS is often space-efficient for many common graphs
- Take trees for example with arity = $2$, level 20 has around a million nodes $2^{20}$ which must all be queued by BFS
	![](Pasted%20image%2020261222023217.png)
	Whereas DFS only holds the leftover siblings of nodes along its current route before it reaches leaves and recurses back to them which will generally be bound to $h$ for a tree.
- DFS is useful in backtracking applications e.g., solving puzzles (which amounts to trying a choice, following it through, reverting back to last choice if fails, the precise order DFS works with
- DFS follows one route at a time through the graph presuming it is connected, and such a repeated node along the path signifies a cycle (just need either direct modification to the algorithm), or some auxiliary modification outside of it to detect said cycle e.g., hash collision or adding to set.
- BFS is useful in **shortest path problems**
- BFS is suited for "infinite graphs"/exploring local neighbourhoods in very large graphs; DFS may follow one route forever with no conclusion to its recursion, whereas BFS explores outward evenly due to its queue and so will find targets nearby. 
- **Complexity**:
	- Time complexity: $O(|V| + |E|)$ since each node and each edge visited exactly once $(O(|V| + |E|) = O(|E|)$ if $G$ connected) 
	- Space complexity: $O(|V|)$ (maximum stack/queue size)


### Minimum Spanning Tree
- A **Minimum Spanning Tree** of a **connected undirected graph** $G = (V, E, w)$ is a subgraph $T = (V, E', w)$ of $G$ such that:
	- $T$ is **connected** and **acyclic** (it is a **tree**)
	- $E' \subseteq E$ and has all the same vertices (it *spans* $G$)
	- The **sum** of weights $\Sigma_{e \in E'} w(e)$ is **minimal**
	![](Pasted%20image%2020261222025638.png)
	The RHS is connected, and is acyclic, and minimises the weights, and does not introduce any new edges, maintaining the same vertices, therefore it is the minimum spanning tree of this graph $G$.
#### Prim's Algorithm
- Finds the **minimum spanning tree** - the cheapest set of edges that connect every vertex with no cycles. 
- The idea is to start at an arbitrary vertex and grow a tree, adding the cheapest edge that leads from the tree to a vertex not yet in it, and stopping when every vertex is in.
	![](Pasted%20image%2020261222032420.png)
	- Accept $V, E, w$ 
	- $E_T$ denotes the edges chosen for the tree i.e., $E'$
	- $S$ denotes the vertices already in the tree
	- $Q$ is a priority queue of candidate edges, with minExtract() always removing the one with the smallest weight. 
- Select arbitrary vertex, add all edges to pqueue, then select cheapest (add to $E_T$ and visited), then add neighbours and repeat, until all vertices visited. 

##### Correctness
- Note that we assume that $G$ is **connected**
- We want to determine that the graph generated via Prim's is always a minimum spanning tree.
	- **Tree:**
		- There is no cycles introduced by the algorithm
		- If $v \in S$ i.e., been seen already, then if $(u, v)$ is being considered it is not added to $E_T$; there is only one way to reach a new vertex (which also guarantees connectivity.)
	- **Spanning:**
		- All vertices are added, as we iterate while $S \neq V$, with nodes being added when they are not already in $S$.
	- **Minimum:**
		- The minimum possible weight is added at each step.
		- These locally optimal decisions turn out to be globally optimal.
		- This is guaranteed via the cut property: at step $k$ take the cut $(S, V \backslash S)$ where $S$ is the set of seen vertices at $k$.
		- Prim's picks the lightest edge crossing that cut; the cut property states that for any cut (the above split of a connected, weighted graph's vertices into 2 non-empty sets), at least one lightest edge crossing the cut belongs to *some* MST, and if it is uniquely cheap, then it **must** be in **every** MST.
	- As stated via that property(implicitly) there are often multiple valid MSTs for a given $G$.
 
##### Greediness
- Prim's algorithm is an example of a **greedy** algorithm, taking the locally optimal choice i.e., the minimum edge in the priority queue, at each step.
- Greedy algorithms are a heuristic which are optimal under certain conditions
- They are not always optimal
- This algorithm is globally optimal despite making locally optimal choices. 
	- Problems with greedy solutions that achieve the global optimum are known as **greedy-friendly**
	- This is the case for the MST problem.

##### Complexity
![](Pasted%20image%2020261222193159.png)
- Each vertex is expanded at most once, expansion means adding it to $S$
- We insert $|E|$ edges to $Q$; we get at most $2|E|$ inserts (bidirectional graph, and the fact we do not skip neighbours of $v$ already present in $S$ (but naturally these edges will not be considered for $E_T$ as their destination is already present in $S$). 
- Thus, the main loop has $O(|E|)$ times, as each pass extracts one edge from $Q$ which has at worst $2|E|$ edges, we naturally cannot take out more than went in so this is our upper bound. 
- The total complexity:
	- $O(|E|)$ insertions on a priority queue, assuming heap insert gives $O(log \ |E|)$ 
	- $O(|E|)$ extractions on a priority queue, assuming heap extract gives $O(log \ \vert E \vert)$ 
	- The total complexity is then $O(\vert  E \vert \ log  \ \vert E \vert)$ 
		- We have $2 \ log \ \vert E \vert$ for inserting and extracting any edge, $\vert E \vert$ times. 


### Shortest Path Problems
- Find the **path** given some starting information and an objective, such that the sum of the weights of the edges of the path is the minimum.
- There are three common instantiations of said problems:
	- **Single-Pair Shortest Paths** (SPSP)
		- Give vertices $s$ and $d$, find the shortest paths from $s$ to $d$
	- **Single-Source Shortest Paths** (SSSP)
		- Given vertex $s$, find shortest paths from $s$ to all other vertices. 
	- **All-Pairs Shortest Paths** (APSP)
		- Find the shortest path between **all** pairs of vertices.
- There is no SPSP algorithm that is more efficient than SSSP, so we cover the more general form here.
#### Single-Pair Shortest Paths (SSSP) - BFS (unweighted graphs)
- With no weights, the shortest simply means the fewest edges; we minimise the number of edges traversed rather than the weights.
- We maintain an array $d$ of distances with respect to $s$
	- $d[s] = 0, \infty$ otherwise
	- When we traverse from a given vertex $v$ to another vertex $w$ along an edge, $d[w] = d[v] + 1$ 
- Otherwise BFS remains the same; we maintain a queue of nodes and expand neighbours and evaluate them with respect to the queue order, and assign $d$ in the inner loop, providing that the vertex $w$ has not already been seen:
	![](Pasted%20image%2020261222221907.png)
- The progression is like so:
	![](Pasted%20image%2020261222221939.png)
	![](Pasted%20image%2020261222221942.png)
	![](Pasted%20image%2020261222221945.png)
	![](Pasted%20image%2020261222221948.png)
- To determine the distance from $s$ to $v$ is then simply $d[v]$ 
- This is correct as we explore neighbouring vertices in increasing order of distance from the starting vertex with no need to regard weights.

#### Shortest Path in **Weighted** Graphs
- For weighted graphs, we will see three algorithms:
	- **Bellman-Ford**
		- Single-Source Shortest Path algorithm
		- Supports Negative Weights
		- Iterative
		- Has complexity $O(|V||E|)$
	- **Dijkstra**
		- Single-Source Shortest Path algorithm
		- Does **not** support negative weights
		- Greedy algorithm
		- $O(|E| log |V|)$ 
	- **Floyd-Warshall**
		- All points shortest path algorithm
		- Supports negative weights
		- DP
		- $O(|V|^3)$
- BFS will not work for weighted graphs:
	- The reason for this is that BFS assumes the shortest path is the one with the least edges; the queue mandates the next expanded vertex is proportional to the amount of edges covered thus far, and so vertex expansion has nothing to do with the how cheap the vertex was to reach
	- $d$ would also need to change to hold the total weight to reach a given vertex $v$
	- Thus you need to change the ordering, which effectively gives you dijkstra's
	- OR
	- You need to treat no vertex as finished, and keep improving over repeated passes as you discover alternatives.
		- This is the idea behind bellman-ford.
- None of these algorithms work for graphs that contain negative cycles
	- Those are, cycles whose weights sum to less than 0
	- Repeated traversal of such a cycle keeps lowering the weight of that path, meaning that there is no 'shortest'
	- This is a signal of a poorly designed graph, rather than a shortcoming of the algorithm itself. 
- All three make use of progressively updating distances via **relaxation**

#### Relaxation
- For shortest path:
	- Let $w_{u,v}$ weight of an edge $(u, v)$ shorthand for $(w(u, v))$, if there is no edge then $w_{u, v} = \infty$ 
	- We keep an *estimate* (current best) $dist_v$ of the minimum length of a path from source $s$ to vertex $v$ 
- **Relaxation**: We consider a new edge $(u, v)$; if $dist_u + w_{u, v} < dist_v$ then update $dist_v \leftarrow dist_{u}  + w_{u,v}$
	- I.e., does taking this new edge along $u, v$ decrease our current best known $dist_v$ ? if so, update and set this new path to our best known estimate. 
	![](Pasted%20image%2020261222232058.png)
	![](Pasted%20image%2020261222232102.png)

#### Bellman-Ford Algorithm
- The core principle is to relax **all edges** $\vert V \vert - 1$ times.
	- The reason for this is that the worst case is that the longest possible path through the graph from $s$, with no cycle, can have $\vert V \vert - 1$ edges, imagine a straight line of connected vertices, but the edges are ordered poorly.
		![](Pasted%20image%2020261222234116.png)
- We set $dist[s] = 0$ and every other edge to $\infty$
- The core loop is as follows: $$\begin{aligned}
&\textbf{for } i = 1, \ldots, \vert V \vert - 1 \textbf{ do} \\
&\quad \textbf{for all } (u, v) \in E \textbf{ do} \\
&\quad\quad dist_{v} = \min(dist_{v},\ dist_{u} + w(u, v))
\end{aligned} $$
- Then yield dist.
- Gives $O(|V||E|)$
- It is easy to follow and see how this works, but an actual example would depend on the ordering of $u,v$ and how that is stored, rather than encountering the edges/trying them in any particular order. 
- Typical use is for SSSP with negative edges, as nothing is reliant on the whether the weights are positive or not, and this solution is exhaustive rather than stopping early. 
	- Because the solution is exhaustive, detection of *negative* cycles as mentioned before is done by adding an extra pass after the core loop
	- IF ANY distance still drops, then we have a negative cycle in the graph.
#### Dijkstra's
- Maintain a priority queue $Q$ of vertices $V$ whose distance $d$ from $s$ has **not yet fully been computed.**
- Initialise the distance: $dist_i = \infty$ for all $i$, except $dist_s = 0$ 
- Initialise the queue: $Q = V$ 
- Repeat while $Q \neq \emptyset$:
	- Extract from $Q$ the vertex $i$ with minimal $dist_i$ 
	- **Relax** the distances of *all* remaining elements of $Q$ using $i$ (and only $i$)
	![](Pasted%20image%2020261223000516.png)
	![](Pasted%20image%2020261223003816.png)
	- Note decreaseKey following an update to the distance from the relaxation
	- When a vertex $v$ is extracted from $Q$, its distance is already the true shortest; it already has the smallest distance of everything left in $Q$, yeah idk it works fr!
		- Picture fire spreading...wisely...
- $O((|V| + |E|) log |V|)$ 
	- Each vertex is inserted once to $Q$, so there are $|V|$ insertions
	- Each vertexx is extracted once to exhaust $Q$, so there are $|V|$ extractions
	- When a vertex is extracted, you call decreaseKey on each of its neighbours giving $O(|E|)$
	- Every operation here costs $log |V|$
	- Total: $(|V| + |V| + |E|) × log |V|$ = $O((|V| + |E|) log |V|)$

#### Floyd-Warshall
- Computes the shortest distance between **every pair** of vertices, such that the answer is a matrix of $dist_{i, j}$ denoting the shortest distance from $i$ to $j$
- The core principle for the path $v_0 \to v_1 \to \dots \to v_{m-1} \to v_{m}$, the intermediate vertices are $\{v_1, ..., v_{m-1}\}$ 
- We begin by permitting none, such that only direct edges count. 
- Then we allow vertex $0$ as a stop, then $1$, then $2$ and so on until all are allowed
- The set $V_k$ is the set of vertices that denotes the permitted vertices thus far.
	- When vertex $k$ becomes permitted, there are two options for each pair $i$, $j$
		1. Don't use $k$: the distance remains as $dist_{i, j}$ 
		2. Use $k$: go from $i$ to $k$, then from $k$ to $j$, costing $dist_{i, k} + dist_{k, j}$ 
	- We naturally seek to minimise this
	- This is of course relaxation, however we consider multiple edges by including the edge to $k$, starting from $i$

##### In depth
- For every $k$, we compute the minimum distances $dist^{(k)}_{i, j}$ of a path from $i$ to $j$ that use only elements of $V_k$ as intermediate vertices. 
- $dist^{(0)}_{i,j} = w_{i, j}$ if there is an edge and is $\infty$ otherwise.
- A minimum path from $i$ to $j$ that only uses intermediate vertices from $V_{k+1}$ either goes through $k$, or it does not. 
	- If it doesn't go through $k$, then it only uses $V_k$ and $dist^{(k+1)}_{i, j} = dist^{(k)}_{i, j}$ - no change.
	- If it goes through $k$ then it is made of a path from $i$ to $k$ and a path from $k$ to $j$, with $dist^{(k+1)}_{i, j} = dist^{(k)}_{i, k} + dist^{(k)}_{k, j}$ 
- And so $dist^{(k+1)}_{i, j} = min(dist^{(k)}_{i, j}, dist^{(k)}_{i, k} + dist^{(k)}_{k, j})$ 
- We construct, via these equations, a sequence of matrices for each $k$ with $k = 0...n$ and return the $n$th iteration of this matrix. 
	The distances by this point may already include earlier stops and have the minimum accumulated, and have considered every possible intermediate vertex.

##### Complexity
![](Pasted%20image%2020261223025540.png)
- $\vert V \vert$ intermediate vertices possible, and then we must consider those vertices in the context of all pairs, which gives $\vert V \vert^2$
- Given the obvious loop above, we have $O(\vert V \vert^3)$


#### Bi-Directional Search for Single-Pair Shortest Path
- The common application of Dijkstra is to use **bi-directional search**
- The core idea is to run two Dijkstra searches simultaneously
	- Execute a forward search from source $s$ 
	- Execute a backward search from source $d$ 
	- Terminate when the frontiers meet.
- Future me please make sure that you fucking read this is SPSP and not SSSP and sit here for 30 mins confused for no reason. 
- For a roughly uniform branching factor $b$ and a shortest path depth $d$ from $s$ to $d$, have roughly $b^d$ steps taken with standard dijkstra.
- This bi-directional approach for SPSP gives $2b^{d/2}$ as each only goes $d/2$ steps deep.
	- Thus gives massive saving in practice for certain graphs, with same complexity, and less steps taken overall (loosely $n → √ n$ )





