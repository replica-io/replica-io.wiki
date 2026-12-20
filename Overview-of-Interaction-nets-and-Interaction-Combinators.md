This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/56).

[Interaction nets](https://en.wikipedia.org/wiki/Interaction_nets) is a universal model of computation with a natural graphical representation, as well as a textual representation called [interaction calculus](https://en.wikipedia.org/wiki/Interaction_nets#Interaction_calculus). It basically represents a computational process as net (graph) composed of a finite set of interconnected agents, each of a specific type, and a set of rules defining interaction between agents. Each type of agent has a fixed set of ports, one of which is a _distinguished principal port_. Agent types can be depicted as follows (arrows denote principal ports):

![image](images/Overview-of-Interaction-nets-and-Interaction-Combinators/1.png)

Ports can be either connected pairwise (including ports of the same agent) or remain free. This restriction requires explicit duplication and erasure (the _linearity_ property). The free ports of a net constitute its external interface. A net can look like this:

![image](images/Overview-of-Interaction-nets-and-Interaction-Combinators/2.png)

![image](images/Overview-of-Interaction-nets-and-Interaction-Combinators/3.png)

The notion of interaction between agents is expressed as rewriting (reduction) of the net by means of interaction rules. The interactions rules define substitution for pairs of agents. Only agents connected by their principal ports (_active pairs_) are allowed to interact (the _locality_ property), and interaction rules must be unambiguous (the _no ambiguity_ property). This ensures that "rules can only apply to disjoint pairs of agents and cannot interfere with each other". Interaction rules can be depicted as follows:

![image](images/Overview-of-Interaction-nets-and-Interaction-Combinators/4.png)

The locality, no ambiguity, and linearity properties together ensure [_strong confluence_](https://en.wikipedia.org/wiki/Confluence_(abstract_rewriting)#Strong_confluence) (a.k.a. the one-step diamond property):

![image](images/Overview-of-Interaction-nets-and-Interaction-Combinators/5.png)

This makes interaction nets a _deterministic and asynchronous_ model of computation: "interactions are purely local" and "the relative order of reductions is completely irrelevant".

An interaction net that has an interface with a single principle port is called a _tree_. Interaction trees can be treated as an _agent-like abstraction_ when composing larger nets.

Interaction nets are Turing-complete and, therefore, can represent non-terminating computations: infinite computations as well as deadlocks. Deadlocks can be prevented by applying a certain typing discipline (with a distinction between input and output types of ports) and restricting how nets and interaction rules are constructed.

[Interaction combinators](https://en.wikipedia.org/wiki/Interaction_nets#Interaction_combinators) is a simple universal interaction system: any other interaction system can be simulated with interaction combinators. There are only tree types of agents: _constructor_, _duplicator_, and _eraser_. The rules for interaction combinators are of two kinds: _commutation_ and _annihilation_, which are shown to be _fundamental laws of computation_ in interaction nets.

There are also extensions to interaction nets that allow representing non-deterministic computations. For example, in [INAMB](https://www.researchgate.net/publication/220369522), agents can have multiple principal ports, and there is a distinguished agent `amb` representing ambiguous choice. However, there are certain limitations in that approach, e.g. [fair](https://en.wikipedia.org/wiki/Unbounded_nondeterminism#Fairness) merge cannot be implemented in INAMB.

_Note: pictures and quotes are taken from: [Lafont, Yves (1990). "Interaction nets". - POPL '90. ACM.](https://doi.org/10.1145%2F96709.96718)_

## Key points

The most interesting and relevant points from this exploration:

- **Computation as local graph rewriting**: a computation can be represented as a graph of connected components that is both the program and its state, and evolves only by rewriting pairs of directly connected components, with no global state or control.
- **Single point of interaction**: each component can be acted upon only through one designated port, and two components interact only when connected through those ports; a component therefore never takes part in more than one interaction at a time.
- **Determinism without ordering**: if concurrent steps never overlap, and there is at most one way to perform each of them, then they can happen in any order or in parallel and still yield the same result; computation is asynchronous, yet deterministic by construction.
- **Explicit duplication and erasure**: if every connection links exactly two ports, nothing can be implicitly shared, copied, or dropped; duplicating and discarding become operations visible in the structure of the computation.
- **Unconnected ports as the interface**: the ports left unconnected in a graph of components form its external interface; a graph exposing a single interacting port can itself be treated as a component, which makes composition uniform at every level.
- **Deadlock freedom by construction**: deadlocks can be ruled out by typing ports as inputs or outputs and restricting how components and interaction rules are composed.
- **Tiny universal basis**: three kinds of components (constructor, duplicator, and eraser) and two kinds of interaction rules (commutation and annihilation) are enough to simulate any other system of this kind, which suggests they capture fundamental laws of computation.
- **Nondeterminism as a deliberate extension**: where determinism is built into the model, ambiguous choice has to be added explicitly, e.g., by letting a component interact through any of several ports; even then, a fair merge of inputs may remain inexpressible.
