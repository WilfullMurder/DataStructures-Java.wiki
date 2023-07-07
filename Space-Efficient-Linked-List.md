<h1>Space Efficient Linked List</h1>
<h3>Introduction:</h3>
<p align="left">
A downside of <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Linked-Lists">linked lists</a> (other than access times on deep elements) is their space usage. Every node in a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">DoublyLinkedList</a> requires two ancillary references to the next and previous nodes in the list. Two fields in a <a href="">node</a> are specifically dedicated to list maintainence, and only one field is used for data.
</p>
<p align="left">
A simple idea for reducing the wasted space is implemented in the SpaceEfficientLinkedList. Instead of storing individual elements in a DoublyLinkedList, we store a block (array) that encompasses several items. Moer accurately, a SpaceEfficientLinkedList is <a href="https://en.wikipedia.org/wiki/Parameter_(computer_programming)">parameterised</a> by a block of size b. Every node in a SpaceEfficientLinkedList stores a block that can hold up to b+1 elements.
</p>
<p align="left">
For rationale that will be clarified later, it will be useful if we can use <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Interfaces">Deque</a> operations on each block. The data structure chosen for this is a <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SpaceEfficientLinkedList.java">boundedDeque</a>, developed from the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a> structure. The boundedDeque deviates from the ArrayDeque in one small way: When a new boundedDeque is instantiated, the size of the backing array is fixed at b+1 and never grows or shrinks. The important property of a boundedDeque is that it permits the addition or removal of elements either at the front or back in constant time, which is beneficial when elements are shifted from one block to another.
</p>




<h2></h2>
<p align="left"></p>
<a href=""></a>
<img src="" alt="">
<li></li>