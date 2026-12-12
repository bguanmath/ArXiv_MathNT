# Daily Papers
The project automatically fetches the latest papers from arXiv.

Last update: 2026-12-12

Displaying the latest papers from categories: math.NT, math.RT



---

### \[<a href='https://arxiv.org/abs/2612.17291v1'>2612.17291</a>\]&nbsp; **Two-Element Extension Dichotomy for Conway-Guy Tails and a Machine-Checked Classification for n = 11**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Le Shen &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** cs.DM &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 10 pages, 2 tables. All main results (Theorems 1.1, 1.3, 1.5, 2.4 and Proposition 1.2) are formally verified in Lean 4.19.0 with standard axioms only (zero sorry/admit/native_decide). Code and CI verification suite: https://github.com/s17765152890-gif/conway-guy-rigidity (tag v1.0.2)

<details><summary>Abstract</summary><p>A finite set of positive integers is sum-distinct if all of its subset sums are pairwise distinct. For the Conway-Guy sequence $u_0 = 0$, $u_1 = 1$, $u_n = 2u_{n-1} - u_{p(n)}$ with $p(n) = n - 1 - \mathrm{round}(\sqrt{2(n-1)})$ ($n \ge 2$), let $S_n = \{a_0(n) < \dots < a_{n-1}(n) = u_n\}$ ($a_i(n) = u_n - u_{n-1-i}$) and $C_{n-2} = S_n \setminus \{a_0(n), a_1(n)\}$. Building on the signed subset-sum interval bounds of Lunnon (1988, Theorem 3.9), we give a self-contained Lean 4 formalization of the two contiguous forbidden bands $[1, a_1(n)-a_0(n)-1]$ and $[a_1(n)+1, a_0(n)+a_1(n)-1]$ in the difference set of $C_{n-2}$ for all $n \ge 5$. From these bands we derive a sharp all-$n$ dichotomy for every $n$-element sum-distinct extension $C_{n-2} \cup \{x, y\}$ with $x, y \notin C_{n-2}$ and $0 < x < y < a_0(n) + a_1(n)$: away from the triangular transitions $p(n) = p(n-1)$ ($n \in \{5, 8, 12, 17, 23, \dots\}$), $(x, y) = (a_0(n), a_1(n))$ is unique; at every transition, the sole alternative is the same-height twin $(a_1(n)-a_0(n), a_0(n))$, which always exists by a universal $\{2d, 3d\} \mapsto \{d, 2d\}$ swap lemma (unifying the known twins at $n = 5, 8$). For $n = 11$ ($u_{11} = 594$, $a_0 + a_1 = 718$), we further establish across all $\binom{11}{2} = 55$ nine-element cores (allowing arbitrary permutations, unbounded replacements, and subset-sum reordering) that every $11$-element sum-distinct set sharing at least nine elements with $S_{11}$ and bounded by $718$ is either $S_{11}$ or one of exactly $15$ explicit sets attaining $718$. All main results are formally verified by the Lean 4.19.0 kernel with standard axioms only (zero sorry, admit, or native_decide). A separate dual-verified computation (not formalized in Lean) shows that even under three replacements ($165$ cores), the minimum non-seed maximum remains $718$. Neither result alters $526 \le f(11) \le 594$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17278v1'>2612.17278</a>\]&nbsp; **Integral of meromorphic modular forms via a two-variable kernel**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Kam Cheong Au &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We evaluate the real parts of a class of integrals of meromorphic modular forms in terms of real-analytic Eisenstein series, provided the corresponding cusp space is trivial. When the poles lie at CM points and the class group is small, we obtain explicit evaluations in terms of Dirichlet $L$-functions, including examples that have not yet been recorded in the literature. Our method uses a two-variable integration kernel and a creative-telescoping style identity. We also discuss connections to magnetic modular forms, non-critical $L$-values of CM forms, Shintani $L$-functions, and the algebraic theory of polylogarithms.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.10148v2'>2612.10148</a>\]&nbsp; **A sequence over an integer alphabet of size $8$ with all nonzero shifted Hankel determinants**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Cora Shallit, Jeffrey Shallit &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** This version also gives the alphabet size $7$ example

<details><summary>Abstract</summary><p>We give a sequence over a set of $8$ positive integers where all shifted Hankel determinants are nonzero. This is a generalization of Axel Thue's classic construction of an overlap-free sequence. The associated formal Laurent series has its coefficients in the same $8$-element set and achieves the optimal $t$-adic Littlewood constant. In a postscript, we briefly sketch how to reduce $8$ to $7$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17261v1'>2612.17261</a>\]&nbsp; **Improved bilinear forms in the Fourier coefficients of half-integral weight cusp forms**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Aritra Ghosh &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $f$ be a holomorphic cusp form of weight $k=\ell+\frac12$ where $\ell\ge2$, $\ell\in\mathbb Z$, for $Γ_0(N)$ with $N\equiv0\bmod4$, having normalized Fourier coefficients $f_n$. Also let $ψ\bmod c$ be a primitive character where $c\equiv0\bmod N$. Duke and Iwaniec proved (see \cite{DI90}) that $\sum_{p\le X}ψ(p)f_p\ll X^{155/156+\varepsilon}$. In this article we improve this exponent to $31/32$. The main new input is a Type~I estimate, which improves some of the estimates of the bilinear forms discussed in \cite{DI90}, \cite{DI91}. Also in this article we prove the self-dual form conjectured in (3) of \cite{DI91} in the ranges $Y\le X^{1/4}$ and $X\le Y^{1/4}$ (for sequences supported on integers co-prime to a fixed number depending on $f$), and we show that the condition that $n$ is square-free in this conjecture cannot be removed.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17242v1'>2612.17242</a>\]&nbsp; **The source of the Riemann xi-function**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Masatoshi Suzuki &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 35 pages, 2 figures

<details><summary>Abstract</summary><p>Lagarias (2006) pointed out that, under the Riemann hypothesis and the assumption that the nontrivial zeros are simple, there exists a system of linear ordinary differential equations whose solution gives the Riemann xi-function and its derivative. In this paper, we use Weil's explicit formula to construct this system explicitly without assuming the Riemann hypothesis. We then study the evolution in reverse, following this system from the Riemann xi-function back to its initial state, and determine how the behavior at the endpoint depends on whether the Riemann hypothesis holds. We also give several results on the motion and distribution of the zeros of the entire functions that arise in this process.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.25050v2'>2611.25050</a>\]&nbsp; **The Erdős--Ginzburg--Ziv constant of $\mathbb Z_n^3$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Dongchun Han, Hanbin Zhang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>The Erdős--Ginzburg--Ziv constant $\mathsf s(\mathbb Z_n^r)$ is the least positive integer $t$ such that every sequence of $t$ elements of $\mathbb Z_n^r$ contains $n$ terms whose sum is zero. In this paper, we prove that $$\mathsf s(\mathbb Z_n^3)=9n-8$$ for every sufficiently large odd integer $n$. We also determine the sequences of maximum length having no zero-sum subsequence of length $n$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.12309v2'>2612.12309</a>\]&nbsp; **The ADHM construction as an equivalence of derived categories**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Søren Gammelgaard &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 30 pages, comments welcome v2: corrected mistaken cross-references, several other small fixes

<details><summary>Abstract</summary><p>We define the category of freely framable sheaves on $\mathbb P^2$, and show that this category is derived equivalent to the category of modules of the ADHM quiver algebra. We also show that this derived equivalence is realised through HRS-tilting with respect to explicit torsion theories in either category.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17214v1'>2612.17214</a>\]&nbsp; **q-Mullineux involution from quantum monodromy**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Galyna Dobrovolska, Eugene Gorsky, Andrey Smirnov &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 19 pages, 1 figure

<details><summary>Abstract</summary><p>We study the operator $B$ describing the monodromy of the quantum connection for $Hilb^{m}(\mathbb{C}^2)$ around the root-of-unity singularity located at $e^{2πi a/n} \in \mathbb{P}^1$. Using the level-one quantum Fock space and its commuting quantum affine and Heisenberg actions, we construct a natural square root $B=H^2$. We construct a basis of the full Fock space that agrees with the Leclerc--Thibon canonical basis on $n$-regular partitions but differs from it in general, and show that the half-monodromy operator $H$ acts in this basis by a $q$-weighted extended Mullineux involution.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.24452v2'>2611.24452</a>\]&nbsp; **An Explicit Uniform Connectivity Bound for Generalized Markoff Graphs**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Mingxu Jiang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 21 pages

<details><summary>Abstract</summary><p>Let $X_D$ be the generalized Markoff surface $x^2+y^2+z^2-xyz=D$ over $\mathbb F_p$. We prove that, for every prime $p>10^{180}$ and every $D\in\mathbb F_p\setminus\{4\}$, the three Vieta involutions act transitively on the trace triples of generating pairs of $\mathrm{SL}_2(\mathbb F_p)$ lying on $X_D$. Combining a uniform primitive-fiber endgame with Chen's orbit-size lower bound and weighted maximal-divisor estimates, we first obtain a preliminary bound of $10^{320}$. We then introduce fractional covers with multiplicative divisor weights to obtain the improved bound. An explicit descent from Nielsen transitivity to transitivity under the Vieta involutions alone completes the argument.</p></details>

---

### \[<a href='https://arxiv.org/abs/2301.01598v5'>2301.01598</a>\]&nbsp; **Non-arithmetic hyperbolic orbifolds attached to unitary Shimura varieties**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Olivier de Gaay Fortman &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 35 pages. v5: paper streamlined and shortened in response to referee comments; to appear in Ann. Sci. Éc. Norm. Supér

<details><summary>Abstract</summary><p>We develop a new method of constructing non-arithmetic lattices in the projective orthogonal group $\text{PO}(n,1)$ for every integer $n$ larger than one. The technique is to consider anti-holomorphic involutions on a complex arithmetic ball quotient, glue their fixed loci along geodesic subspaces, and show that the resulting metric space carries canonically the structure of a complete real hyperbolic orbifold. The volume of several of these non-arithmetic orbifolds can be explicitly calculated.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17159v1'>2612.17159</a>\]&nbsp; **A Haar-like uniqueness property for measures on the places of $\overline{\mathbb Q}$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Charles L. Samuels &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Using a certain invariant measure $λ$ on the set of places $Y$ of $\overline{\mathbb Q}$, Allcock and Vaaler showed how to represent $\overline{\mathbb Q}^\times/{\overline{\mathbb Q}^\times_{\mathrm{tors}}}$ as an $L^1$-space. Later work of the author established, among other things, the existence of many measures on $Y$ which are used in various Riesz-type Representation Theorems. We define a natural Galois action on measures on $Y$ and prove that, up to local scaling, $λ$ is the unique measure which is invariant under this action. In this way, $λ$ satisfies a uniqueness property which is analogous to that of the Haar measure on a locally compact group. Our work includes a complete classification of those measures which are invariant under open subgroups of $\mathrm{Gal}(\overline{\mathbb Q}/\mathbb Q)$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17112v1'>2612.17112</a>\]&nbsp; **Lagrange's four-square theorem with two prime and two almost prime variables**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Yu-Chen Sun &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Every sufficiently large integer $N\equiv4\pmod{24}$ is a sum $p_1^2+p_2^2+A^2+B^2$, where $p_1,p_2$ are distinct primes and each of $A,B \in P_r$ for some absolute constant $r$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17095v1'>2612.17095</a>\]&nbsp; **Quasifinite modules for polynomial ideals of differential operators on the circle**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Haibo Chen, Yang Chen, Yongtao Liu, Yucai Su &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $\mathcal D$ be the algebra of differential operators on the circle and $D=x\,d/dx$. For any nonzero polynomial $p$, we prove that every graded-simple quasifinite module over $\mathcal D p(D)$ or its standard central extension is simple. Those which are neither highest- nor lowest-weight modules are precisely the simple quotients of natural modules and the restricted duals of these quotients. This generalizes the classifications for ${\mathcal W}_{1+\infty}$ and ${\mathcal W}_\infty$ to arbitrary polynomial ideals.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.14385v2'>2612.14385</a>\]&nbsp; **Quadratic supercongruences for total-degree truncations of factorial-ratio series**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Santiago Pineda Montoya &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 38 pages, 1 figure

<details><summary>Abstract</summary><p>Let $m_1,\dots,m_r\ge2$ be integers with sum $c$. Consider the series $\mathcal{F}$ in $d$ variables with coefficients $\prod_ν(m_ν|\boldsymbol{n}|)!/\prod_i(n_i!)^c$, where $|\boldsymbol{n}|=\sum_i n_i$. Integral canonical coordinates define a Frobenius lift $\boldsymbolΣ$ by raising those coordinates to the $p$-th power. For every odd prime $p$ and every positive integer $N$ divisible by $p$, the quotient $\mathcal{F}/(\mathcal{F}\circ\boldsymbolΣ)$ agrees modulo $p^{2v_p(N)}$ with the corresponding quotient of total-degree truncations at $N$ and $N/p$. Specialization proves the truncation congruence of Beukers and Vlasenko for the hypercubic, simplicial and hyperoctahedral families, formally for every odd prime and in the completed ordinary ring under explicit geometric hypotheses. The proof combines exact interpolation of coefficients and logarithmic columns, bounded integral factorization through a canonical Hessian, and a carry estimate for terms crossing a total-degree boundary. The prime $3$ is treated separately. Explicit defects at $p=3$ and $p=5$ show that the exponent cannot be increased uniformly.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17056v1'>2612.17056</a>\]&nbsp; **Structure, Complexity, and Sharp Boundaries of Meta-Automatic and Meta-Regular Sequences**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Yubo Ding &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 45 pages, 9 tables

