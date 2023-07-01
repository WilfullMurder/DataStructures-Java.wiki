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

</p>
<h3>Space usage:</h3>
<p align="left">

</p>

<h2>Summary:</h2>
<p align="left">

</p>
<h3>Theorem RST.1:</h3>
<p align="left">
<ul>
<li></li>
<li></li>
</ul>
</p>



























<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>