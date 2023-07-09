<h3>Introduction:</h3>
<p align="left">
Theoretically, a skiplist is a sequence of singly-linked lists L<sub>0</sub>,...,L<sub>h</sub> where each list L<sub>r</sub> contains a subset of the items L<sub>r-1</sub>. Starting with the input list L<sub>0</sub> that contains n items we then construct L<sub>1</sub> from L<sub>0</sub>. L<sub>2</sub> from L<sub>1</sub>, and so forth. The items in L<sub>r</sub> are obtained by tossing a coin for each element, x, in L<sub>r-1</sub> and including x in L<sub>r</sub> if the coin is heads. This process ends once we have created a list L<sub>r</sub> that is empty. An example of a skiplist is shown in Fig.1.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/56cf28b7-4566-400d-a119-a77a06abe932" alt="skiplistBasicStructure"></p>
For an element, x, in a skiplist, we refer to the height of x as the largest value, r, such that x appears in L<sub>r</sub>. So, as an example, elements only appearing in L<sub>0</sub> have height 0. You may (or may not) notice that the height of x correlates with the following experiment: How many times will a coin toss show heads if it is tossed repeatedly until tails is shown? We would expect to toss the coin twice before getting tails (but don't count the last toss), so, the answer is that the expected height of a node is 1. The height of the skiplist is the height of the tallest node.
</p>
<p align="left">
At the head of every list is a node, the sentinel, which acts as a dummy node (like the dummy node in a <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Doubly-Linked-List">doubly-linked list</a>) for the list. The foundational property of skiplists is that there is a short path, the search path, from the sentinel in L<sub>h</sub> to every node in L<sub>0</sub>. Fabricating the search path for a node, u, is straightforward (see Fig.2), we simply start at the top left of corner of the skiplist (corresponding to the sentinel in L<sub>h</sub>) and always go right unless that would overshoot u, in which case we step down into the list below. 
</p>
<p align="left">
More specifically, to fabricate the search path for the node, u, in L<sub>0</sub>, we begin at the sentinel, w, in L<sub>h</sub>. Then, we examine w.next. If w.next contains an item that appears before u in L<sub>0</sub>, we then set w=w.next. Else, we move down and continue the search at the occurence of w in the list L<sub>h-1</sub>, continuing in this manner until we find the predecessor of u in L<sub>0</sub>.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/383c87e5-931d-418a-af18-1f5821229edd" alt="skiplistSearchPath"></p>
We can show (and <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-analysis">prove</a>) that the search path is quite short:
</p>
<h4>Lemma Skip.1</h4>
<p align="left">The expected length of the search path for any node, u, in L<sub>0</sub> is at most 2logn+O(1)=O(logn)</p>
<p align="left">
A space-efficient method of implementing a skiplist is to define a node, u, that incorporates a data value, x, and an array of pointers where u.next[i] points to u's successor in the list L<sub>i</sub>. So, the data x in a node is referenced only once, even though x may appear in several lists.
</p>
<p align="left">
The sections <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-efficient-Sorted-Set">Skiplists ‐ an efficient Sorted Set</a> and <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-efficient-Random%E2%80%90Access-List">Skiplists ‐ an efficient Random‐Access List</a> consider two different implementations of skiplists. In each implementation, L<sub>0</sub> stores the main structure (a list or sorted set of elements). The main difference between these structures is in how a search path is navigated; specifically, they diverge in how they decide if a search path should go down into L<sub>r-1</sub> or go right within L<sub>r</sub>.
</p>