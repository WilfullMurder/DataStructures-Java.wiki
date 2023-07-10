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

<h4>Lemma Skiplists.3</h4>
<h4>Lemma Skiplists.4</h4>




<h2></h2>
<p align="left"></p>
<a href=""></a>
<img src="" alt="">
<li></li>