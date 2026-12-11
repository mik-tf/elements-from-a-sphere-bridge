---
title: "The Elements Read from a Sphere"
description: "An ontological bridge essay on the four-sphere reading of the Madelung rule, its tie-break and its first break"
author: "Michaël Perreault"
date: "2026-12-11"
format: "article"
mainfont: "Latin Modern Roman"
mainfontoptions: "SmallCapsFont=Latin Modern Roman Caps"
sansfont: "Latin Modern Sans"
monofont: "Latin Modern Mono"
greekfont: "cmunrm.otf"
greekfontoptions: "BoldFont=cmunbx.otf,ItalicFont=cmunti.otf,BoldItalicFont=cmunbi.otf"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "The Elements Read from a Sphere"
---

**Abstract.** This Ontological Bridge Essay reads three papers on the $n+l$ (Madelung) filling rule as one picture: the order in which atomic subshells fill, read from harmonic modes on a round four-sphere. Part A is the mathematical floor, and states only what those papers prove: that the Demkov-Ostrovsky model is exactly the circle-invariant conformal Laplacian of the round $S^4$, with the nucleus and infinity as its two poles and Kelvin inversion as the reflection that swaps them; that inside each $n+l$ group a first-order perturbation orders the levels lower $n$ first; and that in the Thomas-Fermi atom the Madelung order is exact through $n+l=10$ and first breaks by a single transposition near $Z\approx 310$. It also states plainly what is not claimed, beginning with real atoms. Part B is an interpretation in the frame of ontological mathematics as set out in *The God Series*; it is argued, not proved, and none of it follows from the theorems.

**Keywords.** Madelung rule, periodic table, four-sphere, Demkov-Ostrovsky model, conformal Laplacian, ontological mathematics.

*Version 1.0.2, 2026-12-11. This text is licensed under CC BY 4.0.*

# Introduction {#sec.intro .unnumbered}

This essay rests on three mathematical papers whose results are strictly proved:

- **[S4C]** *The Demkov-Ostrovsky Madelung model as the circle-invariant conformal Laplacian of the round 4-sphere*,
- **[MTB]** *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field*, and
- **[TFM]** *Where the n + l rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through n + l = 10, and the first overlap at n + l = 11*.

The periodic table is usually taught with a mnemonic: subshells fill in order of increasing $n+l$, and, for equal $n+l$, in order of increasing $n$. The rule works remarkably well for neutral atoms and has no derivation from first principles. In 1971 and 1972 Demkov and Ostrovsky [DO71, DO72] found a potential for which the rule is exact at zero energy, and showed that its hidden symmetry is the conformal group of a four-dimensional problem. The three papers take that model apart and put it back together on a single object: the round four-sphere, with the nucleus at one pole and infinity at the other.

Part A states only what is proved, with the limits of each result. Part B is interpretation, in the frame of ontological mathematics as set out in *The God Series* [GS]. It is a reading, and no sentence in it should be read as a theorem.

# Part A: What Is Strictly Proved (The Round Four-Sphere and Madelung Order) {#sec.partA .unnumbered}

## A.1 The model is a sphere {#sec.A1 .unnumbered}

The Demkov-Ostrovsky (DO) problem asks for the zero-energy states of an electron in the Tietz field $V_T=-(Z/r)(1+r/R)^{-2}$ [Tie55], with $R>0$ a fixed length. At zero energy the coupling is the eigenvalue: one asks for which values $Z$ of the charge there is a bound state. The Kustaanheimo-Stiefel (KS) map [KS65] lifts three-dimensional space to four, with a circle $T$ acting on the fibres; the conformal map of $\mathbb{R}^4$ to the round sphere $S^4_a$ then carries the problem onto the sphere.

**Theorem A of [S4C]** says that this composite lift $V$ is unitary onto the $T$-invariant functions in $L^2(S^4_a)$, and turns the DO problem into the eigenvalue problem $L\varphi=\lambda\varphi$ for the conformal Laplacian $L$ of the sphere, with $\lambda=2Z$. The eigenvalues are exactly
$$Z_N=\frac{N(N+1)}{2R},\qquad N=1,2,3,\dots,$$
with no other spectrum. The eigenspace $E_N$ is spanned by the states $(n,l,m)$ with $n+l=N$, $n\ge l+1$ and $|m|\le l$, so its dimension is $\lfloor (N+1)/2\rfloor^2$, giving $1,1,4,4,9,9,\dots$ The integer $N$ is the Madelung number $n+l$: one eigenvalue per $n+l$ group. Finally, the Kelvin transform $\psi\mapsto (R/r)\,\psi(R^2x/r^2)$ is, under the lift, the reflection of $S^4_a$ that swaps its two poles, the nucleus $r=0$ and the point at infinity, and it acts on $E_N$ as the scalar $(-1)^{N-1}$.

