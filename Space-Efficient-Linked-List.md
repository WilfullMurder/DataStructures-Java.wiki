<h1>Space Efficient Linked List</h1>
<h3>Introduction:</h3>
<p align="left">
A downside of <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Linked-Lists">linked lists</a> (other than access times on deep elements) is their space usage. Every node in a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">DoublyLinkedList</a> requires two ancillary references to the next and previous nodes in the list. Two fields in a <a href="">node</a> are specifically dedicated to list maintainence, and only one field is used for data.
</p>
<p align="left">
A simple idea for reducing the wasted space is implemented in the SpaceEfficientLinkedList. Instead of storing individual elements in a DoublyLinkedList, we store a block (array) that encompasses several items. Moer accurately, a SpaceEfficientLinkedList is <a href="https://en.wikipedia.org/wiki/Parameter_(computer_programming)">parameterised</a> by a block of size b. Every node in a SpaceEfficientLinkedList stores a block that can hold up to b+1 elements.
</p>
<p align="left">
For rationale that will be clarified later, it will be useful if we can use <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Interfaces">Deque</a> operations on each block. The data structure chosen for this is a <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SpaceEfficientLinkedList.java">boundedDeque</a>, developed from the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a> structure. The boundedDeque deviates from the ArrayDeque in one small way: When a new boundedDeque is instantiated, the size of the backing array is fixed at b+1 and never grows or shrinks. The important property of a boundedDeque is that it permits the addition or removal of elements either at the front or back in constant time, which is beneficial when elements are shifted from one block to another. So, a SpaceEfficientLinkedList is a doubly-linked list of blocks.
</p>
<h3>Space requirements<h3>
<p align="left">
A SpaceEfficientLinkedList puts tight constraints on the number of elements in a block: Excepting that a block is the last block, then that block contains at least b-1 elemetnts and at most b+1 elements. Meaning that, if a SpaceEfficientLinkedList contains n elements, then it has at most n/(b-1)+1 = O(n/b) blocks. The boundedDeque for each block contains an array of length b+1 but, for every block except the last, so, at most a constant amount of space is wasted in the array. The remaining memory used by a block is also constant. Meaning the wasted space in a SpaceEfficientLinkedList is O(b+n/b). Therefore, by choosing a value of b within a constant factor of √n, we can force the space-overhead of a SpaceEfficientLinkedList approach the √n lower bound given in <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Rootish-Array-Stack">RootishArrayStack</a>.
</p>

<h3>Finding Elements:</h3>
<p align="left">
The initial challenge with a SpaceEfficientLinkedList is finding an item with the given index, i. This is because the location of an element is comprised of two parts:
<ol>
<li>The node, u, that contains the block that contains the element with index i</li>
<li>The index, j, of the element within its block.</li>
</ol>
So, to find the block that contains a particular element, we begin much in the same manner as we do in a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">DoublyLinkedList</a>. Either we begin at the front of the list and iterate forward, or at the back of the list iterating backward, until we reach the specified node. The major difference being that, each time we move to the next node, we skip over whole blocks of elements.
</p>
<p align="left">
Recall that, with the exception of at most one block, each block contains at least b-1 elements, so each step in our search takes us b-1 elements closer to the desired element. So, searching forward, we reach the correct node after O(1+i/b) steps. Searching backward, we reach the node after O(1+(n-i)/b) steps. The algorithm takes the smaller of these two quantities based on the value of i, and so locates the item with index i in O(1+min{i,n-i}/b).
</p>
<p align="left">Once we deal with locating an item with index i, the get(i) and set(i,x) operations simply get or set a particular index within the correct block. As the running times of these operations are dictated by the find operation they also run in O(1+min{i,n-i}/b) time.</p>
<h3>Adding an Element:</h3>
<p align="left">
Adding an element to a SpaceEfficientLinkedList is a tad more complicated. If we think about the easiest option first, which would be to implement add(x), where x is added to the end of the list, it makes life easier. If the last block is full or does not exist, then we allocate a new block and append the list of blocks. As we are now confident the last block exists and is not full, we append x to the last block.
</p>
<p align="left">
The complexity comes from our desire to add to the list interior via the add(i,x) method. Firstly, we locate i to get the node, u, whose block contains the ith list item. Now, the problem is that we want to insert x into u's block, but need to be prepared for the case where u's block already contains b+1 elements, and so is full and has no room for x.
</p>
<p align="left">
So, let u<sub>0</sub>,u<sub>1</sub>,u<sub>2</sub>,... denote u, u.next, u.next.next, and so on. We explore u<sub>0</sub>,u<sub>1</sub>,u<sub>2</sub>,... looking for a node that can provide space for x. Three cases occur during our exploration (see Fig.1):
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/30ce8071-2d8f-4677-a1d8-5cada5750962" alt="SEListExplore"></p>
<ol>
<li>We quickly, in r+1≤b steps, find a node, u<sub>r</sub> whose block is not full. So, we perform r shifts of an element from one block to the next, so that free space in u<sub>r</sub> becomes free space in u<sub>0</sub>. We then insert x into u<sub>0</sub>'s block.</li>
<li>We quickly, in r+1≤b steps, run off the end of the list of blocks. In this case, we add a new empty block to the end of the list of blocks and proceed as in the first case.</li>
<li>After b steps we do not find any non-full block. In this case, u<sub>0</sub>,...,u<sub>b-1</sub> is a sequence of b blocks that each contain b+1 elements. We insert a new block u<sub>b</sub> at the end of this sequence and spread the original b(b+1) elements so that each block of u<sub>0</sub>,...,u<sub>b</sub> contains exactly b elements. Now u<sub>0</sub>'s block contains only b elements so it has room for us to insert x.</li>
</ol>
The running time of the add(i,x) operation depends on which of the three cases occurs. Cases 1 and 2 involve examining and shifting elements through at most b blocks, therefore, taking O(b) time. Howerver, case 3 involves calling the spread(u) method, which moves b(b+1) elements and takes O(b<sup>2</sup>) time. If we ignore the cost of case 3 (which we will account for later through amortization) this means that the total running time to locate i and perform insertion of x is O(b+min{i,n-i}/b).
</p>
<h3>Removing an element:</h3>
<p align="left"></p>

<h3>Amortized Analysis of Spreading and Gathering:</h3>
<p align="left"></p>
<h4>Lemma SELL.1</h4>
<p align="left"></p>
<h3>Summary:</h3>
<p align="left"></p>
<h4>Theorem SELL.1.1</h4>
<p align="left">
<ul>
<li></li>
<li></li>
</ul>
</p>



<h2></h2>
<p align="left"></p>
<a href=""></a>
<img src="" alt="">
<li></li>