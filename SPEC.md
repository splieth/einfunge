# Einfunge

Draft specification. Very early, more notes than spec.

- Author: Matthias Splieth
- Date: 2026-12-13
- Status: rough first draft. Expect gaps and TODOs.

## 1. Introduction

Befunge puts a program on a two-dimensional grid and lets an instruction pointer walk across it. Funge-98 generalises the grid to any number of dimensions and calls it Funge-Space [1]. In all of these languages space is a flat lattice of integer cells, and the pointer moves in straight lines.

Einfunge throws the lattice away. The program is a curved spacetime. Instructions are black holes, and the mass of an instruction decides how strongly it bends the space around it. The instruction pointer (IP) is a test particle in free fall. Nobody steers it. It executes whatever it passes closely enough.

What follows from that:

- a loop is a bound orbit
- leaving a loop means escaping to infinity
- the program halts when the IP falls into a black hole
- there is no stack, the trajectory is the only memory

The spacetime is the Majumdar–Papapetrou solution [2, 3]: any number of charged black holes whose electric repulsion exactly cancels their gravity, so they stay where you put them. In general relativity masses cannot simply be nailed down, so without this balance the instructions would drift.

### 1.1 Why

One question: how little physics is enough to compute?

As a question about the language: is Einfunge Turing complete? As a question about physics: can it be undecidable whether a particle ends up in a black hole, even if its starting state is known exactly?

What is known, roughly:

- Small dynamical systems can be Turing complete. Moore built examples in 1990 [4]. Those systems are designed for the purpose, though.
- A particle between two fixed black holes moves chaotically, while the same setup in Newtonian gravity is integrable [5]. So relativity brings chaos. Whether it also brings computation, I do not know, and I have not found an answer yet.

Chaos alone is not enough: a chaotic system shuffles information, and a computer has to process it.

TODO: proper literature search. Billiards? Ray tracing? Fluids?

### 1.2 Why a language

Because it turns the question into something that can be built. Every program that reads a digit, branches or counts is a step towards a proof. Every program that cannot be built is a hint why not. An interpreter would make it possible to just try things.

Either answer is interesting:

- If yes, prediction in general relativity can fail in principle, not only for lack of precision. Next question: how many black holes does it take?
- If no, there is a ceiling on what gravity alone can compute. Next question: where is it, and what is missing?

Also, it is a programming language in which a loop is an orbit. Reason enough.

### 1.3 Open points

- The space needs a name. It is not Funge-Space. Working title: Funge-Spacetime.
- Output is probably the sequence of executed instructions. Input has to go somewhere in the launch state.
- What exactly counts as "passing closely enough"?
- The instruction set.
- How does a trajectory remember anything? Idea: read the digits of a real number as a stack and look at the orbit only where it crosses a fixed line (Poincaré section).

## 2. The idea

### 2.1 Programs

A program is a finite set of instructions plus a launch energy for the IP. Each instruction has a position, a mass and a symbol:

```math
P = \bigl( \{ (x_i, M_i, c_i) : i = 1, \dots, k \},\; E \bigr)
```

- $x_i$: position, rational coordinates
- $M_i$: mass, a positive rational
- $c_i$: instruction symbol
- $E$: launch energy of the IP, a positive rational

All numbers are rational, so every program has a finite description.

The IP starts at the origin heading in the $+x$ direction, as in Funge-98.

TODO:

- What if an instruction sits at the origin?
- What if the launch energy is too low for the starting point?
- If the start is fixed, where does the input go?

Sections 2.2 and following are not written yet.

## References (incomplete)

1. C. Pressey, *Funge-98 Final Specification*, Cat's Eye Technologies, 1998. <https://codeberg.org/catseye/Funge-98/src/branch/master/doc/funge98.markdown>
2. S. D. Majumdar, "A class of exact solutions of Einstein's field equations", Phys. Rev. 72, 390 (1947).
3. A. Papapetrou, "A static solution of the equations of the gravitational field for an arbitrary charge-distribution", Proc. R. Irish Acad. A 51, 191 (1947).
4. C. Moore, "Unpredictability and undecidability in dynamical systems", Phys. Rev. Lett. 64, 2354–2357 (1990).
5. G. Contopoulos, "Periodic orbits and chaos around two black holes", Proc. R. Soc. Lond. A 431, 183–202 (1990).