<details><summary>Abstract</summary><p>Self-referential divide-and-conquer sequences look up earlier terms at indices shifted by their own values. Over a finite alphabet, any such base-$q$ recurrence of finite nesting depth collapses to an ordinary $q$-automatic sequence whenever every nested call shrinks the index by a factor of at least $q$; the same collapse holds for unbounded integer recurrences driven by linear modulo-$m$ feedback ($m \geq 2$), giving $k$-regularity. When power scaling or this strict index contraction fails, explicit counterexamples break $b$-automaticity and $b$-regularity for every base $b \geq 2$, whereas within the contractive class we find exact factor complexity formulas for the balanced families $\mathcal{M}_1$ and $\mathcal{M}_2^{(m)}$, the rank law $\mathrm{rank}_2(a_m) = 2ψ(m)$, and exact joint spectral radii for branching mod-$2$ Stern sequences.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17054v1'>2612.17054</a>\]&nbsp; **Deterministic Primality Testing in Nearly Cubic Time under GRH**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Chaoyang Qin, Xiaoming Sun &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** cs.CC &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 36 pages, 6 tables. Comments are welcome

<details><summary>Abstract</summary><p>Under the generalized Riemann hypothesis for Dirichlet $L$-functions (GRH), Miller's primality test determines whether an $L$-bit integer is prime in $\tilde{O}(L^4)$ deterministic bit operations, a bound that has stood as the best known for decades. In this note, we present a deterministic primality test assuming only GRH, running in $O(L^3 e^{O(\sqrt{\ln L\,\ln\ln L})})$ bit operations, which is $o(L^{3+\varepsilon})$ for all fixed $\varepsilon > 0$. Furthermore, when combined with the lattice-reduction algorithm from the recent preprint of Zhou, Wang, and Wang, our framework improves the bound further to $\tilde{O}(L^3)$. Both algorithms combine a short Miller test with Frobenius tests in cyclic CM fields.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17021v1'>2612.17021</a>\]&nbsp; **Eisenstein sheaves, Hall categories, and Canonical bases**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Jiangfan Yuan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 121 pages, comments are welcome!

<details><summary>Abstract</summary><p>For a smooth projective curve X, we study the stacks of coherent sheaves on X, automorphic forms induced by Eisenstein series, and quantum algebraic structures that are encoded by Hall products. We give a construction of Hall categories of curves, and construct a categorification of spherical Hall algebras of curves. We show that Lusztig sheaves, which are simple constituents of Laumon's Eisenstein sheaves, form a canonical basis of spherical Hall algebra. We study the microlocal behavior of Lusztig sheaves via Donaldson-Thomas theory. We prove the miraculousity of stacks of coherent sheaves, as byproducts, we describe an Alvis-Curtis-type duality and categorical trace of Frobenius of character sheaves for Lie algebras.</p></details>

---

### \[<a href='https://arxiv.org/abs/2605.14871v11'>2605.14871</a>\]&nbsp; **On Maximal Prime Gaps**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Cheng-TIng Wang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** attempt to revamp the proof, again

<details><summary>Abstract</summary><p>In this paper, we show that the gap between a prime number $p_n$ and its consecutive prime $p_{n+1}$ is on the order of $\log^2{p_n}$; consequently, we show the existence of a prime in certain types of intervals.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.17002v1'>2612.17002</a>\]&nbsp; **VOA realization of modular subcategories and a ribbon obstruction**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Binghui Li, Jianqi Liu &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.QA &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>In this paper, we study the realization problem for modular subcategories of unitary VOA module categories. We prove that every sub-MTC of the module category of a positive-definite even lattice VOA, an affine VOA at positive integral level, a parafermion VOA $K(\mathfrak{sl}_2,k)$, or a unitary Virasoro minimal model has a completely unitary strongly rational VOA realization. The proof uses centralizer cancellation, lattice realizations of pointed modular categories, and affine and Virasoro tensor-category equivalences. On the other hand, we prove that a nontrivial order-two simple current of a strongly rational VOA has positive conformal weight. It follows that a modular ribbon category whose underlying fusion category is pseudo-unitary can have a strongly rational realization only if its spherical structure is the canonical positive one. In particular, the signed semion category is a sub-MTC of ${\rm Rep}(M(3,5))$ but has no strongly rational ribbon realization.</p></details>

---

### \[<a href='https://arxiv.org/abs/2610.31460v4'>2610.31460</a>\]&nbsp; **Deep holes of Reed-Solomon and projective Reed--Solomon codes**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Xiang Fan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** cs.IT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 56 pages, two chapters. Chapter 1 extends v3, giving classification results for deep holes of Reed-Solomon codes on arbitrary evaluation sets, with the Cheng-Murray and Wu-Hong conjectures as special cases. Chapter 2 gives classification results for deep holes of projective Reed-Solomon codes in almost all dimensions and for small redundancies

<details><summary>Abstract</summary><p>We study deep holes of Reed-Solomon (RS) and projective Reed-Solomon (PRS) codes. For RS codes on $D\subseteq\mathbb F_q$, $n=|D|$, $2\le k\le n-2$, we classify deep holes for $q\ge127$ and $n\ge q+1-\max\{\sqrt{q/3.2603},\sqrt{5q/4}-8\}$: up to codewords and nonzero scalars, they are $X^k$ and $(X-b)^{-1}$ ($b\notin D$), with even-characteristic exceptions at $k=2$ and redundancy three. For large $q$, $n\ge\lfloor q/2\rfloor+2$ suffices if $n-k\ge5$ and $k\ge C(q\log q)^{1/3}$. We settle the full-length and primitive cases for all $q$, give sharp dimension and redundancy-four thresholds, and relate the least uniform length to complete nonconic arcs, determining it for large square fields. Using annihilating binary forms, we construct subfield families in every admissible least degree, classify a cubic family and exclude degrees above $d$ for $k\ge((d!)^{1/d}+ε)q^{(d+1)/(2d)}$ for fixed $d\ge2$, $ε>0$ and large $q$. For PRS codes with $2\le k\le q-2$ and $r=q+1-k\ge8$, we classify deep holes under explicit linear bounds in $r$, or for $q\ge10^9$, $k\ge9\log q$ ($15\log q/2$ for $q\ge6\cdot10^{11}$). Their projective syndromes are exactly the $q(q+1)^2/2$ off-curve rational points on rational tangents and conjugate secants of the normal rational curve. We classify and count deep holes at redundancies five through twelve and with cubic apolar generators in arbitrary redundancy, using finite small-field computations except at redundancy five. We classify and count quartic-generator families for $k=2$ in even characteristic and odd $q\ge60025$ (rational-root families for odd $q\ge29$), exclude quartics without rational roots for $k=3$, $q\ge60025$, and a further even-characteristic family, and give uniform exclusion criteria for arbitrary least degree $a$, including $q\ge2048a^2$ under dimension and redundancy conditions. We determine projective orbits.</p></details>

---

### \[<a href='https://arxiv.org/abs/2604.25969v4'>2604.25969</a>\]&nbsp; **A Method for Estimating the Number of Arithmetic Objects with Prescribed Accuracy: From the Multidimensional Bateman Horn Conjecture to Manin**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Victor Volfson &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Update of arXiv: 2604.25969 (generalization of the method to a general interval framework for arithmetic asymptotics, including the Manin conjecture). 25 pages

<details><summary>Abstract</summary><p>This version continues the study in which a certified algorithm was constructed for computing the singular series of the multidimensional Bateman Horn conjecture with guaranteed accuracy. Here this approach is transferred to a general class of arithmetic asymptotics, including the Manin conjecture for rational and integral points of bounded height. We propose a general interval framework for passing from arithmetic asymptotic expansions to rigorous interval estimates of counting functions at a finite height, applicable whenever certified coefficient oracles and an explicit remainder bound are available. The framework consistently controls the truncation of non Archimedean Euler products and the truncation of the Archimedean asymptotic series with explicit remainder control. We introduce an axiomatic model of a certified asymptotic expansion and construct an adaptive computational scheme that automatically selects the expansion depth and distributes the error budget between coefficients and the remainder. We prove theorems on the validity of interval localization, on the stabilization of truncation thresholds for one of the balancing rules, and on the sufficiency of a single refinement call under a condition on the certified lower bound. The novelty consists in formalizing the passage from asymptotics to an interval given the inputs: constructing the oracles and remainder bounds for new problems remains the subject of separate research and is not solved here in general form. Where such inputs are already available, the method yields a rigorous interval con taining the true number of objects; otherwise only the leading term is certified. The approach is illustrated on a smooth Segre quadric, the projective plane, and three-term arithmetic progressions of primes.</p></details>

---

### \[<a href='https://arxiv.org/abs/2410.03048v4'>2410.03048</a>\]&nbsp; **Non-vanishing for cubic Hecke $L$-functions**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Chantal David, Alexandre de Faveri, Alexander Dunn, Joshua Stucky &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 93 pages. To appear in Forum of Mathematics Pi

<details><summary>Abstract</summary><p>Let $ω$ be a primitive cubic root of unity. We study the non-vanishing problem for the family of Hecke $L$-functions associated to primitive cubic characters defined over the Eisenstein quadratic number field $\mathbb{Q}(ω)$. We prove unconditionally that a positive proportion of Hecke $L$-functions associated to the cubic residue symbols $χ_q$ with $q \in \mathbb{Z}[ω]$ squarefree and $q \equiv 1 \pmod{9}$ do not vanish at the central point. Our proof goes through the method of first and second mollified moments. The principal new contribution of this paper is the asymptotic evaluation of the mollified second moment with power saving error term. No asymptotic formula for the mollified second moment of a cubic family was known (even over function fields) prior to the writing of this paper. Our new approach makes crucial use of Patterson's evaluation of the Fourier coefficients of the cubic metaplectic theta function, Heath-Brown's cubic large sieve, and a Lindelöf-on-average upper bound for the second moment of cubic Dirichlet series that we establish. The significance of our result is that the (unitary) family considered does not satisfy a perfectly orthogonal large sieve bound. This is quite unlike other families of Dirichlet $L$-functions in the literature for which unconditional results are known: the symplectic family of quadratic characters and the unitary family of all Dirichlet characters $χ\pmod{q}$. Consequently, our proof has fundamentally different features from the corresponding works of Soundararajan and of Iwaniec and Sarnak.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16949v1'>2612.16949</a>\]&nbsp; **Tangent spaces of smooth Schubert varieties**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Jaehyun Hong, Donggun Lee, Eunjeong Lee &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $G$ be a connected semisimple algebraic group over $\mathbb C$, and let $B \subset G$ be a Borel subgroup. For a smooth Schubert variety in $G/B$, its tangent space at the identity coset is a $B$-submodule of $\mathfrak{g}/\mathfrak{b}$. We call a $B$-submodule of $\frak g / \frak b$ \emph{realizable} if it occurs in this way. In this paper, we answer a question of Carrell by giving explicit necessary and sufficient conditions for a $B$-submodule to be realizable in types $\mathsf B$, $\mathsf C$, and $\mathsf D$. Since every $B$-submodule is known to be realizable in type $\mathsf A$, this completes the classification in all classical types. As an application, we derive explicit formulas for the number of realizable $B$-submodules in types $\mathsf B$, $\mathsf C$, and $\mathsf D$. We also provide a complete list of realizable $B$-submodules in the exceptional types.</p></details>

---

### \[<a href='https://arxiv.org/abs/2507.05792v5'>2507.05792</a>\]&nbsp; **Admissible Decomposition and Bloch Groups of CM Fields**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Wenhuan Huang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>This article generalizes the results in Burns et al.(2022). We introduce a method to construct a full-rank subgroup of Bloch group of a CM field, by calculating perfect binary Hermitian forms, admissible decomposition and cell complex of equivalent classes of faces.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16919v1'>2612.16919</a>\]&nbsp; **Trilinear Rankin--Cohen Brackets via Representation Theory**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Andrei Mandelshtam, Shaul Zemel &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 47 pages

<details><summary>Abstract</summary><p>We construct minimal trilinear operators on modular forms using vector-valued modular forms, and define maps that will be used in a sequel paper for considering multilinear operators of more modular forms.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16888v1'>2612.16888</a>\]&nbsp; **Power-saving bounds for analytic and Mordell-Weil Ranks of Elliptic Curves Over Cyclotomic Fields**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Sudhanshu Shekhar, L. Narendra Singh, Saurabh Kumar Singh &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $E$ be an elliptic curve defined over $\mathbb{Q}$, and let $K_q=\mathbb{Q}(ζ_q)$ be the $q$-th cyclotomic field, where $q$ is a prime. We establish power-saving bounds for both analytic rank and Mordell-Weil rank of $E$ over $ K_q$ by showing that, for every $ \varepsilon> 0$ $$ \rank_{an}E(K_q)\ll_{E,\varepsilon}q^{7/10+\varepsilon}, \text{ and } \rank E(K_q)\ll_{E,\varepsilon}q^{7/10+\varepsilon}. $$ On the analytic side, this improves the previous bound on the exponent from $ 45/52$ to $7/10$. On the algebraic side, we combine the resulting non-vanishing theorem with Kato's work and uniform estimates for Selmer groups over cyclotomic subextensions. In particular, both rank bounds are unconditional and exhibit a power saving relative to the degree of the cyclotomic extension.</p></details>

---

### \[<a href='https://arxiv.org/abs/2412.05417v2'>2412.05417</a>\]&nbsp; **Non-symmetric Jacobi polynomials of type $BC_1$ as vector-valued polynomials Part 2: Shift operators**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Max van Horssen, Maarten van Pruijssen &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CA &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 42 pages. v2: minor corrections

<details><summary>Abstract</summary><p>We study non-symmetric Jacobi polynomials of type $BC_1$ by means of vector-valued and matrix-valued orthogonal polynomials. The interpretation as matrix-valued orthogonal polynomials allows us to introduce shift operators for the non-symmetric Jacobi polynomials. The shift operators are differential-reflection operators and we present four of these operators that are fundamental in the sense that they generate all shift operators. Moreover, the symmetrizations of these fundamental shift operators are the fundamental shift operators for the symmetric Jacobi polynomials of type $BC_1$. For the realization of non-symmetric Jacobi polynomials of type $BC_1$ as invariant $\mathbb{C}^2$-valued Laurent polynomials, we introduce a homomorphism that is analogous to the Harish-Chandra homomorphism for the symmetric Jacobi polynomials of type $BC_1$. For geometric root multiplicities, the non-symmetric Jacobi polynomials of type $BC_1$ can be interpreted as spherical functions and we show that our Harish-Chandra homomorphism in this context is related to the Lepowsky homomorphism via the radial part map.</p></details>

