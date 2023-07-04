<h1>Mathematical Background</h1>
<h2>Introduction:</h2>
<p align="left">
This section is a brief review of some of the mathematical notations and tools used throughout the analysis, including logarithms, big-Oh notation, and probability theory. It is not intended to be an introduction to mathematics for computing. If you feel you are lost or missing the background (or need a refresher) we encourage you to check out the <a href="https://github.com/WilfullMurder/DataStructures-Java/wiki/Resources-&-References">Resources & References</a> section to read (and do exercises from) the approprite sections of the (free) textbooks on mathematics for computing.
</p>
<h2>Exponentials & Logarithms</h2>
<p align="left">
The expression a<sup>b</sup> denotes the number a to the power of b. If b is a positive integer, then this is the equivelant of b multiplied by itself x-1 times.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/2256999a-cb2b-41bb-aa10-85477951587d" alt=""></p>
When x is a negtive integer, a<sup>b</sup> = 1/a<sup>-b</sup>. When b = 0, a<sup>b</sup> = 1. When a is not an integer, as we will see shortly, we can still define exponentiation in terms of the exponential function ℯ<sup>x</sup>, which is itself defined in terms of the exponential series (check out calculus).
</p>
<p align="left">
In this study the expression log<sub>a</sub>c denotes the base-a logarithm of c. That being, the unique value b that satisfies a<sup>b</sup> = c. Most of the logarithms used throughout the study are base 2 (binary logarithms). Therefore, the base is omitted, so that logc is a contraction of log<sub>2</sub>c.
</p>
<p align="left">
A handy (if informal) way to think of logarithms is to think of log<sub>a</sub>c as the number of times we have to divide c by a before the result is less than or equal to 1. As an example, when we do a <a href="https://en.wikipedia.org/wiki/Binary_search_algorithm">binary search</a>, each comparison reduces the number of possible answers by a factor of 2. This is repeated until there is at most one possible answer. So, the number of comparisons done by a binary search with an initial n+1 possible answers is ⌈log<sub>2</sub>(n+1)⌉.
</p>
<p align="left">
Another logarithm that pops up regularly throughout the study is the natural logarithm. For this we use the common notation ln(k) to denote log<sub>ℯ</sub>k, where ℯ (Euler's number) is given by
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/71ed9fc9-7916-4a08-a815-7340d9f00b02" alt=""></p>
The natural logarithm crops up frequently because it is the value of a common integral:
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/88177d28-e10d-41b7-a93b-97b4ad6a7a93" alt=""></p>
Two of the most common manipulations we do with logarithms are removing them from an exponent:
<p align="center">a<sup>log<sub>a</sub>b</sup></p> = b
and changing the base of a logarithm
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/8e15b5fb-5986-42d9-bf6f-33ca501408b7" alt=""></p>
As an example, we can use these two manipulations to compare the natural and binary logarithms
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/4d308d92-b1f4-4cd4-84ff-d88eaf079ff4" alt=""></p>
</p>
<h2>Factorials</h2>
<p align="left">
The factorial function is used in a couple of places in this study. For a non-negative integer, n, the notation n! (n factorial) is defined to mean n!=1*2*3*...*n. Factorials show up because n! counts the number of distinct permutations, i.e., orderings, of n distinct elements. For the special case n=0, 0! is defined as 1.
</p>
<p align="left">
The quantity n! can be approximated using <a href="https://en.wikipedia.org/wiki/Stirling%27s_approximation">Sterling's Approximation</a>
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/0de39357-b01e-4f09-8cd0-36fdad9c97e1" alt=""></p>
where
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/78a2bbc0-abb2-4a80-8ea8-aa8327e0c3c3" alt=""></p>
Stirling's Approximation also approximates ln(n!):
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/30927ca8-5a86-459f-8a8a-55a32621200b" alt=""></p>
(Stirling's Approximation is most easily proven by approximating ln(n!)=ln(1)+ln(2)+...+ln(n) by the integral <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/ddfd8f26-6d87-4f8a-8478-6c828898f259" alt="">)
</p>
<p align="left">
In relation to the factorial function are the <a href="https://en.wikipedia.org/wiki/Binomial_coefficient">binomial coefficients</a>. For a non-negative integer, n, and an integer k∈{0,...,n}, the notation <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/964a5637-90bb-4906-912e-adb3b8ab20ff" alt=""> denotes:
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/9ce7bb4f-b39d-4c5d-b143-96d79b615790" alt=""></p>
The binomial coefficient <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/964a5637-90bb-4906-912e-adb3b8ab20ff" alt=""> (n choose k) counts the number of subsets of an n element set that have size k, i.e., the number of ways of choosing k distinct elements from the set {1,...,n}.
</p>
<h2>Asymptotic Notation</h2>
<p align="left">
When analyzing data structures in this studyk, we want to talk about the running times of various operations. The exact running times will, of course, vary from computer to computer and even from run to run on an individual computer. When we talk about the running time of an operation we are referring to the number of computer instructions performed during the operation. Even for simple code, this quantity can be difficult to compute exactly. Therefore, instead of analyzing running times exactly, we will use the so-called big-Oh notation: For a function f(n), O(f(n)) denotes a set of functions, <p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/c36dddf4-ee2f-4063-8412-42a1e9e5be9e"alt=""></p>.
Thinking graphically, this set consists of the functions g(n) where c*f(n) starts to dominate g(n) when n is sufficiently large.
</p>
<p align="left">
We generally use asymptotic notation to simplify functions. As an example, in place of 5nlog(n)+8n-200 we can write O(nLog(n)). Which we can prove as follows:
<p align="center">
5n*log(n)+8n-200 ≤ 5n*log(n)+8n
</p>
<p align="center">
≤ 5n*log(n)+8n*log(n) for n ≥ 2 (so that log(n) ≥ 1)
</p>
<p align="center">
≤ 13n*log(n).
</p>
This demostrates that the funciton f(n)=5nlogn+8n-200 is in the set O(nlogn) using the constants c = 13 and n<sub>0</sub>=2.
</p>
<p align="left">
A number of useful shortcuts can be applied when using asymptotic notation
<ol>
<li>O(n<sup>c<sub>1</sub></sup>)⊂>O(n<sup>c<sub>2</sub></sup>), for any c<sub>1</sub> < c<sub>2</sub>.</li>
<li>For any consants a,b,c > 0, O(a)⊂O(logn)⊂O(n<sup>b</sup>)⊂O(c<sup>n</sup>).</li>
</ol>
Throughout the study we will abuse this notation by writing things like f<sub>1</sub>(n)=O(f(n)) when instead we mean f<sub>1</sub>(n)∈O(f(n)). We will also refer to the running times of operations as 'is' instead of 'is a member of' in order to avoid awkward language and for using asymptotic notation within strings of equations more easily. For example when we write the statement T(n) = 2logn+O(1) we actually mean T(n)≤2logn+[some member of O(1)].
</p>
<p align="left">
The expression O(1) in itself raises another issue. Since there is no variable in this expression, it may not be clear which variable is getting arbitrarily large. Without context, there is no way to tell. In the example above, since the only variable in the rest of the equation is n, we can assume that this should be read as T(n) = 2logn+O(f(n)), where f(n)=1.
</p>




























<h2></h2>
<p align="left"></p>
<ul>
<li></li>
</ul>
<a href=""></a>
<img src="" alt="">