[S4C] is careful about credit. The spectrum and the group structure are in Demkov and Ostrovsky; the step from $\mathbb{R}^4$ to $S^4$ is a standard linearisation, and the step from $\mathbb{R}^3$ to $\mathbb{R}^4$ is the KS map. What [S4C] adds is the composition as one unitary map, the count of the circle-invariant harmonics, and the reading of Kelvin inversion as the pole swap.

\begin{figure}[H]
\centering
\includegraphics[width=0.80\linewidth]{figures/fig1_sphere.pdf}
\caption{A meridian of the round four-sphere, modulo the KS circle. The nucleus $r=0$ is the bottom pole and infinity the top pole; the polar angle satisfies $\cos\theta=(R-r)/(R+r)$. The equator is the Kelvin sphere $r=R$, and Kelvin inversion is the reflection that swaps the two poles.}
\end{figure}

Figure 1 is the whole geometry in one picture. Radial distance from the nucleus becomes an angle; the fixed length $R$ of the potential becomes the equator; and the inversion $r\mapsto R^2/r$, which looks like a strange trick in flat space, is the most ordinary symmetry of a sphere.

**Theorem B of [S4C]** asks why the sphere should be round. It considers a family of spindle metrics $g=R\,(d\theta^2+(2\mu)^2\sin^2\theta\,g_{S^3})$, with the same angle as above. The metric is smooth across both poles if and only if $\mu=1/2$, where it is the round $S^4$; the potential then has a bare Coulomb core exactly when $\mu=1/2$; and the problem has a unique self-adjoint realisation if and only if $\mu\le 1/2$. So $\mu=1/2$, the round sphere, is the largest value with unique dynamics. The round case is the Tietz field of the DO problem; the other spindles give the other members of the Demkov-Ostrovsky family of Lenz potentials.

**Theorem C of [S4C]** finds the point symmetries: for $\mu\ne 1$ they form $O(3)\times\mathbb{Z}_2$, rotations and reflections together with Kelvin inversion. The hidden $O(4)$ that Demkov and Ostrovsky found is not realised by point maps. As they wrote, "the finite transformations of the group are unknown" [DO71, p. 1086], and [S4C] does not supply them either.

**Proposition $\Gamma_N$ of [S4C]** describes the groups concretely. Each element of $E_N$ is a harmonic polynomial of degree $N-1$ on $\mathbb{R}^5$, invariant under $T$, and is fixed by its Cauchy data on the equator $t=0$, the Kelvin sphere $r=R$: by its value there when $N$ is odd, and by its radial derivative when $N$ is even. As a representation, $E_N$ is the hydrogen shell number $\lfloor (N+1)/2\rfloor$. So each hydrogen shell appears twice, once with each Kelvin parity. This doubling was described earlier by Kitagawara and Barut and by Ostrovsky [KB83, Ost81]; [S4C] recovers it from the sphere.

The first eight groups already show the pattern. Their sizes rise in equal pairs, and the two members of a pair have opposite Kelvin parity.

\begin{figure}[H]
\centering
\includegraphics[width=0.86\linewidth]{figures/fig2_groups.pdf}
\caption{The first eight eigenspaces $E_N$. Bar length is the dimension $\lfloor (N+1)/2\rfloor^2$; colour is the Kelvin parity $(-1)^{N-1}$. Each pair of neighbouring groups carries the same hydrogen shell, once even and once odd.}
\end{figure}

Figure 2 shows the shape that a chemist recognises: the period lengths of the table, $2,8,8,18,18,32,32$ once the spin factor 2 is put in by hand, come out as pairs of equal groups. The pairing is the Kelvin parity. The spin factor is assumed, not derived.

## A.2 Order inside and between groups {#sec.A2 .unnumbered}

In the DO model all levels with the same $n+l$ have the same threshold. The Madelung rule says more: inside a group, lower $n$ fills first. That needs a perturbation, and [MTB] asks which perturbations do it.

**Theorems 1 and 2 of [MTB]** are about the shape of the states on the sphere. Inside every group $E_N$, the laws of $|\cos\theta|$ for consecutive values of $l$ are in strict increasing convex order. The proof uses Gegenbauer polynomials and a Laguerre inequality. The order is convex, not first-order: the distribution functions cross, so no simple "closer to a pole" statement holds, but every increasing convex test function sees the larger $l$ as smaller.

