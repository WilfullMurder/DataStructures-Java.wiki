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
<h3>FIFO:</h3>
<p align="left">
A FIFO (first-in-first-out) queue, illustrated in Fig.1, removes items in the same order they were added, much in the same way a queue works in a shop. This is the most common form of queue so the qualifier FIFO is often omitted. In other places you might find that the add(x) and remove() operations are instead called enqueue(x) and dequeue(x).
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/66730d25-5cb8-476d-a0e2-be763392f9f1" alt="">
</p>
<p align="center">Fig.1: a FIFO queue</p>
<h3>Priority:</h3>
<p align="left">
A priority queue, illustrated Fig.2, always removes the smallest element from the queue, breaking ties arbitrarily. This is similar to triage in A&E, where patients are evaluated on arrival and then placed in a waiting room to be seen by a doctor based on the severity of their condition. The remove() operation on a priority queue can often be called deleteMin().
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e208759e-37e7-46db-9b16-7ba39ae476fc" alt="">
</p>
<p align="center">Fig.2: A priority queue</p>
<h3>LIFO:</h3>
<p align="left">
LIFO (last-in-first-out) is a common queueing discipline, illustrated in Fig.3. In a LIFO Queue, the most recently added element is the next one removed. This structure is so common it is know by it's own name; Stack. This is because it acts much like a stack of items, with the last item added to the stack needing to be removed before each subsequent item (think plates or chairs). Often, when discussin a Stack, the names of add(x) and remove() are changed to push(x) and pop().
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/2dec1d58-fe27-4989-9eab-21965c8b3c31" alt="">
</p>
<p align="center">Fig.3: A stack.</p>
<h3>Deque:</h3>
<p align="left">
A Deque is a generalisation of both the FIFO Queue and the Stack. It represents a sequence of elements, with a front and back. Elements can be added at the front or back of the sequence. The names of the Deque operations are self-explanatory: addFirst(x), removeFirst(), addLast(X), and removeLast(). In this case a Stack can be implemented using only addFirst(x) and removeFirst() while a FIFO Queue can be implemented using addLast(x) and removeLast().
</p>
<h2>The List Interface:</h2>
<p align="left">
The other sections won't cover these previous interfaces much. This is because they are encompassed by the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface. A List, illustrated in  Fig.4, represents a sequence, x<sub>0</sub>,...,x<sub>n-1</sub>, of values. The List interface includes the following operations:
<ol>
<li>size(): return n, the length of the list</li>
<li>get(i): return the value x<sub>i</sub></li>
<li>set(i,x): set the value of x<sub>i</sub> equal to x</li>
<li>add(i,x): add x at postion i, displacing x<sub>0</sub>,...,x<sub>n-1</sub>;</li>
<p align="left">Set x<sub>j+1</sub>, for all j∈{n-1,...,i}, increment n, and set x<sub>i</sub> = x </p>
<li>remove(i): remove the value x<sub>i</sub>, displacing x<sub>i+1</sub>,...,x<sub>n-1</sub>;</li>
<p align="left">Set x<sub>j</sub> = x<sub>j+1</sub> for all j∈{i,...,n-2} and decrment n </p>
</ol>
</p>
<p align="left">
Note that these operations are sufficient to implement the Deque interface:
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/532b8a79-3dfb-454d-bfdd-c60c5b4c5091" alt="">
</p>
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/d88c14dd-eea6-40e0-a12e-147f5ab35f6a" alt="">
<p align="center">Fig.4: A List represents a sequence indexed by 0,1,2,...,n-1.</p>
<p align="center">In this list a call to get(2) would return the value c.</p>
</p>




<h2></h2>
<p align="left"></p>
<ul>
<li></li>
</ul>
<a href=""></a>
<img src="" alt="">