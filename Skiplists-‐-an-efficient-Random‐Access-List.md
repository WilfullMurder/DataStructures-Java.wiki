<h1>Skiplists ‐ an efficient Random‐Access List</h1>
<h3>Introduction:</h3>
<p align="left">
A <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SkiplistList.java">SkiplistList</a> implements the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface using a skiplist structure. In a SkiplistList, L<sub>0</sub> contains the elements of the list in the order in which they appear in the list. As in a <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SkiplistSSet.java">SkiplistSSEt</a>, elements can be added, removed and accessed in O(logn) time.
</p>
<p align="left">
To make this happen, we need a way to track the search path for the ith element in L<sub>0</sub>. The simplest method would be to define the notion of an edge in some list, L<sub>r</sub>. We define the length of every edge in L<sub>0</sub> as 1. So, the length of an edge, e, in L<sub>r</sub>, r>0, is defined as the sum of lengths of the edges below e in L<sub>r-1</sub>. Correspondingly, the length of e is the number of edges in L<sub>0</sub> below e (see Fig.1). Since the edges of skiplists are stored in arrays, the lengths can be stored the same way.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b11fb992-5e0d-4e98-a3b0-ece7d7aef02f" alt="skiplistListEdges"></p>
<h3>Getting & Setting:</h3>
This definition of length has a useful property in that, if we are presently at a node at position, j, in L<sub>0</sub> and we follow an edge of length, ℓ, then we move to a node at position j+ℓ in L<sub>0</sub>. So, while following a search path, we can track the position, j, of the current node in L<sub>0</sub>. Correspondingly, if we are at a node, u, in L<sub>r</sub>, we traverse right if j plus the length of the edge u.next[r] is less than i. Else, we go down into L<sub>r-1</sub>.
</p>
<p align="left">
As the most difficult aspect of the operations get(i) and set(i,x) is locating the ith node in L<sub>0</sub>, these operations run in O(logn) time.
</p>
<h3>Adding & Removing:</h3>
<p align="left">
Adding an element to a SkiplistList at a position, i, is straightforward in itself. In contrast with a SkiplistSSet, we are confident that a new node will genuinely be added, so we can cover the addition simultaneously with the search for the new node's location. Firstly, we pick the height, k, of the newly inserted node, w, and then follow the search path for i. Any time the search path moves down from L<sub>r</sub> with r≤k, we splice w into L<sub>r</sub>. Only taking care to ensure that the lengths of edges are updated correctly (see Fig.2).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/a9b9f31b-baa2-49d8-a998-4e554e64e7f0" alt="skiplistListAdding"></p>
It should be noted that, each time the search path travels down at a node, u, in L<sub>r</sub>, the length of the edge u.next[r] increases by one, since we are adding an element below that edge posituin at i. Splicing the node, w, between nodes, u and z, is illustrated in Fig.3. When following the search path we are already keeping track of the position, j, of u in L<sub>0</sub>. So, we know that the length of the edge u to w is i-j. Due to this we can deduce the length of the edge w to z from the length, ℓ, of the edge u to z. Thus, we can splice in w and update the lengths of the edges in constant time.
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/364204ee-f490-432c-85ab-b13de2ceb653" alt="skiplistSplicingWithEdge">
</p>
</p>
<p align="left">
In order to implement the remove(i) operation we follow the search path for the node at position i. Whenever the search path takes a step down from a node, u, at level, r, we decrement the length of the edge leaving u at that level. We simultaneously check if u.next[r] is the element of rank i and, if it is, we splice it out of the list at that level (see  Fig.4).
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9adfe6ea-3f61-4ebf-8b8f-50844dfe2bb2" alt="skiplistListRemovingElem">
</p>
</p>
<h3>Summary:</h3>
<p align="left">The following theorem summarizes the performance of the SkiplistList data structure</p>
<h4>Theorem SkipList.1</h4>
<p align="left">A SkiplistList implements the List interface. A SkiplistList supports operations get(i), set(i,x), add(i,x), and remove(i) in O(logn) expected time per operation.</p>