**Theorem 3 of [MTB]** turns this into a tie-break. Take a perturbation that depends on $r$ only, whose weakening of the field is even under Kelvin inversion and, read on the sphere, increasing and convex in $|\cos\theta|$. Then, at first order and near the Tietz field, it splits every group lower $n$ first. This is the Madelung tie-break, as a first-order theorem.

The physical field is not in this class. For the Thomas-Fermi (TF) atom the weakening is not convex at the poles, so [MTB] does not apply Theorem 3 to it. Instead, an interval computation certifies the lower-$n$-first splitting for every group with $N\le 17$ (Corollary 4), and a shooting check finds no crossing inside a group for $N\le 12$ (Proposition 5). [MTB] does not derive real atoms, the spin factor, or the order between groups.

[TFM] takes up the order between groups, in the TF field with zero chemical potential. There, a level reaching zero energy means that its subshell starts to fill, so the thresholds $Z_{\rm first}$ at which levels become bound give a filling order. **Theorem A of [TFM]**: the thresholds of all 30 levels with $N\le 10$ are in exactly the Madelung order, $N$ first and lower $n$ first within $N$. In particular $Z_{\rm first}(10s)\in[236.65,\,236.73]$.

**Theorem B of [TFM]**: the first break is a single transposition. The level $7h$, with $N=12$, becomes bound before $11s$, with $N=11$: $Z_{\rm first}(7h)\in[309.01,\,309.11]$ against $Z_{\rm first}(11s)\in[312.76,\,312.86]$. It is the only inversion below the threshold of $8g$. The proof uses interval arithmetic at 640 bits, validated Taylor integration, Sturm comparison, and a tail lemma for the $144/s^3$ asymptote of the TF field.

Plotted against the charge, the two thresholds lie less than four units apart, after a long run in which nothing is out of place.

\begin{figure}[H]
\centering
\includegraphics[width=0.86\linewidth]{figures/fig3_break.pdf}
\caption{Certified zero-energy thresholds in the Thomas-Fermi atom. Through $n+l=10$ every level enters in Madelung order. The first break is a single transposition: $7h$ ($n+l=12$) is bound near $Z\approx 309$, before $11s$ ($n+l=11$) near $Z\approx 313$.}
\end{figure}

Figure 3 shows the shape of the result: a long stretch of exact order, then one clean exchange at an atomic number far beyond any element that exists.

## A.3 What is not claimed {#sec.A3 .unnumbered}

The limits matter as much as the results.

- **Real atoms are not derived.** The DO and Tietz fields are models; the TF field is the leading-order large-$Z$ mean field [BFHS25], not the field of a real atom. Fields with a $-1/r$ tail reorder levels at $N=3$ to 7, so nothing here explains the known exceptions of the real table, nor its agreement with the rule.
- **The capacities are an input.** The spin factor 2, and hence the subshell capacities $2(2l+1)$, are assumed. The self-dual field used in [S4C] is assumed, not derived.
- **The hidden symmetry is not made explicit.** The finite transformations of the hidden $O(4)$ remain unknown; [S4C] finds only the point group $O(3)\times\mathbb{Z}_2$.
- **The break is not physical chemistry.** $Z\approx 310$ is far outside the table, and the Fermi-Amaldi rescaling keeps the orderings in a numerical test but does not make the TF atom real.
- **Not all of it is new.** The spectrum and the groups are due to Demkov and Ostrovsky; the doubling of the hydrogen shells is due to [KB83, Ost81]. What is new is stated in each paper.

# Part B: Ontological and Physical Interpretation {#sec.partB .unnumbered}

*Everything below is synthesis. It is argued, not proved.*

## B.1 Physics: modes on a sphere {#sec.B1 .unnumbered}

What do the three papers show, read together? A model of the filling rule is, exactly, a problem of harmonic modes on a round sphere. The Madelung number is not a counting trick; it is the degree of a harmonic polynomial. The pairs of equal periods are not a coincidence; they are the two Kelvin parities. The fixed length $R$ is the equator, and the inversion through it is the swap of the poles. The order inside a group comes from the shape of the modes on the sphere, through a convex order on $|\cos\theta|$. In this model, the arithmetic of the table is the arithmetic of a sphere.

This is the oldest kind of explanation in physics. Fock showed in 1935 that the bound states of hydrogen are the harmonics of a three-sphere, which is why the hydrogen levels depend on $n$ alone [Fock35]. The DO model moves the same idea up one dimension and from energy to charge: it is the zero-energy states, labelled by $n+l$, that become the harmonics of a four-sphere.

