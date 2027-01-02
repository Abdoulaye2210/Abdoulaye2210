# Abdoulaye Thiam

<img src="images/lorenz-attractor.png" align="right" width="380" alt="An orbit of the Lorenz equations and its crossings of the plane z = 27">

**Assistant Professor of Mathematics**<br>
**Chair, Department of Mathematics**<br>
Allen University, Columbia, South Carolina, USA

I work on dynamical systems, ergodic theory, computer-assisted proofs, stochastic control and reinforcement learning. I prove the existence of periodic orbits in chaotic systems, and I compute Lyapunov exponents and invariant densities with proved error bounds. The programs and data of my recent papers are in this account, so that a reader can run the computer-assisted proofs again.

I also write on the thermodynamic formalism, random matrix products, impact oscillators with friction, and inventory control with an unknown demand distribution. Since my years at the Illinois Institute of Technology I study a stochastic version of the DICE climate-economy model, portfolio optimization under market impact, and reinforcement learning for these problems.

At Allen University I chair the Department of Mathematics and lead the Academic Catalog of the university.

[Allen University](https://allenuniversity.edu/mathematics-and-natural-sciences) · [ORCID](https://orcid.org/0009-0009-0731-0718) · [Google Scholar](https://scholar.google.com/citations?user=dSdyXGMAAAAJ&hl=en) · [arXiv](https://arxiv.org/search/advanced?advanced=&terms-0-operator=AND&terms-0-term=Thiam%2C+Abdoulaye&terms-0-field=author&terms-1-operator=NOT&terms-1-term=Hadji&terms-1-field=author&classification-mathematics=y&classification-physics_archives=all&classification-include_cross_list=include&date-filter_by=all_dates&abstracts=hide&size=50&order=-announced_date_first) · [ResearchGate](https://www.researchgate.net/profile/Abdoulaye_Thiam6) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=3200933) · [LinkedIn](https://www.linkedin.com/in/abdoulaye-thiam-ph-d-503761236/) · [Facebook](https://www.facebook.com/Laythiam) · [Mathematics Genealogy](https://mathgenealogy.org/id.php?id=274995)<br>
[athiam@allenuniversity.edu](mailto:athiam@allenuniversity.edu)

<br clear="right">

## Papers with programs and data

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Crossing-Periodic-Orbits"><img src="images/chua.png" width="400" alt="A proved periodic orbit of Chua's circuit over the double scroll"></a>

**[Crossing periodic orbits of piecewise-smooth systems](https://github.com/Abdoulaye2210/Crossing-Periodic-Orbits)**

Computer-assisted proofs of 61 periodic orbits of a Filippov system, of Chua's circuit and of the Lorenz system with a relay, with certified itineraries and Floquet multipliers.

<sub>In the figure: the proved orbit D<sub>9</sub> of Chua's circuit, coloured by region, over the double scroll.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Periodic-Orbits-Recurrent-Networks"><img src="images/network.png" width="400" alt="A proved periodic orbit of a random recurrent network with 24 units"></a>

**[Unstable periodic orbits of chaotic recurrent networks](https://github.com/Abdoulaye2210/Periodic-Orbits-Recurrent-Networks)**

Search and computer-assisted proofs for 730 periodic orbits of recurrent networks with 3 to 96 units, among them a network trained on the Lorenz system.

<sub>In the figure: a proved orbit of a random network with 24 units, on two principal components. Its five loops spell the word AABAC.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Lorenz-Maps-Regularity-and-Response"><img src="images/lorenz-map.png" width="400" alt="A Lorenz map and its invariant density"></a>

**[Regularity and response for Lorenz maps](https://github.com/Abdoulaye2210/Lorenz-Maps-Regularity-and-Response)**

The invariant density of an expanding Lorenz map has exactly as many integrable derivatives as the reciprocal of the exponent of the map at its discontinuity, fractions included. The density and the Lyapunov exponent have Taylor expansions in the parameter of every order below this number.

Paper: *Sharp regularity of invariant densities and higher-order response for expanding Lorenz maps*, preprint, 2026. [PDF on ResearchGate](https://www.researchgate.net/publication/420240823_Sharp_regularity_of_invariant_densities_and_higher-order_response_for_expanding_Lorenz_maps)

<details><summary>Abstract</summary>

We determine how smooth the invariant density of an expanding Lorenz map is, and how smoothly it depends on the map. Near its discontinuity the map behaves like a power with exponent less than one, as the quotient maps of geometric Lorenz flows do, so its derivative blows up. The weight of the transfer operator vanishes there, so the ends of the branches create weak singularities of the density and no jumps. We prove that the density has exactly as many integrable derivatives as the reciprocal of the exponent, fractions included, and find its sharp Hölder and Besov regularity. The obstruction is a family of one-sided singularities carried along the orbits of the endpoints, with explicit, exponentially decaying amplitudes. As an integrable function, the density is differentiable in the parameter under every smooth perturbation of a mixing map in this class, even when the images of the endpoints move or the exponent changes, and we give a formula for its derivative. For maps of bounded derivative, moving these images destroys differentiability in general. The density has Taylor expansions in the parameter of every order below the reciprocal, which is also the exponent of the remainder, up to a logarithm. This is optimal when an endpoint orbit moves and the reciprocal is not an integer, and the logarithm cannot be omitted in general. The Lyapunov exponent and averages of bounded observables have expansions of the same order, and the variance in the central limit theorem is differentiable. We test the theorems on the explicit map of the companion paper, which reproduces the quotient map of the Lorenz equations and whose Lyapunov exponent and other statistics are enclosed there with proved error bounds. For this map the expansion has order four. The predicted dependence of the largest Lyapunov exponent on the Rayleigh number, to first and second order, agrees with long simulations.

</details>

<sub>In the figure: the map fitted to the Lorenz equations, its invariant density, and the histogram of the flow.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Lorenz-Attractor-Certified-Statistics"><img src="images/central-limit.png" width="400" alt="Simulated values of the Lyapunov exponent and the certified normal law"></a>

**[Certified statistics for a model of the Lorenz attractor](https://github.com/Abdoulaye2210/Lorenz-Attractor-Certified-Statistics)**

For an explicit model of the Lorenz attractor, the largest Lyapunov exponent is proved to lie in [0.90563248, 0.90563263]. The paper also proves exponential mixing and a central limit theorem.

Paper: *Certified Lyapunov exponent, mixing, and central limit theorem for a model of the Lorenz attractor*, preprint, 2026. [PDF on ResearchGate](https://www.researchgate.net/publication/420168792_Certified_Lyapunov_exponent_mixing_and_central_limit_theorem_for_a_model_of_the_Lorenz_attractor)

<details><summary>Abstract</summary>

The basic statistics of the Lorenz attractor, such as its largest Lyapunov exponent, are known from simulations and from periodic orbits but, as far as we know, not with proved error bounds. We prove such bounds for an explicit one-dimensional map that reproduces the quotient map of the Lorenz equations at the classical parameters. We show that its absolutely continuous invariant measure is unique and exponentially mixing, and we enclose the Lyapunov exponent of the suspension flow over this map, the mean return time and the mean of the third coordinate to about seven digits. We also prove a central limit theorem with a certified covariance matrix. It shows that the exponent over a long time and the mean of the third coordinate are almost perfectly anticorrelated, a fact that we have not found in the literature. All values, including those at four other Rayleigh numbers, agree with new simulations of the Lorenz flow. Our method combines Lasota–Yorke inequalities for iterates of the map with a coarse Ulam discretisation, which certifies the speed of mixing, and a fine piecewise linear density, whose error is controlled by the norm and the variation of its residual. We prove that it succeeds for every uniformly expanding and mixing Lorenz-like map of the class considered, and that its error decreases almost quadratically with the number of cells. Finally we prove that every odd map of the same form in an explicit neighbourhood is exponentially mixing, and we bound the change of its statistics. These bounds reduce an enclosure of the Lyapunov exponent of the Lorenz attractor to the smoothness of its quotient map and to a finite list of inequalities, which hold in our computations but which we do not prove. The companion paper determines the exact regularity of the invariant densities and their dependence on parameters, and tests its theorems on the map constructed here.

</details>

<sub>In the figure: simulated values of the exponent, and the certified normal law.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td colspan="2" align="center">

<a href="https://github.com/Abdoulaye2210/Vibro-Impact-Systems-with-Coulomb-Friction"><img src="images/vibro-model.png" width="780" alt="A block between two walls with the driving force and the friction force, and the graph of the friction law"></a>

<sub>The model: a particle on a rough floor between two walls, with the driving force (red) and the friction (blue), and the friction law.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

**[Vibro-impact systems with Coulomb friction](https://github.com/Abdoulaye2210/Vibro-Impact-Systems-with-Coulomb-Friction)**

A particle on a rough floor is driven by a periodic force and hits two walls. Friction takes energy from every motion, yet the motions that never stop form islands of invariant curves, as in a conservative system. The paper proves this. It also proves chaos among the motions that stop and among those that never stop.

Paper: *Global and Mixed Dynamics of Vibro-Impact Systems with Coulomb Friction Through Conservative Structures, KAM Theory, and Dissipative Mechanisms*, preprint, 2026. [PDF on ResearchGate](https://www.researchgate.net/publication/420168179_Global_and_Mixed_Dynamics_of_Vibro-Impact_Systems_with_Coulomb_Friction_Through_Conservative_Structures_KAM_Theory_and_Dissipative_Mechanisms)

<details><summary>Abstract</summary>

A harmonically driven particle on a rough floor between two elastic walls has islands of invariant curves next to attractors, although dry friction takes energy from every motion. We prove this coexistence, which Gendelman et al. (2019) found numerically, explain its cause, and describe the global dynamics. Friction is conservative along every motion whose velocity never vanishes. Such a motion is that of a particle on a washboard that is tilted by the friction and whose corrugation oscillates in time, and the stroboscopic map preserves area on these motions. Area is lost only when the velocity vanishes, and this single event separates the conservative motions from the dissipative ones. The interior of the conservative set, the set of all motions that never stop, consists of discs that the map permutes. Each disc contains a periodic motion, whose mean speed is quantized like the voltage of a Josephson junction on a Shapiro step. We compute the measure of the conservative set for wide gaps, with its first correction, and near the friction threshold, above which the set is empty. The locked periodic motions with one impact on each wall per period are found in closed form. Moser's twist theorem and interval arithmetic decide their stability in the plane of the two parameters outside a few curves, and we prove that an invariant curve encloses 95 percent of an island seen numerically. Next to the islands there is a horseshoe with explicit lower bounds of its entropy and dimension. Near the threshold the separatrices split for almost all gaps, by an exponentially small amount with an explicit leading term. The motions that come to rest follow an interval map. For a set of friction values of positive measure it has an absolutely continuous invariant measure, so that typical motions with rests are chaotic. Above the threshold every motion ends in sliding without impacts if the gap is wider than an explicit and sharp bound. Any loss at the walls destroys the invariant curves. Small losses turn the islands into attractors, any number of which can coexist, and locked attractors can persist until the walls return less than a third of the impact speed. We extend the theory to two particles of different masses, general periodic forces, static friction and random kicks.

</details>

<a href="https://github.com/Abdoulaye2210/Vibro-Impact-Systems-with-Coulomb-Friction"><img src="images/vibro-impact.png" width="400" alt="Orbits of the motions that never stop, a proved invariant curve and a chain of five islands"></a>

<sub>In the figure: the states of the motions once per period. The thick curve is proved to be invariant, so every motion that starts inside it never stops.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Vibro-Impact-Systems-with-Coulomb-Friction"><img src="images/vibro-forcing.png" width="400" alt="Position against time and trajectories in the plane for three amplitudes of the force"></a>

<sub>In the figure: motions under a larger force, position against time and in the plane of position and velocity. At F = 6 and F = 12 they are periodic. At F = 50 (red) the computed motion is aperiodic.</sub>

</td>
</tr>
</table>

## Thermodynamic formalism of hyperbolic systems, a series in six parts

The six papers treat Gibbs measures, the pressure, Markov partitions, SRB measures, limit theorems and multifractal analysis, with constants in closed form. These are the versions of January 2027. Every repository has the paper as a PDF file, its figures and tables, the programs, the data, and a program that compares the computed numbers with the numbers printed in the paper.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Gibbs-Measures-Explicit-Constants"><img src="images/part-1-gibbs-measures.png" width="400" alt="Eigenvalues of a truncated transfer operator, three exact eigenvalues and a disc"></a>

**[I. Gibbs measures with explicit constants](https://github.com/Abdoulaye2210/Gibbs-Measures-Explicit-Constants)**

Five descriptions of the Gibbs measure of a Hölder potential are proved to be equivalent, with all constants in closed form. The programs compute pressures, eigenvalues of transfer operators and rate functions, and bound the pressure from both sides.

Paper: *Equivalent Characterizations, Limit Theorems, and Sharp Stability Estimates for Gibbs Measures on Subshifts of Finite Type with Explicit Constants*, preprint, January 2027. [PDF, 149 pages](https://github.com/Abdoulaye2210/Gibbs-Measures-Explicit-Constants/blob/main/paper/Thiam_2027_Part_I_Gibbs_Measures_on_Subshifts_of_Finite_Type.pdf) · [ResearchGate](https://www.researchgate.net/publication/404203733) · [arXiv:2604.17528](https://arxiv.org/abs/2604.17528)

<details><summary>Abstract and details</summary>

We prove that the classical characterizations of the Gibbs measure of a Hölder potential on a topologically mixing subshift of finite type are equivalent, with constants which are closed formulas in the data: the Jacobian condition, the Gibbs property, the eigendata of the Ruelle transfer operator, equality in the variational principle, and the common zero of the large deviations rate functions. A Birkhoff cone contraction gives the spectral gap of the transfer operator and, with constants of the same kind, the analyticity of the pressure, linear response, the Bernoulli property, central and local limit theorems with a Berry-Esseen bound, and a large deviations principle. These constants are far from sharp, and we also determine exact orders. The second derivative of the pressure in a locally constant direction is bounded by measures of cylinders alone, with the exact second-order term; for potentials of finitely many coordinates we find all eigenvalues of the asymptotic variance on the functions of $`s`$ coordinates. On bounded sets of Hölder potentials the modulus of continuity of the Gibbs measure in the uniform norm is at most of the order $`\varepsilon(\log(1/\varepsilon))^{1/2}`$, and this order is exact on the full shift on two symbols. The averages of an invariant measure differ from those of the Gibbs measure by at most a computable constant times the square root of its free energy defect. Two finite matrices enclose the pressure with an error of the best possible order and give the periodic orbit sums with an explicit exponential error. This is Part I of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems.

**Key words and phrases:** Gibbs measures, transfer operator, spectral gap, subshifts of finite type, Ruelle-Perron-Frobenius theorem, g-measures<br>
**Subjects:** Dynamical Systems (math.DS); Mathematical Physics (math-ph); Probability (math.PR)<br>
**MSC classes:** Primary 37D35; Secondary 37B10, 37A25, 82B05, 28D20<br>
**Comments:** 149 pages, 17 figures, 7 tables. Part I of a six-part series<br>
**Cite as:** arXiv:2604.17528 [math.DS], https://doi.org/10.48550/arXiv.2604.17528<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: eigenvalues of a transfer operator cut to 12 coordinates, the three exact eigenvalues, and the disc that contains the rest of the spectrum.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Topological-Pressure-and-Phase-Transitions"><img src="images/part-2-phase-transitions.png" width="400" alt="Graph of a pressure function with three phases over the plane of two parameters"></a>

**[II. Topological pressure and phase transitions](https://github.com/Abdoulaye2210/Topological-Pressure-and-Phase-Transitions)**

The pressure is a convex function of the potential. The paper treats its variational principles, the equilibrium states, and the phase transitions, which are the points where the pressure is not differentiable.

Paper: *The Convex-Analytic Structure of Topological Pressure, Variational Principles, Equilibrium States, and Phase Transitions in the Thermodynamic Formalism of Dynamical Systems*, preprint, January 2027. [PDF, 106 pages](https://github.com/Abdoulaye2210/Topological-Pressure-and-Phase-Transitions/blob/main/paper/Thiam_2027_Part_II_Topological_Pressure_Equilibrium_States_and_Phase_Transitions.pdf) · [ResearchGate](https://www.researchgate.net/publication/404203458) · [arXiv:2604.17531](https://arxiv.org/abs/2604.17531)

<details><summary>Abstract and details</summary>

We study the pressure of a continuous map of a compact metric space with finite topological entropy as a convex function of the potential. By the variational principle it is the Legendre-Fenchel transform of the negative entropy. From this identity we derive the classical theory: the conjugate of the pressure is the negative of the upper semicontinuous envelope of the entropy, the tangent functionals are invariant measures which include the equilibrium states, and first-order phase transitions are the points of non-differentiability. We then make the theory quantitative. If the entropy map is upper semicontinuous, the distance in the uniform norm from a potential to the potentials with prescribed ergodic equilibrium states is one half of the largest free energy defect of these measures. For Hölder potentials on mixing subshifts of finite type the remainder of the linear approximation of the pressure is a relative entropy, which we bound for perturbations of every size, and the second derivative of the pressure, the asymptotic variance, is bounded below by a power of the distance to the functions cohomologous to constants, with the best exponent for every potential. Hence potentials with close equilibrium states are almost cohomologous modulo constants. For countable Markov shifts we compute the conjugate of the Gurevich pressure and show that one of its tangent functionals is a measure exactly when the potential is positive recurrent. We also prove a universal variational principle for convex, monotone functionals which commute with adding constants and are invariant under adding coboundaries; it contains the classical, subadditive and relative ones. The results are applied to the estimation of a potential from one orbit and to risk-sensitive control. The constants are closed formulas, uniform on bounded sets of potentials, but far from sharp. This is Part II of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems.

**Key words and phrases:** topological pressure, Legendre-Fenchel duality, equilibrium states, variational principle, phase transitions, strict convexity, countable Markov shifts<br>
**Subjects:** Dynamical Systems (math.DS); Functional Analysis (math.FA); Mathematical Physics (math-ph)<br>
**MSC classes:** 37D35, 82B05, 52A41, 37A35, 46A22<br>
**Comments:** 106 pages, 14 figures, 3 tables. Part II of a six-part series<br>
**Cite as:** arXiv:2604.17531 [math.DS], https://doi.org/10.48550/arXiv.2604.17531<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: a pressure function with three phases. On the thick lines there are two ergodic equilibrium states, at the marked point three.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Shadowing-and-Markov-Partitions"><img src="images/part-3-markov-partitions.png" width="400" alt="Horizontal and vertical strips of a Hénon map and its periodic points"></a>

**[III. Shadowing and Markov partitions](https://github.com/Abdoulaye2210/Shadowing-and-Markov-Partitions)**

Stable manifolds, shadowing and Markov partitions with explicit constants. A test in interval arithmetic proves that a Hénon map is hyperbolic on the set of its bounded orbits.

Paper: *From Uniform Hyperbolicity to Symbolic Dynamics through Shadowing, Markov Partitions, and the Coding of Axiom A Diffeomorphisms with Explicit Constants*, preprint, January 2027. [PDF, 105 pages](https://github.com/Abdoulaye2210/Shadowing-and-Markov-Partitions/blob/main/paper/Thiam_2027_Part_III_Shadowing_Markov_Partitions_and_Coding_of_Axiom_A_Diffeomorphisms.pdf) · [ResearchGate](https://www.researchgate.net/publication/404203303) · [arXiv:2604.17608](https://arxiv.org/abs/2604.17608)

<details><summary>Abstract and details</summary>

We present the geometric theory of uniformly hyperbolic sets on which the thermodynamic formalism of Axiom A diffeomorphisms rests, with complete proofs and with constants which are closed formulas in the data of the hyperbolic set. All nonlinear results come from one estimate for the diffeomorphism in exponential charts along a pseudo-orbit. It gives the local stable and unstable manifolds as Lipschitz graphs, the Shadowing Lemma with a linear relation between the size of the jumps and the shadowing distance, expansiveness, the closing lemma, a Hölder continuous bracket, and an exponential estimate for orbits which stay close for a finite time. For Axiom A diffeomorphisms we prove the Spectral Decomposition Theorem, the specification property, the existence of Markov partitions of arbitrarily small diameter, and the properties of the coding by a subshift of finite type. To this classical theory we add the following results. The hyperbolic splitting has an explicit modulus of continuity, and with it all the thresholds of the theory become closed formulas. The number of rectangles of a Markov partition is at most a constant multiple of a covering number of the basic set, and the number of preimages under the coding map is bounded; the constants depend only on the rate of hyperbolicity, the Lipschitz constant of the diffeomorphism and the dimension of the manifold. Hyperbolicity can be verified on a finite covering by a test which yields the hyperbolicity constants, and which succeeds for every hyperbolic set if the covering is fine enough. With interval arithmetic this test gives the constants of a horseshoe of the Hénon map for parameters which are not covered by the known analytic criteria. The constants are uniform but far from sharp; in one example the closed formula for the constant of expansiveness is $`10^{-23}`$, a direct estimate gives $`10^{-3}`$, and the true value is larger than 1. This is Part III of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems.

**Key words and phrases:** Axiom A diffeomorphisms, hyperbolic sets, stable manifold theorem, Markov partitions, shadowing, symbolic dynamics, explicit constants, Hénon map<br>
**Subjects:** Dynamical Systems (math.DS); Geometric Topology (math.GT); Mathematical Physics (math-ph)<br>
**MSC classes:** Primary 37D20; Secondary 37B10, 37C15, 37D05, 37D35, 37M21, 65G30<br>
**Comments:** 105 pages, 16 figures, 3 tables. Part III of a six-part series<br>
**Cite as:** arXiv:2604.17608 [math.DS], https://doi.org/10.48550/arXiv.2604.17608<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: the Hénon map with <i>a</i> = 3 and <i>b</i> = 3/10: the points whose orbits stay in the square for one to six steps, forward and backward, and 256 periodic points.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/SRB-Measures-and-Transfer-Operators"><img src="images/part-4-srb-measures.png" width="400" alt="Density of the SRB measure of a perturbed map of the torus"></a>

**[IV. SRB measures and transfer operators](https://github.com/Abdoulaye2210/SRB-Measures-and-Transfer-Operators)**

The Sinai-Ruelle-Bowen measure describes the time averages of almost every orbit near an attractor. The paper gives the spectral gap, the entropy formula, the volume lemmas, and the best exponents in the stability of averages.

Paper: *Transfer Operators with Spectral Gap, SRB Measures, the Pesin Formula, Volume Lemmas, and Sharp Stability Estimates for Axiom A Diffeomorphisms*, preprint, January 2027. [PDF, 120 pages](https://github.com/Abdoulaye2210/SRB-Measures-and-Transfer-Operators/blob/main/paper/Thiam_2027_Part_IV_Transfer_Operators_and_SRB_Measures_for_Axiom_A_Diffeomorphisms.pdf) · [ResearchGate](https://www.researchgate.net/publication/404203456) · [arXiv:2604.18929](https://arxiv.org/abs/2604.18929)

<details><summary>Abstract and details</summary>

This Part carries the thermodynamic formalism of subshifts of finite type of Part I over to basic sets of diffeomorphisms, by means of the Markov coding of Part III. The main theorems of the classical theory are proved with closed formulas for their constants: the stability of hyperbolic sets, the spectral gap of the transfer operator of a Hölder potential, the equivalence of three characterizations of its Gibbs measure, the volume lemmas of Bowen and Ruelle for diffeomorphisms of class $`C^{1+\beta}`$, the characterization of attractors, and the entropy formula for Sinai-Ruelle-Bowen measures. These constants are uniform, but far from sharp. The new results concern optimal exponents and better constants. If a Hölder potential $`\varphi`$ is known up to an error $`\varepsilon`$ in the uniform norm, the largest possible error of the average of a Hölder function $`G`$ with respect to its equilibrium state is given by an exact formula. It is asymptotic to $`2\sigma_{\varphi}(G)\varepsilon^{1/2}`$, where $`\sigma_{\varphi}^{2}(G)`$ is the asymptotic variance. If the diffeomorphism is perturbed, and the perturbation has the size $`\varepsilon`$ in the $`C^{1}`$ distance, the averages of functions with Hölder exponent $`\alpha`$ change by at most a constant times $`\varepsilon^{\alpha}(\log(1/\varepsilon))^{1/2}`$, and the exponent $`\alpha`$ is the best possible. For attractors this compares the time averages of a system with those of an approximate model. We compute the derivative of the pressure along a family of diffeomorphisms. We prove the Gibbs property on Bowen balls with constants which depend on the regularity of the potential and on the gaps in the specification property, but not on a Markov partition, and we bound the rate of equidistribution of weighted periodic orbits. This is Part IV of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems.

**Key words and phrases:** SRB measures, transfer operators, stability of hyperbolic sets, Gibbs measures, volume lemma, spectral gap<br>
**Subjects:** Dynamical Systems (math.DS); Mathematical Physics (math-ph); Probability (math.PR)<br>
**MSC classes:** 37D20, 37A25, 37C20, 37C40, 37D35<br>
**Comments:** 120 pages, 13 figures, 4 tables. Part IV of a six-part series<br>
**Cite as:** arXiv:2604.18929 [math.DS], https://doi.org/10.48550/arXiv.2604.18929<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: the SRB measure of a perturbed map of the torus, as the density of 10<sup>8</sup> points of its orbits.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Limit-Theorems-for-Axiom-A-Diffeomorphisms"><img src="images/part-5-limit-theorems.png" width="400" alt="Level lines of a rate function on a triangle"></a>

**[V. Limit theorems for Axiom A diffeomorphisms](https://github.com/Abdoulaye2210/Limit-Theorems-for-Axiom-A-Diffeomorphisms)**

Exponential mixing, the central limit theorem, the Berry-Esseen bound, large deviations and concentration inequalities. For one map of the torus all probabilities are known exactly, and the theorems are compared with them up to n = 6400.

Paper: *Statistical Limit Theorems for Axiom A Diffeomorphisms, from Exponential Mixing to the Central Limit Theorem, Large Deviations, and Concentration Inequalities*, preprint, January 2027. [PDF, 85 pages](https://github.com/Abdoulaye2210/Limit-Theorems-for-Axiom-A-Diffeomorphisms/blob/main/paper/Thiam_2027_Part_V_Statistical_Limit_Theorems_for_Axiom_A_Diffeomorphisms.pdf) · [ResearchGate](https://www.researchgate.net/publication/404059363) · [arXiv:2604.18930](https://arxiv.org/abs/2604.18930)

<details><summary>Abstract and details</summary>

We prove limit theorems for Birkhoff sums of Hölder functions with respect to equilibrium states of Hölder potentials on mixing basic sets of Axiom A diffeomorphisms and, on attractors, to the Riemannian volume. The classical theorems follow from the spectral gap of Part I and the Markov coding of Part III, with closed formulas for the constants: exponential decay of multiple correlations, ψ-mixing of Markov partitions, the central limit theorem with the Berry-Esseen bound and its local form, the almost sure invariance principle with any error exponent above one quarter, and large and moderate deviations for Birkhoff averages and empirical measures. We add the following results. Multiple correlations are bounded by a sum over the gaps between consecutive times, so that one short gap does not spoil the estimate. Birkhoff sums satisfy an inequality of Bernstein type with the asymptotic variance in the leading term, and every separately Hölder continuous function of an orbit segment satisfies one of Gaussian type; the constants are explicit, and the second inequality controls the Kantorovich distance of empirical measures to the equilibrium state. Large deviations have exact asymptotics of Bahadur-Rao type. If the initial point has an absolutely continuous distribution on the basin of an attractor, the central limit theorem, its functional form and the law of the iterated logarithm hold; the proof uses the Volume Lemma, not the absolute continuity of the stable foliation. The asymptotic variance and the rate function depend Hölder continuously on the diffeomorphism, up to a logarithmic factor for the variance. For the visits of an automorphism of the torus to a rectangle of a Markov partition all quantities are computed exactly; the closed formulas are far from sharp. This is Part V of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems.

**Key words and phrases:** Axiom A diffeomorphisms, exponential mixing, central limit theorem, almost sure invariance principle, large deviations, concentration inequalities<br>
**Subjects:** Dynamical Systems (math.DS); Mathematical Physics (math-ph); Probability (math.PR)<br>
**MSC classes:** Primary 37D35; Secondary 37A25, 37D20, 60E15, 60F05, 60F10, 60F17<br>
**Comments:** 85 pages, 10 figures, 3 tables. Part V of a six-part series<br>
**Cite as:** arXiv:2604.18930 [math.DS], https://doi.org/10.48550/arXiv.2604.18930<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: level lines of the rate function of two frequencies. The dashed curve shows the Bernoulli measures, the point is the zero of the rate.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Multifractal-Analysis-and-Fluctuation-Theorems"><img src="images/part-6-multifractal-analysis.png" width="400" alt="Eight levels of the construction of a Cantor set, coloured by the rate of contraction"></a>

**[VI. Multifractal analysis and fluctuation theorems](https://github.com/Abdoulaye2210/Multifractal-Analysis-and-Fluctuation-Theorems)**

The theorem of Livšic, dimension and multifractal spectra, conditional measures, and the fluctuation theorem of Gallavotti and Cohen. The dimension of a Cantor set with nonlinear expansion is enclosed to 25 decimal places in interval arithmetic.

Paper: *Livšic Rigidity, Dimension and Multifractal Analysis, Conditional Measures, and Fluctuation Theorems with the Gallavotti-Cohen Symmetry for Axiom A Diffeomorphisms*, preprint, January 2027. [PDF, 119 pages](https://github.com/Abdoulaye2210/Multifractal-Analysis-and-Fluctuation-Theorems/blob/main/paper/Thiam_2027_Part_VI_Livsic_Rigidity_Multifractal_Analysis_and_Fluctuation_Theorems.pdf) · [ResearchGate](https://www.researchgate.net/publication/404203449) · [arXiv:2604.18931](https://arxiv.org/abs/2604.18931)

<details><summary>Abstract and details</summary>

This last Part of a six-part series on the thermodynamic formalism of hyperbolic dynamical systems treats the cohomological equation, the dimension theory along the unstable direction, the conditional measures of the Sinai-Ruelle-Bowen measure, and the fluctuations of the contraction of volume. The theorem of Livšic is proved with an explicit Hölder constant, and also in a finite form: a Hölder function whose sums over the periodic orbits of bounded period are small is close to a coboundary, with a closed formula for the error. Bowen's theorem on the Anosov diffeomorphisms which preserve a smooth measure follows. For basic sets with one-dimensional unstable direction the unstable slices of a Markov partition are regular sets, whose dimension is the root of Bowen's equation. The conditional measures of an equilibrium state on these slices have dimension equal to its entropy divided by its unstable Lyapunov exponent, and this ratio is one exactly when Pesin's entropy formula holds. The dimensions of the level sets of Birkhoff averages, of Lyapunov exponents and of pointwise dimensions are Legendre transforms of pressure functions, also at the ends of the spectra. In every unstable dimension the conditional measures of the Sinai-Ruelle-Bowen measure of an attractor are absolutely continuous, and we determine their densities, with bounds which depend only on the data of hyperbolicity. The proof uses leaf measures and estimates in charts, without the differentiability of the unstable manifolds and without any regularity of the stable holonomy. For transitive Anosov diffeomorphisms we prove the fluctuation theorem of Gallavotti and Cohen and an inequality of the same form for every finite time. If the attractor is not the whole manifold, a time reversal relates the volume near the attractor to the volume near its mirror image. A horseshoe with nonlinear expansion illustrates the results; the root of its Bowen equation is enclosed to 25 decimal places in interval arithmetic. The constants are closed formulas in the data of the basic set and of a Markov partition. They are uniform, but far from sharp.

**Key words and phrases:** SRB measures, multifractal analysis, Livšic theorem, fluctuation theorems, Axiom A diffeomorphisms, dimension spectrum<br>
**Subjects:** Dynamical Systems (math.DS); Mathematical Physics (math-ph); Probability (math.PR)<br>
**MSC classes:** 37D35, 37D20, 37C40, 37C45, 37A25<br>
**Comments:** 119 pages, 13 figures, 4 tables. Part VI of a six-part series<br>
**Cite as:** arXiv:2604.18931 [math.DS], https://doi.org/10.48550/arXiv.2604.18931<br>
**License:** CC BY 4.0

</details>

<sub>In the figure: the first eight levels of this Cantor set. The colour shows the rate at which the intervals shrink.</sub>

</td>
</tr>
</table>

## Journal article

A click on *Abstract* opens the full abstract, here and in the sections below.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Base-Stock-Policy-with-Unknown-Demand"><img src="images/base-stock.png" width="400" alt="The belief about the mean demand during fifty periods, with the base-stock level"></a>

**[Optimality of Base-Stock Policy Under Unknown General Demand Distributions: New Methods, New Results, and Computations](https://doi.org/10.1177/10591478251345135)**

Alain Bensoussan, Suresh P. Sethi, Abdoulaye Thiam and Janos Turi. *Production and Operations Management* 34 (2025), no. 11, 3701–3722.

<details><summary>Abstract</summary>

This article advances the literature on the optimality of the base-stock policy for a general demand distribution and a general prior belief, which we update as we observe realized demands, assumed to be continuous, independent and identically distributed, random variables. The value function depends on the belief, so the functional Bellman equation is infinite-dimensional. Significantly, in contrast with traditional approaches, we derive a functional equation for the derivative of the value function with respect to the inventory level, which provides a direct approach to computing the optimal base-stock policy. In two well-known cases, we characterize how the base-stock level depends on the belief, and we implement the approach to compute the optimal base-stock level. In the first case of conjugate probabilities, the infinite-dimensional state reduces to a finite-dimensional sufficient statistic. That allows us to solve two numerical examples of exponential and Weibull demands. Moreover, for the exponential demand example, we compare the optimal cost with the costs achieved by two myopic policies with three guesses of the initial belief. We find that the optimal policy improves upon the first myopic policy by 12.6%, 13.0%, and 9.2%, and upon the second myopic policy by 28.7%, 26.9%, and 27.7%. The second case considers the demand to come from one of two possible distributions, but we do not know which. Here, we derive a functional equation in one hyperparameter expressing the ratio of the weights assigned to the two distributions. We then develop an approximation scheme to solve it, show that it converges, and implement it numerically to obtain the optimal base-stock levels over time.

</details>

Programs, figures and data: **[Base-stock policy with an unknown demand](https://github.com/Abdoulaye2210/Base-Stock-Policy-with-Unknown-Demand)**. The shop learns the distribution of the demand with Bayes' rule. The program computes the optimal base-stock level for each belief and simulates the inventory.

<sub>In the figure: the belief about the mean demand during fifty periods, one curve for each period, and the base-stock level (red).</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Inventory-Control-Driven-by-Demand-Data"><img src="images/demand-data.png" width="400" alt="The derivative of the value function over the inventory and the belief, for one, two and three periods"></a>

**[Inventory Control Driven by Demand Data: Optimality and Computation of Base Stocks](https://doi.org/10.2139/ssrn.3730630)**

Alain Bensoussan, Suresh P. Sethi, Abdoulaye Thiam and Janos Turi. *SSRN Electronic Journal* (2020). First version of the article.

<details><summary>Abstract</summary>

This paper advances significantly the literature on the optimality of the base stock policy by generalizing the demand distribution and beginning with a completely general belief prior to be updated as demands are observed over time. As the value function depends on the belief, the functional Bellman equation is infinite-dimensional. We use unnormalized probabilities to linearize it and derive a functional equation for the derivative of the value function. This provides a constructive approach to obtain the base stock as well as the value function. We completely characterize the way the base stock depends on the belief, and implement it in two important cases. In the case of conjugate probabilities, we show rigorously that the infinite-dimensional problem reduces to one in terms of a finite-dimensional sufficient statistic. We solve numerically an example of Weibull demand. The second case considers the demand to come from one of two possible distributions, but we don't know which. This gives a functional equation in two hyperparameters. We develop two approximation schemes to solve it, obtain the formulas for the base stock, and show numerically that both procedures converge and provide nearly the same base stocks. Finally, our methodology can be used for examples such as the case of multiple possible demands and the case when a fixed ordering cost is present.

</details>

Programs, figures and data: **[Inventory control driven by demand data](https://github.com/Abdoulaye2210/Inventory-Control-Driven-by-Demand-Data)**. The programs treat the Weibull demand, and a demand that is either low or high.

<sub>In the figure: the derivative of the value function for one, two and three periods. It is zero up to the base stock, the black curve.</sub>

</td>
</tr>
</table>

Two other working papers on the subject, with the same coauthors:

1. [Optimality of Base Stock Policy under Unknown Demand Distributions: New Results and a New Method](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3858415), SSRN 3858415, 2021.

   <details><summary>Abstract</summary>

   This paper advances significantly the literature on the optimality of the base stock policy by generalizing the demand distribution and prior belief to be updated as demands, assumed to be continuous i.i.d. random variables, are observed over time. As the value function depends on the belief, the functional Bellman equation is infinite-dimensional. More importantly, we derive a functional equation for the derivative of the value function that provides a direct approach to obtain the optimal base stock. We characterize the way the base stock depends on the belief and implement it in two important cases. In the case of conjugate probabilities, the infinite-dimensional state reduces to a finite-dimensional sufficient statistic allowing us to solve numerically an example of Weibull demand. The second case considers the demand to come from one of two possible distributions, but we do not know which. This gives a functional equation in one hyperparameter expressing the ratio of the weights assigned to the two distributions. We develop an approximation scheme to solve it, obtain the formulas for the base stock, and show numerically that the procedure converges.

   </details>

2. [Inventory Control with Demand Learning from Sales Observations](https://www.researchgate.net/publication/353168778_Inventory_Control_with_Demand_Learning_from_Sales_Observations), ICDRiA Technical Report, The University of Texas at Dallas, 2021.

   <details><summary>Abstract</summary>

   We study how learning on demand can impact the classical inventory control theory results, in particular the classical base stock policy. When the distribution of the demand depends on an unknown parameter, the single inventory manager has the possibility to learn about this parameter through observing the sales. We maximize the expected total discounted cost over an infinite horizon. The state of the problem resulting from dynamic programming has an infinite dimensional state space. The unnormalized probability problem establishes an existence of a feedback depending on the current belief which is not given by a base stock. We prove it is well defined, and explore its shape numerically in the particular case of two values for the parameter.

   </details>

## Preprints on arXiv

**Random matrix products and impact oscillators (2026)**

| No. | Title | arXiv |
|:---:|:---|:---:|
| 1 | Quantitative Hölder Regularity, Concentration, and Spectral Applications for Lyapunov Exponents of Random GL(2, ℝ) Cocycles, with Extensions to GL(d, ℝ)<details><summary>Abstract</summary><br>This paper develops a quantitative regularity theory for the Lyapunov exponents of random products of matrices in GL(2, ℝ), with extensions to GL(d, ℝ) for all d ≥ 2. At every compactly supported measure ν with simple Lyapunov spectrum, we give an explicit closed-form Hölder exponent β<sub>∗</sub>(ν, θ) and constant in the modulus of continuity of λ<sub>±</sub> in the Wasserstein-plus-Hausdorff metric, depending only on the eccentricity of supp ν, the Lyapunov gap, and the Hölder index θ. At every ν ∈ M<sub>c</sub>(GL(2, ℝ)) we identify the log-Hölder exponent of Tall and Viana as κ<sub>∗</sub>(ν, θ) = θ/(2 + θ) under a natural mixing hypothesis, and θ/(8(1 + θ)) in the perpetuity regime. The same spectral-gap method yields a large deviation principle with explicit rate function, Hoeffding-Azuma concentration inequalities, an extension to Markov-chain driven cocycles with closed-form exponent, and a quantitative log-Hölder modulus of continuity for the integrated density of states of one-dimensional random Schrödinger operators with absolutely continuous disorder. The Hölder theory extends to GL(d, ℝ) for the top exponent under spectral simplicity, and to the partial sums Λ<sub>k</sub> = λ<sub>1</sub> + ⋯ + λ<sub>k</sub> under strong k-irreducibility, yielding Hölder continuity of each individual sub-top exponent. A method-optimality proposition shows that β<sub>∗</sub> is the best exponent obtainable from the linear balance of axioms (A1)-(A3) of the spectral-gap method; strict improvement requires either modifying these axioms or adopting a different proof strategy. A lower-bound proposition adapted from Duarte, Klein, and Santos rules out uniform Hölder continuity across M<sub>c</sub>(GL(2, ℝ)).</details> | [2604.24057](https://arxiv.org/abs/2604.24057) |
| 2 | Quantitative Analyticity for Lyapunov Exponents of Random Products of Matrices with Explicit Polydiscs and Cauchy Coefficient Bounds<details><summary>Abstract</summary><br>The top Lyapunov exponent λ<sub>+</sub>(A, p) of a random product of matrices in GL(d, ℝ), d ≥ 2, with simple top spectrum, depends real-analytically on the probability weights p and the matrix coefficients A. We establish a quantitative form of this analyticity through a single Kato perturbation argument on the complexified Markov operator on Hölder functions on projective space, yielding seven main theorems with explicit closed-form constants: (i) an explicit polydisc of holomorphy for p ↦ λ<sub>+</sub>(A, p) in ℂ<sup>N</sup>, giving the quantitative form of the Peres and Bezerra-Sánchez-Tall analyticity theorem; (ii) closed-form Cauchy bounds on its Taylor coefficients; (iii) joint analyticity in the weights p and the matrix entries A, with explicit radii in both; (iv) an extension to Markov-chain driven cocycles, with polydisc radius explicit in the chain spectral gap; (v) explicit polynomial boundary-decay rates as p approaches ∂Δ<sub>N</sub>, conditional on a spectral-gap-decay hypothesis; (vi) extension to GL(d, ℝ) for all d ≥ 2 via the Fubini-Study metric; and (vii) a Grassmannian variant giving quantitative analyticity of the partial sums Λ<sub>k</sub> = λ<sub>1</sub> + ⋯ + λ<sub>k</sub> under strong k-irreducibility, hence of each individual sub-top Lyapunov exponent. The polydisc radius is method-optimal within the Kato class, and a Bernstein-type result shows the Cauchy growth α! · M<sub>∗</sub>/r<sub>∗</sub><sup>&#124;α&#124;</sup> is sharp up to constants. A two-matrix example with numerical values connects the bounds to the Hölder estimates of the companion paper Thiam (Nov. 2025).</details> | [2604.25168](https://arxiv.org/abs/2604.25168) |
| 3 | Mixed Global Dynamics of the Forced Vibro-Impact Oscillator with Coulomb Friction and its Symplectic Structure, KAM Tori, and Persistence<details><summary>Abstract</summary><br>The forced vibro-impact oscillator with Amonton-Coulomb friction and elastic walls was shown by Gendelman et al. (2019) to exhibit a coexistence of Hamiltonian stability islands and dissipative attractors in a single phase space. We provide a complete mathematical analysis of this phenomenon. We prove global well-posedness of the associated Filippov flow and construct a global lift to a piecewise smooth Hamiltonian system on a covering manifold. On the maximal forward-invariant non-sticking set, we show that the time-T stroboscopic map is exact symplectic, within the formalism of symplectic dynamics. We derive a closed-form existence equation for symmetric T-periodic orbits and establish a parameter-dependent saddle-center bifurcation at f<sub>sc</sub>(F, ω, R), correcting a universality claim in prior work. Using Moser's twist theorem, we prove the existence of invariant Cantor families (KAM tori) near elliptic non-sticking periodic orbits, while a Melnikov analysis yields hyperbolic dynamics conjugate to a Bernoulli shift near the associated saddle. We further show that any positive restitution defect or viscous damping destroys the conservative structure: elliptic periodic orbits persist but become asymptotically stable, replacing Hamiltonian islands by a single attracting basin. The approach extends to multi-particle systems with elastic collisions, where a symplectic structure and higher-dimensional KAM tori are obtained. A computer-assisted proof verifies the existence and ellipticity of a non-sticking periodic orbit at a specific parameter point.</details> | [2605.05605](https://arxiv.org/abs/2605.05605) |

Paper 3 is the first, shorter version of [*Global and Mixed Dynamics of Vibro-Impact Systems with Coulomb Friction Through Conservative Structures, KAM Theory, and Dissipative Mechanisms*](https://www.researchgate.net/publication/420168179) (2026). The [programs and data](https://github.com/Abdoulaye2210/Vibro-Impact-Systems-with-Coulomb-Friction) belong to the new version.

## Theses and poster

1. [*On Inventory Control Problems with Learning*](https://search.library.utdallas.edu/permalink/01UT_DALLAS/107at8u/alma9928530668601421), Ph.D. thesis, The University of Texas at Dallas, 2021. Advisors: Alain Bensoussan and Janos Turi.

   <details><summary>Abstract</summary>

   The inventory control problem is the optimal control problem for which a company must decide how much to order for its products to satisfy the demand in each time period. This problem can be modeled by stochastic dynamic programming introduced by Richard E. Bellman. More precisely, we study an optimal control problem in the form of a Bellman equation of decision making under uncertainty and find a policy that shows the optimal behavior. Classical results in this field are focused on the standard discrete-time inventory control problem over an infinite horizon and where the demand distribution is known. The Bellman equation can be written as a functional equation, the solution of which is called the value function, and the optimal state-dependent policy which is quite simple is called the base stock policy. In practice, the assumption of known demand distribution conflicts with many real situations in which the inventory manager (IM) has some doubts about the distribution. In this dissertation, we make novel theoretical and computational contributions to the study of inventory control problems where the distribution of the solution of the underlying infinite-dimensional Bellman equation is not known. We suppose the distribution to depend on an unknown parameter. However, the IM has an initial belief on the unknown parameter which we express by a probability density. This belief function will evolve through the Bayesian process in each time period. We introduce this learning method to study how this affects the inventory policy. First, we begin with a completely general belief function and analyze our problem through the functional Bellman equation resulting from the dynamic programming formulation of the infinite-dimensional inventory problem under consideration. We show, by a transformation, how our problem can be reduced to a linear one in the belief updating. By the monotonicity argument, we show that the value function is now a function that not only depends on the usual current inventory level, but also on the latest belief function. We derive a functional equation for the derivative of the value function with respect to the inventory level, obtain it as the fixed point of the equation directly by an iterative approach, and recover the base stock. Our first contribution is to generalize the classical base stock policy which will now depend on the latest belief function updated from observing the demand realizations. Our second contribution is in applying the developed theory to special cases where we assume the belief function to depend on a finite set of hyperparameters, thus reducing the infinite-dimensional problem to a finite-dimensional one. We characterize the base stock in terms of these hyperparameters and obtain them numerically in some particular cases to support our theoretical findings. We also validate the models considered by numerical simulation. That is, we create demands according to an assumed true distribution, start with an initial belief about the hyperparameters, update them based on the simulated random demands, obtain the sequence of the optimal base stocks in terms of the updated hyperparameters, and then prove that the sequence converges to the true base stock. This process shows how a company could implement our model. Our analysis, therefore, generalizes all related literature in this subject. In the last part of this dissertation, we apply our general theory to the problem of inventory control with demand learning from sales observations. We establish an existence of a state-dependent policy, called a feedback, which is not given by a base stock policy. We prove it is well defined and explore its shape numerically with an example.

   </details>

2. [*A Rigorous Numerical Method for the Proof of Galaktionov-Svirshchevskii's Conjecture*](https://hdl.handle.net/20.500.11794/26595), master's thesis, Université Laval, 2016. Advisor: Jean-Philippe Lessard.

   <details><summary>Abstract / Résumé</summary>

   **English.** The theory of dynamical systems studies phenomena which are evolving in time. More precisely, a dynamical system is given by the following data: a phase space whose points correspond to the possible states of the system under consideration and an evolution law describing the infinitesimal (for continuous time) or one-step (for discrete time) change in the state of the system. The goal of the theory is to understand the long term evolution of the system. In this work, we introduce a new method for solving piecewise linear systems with computer assisted proofs in the context of realistic linear models. After introducing some properties of the theory of ordinary differential equations, we provide a rigorous computational method for finding the periodic solution of Galaktionov-Svirshchevskii's conjecture. We reformulate the problem as an initial value problem, compute periodic solution in the positive domain and deduce the other solution by symmetry. Our result settles one part of the Conjecture 3.2 by Victor A. Galaktionov &amp; Sergey R. Svirshchevskii: Exact Solutions and Invariant Subspaces of Nonlinear Partial Differential Equations in Mechanics and Physics, [Chapman &amp; Hall/CRC, applied mathematics and nonlinear science series, (2007)]. Key words: Galaktionov-Svirshchevskii's conjecture, Interval analysis, Contraction mapping theorem, Radii polynomials.

   **Français.** La théorie des systèmes dynamiques étudie les phénomènes qui évoluent au cours du temps. Plus précisément, un système dynamique est donné par : un espace de phase dont les points correspondent à des états possibles du système étudié et une loi d'évolution décrivant l'infinitésimal (pour le cas continu) pas à pas (pour le cas discret) les changements des états du système. Le but de la théorie est de comprendre l'évolution dans le long terme. Dans ce travail, nous présentons une nouvelle méthode pour la résolution des systèmes linéaires avec preuve assistée par ordinateur dans le cadre de modèles linéaires réalistes. Après une introduction de quelques propriétés de la théorie des équations différentielles ordinaires, on introduit une méthode de calcul rigoureux pour trouver la solution périodique de la conjecture de Galaktionov-Svirshchevskii. On reformule le problème comme un problème à valeur initiale, puis on calcule la solution périodique dans le domaine positif et on déduit l'autre solution par symétrie. Notre résultat énonce une partie de la conjecture 3.2 dans le livre de Victor A. Galaktionov &amp; Sergey R. Svirshchevskii : Exact Solutions and Invariant Subspaces of Nonlinear Partial Differential Equations in Mechanics and Physics, [Chapman &amp; Hall/CRC, applied mathematics and nonlinear science series, (2007)]. Mots clés : Conjecture de Galaktionov-Svirshchevskii, Analyse d'intervalle, Théorème de contraction de Banach, Polynômes de rayons.

   </details>

3. [*Hyperbolic Dynamics and Markov Partitions for Axiom A Diffeomorphisms*](https://doi.org/10.13140/RG.2.2.20037.82400), Postgraduate Diploma dissertation, ICTP, Trieste, 2013. Advisor: Stefano Luzzatto.

   <details><summary>Abstract</summary>

   The theory of dynamical systems studies phenomena that evolve in time. From a purely mathematical viewpoint, a discrete-time dynamical system is given by a topological space M together with a continuous self-map f : M → M, and the central question is to describe the long-term behaviour of the orbits x, f(x), f²(x), … of points x ∈ M. Hyperbolic dynamics is the branch of the theory devoted to systems for which the tangent action of f admits a uniform splitting into contracting and expanding directions. In this setting one can prove an extensive list of theorems describing the structure of the orbits in terms that are at once geometric, topological, and statistical. This essay studies two paradigmatic examples of hyperbolic dynamics, the hyperbolic toral automorphism (Arnold's cat map) and the Smale solenoid attractor, and uses them as the testing ground for the general structure theory of Axiom A diffeomorphisms. After an extensive presentation of the linear theory and the Stable Manifold Theorem, we develop in detail Smale's spectral decomposition, the Anosov closing lemma, and the shadowing lemma. The main result is a complete and rigorous proof of Bowen's theorem on the existence of Markov partitions for basic sets of an Axiom A diffeomorphism: every basic set admits a finite covering by proper rectangles of arbitrarily small diameter satisfying the Markov property. This construction provides a semi-conjugacy between the dynamics on the basic set and a subshift of finite type, and is the gateway to the symbolic methods that pervade modern hyperbolic dynamics. The exposition follows Rufus Bowen's monograph Equilibrium States and the Ergodic Theory of Anosov Diffeomorphisms (Springer Lecture Notes in Mathematics vol. 470, 1975) as its principal reference, together with Robinson's Dynamical Systems: Stability, Symbolic Dynamics and Chaos (CRC Press, 1995) for the solenoid construction. Several proofs are reorganised and supplemented with intermediate lemmas and worked examples in order to make the chain of reasoning accessible to a graduate-level reader.

   </details>

4. [*La Théorie Ergodique des Difféomorphismes d'Anosov*](https://doi.org/10.13140/RG.2.2.26329.28004) (The Ergodic Theory of Anosov Diffeomorphisms), Master II thesis, AIMS Sénégal, 2012. Advisor: Jean-Christophe Yoccoz.

   <details><summary>Abstract / Résumé</summary>

   **English.** Ergodic theory originates in equilibrium statistical mechanics, in the pioneering work of Ludwig Boltzmann on the kinetic theory of gases. It developed throughout the twentieth century in close contact with Lebesgue measure theory and, later, with differentiable dynamics. In parallel, the study of hyperbolic diffeomorphisms was initiated by Dmitri Anosov in the nineteen-sixties, and pursued through the fundamental contributions of Yakov Sinai, Steve Smale, David Ruelle and Rufus Bowen. The present thesis offers a detailed exposition of the deep connection between these two theories, via the symbolic representation of Anosov diffeomorphisms by Markov partitions and the associated thermodynamic formalism. After a preliminary chapter on differential manifolds, measure theory and topological dynamics, we prove the ergodic theorems of von Neumann and Birkhoff with full demonstrations. We then introduce hyperbolic sets, prove the stable manifold theorem, and develop Smale's spectral decomposition together with the Sinai-Bowen theorem on the existence of Markov partitions. Symbolic representation allows us to reduce the ergodic study of an Anosov diffeomorphism to that of a subshift of finite type. The main result, due to Bowen, asserts the existence and uniqueness of an equilibrium state associated with each Hölder potential on a basic set, and identifies this equilibrium state with the unique Gibbs measure. Several extensions are presented: Ruelle's transfer operator, Sinai-Ruelle-Bowen measures, the central limit theorem and large deviations, and the dynamical zeta function.

   **Français.** La théorie ergodique trouve son origine dans la mécanique statistique de l'équilibre, dans les travaux fondateurs de Ludwig Boltzmann sur la cinétique des gaz. Elle s'est développée au vingtième siècle au contact de la théorie de la mesure de Lebesgue, puis de la dynamique différentiable. Parallèlement, l'étude des difféomorphismes hyperboliques fut initiée par Dmitri Anosov dans les années soixante, prolongée par les contributions majeures de Yakov Sinai, Steve Smale, David Ruelle et Rufus Bowen. Le présent mémoire propose une exposition détaillée du lien profond qui unit ces deux théories, à travers la construction de la représentation symbolique d'un difféomorphisme d'Anosov par les partitions de Markov, puis la mise en place du formalisme thermodynamique associé. Après un chapitre de préliminaires consacré aux variétés différentielles, à la théorie de la mesure et à la dynamique topologique, nous établissons les théorèmes ergodiques de von Neumann et de Birkhoff avec démonstrations complètes. Nous introduisons ensuite la notion d'ensemble hyperbolique, démontrons le théorème de la variété stable, puis le théorème de décomposition spectrale de Smale et le théorème de Sinai-Bowen sur l'existence des partitions de Markov. La représentation symbolique nous permet alors de transférer l'étude ergodique d'un difféomorphisme d'Anosov à celle d'un sous-shift de type fini. Le théorème central, dû à Bowen, affirme l'existence et l'unicité d'un état d'équilibre associé à chaque potentiel höldérien sur un ensemble basique, et identifie cet état d'équilibre à l'unique mesure de Gibbs. Plusieurs prolongements sont esquissés : opérateur de transfert de Ruelle, mesures de Sinai-Ruelle-Bowen, théorème central limite et grandes déviations, fonction zêta dynamique.

   </details>

5. [*Résolution Numérique de l'Équation des Ondes : Méthode des Éléments Finis et Schémas en Temps*](https://doi.org/10.13140/RG.2.2.29663.42400) (Numerical Solution of the Wave Equation: Finite Element Method and Time Schemes), mémoire de maîtrise with Ababacar Diop and Mouhamadou Lamine Niang, Université Gaston Berger de Saint-Louis, Sénégal, 2009. Advisor: Abdou Sène.

   <details><summary>Abstract / Résumé</summary>

   **English.** This thesis deals with the numerical solution of the anisotropic wave equation in two dimensions by the finite element method in space, coupled with discretization schemes in time. We first derive the equation from Newton's laws, then recall the tools of functional analysis that are needed (Lebesgue and Sobolev spaces, Poincaré inequalities, Green's formulas, the Lax-Milgram theorem), before we establish the existence and uniqueness of a weak solution and the conservation of energy. The variational formulation of the problem is then projected onto a subspace of continuous P1 finite elements, which leads to a system of second-order ordinary differential equations for the nodal coefficients. The discretization in time rests on two approaches: the centered finite difference scheme of order 2, and the Runge-Kutta method of order 4, applied after reduction to a first-order system. Stability is studied by von Neumann's Fourier analysis, which gives the Courant-Friedrichs-Lewy condition as a necessary and sufficient condition; Lax's theorem then ensures convergence. The whole algorithm is implemented in the free software FreeFem++ and tested on a two-dimensional case with anisotropic propagation coefficients and Dirichlet boundary conditions.

   **Français.** Ce mémoire porte sur la résolution numérique de l'équation des ondes bidimensionnelle anisotrope par la méthode des éléments finis en espace, couplée à des schémas de discrétisation en temps. Nous dérivons d'abord l'équation à partir des lois de Newton, puis rappelons les outils d'analyse fonctionnelle indispensables (espaces de Lebesgue et de Sobolev, inégalités de Poincaré, formules de Green, théorème de Lax-Milgram), avant d'établir l'existence et l'unicité d'une solution faible ainsi que la conservation de l'énergie. La formulation variationnelle du problème est ensuite projetée sur un sous-espace d'éléments finis P1 continus, ce qui conduit à un système d'équations différentielles ordinaires du second ordre portant sur les coefficients nodaux. La discrétisation en temps repose sur deux approches : le schéma aux différences finies centrées d'ordre 2 et la méthode de Runge-Kutta d'ordre 4, appliquée après réduction à un système du premier ordre. La stabilité est étudiée par l'analyse de Fourier de von Neumann, qui fait apparaître la condition de Courant-Friedrichs-Lewy comme condition nécessaire et suffisante ; le théorème de Lax assure alors la convergence. L'ensemble de l'algorithme est implanté dans le logiciel libre FreeFem++ et testé sur un cas bidimensionnel à coefficients de propagation anisotropes avec conditions aux limites de Dirichlet.

   </details>

6. [*Numerical Simulation of a Mechanical System with Reflecting Boundary and Dry Friction*](https://doi.org/10.13140/RG.2.2.12894.40008), poster, School/Workshop on Applicable Theory of Switched Systems, The University of Texas at Dallas, June 2016.

   <details><summary>Abstract</summary>

   We numerically investigate the dynamics of a one-dimensional mechanical system with reflecting boundaries and Coulomb dry friction, known as the "brick in the box" model. The system is governed by Newton's second law with periodic external forcing F₀ cos(ωt) and a velocity-dependent friction term ±f, supplemented by elastic reflection rules at two rigid walls. We develop an event-driven algorithm that handles the three dynamical regimes (ẋ &gt; 0, ẋ &lt; 0, and ẋ = 0) by switching between three closed-form solution branches according to the sign of the velocity and the magnitude of the forcing relative to the friction threshold. A rescaling reduces the four physical parameters (F₀, ω, f, R) to two effective parameters, allowing systematic exploration of the parameter space. Using F₀ as a continuation parameter, we compute bifurcation diagrams by recording the minima and maxima of the periodic part of each trajectory, with 2π-periodicity verified through the infinity-norm error max |x(t) − x(t − 2π)| ≤ 10⁻⁶ over t in [T − 2π, T]. The simulations reveal a rich variety of 2π-periodic responses, including symmetric orbits, symmetry-breaking pitchfork bifurcations, and chattering sequences resembling a bouncing ball at the walls. We also observe grazing phenomena combined with stiction induced by dry friction. No evidence of period doubling, torus bifurcation, or chaos was found in the parameter ranges considered. Future work will address the stability and bifurcation analysis through the monodromy matrix, computed as a product of matrix exponentials along continuous flights and saltation matrices at wall reflections.

   </details>

## Positions and education

| Years | Position or degree | Institution |
|:---|:---|:---|
| since 2025 | Chair, Department of Mathematics | Allen University |
| since 2023 | Assistant Professor of Mathematics | Allen University |
| 2023 | Visiting Assistant Professor. Research on the stochastic DICE model, reinforcement learning and portfolio optimization | North Park University, Chicago |
| 2021 to 2023 | Postdoctoral Research Associate, Applied Mathematics. Research on the stochastic DICE model, reinforcement learning and portfolio optimization | Illinois Institute of Technology, Chicago |
| 2021 | Ph.D. in Mathematics | The University of Texas at Dallas |
| 2016 | Master's degree in Applied Mathematics | Université Laval, Québec |
| 2013 | Postgraduate Diploma in Mathematics | Abdus Salam International Centre for Theoretical Physics (ICTP), Trieste |

## Grants and service

| Years | Grant | Role |
|:---|:---|:---|
| 2026 | NASA MUREP MPLAN prize of $50,000 to Allen University for the proposal *Dose-Rate Dependence in Space Radiation Cancer* | Submitted with Philemon Kirui. Tyrell Carr is now co-principal investigator. |
| 2024 to 2026 | Savannah River Nuclear Solutions Workforce Development Program (University Engagement), Allen University | Co-principal investigator |
| 2024 to 2026 | Allen University STEM Improvement Project, Minority Serving Institution Internship Program, U.S. Department of Energy | Faculty contributor and co-investigator |

**Reviewing.** *Journal of Medical Physics*, since 2023. Review committee of the International Conference on Artificial Intelligence, Computer, Data Sciences and Applications (ACDSA 2027).

**Societies.** American Mathematical Society, Society for Industrial and Applied Mathematics, Mathematical Association of America, American Statistical Association, Institute for Operations Research and the Management Sciences.

## Other programs in this account

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Stochastic-DICE-Model"><img src="images/dice.png" width="400" alt="Temperature above 1900 under two policies"></a>

**[DICE model with uncertain productivity](https://github.com/Abdoulaye2210/Stochastic-DICE-Model)**

The climate-economy model of Nordhaus: optimal policy, social cost of carbon, simulation.

<sub>In the figure: temperature above 1900 under the reference policy and the optimal policy, with fifty simulated paths of each.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Climate-Economics-Epstein-Zin"><img src="images/climate.png" width="400" alt="Simulated temperature with and without abatement"></a>

**[Climate economics with Epstein-Zin utility](https://github.com/Abdoulaye2210/Climate-Economics-Epstein-Zin)**

A stochastic model with seven climate variables, written as a problem of reinforcement learning.

<sub>In the figure: simulated temperature with and without abatement.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Double-Well-Optimal-Control"><img src="images/double-well.png" width="400" alt="The value function and the optimal path"></a>

**[Optimal control in a double well](https://github.com/Abdoulaye2210/Double-Well-Optimal-Control)**

The passage from one stable state to another with the least effort, computed by two methods.

<sub>In the figure: the value function and the optimal path.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/HJB-Upwind-Scheme"><img src="images/upwind.png" width="400" alt="The optimal paths and the paths without control"></a>

**[Upwind scheme for the Hamilton-Jacobi-Bellman equation](https://github.com/Abdoulaye2210/HJB-Upwind-Scheme)**

A monotone scheme in matrix form, with and without noise, tested against an exact solution.

<sub>In the figure: the optimal paths, and the paths without control.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Oscillator-with-Dry-Friction-and-Walls"><img src="images/oscillator.png" width="400" alt="Two motions, each the mirror image of the other"></a>

**[Oscillator with dry friction between two walls](https://github.com/Abdoulaye2210/Oscillator-with-Dry-Friction-and-Walls)**

Exact motion from one event to the next, loss of symmetry and grazing.

<sub>In the figure: two motions, each the mirror image of the other.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Michelson-Equation-Periodic-Solutions"><img src="images/michelson.png" width="400" alt="Sixty orbits of one branch, coloured by their period"></a>

**[Periodic solutions of the Michelson equation](https://github.com/Abdoulaye2210/Michelson-Equation-Periodic-Solutions)**

Fourier series, Newton's method and continuation along a branch of solutions.

<sub>In the figure: sixty orbits of one branch, coloured by their period.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Lorenz-Equilibria-Radii-Polynomials"><img src="images/lorenz-equilibria.png" width="400" alt="The equilibria along the parameter r and the values at which they are proved"></a>

**[Equilibria of the Lorenz equations](https://github.com/Abdoulaye2210/Lorenz-Equilibria-Radii-Polynomials)**

Proofs with radii polynomials and interval arithmetic.

<sub>In the figure: the equilibria along the parameter <i>r</i>, and the seven values of <i>r</i> at which they are proved.</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/FitzHugh-Nagumo-Radii-Polynomials"><img src="images/fitzhugh-nagumo.png" width="400" alt="The phase plane and the three equilibria"></a>

**[Equilibria of the FitzHugh-Nagumo equations](https://github.com/Abdoulaye2210/FitzHugh-Nagumo-Radii-Polynomials)**

Proofs of the equilibria along a branch, with interval arithmetic.

<sub>In the figure: the phase plane, two stable equilibria and the saddle between them.</sub>

</td>
</tr>
<tr></tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdoulaye2210/Statistical-Learning-with-Python"><img src="images/decision-tree.png" width="400" alt="A decision tree on the Iris data"></a>

**[Statistical learning](https://github.com/Abdoulaye2210/Statistical-Learning-with-Python)**

Regression, splines and decision trees programmed from their formulas.

<sub>In the figure: a decision tree on the Iris data.</sub>

</td>
</tr>
</table>

The programs are written in Python and C, some also in MATLAB or Maple. The proofs use ball arithmetic (Arb, through python-flint) and interval arithmetic (MPFR, mpmath and INTLAB).

The programs, the data, the tables and the figures in this account are under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). The README of each repository names the few files by other authors.
