# Einfunge

Draft specification. Section 1 is drafted, section 2 is notes, the rest is not written yet.

- Author: Matthias Splieth
- Date: 2026-12-14
- Status: early draft. Nothing in this document is normative yet.

## 1. Introduction

### 1.1 Background

Befunge-93 placed programs on a two-dimensional grid and let an instruction pointer travel across it. Funge-98 generalised the grid to any number of dimensions and called it Funge-Space [1]. Every language in the family shares one assumption: space is a flat lattice of integer cells, and the instruction pointer crosses it in straight lines, one cell per tick.

Einfunge drops that assumption. An Einfunge program is a curved spacetime. Its instructions are black holes, and the mass of an instruction decides how strongly it bends the space around it. The instruction pointer is a test particle in free fall. Nothing steers it: it follows the geometry and executes whatever it passes closely enough. There is no stack or other storage, so the trajectory is the only memory.

The spacetime is a known one, the Majumdar–Papapetrou solution of the Einstein–Maxwell equations [2, 3], which describes any number of extremal black holes at rest [4]. The motion of the instruction pointer is ordinary geodesic motion in that solution.

### 1.2 Motivation

Einfunge exists to make one question concrete: how little physics is enough to compute?

For the language, that question reads: **is Einfunge Turing complete?** In physical terms, a positive answer means that there is a finite configuration of static extremal black holes, given by rational numbers, for which no algorithm decides whether a test particle launched from a given rational state ever crosses a horizon.

### 1.3 Related work

**Computation in dynamical systems.** Moore showed that low-dimensional dynamical systems can simulate Turing machines. A generalized shift, which is equivalent to a Turing machine, can be realised as a piecewise linear map of the plane and embedded in a smooth flow with three degrees of freedom, for instance a particle moving in a three-dimensional potential [5, 6]. Such systems are unpredictable in a stronger sense than chaotic ones: long-term questions stay unanswerable even when the initial state is known exactly [5]. In these constructions the map or the potential is designed to fit the computation.

**Mechanical and optical computers.** The billiard-ball model of Fredkin and Toffoli computes with elastic collisions between balls and fixed mirrors [7]. Reif, Tygar and Yoshida proved that ray tracing is undecidable for some three-dimensional optical systems built from reflective surfaces given by rational quadratic equations or refractive surfaces given by rational linear equations [8]. Miranda and Ramos showed that a single particle on a fixed two-dimensional billiard table can simulate a universal Turing machine [20]. They note that billiards arise as limits of smooth Hamiltonian systems with steep confining potentials, and they relate their result to collision-chain limits in celestial mechanics. These are the closest precedents for Einfunge: one particle, a fixed and finite system, and in [8] rational data. The difference lies in the hardware. Mirrors, lenses and billiard walls are hard surfaces that can be shaped and placed at will. An Einfunge program has only point masses, and its potential is a sum of $1/r$ terms.

**Fluids.** Tao showed that a particle in a suitably chosen smooth potential can reproduce a large class of other dynamical systems [9]. Cardona, Miranda, Peralta-Salas and Presas constructed a Turing complete stationary Euler flow on a Riemannian three-sphere and obtained fluid particle paths with undecidable behaviour [10]. That work answers a question attributed to Moore, whether hydrodynamics can compute, and is motivated by Tao's programme, which relates universal computation in fluid equations to the blow-up problem for Navier–Stokes [10, 11]. Here too the flow field is constructed for the purpose, and in [10] so is the metric of the sphere.

**Chaos among black holes.** With two fixed centres, Newtonian gravity is integrable. The relativistic counterpart, geodesic motion around two Majumdar–Papapetrou black holes, is chaotic [12]. Dettmann, Frankel and Cornish found fractal boundaries between the sets of initial states that end in each hole, for two and for three holes [13]. Yurtsever traced the chaos of light rays to a geometric source by reducing the problem to geodesic motion on a negatively curved surface [14]. Cornish proposed symbolic codings of orbits as coordinate-independent descriptors of chaos in general relativity [15]. The itinerary of an Einfunge program is such a coding. These results establish chaos but say nothing about computation.

**Computation in general relativity.** Hogarth [16] and Etesi and Németi [17] studied spacetimes in which an observer can receive, within finite proper time, the outcome of a computation that runs forever. Smith argued that the Newtonian N-body problem with point masses cannot be simulated by a Turing machine, and that it can once relativistic effects are included [18]. These works concern an upper bound: whether gravitating systems can do more than a Turing machine. Einfunge asks for the lower bound in the simplest setting: whether geodesic motion among static black holes can do as much.

**Gap.** To the author's knowledge, no result decides whether geodesic motion among finitely many Majumdar–Papapetrou black holes is computationally universal.

### 1.4 Relevance