*The God Series* frames this kind of result in terms of frequency. It distinguishes what is discrete in such problems from what is not: "Energy is actually continuous. What *is* quantised is the Fourier relationship between energy and space and time (thanks to the Fourier constant of uncertainty)." [GS, Book 6]. The papers are consistent with that distinction. In the DO problem the energy is held fixed at zero; it is the coupling $Z$ that takes the discrete values $Z_N$, and it takes them because only certain modes close up on a compact sphere. The discreteness is a property of the modes, not of the energy.

The same series holds that "The frequency domain is the more fundamental." [GS, Book 10]. In the three papers the frequency side is literally the easier one. The flat-space problem is a singular potential with a free parameter; its sphere image is the Laplacian of the most symmetric four-dimensional space, whose modes are known in closed form. Everything that [S4C] proves about $E_N$ is proved on the sphere and only then carried back. This does not show that the frequency domain is more fundamental in nature; it shows that, for this model, the mode picture is where the structure is visible.

## B.2 Metaphysics: the table as sphere harmonics {#sec.B2 .unnumbered}

The reading is in six steps. Steps 2, 3 and 4 restate claims of *The God Series*; Steps 1, 5 and 6 are this essay's reading.

**Step 1: The two poles.** *The God Series* uses the Riemann sphere as an image of the monad: "The brilliant mathematician Bernhard Riemann was able to show that a sphere full of numbers sitting on the complex plane (comprising one real axis and one imaginary axis) had a south pole of zero and a north pole of infinity." It continues: "In many ways, we can conceive of a monad as a Riemann Sphere." and "If the sphere is flipped over, zero and the infinity point swap positions." [GS, Book 6].

The four-sphere of [S4C] is not the Riemann sphere. It is a real four-dimensional sphere, not the complex projective line, and its poles are a point of space and a point at infinity, not the numbers zero and infinity. The resemblance is structural, and this essay offers it as an analogy only. Still, the analogy is exact in one respect: in [S4C], the nucleus $r=0$ and infinity are the two poles of one round sphere, and the symmetry that swaps them, Kelvin inversion, is a genuine symmetry of the problem that acts on each group of the table by a sign. "The monad, conceived as a Riemann Sphere, is both zero and infinity, and everything in between." [GS, Book 6]. The atom, conceived as a mode on $S^4$, likewise holds its centre and its far field in one compact space, with the Kelvin sphere $r=R$ between them.

**Step 2: Hyperspherical harmonics.** The series asks for exactly the kind of object that appears in [S4C]: "In ontological mathematics, we need to go to the next level up from spherical harmonics, i.e. to *hyperspherical* harmonics." [GS, Book 32]. The elements of $E_N$ are harmonic polynomials on $\mathbb{R}^5$ restricted to $S^4$: hyperspherical harmonics, in the strict sense, with a circle symmetry imposed. Elsewhere the series says that "Fourier analysis is the true string theory." [GS, Book 32], and that its world is "strictly defined by *orthogonal* relations between sine and cosine waves" [GS, Book 26]. The groups $E_N$ are mutually orthogonal eigenspaces of one self-adjoint operator, and it is that orthogonality which keeps the $n+l$ groups apart.

**Step 3: Forms before content.** *The God Series* treats the periodic table as a table of forms: "In chemistry, the periodic table of elements provides the forms (atoms) from which all molecules come. We might think of molecules as the contingent content of necessary atoms." [GS, Book 19]. And: "If we regard the periodic table of elements as the set of basis forms for the material world then we can combine these forms in myriad different ways to produce all of the different molecules and compounds of the world." [GS, Book 19]. The papers give a precise, if limited, sense to "basis forms": in the model, the groups of the table are the eigenspaces of a single operator, an orthogonal basis in the literal sense of linear algebra.

**Step 4: Chemistry from shells.** The series locates the whole of chemistry in the shell structure: "Electrons populate a hierarchy of electron shells and it's the particular ways in which electrons are arranged that accounts for the WHOLE of chemistry, i.e. chemistry is a necessary consequence of the Pauli Principle." [GS, Book 6]. And: "Consider the periodic table of Chemistry. The *whole* of chemistry is decided by the properties of atoms and their electron shells." [GS, Book 9]. Here the papers mark a boundary precisely. The Pauli principle and the spin factor 2 enter as inputs; what the sphere supplies is the order and the grouping of the shells, not their capacities. On the series' own account, both are needed: the shells from the modes, and their filling from Pauli.

