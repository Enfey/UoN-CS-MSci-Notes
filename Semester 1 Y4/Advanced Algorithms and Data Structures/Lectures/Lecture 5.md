## Priority Queue ADT
- Sometimes known as called a **Heap** (note that the memory heap is not an instantiation of this ADT)
	- A heap is the most common implementation of the priority queue ADT, so much so they are often used interchangeably.
- This ADT defines a collection of *unique* **keys,** *optionally* paired with **values.**
	- Unique $KV, V$ optional
- We have no interest in searching this structure.
- We want to add elements, and peek at/extract the *minimum*(**min-heap**) or *maximum*(**max-heap**) element efficiently.
- We have the following operations:
	- $empty()$ - instantiates a new priority queue
	- $isEmpty()$ - tests whether the priority queue is empty
	- $insert(k)$ - inserts a new key $k$ 
	- $min()$ - returns the smallest key currently in the queue - peek
	- $extract()$ - *removes* and returns the smallest key

### Intuition and Use Cases
- Picture a physical pile:
	![](Pasted%20image%2020261112205721.png)
- Placing something on top is easy, and taking off the top item is easy. 
- Retrieving a specific item is hard. 
- A better example is hospital triage. 
	- Patients arrive in any order, and the most urgent is always seen next, without any need to search for a specific patient in the ordering. 
- Thus we would queue the patients as they order with respect to their priority, which becomes their keys e.g., severity level.
- Some examples of real world applications of this include:
	- Service industry in general e.g., table management.
	- Dijkstra(and other graph algorithms) - always expand the closest unvisited vertex next, and this is maintained in a priority queue.
		- Many algorithms use a priority queue to explore the most promising path.
	- Live scheduling algorithms
		- CPU task scheduling specifically uses priority queues to decrease latency in execution, minimising the latency from when a process first had execution to when it last has execution, rather than in arrival order specifically.
	- Packet forwarding
		- Routers use priority queuing for quality of service, forwarding high-priority data packets e.g., unordered streaming packets or VoIP, ahead of torrenting or standard file downloads.

### Extra Operations
- We typically define a few extra abstract operations:
	- $merge(PQ_A, PQ_B)$ 
		- Combines two compatible priority queues into one e.g., the separate scheduling lists of a multi-core architecture for more efficient dispatch of jobs.
	- $decreaseKey(pointer, newKey)$
		- Lowers the key of an element already in the priority queue.
		- In a min-heap, this makes the element more urgent, vice-versa for a max-heap/PQ.
		- This is useful in some algorithms/scenarios
			- E.g., we have some cpu job who no longer performs interrupts/IO; more latency is now forgiveable, so we decrease the key (max-heap) to make the job less urgent.
				- Obviously speaking theoretically here.
		- A pointer to the node to change the key of is *required* to make this operation efficient in practice, as there is no efficient random access for the typical heap implementation, which would make this operation $Θ(n)$

### Naive Realisations
- Some naive instantiations of a PQ could be:
	- **Unordered List**
	- **Ordered List**
	- **Balanced Binary Search Tree**
#### Unordered list PQ
- We would have
	- $empty()$ - $[ \ \ ] \to \Theta (1)$  
	- $isEmpty()$ - test if the list is $[\ \ ] \to \Theta(1)$ 
	- $insert(k)$ - append $k \to \Theta(1)$
	- $min(k)$ - search list for minimum key $\to \Theta(1)$
	- $extract(k)$ - find minimum, repair link (deletion) $\to \Theta(1)$ 
- This is essentially a lazy approach, where no order according to the priorities/keys is preserved on insertion, and we defer the actual semantics of priorities to $min$ and $extract$ which gives $\Theta(1)$ for what are the most common operations.
#### Ordered list PQ
- In this case:
	- The **minimum** is now the the first/head of the list: $min(k)$ and $extract(k)$ become $\Theta(1)$ 
	- However, insert must now put the new element in the right place, walking through the list, $\Theta(n)$ 
		- In an array we can find the position in $O(log \ n)$, but shifting the elements along is still $\Theta(n)$
		- In a linked list we cannot binary search, so its $\Theta(n)$ anyway, but has more storage constraints.
