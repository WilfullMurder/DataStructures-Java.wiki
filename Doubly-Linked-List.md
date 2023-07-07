<h1>Doubly Linked List</h1>
<h3>Introduction:</h3>
<p align="left">
A DoublyLinkedList is very similar to a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Singly-Linked-List">SinglyLinkedList</a> with the exception that each <a href="https://en.wikipedia.org/wiki/Node_(computer_science)">node</a>, u, in a DoublyLinkedList has references to both the node, u.next, and the node that precedes it, u.prev.
</p>
<p align="left">
When implementing a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Singly-Linked-List">SinglyLinkedList</a>, we saw that there were, consitently, several edge cases to be concerned about. As an example, removing the last element from a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Singly-Linked-List">SinglyLinkedList</a> or adding an element to an empty <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Singly-Linked-List">SinglyLinkedList</a> requires attention to ensure that head and tail are correctly updated. Conceivably, the cleanest method of catching these edge cases in a DoublyLinkedList is to introduce a dummy <a href="https://en.wikipedia.org/wiki/Node_(computer_science)">node</a>. This being a node that does not contain any data, but is instead a placeholder so that there are no special nodes; every node has both a next and prev, with dummy acting as the node that follows the last node in the list and precedes the first node in the list. In this fashion, the nodes of the list are (doubly-)linked into a cycle, as illustrated in Fig.1. 
</p>
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b31262b1-ef65-4279-9d5e-22da6e317c81" alt=""></p>
<h3>Getting & Setting:</h3>
<p align="left">
Finding the node at a particular index in a DoublyLinkedList is straightforward; we can either start at the head of the list (dummy.next) and iterate forward, or start at the tail (dummy.prev) and iterate backward. This permits us to reach the ith node in O(1+min{i,n-i}) time.
</p>
<p align="left">
The get(i) and set(i,x) operations are also straightforward. Firstly, we find the ith node and then simply get or set its x value. As the running times of these operations is dictated by the time it takes to find the ith node, and is therefore O(1+min{i,n-i}).
</p>
<h3>Adding & Removing:</h3>
<p align="left">
If we have a reference to a node, w, in a DoublyLinkedList and we want to insert a node, u, before w, it is simply a matter of setting u.next=w, u.prev=w.prev, and then altering u.prev.next and u.next.prev (see Fig.2). Due to the dummy node, there is no need to worry about w.prev or w.next not existing.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/0ae64d1b-ddd1-409e-9599-211b380dc9df" alt="DLlistAdding"></p>
Now, implementing the list operation add(i,x) is inconsequential. We find the ith node in the list and insert a new node, u, that contains x just before it. The only non-constant part of the running time of add(i,x) is the time it takes to find the ith node. Therefore, add(i,x) also runs in O(1+min{i,n-i}) time.
</p>
<p align="left">
Removing a node, w, from the DoublyLinkedList is also straightforward. It is simply a case of adjusting the pointers at w.next and w.prev so that they skip over w. Once again, the use of the dummy node removes the need to consider any edge cases. Now the remove(i) operation is tivial. Just find the node with index i and remove it. Again, the only expensive bit of the operation is finding the ith node using the getNode(i) operation, so remove(i) also runs in O(1+min{i,n-1}) time.
</p>
<h3>Summary:</h3>
<p align="left">The following theorem summarizes the performance of the DoublyLinkedList:</p>
<h4>Theorem DLL.1:</h4>
<p align="left">
A DoublyLinkedList implements the List interface. In this implementation, the get(i), set(i,x), add(i,x), and remove(i) operations run in O(1+min{i,n-i}) time per operation.
</p>
<p align="left">
Significantly, if we ignore the cost of the getNode(i) operation, then all operations on a DoublyLinkedList take constant time. Therefore, the only expensive part of operations on a DoublyLinkedList is finding the relevant node. Once we have the relevant node, adding, removing or accessing the data at the node only takes constant time.
</p>
<p align="left">
This is incredibly incongruous to the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Based-Lists">array-based</a> List implementations. In those implementations, the relevant array item can be found in constant time. Nevertheless, addition or removal requires shifting elements in the array and, generally, takes non-constant time.
</p>
<p align="left">
Due to this, <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Linked-Lists">linked list</a> structures are advantageous in applications where references to list nodes can be obtained through external means. As an example, the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashSet.html">LinkedHashSet</a> data structure found in the Java <a href="https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html">Collections</a> Framework, wherein a set of items is stored in a doubly-linked list and the nodes of the doubly-linked list are stored in a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Hash-Tables">hash table</a>. Whenever elements are removed from a LinkedHashSet, the hash table is used to find the relevant list node in constant time and then the list node is deleted (also in constant time).
</p>