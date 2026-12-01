# Four questions in number theory and representation theory

I'm Hiroki Sugishita. I study how much arithmetic information can be recovered from the numbers we can count.

### How many endomorphism counts identify a supersingular elliptic curve?

In characteristic $p$, counting geometric endomorphisms in each degree through $\lfloor(p+4)/15\rfloor$ determines the Frobenius orbit of the curve's $j$-invariant. The last degree is needed for every prime congruent to 11 or 14 modulo 15. At $p=59$, two curves tie in degrees 1, 2 and 3. Degree 4 separates them with eight endomorphisms on one curve and six on the other. [Recognition theorem, fixed version](https://github.com/sugish/gross-lattice-crossings/blob/2d04a608346e7e75f570191cb63ddd61a33fede1/paper/recognition/sharp-recognition.tex#L52-L68) · [Explore the Gross lattice results by question](https://github.com/sugish/gross-lattice-crossings#research-questions)

A companion paper bounds the first norm at which each of two Gross lattices has more primitive vectors than the other. For each curve, consider the smallest absolute discriminant of a CM lift by an imaginary quadratic maximal order. The largest such minimum in characteristic $p$, divided by $p$, has upper limit $3/8$ over primes. The common CM reduction drafts ask when lifts with several prescribed discriminants can reduce to the same curve. [Gross lattice crossings](https://github.com/sugish/gross-lattice-crossings#the-general-upper-bound) · [Minimum discriminant and finite checks](https://github.com/sugish/gross-lattice-crossings/blob/93e095b7b92a118419b3dc65d5d17cb4dbef2dab/paper/fundamental-cm/draft.md) · [Common CM reductions and examples](https://github.com/sugish/gross-lattice-crossings/tree/main/paper/cm-reductions)

### Which quadratic form spends more time above its share of the primes?

The forms $u^2+uv+6v^2$ and $u^2+uv+21v^2$ each represent one sixth of the primes in the limit. Assuming GRH for four specified $L$-functions, the second form's lower logarithmic lead density exceeds the first form's upper logarithmic lead density. The comparison holds even without knowing whether either lead density converges. [Compare the verification routes](https://github.com/sugish/prime-race-23-83#the-comparison) · [Fixed numerical bounds](https://github.com/sugish/prime-race-23-83/blob/01352309ef86f2b2bfee42c7af2b80097d6eace5/README.md#the-comparison)

### How far does a factorial lattice index swing from its main term?

In each of the cubic fields of discriminants $-23$ and $-31$, the centered logarithmic index makes large excursions in both directions infinitely often, unconditionally. Its first negative value occurs at 585 in the first field and 8,995 in the second. A second theorem determines how damping the weights changes the sign behavior for the least-common-multiple lattice. [First negative values and computations](https://github.com/sugish/cubic-lattice-oscillations#readme) · [Factorial lattice theorem](https://github.com/sugish/cubic-lattice-oscillations/blob/c83a13a23862af61a1a5861ed862218125be4c0b/main-theorem.en.md) · [Effect of damping](https://github.com/sugish/cubic-lattice-oscillations/blob/c83a13a23862af61a1a5861ed862218125be4c0b/weights.en.md#unconditional-sign-and-oscillation)

### Which character values survive a finite unitary theta lift?

At target rank $2r-1$, an integer combination of source character values for $U_r(2)$ is recoverable precisely when the sum of its coefficients is divisible by $3,6,12,3$ for $r=2,3,4,\ge5$, respectively. For instance, a lift from rank 4 to rank 7 recovers the difference of any two class values. Recovering one class value on its own takes a multiplier of 12. [Rank examples and computations](https://github.com/sugish/finite-unitary-theta-stability#readme) · [Boundary theorem and proof](https://github.com/sugish/finite-unitary-theta-stability/blob/1d1d5e4a9fdd5b9fd4f73e25436eca33aa7a1f4d/boundary-index.md#which-character-values-can-be-recovered-at-the-boundary)