---

### \[<a href='https://arxiv.org/abs/2606.30063v5'>2606.30063</a>\]&nbsp; **Harder's conjecture and Hermitian automorphic forms**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Hidenori Katsurada, Nobuki Takeda &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 50 pages

<details><summary>Abstract</summary><p>Let $k\ge3$ and $j\ge2$ be integers with $j$ even. Harder's conjecture predicts a congruence between a primitive elliptic cusp form of weight $2k+j-2$ and a degree-two vector-valued Siegel Hecke cusp eigenform of weight ${\det}^{k}\mathrm{Sym}^{j}$. We prove the corresponding Harder-type congruence under explicit arithmetic hypotheses on a congruence prime and an auxiliary imaginary quadratic field. Our approach uses Hermitian automorphic forms on the quasi-split unitary group $\mathrm{U}_{2,2}$. We construct the Hermitian spin lift of Siegel cusp forms and show that the Hermitian cusp form arising from a Klingen-Eisenstein congruence lies in the image of this lift. The key step is to establish the conjugate invariance of the associated Galois representation using Selmer-group vanishing results and then apply cyclic base change and the endoscopic classification. Our argument treats even and odd $k$ uniformly. We also give numerical examples of the resulting congruences.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16844v1'>2612.16844</a>\]&nbsp; **Extremal time-frequency representations for Lieb's uncertainty principle**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Karlheinz Gröchenig, Fabio Nicola, Irina Shafkulovska &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.FA &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 26 pages

<details><summary>Abstract</summary><p>We study Lieb's uncertainty principle for the class of metaplectic Wigner distributions and the extremizers of these inequalities. The best constants depend on a parametrizing symplectic matrix and lead to the question which is the best metaplectic Wigner distribution for Lieb's uncertainty principle. Its answer amounts to solving an optimization problem on the Stiefel manifold.</p></details>

---

### \[<a href='https://arxiv.org/abs/2602.20056v2'>2602.20056</a>\]&nbsp; **Quantitative results on the $k$-dimensional Duffin-Schaeffer conjecture**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Connor O'Reilly &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 13 pages, comments welcome. Fixed several typographical errors, and added a section discussing elementary methods obtaining somewhat weaker bilinear bounds

<details><summary>Abstract</summary><p>For all $k\geq 2$, we establish almost-sharp quantitative results for the $k$-dimensional Duffin-Schaeffer conjecture, extending the best-known result in 1-D of Koukoulopoulos-Maynard-Yang to higher dimensions. In particular, for a function $ψ:\mathbb{N}\to[0,1/2]$ such that the sum $\sum_{q\in \mathbb{N}}(ψ(q)\varphi(q)/q)^k$ diverges, $Q\in \mathbb{N}$ and $α\in\mathbb{R}^k$, we denote by $S_k(α, Q)$ the number of pairs $(a,q)\in\mathbb{Z}^k\times \mathbb{N}$ with $q\leq Q$ and $\gcd(a_i,q)=1$ for each $i\in\{1,\dots,k\}$ satisfying $\|qα-a\|_{\infty}<ψ(q)$. Defining $Ψ_k(Q)=\sum_{q\leq Q}(2ψ(q)\varphi(q)/q)^k$, we show that for all $\varepsilon>0$ and almost all $α\in \mathbb{R}^k$ one has $S_k(α,Q)=Ψ_k(Q)+O_{\varepsilon,k}(Ψ_k(Q)^{1/2+\varepsilon})$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2509.23696v2'>2509.23696</a>\]&nbsp; **On Computing the Copositive Minimum and its Representatives**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Alexander Oertel, Achill Schürmann &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 25 pages, 2 figures Added new algorithm, corrected small errors, improved presentation

<details><summary>Abstract</summary><p>Computing the copositive minimum of a strictly copositive quadratic form is a natural generalization of computing the arithmetical minimum of a positive definite one. In this paper we show that this generalized problem is NP-complete. Moreover, we describe a practical method to calculate all shortest vectors using the LDLT-decomposition. Our numerical tests show that our method performs significantly better than previous approaches.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16798v1'>2612.16798</a>\]&nbsp; **Hooley's hypothesis R* Beyond the Pólya-Vinogradov Barrier: uniform square-root cancellation via dipole energy, SL4-monodromy, and direct moment estimates**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Hamed Ebadi &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 110 pages. No figures

<details><summary>Abstract</summary><p>We introduce a unified analytic, spectral, and $\ell$-adic framework for incomplete linearly twisted reciprocal exponential sums $S_{a,b}(I;q)=\sum_{n\in I,\,\gcd(n,q)=1}e_q(an+b\bar n)$, establishing both unconditional barrier-breaking estimates across multiple regimes and a complete conditional resolution of the uniform Pólya--Vinogradov barrier and Hooley's hypothesis $R^*$. Unconditionally, we prove lossless frequency reductions (SC-RED and SC-RED-CHAR), exact self-duality and four-Kloosterman decompositions breaking the Weil barrier pointwise on long shells $|k|_p\ge p^{1/2+δ}$, full $\mathrm{SL}_4$ and $\prod\mathrm{SL}_4$ monodromy for midpoint dipole sheaves alongside rank-$6$ $S_4$-monodromy for four-pole correlations, Gabor Berezin--Toeplitz identities, cubic Schatten bounds for pairwise Gram matrices, and ray-Kloosterman decompositions via $\mathcal{W}_{2k}$ with exact cancellation of lower-weight ballot terms. Consequently, we obtain unconditional $b$-averaged barrier breaks ($p^{7/4}(\log 2p)^3$ for dipole correlations and $p^{7/8}$ log-free for Type II short shells), all-order $2r$-th joint moments $O_{r,\varepsilon}(q^\varepsilon H^r)$ up to $H=\lfloor q^{1/2}\rfloor$ for all $q\ge1$, weighted fourth- and sixth-order hyperbolic--linear large sieves, short-window and cube-free breaks, and $O_\varepsilon(q^{5/12+\varepsilon})$ for balanced composite moduli via CRT. Finally, we isolate three pointwise inputs---critical short-shift cancellation (H--1), fixed-pair higher moments (H--2), and critical prime-power and short-CRT bounds (H--3)---showing that (H--1)--(H--2) yield $|S_{a,b}(I;p)|\ll_\varepsilon p^\varepsilon|I|^{1/2}$, while adding (H--3) completes Hooley's hypothesis $R^*$ for all $q\ge1$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16791v1'>2612.16791</a>\]&nbsp; **Cocompact semi-arithmetic surfaces of arithmetic dimension two and exponential growth of mean multiplicities**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** A. Zuevsky &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>In \cite{BCDTP} it was proven that semi-arithmetic Fuchsian groups of arithmetic dimension two which admit a modular embedding have exponential growth of mean multiplicities (EGMM) in their length spectrum. The examples listed in their paper are triangle groups and McMullen Veech groups. The only cocompact ones are triangle groups. We consider, following Stover, two Fuchsian groups $Γ_8$, $Γ_{12}$ obtained from the Deraux-Parker-Paupert lattices $S(8,\barσ_4)$ and $S(12,\barσ_4)$. By a computation in exact arithmetic in a cyclotomic field, with all real signs certified by interval arithmetic and cross-checked by an independent implementation, we show that their invariant trace fields are $\Q(\sqrt2,\sqrt7)$ and $\Q(\sqrt3,\sqrt7)$ and that they have arithmetic dimension two. Under the assumption that these groups are cocompact lattices (a result of Stover), they are semi-arithmetic, commensurable neither with arithmetic, triangle or Veech groups nor with each other, and they admit modular embeddings by Stover theorem. Hence, based on the cited theorem of Belolipetsky et al., they have EGMM.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16767v1'>2612.16767</a>\]&nbsp; **Quantum and $\imath$quantum dualities for metaplectic Gelfand--Graev spaces**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Valentin Buciumas &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 46 pages. Comments welcome

<details><summary>Abstract</summary><p>We study the Iwahori and spherical components of the Gelfand-Graev space associated to Savin's metaplectic $n$-cover of $\mathrm{GL}_r$ and the metaplectic $n$ cover of $\mathrm{Sp}_{2r}$ over a local non-archimedean field. The structure of these spaces as modules over the corresponding Hecke algebras has been described by the work of Gao-Gurevich-Karasiewicz and the author and Patnaik. Using affine Schur-Weyl dualities, we endow these spaces with actions of quantum group $U_q(\widehat{\mathfrak{sl}}_{m})$ in the case of $\mathrm{GL}_r$ and of an affine $\imath$quantum group $U_q^{\mathfrak{c}}(\widehat{\mathfrak{sl}}_{m})$ of type AIII in the case of $\mathrm{Sp}_{2r}$; the actions commute with the action of the corresponding Hecke algebra. Under these identifications, $p$-adic intertwining operators can be connected to R-matrices and K-matrices. As applications, we identify the endomorphism algebras of the Iwahori Gelfand-Graev space over the Iwahori Hecke algebra in terms of quantum affine Schur algebras of type A or C, and we identify the spherical Gelfand-Graev module with the finite Fock space of Kashiwara-Miwa-Stern or with a new type C analogue. We show that dimensions of Whittaker models for Iwahori-spherical representations of the two metaplectic groups can be identified with dimensions of certain representations of affine ($\imath$)quantum groups. In type A, these dimensions are computable by the work of Frenkel-Mukhin and Nakajima. Some of the results in type A are proved by Gao-Gurevich-Karasiewicz, for which we give new proofs.</p></details>

---

### \[<a href='https://arxiv.org/abs/2605.23466v2'>2605.23466</a>\]&nbsp; **Definability via the tilting correspondence**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Gessica Alecci, Ihsane Hadeg, Franziska Jahnke, Margarete Ketelsen, Isabella Negrini &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.LO &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** This work presents the results of the project "Arithmetic Definability of Henselian Valuations", one of the projects of the event "Women in Numbers Europe 5" which took place in Split, Croatia, in summer 2025; minor fixes, improved some explanations in proof of 3.10, simplified some examples, new example 5.5

<details><summary>Abstract</summary><p>We show that arithmetic definability of henselian valuations is preserved by the tilting correspondence. Moreover, we show that if a perfectoid valuation is arithmetically definable, then no parameters are needed. We also investigate whether these definitions can be chosen uniformly, and discuss the required quantifier complexity.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.10471v2'>2612.10471</a>\]&nbsp; **The preprojective algebra of type $\mathsf{A}_3$ is silting-discrete**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Ryoichi Kase &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 51 pages

<details><summary>Abstract</summary><p>We prove that the preprojective algebra of type $\mathsf{A}_3$ is silting-discrete. Specifically, we completely determine the isomorphism classes of the endomorphism algebras of all basic silting objects and explicitly describe their Auslander--Reiten quivers. As a consequence, we show that the heart of every bounded $t$-structure on the bounded derived category contains only finitely many indecomposable objects. In the Appendix, we also observe that the preprojective algebras of the remaining non-weakly symmetric Dynkin types $\mathsf{A}_n$ ($n \ge 4$), $\mathsf{D}_{2m+1}$ ($m \ge 2$), and $\mathsf{E}_6$ are not silting-discrete.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16712v1'>2612.16712</a>\]&nbsp; **Multiplier lengths of rational maps and finitely generated fields**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Geng-Rui Zhang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 20 pages

<details><summary>Abstract</summary><p>Let $f\in\mathbb{C}(z)$ be a rational map of degree at least two, and let $ρ_f(x)$ denote the multiplier of $f$ at a periodic point $x$. We prove that $f$ is exceptional if and only if there exist a subfield $H\subseteq\mathbb{C}$ finitely generated over $\mathbb{Q}$ and an integer $D\geq 1$ such that for all but finitely many periodic points $x$ of $f$, some positive integer $m=m(x)$ satisfies $$ [H(\lvertρ_f(x)\rvert^m):H]\leq D. $$ This extends an earlier criterion for number fields $H$ and $D=1$. The proof combines Yuan--Zhang's relative equidistribution theorem with a plurisubharmonic submean inequality. As an application, we also obtain an analogous characterization of special regular polynomial skew products of $\mathbb{A}^2_{\mathbb{C}}$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16634v1'>2612.16634</a>\]&nbsp; **Rational torsion of modular Jacobians**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Filip Najman, Ping Nie, Jingjing Wei, Wenqi Zhu, Kai Zou &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 142 pages. Code, verification scripts and Lean 4 formalizations: https://github.com/erenup/ogg-ces-rational-torsion

<details><summary>Abstract</summary><p>For every positive integer $N$ and every subgroup $H$ of $(\mathbb{Z}/N\mathbb{Z})^\times$ containing $-1$, we determine the rational torsion subgroup of the Jacobian $J_H(N)$ of the modular curve $X_H(N)$ modulo the group of classes of Galois-stable cuspidal divisors of degree $0$. This quotient is a product of cyclic groups of orders $2$, $3$ and $4$, with at most one factor of order $3$ and at most one of order $4$, and it is given by an explicit rule in the residues of the elements of $H$. For $X_0(N)$ and $X_1(N)$ the quotient is trivial, which proves the generalized Ogg conjecture in its strong form and a conjecture of Derickx, Etropolski, van Hoeij, Morrow and Zureick-Brown, and at prime level gives the conjecture of Conrad, Edixhoven and Stein. The quotient is first nontrivial at level $80$, where some $J_H(80)$ has a rational torsion point that cannot be represented by a cuspidal divisor, even over $\overline{\mathbb{Q}}$. For $d\mid M\mid N$ and $K=\mathbb{Q}(ζ_M)$, every $K$-rational torsion point of $J_1(d,N)$ of order prime to $M\varphi(M)$ is represented by a $K$-rational cuspidal divisor of degree $0$. We give examples where this fails for points of order $2$. The main tools are the unbounded denominators theorem of Calegari, Dimitrov and Tang, the Eichler-Shimura relation, the injectivity of reduction modulo $2$ on $J_1(N)(\mathbb{Q})_{\mathrm{tors}}$ for odd $N$, and Streng's description of the rational modular units.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.01412v2'>2611.01412</a>\]&nbsp; **The Yangian associated with the binary tree**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Mamoru Ueda &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RA &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Reordered several paragraphs and corrected errors

