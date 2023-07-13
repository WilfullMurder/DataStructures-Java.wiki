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
<p align="left"></p>


<p align="center"><img src="" alt=""></p>
<h2></h2>
<p align="left"></p>
<a href=""></a>
<img src="" alt="">
<li></li>