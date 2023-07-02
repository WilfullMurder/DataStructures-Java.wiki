<h1>Rootish Array Stack</h1>
<h2>Introduction:</h2>
<p align="left">
One of the drawbacks of the other Array-Based Lists is that, because they store their data in one or two arrays and they avoid resizing these arrays too often, the arrays frequently are not very full. For example, immediately after a resize() operation on an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a>, the backing array a is only half full. Even worse, there are times when only one third of a contains data.
</p>
<p align="left">
The Rootish Array Stack data structure addresses the problem of wasted space. By storing n elements using O(√n) arrays. In these arrays, at most O(√n) array locations are empty at any time. All remaining array locations are used to store data. Therefore, these data structures waste at most O(√n) space when storing n elements.
</p>
<p align="left">
A Rootish Array Stack stores its elements in a list of r arrays called blocks that are numbered 0,1,...,r-1 (see Fig.1). Block b contains b+1 elements. Therefore, all r blocks contain a total of
</p>
<p align="center">
1+2+3+...+r = r(r+1)/2
</p>

<p align="left">
elements. The above formula can be obtained as shown in Fig.2.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/64c52b67-acc4-4edb-8110-3c77b8f451fe" alt="">
</p>
<p align="center">
Fig.1: A sequence of add(i,x) and remove(i) operations on a RootishArrayStack.
</p>
<p align="center">
Arrows denote elements being copied.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/69281cf4-9e9d-4db3-acb6-7189c86fe82a" alt="">
</p>
<p align="center">
Fig.2: The number of white squares is 1+2+3+...+r.
</p>
<p align="center">
The number of shaded squares is the same.
</p>
<p align="center">
Together the white and shaded squares make a rectangle of r(r+1) squares.
</p>
<p align="left">
As we might expect, the elements of the list are laid out in order within the blocks. The list element with index 0 is stored in block 0, elements with list indices 1 and 2 are stored in block 1, elements with list indices 3,4, and 5 are stored in block 2, and so on. The main problem we must address is determining, given an index i, which block contains i as well as the index corresponding to i within that block.
</p>
<h3>Determining the index of i:</h3>
<p align="left">
Determining the index of i within its block is fairly simple. If index i is in block b, then the number of elements in blocks 0,...,b-1 is b(b+1)/2. Therefore, i is stored at location
</p>
<p align="center">
j = i-b(b+1)/2
</p>
<p align="left">
within block b. Somewhat more challenging is the problem of determining the value of b. The number of elements that have indices less than or equal to i is i+1. On the other hand, the number of elements in blocks 0,...,b is (b+1)(b+2)/2. Therefore, b is the smallest integer such that
</p>
<p align="center">
(b+1)(b+2)/2 ≥ i+1.
</p>
<p align="left">
As we have two <a href="https://en.wikipedia.org/wiki/Binomial_(polynomial)">binomials</a>, we can <a href="https://en.wikipedia.org/wiki/Factorization">factor</a> this equation using the <a href="https://en.wikipedia.org/wiki/FOIL_method">F.O.I.L</a> method to produce the <a href="https://en.wikipedia.org/wiki/Quadratic_equation">quadratic equation</a>. Firstly, rewriting the equation as:
</p>
<p align="center">
b<sup>2</sup> + 3b - 2i ≥ 0.
</p>
<p align="left">
Before sorting into the corresponding <a href="https://en.wikipedia.org/wiki/Quadratic_equation">quadratic equation</a> b<sup>2</sup> + 3b - 2i = 0. Like all quadratics, this equation has two solutions: b = (-3 + √(9+8i)/2 and b = (-3 - √(9+8i)/2. The second solution will always return a negative and so, has no sense in our application. Therefore, we obtain the solution b = (-3 + √(9+8i)/2. In general, this solution is not an integer, but going back to our inequality, we want the smallest integer b such that b ≥ (-3 + √(9+8i)/2. This is simply
</p>
<p align="center">
b = ⌈(-3 + √(9+8i)/2⌉.
</p>
<p align="left">
With this out of the way, the get(i) and set(i,x) methods are straightforward.
</p>
<h3>Getting & Setting:</h3>
<p align="left">
First, we compute the appropriate block b and the appropriate index j within the block and then perform the appropriate operation. If we use any of the other <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Based-Lists">Array-Based List data structures</a> then get(i) and set(i,x) will each run in constant time.
</p>
<h3>Adding & Growing:</h3>
<p align="left">
The add(i,x) method should look familiar. First, we check to see if our chosen data structure is full, by checking if the number of blocks, r, is such that r(r+1)/2 = n. If so, we call grow() to add another block. With this done, we shift elements with indices i,...,n-1 to the right by one position to make room for the new element with index i.
</p>
<p align="left">
The grow method simply adds another block to the list of blocks.
</p>
<p align="left">
Ignoring the cost of the grow() operation, the cost of an add(i,x) operation is dominated by the cost of shifting and is therefore O(1+n-i), just like an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a>.
</p>
<h3>Removing & Shrinking:</h3>
<p align="left">
The remove(i) operation is similar to add(i,x). It shifts the elements with indices i+1,...,n left by one position and then, if there is more than one empty block, it calls the shrink() method to remove all but one of the unused blocks.
</p>
<p align="left">
Once again, ignoring the cost of the shrink() operation, the cost of a remove(i) operation is dominated by the cost of shifting and is therefore O(n-i).
</p>
<h3>Analysis of Growing & Shrinking:</h3>
<p align="left">
Unlike an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a>.resize() operation, grow() and shrink() do not copy any data. They only allocate or free an array of size r. In some environments, this takes only constant time, while in others, it may require time proportional to r.
</p>
<p align="left">
We can see that, immediately after a call to grow() or shrink(), the situation is clear. The final block is completely empty, and all other blocks are completely full. Another call to grow() or shrink() will not happen until at least r-1 elements have been added or removed. Therefore, even if grow() or shrink() take O(r) time, this cost can be amortized over at least r-1 add(i,x) or remove(i) operations, so that the <a href="https://en.wikipedia.org/wiki/Amortized_analysis">amortized</a> cost of grow() or shrink() is O(1) per operation.
</p>
<h3>Space usage:</h3>
<p align="left">
Next, we analyse the amount of extra space used by a RootishArrayStack. In particular, we want to count any space used that is not an array element currently used to hold a list element (wasted space). 
</p>
<p align="left">
The remove operation ensures that a RootishArrayStack never has more than two blocks that are not completely full. The number of blocks, r, used that store n elements therefore statisfies
</p>
<p align="center">
(r-2)(r-1)≤n.
</p>
<p align="left">
Again, using the <a href="https://en.wikipedia.org/wiki/Quadratic_equation">quadratic equation</a> on this gives
</p>
<p align="center">
r ≤ (3+ √(1+4n))/2 = O(√n).
</p>
<p align="left">
The last two blocks have sizes r and r-1, so the space wasted by those two blocks is at most 2r-1 = O(√n). If we store the blocks in an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a> (for example), then the amount of space wasted by the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List</a> that stores those r blocks is also O(r)=O(√n). The other space needed for storing n and other accounting information is O(1). Therefore, the total amount of wasted space in a RootishArrayStack is O(√n).
</p>
<p align="left">
Next we argue that this space usage is optimal for any data structure that starts out empty and can support the addition of one item at a time. More precisely, we can show that, at some point during the addition of n items, the data structure is wasting an amount of space at least √n (though possibly only for a moment).
</p>
<p align="left">
Suppose we start with an empty data structure and we add n items one at a time. At the end of the process, all n items are stored in the structure and distributed among a collection of r memory blocks. If r ≥ √n, then the data structure must be using r pointers (or references) to keep track of these r blocks and these pointers are wasted space. On the other hand, if r < √n then, by the <a href="https://en.wikipedia.org/wiki/Pigeonhole_principle">Pigeonhole principle</a>, some block must have a size of at least n/r > √n. If we consider the moment that this block was first allocated we see that, immediately after it was allocated, this block was empty, and therefore wasting √n space. So, at some point in time during the insertion of n elements, the data structure was wasting √n space.
</p>
<h2>Summary:</h2>
<p align="left">
The following theorem summarizes our discussion of the RootishArrayStack data structure:
</p>
<h3>Theorem RST.1:</h3>
<p align="left">
A RootishArrayStack implements the List interface. Ignoring the cost of calls to grow() shrink(), a RootishArrayStack supports the operations 
<ul>
<li>get(i) and set(i,x) in O(1) time per operation</li>
<li>add(i,x) and remove(i) in O(1+n-i) time per operation.</li>
</ul>
Furthermore, beginning with an empty RootishArrayStack, any sequence of m add(i,x) and remove(i) operations results in a total of O(m) time spent during all calls to grow() and shrink(). 
</p>
<p align="left">
The space (measured in <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Computational-Model">words</a> used by a RootishArrayStack that stores n elements is n+O(√n).
</p>


























<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>