<details><summary>Abstract</summary><p>In this article, we give three candidates for a definition of the Yangian associated with the binary tree $X^*$ and the group $\Aut(X^*)$ consisting of automorphisms of $X^*$ which preserve the tree structure. Two candidates have a homomorphism corresponding to the wreath recursion and one has the Schur-Weyl duality with an extension of the degenerate affine Hecke algebra of type $A_1$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.12300v2'>2612.12300</a>\]&nbsp; **Auxiliary vectors and determinant corrections in the Subspace Theorem**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Pei-Chu Hu, Yongzhi Luan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CV &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We give a counterexample to Hu--Yang's Hypothesis~7.31 and prove an auxiliary-vector theorem outside a fixed finite union of proper linear subspaces. We recover the determinant inequality of their Theorem~7.32. Over $\Q$ we compute the indices and least nonzero determinants for the congruence lattices used in truncation. We determine the infimum of the full determinant remainder over number fields. On the projective line with split targets we compute the least positive-part error up to a bounded term. For $0,1,\infty$ over $\mathbb{Q}$, a uniform sublinear bound is equivalent to $abc$. We prove a sharp bound for the third auxiliary minimum in a family of general-position arrangements. We also obtain simultaneous size and divisibility bounds when the excess orders outside a fixed set of primes are sublinear in the height, and compute the least error up to a bounded term for an explicit arrangement of four forms. On a rational normal curve, truncation below the projective dimension fails outside any finite union of proper linear subspaces.</p></details>

---

### \[<a href='https://arxiv.org/abs/2606.27516v4'>2606.27516</a>\]&nbsp; **Sharp Upper Bounds for Moments of Dedekind Zeta Functions**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Benjamin Durkan, Nilmoni Karak, Kamalakshya Mahatab &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 28 pages. Minor changes

<details><summary>Abstract</summary><p>Assuming the Generalised Riemann Hypothesis for the Dedekind zeta function of the common Galois closure, we prove conjecturally sharp upper bounds for shifted moments of products of Dedekind zeta functions over arbitrary number fields. Our bounds improve a result of Milinovich and Turnage-Butterbaugh and extend a result of Hagen. As applications, we also obtain upper bounds for large values and mean-square bounds for sums of the coefficients over short intervals.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.35364v2'>2611.35364</a>\]&nbsp; **Arithmetic of Jacobi polynomials**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Khai-Hoan Nguyen-Dang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 59 pages. Lean formalization and verification programs are available at \url{https://github.com/KhaiHoanMath/arithmetic-of-jacobi-polynomials}. Minor revision

<details><summary>Abstract</summary><p>We study the arithmetic of Jacobi polynomials and their Galois groups. Our irreducibility argument proves irreducibility for Legendre polynomials and for their first derivatives after removal of any zero forced by parity. For Legendre polynomials of degree $2m$ or $2m+1$ with $m\ge1$, we prove the Cullinan--Hajir conjecture that the group on the nonzero roots is $C_2\wr S_m$. Moreover, we prove that every degree-$n$ polynomial in the four Kaneko--Zagier families has Galois group $S_n$ over $\mathbb Q$, as conjectured by Mahlburg and Ono. Other applications concern common zeros of Legendre polynomials, spherical harmonics vanishing on a circular cone, and hyperelliptic Jacobians.</p></details>

---

### \[<a href='https://arxiv.org/abs/2604.02960v3'>2604.02960</a>\]&nbsp; **Large values of $L(σ,χ)$ over ratio sets of thin sets of characters**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Pranendu Darbar, Bryce Kerr, Marc Munsch, Igor Shparlinski &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Under the assumption of the Quasi-Generalised Riemann Hypothesis with an arbitrary parameter $σ_0 \in [1/2,1]$, we obtain a series of results on large values of $L$-functions $L(s,χ)$ in the critical strip $1/2 \leq \Re s \leq 1$ when the character $χ$ runs through the ratio set ${\mathcal A}/{\mathcal A}$ of a thin set ${\mathcal A}$ of characters modulo a prime $q$. This is based on the long resonance method applied to different approximations of $L$-functions depending on the position inside the critical strip. Moreover, under the same hypothesis, we show that our result on $L(1,χ)$ is tight in terms of the size of the set ${\mathcal A}$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16423v1'>2612.16423</a>\]&nbsp; **Rectangular sandpile rings and their $p$-primary structure**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Turgay Akyar, Konstantin Delchev, Ernesto Lupercio, Higinio Serrano, Mikhail Shkolnikov &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RA &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 45 pages, 2 figures

<details><summary>Abstract</summary><p>We give the sandpile group of a wired rectangle a commutative ring structure by choosing a corner. Each configuration is obtained from a grain at that corner by applying a polynomial in the two path matrices. Composing the corresponding operators multiplies configurations, and the toppling relations generate an ideal. We use the quotient ring to determine the $p$-primary part of the group for every odd prime $p$. Put $M=m+1$ and $N=n+1$ for an $m\times n$ rectangle. When $p\nmid MN$, a finite table for $p$ gives all cyclic factors of order at least $p^2$ by divisibility tests on $M$ and $N$. In general, the factors supported by the prime-to-$p$ parts of $M$ and $N$ reappear with their orders multiplied by $p^{v_p(MN)}$. We give the orders and multiplicities of the remaining factors as well.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.06376v2'>2612.06376</a>\]&nbsp; **Real Numbers Generated by Cellular Automata**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Niccolò Castronuovo, Alberto Dennunzio, Luciano Margara &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** cs.FL &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We study real numbers whose base-$b$ digits are produced by a cellular automaton (CA) started from a finite configuration and read at a fixed cell, by analogy with automatic real numbers, whose digits are produced by finite automata. We prove two main results. First, for every finite group $G$, every group cellular automaton (GCA) on $G$ and every finite initial configuration, the elementwise $\ell$-part of the space-time diagram is a two-dimensional $\ell$-automatic array for every prime $\ell$; hence every column is a finite coding of a tuple of $\ell$-automatic sequences, one for each prime $\ell$ dividing $|G|$. Second, every real algebraic number is generated in real time by a CA, in every base; hence the natural CA analogue of the Hartmanis--Stearns conjecture is false. For $\sqrt2$ we give a small explicit automaton of radius~$2$; The same method shows that $e$, the Champernowne and Copeland--Erdős numbers and all numbers with morphic digit sequences are generated in real time; in particular every morphic sequence is a column of a CA. From the first result and the work of Adamczewski--Bugeaud and Adamczewski--Faverjon we derive transcendence results for numbers generated by GCAs, including an explicit new transcendental number built from trinomial coefficients modulo~$6$. We also show that GCA numbers have polynomial factor complexity, and we discuss which real numbers can and cannot be generated by GCAs and by general CAs.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.40886v2'>2611.40886</a>\]&nbsp; **Groups of intermediate growth arising from irrational rotations**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Zheng Kuang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GR &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Added Corollary B, refining the almost-everywhere intermediate growth result in v1 by determining the exact Hausdorff dimension of the set of irrational angles not satisfying the sufficient condition in Theorem A. Corrected the discussion of linear repetitivity of the original dihedral group action. Minor revisions to the exposition

<details><summary>Abstract</summary><p>For each irrational angle $θ$, we fragment the associated minimal dihedral group action on the split circle to obtain a periodic group generated by five involutions. We give a sufficient condition for intermediate growth of the group that holds, in particular, when the denominators $q_n(θ)$ of the convergents of $θ$ satisfy $\log q_n(θ)=O(n^d)$ for some $d>0$. The set of irrational angles for which the group does not have intermediate growth has Hausdorff dimension less than $1/2$. If $\log q_n(θ)=O(n)$, then the growth function of the group is at most $\exp(CR^α)$ for some $α<1$. We bound the numbers of traverses and portraits by hitting estimates for intervals of length comparable to $1/q_n$. If the partial quotients are unbounded, then the orbital graphs of the group at points with trivial stabilizer in the dihedral group action are not linearly repetitive. For almost every angle, the group has intermediate growth with this bound and these graphs are not linearly repetitive. We realize the fragmented action by a tile inflation process over the Bratteli diagram described by the author and express the conditions using return times on the modular surface.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16339v1'>2612.16339</a>\]&nbsp; **On Character Sums of the Form $χ(ax+by+c)$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Andrey Illarionov, Narek Oganisyan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $p$ be an odd prime, $x_0,y_0,a,b,c\in {\Bbb Z}$, $A,B\in[2,p)\cap{\Bbb Z}$, and $a,b\not\equiv 0\pmod p$. Let $χ$ be a nonprincipal character modulo $p$. We obtain some nontrivial bounds for the sum $$ \sum_{x_0\le x<x_0+A}\;\sum_{y_0\le y<y_0+B} χ(ax+by+c). $$</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16317v1'>2612.16317</a>\]&nbsp; **The Northcott number of $\mathbb{Q}^{\mathrm{ab}}\setminusμ$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Masao Okazaki &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We prove that $\mathrm{Nor}_h(\mathbb{Q}^{\mathrm{ab}}\setminusμ)=\frac{\log 7}{12}$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16252v1'>2612.16252</a>\]&nbsp; **Higher Gessel--Lucas congruences and logarithmic columns for the fifteen sporadic Apéry-like sequences**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Santiago Pineda Montoya &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 140 pages, 1 figure. Verification program and computational record: https://doi.org/10.5281/zenodo.25034836

<details><summary>Abstract</summary><p>Let $A$ be one of the fifteen sporadic Apéry-like sequences and let $D$ be the coefficient sequence of the canonical logarithmic solution of its differential equation. For every prime $p\ge5$ and all integers $r,m\ge1$ we prove $v_p(p^rD(p^rm)-p^{r-1}D(p^{r-1}m))\geλr-\lfloor\log_p m\rfloor$, where $λ\in\{2,3\}$ is the exponent of the scalar supercongruence $A(p^rm)\equiv A(p^{r-1}m)\pmod{p^{λr}}$; explicit exponents are given at $p=2,3$, and the loss $\lfloor\log_p m\rfloor$ is shown to be attained. As a consequence the Gessel--Lucas congruence of Straub, valid modulo $p^2$, is extended to $A(p^rm+k)\equiv(A(k)+p^rmD(k))A(p^{r-1}m)\pmod{p^{2r}}$ for $0\le k<p$, together with its analogue for $D$, a quadratic refinement modulo $p^{3r}$, and a third column for the nine recurrences of order three. The arithmetic input is a family of descent theorems for all Taylor coefficients of deformed binomial sums, valid for infinitely many exponent patterns and at every prime. Further results are the leading term of the defect for the four rows with $λ=2$, with a quadratic character governing the dependence on $r$; an unconditional digit reduction for the second solution of every recurrence at every prime, with sharp denominators; a corrected formula for every offset below $p^r$; the exact minimal dimension of linear digit schemes modulo $p^2$ and $p^3$; and the scalar congruence modulo $2^{2r}$ with the sign normalization suggested by Straub.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16242v1'>2612.16242</a>\]&nbsp; **Generators and Freeness of the Supercenter of the Universal Enveloping Algebra of $\mathfrak{q}(n)$ in Odd Characteristic**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Zhiyang Tan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 30 pages

<details><summary>Abstract</summary><p>Let $\mathfrak{q}(n)$ be the queer Lie superalgebra over an algebraically closed field of characteristic $p>2$, let $Z_{\mathcal{P}}$ be the $p$-center of $U(\mathfrak{q}(n))$, and let $h_1,\ldots,h_n$ be the even diagonal standard basis elements. For each positive odd integer $j$, let $q_j\in\mathbb{Z}[h_1,\ldots,h_n]$ be the coefficient of $T^j$ in $\prod_{i=1}^n(1+h_iT)/(1-h_iT)$; we first construct an even central element in the enveloping algebra over $\mathbb{Z}_{(p)}$ whose unshifted Harish-Chandra image is $q_j$, and then reduce its coefficients modulo $p$ to obtain an even central element $\widehat{q}_j\in U(\mathfrak{q}(n))$. The elements $\widehat{q}_j$ with $1\leq j<np$ and $j$ odd generate the supercenter over $Z_{\mathcal{P}}$. The supercenter is a purely even domain and is free of rank $p^n$ over $Z_{\mathcal{P}}$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.12868v2'>2611.12868</a>\]&nbsp; **A complete classification of modular Nahm sums of rank two**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Cetin Hakimoglu-Brown &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 273 pages. v2: new title; the classification is unchanged. Shorter proofs in the degree reduction and in the exclusion of nonunit quartic points; elementary proof of the initial degree bound; the degree bounds are formalized in Lean 4

<details><summary>Abstract</summary><p>We classify modular Nahm sums with a rational symmetric positive-definite two-by-two matrix and rational shifts. Up to coordinate exchange, every modular datum belongs to three explicit rational-point families, is a product of two modular rank-one sums, or is one of thirty-four exceptional triples on twelve matrices. The list consists of Zagier's rank-two examples, the Vlasenko-Zwegers additions and split products; no further data occur. The proof first bounds the joint degree of the distinguished Nahm point by four, using an initial degree bound of twenty-four and exact local exclusions at the prime 7. Explicit height and exponent bounds then give exhaustive arithmetic classifications in degrees one through four. Exact polynomial elimination determines all rational shifts, and published identities of q-series establish modularity of the survivors. The degree bound is sharp, and its proof from the coefficient conditions implied by modularity has been formalized in Lean 4. The finite steps are accompanied by exact certificates, verification programs and independently implemented checks. An eighteen-page companion guide summarizes the results and the structure of the proof. Lean 4 companion: https://github.com/johnngy44/nahm-degree-reduction-lean</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16169v1'>2612.16169</a>\]&nbsp; **A positive proportion of primes are ordinary for Ramanujan's discriminant**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Haowu Wang, Shaoyun Yi, Bohan Zhang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 9 pages

