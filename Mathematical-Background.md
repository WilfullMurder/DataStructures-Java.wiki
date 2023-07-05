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
<p align="left">
Big-Oh notation has been around for a while, being used by number theorist Paul Bachmann as early as 1894, and is useful for describing the running times of computer algorithms. If we contemplate the following code:
<p align="center">
<code>for(int i =0; i < n; i++){
    a[i] = i;}
</code>
</p>
One execution of this loop involves
<ul>
<li>a. 1 assignment (int i = 0)</li>
<li>b. n+1 comparisons (i < n)</li>
<li>c. n increments (i++)</li>
<li>d. n array offset calculations (a[i})</li>
<li>e. n indirect assignments (a[i]=i)</li>
</ul>
So, we could write the running time as T(n) = a + b(n+1) + cn + dn + en, where a, b, c, d, and e are constants that depend on the machine running the code and represent the time to perform assignments, comparisons, increments, array offset calculations, and indirect assignments. However, if this expression represents the running time of two lines of code, then clearly this kind of analysis won't translate very well with more complex code or algorithms. Using big-Oh notation, the running time can be simplified to T(n) = O(n).
</p>
<p align="left">
So, despite being more compact, it gives us nearly as much information. As the running time of the above example depends on the constants a, b, c, d, and e, in general, it won't be possible to compare two running times to know which is faster without knowing the values of these constants. Even if we make the effort to determine these constants (through timing tests, for example), then our conclusion will only be valid for the machine running the tests.
</p>
<p align="left">
Big-Oh notation allows us to reason at a much higher level, in turn making it possible to analyse more complicated functions. For example, if two algorithms have the same big-Oh running time, then we will not know which is faster and there might not be an obvious winner. One could be faster on one machine, and the other could be faster on another machine. Yet, if the two algorithms have demonstrably different big-Oh running times, then we can be certain that the one with the smaller running time will be faster for large enough values of n.
</p>
<p align="left">
We can see a clear comparison of Big-Oh running times with the <a href="https://www.freecodecamp.org/news/big-o-cheat-sheet-time-complexity-chart/">graph</a> illustrated in Fig.1.
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/30eb46bf-7375-4413-92e2-c38c3849ee22" alt="Big-Oh_comparison"></p>
As an exapmle of how big-Oh notation allows us to compare two different functions we can compare the rate of growth of f<sub>1</sub> = 15n against f<sub>2</sub> = 2nlogn. It may be that f<sub>1</sub>(n) is the running time of a complicated linear time algorithm while f<sub>2</sub>(n) is the running time of a considerably simpler algorithm based on the <a href="https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm">divide-and-conquer</a> paradigm. The graph above illustrates that, although f<sub>1</sub>(n) is greater than f<sub>2</sub>(n) for small values of n, the opposite is true for large values of n. Eventually f<sub>1</sub>(n) wins out, by an increasingly wide margin. Analysis using big-Oh notation told us this would happen because O(n)⊂O(nlogn).
</p>
<p align="left">
In a few cases, we use asymptotic notation on functions with more than one variable. This can be considered to be a <a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjAvIr1l_f_AhU3hP0HHeOfA_YQFnoECBMQAQ&url=https%3A%2F%2Fpeople.cs.ksu.edu%2F~rhowell%2Fasymptotic.pdf&usg=AOvVaw2tWF9AgzzjeEv_RsiBB4E3&opi=89978449">fallable methodology</a>, but, seems to be pretty common in comp-sci, however, there seems to be no real standard for this. So, for our purposes, the following definition is sufficient:
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/77739281-b869-4578-a6d5-896ae95d43ba" alt=""></p>
This definition captures the situation we actually care about: when arguments n<sub>1</sub>,...,n<sub>k</sub> make g take on large values. It also agrees with the <a href="https://en.wikipedia.org/wiki/Univariate">univariate definition</a> of O(f(n)) when f(n) is an increasing function of n. Please note that other texts might treat multivariate finctions and asymptotic notation differently.
</p>
<h2>Randomisation & Probability:</h2>
<p align="left">
Some of the data structures presented in this study are randomised; they make random choices that are independent of the data being stored in them of the operations being performed on them. Due to this, performing the same operations more than once using these structures could result in different running times. When analysing these data structures we are interested in their average or expected running times.
</p>
<p align="left">
Customarily, the running time of an operation on a randomised data structure is a random variable, and we want to study its expected value. For a discrete random variable X taking on some countable universe U, the expected value of X, denoted by E[X], is given by the formula
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/59cfd7de-561d-48b3-af4f-0f98308a1005" alt=""></p>
Here Pr{ℰ} denotes the probability that the event ℰ occurs. In all of the examples in this study, these probabilities are only with respect to the random choices made by the randomised data structure; there is no assumption that the data stored in the structure, nor the sequence of operations performed on the data structure is random.
</p>
<p align="left">
One of the most important properties of expected values is <a href="https://brilliant.org/wiki/linearity-of-expectation/">linearity of expectation</a>. For any two random variables X and Y, E[X+Y] = E[X] + E[Y}. More generally, for any random variables X<sub>1</sub>,...,X<sub>k</sub>,
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/faa2ad9d-fa39-4ee6-87c4-ae4b49202294" alt=""></p>
<a href="https://brilliant.org/wiki/linearity-of-expectation/">Linearity of expectation</a> allows us to break down complicated random variables (like the left hand sides of the above equations) into sums of simpler random variables (the right hand sides).
</p>
<p align="left">
A lovely trick that we repeatedly use, is defining <a href="https://brilliant.org/wiki/discrete-random-variables-indicator-variables/">indicator random variables</a>. These binary variables are useful when we want to count something. For example, suppose we want to toss a fair coin k times and we want to know the expected number of times the coin turns up heads. Intuition tells us the answer is k/2, but if we try and prove it using the definition of expected value, we get
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/f95e5667-d9bf-4dd0-b563-db555fb87de9" alt=""></p>
This requires that we know enough to calculate <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/49aaece5-e6d5-4084-b8b2-62e02c79eb16" alt="">, and that we know the <a href="https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwiboOvKovf_AhX8g_0HHSh4AcUQFnoECFkQAQ&url=https%3A%2F%2Fmathweb.ucsd.edu%2F~gptesler%2F184a%2Fslides%2F184a_ch4slides_17-handout.pdf&usg=AOvVaw3VRtPywYKL4wAfZ2IsRCf8&opi=89978449">binomial identities</a> <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/28227a42-6f9b-4167-a560-abb9f5949898" alt=""> and <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/49945f45-63c5-4553-8980-b302b4524167" alt="">.
</p>
<p align="left">
Using indicator variables and linearity of expectation simplifies things. For each i∈{1,...,k}, define the indicator random variable
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/cff3bb3b-ee9b-4f03-863a-f48c116241a8" alt=""></p>
Then
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/26165ef7-8cee-419f-9876-2172c120c57f" alt=""></p>
Now, <img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/65118ebe-800c-4176-8ab5-8fe79983bd35" alt="">
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/4de69a41-e269-4f2a-9a59-db6ea3677e25" alt="Proof_indicatorvariable_simp"></p>
This is a bit of a roundabout way, but doesn't require that we know any <a href="https://en.wikipedia.org/wiki/Identity_(mathematics)">magical identities</a> or compute any <a href="https://en.wikipedia.org/wiki/Triviality_(mathematics)#Trivial_and_nontrivial_solutions">non-trivial probabilities</a>. Better than that, it agrees with the intuition that we expect half of the coin flips to turn up heads because each individual coin turns up heads with a probability of 1/2.
</p>



















<h2></h2>
<p align="left"></p>
<ul>
<li></li>
</ul>
<a href=""></a>
<img src="" alt="">