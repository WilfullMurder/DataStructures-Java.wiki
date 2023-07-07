<h1>List of Data Structures</h1>
<p align="left">
Tables 1 and 2 are a summary of the performance of data structures in the study that implement each of the interfaces; List, USet, and SSet as described in the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Interfaces">Interfaces</a> section. Fig.1. shows the dependencies between the various sections of analysis. As can be seen, a dashed arrow is indicative of a weak dependency, where only a small part of the section depends on the previous section (or the main results of the previous section). 
</p>
<p align="center">
Table 1: A summary of List and USet implementations.
<table align="center" style="width:100%;height:100%;border-collapse:collapse;" cellpadding="4" height="100%" width="100%" border="1">
<tbody>
<tr>
<th align="center" style="">List implementations</th>
</tr>
<tr style="color: rgb(255, 255, 255); border: 1px solid rgb(152, 191, 33); background-color: rgb(167, 201, 66);">
<th></th>
<th>get(i)/set(i,x)</th>
<th>add(i,x)/remove()</th>
</tr>
<tr style="border:1px solid #98bf21;"><td><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a></td><td>O(1)</td><td>O(1+n-i)<sup>A</sup></td></tr><tr style="border: 1px solid rgb(152, 191, 33); background-color: rgb(234, 242, 211);">
<td><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a></td>
<td>O(1)</td>
<td>O(1+min{i,n-i})<sup style="">A</sup></td></tr>
<tr style="border:1px solid #98bf21;">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Dual-Array-Deque">DualArrayDeque</a>
</td>
<td>O(1)</td>
<td>O(1+min{i,n-i})<sup>A</sup></td>
</tr>
<tr style="border: 1px solid rgb(152, 191, 33); background-color: rgb(234, 242, 211);">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Rootish-Array-Stack">RootishArrayStack</a>
</td>
<td>
<span style="background-color: rgb(235, 242, 212);">O(1)</span>
</td>
<td>O(1+n-i)<sup style="">A</sup></td>
</tr>
<tr style="border:1px solid #98bf21;">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">DoublyLinkedList</a>
</td>
<td>O(1+min{i,n-i})</td>
<td>O(1+min{i,n-i})</td>
</tr>
<tr style="border: 1px solid rgb(152, 191, 33); background-color: rgb(234, 242, 211);">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Space-Efficient-Linked-List">SpaceEfficientLinkedList</a>
</td>
<td>O(1+min{i,n-i}/b)</td>
<td>O(b+min{i,n-i}/b)<sup>A</sup></td>
</tr>
<tr style="border:1px solid #98bf21;">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplist-List">SkiplistList</a></td><td>O(logn)<sup>E</sup>
</td>
<td>O(logn)<sup>E</sup></td>
</tr>
</tbody>
</table>
</p>
<p align="center">
<table align="center" style="width:100%;height:100%;border-collapse:collapse;" cellpadding="4" height="100%" width="100%" border="1">
<tbody>
<tr style="background-color:#A7C942;color:#ffffff;border:1px solid #98bf21;">
<th align="left">USet implementation</th>
<th align="left">find(x)</th>
<th align="left">add(x)/remove(x)</th>
</tr>
<tr style="border:1px solid #98bf21;">
<td>
<a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Chained-Hash-Table">ChainedHashTable</a>
</td>
<td>O(1)<sup>E</sup></td>
<td>O(1)<sup>A,E</sup></td>
</tr>
<tr style="background-color:#EAF2D3;border:1px solid #98bf21;"><td><a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Linear-Hash-Table">LinearHashTable</a>
</td>
<td>O(1)<sup style="">E</sup></td>
<td>O(1)<sup>A,E</sup></td>
</tr>
</tbody>
</table>
<p align="center"><sup>A</sup> denotes an amortized running time.</p>
<p align="center"><sup>E</sup> denotes an expected running time.</p>
</p>
<p align="left"></p>

<p align="center"></p>




<h2></h2>
<p align="left"></p>
<ul>
</ul>
<li></li>
<a href=""></a>
<img src="" alt="">