<details><summary>Abstract</summary><p>Let \(τ\) be the Ramanujan tau function. We show that the primes \(p\) for which \(p\nmidτ(p)\), namely the ordinary primes for Ramanujan's discriminant \(Δ\), have lower relative natural density greater than \(1/500\). This settles the infinitude question for \(Δ\). To prove the result, we identify the powers of ordinary primes in the common denominators of \(τ(n)/n\) and prove the exponential growth of these denominators using a determinant of Fourier coefficients.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16111v1'>2612.16111</a>\]&nbsp; **Primitive-Product Circular Permutations over Finite Fields: The Shifts Minus One and Plus One in Sun's Conjecture**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Sai Smaran S B &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 16 pages, 2 tables. Lean 4 formalization available at https://github.com/saientropy/open-math-agents

<details><summary>Abstract</summary><p>In 2013, Zhi-Wei Sun conjectured that for every finite field F_q of order q > 7, there exist circular permutations (a_1,...,a_{q-1}) and (b_1,...,b_{q-1}) of F_q^* such that a_i a_{i+1} - 1 (respectively, b_i b_{i+1} + 1) is a primitive element of F_q for every 1 <= i <= q - 1 (indices modulo q - 1). Recently, Luo and She (arXiv:2610.06289, 2026) resolved the analogous problem with constant term a_0 = 0 for all q > 4, while for a_0 != 0 they established existence only for q > 18,888,871. We prove the two cases with shifts -1 and +1 for all finite fields F_q with q > 7. Our analytic advance combines the sharp vertex-cut formulation of the Chvatal-Erdos theorem, the exact minimum degree delta(G) >= phi(q-1)-1, a variance-sharpened Jacobi-sum Expander Mixing Lemma, Cohen-Huczynska-Trudgian lower sieves, and e-free upper sieves on both I x (F_q^* \ I) and A x (A U S) into a unified four-inequality double-squeeze criterion. This collapses the unconditional analytic threshold from q > 18,888,871 down to q >= 8,100, and a certified integer-arithmetic range check over 7 < q < 8,100 leaves only 44 exceptional prime powers (largest q = 4,621, a 4,087x reduction). Sign transport (b_k = sqrt(-1) a_k for q = 1 (mod 4), and characteristic 2 for q = 16), explicit algebraic constructions for F_16 and F_27, and explicit Hamiltonian cycles for the remaining 42 prime and quadratic-extension fields complete the proof. Every step of both proofs has been independently machine-checked in Lean 4.33.1 with zero sorry, zero native_decide, and only the standard axioms {propext, Classical.choice, Quot.sound}.</p></details>

---

### \[<a href='https://arxiv.org/abs/2310.20600v3'>2310.20600</a>\]&nbsp; **Finiteness properties for Shimura curves and modified diagonal cycles**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Congling Qiu &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Adds a supplementary article and three SageMath notebooks documenting the computations

<details><summary>Abstract</summary><p>We prove that only finitely many Shimura curves can have gonality bounded by a given number, and we study the computability of this finite set. Motivated by the relation between hyperellipticity (that is, gonality 2) and the vanishing of the modified diagonal cycle, we conjecture that such vanishing occurs for only finitely many Shimura curves. We establish several finiteness and classification results toward this conjecture and, as a by-product, obtain explicit examples of curves with vanishing modified diagonal cycles. Our computations are based on modular form data from the database \textsf{LMFDB}, and some of them are carried out using the computer algebra system \textsf{Sage}.</p></details>

---

### \[<a href='https://arxiv.org/abs/2609.15892v2'>2609.15892</a>\]&nbsp; **Geometric realizations of Brauer classes on K3 surfaces from hyperkähler contractions**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Sarah Frei, Jack Petok, Anthony Várilly-Alvarado &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 58 pages, 2 figures, 9 tables

<details><summary>Abstract</summary><p>Elements of the Brauer group $\mathrm{Br}(S)$ of a variety $S$ have geometric incarnations as étale-projective $S$-bundles, yet producing minimalist constructions of such bundles, which often power arithmetic applications, remains a difficult problem. When $S$ is a K3 surface with Picard rank $1$, we construct geometric realizations of all nontrivial elements in $\mathrm{Br}(S)$ as Severi--Brauer bundles, each contained in the exceptional locus of a birational contraction on a hyperkähler manifold of K3$^{[n]}$-type, specifically a moduli space of twisted sheaves on $S$. We recover many known geometric constructions of Brauer classes on K3 surfaces while providing a common moduli-theoretic framework for them.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.33780v2'>2611.33780</a>\]&nbsp; **Section Indices and Constant Fields in Iterated Monodromy**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Wayne Peng &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.DS &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Revised title and expanded theoretical treatment of constant fields, fixed-level stabilizer abelianizations, and bicritical maps. Computational material moved to a separate manuscript

<details><summary>Abstract</summary><p>We study the extension of constants in the tower of iterated splitting fields of a postcritically finite rational map over a number field. We show that the geometric iterated monodromy group is branch precisely when its finite-level section indices are bounded. Fariña-Asategui's branching theorem then gives finite constants. Using Katz--Lang finiteness, we prove that the constant extension is infinite if the orders of the abelianizations of pointwise stabilizers of a fixed level are unbounded. For bicritical maps of degree coprime to six, unbounded section indices force such growth. In this family, bounded section indices thus characterize finite constants. We obtain cyclotomic bounds from inertia on genus-zero intermediate curves. Signed Chebyshev maps give different first levels of stabilizer abelianization growth. A degree-five CM Lattès map has an infinite constant extension containing no cyclotomic $\mathbb{Z}_\ell$-extension for any prime $\ell$, even after finite base change.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16072v1'>2612.16072</a>\]&nbsp; **Local Fundamental Group Schemes Of Frobenius-Split Varieties**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Lingguang Li, Guangan Liu &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $X$ be a normal projective Frobenius-split variety over an algebraically closed field of characteristic \(p>0\). We prove that $π^{\mathrm{loc}}(X,x)\simeq D_k\bigl(\mathrm{Pic}(X)[p^\infty]\bigr)\simeq\left(\varprojlim_{e,[p]}μ_{p^e}\right)^{g_X} \times (\times_{j=1}^{r} μ_{p^{b_j}}),$ where $g_X = \mathrm{dim}\mathrm{Alb}(X)$ and $\mathrm{NS}(X)[p^\infty]\simeq\bigoplus_{j=1}^{r}\mathbb Z/p^{b_j}\mathbb Z$ with $b_j\ge 1$. We realize every group scheme in this classification on a smooth projective Frobenius-split variety with trivial canonical bundle. We also show that either a connected projective globally F-regular scheme, or a smooth projective Frobenius-split rationally chain connected variety has trivial étale fundamental group and trivial local, Nori, and \(S\)-fundamental group schemes. Finally, we prove that a normal projective $\mathbb{Q}$-Gorenstein splinter with semiample anticanonical divisor is globally $F$-regular and RCC.</p></details>

---

### \[<a href='https://arxiv.org/abs/2611.38310v5'>2611.38310</a>\]&nbsp; **Efficient differencing and linear bounds in the Waring-Siegel problem**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Morley Davidson, Trevor D. Wooley &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 313-page main paper, 79-page supplement, and 28-page ancillary local preprint. v5 lowers the uniform global coefficient to 6.199869424741 and the classical coefficient to 6.191777620102. New field bounds in small degrees, octic classification, and exact certificates

<details><summary>Abstract</summary><p>Let $G_{\mathbb K}(k)$ be the Waring number for totally positive summands over a number field $\mathbb K$. We prove that $\limsup_{k\to\infty}\sup_{\mathbb K} G_{\mathbb K}(k)/k\le6.1999$. Over $\mathbb Q$ the corresponding upper bound is $6.1918$. For all $k$ above an absolute cutoff, $\lfloor6.199870k-\sqrt{k}\rfloor$ powers suffice over every number field. We combine the first author's retained-shift conductor estimates with the second author's new two-modulus estimate for smooth Weyl sums, and extend the latter estimate to split principal prime ideals. The primitive local widths have sharp uniform limiting coefficient four. For each fixed $t>1$, the number of exponents $k\le X$ for which some field has primitive local width exceeding $tk$ is $O_t(\log X)$, and this order is attained for $1<t<4$. For $k=3,4,5,6,7$ the uniform upper bounds for $G_{\mathbb K}(k)$ are $7,16,17,22,28$, respectively. Thirty-three eighth powers suffice over $\mathbb Q$ and over every number field having no dyadic completion isomorphic to $\mathbb Q_2(\sqrt[3]{2})$. In fields with this completion we prove $G_{\mathbb K}(8)=35$. In degrees nine through thirteen the uniform bounds are $39,44,50,56,62$, and in degrees fourteen through twenty they are $68,74,85,86,92,98,104$. The degree-sixteen analytic bound gives $G(16)\le80$ over $\mathbb Q$. The sharp uniform primitive widths in degrees twelve and thirteen are eighteen and six. We also obtain effective large-degree estimates, bounds for almost all eligible targets, and a finite-place criterion for mixed exponents in arithmetic progression.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.16050v1'>2612.16050</a>\]&nbsp; **Algebraic and combinatorial proofs of Berkovich and Uncu's conjecture on Capparelli partition inequalities**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Ernest X. W. Xia &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Capparelli's partition identities arose from the study of level three standard modules for the affine Lie algebra $A_2^{(2)}$. The first identity was proved by Andrews, and both identities were subsequently proved by Capparelli and independently by Tamba and Xie, with refinements due to Alladi, Andrews and Gordon. Berkovich and Uncu established companion identities involving position-dependent congruence conditions. They further conjectured coefficientwise inequalities between the bounded companion generating functions and the corresponding Capparelli generating functions, and raised the problem of finding an injective proof. In this paper, we prove their conjecture in full by two independent methods, one algebraic and the other combinatorial. The algebraic proof uses finite $q$-series identities and coefficientwise comparisons. The combinatorial proof constructs explicit injections preserving the size and the numbers of parts in each of the two nonzero residue classes modulo three, while respecting the prescribed largest-part bounds. These injections answer Berkovich and Uncu's question concerning an injective proof of the finite inequalities.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15975v1'>2612.15975</a>\]&nbsp; **Character degrees, generators, and exponents of finite p-groups**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Qian Yang, Yong Yang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GR &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We extend Moretó and Navarro's defect-group exponent bound to all odd primes: if $B$ is a $p$-block of a finite $p$-solvable group $G$ with defect group $D$, then the exponent of $D$ is at most the $p$-part of $|G|/χ(1)$ for every irreducible complex character $χ$ belonging to $B$. For $p=2$ and $G$ solvable, the optimal bound has an additional factor $2$. The proof uses a sharp linear bound for the minimum number of generators of a $p$-group in terms of its order, exponent, and largest irreducible character degree.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15957v1'>2612.15957</a>\]&nbsp; **Twisted adjoint $p$-adic $L$-function for ordinary families on unitary groups**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Zheng Wang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 64 pages

<details><summary>Abstract</summary><p>Let $F$ be an imaginary quadratic field, let $α$ be the associated quadratic character, let $p$ be an odd prime split in $F$, and let $G$ be a definite unitary group of odd rank $n$. We construct a twisted adjoint $p$-adic $L$-function for ordinary families on $G$ in the weight direction, interpolating the non-critical values $L^{\mathrm{imp}}(Π_P,\mathrm{Ad}\otimes α,1)$ at the arithmetic specializations $P$. We realize the twisted adjoint $L$-value as the residue of the Asai $L$-function of the stable base change of $Π_P$ to $\mathrm{GL}_n(\mathbb A_F)$ via the Flicker--Rallis period, and then interpolate the modified Flicker--Rallis periods by a big linear form on ordinary completed cohomology. Our $p$-adic $L$-function is a canonical ideal whose specializations differ from the expected values by a congruence number and by a control defect which vanishes under a Calegari--Geraghty hypothesis. The interpolation formula includes the modified Euler factor at $p$ and the $p$-adic Gamma factor consistent respectively with the Coates--Perrin-Riou conjecture and the Perrin-Riou conjecture.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15951v1'>2612.15951</a>\]&nbsp; **Multidirectional Middle Convolution and Gauss--Manin Connections via Lie Algebra Cohomology**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Kazuki Hiroe &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AG &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 46 pages

<details><summary>Abstract</summary><p>We construct a middle convolution for logarithmic Pfaffian systems on the complement of a braid arrangement. It acts in several coordinates simultaneously and recovers Haraoka's middle convolution in a single coordinate. Our motivation comes from extending Haraoka's Euler integral to several variables. With one integration variable per chosen coordinate, the transform takes the form of a vector-valued analogue of a Selberg-type integral. We use the equivalence between logarithmic Pfaffian systems with constant residues and finite-dimensional modules of the Drinfeld--Kohno Lie algebra. Forgetting the integration variables induces a Lie algebra surjection. The base Lie algebra acts on the kernel's cohomology with coefficients in a module over the source. Under fibrewise nonresonance, this action realizes the Gauss--Manin connection. We construct an equivariant comparison map from top homology to top cohomology of the kernel. With coefficients determined by the input module and one weight per chosen coordinate, its image defines multidirectional middle convolution. Under an explicit spectral condition on the weights and residue sums, it is naturally isomorphic to the composition of Haraoka's convolutions in any order. We establish multidirectional analogues of Katz's composition and inversion laws. Under explicit cohomological conditions, composing convolutions adds their weight vectors, and opposite weights give inverse equivalences. For irreducible inputs and nonzero weights, a nonzero simultaneous convolution is irreducible and isomorphic to each iterated convolution. For suitable highest weights, we realize the reduced dual Knizhnik--Zamolodchikov connection on the dual of a tensor product multiplicity space by convolving a one-dimensional module and twisting the result by a character.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15926v1'>2612.15926</a>\]&nbsp; **On some new cases of the Breuil--Mézard conjecture for $\check{G}$-crystalline representations**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-10 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Dat Pham, Shun Yin &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 49 pages

