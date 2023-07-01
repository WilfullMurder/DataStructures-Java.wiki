<h1>Array Deque</h1>
<h2>Introduction:</h2>
<p align="left">
The ArrayDeque allows for efficient addition and removal at both ends of the data sequence. This structure implements the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface by using the same circular array technique used to represent an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Queue">ArrayQueue</a>,
</p>
<h2>Operations:</h2>
<h3>Getting & Setting:</h3>
<p align="left">
The get(i) and set(i,x) operations on an ArrayDeque are straightforward. They get or set the array element a[(j+i)%a.length].
</p>
<h3>Adding & Removing:</h3>
<p align="left">
The implementation of add(i,x) is a little more interesting. As usual, we first check if a is full and, if necessary, call resize() to resize a. We want this operation to be fast when i is small (close to 0) or when i is large (close to n). Therefore, we check if i < n/2. If so, we shift the elements a[0],...,a[i-1] left by one position. Otherwise (i≥n/2), we shift the elements a[0],...,a[n-1] right by one position. See Fig.1 for an illustration of add(i,x) and remove(x) operations on an ArrayDeque.
</p>
<p align="left">
By doing the shifting this way, we guarantee that add(i,x) never has to shift more than min{i,n-i} elements. Thus, the running time of the add(i,x) operation (ignoring the cost of resize() operation) is O(1 + min{i,n-i}).
</p>
<p align="left">
The implementation of the remove(i) operation is similar. It either shifts elements a[0],...,a[i-1] right by one position or shifts the elements a[i+1],...,a[n-1] left by one position depending on whether i < n/2. Again, this means that remove(i) never spends more than O(1+min{i,n-i}) time to shift elements.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9f6aabce-2f4b-4495-ad7b-44e567c73673" alt="">
</p>
<p align="center">
Fig.1 A sequence of add(i,x) and remove(x) operations on an ArrayDeque. Arrows denote elements being copied.
</p>
<h2>Summary:</h2>
<p align="left">
The following theorem summarizes the performance of the ArrayDeque structure.
</p>
<h3>Theorem AD.1:</h3>
<p align="left">
An ArrayDeque implements the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> interface. Ignoring the cost of calls to resize(), an ArrayDeque supports the operations
<ul>
<li>get(i) and set(i,x) in O(1) time per operation</li>
<li>add(i,x) and remove(i) in O(1+min{i,n-1}) time per operation.</li>
</ul>
Furthermore, beginning with an empty ArrayDeque, performing any sequence of m add(i,x) and remove(i) operations results in a total of O(m) time spent during all calls to resize().
</p>




<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>