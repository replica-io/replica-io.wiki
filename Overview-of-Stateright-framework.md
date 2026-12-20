This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/21).

[Stateright](https://github.com/stateright/stateright) is an experimental Rust library that combines an embedded [explicit-state model checker](https://en.wikipedia.org/wiki/Model_checking) with an [actor](https://en.wikipedia.org/wiki/Actor_model) framework and a minimal runtime.<sup><a href="#note-1">1</a></sup> It targets the nondeterminism that makes distributed systems hard to get right: concurrent events, an unreliable network that reorders, loses, and redelivers messages, crashing nodes, firing timers, and random choices. Its checker systematically explores every way these can interleave within given bounds, enumerating concrete states deduplicated by hash.

Among related approaches, randomized fault-injection testing such as [Jepsen](https://jepsen.io/) exercises real binaries as a black box, in any language, but samples only a random subset of behaviors. Model checkers such as TLC for [TLA+](https://lamport.azurewebsites.net/tla/tla.html) are exhaustive within bounds, but work on a specification of the design separate from the actual implementation. Machine-checked proofs, as in [IronFleet](https://doi.org/10.1145/2815400.2815428), cover all behaviors, but at the cost of heavy expertise and effort. Stateright, too, is exhaustive within bounds, but it explores the implementation itself (precedent: [VeriSoft](https://doi.org/10.1145/263699.263717) and [CMC](https://www.microsoft.com/en-us/research/publication/cmc-a-pragmatic-approach-to-model-checking-real-code/) similarly model-checked real code). The same codebase is both checked and deployed, with no separate specification that could drift from the real code, and the checker doubles as an extra stress test. The price is that checking is white-box: the checker is embedded in the code, and the code, written in Rust, must be shaped for it.

## Models, properties, and checking

A system **model** consists of initial states, a function listing the actions enabled in a state (the preconditions), and a next-state function giving each action's effect. (Splitting enablement from effect is assumed to be cheaper than a TLA+-style monolithic next-state relation.) States must be hashable for deduplication, and actions are enumerated in a deterministic order, so runs are reproducible.

Model **properties** come in three kinds:

- An *always* property is an [invariant](https://en.wikipedia.org/wiki/Invariant_(computer_science)) (a [safety property](https://en.wikipedia.org/wiki/Safety_property)); its counterexample is a path to a bad state.
- A *sometimes* property asserts reachability; its example is a path to a good state. Sometimes properties guard against vacuous success, since a model that does nothing satisfies every invariant.
- An *eventually* property expresses [liveness](https://en.wikipedia.org/wiki/Liveness); its support is experimental (see below).

Examples and counterexamples alike are reported as replayable paths, called *discoveries*. They can serve as unit-test assertions, e.g., requiring that all properties hold or that a specific discovery is found (such as a known counterexample path pinned as a regression test).

Different **search strategies** trade memory, parallelism, and trace quality:

- BFS finds shortest traces (when single-threaded) but is memory-hungry.
- DFS needs far less memory and runs multi-threaded.
- Random simulation repeats random walks to terminal states, reaching deep states in spaces that are too large to explore exhaustively.
- On-demand search computes states only as requested, mainly for interactive use.

**Bounding** keeps the explored space finite: a boundary predicate on states (e.g., a cap on logical clocks or client operations), plus maximum depth, target state count, and timeout. **Symmetry reduction** explores only one canonical representative per class of equivalent states, e.g., states differing only by a permutation of node IDs; the representative can be supplied by the user or derived via a rewrite plan. Finally, the **Explorer** web UI lets one step through the state space, jump between discoveries, and view executions as sequence diagrams, effectively enabling time-travel debugging.

## Actors as models: making nondeterminism explicit

An **actor** is local state plus handlers for start, message receipt, timeout, and random choice. It handles one event at a time and responds deterministically, based only on its own local state. Handlers are synchronous and nonblocking, and they **return effects as data** instead of performing them: sending a message, setting or cancelling a timer, requesting a random choice, or saving durable state. Effects are applied only after the handler returns. A handler is thus essentially a step function from a state and an event to a new state and a list of effects. The same handler code can be driven by the checker or by a runtime.

This requires **every input and output to be visible** to the framework, for model checking and simulation: no hidden I/O, clocks, or threads allowed inside handlers. In return, each decision of the environment becomes an explicit action the checker can choose and systematically explore: deliver, drop, or duplicate a message; fire a timer; pick a random outcome; crash or restart an actor (with a bounded number of crashes, and durable state surviving a restart). Timers carry no real time, though: any activated timer may fire at any point. For a random choice, every listed outcome is explored. At each such decision point, the checker follows one outcome, then backtracks to try the next; [clone-on-write](https://en.wikipedia.org/wiki/Copy-on-write) state keeps branching cheap, since only state that a handler actually changes is copied.

**Network semantics** are pluggable: ordered per flow or unordered, duplicating or not, lossy or not. Fewer assumptions cover richer behavior; more assumptions shrink the state space. Message loss, for instance, looks like unbounded delay unless properties need to inspect messages in flight, so explicit message loss can often be disabled to produce fewer states while preserving the same observable behavior. A provided ordered reliable link adapter, based on the perfect-link abstraction, lets a protocol be written against a stronger channel abstraction while still being checked over a weaker network.

The same actors can **run outside the checker** on a simple runtime exchanging JSON messages over UDP. This runtime, though, is of proof-of-concept quality.

## Checking consistency against a reference

Instead of hand-written invariants, correctness of a concurrent object can be stated as a sequential (i.e., non-concurrent) **reference implementation**: an executable specification given by a function applying an operation to the reference state, as well as the operation and return types. Reusable ones exist for some common objects, e.g., a register and a stack.

The model records a **history** from client traffic, with requests as invocations and responses as returns, kept as auxiliary state in the model (a [history variable](https://lamport.azurewebsites.net/tla/auxiliary/auxiliary.html) in Lamport's sense). Each client acts as a thread issuing a bounded number of operations. A **consistency tester** can then search the history for a total order that is valid against the reference. For [linearizability](https://en.wikipedia.org/wiki/Linearizability), that order must respect the real-time order of non-overlapping operations; for [sequential consistency](https://en.wikipedia.org/wiki/Sequential_consistency), only each client's own order (one global total order, still, but with no real-time constraint across clients).

A single *always* property, stating that such an order exists, covers a whole consistency model. It is paired with *sometimes* properties for non-vacuity, e.g., showing that reads can return written values.

## Trade-offs and limits

**Compared with TLA+/TLC**, sharing code between model and implementation removes the risk of spec-vs-code drift, and Rust brings its rich library ecosystem and data structures (e.g., it allows using a bit vector in place of a set). Stateright's checker is also claimed to be faster, with the speedup growing with the state space. On the other hand, Rust is lower-level and more verbose, so implementation detail can potentially inflate the state space. Unlike the current version of Stateright, TLA+ can abstract freely (sets, quantifiers), check [refinement](https://en.wikipedia.org/wiki/Refinement_(computing)) between levels of abstraction, express full temporal logic, and support machine-checked proofs (TLAPS).

**Compared with Jepsen**, Stateright can explore the state space exhaustively within bounds rather than sampling it randomly, but it is white-box rather than black-box. The two complement each other: Jepsen can exercise the real environment (OS, clocks, disks) at realistic scale over long runs.

Further limits:

- **Bounds:** only small configurations are feasible, as the state count grows steeply with each added node or client, so bugs needing larger configurations can be missed (the small-scope hypothesis is the bet). There is no [partial-order reduction](https://en.wikipedia.org/wiki/Partial_order_reduction); though dynamic partial-order reduction (DPOR) is mentioned as future work.
- **Liveness** checking is incomplete: cycles in the state graph are not distinguished from DAG joins, so violations on cycles can be missed.
- **Fault model:** only crash/recovery and network faults are currently supported. [Byzantine faults](https://en.wikipedia.org/wiki/Byzantine_fault) are not built in; a faulty node can only be hand-written as a dedicated actor.
- **Code shape:** code must fit the actor shape, with synchronous, nonblocking handlers and no async/await, so multi-step workflows are written as explicit state machines.
- **Runtime:** the actor runtime (JSON over UDP) is a proof of concept, not a production-grade execution environment.

## Notes

1. <a id="note-1"></a>Stateright [repository](https://github.com/stateright/stateright), [book](https://www.stateright.rs/) ("Building Distributed Systems With Stateright"), [API docs](https://docs.rs/stateright/), and [DSRG talk slides](https://www.stateright.rs/2021-03-30) (2021).

## Key points

The most interesting and relevant points from this exploration:

- **Model-checking the implementation itself**: exhaustive exploration, within bounds, can be applied directly to the code that gets deployed, so there is no separate specification for it to drift from; the price is that the code must be shaped for checking.
- **Effects as data**: protocol logic can be a pure step function from a state and an event to a new state and a list of requested effects (sending a message, setting a timer, persisting state). Since it performs no effects itself, the same code can be driven by either a model checker or a real runtime.
- **Environment as explicit choices**: if protocol code has no hidden I/O, clocks, or threads, all nondeterminism (message delivery, timers, crashes, randomness) comes down to discrete choices made outside of it, which a checker can systematically enumerate.
- **Timeouts without time**: a model can leave out clocks and durations by letting any active timer fire at any point, so what is verified doesn't depend on timing assumptions.
- **Loss as unbounded delay**: to the nodes, a lost message is indistinguishable from one that is delayed forever, so message loss often needs no explicit modeling, which shrinks the state space without losing behavior the nodes could observe.
- **Communication guarantees as a layer**: a protocol can be written against a reliable, ordered channel, with an adapter implementing that channel over a lossy, reordering network; the protocol stays simple, yet the composition can still be checked under the weaker network assumptions.
- **Sequential reference as specification**: the correctness of a replicated object can be stated as a simple sequential implementation plus a consistency model such as linearizability. A check then only has to record the operations clients issue and the responses they get, and find an order allowed by the consistency model in which the sequential implementation would give the same responses. This works the same for any concrete protocol, without invariants specific to it.
- **Guarding against vacuous success**: a system that does nothing satisfies every invariant, so safety properties should be paired with reachability properties asserting that desired states can actually occur.
- **Executions as replayable artifacts**: a checker can report both counterexamples and examples of desired behavior as concrete paths to step through interactively or pin as regression tests, bringing model checking close to ordinary testing and debugging.