<details><summary>Abstract</summary><p>Let $K/\mathbf{Q}_p$ be a finite extension of ramification degree $e$, and let $G$ be a split connected reductive group over $\mathcal{O}_K$. We establish a local model diagram relating (the special fiber of) spaces of $\check{G}$-valued crystalline representations of weight (roughly) $\leq (p+e-1)/e$ to certain degenerations of products of flag varieties inside an affine Grassmannian. By combining with equivariant localization, we then prove new cases of the Breuil--Mézard conjecture. This improves a recent work of Bartlett, where the author proved one direction of the conjecture under the bound $\leq p/e$. Along the way, we prove results in $p$-adic Hodge theory, including a new linear-algebraic classification of lattices in $\check{G}$-crystalline Galois representations of weight $\leq p$ (without any restriction on the ramification degree $e$), which may be of independent interest.</p></details>

---

### \[<a href='https://arxiv.org/abs/2512.02570v2'>2512.02570</a>\]&nbsp; **On Galois representations associated to mod $p$ Hilbert modular forms**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Fred Diamond, Shu Sasaki &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 82 pages, modified statement of conjecture in v1 and made minor corrections

<details><summary>Abstract</summary><p>We consider mod $p$ Hilbert modular forms for a totally real field $F$, viewed as sections of automorphic line bundles on Hilbert modular varieties in prime characteristic $p$. For a Hecke eigenform of arbitrary weight, we prove the existence of an associated two-dimensional representation of the absolute Galois group of $F$. Furthermore, for any such irreducible Galois representation, we formulate a conjecture predicting the set of weights of eigenforms from which it arises. This generalizes Edixhoven's variant of the weight part of Serre's Conjecture (in the case $F = \mathbb{Q}$), and removes the restriction that $p$ be unramified in $F$ from prior work in this direction. We also establish one direction of a conjectural relation with the algebraic analogue of the weight part of Serre's Conjecture in this context. Finally, we prove results towards our conjecture in the case of partial weight one for real quadratic fields $F$ in which $p$ is ramified.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15853v1'>2612.15853</a>\]&nbsp; **The \(abc\) conjecture over $\mathbb{Q}$ and orders in $\mathbb{Q}(\sqrt[3]{2})$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Xavier Roulleau &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 14 pages

<details><summary>Abstract</summary><p>Motivated by Sheng-Li Tan's correspondence between triple cover data on varieties and coprime triples of line bundle sections satisfying \(a+b=c\), we show that the \(abc\) conjecture over $\mathbb{Q}$ is equivalent to its restriction to triples \((x^3,y^2,z^2)\) arising from primitive positive solutions of \(x^3+y^2=z^2\) with \(x\) even. An explicit substitution takes a primitive triple \(a+b=c\) to one in this family with \(z^2\asymp c^{18}\) and $\mathrm{rad}(xyz) \ll c^{17}\mathrm{rad}(abc)$. The exponents 17 and 18 reflect, respectively, the ramification structure and the degree of a Belyi map. For every triple in the restricted family, the real root of \(W^3+3xW+2y\) generates the same field $K=\mathbb{Q}(\sqrt[3]{2})$ and gives an order of index \(z\) in $\mathcal{O}_K$. Thus the height of the associated triple is the square of the index of the corresponding order. The discriminant--index formula separates the fixed contribution of the field discriminant from the variable contribution of the index. In particular, away from \(2\) and \(3\), the prime divisors of the discriminant of the order are exactly those dividing its index. As a consequence, the \(abc\) conjecture over $\mathbb{Q}$ is equivalent to its restriction to primitive triples \(a+b=c\) for which the rational cubic algebra $\mathbb{Q}[W]/(W^3+3abW+2ab^2)$ is isomorphic to \(K\). We also show that known unconditional lower bounds for the height-to-radical ratio of general \(abc\) triples yield analogous bounds within the restricted family.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15829v1'>2612.15829</a>\]&nbsp; **Disproof of the inhomogeneous version of Littlewood conjecture**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Nikolay Moshchevitin &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 6 pages

<details><summary>Abstract</summary><p>We construct explicit real numbers $α_1,α_2$, with $1,α_1,α_2$ linearly independent over $\mathbb{Q}$, and $η_1,η_2$ such that $\inf_{q\in\mathbb{Z}\setminus\{0\}} |q|\cdot\|α_1q-η_1\|\cdot\|α_2q-η_2\|>0$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2609.10902v2'>2609.10902</a>\]&nbsp; **Sums of distinct divisors of factorials**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Scott D. Hughes &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 6 pages. Published version

<details><summary>Abstract</summary><p>An integer $N\ge1$ is practical if every integer $1\le m\le N$ is a sum of distinct divisors of $N$. For practical $N$, let $h(N)$ be the least $k$ such that every integer $1\le m\le N$ is a sum of at most $k$ distinct divisors of $N$. We prove that $h(n!)\le(2\log2+o(1))\,n/\log n$. This improves the bounds of order $n/(\log n)^{1/2-\varepsilon}$ established by Tenenbaum and Yokota. We combine their decreasing greedy construction with the sharper factorial divisor-gap estimate of Berend and Harmse. Counting the steps separately below and above $\sqrt{n!}$, with the upper range handled through reciprocal divisors, retains the leading coefficient in the gap exponent and yields the explicit constant $2\log2$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2605.05201v3'>2605.05201</a>\]&nbsp; **Local Langlands Correspondence for Tame Supercuspidal Representations**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Manish Mishra &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 104 pages. Major revision with a new title. The paper extends the local Langlands correspondence from depth zero to tame supercuspidal representations of arbitrary depth in the framework of rigid inner forms. The use of ChatGPT is acknowledged in the paper

<details><summary>Abstract</summary><p>We construct a local Langlands correspondence for tame supercuspidal representations in Kaletha's framework of rigid inner forms. Yu constructs a tame supercuspidal representation from one of depth zero by adjoining characters of positive depth. The author's earlier work on Galois-side Yu data gives a parallel construction of enhanced parameters. This reduces the problem to matching the two starting objects. At depth zero we obtain a bijection between supercuspidal representations and relevant cuspidal enhanced parameters. Its construction uses the unipotent correspondence and Lusztig's Jordan decomposition of characters. We build on joint work with Arote for connected finite reductive groups and on the author's extension to Bruhat--Tits quotients. We explain how the choices in these constructions affect the labelling of individual packet members. We work with tamely split connected reductive groups over $p$-adic fields of sufficiently large residue characteristic.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15815v1'>2612.15815</a>\]&nbsp; **Two-point Chowla and multiplicative functions at shifted primes**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Scott D. Hughes &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 45 pages

<details><summary>Abstract</summary><p>Let $L=\log x$, and let $a_1n+b_1$ and $a_2n+b_2$ be fixed integer affine forms with positive leading coefficients and $a_1b_2\ne a_2b_1$. For every fixed $0<η<1/2$, we prove that $\sum_{n\le x}μ(a_1n+b_1)f(a_2n+b_2)=O(xL^{-1/2+η})$ uniformly over multiplicative functions $f$ with $|f|\le1$. When both factors are the Möbius function, or both are the Liouville function, the bound improves to $O(xL^{-1+η})$. For every fixed nonzero integer $ν$, we compare the log-weighted prime sum $\sum_{p\le x}(\log p)f(p+ν)$ with $\sum_{n\le x}Λ_w(n)f(n+ν)$, where $Λ_w$ is the Cramér model sifted to $w=L^{B_0}$ for an absolute $B_0$. The error is $O(xL^{-1/2+η})$ uniformly in $f$, and its supremum over $f$ is at least of order $x(\log L)/L$. For multiplicative $f$ bounded by the divisor function $d_C$, the comparison gives an error of $O(xL^{C/2-1+η})$ with the sifting exponent chosen in terms of the fixed positive integer $C$. In particular, for each fixed integer $k\ge1$ and fixed nonzero integer $h$, we obtain $\sum_{p\le x}(\log p)d_k(p+h)=xQ_{k,h}(L)+O(xL^{k/2-1+η})$, determining the top $\lceil k/2\rceil$ coefficients of the polynomial $Q_{k,h}$ of degree $k-1$. The proof adapts the determinant method of Lü, Wang and Wu. An amplifier reduces the shifted sum to bilinear forms, and a tensor product argument bounds their moments. The main statements have Lean proofs under explicitly stated hypotheses from the literature.</p></details>

---

### \[<a href='https://arxiv.org/abs/2505.06463v2'>2505.06463</a>\]&nbsp; **Representation Theory of the Twisted Yangians in Complex Rank**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Arun S. Kannan, Shihan Kanungo &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Yangians and their twisted analogues play a central role in the representation theory of infinite-dimensional quantum groups and have deep connections to integrable systems, category theory, and Lie theory. In 2016, Etingof introduced the concept of Yangians within symmetric tensor categories and posed the problem of extending their study to Deligne categories. While Kalinov (2020) addressed the untwisted case by classifying simple finite-length modules over $Y(\mathfrak{gl}_t)$, $t\not\in \mathbb Z$, via ultraproduct techniques, the twisted setting remained unexplored. In this work, we define and develop the theory of twisted Yangians $Y(\mathfrak{o}_t)$ and $Y(\mathfrak{sp}_t)$ in complex, non-integer rank and classify simple modules of finite underlying length whose restriction to $U(\mathfrak g)$ agrees with the canonical Lie algebra action on the underlying object. In particular, such a module is uniquely determined by the following data: a sequence of Drinfeld polynomials that eventually stabilize to $1$ and a choice of formal series $g(u) \in 1 + u^{-2}\mathbb{C}[[u^{-2}]]$. Our results lay the foundation for the study of twisted quantum symmetric pairs in symmetric tensor categories and open pathways toward a deeper understanding of quantum symmetries in complex rank.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.13015v2'>2612.13015</a>\]&nbsp; **On Serre's uniformity question and the Bombieri-Lang conjecture**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** George C. Ţurcaş &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** changes to the exposition

<details><summary>Abstract</summary><p>Assuming the weak Bombieri-Lang conjecture, we show that for every $d\geq 1$ there is a constant $P(d)$ with the following property. If $K$ is a number field of degree at most $d$ and $E$ is an elliptic curve over $K$ without complex multiplication, then for every prime $p>P(d)$ the image of the mod $p$ Galois representation of $E$ contains $\mathrm{SL}_2(\mathbb{F}_p)$. In particular, under this conjecture, Serre's uniformity question has a positive answer over every number field, and the index of the image of the adelic Galois representation of $E$ is bounded in terms of $d$ alone. The proof is geometric. An elliptic curve whose mod $p$ image is small gives rise to many principally polarised abelian surfaces isogenous to $E\times E$, and all of them yield points on a fixed Siegel modular threefold which are defined over one and the same number field of bounded degree. For large $p$ this contradicts a uniform bound for the number of such points, which follows from the conjecture by results of Brunebarbe and of Abramovich and Voloch.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15792v1'>2612.15792</a>\]&nbsp; **Minimum distance of weighted Reed-Muller codes on grids and codes on degenerate tori**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Nisa Sarıgöllü, Mesut Şahin, Oğuz Yayla &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $A_1, A_2 \subseteq \mathbb{F}_q$ be nonempty sets of sizes $d_1$ and $d_2$, and let $w_1 \le w_2$ be positive integers. We study the weighted Reed--Muller codes obtained by evaluating the polynomials of weighted degree at most $α$ on the grid $A_1 \times A_2$. They include the affine cartesian codes and, when $A_1$ and $A_2$ are subgroups of $\mathbb{F}_q^*$, the codes on degenerate tori in the weighted projective plane $\mathbb{P}(1,w_1,w_2)$ studied by Şahin and Yayla. By a result of Geil and Thomsen, the minimum distance of these codes is the minimum of $(d_1-a_1)(d_2-a_2)$ over the lattice points of a reduced polygon $\mathrm{Red}(α)$. This minimum is known for large degrees, for degenerate tori with $w_1 = 1$, and under integrality conditions; in general it may be attained at an interior point of the boundary of $\mathrm{Red}(α)$. We describe it for all parameters. First, we obtain closed formulas in several explicit ranges of the parameters. In general, we introduce jumping points, the rows at which the boundary of $\mathrm{Red}(α)$ makes a step of length $\lfloor w_2/w_1 \rfloor + 1$, characterize them by congruences, and show that the minimum distance is attained among at most $2\min\{k_2, w_1 - k_2\} + 2$ explicit candidates, where $k_2$ is the remainder of $w_2$ modulo $w_1$; this number does not depend on the degree $α$. A reduction to coprime weights then gives, for all weights and degrees, a closed formula or an explicit set of candidates of bounded size. The formula is closed whenever $k_2 \in \{g, w_1 - g\}$, where $g = \gcd(w_1, w_2)$, in particular whenever $w_1/g \le 3$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2605.31128v2'>2605.31128</a>\]&nbsp; **The classification of integral endotrivial complexes**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Juan Omar Gómez, Sam K. Miller &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** v2: Added a condition on cyclic 2-subgroups for the group of glued Borel-Smith tuples necessary for Theorems A and H, and accordingly adjusted some proofs. Other minor edits. 52 pages, comments welcome

