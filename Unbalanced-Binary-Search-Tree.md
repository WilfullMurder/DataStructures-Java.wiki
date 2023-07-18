<h1>Unbalanced Binary Search Tree</h1>
<h3>Introduction:</h3>
<p align="left">
A BinarySearchTree is a particular binary tree wherein each node, u, also stores a data value, u.x, from some total order. The data values in a binary search tree obey the property: For a node, u, every data value stored in the subtree rooted at u.left is less than u.x and every data value stored in the subtree rooted at u.right is greater than u.x (see Fig.1).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/d5168a3b-4867-4186-8bd3-828fc4ba5516" alt="binarySearchTree-layout"></p>
</p>
<h3>Searching:</h3>
<p align="left">
The binary search tree property is useful because we can use it to quickly locate a value, x, in a binary search tree. We start the search for x at the root, r. When we examine a node, u, there are three cases:
<ol>
<li>If x < u.x, then we move to u.left.</li>
<li>If x > u.x, then we move to u.right.</li>
<li>If x = u.x, then we have found the node, u, containing x.</li>
</ol>
We terminate the search when case 3 occurs or when u is a null value. So, we have either found x or we can conclude that x does not exist in the binary search tree (see Fig.2).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/c260008e-4376-4d9c-9e0a-000d306ee25c" alt="binarySearchTree-search"></p>
Two examples of searches in a binary search tree are illustrated in figure 5. As the second example shows, even when we don't find x in the tree, we can still gain valuable information. If we look at the last node, u, at which Case 1 occured, we see that u.x is the smallest value in the tree that is greater than x. Similarly, the last node at which Case 2 occured contains the largest value that is smaller than x. So, by tracking the last node, z, at which Case 1 occurs, a BinarySearchTree can implement the find(x) operation that returns the smallest value stored in the tree that is greater than or equal to x (see Fig.4).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b60a3ff5-4b89-4dc7-b07f-633fa97bf46d" alt="binarySearchTree-searchTracker"></p>
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9c225486-5df5-4fdd-b2ee-ae3e4795d435" alt="binarySearchTree-searchExamples"></p>
</p>
<h3>Addition:</h3>
<p align="left">
To add a new value, x, to a BinarySearchTree, we first need to search for x. If x is found, then there is no need to insert it. Otherwise, we store x at a leaf child of the last node, p, encountered during the search for x. Whether the new node is the left or right child of p is dependent on the result of comparing x and p.x (see Fig.6). The most time-consuming of this process is the initial search for x which takes an amount of time proportional to the height of the newly added node, u. In the worst case, this is equal to the height of the tree.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b6fc8b09-9272-4984-b637-a5a9924efd51" alt="binarySearchTree-adding"></p>
</p>
<h3>Removal</h3>
<p align="left">
Deleting a value stored in a node, u, of a BinarySearchTree is a little more difficult. If u is a leaf, then we simply detach u from its parent. If u only has one child, then we can splice u from the tree and have u.parent adopt u's child(see fig.7).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/7bc5f33b-38cc-4127-aa77-96dc33e74207" alt="binarySearchTree-removing-1"></p>
When u has two children things become more complicated. Generally the most simple solution is to find a node, w, that has less than two children and such that w.x can replace u.x. In order to maintain the binary search tree property, the value w.x should be close to the value of u.x. As an example, selecting w is straightforward; it is the smallest value in the subtree rooted at u.right and can be removed as it has no left child (see Fig.8).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/546a049c-8e41-479b-9545-a081eb61229b" alt="binarySearchTree-removing-2"></p>
</p>
<h3>Summary:</h3>
<p align="left">
The find(x), add(x), and remove(x) operations in a BinarySearchTree each involve following a path from the root of the tree to some node in the tree. Without knowing the shape of the tree it is difficult to predict the length of the path, other than that it is less than n, the number of nodes in the tree. The following theorem summarizes the performance of BinarySearchTree data structure:
</p>
<h4>Theorem UBST.1</h4>
<p align="left">
BinarySearchTree implements the SSet interface and supports the operations add(x), find(x), and remove(x) in O(n) time per operation.
</p>
<p align="left">
This theorem compares badly with <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Skiplists-%E2%80%90-an-efficient-Sorted-Set#theorem-skipsset1"> Theorem SkipSSet.1</a>, which shows that the SkiplistSSet structure can implement the SSet interface with O(logn) expected time per operation. The main issue with the BinarySearchTree structure is that it can become unbalanced. Instead of looking like the tree in figure 1, it can easily resemble a long chain of n nodes, with all but the last having one child.
</p>
<p align="left">
There are several ways of dealing with ubalanced binary search trees, which lead to data structures with O(logn) time operations. In the <a href=""> next section</a> we see how O(logn) expected time operations can be achieved with randomisation. In the section <a href="">Scapegoat Trees</a> we see how O(logn) amortized time operations can be achieved with partial rebuilding operations. In the section <a href="">Red-Black Trees</a> we see how O(logn) worst-case time operations can be achieved by simulating a non-binary tree where nodes can have up to four children.
</p>