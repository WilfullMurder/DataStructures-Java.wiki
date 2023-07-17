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
<p align="left"></p>












<h3></h3>
<p align="left"></p>
<p align="center"><img src="" alt=""></p>
<a href=""></a>
<img src="" alt="">
<li></li>