<details><summary>Abstract</summary><p>We describe the group of endotrivial complexes, i.e., the Picard group, of the derived category of permutation modules for a finite group over a commutative Noetherian ring. As a result, we deduce that not every endotrivial with integer coefficients arises from a homotopy representation, i.e., an invertible genuine equivariant spectrum. Along the way, we establish a descent result with respect to subgroups of prime-power order, show that oriented endotrivial complexes are line bundles, that is, locally trivial with respect to an open cover of the Balmer spectrum, and provide a topological construction of forerunner homomorphisms, answering a question of the second-named author.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15733v1'>2612.15733</a>\]&nbsp; **Cohen-Lenstra heuristics and class number zeta function**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Igor V. Nikolaev &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 10 pages

<details><summary>Abstract</summary><p>We study distribution of the class numbers using ideas of the $K$-theory of operator algebras. Namely, it is proved that the real quadratic number fields satisfy the Cohen-Lenstra heuristics. In particular, the share of such fields of the class number $1$ is equal to $3/4$. Our proof is based on computation of the local factor at infinity of the class number zeta function.</p></details>

---

### \[<a href='https://arxiv.org/abs/1703.06089v4'>1703.06089</a>\]&nbsp; **Hasse-Minkowski theorem for quadratic forms on groups**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Stefan Barańczuk &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We investigate quadratic forms with coefficients in groups equipped with suitable systems of reduction maps. For diagonal binary and ternary forms with coefficients of infinite order, and for nondiagonal binary forms with all three coefficients of infinite order, we generalize the Hasse-Minkowski theorem. We also show, by providing counterexamples, that the principle fails in general for forms in four or more variables.</p></details>

---

### \[<a href='https://arxiv.org/abs/2608.18818v3'>2608.18818</a>\]&nbsp; **An Arithmetic-Geometric Dichotomy for Lonely runners in function fields**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Xiyu Hu &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 30 pages, 2 figures. The main results have been substantially strengthened. The paper has been extensively rewritten

<details><summary>Abstract</summary><p>Let $C_k(q)$ denote the least number of nonzero polynomials in $\mathbb{F}_q[T]$ whose level-$k$ Bohr sets cover the function-field torus $\mathbb{T}_q=\mathbb{F}_q((T^{-1}))/\mathbb{F}_q[T]$. Chow and Rimanić introduced this function-field analogue of the Lonely Runner Conjecture and conjectured that $C_k(q)=Q_k(q):=1+q+\cdots+q^k$. We establish a second-order asymptotic formula and a quantitative lower bound for the covering excess $C_k(q)-q^k$ in both natural limiting regimes. First, for every fixed integer $k\geq 2$, $C_k(q)=q^k+q^{k-1}+O_k(q^{k-7/6})$ as $q\to\infty$ through prime powers, recovering the second term of $Q_k(q)$ with its exact leading coefficient and a power-saving relative error. Second, for every fixed prime power $q\geq 2$, there exist constants $C_q,k_q>0$ such that $C_k(q)\geq q^k+q^{k-C_q\sqrt{k\log\log k/\log k}}$ for all $k\geq k_q$, which in particular determines the exact exponential growth rate $\lim_{k\to\infty}k^{-1}\log_q(C_k(q)-q^k)=1$. Both theorems follow from an arithmetic-geometric dichotomy.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15718v1'>2612.15718</a>\]&nbsp; **Functional equations for local density polynomials, intertwining operators and local gamma factors**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, Baiqing Zhu &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 76 pages

<details><summary>Abstract</summary><p>We extend the classical functional equation for local density polynomialsfrom self-dual lattices to vertex lattices in both the orthogonal and unitary cases. Along the way, we establish explicit formulas for the intertwining operator acting on the corresponding Siegel--Weil sections (including the non-spherical ones), the local $γ$-factors in the functional equations of Whittaker functions and obtain an explicit functional equation for the associated Eisenstein series. In contrast with the previous methods, all the computation uses only the theory of local quadratic/Hermitian forms, hence answering a question of Kitaoka. In particular, we totally avoid the Gindikin--Karpelevich method and the functional equation of zeta integrals attached to prehomogeneous spaces.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15698v1'>2612.15698</a>\]&nbsp; **A $\mathrm{GL}_2$-characterization of the birational section conjecture over $\mathbb{Q}$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Benjamin Steklov &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 21 pages, comments welcome

<details><summary>Abstract</summary><p>For every prime $\ell\geq 5$ and every smooth curve over $\mathbb{Q}$, we construct a $\mathrm{GL}_2(\mathbb{Q}_\ell)$-valued representation of the absolute Galois group of its function field such that a birational section $s$ is geometric if and only if the pullback along $s$ is either residually reducible or irreducible with finite conductor. This is deduced from an analogous characterization of the geometric sections among the birationally liftable sections of $\mathbb{P}^1\setminus\{0,1,\infty\}$ over $\mathbb{Q}$ in terms of the $\ell$-adic representations arising from the Legendre family of elliptic curves.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15676v1'>2612.15676</a>\]&nbsp; **Groups with a Fixed Character Degree Equaling the Order of an Extraspecial Sylow Subgroup**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Mark L. Lewis, Brandon Martin &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GR &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Previously, we considered a finite solvable group having an abelian Hall $π$-subgroup whose order is an irreducible character degree, and obtained a sequence of congruences whose moduli multiply to that degree. In this paper, we investigate the case when the Hall $π$-subgroup is nonabelian, with particular emphasis on extraspecial Sylow subgroups. We show that the desired sequence of congruences can still be obtained to a class of nonabelian Hall subgroups.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15655v1'>2612.15655</a>\]&nbsp; **The Cost of Small Numbers: Naturalness, Arithmetic, and Tame Geometry**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Thomas W. Grimm &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** hep-th &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 62 pages, 2 figures

<details><summary>Abstract</summary><p>Naturalness is usually formulated by continuously varying microscopic parameters. In many effective theories, however, microscopic data are quantized, and low-energy couplings are values of structured, often transcendental, functions. We propose the notion of arithmetic naturalness, which relates the smallness of a coupling to the arithmetic size, or height, of the discrete data needed to produce it. Tame geometry, particularly sharp o-minimality, controls the complexity of the coupling functions. We identify special loci where the couplings and their scalar derivatives obey additional algebraic relations. For inputs of height at most $Q$, we obtain a sparsity bound of $C(\log Q)^A$ on the number of distinct background field values where a coupling vanishes away from special loci. In effective theories arising in quantum gravity, a coupling can become very small near an infinite-distance boundary at the cost of a lower cutoff. We conjecture that at each fixed minimum cutoff the same sparsity persists for ultra-small nonzero couplings outside shrinking neighborhoods of special loci. We illustrate these ideas in string compactifications by varying both the quantized fluxes and the discrete data that define the compactification geometry. Finally, we comment on the possible implications of combining the sparsity conjecture with the observed smallness of the cosmological constant.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15399v1'>2612.15399</a>\]&nbsp; **Distinguished self-dual representations of metaplectic $\rm{GL}(2)$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Ila Ahmad, Kumar Balasubramanian, Sanjeev Kumar Pandey, Varsha Vasudevan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $F$ be a non-Archimedean local field of characteristic zero and suppose that $-1\in (F^{\times})^{2}$. Let $G=\rm{GL}(2,F)$ and $\widetilde{G}=\widetilde{\rm{GL}}(2,F)$ be the metaplectic double cover of $G$. Let $ρ$ be an irreducible smooth admissible genuine self-dual and distinguished representation of $\widetilde{G}$. In this paper, we prove that $ρ$ is orthogonal.</p></details>

---

### \[<a href='https://arxiv.org/abs/1908.05233v5'>1908.05233</a>\]&nbsp; **The finiteness conjecture for skein modules**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Sam Gunningham, David Jordan, Pavel Safronov &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.QA &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 41 pages. This version of the paper corrects an erroneous version of the main result claimed in the published paper

<details><summary>Abstract</summary><p>We give a new, algebraically computable formula for skein modules of closed 3-manifolds via Heegaard splittings. As an application, we prove that the completed skein modules of closed 3-manifolds are finite-dimensional. This version of the paper corrects an erroneous version of the main result claimed in the published paper.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15346v1'>2612.15346</a>\]&nbsp; **Self-dual representations of $\widetilde{\rm{SL}}(2)$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Ila Ahmad, Kumar Balasubramanian, Sanjeev Kumar Pandey, Varsha Vasudevan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $F$ be a non-Archimedean local field of characteristic zero and $G=\rm{SL}(2,F)$. Let $\widetilde{G}=\widetilde{\rm{SL}}(2,F)$ be the metaplectic double cover of $G$. Let $π$ be an irreducible smooth genuine self-dual generic representation of $\widetilde{G}$. In this paper, we adapt the compact approximation technique of Rodier and use it to prove an analogue of a result of Prasad for the sign of $π$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15321v1'>2612.15321</a>\]&nbsp; **Computing Homology Presentations from 3-parameter Filtrations Efficiently**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Tamal K. Dey, Shubhankar Varshney &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.AT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>A free presentation of a persistence module ${\sf M}$ is a morphism (matrix) from a free module representing relations to another free module representing a set of generators for ${\sf M}$. Computing presentation of a homology module induced by an input filtration or a chain complex is an essential step in multiparameter persistence for further postprocessing in topological data analysis (TDA). Considerable progress has been made in this respect for $2$-parameter persistence modules. The scenario for $3$-parameter is not settled as much. We propose and implement an algorithm for computing this presentation efficiently. This efficiency is derived from (i) a non-trivial adaptation of an algorithm by Lesnick and Wright~\cite{lensickwright} for $2$-parameter that reduces matrices with a traversal order in tandem with its storage order, and (ii) a strategy akin to Kerber and Rolle~\cite{Kerber2020FastMP} for identifying and skipping unnecessary reductions at certain grades. We present experimental results that significantly outperform {\sc Macaulay2} and {\sc Singular} for computing homology presentation in $3$-parameter.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.02126v2'>2612.02126</a>\]&nbsp; **Navarro's Problem 2.5, the Héthelyi-Külshammer conjecture, and Brauer's Problem 21**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Xiang Fan &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GR &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 40 pages. This revision adds a solution to Navarro's Problem 2.5, proves the Héthelyi-Külshammer conjecture for all primes, and improves the explicit defect-group bound in Brauer's Problem 21. It incorporates the results of our Zenodo preprint at https://doi.org/10.5281/zenodo.24939229

<details><summary>Abstract</summary><p>This paper solves Navarro's Problem 2.5, the Héthelyi-Külshammer conjecture, and Brauer's Problem 21. A reduction to primitive coprime linear actions gives at least $2\sqrt{p-1}$ ordinary irreducible characters over each prescribed central character in Navarro's problem. We prove the same lower bound for the number of ordinary irreducible characters in every $p$-block of positive defect. Combined with a fixed-prime estimate, this bounds the order of a defect group explicitly in terms of that number alone.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15288v1'>2612.15288</a>\]&nbsp; **On the Number of Integer Points near Curves**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Mingfeng Chen, Rajula Srivastava, Niclas Technau &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 23 pages

<details><summary>Abstract</summary><p>Let $q\geq 1$ be a large integer, $δ\in (0,1)$ be small, and let $\mathcal{M}$ be a sufficiently smooth, nondegenerate curve in $\mathbb{R}^n$. In this paper, we establish upper bounds for the number of integer points $\mathbf{a}\in\mathbb{Z}^n$ within a distance of $δ$ near a \emph{fixed} $q$-dilate of $\mathcal{M}$. The result is sharp up to endpoints in dimensions $n\geq 6$ and improves the previous estimate of Hickman and the second author in dimensions $n\geq 4$. Our proof builds on the Fourier analytic approach of that work. The new ingredient is an estimate for rational points near a nested family of surfaces of intermediate dimensions, which replaces the volume-based counting estimates in the previous argument. As a corollary, by summing over denominators $q\in [1, Q]$, we obtain a substantially simpler proof of sharp upper bounds for the number of rational points near curves in $\mathbb{R}^n$ for $n\geq 6$, recently obtained in \cite{gan2026sharp} using wave packet methods in dimensions $n\geq 4$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2511.18372v2'>2511.18372</a>\]&nbsp; **The Superization of Hochschild's Lemma and Restricted Lie-Rinehart Superalgebras**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Sofiane Bouarroudj, Quentin Ehret, Abdenacer Makhlouf, Nurtas Shyntas &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** V2 with a new proof of Prop. 3.3.1, some unnecessary assumptions in Defs. 4.2 and 4.3 and Thm. 4.3.6 removed, and a new section on p|2p-curvature (Section 6). To appear in Journal of Algebra

<details><summary>Abstract</summary><p>The main goal of this paper is to introduce the notion of restricted Lie-Rinehart superalgebra over a field of characteristic $p>2$, motivated by a generalization of Hochschild's lemma to the super setting. We extend Schauenburg's proof of Hochschild's lemma to Lie-Rinehart superalgebras and we prove a superized version that serves as a foundation for our construction. Building upon this, we define restricted Lie-Rinehart superalgebras, investigate their representations, construct the semi-direct product with a restricted module, and provide several examples. Finally, we construct the corresponding universal enveloping algebra and show that this algebra satisfies the expected universal property.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15262v1'>2612.15262</a>\]&nbsp; **Coupling nearby heights in the sixth moment of the Riemann zeta function**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Qihang Wang &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 14 pages. Ancillary files include rational certificates, verification scripts, and code for the numerical search

