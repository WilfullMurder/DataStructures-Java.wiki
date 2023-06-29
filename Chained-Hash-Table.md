# Chained Hash Table
<p align = "left">
A chained hash table data structure uses hashing with chaining to store data as an array, t, of lists.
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
<h3>Lemma CHT.1:</h3>
<p align="center">
Let x,y be any two values in {0,...,2<sup>w</sup>-1} with x≠y. Then Pr{hash(x)=hash(y)}≤2/2<sup>d</sup>
</p>

<p align="left">
With lemma CHT.1, the performance of remove(x), and find(x) are easy to analyse:
</p>
<h3>Lemma CHT.2:</h3>
<p align="center">
For any data value x, the expected length of the list t[hash(x)] is at most n<sub>x</sub>+2, where n<sub>x</sub> is the number of occurences of x in the hash table.
</p>

## Proofs
### Lemma CHT.2:

<p align="left">
Let 𝑆 be the (multi-)set of elements stored in the hash table that are not equal to x. For an element y∈𝑆, define the indicator variable
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/eb99caf1-a9e5-46bf-a5d9-b30c164f81ee" alt="indicator variable">
</p>
<p align="left">
and notice that, by Lemma CHT.1 E[I<sub>y</sub>]≤2/2<sup>d</sup> = 2/t.length. The expected length of the list t[hash(x)] is given by 
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/5b656725-7286-4abd-85ff-9f170d9f3ba0" alt="proof formula"
</p>

<p align="left">
as required.
</p>

<p align="left">
In order to prove Lemma CHT.1 we need a result from number theory. In the following proof we use the notation (b<sub>r</sub>,...,b<sub>0</sub>)<sub>2</sub> to denote <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/63fffe0a-e0fd-4f9d-b9d1-7227ddc8a33b" alt="Sum of bsubi formula">, where each b<sub>i</sub> is a bit, either 0 or 1. In other words, (b<sub>r</sub>,...,b<sub>0</sub>)<sub>2</sub> is the integer whose binary representation is given by b<sub>r</sub>,...,b<sub>0</sub>. We use ⋆ to denote a bit of unknown value.
</p>

### Lemma CHT.3:
<p align="center">
Let 𝑆 be the set of odd integers in {1,...,2<sup>w</sup>-1}; let q and i be any two elements in 𝑆. Then there is exactly on value z∈𝑆 such that zq mod 2<sup>w</sup> = i.
</p>
<p align="left">
Suppose, for the sake of contradiction, that there are two such values z and z', with z > z'. Then
</p>
<p align="center">
zq mod 2<sup>w</sup> = z'q mod 2<sup>w</sup> = i
</p>
<p align="left">
So
</p>
<p align="center">
(z-z')q mod 2<sup>w</sup> = 0
</p>
<p align="left">
But this means that
</p>
<p align="center">
(z-z')q = k2<sup>w</sup> (CH.1.1)
</p>
<p align="left">
for some integer k. Thinking in terms of binary numbers, we have
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/46aff1bb-d978-4288-b74a-ff71b17fb168" alt="binary representation"
</p>
<p align="left">
so that the w trailing bits in the binary representation of (z-z')q are all 0's.
Futhermore, k≠0, since q≠0 and z-z'≠0. Since q is odd, it has no trailing 0's in its binary representation:
</p>
<p align="center">
q={⋆,...,⋆,1}<sub>2</sub>.
</p>
<p align="left">
Since |z-z'| < 2<sup>w</sup>, z-z' has fewer than w trailing 0's inits binary representation:
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/3d761fd4-14aa-4ca7-9962-85602838fc39" alt="trailing 0's"
</p>
<p align="left">
Therefore, the product (z-z')q has fewer than w trailing 0's in its binary representation:
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/eed02e40-2c7e-4a33-a8a0-9f37a0a72aa7" alt="trailing 0's">
</p>
<p align="left">
Therefore (z-z')q cannot satisfy (z-z')q = k2<sup>w</sup>, yielding a contradiction and completing the proof.
</p>
<p align="left">
The utility of Lemma CHT.3 comes from the following observation: If z is chosen uniformly at random from 𝑆, then zt is uniformly distributed over 𝑆.
In the following proof, it helps to think of the binary representation of z, which consists of w-1 random bits followed by a 1.
</p>


### Lemma CHT.1:
<p align="left">
First we note that the condition hash(x)=hash(y) is equivalent to the statement: 
</p>
<p align="center">
"the highest-order d bits of zx mod 2<sup>w</sup> and the highest-order bits of zy mod 2<sup>w</sup> are the same."
</p>
<p align="left">
A necessary condition of that statement is that the highest-order d bits in the binary representation of z(x-y) mod 2<sup>w</sup> are either all 0's or all 1's. That is,
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/d3cfe036-ae51-4e9b-ba11-de67801ae691"> (CHT.1.2)
</p>
<p align="left">
when zx mod 2<sup>w</sup> > zy mod 2<sup>w</sup> or
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/e6ee3929-6c0f-42b9-96e1-098f5b6f81f6"> (CHT.1.3)
</p>
<p align="left">
when zx mod 2<sup>w</sup> < zy mod 2<sup>w</sup>. Therefore, we only have to bound the probability that z(x-y) mod 2<sup>w</sup> looks like CHT.1.1 or CHT.1.2.
</p>
<p align="left">
Let q be the unique odd integer such that (x-y) mod 2<sup>w</sup> = zq2<sup>r</sup> mod 2<sup>w</sup> has w-r-1 random bits, followed by a 1, followed by r 0's:
</p>
<p align="center">
<img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/6e29f00f-19c8-48ff-a322-8c19ae61f6fc">
</p>
<p align="left">
We can now finish the proof: If r>w-d, then the d higher-order bits of z(x-y) mod 2<sup>w</sup> contain both 0's and 1's, so the probability that z(x-y) mod 2<sup>w</sup> looks like CHT.1.2 or CHT.1.3 is 0. If r = w-d, then the probability of looking like CHT.1.2 is 0, but the probability of looking like CHT.1.3 is 1/2<sup>d-1</sup> = 2/2<sup>d</sup> (since we must have b<sub>1</sub>,...,b<sub>d-1</sub> = 1,...,1). If r < w-d, then we must have b<sub>w-r-1</sub>,...,b<sub>w-r-d</sub> = 0,...,0 or b<sub>w-r-1</sub>,...,b<sub>w-r-d</sub> = 1,...,1. The probability of each of these cases is 1/2<sup>d<sup> and they are mutually exclusive, so the probability of either cases is 2/2<sup>d</sup>. Completing the proof
</p>


## Summary
<p align="left">
The following theorem summarizes the performance of a ChainedHashTable data structure:
</p>
<h3>Theorem CHTT.1:</h3>
<p align="left">
A ChainedHashTable implements the USet interface. Ignoring the cost of calls to grow(), a ChainedHashTable supports the operations add(x), remove(x), and find(x) in O(1) expected time per operation.

Furthermore, beginning with an empty ChainedHashTable, any sequence of m add(x) and remove(x) operations results in a total of O(m) time spent during all calls to grow().
</p>