- This is the eager approach to ordering, where we maintain structure by keeping the $min$ element(s) at the head(assuming we have duplicate keys)
	- The lecture says assume we do not, but in practice we always have duplicates keys.
- The cost then is now placed on initial insertion, as it must maintain this structure to ensure that $min$ and $extract$ are $\Theta(1)$

#### Balanced binary search tree PQ
- Insert, minimum, and extract can be done in $O(log \ n)$
	- Keeps the full sorted order of every element at all times so the complexity is merely the tree height, which is $log \ n$ where the tree is balanced.
- However, since we're not interested in searching the PQ(ideally), we'd like to see if we could do better than this, especially for $min$ and $extract$
	- Though we could always of course, augment the BST to keep a pointer to the $min$ element
	- Insertions still remain $\Theta(log \ n)$ as they sit in the far left subtree, $d = h$ 
- The tree is overkill considering we don't need traversals, successors/predecessors. 
	- The ADT is relatively simple.
- Can we do better on **min/extract**?

### Using heaps to sort lists
- We can envision two operations:
	1. $listHeap$ 
		- Insert every element into the list into a heap.
			![](Pasted%20image%2020261112223139.png)
	2. $heapList$
		- Call $extract()$ until the list is empty, $append()$ each result to a new list.
			![](Pasted%20image%2020261112223155.png)
- Combining these two operations effectively sorts a list $L$.
- In practice heapsort is usually done a bit differently, slightly more efficient and in-place without creating 2 separate data structures that retain the same information.
	- But this works and has optimal complexity.
- The sorting algorithm you get though, depends on the priority queue implementation.
	- Of course one can use heaps, but say you use an unordered list, each insertion will be $\Theta(1)$ whereas with an ordered list it would be $\Theta(n)$
		- The extractions are technically not needed when we use an ordered list, preservation of the order has been done by $insert(k)$; $listHeap$ is the identity, much like $heapList$ is the identity for unordered lists.
	- So the underlying implementation of the PQ affects this algorithms real-world performance.
- The cost is $n$ inserts + $n$ extracts (append is dominated):
	![](Pasted%20image%2020261112223717.png)

## Binary Heaps
### Tree Completeness
- There are several definitions pertaining to a tree being complete.
	1. **Perfect** trees
		- All internal nodes have 2 (or whatever the arity is) children, and all leaf nodes are at the same depth $d$
	2. **Complete** trees
		- Every tree level is full, except possibly the last level, which is filled from the left.
- Every *perfect* tree is also a *complete* tree
- For both perfect and complete trees, we have $h = \Theta(log \ n)$ 
- We require that heaps are **complete** when represented as trees. They need not be perfect.

### The Heap Property
- **Heap property**: the key of a given node is $\geq$ it's parent's key
- This is for a min-heap; for a max-heap the key of a node is $\leq$ its parent's key.
- A valid min-heap can be seen below:
	![](Pasted%20image%2020261112225405.png)
- A valid-max heap can be seen below:
	![](Pasted%20image%2020261112225411.png)
- A heap which violates the heap property can be seen below:
	![](Pasted%20image%2020261112225436.png)
	- And is in fact a perfect binary search tree.
- An incomplete tree can be seen below:
	![](Pasted%20image%2020261112225515.png)
- Thus a binary heap preserves **both** *completeness* and *the heap property*.
	- The heap property is deliberately simple; this has the following consequences:
		- **Partial ordering**- two siblings can be in either order providing they exceed or equal the parent. Because of this, searching for a key is $\Theta(n)$ as a comparison does not halve the search space.
		- **Deeper does not mean bigger** - in the valid min-heap, $5$ is a grandchild of the root, yet it is smaller than 7. The heap property is still preserved because $5$ exceeds $4$.
- A heap is sorted **top to bottom**, whereas a BST is sorted **left to right.**


