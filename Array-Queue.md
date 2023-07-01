<h1>Array Queue</h1>
<h2>Introduction</h2>
<p align="left">
ArrayQueue data structure implements a <a href="https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)
">FIFO (First-in-first-out)</a> queue; elements are removed from the queue (using the remove() operation) in the same order they are added (using the add(x) operation).
</p>
<p align="left">
It should be noted that an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a> would be a poor choice for implementing a FIFO queue. Simply because we must choose one end of the list upon which to add elements and then remove elements from the other end. One of two operations must work on the head of the list, which involves calling add(i,x) or remove(i) with a value of i=0. This gives a running time proportional to n.
</p>
<p align="left">
To obtain an efficient array-based implementation of a queue, we first notice that the problem would be easy if we had an infinite array, a. We could maintain an index, j, that tracks the next element to remove and an integer, n, that counts the number of elements in the queue. The queue elements would always be stored in
</p>
<p align="center">
a[j],a[j+1],...,a[j+n-1].
</p>
<p align="left">
Initially, both j and n would be set to 0. To add an element, we would place it in a[j+n] and increment n. To remove an element, we would remove it from a[j], increment j, and decrement n.
</p>
<p align="left">
Obviously, the problem with this solution is that it does require an infinite array. 
</p>
<p align="left">
Instead, an ArrayQueue simulates an infinite array using a finite array, a, and <a href="https://en.wikipedia.org/wiki/Modular_arithmetic">modular arithmetic</a>. This is the sort of arithmetic used in calculations of time in 12 hour periods. For example 9:00 + 5 hours gives 2:00. Formally we say that
</p>
<p align="center">
9 + 5 = 14 ≡ 2 (mod 12)
</p>
<p align="left">
We can read the latter part of this equation as "14 is <a href="https://en.wikipedia.org/wiki/Modular_arithmetic">congruent</a> to 2 modulo 12". Interestingly, we can also treat mod as a <a href="https://en.wikipedia.org/wiki/Binary_operation">binary operator</a>, so that
</p>
<p align="center">
14 mod 12 = 3.
</p>
<p align="left">
More generally, for an integer, a, and a positive integer, m, a mod m is the unique integer r∈{0,...,m-1} such that a = r+km for some integer, k. Less formally, the value r is the remainder we get when we divide a by m.
</p>
<p align="left">
Modular arithmetic is useful when simulating an infinite array, since i mod a.length always gives a value in the range 0,...,a.length-1. Using modular arithmetic we can store the queue elements at array locations
</p>
<p align="center">
a[j%a.length],a[(j+1)%a.length],...,a[(j+n-1)%a.length].
</p>
<p align="left">
This treats the array, a, like a circular array in which array indices larger than a.length-1 "wrap around" to the beginning of the array. Therefore, we only need to worry about ensuring that the number of elements in the ArrayQueue does not exceed the size of a. 
</p>
<h2>Operations</h2>
<h3>Adding & Removing</h3>
<p align="left">
A sequence of add(x) and remove() operations on an ArrayQueue is illustrated in Fig.1. To implement add(x), we first check if a is full and, if necessary, call resize() to increase the size of a. Next we store x in a[(j+n)%a.length] and increment n.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b1664196-f8a4-41c0-b620-3336eadc03f9" alt="">
</p>

<p align="center">
Fig.1: A sequence of add(x) and remove() operations. Arrows denote elements being copied. *(Operations resulting in a call to resize()).
</p>
<p align="left">
To implement remove(), we first store a[j] so that we can return it later. Next we decrement n and increment j (modulo a.length) by setting j = (j+1) mod a.length. Finally we return the stored value of a[j]. If necessary, we may call resize() to decrease the size of a. 
</p>
<h3>Resize</h3>
<p align="left">
The resize() operation is very similar to the resize() operation of <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a>. It allocates a new array, b, of size 2n and copies
</p>
<p align="center">
a[j%a.length],a[(j+1)%a.length],...,a[(j+n-1)%a.length].
</p>
<p align="left">
onto
</p>
<p align="center">
b[0],b[1],...,b[n-1]
</p>
<p align="left">
and sets j = 0.
</p>
<h2>Summary</h2>
<p align="left">
The following theorem summarizes the performance of the ArrayQueue data structure:
</p>
<h3>Theorem AQ.1:</h3>
<p align="left">
An ArrayQueue implements the (FIFO) Queue interface. Ignoring the cost of calls to resize(), an ArrayQueue supports operations add(x) and remove() in O(1) time per operation. Furthermore, beginning with an empty ArrayQueue, any sequence of m add(x) and remove() operations results in a total of O(m) time spent during all calls to resize().
</p>
<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>