<details><summary>Abstract</summary><p>Conrey and Ghosh conjectured that the sixth moment of the Riemann zeta function on the critical line, divided by $a_3T(\log T)^9/9!$, tends to $42$, where $a_3$ is the arithmetic factor. We prove unconditionally that the lower limit exceeds $41.7623$, improving the previous bound of $41.6609$. We couple the values of Hardy's function at ten heights separated by multiples of $1/\log T$. On fixed dyadic scales below a sequence of heights realizing the lower limit, these shifts change the normalized, smoothly weighted sixth moments by $o(1)$. A polynomial identity expresses the sum of the ten sixth powers as a sum of squares of mixed cubics. Projecting these cubics onto a common space of Dirichlet polynomials recovers nearly $30\%$ of the gap between the one-height bound on the same test region and the conjectured constant $42$. For this region we also prove an upper bound of $41.9342$ for the projection obtained from any finite set of heights.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15256v1'>2612.15256</a>\]&nbsp; **Gaussian evaluations, Newton polygons and arithmetic**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Abhipsa Bhattacharjee &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>If $f=gh$ in $\mathbb{Z}[x]$, then $g(i)h(i)=f(i)$ in $\mathbb{Z}[i]$, so the factors of $f$ are constrained by the divisors of $f(i)$. We turn this observation into three kinds of results: exact finite factor tests in low degree; norm criteria, including a refinement that uses the derivative $f'(i)$; and a bound for the number of irreducible factors coming from a residual polynomial at a Gaussian prime. We then treat polynomials $F=AΦ^m+p^k$ with $A,Φ$ monic, $Φ$ irreducible modulo $p$, $\overline A$ coprime to $\overlineΦ$, and $\gcd(m,k)=1$. If such an $F$ is reducible, it has a monic factor $C$ with $1\le°C\le°A$ and $|\mathrm{Res}(C,Φ)|=1$. For $Φ=x^2+1$ this gives a finite test, and a complete classification when $A$ is quadratic. For the family $x(x^2+1)^m+p^k$ we prove irreducibility criteria, compute the index $[\mathcal{O}_K:\mathbb{Z}[α]]$ exactly when $p\equiv3\pmod 4$ and $\gcd(m,k)=1$, and describe the ideal classes of the primes above $p$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2503.14510v2'>2503.14510</a>\]&nbsp; **Inter-universal Teichmüller theory and explicit Diophantine results over the rational numbers. I**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Zhong-Peng Zhou &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>We refine the log-volume estimates of Mochizuki, Fesenko, Hoshi, Minamide, and Porowski in their $μ_6$-version of inter-universal Teichmüller theory. Let $a,b,c$ be nonzero coprime integers with $a+b=c$ and $|abc|>2$. Applying these estimates to the associated Frey--Hellegouarch curve over $\mathbb{Q}$ and averaging over auxiliary primes, we obtain $\log|abc| \le 3\log\mathrm{rad}(abc) + 7.5\sqrt{\log|abc| \log\log|abc|}$, where $\mathrm{rad}(abc)$ is the product of the distinct primes dividing $abc$. For the generalized Fermat equation $x^r+y^s=z^t$ with $r,s,t\ge3$, we prove that every non-trivial primitive integer solution satisfies $\log|x^r y^s z^t| < 8360$. The bound improves to $364$ when $r,s,t\ge9$. We rule out such solutions if all three exponents are at least $9$ or if at least two of them are equal to $3$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15215v1'>2612.15215</a>\]&nbsp; **Bernhard Riemann, the Imprecise Probabilist**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Michele Caprio &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.PR &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>In the spirit of Broughan's work, we establish a new equivalent formulation of the Riemann Hypothesis within the theory of imprecise probabilities. We construct a statistical experiment in which the aim is to estimate the probability of success under a different input distribution from the one used to collect the observations, given a convex set of plausible population distributions, called a credal set. We know neither which of these distributions describes the population, nor the response function governing the probability of success; nevertheless, a single procedure can estimate this probability with arbitrarily small expected absolute error, for each distribution in the credal set. For any prescribed accuracy, a common sample size suffices for all admissible response functions, although it may vary across the credal set. This guarantee can be extended uniformly across the entire credal set if and only if the Riemann Hypothesis holds. For more general families of population distributions, we characterise when such uniform guarantees are possible and determine exactly how much estimation error, if any, remains unavoidable even with arbitrarily many observations. The equivalence and its principal supporting results are formally verified in Lean, without additional mathematical axioms.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15212v1'>2612.15212</a>\]&nbsp; **A quadratic lower bound for lattice sets not determined by their X-rays**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Andreas Alpers &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 9 pages

<details><summary>Abstract</summary><p>Let $ψ_{\Z^d}(m)$, for $m\ge d\ge2$, denote the least number $n$ for which there exist two distinct $n$-point sets in $\Z^d$ with the same X-rays in $m$ distinct directions spanning $\R^d$. We show that $ψ_{\Z^d}(m)\ge m^2/9-O(m\log m)$, with an absolute implied constant. As a corollary, we establish the first sublinear bound in the lattice setting on the number of directions sufficient for uniqueness, improving the classical theorem of Rényi (1952), extended to higher dimensions by Heppes (1956): for every $\varepsilon>0$ and all sufficiently large~$n$, any $n$-point set in $\Z^d$ is uniquely determined among finite lattice sets by its X-rays in any $\lceil(3+\varepsilon)\sqrt n\rceil$ distinct directions. The proof relies on a $2$-adic estimate for the ranks of catalecticant matrices. The quadratic lower bound also extends to the support sizes of nonzero finitely supported complex-valued functions with vanishing line sums.</p></details>

---

### \[<a href='https://arxiv.org/abs/2607.09110v2'>2607.09110</a>\]&nbsp; **Averages in the Elliott--Halberstam problem twisted by the Möbius function with Sobolev and Hölder--Zygmund weights**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Marco Cantarini &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Huang and Li connected the binary Goldbach problem with an Elliott--Halberstam conjecture twisted by the Möbius function. We study signed weighted averages of the nonprincipal character components of their discrepancy, taken over the additive parameter at the endpoint of summation. Assuming GRH, simple nontrivial zeros of the Riemann zeta function and a weak form of the Gonek--Hejhal conjecture, we obtain explicit formulae for these averages and their logarithmically weighted variants. For a fixed Sobolev weight $f$ and a primitive nonprincipal character of conductor $q$, the remainder is $O_{f,\varepsilon}(N^{1/2+\varepsilon}\log^2(2q))$. The same almost periodic function of $\log N$ occurs at scale $N$ in the Möbius average and at scale $N\log N$ in its logarithmic variant. The two-dimensional Abel summation formula leads to an integral involving the second derivative of a Sobolev weight. Its discrete counterpart gives a formula in second differences for Hölder--Zygmund weights. We apply the formulae to Cesàro--Riesz means and an oscillating Lipschitz weight.</p></details>

---

### \[<a href='https://arxiv.org/abs/2512.14469v3'>2512.14469</a>\]&nbsp; **Distribution questions for isogeny graphs over finite fields**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Anwesh Ray &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** Version 3: 23 pages, accepted in Finite fields and their Applications

<details><summary>Abstract</summary><p>We fix a non-CM elliptic curve $E/\mathbb{Q}$ and a prime $\ell$ and investigate the distribution of invariants associated to the $\ell$-isogeny volcano containing the reduction $E_p$, as $p$ ranges over primes of good ordinary reduction. Let $H(p)$ be the height of the volcano and $d'(p)$ denote the relative position of $j(E_p)$ above the floor and let $r\geq 0$ be an integer. Assuming that the $\ell$-adic Galois representation attached to $E$ is surjective, we derive an explicit formula for the natural density of primes $p$ for which $H(p)=r$ (resp. $d'(p)=r$). In the non-surjective case, we show that all sufficiently large heights occur with positive density.</p></details>

---

### \[<a href='https://arxiv.org/abs/2608.27525v3'>2608.27525</a>\]&nbsp; **Orbits of submaximal dimension for Sylow $p$-subgroups of finite classical orthogonal groups**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Mikhail Ignatev, Mikhail Venchakov &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 

<details><summary>Abstract</summary><p>Let $U$ be a Sylow $p$-subgroup in a classical orthogonal group over a finite field with $q$ elements of characteristic $p$ large enough. The coadjoint orbits of the group $U$ play the key role in the description of irreducible complex characters of $U$. In the paper, we provide a classification of such orbits of submaximal dimension. As a corollary, we compute the number of all orbits mentioned above. It turned out that each of these numbers is a polynomial in $q - 1$ with integer non-negative coefficients, which agrees with the Isaacs' conjecture.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15091v1'>2612.15091</a>\]&nbsp; **On the completed group algebra and formality for pro-$p$ groups**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Ambrus Pál, Gereon Quick &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.GR &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 58 pages, comments very welcome

<details><summary>Abstract</summary><p>We study finite-order formality of continuous mod-$p$ cochains via filtered reconstructions of completed group algebras. For arbitrary pro-$p$ groups with quadratic cohomology, we prove that $A_n$-formality yields a cup-comparison through degree $n$, using closed augmentation filtrations. We show that under Koszulity the converse holds. We then determine the exact $A_n$-formality range for every Demushkin group and give recursive formulas for all elementary type pro-$p$ groups, including the exceptional cases at $p=2$. For pro-$p$ completions of closed orientable surface groups of genus at least two, the first obstruction occurs in degree $2p$ and is detected by integral torsion in zeroth Hochschild homology. Combined with a local-global principle, the classification determines weak $A_n$-formality for number fields not containing $μ_p$, for odd $p$. We also study compatibility with coproducts. The augmented $E_2$-structure on continuous cochains determines the pro-$p$ group, but, for a nontrivial group, these cochains are not augmented $E_2$-equivalent to their cohomology equipped with the structure induced by graded commutativity. We therefore study the obstruction for compatibility with coproducts at a finite level. We show that no nontrivial pro-$p$ group admits a coproduct-comparison through degree $p$. We show that, for every nontrivial elementary type pro-$p$ group, such comparisons exist precisely through degrees $1\le n < p$.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15064v1'>2612.15064</a>\]&nbsp; **Pink and mixed Hybrid Conjecture for $\mathcal{A}_g$**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Rodolphe Richard &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** This research and article were not generated

<details><summary>Abstract</summary><p>We prove the \emph{Pink Conjecture} on mixed Hecke orbits, and the more general \emph{Mixed Hybrid Conjecture}, for universal abelian varieties, the most important mixed Shimura varieties, over~$\overline{\mathbb{Q}}$. This implies the André-Oort Conjecture, the generalised André-Pink-Zannier Conjecture and the Hybrid Conjecture for Shimura varieties of abelian type. This also implies the Mordell-Lang conjecture for abelian varieties, and in particular the Manin-Mumford Conjecture and the Mordell Conjecture. This also implies the mixed André-Oort Conjecture, and the Pink Conjecture on generalised Hecke orbits in mixed Shimura varieties, for universal abelian varieties. The extent of our results cover as well mixed Shimura varieties of Kuga type over a pure Shimura variety of abelian type. The mixed hybrid conjecture is an important case of the Zilber-Pink conjectures.</p></details>

---

### \[<a href='https://arxiv.org/abs/2606.21751v3'>2606.21751</a>\]&nbsp; **Representation theory of projective Clifford groups via isocategoricality**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** César Galindo &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.RT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 31 pages. Revised version: refined exposition, notation, and proofs

<details><summary>Abstract</summary><p>We prove that the projective Clifford group $C(A)$ associated with a finite abelian group $A$ is isocategorical to the affine symplectic group $\mathrm{ASp}(A)=\mathrm{Sp}(V_A)\ltimes\widehat{V_A}$, where $V_A=A\oplus\widehat{A}$. This explicit isomorphism of tensor categories gives common parametrizations of their irreducible characters and conjugacy classes under which their character tables agree entry by entry, and implies that every kernel character extends to its inertia subgroup, resolving the Basheer-Moori conjecture for $2^{2m}\cdot\mathrm{Sp}(2m,2)$ ($m\ge 2$). It also gives an explicit orthogonal basis for every tensor-power commutant of the projective Weil representation, indexed by symplectic orbits of tuples in $V_A$ whose entries sum to zero. For cyclic $A$, we classify these orbits by oriented two-generated submodules and obtain exact commutant dimensions in every tensor power.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15022v1'>2612.15022</a>\]&nbsp; **Modular symbols in arithmetic progressions and the squarefree case**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Svenja zur Verth &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.NT &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 45 pages

<details><summary>Abstract</summary><p>Motivated by conjectures of Mazur, Rubin and Stein, the distribution of modular symbols has received considerable attention in recent years. Notably Petridis and Risager established their normal distribution on average over all denominators. In this work we restrict this average to squarefree denominators and prove that the modular symbols remain normally distributed. To this end, we compute the moments in arithmetic progressions with explicit dependency on the modulus. We furthermore compute the first two coefficients for all even moments and the full main term of the fourth moment explicitly.</p></details>

---

### \[<a href='https://arxiv.org/abs/2612.15621v1'>2612.15621</a>\]&nbsp; **A proof of Wilf's conjecture and its equality case for (almost) every numerical semigroup**


 &nbsp;&nbsp;|&nbsp;&nbsp;**Date:** 2026-12-09 &nbsp;&nbsp;|&nbsp;&nbsp; **Authors:** Yotam Svoray &nbsp;&nbsp;|&nbsp;&nbsp; **Category:** math.CO &nbsp;&nbsp;|&nbsp;&nbsp; 


> **Comment:** 71 pages, comments are welcome

<details><summary>Abstract</summary><p>Given a numerical semigroup \(S\) of multiplicity \(m\), embedding dimension \(e\) and conductor \(c\), denote by \(L\) the number of elements of \(S\) smaller than \(c\). In this work we show that there exist only finitely many numerical semigroups for which \(4\le e<m\) and \(eL\le c\), and give explicit bounds on their conductors and on the number of such semigroups. In particular, we reduce both Wilf's conjecture and the question of Moscariello and Sammartano regarding equality in this conjecture to a finite computation. We also prove Wilf's conjecture for \(e=4\), and more generally whenever at most four of the minimal generators of \(S\) are smaller than \(c\). In addition, we study a question of Zhai concerning the asymptotic behavior of \(L/c\) for a fixed embedding dimension, and show that for every \(e\ge3\) the lower limit of \(L/c\) as \(m\) tends to infinity is strictly larger than \(1/e\). In the case \(e=3\) we determine all the possible limits of \(L/c\) and show that they form the interval \([\sqrt2-1,1/2]\).</p></details>

