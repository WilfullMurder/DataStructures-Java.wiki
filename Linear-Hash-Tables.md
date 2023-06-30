# Linear Hash Tables

<p align = "left">
The <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Chained-Hash-Table">Chained Hash Table</a> data structure uses an array of lists, where the ith list stores all elements x such that hash(x)=i. An alternative, called open addressing is to store the elements directly in an array, t, with each array location in t storing at most one value. This approach is taken by the Linear Hash Table described in this section. In some places this data structure is described as open addressing with linear probing.
</p>
<p align = "left">
The main idea behind a Linear Hash Table is that we would, ideally, like to store the element x with hash value i=hash(x) in the table location t[i]. If we cannot do this (because some element is already stored there) then we try to store it at location t[(i+1) mod t.length]; if that's not possible, then we try t[(i+2) mod t.length], and so on, until we find a place for x.
</p>

<p align = "left">
There are three types of entries stored in t:
<ol>
<li>1. data values: actual values in the USet that we are representing.</li>
<li>2. null values: at array locations where no data has ever been stored.</li>
<li>3. del values: at array locations where data was once stored but has since been deleted.</li>
</ol>

In addition to the counter, n, that keeps track of the number of elements in the Linear Hash Table, a counter, q, keeps track of the number of elements of types 1 & 3. That is, q ≡ n + del. To make this work efficiently, we need t to be considerably larger than q, so that there are lots of null values in t. The operations on a Linear Hash Table therefore maintain the invariant length t.length ≥ 2q.
</p>

<p align = "left">
To summarize, a Linear Hash Table contains an array, t, that stores data elements, and integers n and q that keep track of the number of data elements and non-null values of t, respectively. Because many hash functions only work for table sizes that are a power of 2, we also keep an integer d and maintain the invariant that t.length = 2<sup>d</sup>
</p>
<h3>Analysis of Linear Probing</h3>
<p align = "left">
Notice that each operation, add(x), remove(x), or find(x), finishes as soon as (or before) it discovers the first null entry in t. The intuition behind the analysis of linear probing is that, since at least half of the elements in t are equal to null, an operation should not take long to complete because it will very quickly come across a null entry. We should not rely too heavily on this intuition, though, because it would lead us to (the incorrect) conclusion that the expected number of locations in t examined by an operation is at most 2.
</p>
<p align = "left">
To make it possible to analyse linear probing we can make the not unrealistic assumption that all hash values are independently and uniformly distributed in {0,...,t.length-1}. Later we will describe a method, called tabulation hashing, that produces a hash function that is "good enough" for linear probing. We will also assume that all indices into the positions of t are taken modulo t.length, so that t[i] is really shorthand for t[i mod t.length].
</p>
<p align = "left">
We say that run of length k that starts at i occurs when all the table entries t[i],t[i+1],...,t[i+k-1] are non-null and t[i-1]=t[i+k]=null. The number of non-null elements of t is exactly q and the add(x) method ensures that, at all times, q ≤ t.length/2. There are q elements x<sub>1</sub>,...,x<sub>q</sub> that have been inserted into t since the last resize() operation. By our assumption, each of these has a hash value, hash(x<sub>𝑗</sub>), that is uniform and independent of the rest. With this setup, we can prove the main lemma required to analyze linear probing.
</p>
<h3>Lemma LHT.1: </h3>
<p align = "left">
Fix a value i∈{0,...,t.length-1}. Then the probability that a run of length k starts at i is O(c<sup>k</sup>) for some constant 0 < c < 1.
</p>
<h3>Proof</h3>
<p align="left">
If a run of length k starts at i, then there are exactly k elements in x<sub>𝑗</sub> such that hash(x<sub>𝑗</sub>)∈{i,...,i+k-1}. The probability that this occurs is exactly
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/58dac6be-ed1b-400b-b17b-c3d27a9ec4e7" alt="Probability of hash(x<sub>𝑗</sub>)∈{i,...,i+k-1}"
</p>
<p align="left">
since, for each choice of k elements, these k elements must hash to one of the k locations and the remaining q-k elements must hash to the other t.length-k table locations. Note that p<sub>k</sub> is greater than the probability that a run of length k starts at i, since the definition of p<sub>k</sub> does not include the requiremnent t[i-1] = t[i+k] = null.
</p>
<p align="left">
In the following derivation we will cheat a little and replace r! with (r/e)<sup>r</sup>. Stirling's Approximation shows that this is only a factor of O(√r) from the truth. This is done to make the derivation simpler. The value of p<sub>k</sub> is maximised when t.length is minimum, and the data structure maintains the invariant that t.length≤2q, so
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e317790f-17a8-44c6-bc66-7845c70da2fe" alt="Stirling's approximation 1">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/4252c269-9fe4-46b8-b439-ba63379a5dd7" alt="Stirling's approximation 2">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/39c122f7-718a-4c86-a20e-8338deec5635" alt="Stirling's approximation 3">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/fa1890a8-37cb-4823-825d-55387883974f" alt="Stirling's approximation 4">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/8855b7c9-6b08-4c42-9e1d-c987bd313373" alt="Stirling's approximation 5">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/858483b4-e08a-4ddb-b519-6344472cadfc" alt="Stirling's approximation 6">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/de8a6f27-0378-4695-bc6a-1819ea08e0e9" alt="Stirling's approximation 7">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/720e2ba0-31f8-45fa-96dd-83e30e55f78a" alt="Stirling's approximation 8">
</p>
<p align="left">
(In the last step, we use the inequality (1+1/x)<sup>x</sup>≤ℯ, which holds for all x>0.) Since √ < 0.824360636 < 1, this completes the proof.
</p>
<p align="left">
Using Lemma LHT.1 to prove upper-bounds on the expected running time of find(x), add(x), and remove(x) is now fairly straightforward. Consider the simplest case, where we execute find(x) for some value x that has never been stored in the Linear Hash Table. In this case, i=hash(x) is a random value in {0,...,t.length-1} independent of the contents of t. If i is part of a run of length k, then the time it takes to execute the find(x) operation is at most O(1+k). Thus, the expected running time can be upper-bounded by
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/edf7f92b-041f-4f82-84c1-c5e52413809d" alt="Upper-bounding formula">
</p>
<p align="left">
Note that each run of length k contributes to the inner sum k times for the total contribution k<sup>2</sup>, so the above sum can be rewritten as
</p>

