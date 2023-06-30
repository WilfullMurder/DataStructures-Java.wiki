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