The question concerns a kind of unpredictability that is set by logic and not by measurement error, computing power or quantum effects [5]. Its setting is minimal: one particle, a static spacetime and a handful of masses, described by finitely many rational numbers. And relativity is already known to make the two-centre problem chaotic [12], so it is natural to ask whether it also makes it compute.

Either answer opens further questions.

If the answer is yes:

- **Minimality.** How many black holes does a universal program need, and do planar programs suffice? This is the counterpart of the search for the smallest universal Turing machine.
- **Robustness.** Does universality survive perturbation, such as non-extremal charge, back-reaction of the particle, or noise? Robust simulation of Turing machines is possible with designed analytic maps and flows [19]. Whether a rigid physical family allows it is a separate question.
- **Further undecidable properties.** Which other questions about orbits become undecidable, for instance escape or periodicity? For Euler flows, undecidable periodicity has been shown [11].
- **Transfer.** Does the result carry over to the Newtonian N-body problem? Its Turing completeness is listed as an open problem in [21]. From the side of the upper bound it has been studied in [18].

If the answer is no:

- **Ceiling.** Which class of formal languages do itineraries form?
- **Obstruction.** What prevents universality? One candidate is that the potential $U$ is harmonic and cannot be shaped freely. A second is uniform hyperbolicity: the reduction of the light-ray problem to a negatively curved surface [14] points to chaos with a fixed stretching direction, which shuffles information without processing it. A third is capture: the black holes act as attractors, and trajectories that wander long enough tend to end in one of them [12, 13]. A fourth is arithmetic: the launch states that never halt may form a set that rational points have no reason to hit. Section 5 states the second and the fourth point more precisely.
- **Threshold.** Which ingredient is missing: rotation, moving masses, a charged particle? The answer would locate the threshold of universality in gravitational dynamics.
- **A positive theorem.** A no comes with an algorithm that decides capture, which is a statement about geodesics in its own right.

### 1.5 Contribution

A language turns the question into a construction task. Einfunge contributes three things:

1. **A formalisation.** "Can gravity compute?" is not well posed until input, output and halting are fixed. Einfunge fixes them: input is a rational point of the Funge-Section, output is the itinerary, halting is capture, and all program data are rational.
2. **Graded partial results.** Computational power can be established from below, step by step: first programs whose itineraries realise finite automata, then counters, then Turing machines. Every program that does something recognisable is a building block for a proof, and every building block that resists construction points to an obstruction.
3. **An instrument.** An interpreter makes it cheap to search for configurations and to collect evidence in either direction.

Einfunge is also a programming language in which a loop is an orbit, which the author considers reason enough.

### 1.6 Structure of this document

This document is the beginning of a specification. Section 2 describes the idea. Section 3 names and defines the space. Section 4 lists what the design gains. Section 5 states the open question as a conjecture. Section 6 is the glossary. The instruction set, input and output encodings, and the source file format are left to later parts. So are extensions that leave pure geodesic motion, such as an input instruction that gives the IP a momentum kick during flight.

## 2. The idea

| Funge-98 | Einfunge |
|---|---|
| cell holding an instruction | black hole carrying an instruction symbol |
| Funge-Space, an integer lattice | Funge-Spacetime, a curved manifold |
| IP position and delta | position and momentum of a test particle |
| straight-line motion | geodesic motion |
| loop | bound orbit |
| leaving a loop | escape |
| wrapping (Lahey-Space) | energy bound |
| `@` and `q` | falling through an event horizon |
| stack | none, the trajectory is the only memory |

### 2.1 Programs

```math
P = \bigl( \{ (x_i, M_i, c_i) : i = 1, \dots, k \},\; E \bigr)
```

- $x_i$: position, rational coordinates
- $M_i$: mass, a positive rational
- $c_i$: instruction symbol
- $E$: launch energy of the IP, a positive rational
- all numbers are rational, so every program has a finite description
- input: the launch point on the Funge-Section (3.4), i.e. two rationals, $y$ on the launch line $x = 0$ and $p_y$
- default input is $(0, 0)$: start at the origin heading $+x$, as in Funge-98
- $p_x$ can't be chosen, it follows from $E$ and is usually irrational
- a launch is valid if the launch point isn't an instruction position and $U^2 (U^2 E^2 - 1) > p_y^2$ holds there
- otherwise: launch error, the only error a program can produce
- planar launch (3.3) only for now, non-planar comes later

### 2.2 Execution

- the IP follows a geodesic of the spacetime the instructions create
- if its closest approach to an instruction lies within that instruction's execution radius, the instruction is executed
- execution order is the IP's proper time
- there's no delta to set and there are no direction instructions. Position, velocity and the surrounding masses decide where the IP goes
- TODO execution radius: scale with mass? It has to lie outside the capture zone, or executing would always mean halting. For an isolated mass $M$, everything closer than $M$ is captured

