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
<h3> To summarize</h3>
<p align = "left">
A Linear Hash Table contains an array, t, that stores data elements, and integers n and q that keep track of the number of data elements and non-null values of t, respectively. Because many hash functions only work for table sizes that are a power of 2, we also keep an integer d and maintain the invariant that t.length = 2<sup>d</sup>
</p>



<p align = "left">

</p>