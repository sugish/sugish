# Four questions in number theory and representation theory

I study questions about primes, lattices, and finite groups. These projects include mathematical proofs, reproducible computations, and, in several cases, Lean formalizations.

**[Prime races](https://github.com/sugish/prime-race-23-83) · Why 2,539 versus 1,959,241?**  
Two quadratic forms each represent one sixth of all primes in the limit. One first exceeds that share at 2,539; the other takes until 1,959,241. Assuming the generalized Riemann hypothesis (GRH) for four L-functions, the early leader also spends more time ahead on a logarithmic scale.

**[Gross lattices](https://github.com/sugish/gross-lattice-crossings) · How far must we search before each lattice wins?**  
At a given norm, the lattice with more primitive vectors wins. My preprint gives a search bound of 1369p for every pair of distinct maximal-order types. At p = 59, one explicit pair first wins in opposite directions at norms 16 and 19. [Paper](https://github.com/sugish/gross-lattice-crossings/blob/main/paper/gross-lattice-crossings.pdf) · [What Lean verifies](https://github.com/sugish/gross-lattice-crossings/tree/main/lean)

**[Finite unitary theta lifts](https://github.com/sugish/finite-unitary-theta-stability) · Why do the indices go 3, 6, 12, then back to 3?**  
One target rank below stability, an integer lattice measures which character data can be recovered. Its index in the stable lattice is 3, 6, and 12 at source ranks 2, 3, and 4, then 3 at every rank from 5 onward.

**[Oscillations in cubic fields](https://github.com/sugish/cubic-lattice-oscillations) · Why does a lattice index swing above and below its main term?**

In two cubic fields, the logarithm of a factorial lattice index makes large excursions in both directions. The proof works without GRH: either a pole survives to the right of the critical line, or values of the Riemann zeta function at Artin L-function zeros on the line yield the oscillation.

**日本語で読む方へ**  
初めての方には、具体的な数字から入れる[素数レースの日本語版](https://github.com/sugish/prime-race-23-83/blob/main/README.ja.md)がおすすめです。論文とLeanの証明を読みたい方は[Gross格子](https://github.com/sugish/gross-lattice-crossings#japanese-summary)からどうぞ。