### 2.3 Halting

- the program halts when the IP falls through the horizon of an instruction
- which instruction captured it tells you how the program ended, like an exit code
- the IP can also escape to infinity, which needs $E \ge 1$ (3.3)
- in every other case the program runs forever
- the IP reaches the horizon in finite proper time, but a distant observer never sees it arrive, so halting is defined on the IP's clock

### 2.4 Memory

- no stack, no storage. The machine state is the position and momentum of the IP, so anything a program remembers has to be in the trajectory
- instructions don't compute on data. Executing one appends its symbol to the itinerary
- output is the itinerary, input is the launch point (2.1)
- whether that's enough for Turing completeness is the open question of section 5

### 2.5 Open points

- execution radius (2.2)
- instruction set: what should a symbol mean if all it does is show up in the itinerary?
- launch and section for non-planar programs
- input and output encodings, source file format
- extensions beyond pure geodesic motion, e.g. an input instruction that kicks the IP during flight

Sections 3 and following are not written yet.

## References

1. C. Pressey, *Funge-98 Final Specification*, Cat's Eye Technologies, 1998. <https://codeberg.org/catseye/Funge-98/src/branch/master/doc/funge98.markdown>
2. S. D. Majumdar, "A class of exact solutions of Einstein's field equations", Phys. Rev. 72, 390 (1947).
3. A. Papapetrou, "A static solution of the equations of the gravitational field for an arbitrary charge-distribution", Proc. R. Irish Acad. A 51, 191 (1947).
4. J. B. Hartle and S. W. Hawking, "Solutions of the Einstein-Maxwell equations with many black holes", Commun. Math. Phys. 26, 87 (1972).
5. C. Moore, "Unpredictability and undecidability in dynamical systems", Phys. Rev. Lett. 64, 2354–2357 (1990).
6. C. Moore, "Generalized shifts: unpredictability and undecidability in dynamical systems", Nonlinearity 4, 199–230 (1991).
7. E. Fredkin and T. Toffoli, "Conservative logic", Int. J. Theor. Phys. 21, 219–253 (1982).
8. J. H. Reif, J. D. Tygar and A. Yoshida, "Computability and complexity of ray tracing", Discrete Comput. Geom. 11, 265–288 (1994).
9. T. Tao, "On the universality of potential well dynamics", Dyn. Partial Differ. Equ. 14, 219–238 (2017). arXiv:1707.02389.
10. R. Cardona, E. Miranda, D. Peralta-Salas and F. Presas, "Constructing Turing complete Euler flows in dimension 3", Proc. Natl. Acad. Sci. USA 118 (19), e2026818118 (2021). arXiv:2012.12828.
11. R. Cardona, E. Miranda and D. Peralta-Salas, "Looking at Euler flows through a contact mirror: Universality and undecidability", Proceedings of the 8th European Congress of Mathematics, EMS Press, 367–393. DOI 10.4171/8ECM/31, arXiv:2107.09471.
12. G. Contopoulos, "Periodic orbits and chaos around two black holes", Proc. R. Soc. Lond. A 431, 183–202 (1990).
13. C. P. Dettmann, N. E. Frankel and N. J. Cornish, "Fractal basins and chaotic trajectories in multi-black-hole spacetimes", Phys. Rev. D 50, R618 (1994). arXiv:gr-qc/9402027.
14. U. Yurtsever, "Geometry of chaos in the two-center problem in general relativity", Phys. Rev. D 52, 3176–3183 (1995). arXiv:gr-qc/9412031.
15. N. J. Cornish, "Fractals and symbolic dynamics as invariant descriptors of chaos in general relativity", Proceedings of the Eighth Marcel Grossmann Meeting (1997). arXiv:gr-qc/9709036.
16. M. L. Hogarth, "Does general relativity allow an observer to view an eternity in a finite time?", Found. Phys. Lett. 5, 173–181 (1992).
17. G. Etesi and I. Németi, "Non-Turing computations via Malament-Hogarth space-times", Int. J. Theor. Phys. 41, 341–370 (2002). arXiv:gr-qc/0104023.
18. W. D. Smith, "Church's thesis meets the N-body problem", Appl. Math. Comput. 178, 154–183 (2006).
19. D. S. Graça, M. L. Campagnolo and J. Buescu, "Robust simulations of Turing machines with analytic maps and flows", Lecture Notes in Computer Science 3526, 169–179 (2005).
20. E. Miranda and I. Ramos, "Two-dimensional billiards are Turing complete", arXiv:2512.19156 (2025). First circulated as "Classical billiards can compute". Published in Proc. Natl. Acad. Sci. USA (2026).
21. R. Cardona, E. Miranda and D. Peralta-Salas, "Towards a fluid computer", arXiv:2405.20999 (2024).

