<h1>Interfaces</h1>
<h2Introduction:</h2>
<p align="left">
When discussing data structures, it is important to understand the difference between a data structure's interface and its implementation. An interface describes what a data structure does, while an implementation describes how the data structure does it. 
</p>
<p align="left">
An interface, sometimes also called an abstract data type, defines the set of operations supported by a data structure and the semantics, or meaning, of those operations. An interface tells us nothing about how the data structure implements these operations; it only provides a list of supported operations along with specifications about what types of arguments each operation accepts and the value returned by each operation. 
</p>
<p align="left">
A data structure implementation, on the other hand, includes the internal representation of the data structure as well as the definitions of the algorithms that implement the operations supported by the data structure. Thus, there can be many implementations of a single interface. For example, in teh <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Based-Lists">Array-Based Lists</a> section we see implementations of the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface using arrays and in the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Linked-Lists">Linked Lists</a> section we see implementations of the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface using pointer-based data structures. Each implementation uses the same interface but in different ways.
</p>
<h2>The Queue, Stack & Deque interfaces:</h2>
<p align="left">
The <a href="https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html">Queue</a> interface reperesents a collection of elements to which we can add elements and remove the next element. More precisely, the operations supported by the queue interface are
<ul>
<li>add(x): add the value x to the Queue</li>
<li>remove(): remove the next (previously added) value, y, frome the Queue and return y</li>
</ul>
Note that the remove() operation takes no argument. The Queue's queueing discipline decides which element should be removed. There are many possible queueing disciplines, the most common of which includes FIFO, priority, and LIFO.
</p>
<h3>FIFO</h3>
<p align="left">
A FIFO (first-in-first-out) queue, illustrated in Fig.1, removes items in the same order they were added, much in the same way a queue works in a shop. This is the most common form of queue so the qualifier FIFO is often omitted. In other places you might find that the add(x) and remove() operations are instead called enqueue(x) and dequeue(x).
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/66730d25-5cb8-476d-a0e2-be763392f9f1" alt="">
</p>
<p align="center">Fig.1: a FIFO queue</p>
<h3>Priority</h3>
<p align="left">
A priority queue, illustrated Fig.2, always removes the smallest element from the queue, breaking ties arbitrarily. This is similar to triage in A&E, where patients are evaluated on arrival and then placed in a waiting room to be seen by a doctor based on the severity of their condition.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e208759e-37e7-46db-9b16-7ba39ae476fc" alt="">
</p>
<p align="center">Fig.2: A priority queue</p>







<h2></h2>
<p align="left"></p>
<ul>
<li></li>
</ul>
<a href=""></a>
<img src="" alt="">