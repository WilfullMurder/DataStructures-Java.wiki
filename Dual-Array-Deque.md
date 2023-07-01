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
Finally, we analyse the balance() operation by add(i,x) and remove(i). This operation ensures that front or back don't become too big (or too small). It ensures that, unless there are fewer than two elements, both front and back contain at least n/4 elements. If this is not the case, then it moves elements between them so that front and back contain at exactly ⌊n/2⌋ elements and ⌈n/2⌉ respectively. 
</p>
<p align="left">
Really, there is little to analyse. If the balance() operation does rebalancing, then it moves O(n) elements and this takes O(n) time. This is bad, since balance() is called with each call to add(i,x) and remove(i). However, the following <a href="https://en.wikipedia.org/wiki/Lemma_(mathematics)">lemma</a> shows that, on average, balance() only spends a constant amount of time per operation.
</p>
<h4>Lemma DAD.1</h4>
<p align="left">
If an empty DualArrayDeque is created and any sequence of m ≥ 1 calls to add(i,x) and remove(i) are performed, then the total time spent during all calls to balance() is O(m).
</p>
<h3> Proof:</h3>
<p align="left">
If balance() is forced to shift elements, then the number of add(i,x) and remove(i) operations since the last time any elements were shifted by balance() is at least n/2-1. As in the proof of Lemma AS.1, this is sufficient to prove that the total time spent by balance() is O(m).
</p>
<p align="left">
The analysis method used is known as the <a href="https://en.wikipedia.org/wiki/Potential_method">potential method</a>. Define the potential, ⍬, of the DualArrayDeque as the difference in size between front and back:
</p>
<p align="center">
⍬ = |front.size() - back.size()|.
</p>
<p align="left">
Interestingly, is that a call to add(i,x) or remove(i) that does not do any balancing can increase the potential by at most 1. 
</p>
<p align="left">
Observe that, immeadiately after a call to balance() that shifts elements, the potential, ⍬<sub>0</sub>, is at most 1, since
</p>
<p align="center">
⍬<sub>0</sub> = |⌊n/2⌋-⌈n/2⌉| ≤ 1.
</p>
<p align="left">
Consider the situation immediately before a call to balance() that shifts elements and suppose, without loss of generality, that balance() is shifting elements because 3*front.size()<back.size(). Notice that, in this case,
</p>
<p align="center">
n = front.size()+back.size()
</p>
<p align="center">
< back.size()/3+back.size()
</p>
<p align="center">
= (3/4)*back.size()
</p>
<p align="left">
Furthermore, the potential at this point in time is
</p>
<p align="center">
⍬<sub>1</sub> = back.size()-front.size()
</p>
<p align="center">
> back.size()-back.size()/3
</p>
<p align="center">
= (2/3)*back.size()
</p>
<p align="center">
> (2/3)*((3/4)*n)
</p>
<p align="center">
= n/2
</p>
<p align="left">
Therefore, the number of calls to add(i,x) or remove(i) since the last time balance() shifted elements is at least ⍬<sub>1</sub>-⍬<sub>0</sub>>n/2-1, completing the proof.
</p>
<h2>Summary:</h2>
<p align="left">
The following theorem summarizes the properties of a DualArrayDeque:
</p>
<h3>Theorem DAD.1</h3>
<p align="left">
A DualArrayDeque implements the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/List.html">List interface</a>. Ignoring the cost of calls to resize() and balance(), a DualArrayDeque supports the operations
<ul>
<li>get(i) and set(i,x) in O(1) time per operation</li>
<li>add(i,x) and remove(i) in O(1+min{i,n-1}) time per operation.</li>
</ul>
Furthermore, beginning with an empty DualArrayDeque, any sequence of m add(i,x) and remove(i) operations results in a total of O(m) time spent during all calls to resize() and balance().
</p>






<p align="left">
</p>
<p align="center">
<img src="" alt="">
</p>
<a href=""></a>