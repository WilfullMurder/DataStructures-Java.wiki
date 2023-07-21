<h1>Random Binary Search Trees</h1>
<h3>Subsections</h3>
<p align="left"><a href="">Treap: A Randomised Binary Search Tree</a></p>
<p align="left">
In this section we study a binary search tree structure that uses randomisation to achieve O(logn) expected time for all operations.
</p>
<p align="left">
If we scrutinize the two binary search trees in figure 1, each of which has n=15 nodes. The left-hand tree is in fact a list with a height of n-1=14 and the right-hand tree is a perfectly balanced binary search tree with a height of 3.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/547be0bb-49ae-4a90-892d-d6ce2709c684" alt="randomBinarySearchTree-intro"></p>
If we consider how these two trees could have been constructed, the one on the left can only occur if we start with an empty BinarySearchTree and add the sequence {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14}. No other sequence of additions will create this tree (which we can prove by induction on n). However, the right-hand tree can be created by multiple sequences such as;
<ul>
<li>{7,3,11,1,5,9,13,0,2,4,6,8,10,12,14}</li>
<li>{7,3,1,5,0,2,4,6,11,9,13,8,10,12,14}</li>
<li>{7,3,1,11,5,0,2,4,6,9,13,8,10,12,14}</li>
</ul>
In actuality there are 21,964,800 addition sequences that will generate the right-hand tree and only one that generates the left-hand tree.
</p>
<p align="left">
The above example is anecdotal evidence that given a random permutation of 0,...,14, added into a binary search tree, then we are more likely to get a balanced tree than we are to get an unbalanced tree.
</p>
<p align="left">
We can formalise this by studying random binary search trees. We can obtain a random binary search tree of size n in this way: Take a random permutation, x<sub>0</sub>,...,x<sub>n-1</sub>, of the integers 0,...,n-1 and add its elements, one by one, into a BinarySearchTree. By random permutation we mean that each of the possible n! permutations (orderings) of 0,...,n-1 is equally likelym so that the probability of any specific permutation is 1/n!.
</p>
<p align="left">
It should be noted that the values 0,...,n-1 could be any ordered set of n elements without changing the properties of the random binary search tree. The element x∈{0,...,n-1} is just a stand in for the element of rank x in an ordered set of size n.
</p>
<p align="left">
When studying randomised structures a type of number appears frequently and should be addressed. For a non-negative integer, k, the k-th harmonic number, H<sub>k</sub>, is defined as H<sub>k</sub>=1+1/2+1/3+...+1/k. The harmonic number H<sub>k</sub> has no simple closed form, but it is very closely related to the natural logarithm of k. In particular ln(k)<h<sub>k</sub>≤ln(k)+1.
</p>
<p align="left">
If you have studied calculus you may notice that this is because the integral <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/fca9faf6-bba4-48f4-84a8-fd9fe55c40c6" alt="integral">. Bearing in mind that an integral can be interpreted as the area between a curve and the x-axis, the value of H<sub>k</sub> can be lower-bounded by the integrel <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/43d941aa-6e0e-431d-b4a0-5743632dbf84" alt="integral-lowerBound"> and upper-bounded by <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/3aaf1a17-7080-400e-9907-1fb579e19067" alt="integral-upperBound"> (see Fig.2).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e5c5d00c-9931-40e2-ae4a-7b6334e0dd50" alt="randomBinarySearchTree-integral-graphs"></p>
</p>
<h4>Lemma RBST.1</h4>
<p align="left">
In a radnom binary search tree of size n, the following statements hold:
<ol>
<li>For any x∈{0,...,n-1}, the expected length of the search path for x is H<sub>x+1</sub>+H<sub>n-x</sub>-O(1).</li>
<li>For any x∈(-1,n)\{0,...,n-1}, the expected length of the search path for x is H<sub>⌈x⌉</sub>+H<sub>n-⌈x⌉</sub>.</li>
</ol>
If we consider what the two parts of Lemma RBST.1 are saying we can see that the first part dictates that the search for an element in a tree of size n, gives at most a 2ln(n)+O(1) expected length of the search path. The second part dictates the exact same thing for searching for a value not stored in the tree. Comparing the two parts shows that searching for an existing element is marginally faster than searching for a non-existing element. The expressions x+1 and n-x can be interpreted as the number of elements in the tree less than or equal to x and the number of elements in the tree greater than or equal to x respectively.
</p>
<h4>Proof:</h4>
<p align="left">
If we observe that the search path for a value, x, in the open interval (-1,n) in a random binary search tree, T, we see it contains the node with key i<x if, and only if, in the random permutation used to create T, i appears before any of {i+1,i+2,...,⌊x⌋} (see Fig.3). It should also be noted that until some value in {i,i+1,...,⌊x⌋} is added, the search paths for each value in the open interval (i-1,⌊x⌋+1) are identical. This is because for two values to have different search paths, there must be some element in the tree that compares differently with them. So, let j be the first element in {i,i+1,...,⌊x⌋} to appear in the random permutation. See that j is now and will always be on the search path for x. If j≠i then the node u<sub>j</sub> containing j is created before the node u<sub>i</sub> that contains i. Later, when i is added, it will be added to the subtree rooted ar u<sub>j</sub>.left, since i<j. Otherwise, the search path for x will never visit this subtree because it will proceed to u<sub>j</sub>.right after visiting u<sub>j</sub>.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/f8795fbf-fcfa-4aad-b7dc-f8961c2c0980" alt="LemmaRBST-1"></p>
Similarly, for i>x, i appears in the search path for x if and only if i appears before any of {⌈x⌉,⌈x⌉+1,...i-1} in the random permutation used to create T.
</p>
<p align="left">
It should be noted that, if we start with a random permutation of {0,...,n}, then the sub-sequences containing only {i,i+1,...,⌊x⌋} and {⌈x⌉,⌈x⌉+1,...i-1} is equally likely to appear before any other in its subset in the random permutation used to create T. So, we have
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/78f78efb-5f42-440b-a2df-05817019bcd0" alt="LemmaRBST-1-probability"></p>
So, we can now prove Lemma RBST.1 with some calculations with harmonic numbers:
</p>
<p align="left">
Let I<sub>i</sub> be the indicator random variable that is equal to one when i appears on the search path for x and zero otherwise. Then the length of the search path is given by
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e4a418a6-1905-4eef-b101-193d625b0b2c" alt="LemmaRBST-searchPathLength"></p>
So, if x∈{0,...,n-1}, the expected length of the search path is given by
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/f07b88cd-508e-43a3-87ce-192dd82c6854" alt="LemmaRBST-searchPathLengthCalculation"></p>
The corresponding calculations for a search value x∈(-1,n)\{0,...,n-1} are almost identical (see Fig.4).
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9760013c-3444-438d-9988-22080f0359dc" alt="LemmaRBST-1-probabilityLines"></p>
</p>

<h3>Summary</h3>
<p align="left">The following theorem summarizes the performance of a random binary search tree:</p>
<h4>Theorem RBST.1</h3>
<p align="left">A random binary search tree can be constructed in O(nlogn) time. In a random binary search tree, the find(x) operation takes O(logn) expected time.</p>
<p align="left">
It should be noted that there is an emphasis on the expectation of Theorem RBST.1 with respect to random permutation being used to generate the random binary search tree. Particularly, it does not depend on a random choice of x; it is true for every value of x.
</p>




<h3></h3>
<p align="left"></p>
<p align="center"><img src="" alt=""></p>
<a href=""></a>
<li></li>