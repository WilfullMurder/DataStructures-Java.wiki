<h1>Skiplists</h1>
<p align="left">
This section covers an alluring data structure which has a plethora of applications. Using a skiplist we can implement a <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> that has O(logn) time implementations of get(i), set(i,x), add(i,x), and remove(i). We can also implement a <a href="https://github.com/WilfullMurder/DataStructures-Java/blob/main/DataStructures/src/main/java/org/example/SSet.java">Sorted Set</a> in which all operations run in O(logn) expected time.
</p>
<p align="left">
The efficiency of skiplists depends on their use of randomisation. When a new element is added to a skiplist, the structure uses random "coin tosses" to determine the height of the new element. The performance of skiplists is expressed in terms of expected running times and <a href="https://en.wikipedia.org/wiki/Path_length">path lengths</a>. This expectation is appropriates the random coin tosses used by the skiplist. In the implementation, the random coin tosses used by a skiplist are simulated via pseudo-random number (or bit) generator.
</p>

<h3>Subsections:</h3>
<p align="left">
<ul>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-Basic-Structure">The basic structure</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-efficient-Sorted-Set">An efficient Sorted Set</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-efficient-Random%E2%80%90Access-List">An efficient Random-Access List</a></li>
<li><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-analysis">Analysis</a></li>
</ul>
</p>





