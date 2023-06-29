# Chained Hash Table
<p align = "left">
A chained hash table data structure uses hashing woth chaining to store data as an array, t, of lists.
</p>
<p align = "left">
An integer, n, keeps track of the total number of items in all lists (see fig.1)
</p>
<p align = "center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/72701a75-a063-4b30-a06c-6bde6ff86225" alt="An example of a chained hash table with n = 14 and t.length = 16">
</p>
<p align = "left">
The hash value of a data item x, denoted as hash(x) is a value in the range {0,...,t.length-1}.
</p>
<p align = "left">
All items with hash value i are stored in the list at t[i].
</p>
<p align = "left">
To ensure that lists don't get too long, we maintain the invariant n≤t.length so that the average number of elements stored in one of these lists is n/t.length≤1.
</p>

## Multiplicative Hashing
<p align = "left">
Multiplicative hashing is an efficient method of generating hash values based on modular arithmetic and integer division.
It uses the div operator, which calculates the integral part of the quotient, while discarding the remainder.
</p>
<p align = "center">
Formally for any integers a≥0 and b≥1, adivb = ⌊a/b⌋
</p>
<p align = "left">
In multiplicative hashing, we use a hash table of size 2<sup>d</sup> for some integer d (called the dimension). The formula for hashing an integer x∈{0,...,2<sup>w</sup>-1} is:
</p>
<p align = "center">
hash(x) - ((z*x)mod2<sup>w</sup>)div2<sup>w-d</sup>
</p>
<p align = "left">
Here, z is a randomly chosen odd integer in {1,...,2<sup>w</sup>-1}. This hash function can be realized very efficiently by observing that, by default, operations on integers are already done modulo 2<sup>w</sup> where w is the number of bits in an integer (see fig. 2). Furthermore, integer division by 2<sup>w-d</sup> is equivalent to dropping the rightmost w-d bits in a binary representation.
</p>
<p align = "center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/308eef3f-ed0b-4e36-bb16-12177cb275a6" alt="The operation of the multiplicative hash function with w = 32 and d = 8">
</p>

<p align="left">
The following lemma (CHT.1) shows that multiplicative hashing does a good job of avoiding collisions:
</p>
<p align="center">
_Let x, y be any two values in {0,...,2<sup>w</sup>-1} with x≠y. Then Pr{hash(x)=hash(y)}≤2.2<sup>d</sup>_
</p>

<p align="left">

</p>
