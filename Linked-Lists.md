<h1>Linked Lists</h1>
<h2>Introduction</h2>
<p align="left">
In this section, we perservere with the study of <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface implementations, using pointer-based data structures as oppose to arrays. The structures are made up of nodes that contain list items. Using references (pointers), the nodes are linked together into a sequence. We first study singly-linked lists, which can implement a Stack and (FIFO) Queue operations in constant time per operation and then move on to doubly-linked lists, which can implement Deque operations in constant time (See <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Interfaces">Interfaces</a>).
</p>
<p align="left">
Linked lists have strengths and weaknesses compared to array-based implementations of the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface. The main weakness is that we lose the ability to access any element using get(i) or set(i,x) in constant time. Instead we have to iterate over the list until we reach the ith element. Whereas the main strength is that they are more dynamic: Given a reference to any list node u, we can delete u or insert a node adjacent to u in constant time, regardless of where u is in the list.
</p>
<h2>Subsections</h2>
<ul>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Singly-Linked-List">Singly Linked List</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">Doubly Linked List</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Space-Efficient-Linked-List">Space Efficient Linked List</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplist-List">Skiplist List</a></li>
</ul>