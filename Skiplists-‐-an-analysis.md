<h1>Skiplists ‐ an analysis</h1>
<h3>Introduction:</h3>
<p align="left">This section analyses the expected height, size, and length of the search path in a skiplist. It requires an understanding of basic <a href="https://en.wikipedia.org/wiki/Probability">probability</a>. This is because, several proofs are based on the basic observation about coin tosses:</p>
<h4>Lemma Skiplists.2</h4>
<p align="left">Let T be the number of times a fair coin is tossed up to and including the first time the coin turns up heads. Then E[T]=2.</p>
<h5>Proof:</h5>
<p align="left">
Suppose we stop tossing the coin the first time it comes up heads. We can define the <a href="https://brilliant.org/wiki/discrete-random-variables-indicator-variables/">indicator variable</a>
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/52c89279-915a-4af0-9d26-0a7ec6d96614" alt="skiplistAnalysisLemma-2"></p>
It should be noted that I<sub>𝒾</sub> if and only if the first 𝒾-1 coin tosses are tails, so E[I<sub>𝒾</sub>] = Pr{I<sub>𝒾</sub>=1} = 1/2<sup>𝒾-1</sup>. Regard that, T, the total number of coin tosses can be written as: <p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/45c6ff23-665f-425c-bac7-cb9558ad9688" alt="skiplistAnalysisDefinition-of-T"></p>
</p>
<p align="left">Which means,
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/d95e3047-d4ba-461d-9f52-d769bcb742bf" alt="skiplistAnalysisLemma-2-E T"></p>
</p>
<p align="left">The proceeding lemmata show that skiplists have linear size:</p>
<h4>Lemma Skiplists.3</h4>
<p align="left">The expected number of nodes in a skiplist containing n elements, not including occurences of the sentinel, is 2n.</p>
<h5>Proof:</h5>
<p align="left">The probability that any specific element, x, is included in list L<sub>r</sub> is 1/2<sup>r</sup>, therefore, the expected number of nodes in L<sub>r</sub> is n/2<sup>r</sup> (See <a href="">Mathematical background</a> in order to see how this is derived using indicator variables and linearity of expectation). So, the total expected number of nodes in all lists is</p>
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/6019a988-6f28-4171-8050-cbe69a6154d8" alt="skiplistAnalysisLemma-3"></p>
<h4>Lemma Skiplists.4</h4>
<p align="left">
The expected height of a skiplist containing n elements is at most logn+2.
</p>
<h5>Proof:</h5>
<p align="left">
For each r∈{1,2,3,...,∞}, we can define the indicator random variable
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/fcc31910-d0da-410f-baf2-e2cc827327c4" alt="skiplistAnalysisLemma-4"></p>
The height, h, of the skiplist can then be given by
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/67728d5f-daf8-4381-bdcc-d854c3c3555d" alt="skiplistAnalysisLemma-3-height"></p>
It should be noted that I<sub>r</sub> is never more than the length, |I<sub>r</sub>|, of I<sub>r</sub>, so E[I<sub>r</sub>]≤[|I<sub>r</sub>|] = n/2<sup>r</sup>.
</p>
<p align="left">
So, we have
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/1f190f07-43cd-4e74-a639-2024bd70acdc" alt="skiplistAnalysisLemma-3-expected-nodes"></p>
</p>
<h4>Lemma Skiplists.5</h4>
<p align="left">The expected number of nodes in a skiplist containing n elements, including all occurences of the sentinel, is 2n+O(logn).</p>
<h5>Proof:</h5>
<p align="left">By lemma Skiplists.3, the expected number of nodes, not including the sentinel, is 2n. The number of occurences of the sentinel is equal to the height, h, of the skiplist so, by lemma Skiplists.4 the expected number of occurences of the sentinel is at most logn+2 = O(logn).</p>
<h4>Lemma Skiplists.6</h4>
<p align="left">The expected length of a search path in a skiplist is at most 2logn+O(1).</p>
<h5>Proof:</h5>
<p align="left">
Considering the reverse search path for a node, x, would be the most simple way to envision this lemma. The path starts at the predecessor of x in L<sub>0</sub>. At any point in time, if the path can go up a level, then it does. If the path cannot go up a level then it goes left. It should be obvious that this is identical to the search path for x, but in reverse.
</p>
<p align="left">
The number of nodes that the reverse search path visits at a particular level, r, is related to the familiar experiment: Tosss a coin. If the coin shows heads, then move up and stop. Else, move left and repeat. The number of coin tosses before the heads represents the number of steps to the left that a reverse search path takes at a given level. It should be noted that this might overcount the number of steps to the left, since the experiment should end either at the first heads or when the search path reaches the sentinel, whichever comes first. This is not a problem since the lemma is only stating an upper bound. However, lemma Sjiplists.2 tells us that the expected number of coin tosses before the first heads is 1.
</p>
<p align="left">
Let S<sub>r</sub> denote the number of steps the forward search path takes at level r that go to the right. We have just argued that E[S<sub>r</sub>]≤1. Additionally, S<sub>r</sub>≤|L<sub>r</sub>|, since we cannot take more steps in L<sub>r</sub> than the length of L<sub>r</sub>, so E[S<sub>r</sub>]≤E[|L<sub>r</sub>|]=n/2<sup>r</sup>.
</p>
<p align="left">
Knowing this, we can now finish the proof of lemma Skiplists.4. Let S be the length of the search path for some node, u, in a skiplist, and let h be the height of the skiplist. Then
<p align="center"><img src="https://github.com/WilfullMurder/DataStructures-Java/assets/81480788/d5158267-bd81-4a72-8748-7067f8756043" alt="skiplistAnalysisLemma-6-height"></p>
The following theorem summarizes the reults in this section:
</p>
<h3>Theorem Skiplists.1:</h2>
<p align="left">A Skiplist containing n elements has expected size O(n) and the expected length of the search path for any particular element is at most 2logn+O(1).</p>