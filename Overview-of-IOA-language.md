This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/58).

[IOA](https://groups.csail.mit.edu/tds/ioa/) is a formal programming language for describing _reactive_ _asynchronous_ concurrent systems in the [I/O automaton model](https://en.wikipedia.org/wiki/Input/output_automaton). 

### I/O automaton model

Distributed algorithms and systems in I/O automaton model are represented as a non-deterministic labelled [transition systems](https://en.wikipedia.org/wiki/Transition_system), which can be composed from a set of compatible I/O automata. Each constituent I/O automaton is itself a non-deterministic labelled transition system that models a component of the system interacting with other components and/or the environment.

An I/O automaton represents a simple state machine with named transitions called actions. The actions are classified into three disjoint sets: _input_, _output_, and _internal_ actions. Input and output actions are collectively referred to as _external_ actions, which represent the external interface of the automaton for communication with its environment. Input actions are not controlled by the automaton but its environment; therefore, automaton must always be ready to handle any of its input actions, i.e. the automaton must be _input enabled_ in any state. On the other hand, internal and output actions are fully controlled by the automaton and called _locally controlled actions_. An automaton with no input actions is called _closed_ automaton.

An I/O automaton is defined with the following parts:
 - _signature_ — the automaton's input, output, and internal actions;
 - _states_ — the set of states that automaton can be in (may be infinite);
 - _initial (start) states_ — the subset of states that the automaton can start its executions with (can be used to encode some input information);
 - _transitions_ — the set of state transitions associated with actions, i.e. a relation between a current state, an action, and a successive state;
 - _tasks_ — the partitioning of locally controlled actions (used for defining fairness conditions).

If in the transition relation there is a transition in the current state for a given action then the action is said to be _enabled_ in the current state. Note that the state transition relation can represent a non-deterministic state machine, i.e. there may be more than a single possible successive state for a pair of current state and action. One can assign probability distributions to possible successive states and thus define _probabilistic_ I/O automata.

An _execution_ of an I/O automaton is a sequence of atomic state transitions according to the automaton's state transition relation, starting from an initial state. Enabled actions are executed in _non-deterministic (unpredictable) order_, one action at a time. An execution where all of the automaton's tasks get turns infinitely often is called a _fair_ execution. A sequence of external actions corresponding to an automaton's execution is called a _trace_ and represents automaton's external behavior. Traces corresponding to fair executions are called _fair_ traces.

Compatible I/O automata can be composed together using the shared-action composition operation, which respects the trace semantics of constituent automata in combination. The composition works by identifying matching output and input actions, so that identified actions are executed together; state of individual automata remains disjoined in composition, i.e. there is no state sharing between automata in composition. There may be logically infinite number of automata in composition, which allows modeling _dynamic creation_ of components by pretending that all possible components are there from the beginning.

In order to be composed together, I/O automate must be _compatible_. Compatible automata must have disjoined sets of internal actions and disjoined sets of output actions. The latter condition ensures that any action is controlled by at most one automaton. Moreover, input actions identified with output actions are hidden from the environment of the composition.

As means of abstraction, there is the hiding operation, which reclassifies selected output action into internal actions, thus removing them from the external interface of the automaton.

A typical description of a distributed system in the I/O automaton model is a composition of I/O automata representing processes and message channels, where process automata are connected with and communicate through the channel automata.

Properties of I/O automata can be stated as _state invariants_, _trace properties_, and _simulation relations_ between different automata. A _state invariants_ is a simple predicate over automaton's state that must remain true in any execution of the automaton. A _trace property_ is a property describing external behavior of an automaton, which can be expressed with a [temporal logic](https://en.wikipedia.org/wiki/Linear_temporal_logic) formula, that must hold for any possible trace of the automaton. Trace properties of compatible automata can be composed together, and a composition of the automata agrees with the resulting combined trace property.

A _simulation relation_ from one automaton into another is a relation between the states of the automata such that any possible execution of the former automaton corresponds to some execution of the latter, respecting the trace semantics. The simulation relation allows reasoning about complex systems as a hierarchy of automata at different levels of abstraction and moving down the hierarchy through successive [refinement](https://en.wikipedia.org/wiki/Refinement_(computing)) given simulation relations between system descriptions at different levels of abstraction.

### IOA language

IOA is a formal language for describing I/O automata described in the paper ["Using I/O Automata for Developing Distributed Systems"](https://groups.csail.mit.edu/tds/papers/Lynch/ioa-leavens.pdf). It is based on _precondition-effect (guarded-command) style_ of pseudo-code commonly used for describing I/O automata in literature. IOA was designed for proving correctness of specifications as well as for generating executable code. IOA specifications can be executed in a simulator; whereas interfaces to theorem-proving tools allow formal reasoning about correctness. IOA also allows generating actual code from specifications. 

IOA is a statically typed language based on axiomatic mathematical, set-theoretic data types. It supports [parametric polymorphism](https://en.wikipedia.org/wiki/Parametric_polymorphism) and user-defined abstract [algebraic data types](https://en.wikipedia.org/wiki/Algebraic_data_type) using [Larch Shared Language (LSL)](https://en.wikipedia.org/wiki/Larch_family) notation. 

I/O automaton definitions in IOA consist of _signature, state, and transition definitions_; it can also include user-defined types. Automaton definitions can be parameterized with value and type parameters. Signature definitions specify automaton's input, output, and internal actions, which can be parameterized with variable or constant value parameters as well as _constrained_ with `where` clauses expressed in [predicate logic](https://en.wikipedia.org/w/index.php?title=Predicate_logic&redirect=no). State definitions specify state variables and their initial values using assignment with _nondeterministic choice_ and/or _constraint predicates_.

The main part of automaton definition in IOA is transition definitions. Each transition definition specifies the action, _preconditions_, and _effects_. Transition preconditions are specified _predicates on the current state_ using `where` clauses expressed in predicate logic. They can include _non-deterministic parameters_ expressed with `choose` clauses, which resemble existential quantification. Transition effects that describe changes in automaton state can be expressed _both in declarative and simplified imperative style_, which supports assignment, conditional, and simple bounded loop statements. Enabled transitions are executed atomically in non-deterministic order; there is no explicit control structure for ordering execution of actions.

IOA provides notation for describing parallel composition of automata and hiding of actions. It also allows stating state invariants and simulation relations.

### Key points

The most interesting and relevant points from this exploration:

- **No ordering by default**: a component is a set of atomic state transitions, each guarded by a precondition on the component's state, and any enabled one may happen next. There is no control flow between transitions, so any required order has to be expressed through state.
- **Composition by shared actions**: components share no state and interact by performing an action together, as a single atomic step that is an output of one and an input of others. The result of composition is again a component of the same kind.
- **Clear control over actions**: each action is controlled by at most one component, which alone decides when it happens. Others can neither refuse nor delay it, so a component has to accept any input in any state; restrictions on what may arrive are assumptions about its environment, not a part of the component.
- **Communication medium as a component**: message channels are modeled in the same way as processes, so delay, loss, or reordering is specified explicitly rather than built into the interaction primitive.
- **Dynamic creation without a special construct**: a composition may be infinite, so components created at run time can be modeled as if they had all existed from the beginning, inactive until engaged.
- **Fairness separate from behavior**: transitions define only what may happen; what must eventually get a turn is specified separately, by grouping the actions a component controls into tasks.
- **Behavior as externally visible traces**: what characterizes a component is the sequences of external actions it can produce, regardless of its internal steps. Composition respects these traces, so properties of the whole can be derived from properties of its parts.
- **Refinement within a single model**: a system can be described at several levels of abstraction in the same terms; a relation between the states of adjacent levels shows that the more detailed one exhibits only behavior allowed by the more abstract one.
- **One language from proof to code**: the same language is designed to serve formal proofs, simulation, and generation of executable code, which keeps the implementation tied to the specification.
