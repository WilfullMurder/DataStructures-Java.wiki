<h1>Array Stack</h1>
<p align="left">
An ArrayStack implements the list interface using an array a, called the backing array. The list element with index i is stored in a[i]. At most times, a is larger than necessary, so an integer n is used to keep track of the number of elements actually stored in a. In this way, are stored in a[0],...,a[n-1] and, at all times, a.length ≥ n.  
</p>
<h2>The basics</h2>
<h3>Getting & Setting</h3>
<p align="left">
Accessing and modifying the elements of an ArrayStack using get(i) and set(i, x) is trivial. After performing any necessary bounds-checking we simply return or set, respectively, a[i].
</p>
<h3>Adding & Removing</h3>
<p align="left">
The operations of adding or removing elements from an ArrayStack are illustrated in Fig.1. To implement the add(i,x) operation, we first check if a is already full. If so, we call the method resize() to increase the size of a. How resize() is implemented is covered later. For now, it is sufficient to know that, after a call to resize(), we can be sure that a.length > n. With this out of the way, we now shift the elements a[i],...,a[n-1] right by one position to make room for x, set a[i] equal to x, and increment n.
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/29db06cc-c8c8-445a-8563-626fc16be142" alt="sequence off add(i,x) and remove(i)">
</p>
<p align="left">
If we ignore the cost of the potential call to resize(), then the cost of the add(i,x) operation is proportional to the number of elements we have to shift to make room for x. Therefore, the cost of this operation (ignoring the cost of resizing a) is O(n-i).
</p>
<p align="left">
Implemeting the remove(i) operation is similar. We shift elements a[i+1],...,a[n-1] left by one position (overwriting a[i]) and decrement n. After doing this, we check if n is getting much smaller than a.length by checking if a.length ≥ 3n. If so, then we call resize() to reduce the size of a.
</p>
<p align="left">
If we ignore the cost of the resize() method, then the cost of a remove(i) operation is proportional to the number of elements we shift, which is O(n-i).
</p>
<h2>Growing & Shrinking </h2>

<p align="left">
The resize() method is fairly straightforward; it allocates a new array b whose size is 2n and copies the n elements of a into the first n positions in b, and then sets a to b. Thus after a call to resize(), a.length = 2n.
</p>

<p align="left">
Analysing the actual cost of the resize() operation is easy. It allocates an array b whose size is 2n and copies the n elements of a into b. This takes O(n) time.
</p>

<p align="left">
The running time analysis from the previous section ignored the cost of calls to resize(). In this section we analyse the cost using a technique known as <a href="https://en.wikipedia.org/wiki/Amortized_analysis">amortized analysis</a>. This technique does not try to determine the cost of resizing during each individual add(i,x) and remove(i) operation. Instead, it considers the cost of all calls to resize() during a sequence of m calls to add(i,x) or remove(i). In particular we can show that:
</p>
<h3>Lemma AS.1 :</h3>
<p align="left">
If an empty ArrayStack is created and any sequence of m≥1 calls to add(i,x) and remove(i) are performed, then the total time spent during all calls to resize() is O(m).
</p>

<h2> Proofs </h2>
<p align="left">
We can show that any time resize() is called, the number of calls to add or remove since the last call to resize() is at least n/2-1. Therefore, if n<sub>𝒾</sub> denotes the value of n during the ith call to resize() and r denotes the number of calls to resize(), then the total number of calls to add(i,x) or remove(i) is at least
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/da7f2003-e0ec-4ffa-9eef-c757483d44ed" alt="">
</p>
<p align="left">
which is equivalent to
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/34bf1412-46db-403b-8a54-6a0a2d827884" alt="">
</p>
<p align="left">
On the other hand, the total time spent during all calls to resize() is
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/51457f56-8304-4a89-addd-dbe311b808e3" alt="">
</p>
<p align="left">
since r is not more than m. All that remains is to show that the number of calls to add(i,x) or remove(i) between the (𝒾-1)th and the 𝒾th call to resize() is at least n<sub>𝒾</sub>/2.
</p>
<p align="left">
There are two cases to consider. In the first case, resize() is being called by add(i, x) because the backing array is full, i.e., a.length=n=n<sub>𝒾</sub>. Consider the previous call to resize(): after this previous call, the size of a was a.length, but the number of elements stored in a was at most a.length/2=n<sub>𝒾</sub>/2. But now the number of elements stored in a is n<sub>𝒾</sub>=a.length, so there must have been at least n<sub>𝒾</sub>/2 calls to add(i,x) since the previous call to resize().
</p>

<p align="left">
The second case occurs when resize() is being called by remove(i) because a.length≥3n = 3n<sub>𝒾</sub>. Again, after the previous call to resize() the number of elements stored in a was at least a.length/2-1 (The -1 in this formula accounts for the special case that occurs when n=0 and a.length=1). Now there are n<sub>𝒾</sub>≤a.length/3 elements stored in a. Therefore, the number of remove(i) operations since the last call to resize() is at least
<p align="center">
𝑅≥a.length/2-1-a.length/3
</p>
<p align="center">
= a.length/6-1
</p>
<p align="center">
= (a.length/3)/2-1
</p>
<p align="center">
≥ n<sub>𝒾</sub>/2-1
</p>
<p align="left">
In either case, the number of calls to add(i,x) or remove(i) that occur between the (𝒾-1)th call to resize() and the 𝒾th call to resize() is at least n<sub>𝒾</sub>2/1, as required to complete the proof.
</p>

<h2> Summary </h2>
<p align="left">
The following theorem summarizes the performance of an ArrayStack:
</p>
<h3> Theorem AS.1 </h2>
<p align="left">
An ArrayStack implements the List interface. Ignoring the cost of calls to resize(), an ArrayStack supports the operations
<ul>
<li>get(i) and set(i,x) in O(1) time per operation</li>
<li>add(i,x) and remove(i) in O(1 + n-i) time per operation</li>
</ul>
</p>
<p align="left">
Furthermore, beginning with an empty ArrayStack and performing any sequence of m add(i,x) and remove(i) operations results in a total of O(m) time spent during all calls to resize().
</p>

<p align="left">
The ArrayStack is an efficient way to implement a Stack. In particular we can implement push(x) as add(n,x) and pop() as remove(n-1), in which case these operations will run in O(1) amortized time.
</p>