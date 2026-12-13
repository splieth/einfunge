# Einfunge

> Befunge, but the grid is a curved spacetime and the instruction pointer is in free fall.

Einfunge is an esoteric programming language in which

- instructions are black holes,
- the instruction pointer is a test particle that nobody steers,
- a loop is an orbit,
- leaving a loop means escaping to infinity,
- and a program halts by falling into one of its own instructions.

There is no stack and no memory, only the trajectory.

## Is it Turing complete?

Nobody knows yet. Finding out is why Einfunge exists: it asks how little physics is enough to compute. Informed guesses lean towards "no", which would also be a result.

## Can I run it?

Not yet. There is no interpreter. Once there is one, it will need arbitrary-precision arithmetic, and it will still lose your data to chaos eventually.

## Hello World

A Hello World is an orbit that passes the black holes `H`, `e`, `l`, `l`, `o` in that order without falling into any of them. Finding it is left as an exercise for the reader, and for the author.

## Can it run a web server?

A static one, in theory: a periodic orbit that spells out an HTTP response once per lap. Uptime is limited by the number of decimal places in the launch state.

## Error handling

Einfunge has exactly one error, the launch error. Everything else is a valid spacetime. Crashing into a black hole is not an error. It is how programs end, and the hole you hit is your exit code.

## Is this really general relativity?

Yes. Newtonian gravity was considered and found too boring: with two fixed masses it does not even manage chaos.

## Read the spec

Everything serious lives in [SPEC.md](SPEC.md): the idea, the definition of Funge-Spacetime, the open question, a glossary, and real references to real physics papers.

## Status

Early draft. Nothing is normative, nothing is implemented, and at least one conjecture is probably false.