<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/0395a9e7-9c62-4c69-8362-f9bb06b3c4c9" alt="Upper-bounding formula">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/c830d322-cdd6-4a12-89bd-28c9465c5fe2" alt="Upper-bounding simplification 1">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9884e8ba-5011-4694-b5db-6bddbc7e203f" alt="Upper-bounding simplification 2">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/59d40983-1829-4180-8bf4-b94dc4fc0b3e" alt="Upper-bounding simplification 3">
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/813a69ec-e242-431c-8713-f88e4cc0cd18" alt="Upper-bounding simplified">
</p>

<p align="left">
The last step in this derivation comes from the fact that <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/689ae664-1f54-436f-948c-ab2adc81c700"> is an exponentially decreasing series. Therefore, we conclude that the expected running time of the find(x) operation for a value x that is not contained in the Linear Hash Table is O(1).
</p>

<p align="left">
If we ignore the cost of the resize() operation, then the above analysis gives us all we need to analyze the cost of operations on a Linear Hash Table.
</p>

<p align="left">
First of all, the analysis of find(x) given above applies to the add(x) operation when x is not contained in the table. To analyze the find(x) operation when x is contained in the table, we need only note that this is the same cost of the add(x) operation that previously added x to the table. Finally, the cost of a remove(x) operation is the same as the cost of a find(x) operation.
</p>
<p align="left">
In summary, if we ignore the cost of calls to resize(), all operations on a Linear Hash Table run in O(1) expected time. Accounting for the cost of resize can be done using the same type of amortized analysis performed for the <a href="">ArrayStack</a> data structure.
</p>
<h2>Summary</h2>
<p align="left">
The following theorem summarizes the performance of the Linear Hash Table data structure:
</p>
<h3>Theorem LHT 1:</h3>
<p align="left">
A Linear Hash Table implements the USet interface. Ignoring the cost of calls to resize(), a Linear Hash Table supports the operations add(x), remove(x), and find(x) in O(1) expected time per operation.
</p>
<p align="left">
Furthermore, beginning with an empty Linear Hash Table, any sequence of m add(x) and remove(x) operations results in a total of O(m) time spent during all calls to resize().
</p>

<h2>Tabulation Hashing</h2>
<p align="left">
While analyzing the Linear Hash Table structure, we made a very strong assumption: That for any set of elements, {x<sub>1</sub>,...,x<sub>n</sub>}, the hash values hash(x<sub>1</sub>),...,hash(x<sub>n</sub>) are independantly and uniformily distributed over the set {0,...,t.length-1}. One way to achieve this is to store a giant array, tab, of length 2<sup>w</sup>, where each entry is a random w-bit integer, independent of all the other entries. In this way, we could implement hash(x) by extracting a d-bit integer from tab[x.hashCode()]:
</p>
<p align="center">
<code> int idealHash(T x) {
return tab[x.hashCode() >>> w-d];}
</code>
</p>
<p align="left">
Unfortunately, storing an array of size 2<sup>w</sup> is prohibitive in terms of memory usage. The approach used by tabulation hashing is to, instead, treat w-bit integers as being comprised of w/r integers, each having only r bits. In this way, tabulation hashing only needs w/r arrays each of length 2<sup>r</sup>. All the entries in these arrays are independent random w-bit integers. To obtain the value hash(x) we split x.hashCode() up into w/r r-bit integers and use these as indices into these arrays. We then combine all these values with the bitwise exclusive-or operator to obtain hash(x). e.g. w= 32, r = 4 then tab is a 2-d array with 4 columns and 2<sup>32/4</sup> rows.
</p>
<p align="left">
We can easily verify that, for any x, hash(x) is uniformly distributed over {0,...,2<sup>d</sup>-1}. With a little work, we can even verify that any pair of values have independent hash values. This implies tabulation hashing could be used in place of multiplicative hashing for the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Chained-Hash-Table">Chained Hash Table</a> implementation.
</p>

<p align="left">
However, it is not true that any set of n distinct values gives a set of n independent hash values. Nevertheless, when tabulation hashing is used, the bound of Theorem LHT.1 still holds.
</p>