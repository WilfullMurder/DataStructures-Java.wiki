<h1>Dual Array Deque</h1>
<h2>Introduction:</h2>
<p align="left">
The DualArrayDeque achieves the same performance bounds as an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a> by using two <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStacks</a>. Although the <a href="https://en.wikipedia.org/wiki/Asymptotic_analysis">asymptotic performance</a> of the DualArrayDeque is no better than that of the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Deque">ArrayDeque</a>, it is still worth studying, since it offers a good example of how to make a sophisticated data structure by combining two simpler data structures.
</p>
<p align="left">
Recalling that an <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a> is fast when the operations on it modify elements near the end; a DualArrayDeque places two <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStacks</a>, called front and back, back-to-back so that operations are fast at either end.
</p>
<p align="left">
A DualArrayDeque does not explicitly store the number, n, of elements it contains. It has no need to since it contains n=front.size()+back.size() elements. Nevertheless, for the sake of simplicity, when analysing the DualArrayDeque we still use n to denote the number of elements it contains.
</p>
<h2>Operations:</h2>
<h3>Front Stack:</h3>
<p align="left">
The front <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a> stores the list elements whose indices are 0,...,front.size()-1, but stores them in reverse order.
</p>
<h3>Back Stack:</h3>
<p align="left">
The back <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a> stores the list elements with indices front.size(),...,size()-1 in the normal order.
</p>
<h2>Getting & Setting:</h3>
<p align="left">
Storing the list elements this way translates get(i) and set(i,x) into appropriate calls to get(i) and set(i,x) on either front or back, which take O(1) time per operation. Note that if an index i<front.size(), then it corresponds to the element of front at postion front.size()-i-1, since the elements of front are stored in reverse order.
</p>
<h2>Adding & Removing:</h3>
<p align="left">
Illustrated in Fig.1. The add(i,x) operation manipulates either the front or back, as appropriate.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/645c8855-78d9-4ccb-b192-41f40cde52cd" alt="">
</p>
<p align="center">
Fig.1. A sequence of add(i,x) and remove(i) operations on a DualArrayDeque.
</p>
<p align="center">
Arrows denote elements being copied. Operations requiring rebalancing are marked with an asterix.
</p>
<p align="left">
The add(i,x) method performs rebalancing of the two <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStacks</a> front and back, by calling the balance() method. The balance() method is described later. For now it is sufficient to know that balance() enures that, unless size()<2, front.size() and back.size() do not differ by more than a factor of 3. In particular, 3*front.size()≥back.size() and 3*back.size()≥front.size().
</p>
<p align="left">
Next we analyse the cost of add(i,x), ignoring the cost of calls to balance(). If i < front.size(), then add(i,x) gets implemented by the call to front.add(front.size()-i-1,x). Since front is an  <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Array-Stack">ArrayStack</a>, the cost of this is
</p>
<p align="center">
O(front.size()-(front.size()-i-1)+1) = O(i+1).
</p>
<p align="left">
On the other hand, if i≥front.size(), then add(i,x) gets implemented as back.add(i-front.size(),x). The cost of this is
</p>
<p align="center">
O(back.size()-(i-front.size())+1) = O(n-i+1).
</p>
<p align="left">
It should be noted that the first case occurs when i < n/4. The second case occurs when i ≥ 3n/4. When n/4 ≤ i < 3n/4, we cannot be sure whether the operation affects front or back, but in either case, the operation takes O(n) = O(i) = O(n-i) time since, i ≥ n/4 and n-i > n/4. In summary we have
</p>
<p align="center">
Running time of add(i,x) ≤ <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/ceb6910e-9b56-4d07-aee0-75aea727891a" alt="">
</p>
<p align="left">
Thus, ignoring the cost of balance(), the running time of add(i,x) is O(1+min{i,n-i}).
</p>
<p align="left">
The remove(i) operation and its analysis resemble the add(i,x) operation and analysis.
</p>
<h3>Balancing:</h3>
<p align="left">
</p>

<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>