

<h1>Skiplists ‐ an efficient Sorted Set</h1>
<h3>Introduction:</h3>
<p align="left">
A <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SkiplistSSet.java">SkiplistSSet</a> uses a skiplist structure to implement the <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SSet.java">SSet</a> interface. Used this way, the list L<sub>0</sub> stores elements of the SSet in sorted order. The find(x) method follows the search path for the smallest value, y, where y≥x.
<p>
<p align="left">
Following the search path for y is straightforward: when positioned at some node, u, in L<sub>r</sub>, we look to the right at u.next[i]. If x > u.next[i].x, then we step to the right in L<sub>r</sub>; else, we move down into L<sub>r-1</sub>. Each step (regardless of direction) only takes constant time; so, by Lemma Skip.1, the expected running time of find(x) is O(logn).
</p>
<h3>Adding:</h3>
<p align="left">
Before we can add an element, we need to simulate tossing coins to determine the height, k, of a new node. To do this we pick a random integer, z, and count the number of trailing 1's in the binary representation of z. It should be noted that this method is not an exact replication of the coin-tossing experiment as the value of k will always be less than the number of bits in an <a href="https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html">int</a>. Nevertheless, this has a negligable impact unless the number of elements in the structure is greater than 2<sup>32</sup> = 4294967296.
</p>
<p align="left">
To implement the add(x) method, we search for x and then splice x into a few lists L<sub>0</sub>,...,L<sub>k</sub>, where k is selected using the above (pickHeight()) method. The least complicated way of achieving this is to use an array, stack, that tracks the nodes at which the search path goes down from the some list L<sub>r</sub> into L<sub>r-1</sub>. More accurately, stack[r] is the node in L<sub>r</sub> where the search path proceeded into L<sub>r-1</sub>. The nodes being modified to insert x are the nodes stack[0],...,stack[k] (See Fig.1).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/0465575f-381e-4fd4-9654-562ec146f153" alt="skiplistSearchPath"></p>
Removing an element is achieved in a similar manner, but without the need for stack to track the search path. The removal can be achieved as we follow the search path. We search for x afn each time the search moves down from a node, u, we check if u.next=x and id so, we splice u out of the list (see Fig.2).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/fd8a9721-1947-4af1-9df4-65b16da27291" alt="skiplistSSetRemoving"></p>
</p>
<h3>Summary:</h3>
<p align="left">The following theorem summarizes the performance of skiplists when implementing sorted sets:</p>
<h4>Theorem SkipSSet.1</h4>
<p align="left">
SkiplistSSet implements the SSet interface. A SkiplistSSet supports the operations add(x), remove(x), and find(x) in O(logn) expected time per operation.
</p>