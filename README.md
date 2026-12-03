# Four questions in number theory and representation theory

I'm Hiroki Sugishita. I study how much arithmetic information can be recovered from the numbers we can count.

| Research repository | Paper | Zenodo DOI |
|---|---|---|
| [Gross lattices and supersingular curves](https://github.com/sugish/gross-lattice-crossings) | A sharp degree bound for recognizing supersingular elliptic curves from endomorphism counts | [10.5281/zenodo.24745055](https://doi.org/10.5281/zenodo.24745055) |
| [Gross lattices and supersingular curves](https://github.com/sugish/gross-lattice-crossings) | Primitive representation counts of Gross lattices cross at linear norm | [10.5281/zenodo.24745122](https://doi.org/10.5281/zenodo.24745122) |
| [Prime races for quadratic forms](https://github.com/sugish/prime-race-23-83) | Logarithmic lead densities for the principal forms of discriminants −23 and −83 | [10.5281/zenodo.24745936](https://doi.org/10.5281/zenodo.24745936) |
| [Factorial lattices in cubic fields](https://github.com/sugish/cubic-lattice-oscillations) | Two-sided oscillations of factorial lattice indices in two complex cubic fields | [10.5281/zenodo.24746133](https://doi.org/10.5281/zenodo.24746133) |
| [Finite unitary theta lifts](https://github.com/sugish/finite-unitary-theta-stability) | Integral recovery of character values at the boundary of finite unitary theta lifts | [10.5281/zenodo.24745897](https://doi.org/10.5281/zenodo.24745897) |

### How many endomorphism counts identify a supersingular elliptic curve?

In characteristic $p$, Ogg's theorem applied to differences of theta series shows that counting geometric endomorphisms in each degree through $g(X_0(p))=p/12+O(1)$ determines the Frobenius orbit of the curve's $j$-invariant. The recognition paper sharpens this cutoff to $\lfloor(p+4)/15\rfloor$. The last degree is needed for every prime congruent to 11 or 14 modulo 15, two classes of combined relative density $1/4$ among the primes. At $p=59$, two curves tie through degree 3, then have eight and six endomorphisms in degree 4. [Read the recognition paper (PDF, Theorem 1.1 on page 1)](https://github.com/sugish/gross-lattice-crossings/blob/914f6a12cacd709e932bd2a7d80826f69b2f6351/paper/recognition/sharp-recognition.pdf) · [Proof source and comparison with Ogg's bound](https://github.com/sugish/gross-lattice-crossings/blob/914f6a12cacd709e932bd2a7d80826f69b2f6351/paper/recognition/sharp-recognition.tex#L53-L118) · [Explore the Gross lattice results by question](https://github.com/sugish/gross-lattice-crossings#research-questions)

A companion paper bounds the first norm at which each of two Gross lattices has more primitive vectors than the other. For each curve, consider the smallest absolute discriminant of a CM lift by an imaginary quadratic maximal order. The largest such minimum in characteristic $p$, divided by $p$, has upper limit $3/8$ over primes. The common CM reduction drafts ask when lifts with several prescribed discriminants can reduce to the same curve. [Gross lattice crossings](https://github.com/sugish/gross-lattice-crossings#the-general-upper-bound) · [Minimum discriminant and finite checks](https://github.com/sugish/gross-lattice-crossings/blob/914f6a12cacd709e932bd2a7d80826f69b2f6351/paper/fundamental-cm/draft.md) · [Common CM reductions and examples](https://github.com/sugish/gross-lattice-crossings/tree/main/paper/cm-reductions)

### Which quadratic form spends more time above its share of the primes?

The forms $u^2+uv+6v^2$ and $u^2+uv+21v^2$ each represent one sixth of the primes in the limit. Assuming GRH for four specified $L$-functions, the second form's lower logarithmic lead density exceeds the first form's upper logarithmic lead density. The comparison holds even without knowing whether either lead density converges. [Read the density comparison (PDF)](https://github.com/sugish/prime-race-23-83/blob/183cf3d4cb0bafd6ed4c79008a9eb1a61757626a/paper/lead-densities.pdf) · [Compare the two verification routes](https://github.com/sugish/prime-race-23-83#the-comparison)

### How far does a factorial lattice index swing from its main term?

In each of the cubic fields of discriminants $-23$ and $-31$, the centered logarithmic index makes large excursions in both directions infinitely often, unconditionally. Its first negative value occurs at 585 in the first field and 8,995 in the second. A second theorem determines how damping the weights changes the sign behavior for the least-common-multiple lattice. [Read the factorial lattice theorem (PDF)](https://github.com/sugish/cubic-lattice-oscillations/blob/5cc37db1061ab7b58b48252406f54478c6d8aff5/paper/factorial-oscillations.pdf) · [Reproduce the first sign changes](https://github.com/sugish/cubic-lattice-oscillations#readme) · [Effect of damping](https://github.com/sugish/cubic-lattice-oscillations/blob/34c26bb7c6d692a1b9363c5c14f22137a2017df1/weights.en.md#unconditional-sign-and-oscillation)

### Which character values survive a finite unitary theta lift?

At target rank $2r-1$, an integer combination of source character values for $U_r(2)$ is recoverable precisely when the sum of its coefficients is divisible by $3,6,12,3$ for $r=2,3,4,\ge5$, respectively. For instance, a lift from rank 4 to rank 7 recovers the difference of any two class values. Recovering one class value on its own takes a multiplier of 12. [Read the integral recovery theorem (PDF)](https://github.com/sugish/finite-unitary-theta-stability/blob/c732ca3357937209b1a2c4343048bc7b7dbae4c0/paper/integral-unitary-recovery.pdf) · [Compare three target ranks](https://github.com/sugish/finite-unitary-theta-stability#three-targets-for-the-same-source)