### Implementation as an array
- **Binary Heaps** can be implemented as arrays, with parent-child links made implicit by indexing, instead of maintaining pointers.
- We write the nodes out level by level, left to right
	- Because the tree is complete, there are no gaps, so $n$ keys fill $A[0..n-1]$ exactly.
- The tree links become arithmetical(assuming we index from 0):$$A[k] \leq A[2k+1]$$
$$A[k] \leq A[2k+2]$$
- The children of index $k$ are $2k+1$ and $2k+2$
- The parent of index $k$ is $[(k-1)/2]$ 
- The reason we have $2k+1$ is because the $k$ nodes before index $k$ each have 2 children, filling indices $1$ to $2k$, so $k's$ children come right after them at $2k+1$ and $2k+2$ 
	- Note that $k$ is the index.
- The use of an array fits very well:
	- The next free slot in the tree is merely $A[n]$, easily known to us at all times, and is necessary for *insertion*
		- Placing a key here allows the tree to preserve its shape automatically(due to how we index)(providing we preserve the order/heap property).
	- The last node in the tree is $A[n-1]$, easily known to us at all times, and is necessary for *extraction*.

### Implicit Relationships and Data Structures
- There are different definitions:
	- **Explicit**
		- Relationships between elements are encoded directly.
		- E.g., each node has pointer to children.
	- **Implicit**
		- Relationships between elements are encoded indirectly via *some rule*
		- E.g., element ordering, index arithmetic
			- Thus our binary heap implementation is **implicit**
		- Usually this implies they use $O(1)$ extra memory - does not grow (e.g., don't need to add more rules as we run the algo live) (beyond storing the $n$ data) 
			- This is important as if a data structure has implicit relationships. If something is implicit, it is also both succinct and compact.
			- Something with explicit relationships naturally does not use $O(1)$ extra memory and is either succinct or compact.
	- **Succinct**
		- A **succinct** data structure uses $o(M)$ extra memory, with $M$ = "informational-theoretical minimum memory to store the data, while still allowing for efficient operations".
			- Thus the overhead grows strictly slower than this bound, and its share of $M$ tends toward $0$ as $M$ grows.
	- **Compact**
		- A **compact** data structures uses $O(M)$ extra memory
			- The overhead's share stays at some fixed proportion and does not shrink, always wasting the same fraction. 
- For example:
	- **Flat OA Hashmap** (explicit and compact)
		- Keeps everything in singular array is slot, when taken, probes via some probing sequence/scheme, other slots
		- There are no separate nodes or pointers
		- But has to track load factor to avoid long probing sequences, typically 75%
		- The overhead then, stays fixed, as whatever the remaining portion of the load factor is gets filled
		- While it doesn't have a relationship that involves extra memory, the fact this structure is **compact** means it cannot be implicit (as implicit also has consequences for memory overhead).

### Insertion and Extraction
- Both of these operations follow the same pattern when applied to a heap: 
	- Keep the **shape complete first** *then* **repair the ordering** (along a single path through the tree that we have affected)
- **Insertion**
	- Put the new key in the next free slot
		![](Pasted%20image%2020261112235748.png)
	- In an array representation this is $A[n]$ ; the tree keeps its shape automatically, as the shape comes from the array representation.
	- The heap property can fail between the new key and its parent. 
	- $bubble-up(i)$ compares it with its parent, and swaps it if it is smaller (min-heap), repeating until the parent is smaller than the node we're inserting, or we reach the root.
		![](Pasted%20image%2020261112235755.png)
- **Extraction**
	- The minimum is at $A[0]$ 
	- We cannot just remove it, because that would leave a hole.
	- Instead we move the **last** element into the root, which keeps the shape complete. 
	- However, because it came from the bottom that element breaks the heap property as it will be larger than the immediate children of $root$
		![](Pasted%20image%2020261113000505.png)
	- $sift-down$ swaps the new root with its smaller child, repeating until it is $<=$ than its children, or we swap with a leaf node.
		- Swapping with the larger one in any instance would create a heap property violation, as the parent would exceed the other sibling.
	![](Pasted%20image%2020261113013900.png)

#### Complexity of Insertion
- The worst case is still $\Theta(log \ n)$, as if the newly inserted key is smaller than everything, we will traverse the tree height $2^h$, giving us $\Theta(log \ n)$ 
- The average case however is $\Theta(1)$ 
	- We assume that the keys are random however, and are uniformly distributed.
- The intuition:
	- About half of the nodes in a complete tree are leaves.
		- The sum of a tree shows that the number of nodes in a given level is double the prior level
	- Thus the key to be inserted has a 50% probability to already belonging at the leaf level, in which case it does not move.
	- If it does, the same argument applies at the next level; 50% chance it stops there, as the number of nodes only decreases as you go further up the tree comparing to parents to preserve the heap property.
- $Extract$ is still $\Theta(log \ n)$ average however, because we take a key that was already at the bottom, and is thus likely to be large, and we have to sift it downward which is likely to traverse a large portion of the tree, as the larger nodes are naturally concentrated near the bottom...
- Note that while the array itself is compact, a path through it jumps from index $k$ to $2k+1$
	- For a large heap implementation, consecutive levels sit far apart in memory, so each step can result in cache misses quite easily.


### Heapify
- Transforming an arbitrary array into a min-heap in place is called **heapifying**
- This is quite a common operation:
	![](Pasted%20image%2020261113015803.png)
- Everything from $n/2$ onwards is a leaf, and $n/2-1$ yields the first non-leaf element.
	- Picture this leftward, goes onto the level above from where the node $n$ is situated, and then reads leftward.
- **Why do we do sift-down?** 
	- $sift-down$ on its own swaps an element $i$ with its immediate children, swapping with the smaller child if $A[i]$ is bigger.
	- This of course only works if both of $i$'s subtrees are valid heaps
	- Because the leaves are the base case and thus a valid heap (and have no ordering imposed on them) we start from the level above
	- The problem with the ordering can thus only be with that initial parent, and each call to $sift-down$ ensures that $A[i]$ ends up in the correct position
	- We do this continually for all elements that are not-arrays until we have worked through the entire array.
	- This works because the **heap property is local, not global**

#### Example
![](Pasted%20image%2020261113020831.png)
	Arbitrary Array
![](Pasted%20image%2020261113020909.png)
	$6-1 = 5$ 
	$5/2 = 2.5$, round down to index $2$ thus select 8 and invoke $sift-down$
![](Pasted%20image%2020261113030318.png)
	 $5-1 = 4$, $4/2 = 2$ = element we just did so skip
	 $4-1$ = $3$, $3/2$ = 1, so select $3$ and invoke $sift-down$.
![](Pasted%20image%2020261113030658.png)
	$3-1$ skipped, already dealt with index $1$
	$2-1$ = $1$, $1/2$ = $0.5$ = $0$ thus select the root and invoke $sift-down$
- Remember we get the parent of the final node, and then count backwards from that index as that is when the levels above the leaves start that we actually need to sift down from to preserve the heap property.
#### Complexity
- There are roughly $O(n)$ calls to an operation whose worst case is $O(log \ n)$ 
- This is however an overestimate.
	- Consider that 50% of the tree is the leaves, and thus these are indices that $sift-down$ never works on.
	- Each step of sift-down moves the key down one level, which is a constant amount of work.
	- A sift-down on a node of height $h$ costs at most $h$ steps
		![](Pasted%20image%2020261113033134.png)
		- The root node here has height $h$ and thus can take at most $h$ steps
	- There are around $n/2$ calls, and if each cost $log \ n$ steps you'd get $O(n \ log \ n)$ 
	- However, only the root truly has $O(log \ n)$ worst case, and most nodes are concentrated near the bottom and thus can only move a step or two.
	![](Pasted%20image%2020261113033332.png)
		The naive bound would be 7 calls x 3 (h) = 21
		11 is notably less than $n$
	- To generalise: $$T = 1 \frac{n}{4} + 2 \frac{n}{8} + 3 \frac{n}{16}+ \dots$$
	- Each level has half as many nodes as the one below it. With $n/2$ leaves, $n/4$ have height 1 and so on and so forth, and $h$ directly informs the steps $sift-down$ takes.
	- Thus:
		$$=\frac{1}{2} \sum_{i=1}^h i \cdot 2^{-i} \leq n$$
	We have $O(n)$



### Order property in Heaps and BSTs
- The heap property is said to be **local**
	- Given an arbitrary node $n$.
		- Its ancestors are smaller
		- Its descendants are larger
		- Relationship to any other key, or any general statement is indeterminate.
		- The ordering is vertical, every node on the direct path above $n$ is smaller, and every node on the direct path below i.e., dominates $n$ is larger, with no relationship between left and right subtrees.
		- An inorder traversal would be arbitrary. 
- In contrast, the BST property is said to be **global**
	- For an arbitrary node $n$
		- Keys that come before *inorder traversal* are all smaller
			- Every single key for a node $n$ in $n$'s left subtree is smaller than it, and likewise for the right subtree.
		- Keys that come after inorder traversal are larger
		- This holds for the entire tree, with horizontal ordering
![](Pasted%20image%2020261220013150.png)



### Complexity Overview
![](Pasted%20image%2020261220013700.png)
- **Insert** (worst)
	- Both maintain $\Theta(log \ n)$ for the worst case
	- In a BBST this would be comparisons equivalent to $h$ and left or right traversal depending on the outcome of said comparison, arriving at the leaves, with a rebalance if necessary.
	- In a Heap, this is equivalent to an insertion at the leaves and inserting upwards/bubbling up to restore the heap property, reaching the root. 
- **Insert** (avg)
	- A balanced BST on the avg case still must find the appropriate position in the globally ordered tree whose elements at level $j$ are $2^j$; we must compare against more elements to reach where it is likely, assuming uniformly distributed keys, than a binary heap, as the keys are concentrated near the bottom of the tree. 
	- A min-heap maintains $\Theta(1)$, assuming randomly distributed keys as there is already a 50% chance of being in the correct position (no ordering imposed on leaves), with 50% chance again at next level, the probability. Amortised yields this complexity.
- **Search**(worst)
	- BBST - there is ordering with respect to subtrees, and this is global, meaning each comparison effectively halves the search space, yielding $\Theta (log n)$ 
	- Min-heap - says nothing about which path to take to find $n$ as it is ordered vertically; we only know that descendants are greater than ancestors, and assuming uniform key distribution, it is likely our key is toward the bottom of the tree.
- **Min/Max**(worst)
	- BBST - Without augmentation, this is $\Theta(log \ n)$ as the min/max will always be the leftmost/rightmost node of the leftmost/rightmost subtree. 
		- With augmentation we have $\Theta(1)$ as we simply maintain a pointer to the relevant min/max element and update it on insertion/deletion. 
	- Min-heap/max-heap - a heap always has its minimum or maximum at the root, and is always $A[0]$ giving $\Theta(1)$.
		- Given the above augmentation, there is no asymptotic advantage of a heap. The benefit is mostly in insertion.
- **Extract** (worst)
	- BBST - Assuming augmentation, we have the pointer for the BST, but need to repair the tree's balance and update the pointer. The tree balance is $\Theta (log \ n)$ in the worst case.
	- Min-heap - $A[0]$, then move the final element into the root, delete the final array element, and perform $sift-down$, which in the worst case takes the root back down a leaf node, which is proportional to the tree height giving $\Theta (log n)$ 
- **Merge** (worst)
	- BBST - traverse the two trees, combine their elements, construct a new balanced BST. Take $A$ and $B$, containing $n$ and $m$ elements. We traverse each in-order giving $O(n + m)$, and then merge giving $O(n+m)$ (two pointers), then construct a BST given the array, also giving $O(n+m)$ and as such is linear $\Theta (n)$.
	- Min-heap - concat the underlaying arrays and perform heapify. Via the heapify complexity discussed prior, we have $\Theta (n)$
Benefit in insertion, loses on search, equal on min/max funnily enough w/augmentation. There is better caching due to the array representation i.e., 50% of the nodes are stored flat next to one another, and so can all be grabbed in one cache line. Not to say you can't implement a BST via an array, but maintaining the array representation under arbitrary insertions and deletions is more difficult than it is with heaps as the completeness invariant mandate exactly that insertions/deletions occur from specific portions of the heap (root and leaves).

## Stabbing & Windowing Queries, Interval Trees
### Dealing with intervasls
- An interval is a range of values denoted by two endpoints $$ I = [l, r]$$
- E.g., a booking from 10:00 to 11:00 is an interval, and a point is simply a discrete value within that interval
	- E.g., given timestamped events report those between 10-11am (i.e., identify and report the discretised instances of said events)
- There are two independent questions:
	1. Are we storing points or intervals?
		NOTE: the *plural.*
	2. Are we querying with a point or an interval?
- This gives $2^2 = 4$ possibilities:
	- Store *points* $P$
		- Point query $q$
			- **Point search**
			- Report whether $q \in P$
		- Interval query $Q$
			- **Windowing query**
			- Report $\{p \in P \ \vert \ p \in Q\}$
			- Identify which points in $P$ appear in interval $Q$
	- Store *intervals* $\mathcal{I}$
		- Point query $q$
			- **Stabbing query**
			- Report $\{I \in \mathcal{I} \ \vert \ q \in I\}$ 
			- Identify whether point $I$ appears in any of the interval's denoted $I$
		- Interval query $Q$
			- **Overlaps**
			- Report $\{I \in \mathcal{I} \ \vert \ I \cap Q \neq 0\}$
			- Identify whether there is overlap between input interval $Q$ and any interval $I \in \mathcal{I}$ 
- We are already familiar with point queries e.g., BST searching = $q \in P$, linear searching array etc.

### Windowing queries
- For windowing queries, we wish to determine whether which points in $P$ (stored) appear in the input intervals, i.e., the windows.
- We seek to find every point within the interval that is also within $P$.
- A natural option is to to store $P$ in a BBST, and use a ***pruned traversal.***
	- Consider a node with key $x$ and a query interval $[l, r]$
	- The decision to explore the left subtree of $x$ is $l \leq x$
	- The decision to explore the right subtree of $x$ is $r \geq x$ 
	- We report the current node if $l \leq x \leq r$
	- Doing this means we only visit the relevant parts of the tree; we do not traverse points that are not relevant to the interval bounds, and report those points that sit within the interval via the traversal bounded by $l$ and $r$
- The cost of such a query is $O(log \ n + k)$
	- $log \ n$ via the search paths to the two range boundaries with average length $log \ n$
	- $k$ as the size of the output; all nodes inside the range are reported, thus yielding the overlap between $Q$ and $P$
![](Pasted%20image%2020261220061141.png)

### Central Interval Trees
- For stabbing/overlap queries, there are a number of possible data structures one may wish to use
- The classic data structure for a static collection of intervals $\mathcal{I}$ is the central interval tree
- The central interval tree maintains the following structure:
	![](Pasted%20image%2020261220063913.png)
	Using the following collection:$$[1,4], [3,8], [6,11], [9,13]$$
	We have:
	![](Pasted%20image%2020261220064012.png)
	- Each node contains the set of intervals that cross its center.
	- The midpoints is the *median* of the midpoints of the intervals of the recursive call (see below).
	- $by\_left$  denotes intervals sorted leftward, ascending, that are beneath this node, and cross the midpoint.
		- E.g., $[3, 8], [6, 11]$
	- $by\_right$ denotes intervals sorted rightward, descending, that are beneath this node, and cross the midpoint.
		- E.g., $[6, 11], [3, 8]$
	- The left and right subtrees $L$ and $R$ contain intervals entirely below and above the midpoint ($7$), respectively.
#### Construction explanation
![](Pasted%20image%2020261220064629.png)
- Fairly elementary; derive the midpoint initialise a node, maintain a worklist of left and right intervals depending on comparison of the hi/lo of domain described by given interval $I$.
- If the interval contains the center, then append to by_left and by_right as a tuple
	- Sort by_left and by_right in ascending and descending order, respectively
- Recurse to build the rest of the tree with the left and right worklists.

#### Construction example
![](Pasted%20image%2020261220232941.png)
Take all of the interval midpoints with $n = 7$
We have an odd number of intervals, thus the middling midpoint $6.5$ is the median of all the input intervals
![](Pasted%20image%2020261220233132.png)
There are two intervals containing $6.5$ in the center; they are appended to $by\_left$ and $by\_right$ and sorted, respectively.
![](Pasted%20image%2020261220233239.png)
$left\_intervals$ is denoted above, with $2.5$ as the midpoint, giving the following:
![](Pasted%20image%2020261220233324.png)
![](Pasted%20image%2020261220233402.png)
We repeat this process; note that on the left subtree, using the input intervals $(1,2)$ and $(3, 6)$ they are further split, into left and right interval list/subtree, and do not form a chain.

#### Stabbing
- Given a point $p$ we seek to find which intervals $I_0, I_1, ... I_n$ that contain $p$
- Given $8.5$ = $p$ and the tree above with the root center as $6.5$, we perform comparisons on the center.
	- There are 3 possible cases:
		1. $p = 6.5$
		2. $p > 6.5$ 
		3. $p < 6.5$ 
- We know that $p > 6.5$; as such we examine $by\_right$ containing the intervals sorted by right endpoint, descending. 
	- $(2,12)$ contains $8.5$
- We then recurse into the right tree, and repeat (though of course this is a leaf node in this example)
#### Overlap
- Given an interval $Q = [l, r]$ we seek to find which intervals $I_0, I_1, ..., I_n$ that have some overlap with $Q$, $Q \cap I \in \mathcal{I} \neq \emptyset$ 
- Thus they overlap where at least one point is shared. 
- At each node, we compare the query interval $Q$ against the centre:
	- There are 3 possible cases:
		1. $Q \lt c$ 
			Examine $by\_left$. Then recurse left.
		2. $Q \gt c$
			Examine $by\_right$. Then recurse right.
		3. $c \in Q$ i.e., $l \leq c \leq r$
			Every interval stored at this node crosses $c$, and $c$ is in the query interval, therefore every interval stored at this node must overlap the query interval. We return every interval stored at the node, recurse into the left subtree, and recurse into the right subtree, as we cannot eliminate any portion of the search space.


### Complexity
- **Stabbing/overlap** - $O(log \ n + k)$ 
	- $n$ = number of intervals stored in the tree.
	- $k$ = number of intervals that overlap the query interval, printing/accumulated.
	- Naturally in the average case these operations are proportional to the tree height as they are constructed with the BST property in mind. 
	- For a stabbing query, you visit only one child at each level, but with an overlap query, you may visit both children, but the amortised cost remains to be $O(log \ n)$ 
	- *Output sensitive complexity* - the running time depends partially on how many results the query actually produces.
- **Construction**
	- At each recursive call we choose the median of the input interval midpoints, splitting them s.t. the left nor right subtree can receive more than approx. half of the intervals, bounding the height to $log_2 \ n$
	- We have $O(n \ log \ n)$ sorting work for by_left and by_right, giving $O(n \ log^2 \ n)$ yeah i cba working this out by hand i trust it fr.
	- $O(n \ log^2 \ n)$
- **Storage** $O(n)$ 
	- Each interval is stored exactly twice (by_left, by_right).
	- $2n$, but ignore the constant factor of course.


NOTE: by_left and by_right is important, as we stop as soon as the query input e.g., a point, or an interval, becomes greater than the left endpoint, or less than the right endpoint, for by_left and by_right, respectively. 