**Step 5: Necessity, read with care.** The series holds that "There's nothing at all unreasonable about mathematics being the explanation of everything." [GS, Book 32]. This essay's reading is narrower. What the papers show is that one empirical rule of chemistry, which looks arbitrary, is in a specific model a theorem about a sphere, and that the sphere is forced: among the spindle metrics, the round one is the only smooth one, and the largest with unique dynamics (Theorem B of [S4C]). That is a small case of a rule becoming necessary once the right space is found. It is consistent with the series' claim; it does not prove it.

**Step 6: The honest limit.** The last result runs the other way. In the TF atom the rule is exact through $n+l=10$ and then breaks, by one transposition, near $Z\approx 310$. A reading in which the rule were an absolute law of form would not predict this. This essay reads the break as a property of the field, not of the sphere: the sphere fixes the groups exactly, and a real mean field, being only close to the sphere's own field, preserves the order for a long stretch and then lets the first levels of neighbouring groups cross. The rule is a theorem of the model and an approximation of the atom, and [TFM] measures exactly where the approximation first fails.

**Summary of the reading.** The table of elements, in this model, is read from a sphere: the Madelung number is the degree of a harmonic, the pairs of periods are the two parities of the swap of nucleus and infinity, and the tie-break is the shape of the modes. *The God Series* supplies a frame in which this is expected, a world of orthogonal harmonic modes in which the sphere and its two poles are basic. The papers supply the floor: what is exact, what is assumed, and where the rule breaks. The frame is argued; the floor is proved.

# Use of AI {#sec.ai .unnumbered}

Claude (Anthropic) and Gemini (Google) were used in December 2026, under the author's direction, for literature and primary-source search, figures, checks and drafting.

# References {#sec.refs .unnumbered}

[BFHS25] A. Bjerg, S. Fournais, P. Hearnshaw and J. P. Solovej, arXiv:2506.14227, 2025.

[DO71] Yu. N. Demkov and V. N. Ostrovsky, "Internal symmetry of the Maxwell fish-eye problem and the Fock group for the hydrogen atom", *Sov. Phys. JETP* 33 (1971) 1083-1087.

[DO72] Yu. N. Demkov and V. N. Ostrovsky, "The n+l filling rule in the periodic system and focusing potentials", *Sov. Phys. JETP* 35 (1972) 66-69.

[Fock35] V. Fock, "Zur Theorie des Wasserstoffatoms", *Z. Phys.* 98 (1935) 145-154, [doi:10.1007/BF01336904](https://doi.org/10.1007/BF01336904).

[GS] M. Hockney, *The God Series*, 32 vols.: Books 6 (*The God Equation*), 9 (*The Noosphere*), 10 (*The Omega Point*), 19 (*Mind and Life, Form and Content*), 26 (*The Forbidden History of Science*), 32 (*How to Create the Universe*).

[KB83] Y. Kitagawara and A. O. Barut, *J. Phys. B* 16 (1983) 3305-3327, [doi:10.1088/0022-3700/16/18/006](https://doi.org/10.1088/0022-3700/16/18/006).

[KS65] P. Kustaanheimo and E. Stiefel, *J. reine angew. Math.* 218 (1965) 204-219, [doi:10.1515/crll.1965.218.204](https://doi.org/10.1515/crll.1965.218.204).

[MTB] M. Perreault, *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field*, v1.1.2, 2026, [doi:10.5281/zenodo.24533673](https://doi.org/10.5281/zenodo.24533673).

[Ost81] V. N. Ostrovsky, "Dynamic symmetry of atomic potential", *J. Phys. B* 14 (1981) 4425-4439, [doi:10.1088/0022-3700/14/23/008](https://doi.org/10.1088/0022-3700/14/23/008).

[S4C] M. Perreault, *The Demkov-Ostrovsky Madelung model as the circle-invariant conformal Laplacian of the round 4-sphere*, v1.2.1, 2026, [doi:10.5281/zenodo.24522163](https://doi.org/10.5281/zenodo.24522163).

[TFM] M. Perreault, *Where the n + l rule breaks in the Thomas-Fermi atom: certified zero-energy thresholds, Madelung order through n + l = 10, and the first overlap at n + l = 11*, v1.1.3, 2026, [doi:10.5281/zenodo.24542256](https://doi.org/10.5281/zenodo.24542256).

[Tie55] T. Tietz, *Ann. Phys.* 450 (1955) 186-188, [doi:10.1002/andp.19554500309](https://doi.org/10.1002/andp.19554500309).
