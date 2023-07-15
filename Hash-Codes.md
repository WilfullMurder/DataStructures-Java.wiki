<h1>Hash Codes</h1>
<h3>Introduction:</h3>
<p align="left">We studied <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Hash-Tables">hash tables</a> that are used to associate data with integer keys comprised of w bits. Often, we have keys that are not integers. They could be strings, objects, arrays or other compound structures. In order to use hash tables for these types of data, we must map these data types to w-bit <a href="https://www.educative.io/answers/what-is-a-hash-code-in-java">hash codes</a>. Hash code mapping should have the following properties:
<ol>
<li>If x and y are equal then x.hashCode() and y.hashCode() are equal.</li>
<li>If x and y are not equal, then the probability that x.hasCode()=y.hashCode() should be small (close to 1/2<sup>w</sup>).</li>
</ol>
The first property ensures that if we store x in a hash table and later look up a value, y, equal to x, then we will find x. The second property is to minimise the loss from converting our objects to integers. It establishes that unequeal objects generally have different hash codes and are therefore likely to be stored at different locations in a hash table.
</p>
<h3>Hash Codes for Primitive Data Types</h3>
<p align="left">
It is generally simple to find hash codes for the smaller primitives such as byte, char, float and int. These data types always have a binary representation and this often consists of w or fewer bits. In Java byte is an 8-bit type and float is a 32-bit type. In these cases, we can simply treat these bits as the representation of an integer in the range {0,...,2<sup>w-1</sup>}. If two values are different, they get different hash codes. If they are the same, they get the same hash code.
</p>
<p align="left">
Several primitive data types are made up of more than w bits, usually cw bits for some constant integer c. In Java, both long and double types are examples of this with c=2. These data types can be treated as compound objects made of c parts.
</p>
<h3>Hash Codes for Compound Objects</h3>
<p align="left">
For a compound object, we want to create a hash code by combining the individual hash codes of its constituent parts. This is not quite as simple as it sounds. Although there are many hacks for this (such as combining the hash codes via bitwise xor operations), many of them will have a large set of objects that have the same hash code. However, there are simple and robust methods available through arithmetic with 2w bits of precision. As an example, suppose we have an object made up of parts P<sub>0</sub>,...,P<sub>r-1</sub> whose hash codes are x<sub>0</sub>,...,x<sub>r-1</sub>. We can then choose mutually independent random w-bit integers z<sub>0</sub>,...,z<sub>r-1</sub> and a random 2w-bit odd integer, z, and compute a hash code for the object with 
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/619c25a8-7424-4694-98c3-175ef568693b" alt="hashCodes-HashingforCompoundObjects"></p>
It should be noted that this hash code has a final step of multiplying by z and dividing by 2<sup>w</sup> that uses the multiplicative hash function from the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Chained-Hash-Table">Chained Hash Tables</a> section. It takes the 2w-bit intermediate result and reduces it to a w-bit final result. Here is a code example of this method applied to a simple compound object with three parts x<sub>0</sub>, x<sub>1</sub>, x<sub>2</sub>:
<p align="left">
<code>int hashCode(){
    //random numbers from rand.org
    long[] z = {0x2058cc50L, 0xcb19137eL, 0x2cb6b6fdL};
    long zz = 0xbea0107e5067d19dL;
    //convert (unsigned) hashcodes to long
    long h0 = x0.hashCode() && ((1L<<32)-1);
    long h1 = x1.hashCode() && ((1L<<32)-1);
    long h2 = x2.hashCode() && ((1L<<32)-1);
    return (int)(((z[0]*h0 + z[1]*h1 + z[2]*h2)*zz)>>>32);
}</code>
</p>
The following theorem shows that, in addition to being straightforward to implement, this method is provably robust:
</p>
<h4>Theorem h-Codes.1</h4>
<p align="left">Lt x<sub>0</sub>,...,x<sub>r-1</sub> and y<sub>0</sub>,...,y<sub>r-1</sub> each be sequences of w-bit integers in {0,...,2<sup>w</sup>-1} and assume x<sub>i</sub>≠y<sub>i</sub> for at least one index i∈{0,...,r-1}. Then Pr{h(x<sub>0</sub>,...,x<sub>r-1</sub>) = h(y<sub>0</sub>,...,y<sub>r-1</sub>)}≤3/2<sup>w</sup>.
</p>
<h4>Proof:</h4>
<p align="left">
Firstly, define:
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/92ceca0e-1ff1-46d4-a0d3-e39b390b9f56" alt="hashCodes-Theorem1-proof-1"></p>
Where
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/1c30f3f3-3f5b-405d-b485-0f980651c3f0" alt="hashCodes-Theorem1-proof-2"></p>
Assuming, without loss of generality that x<sub>i</sub> > y<sub>i</sub>, then z<sub>i</sub>(x<sub>i</sub>-y<sub>i</sub>) = t, since each of z<sub>i</sub> and (x<sub>i</sub>-y<sub>i</sub>) is at most 2<sup>w</sup>-1, their product is at most 2<sup>2w</sup>-2<sup>w-1</sup>+1 < 2<sup>2w</sup>-1. By assumption, x<sub>i</sub>-y<sub>i</sub>≠0, so t has at most one solution in z<sub>i</sub>. So, since z<sub>i</sub> and t are independent (z<sub>0</sub>,...,z<sub>r-1</sub> are mutually independent), then the probability of selectin z<sub>i</sub> so that h'(x<sub>0</sub>,...,x<sub>r-1</sub>)=h'(y<sub>0</sub>,...,y<sub>r-1</sub>) is at most 1/2<sup>w</sup>.
</p>
<p align="left">
The last step of the hash function is to apply multiplicative hashing to reduce the 2w-bit intermediate result h'(x<sub>0</sub>,...,x<sub>r-1</sub>) to a w-bit final result h(x<sub>0</sub>,...,x<sub>r-1</sub>). According to Theorem h-Codes.1 if h'(x<sub>0</sub>,...,x<sub>r-1</sub>)≠h'(y<sub>0</sub>,...,y<sub>r-1</sub>), then Pr{h(x<sub>0</sub>,...,x<sub>r-1</sub>)=h(y<sub>0</sub>,...,y<sub>r-1</sub>)}≤2/2<sup>w</sup>.
</p>
<p align="left">
In summation,
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/15ce8a92-7e68-4b2e-a4cc-cddd33051d26" alt="hashCodes-Theorem1-proof-summary"></p>
</p>
<h3>Hash Codes for Arrays and Strings</h3>
<p align="left">
The previous method works well for objects with a fixed, constant number of components. Yet, since it requires a random w-bit integer z<sub>i</sub> for each component, it breaks down when we want to use it with objects of a variable number of components. It is possible to use a pseudorandom sequence to generate as many z<sub>i</sub>'s as we need, but then the z<sub>i</sub>'s aren't mutually independent and it becomes difficult to prove that the pseudorandom numbers don't interact badly with the hash function being used. Particularly, the values of t and z<sub>i</sub> in the proof of Theorem h-Codes.1 are no longer independent.
</p>
<p align="left">
So, a more rigorous approach could be to base our hash codes on polynomials over prime fields; which are regular polynomials that are evaluated modulo some prime number, p. This method is based on the following theorem, stating that polynomials over prime fields behave similarly to usual polynomials:
</p>
<h3>Theorem h-Codes.2:</h3>
<p align="left">Let p be a prime number, and let f(z)=x<sub>0</sub>z<sup>0</sup>+x<sub>1</sub>z<sup>1</sup>+...+x<sub>r-1</sub>z<sup>r-1</sup> be a non-trivial polynomial with coefficients x<sub>i</sub>∈{0,...,p-1}. Then the equation f(z)modp=0 has at most r-1 solutions for z∈{0,...,p-1}.
</p>
<p align="left">
To use this theorem, we hash a sequence of integers x<sub>0</sub>,...,x<sub>r-1</sub> with each x<sub>i</sub>∈{0,...,p-2} using a random integer z∈{0,...,p-1} via the formula <p align="center">h(x<sub>0</sub>,...,x<sub>r-1</sub>)=(x<sub>0</sub>z<sup>0</sup>+...+x<sub>r-1</sub>z<sup>r-1</sup> + (p-1)z<sup>r</sup>)mod p.</p>
It should be noted that the extra (p-1)z<sup>r</sup> term at the end of the formula exists as the last element, x<sub>r</sub>, in the sequence x<sub>0</sub>,...,x<sub>r</sub>. The element differs from every other element in the sequence (each of which exist in the set {0,...,p-2}). We can think of p-1 as a marker for the end of the sequence.
</p>
<p align="left">
The next theorem, which considers the case of two sequences of the same length, shows that this hash function has a good return for the minor amount of randomisation needed to choose z:
</p>
<h3>Theorem h-Codes.3:</h3>
<p align="left">Let 2<sup>w</sup>+1 be a prime, let x<sub>0</sub>,...,x<sub>r-1</sub> and y<sub>0</sub>,...,y<sub>r-1</sub> each be sequences of w-bit integers in {0,...,2<sup>w</sup>-1}, and assume x<sub>i</sub>≠y<sub>i</sub> for at least one index i∈{0,...,r-1}. Then 
<p align="center">
Pr{h(x<sub>0</sub>,...,x<sub>r-1</sub>)=h(y<sub>0</sub>,...,y<sub>r-1</sub>)}≤(r-1)/p.
</p>
</p>
<h4>Proof:</h4>
<p align="left">
The equation h(x<sub>0</sub>,...,x<sub>r-1</sub>)=h(y<sub>0</sub>,...,y<sub>r-1</sub>) can be rewritten as ((x<sub>0</sub>-y<sub>0</sub>)z<sup>0</sup>+...+(x<sub>r-1</sub>-y<sub>r-1</sub>)z<sup>r-1</sup>)modp=0.
</p>
<p align="left">
Since x<sub>i</sub>≠y<sub>i</sub>, this polynomial is non-trivial. Therefore, according to the theorem, it has at most r-1 solutions in z. The probability that we pick z to be one of these solutions is at most (r-1)/p.
</p>
<p align="left">
It should be noted that this hash function also deals with the case of two sequences of different lengths, even when one of the sequences is a prefix of the other. This is because the function effectively hashes the infinite sequence x<sub>0</sub>,...,x<sub>r-1</sub>,p-1,0,0,... .
</p>
<p align="left">
So, it guarantees that if we have two sequences of length r and r' with r>r', then these two sequences differ at index i=r. In this case the formula ((x<sub>0</sub>-y<sub>0</sub>)z<sup>0</sup>+...+(x<sub>r-1</sub>-y<sub>r-1</sub>)z<sup>r-1</sup>)modp=0 becomes
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/b133c45f-84a1-4693-aeed-8698db54db3f" alt="hashCodes-Theorem3-proof-1"></p>
which, according to theorem h-Codes.2, has at most r solutions in z, Combining this with theorem h-Codes.3 proves the following, more generalised theorem.
</p>
<h3>Theorem h-Codes.4:</h3>
<p align="left">
Let p>2<sup>w</sup>+1 be a prime, let x<sub>0</sub>,...,x<sub>r-1</sub> and y<sub>0</sub>,...,y<sub>r'-1</sub> be disatinct sequences of w-bit integers in {0,...,2<sup>w</sup>-1}. Then Pr{h(x<sub>0</sub>,...,x<sub>r-1</sub>)=h(y<sub>0</sub>,...,y<sub>r-1</sub>)}≤max{(r,r')}/p.
</p>
<h3>Caveat:</h3>
<p align="left">
It should be noted that the coded implementation does sacrifice some collision probability for the sake of convenience. Particularly, it applies the multiplicative hash function where d=31 to reduce x[i].hashCode() to a 31-bit value. Due to this the additions and multiplications that are done modulo p=2<sup>32</sup-5 can be carried out using unsigned 63-bit arithmetic. Therefore, the probability of two differing sequences, the longer of which of length r, having the same hash code is at most 2/2<sup>31</sup>+r/(2<sup>32</sup>-5) as oppose to the r/(2<sup>32</sup>-5) specified in theorem h-Codes.4.
</p>