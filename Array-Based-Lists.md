# Array-Based Lists
<p align="left">
Study of implementations of the List and Queue interfaces where the underlying data is stored in an array, called the backing array. The following table summarizes the running times of operations for the data structures:
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/f1a18303-ccee-48da-870e-d7800397b787" alt="table of operations">
</p>
<p align="left">
Data structures that work by storing data in a single array have many advantages and limitations in common:
<ul>
<li>Arrays offer constant time access to any value in the array. This is what allows get(x) and set(i,x) to run in constant time. </li>
<li>Arrays are not very dynamic. Adding or removing an element near the middle of a list means that a large number of elements in the array need to be shifted to make room for the newly added element or to fill in the gap created by the deleted element. This is why the operations add(i, x) and remove(i) have running times dependent on n and i.</li>
<li>Arrays cannot expand or shrink. When the number of elements in the data structure exceeds the size of the backing array, a new array needs to be allocated and the data from the old array needs to be copied into the new array. This is an expensive operation,</li>
</ul>
</p>
<p align="left">
The third point is important. The running times cited in the above table do not include the cost associated with growing and shrinking the backing array. Wre will see that, if carefully managed, the cost of growing and shrinking the backing array does not add much to the cost of an average operation. More precisely, if we start with an empty data structure, and perform any sequence of m add(i,x) or remove(i) operations, then the total cost of growing and shrinking the backing array, over the entire sequence of m operations is O(m). Although some individual operations are more expensive, the amortized cost, when amortized over all m operations, is only O(1) per operation.
</p>

<h2>Subsections</h2>

<p align="left">
<ul>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Fast-Array-Stack">FastArrayStack</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Queue">ArrayQueue</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Dual-Array-Deque">DualArrayDeque</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Rootish-Array-Stack">RootishArrayStack</a></li>
</ul>
</p>