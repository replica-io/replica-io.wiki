This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/88).

A concurrent system, possibly running in parallel or distributed across machines, is _deterministic_ if it exhibits exactly one behavior for each input. Behavior here is more than just output. For nondeterministic components, relating inputs to outputs alone is not compositional: two components with the same input–output relation can behave differently once connected together (the [Brock–Ackerman anomaly](https://doi.org/10.1007/3-540-10699-5_102)). A useful notion of behavior therefore covers the ordering, and possibly the timing, of all events, not just final results.

Determinism is a property of a _model_, not of a concrete realization. Whether a system is deterministic depends on what one counts as its state, inputs and behavior. A Turing machine is deterministic, but no real computer is, once timing is part of the behavior. Likewise, in a geo-distributed database the relative order of queries arriving at distant sites is not even well-defined; assigning each query a timestamp on entry makes the inputs a well-defined set, and the database can then be deterministic with respect to them, as in [Spanner](https://en.wikipedia.org/wiki/Spanner_(database)).

The core idea of deterministic concurrency with logical time as a _coordination model_ is fixing the order of events by _logical time_ and declared dependencies, and leaving everything else to the scheduler. Any schedule that respects that order yields the same behavior, so parallel and distributed execution comes without giving up determinism. Nondeterminism is then admitted only where the application explicitly asks for it, and the system can be tested in the ordinary way, by checking its response to input vectors against known-good results.

The approach is exemplified by the reactors model<sup><a href="#note-1">1</a></sup> and the [Lingua Franca](https://www.lf-lang.org/) (LF) coordination language. LF is polyglot: it specifies the coordination structure of a program, while the actual computation is written in a target language (C, C++, Python, TypeScript or Rust) and embedded verbatim. The compiler generates target code and links it with a runtime that enforces the coordination. Each program has both a textual and a diagrammatic view, e.g.:

<img width="847" height="278" alt="Image" src="images/Overview-of-deterministic-concurrency-with-logical-time/1.png" />

<details>
<summary>LF code</summary>

```
target C;

reactor RandomSource {
    input another:bool;
    output out:bool;
    logical action prompt(2 secs);
    reaction(startup) -> prompt {=
        schedule(prompt, rnd_time());
    =}
    reaction(prompt) -> out, prompt {=
        printf("Hit Return!");
        SET(out, true);
    =}
    reaction(another) -> prompt {=
        schedule(prompt, rnd_time());
    =}
}

reactor GetUserInput {
    preamble {=
        void* read(void* rspns) {
            while(1) {
                ... wait for Return key ...
                schedule(rspns, 0);
            }
        }
    =}
    state prompt_time:time(0);
    input prompt:bool;
    output another:bool;
    physical action rspns;
    reaction(startup) -> rspns {=
        pthread_create(..., &read, rspns);
    =}
    reaction(rspns) -> another {=
        if (self->prompt_time == 0LL) {
            printf("YOU CHEATED!\n");
        } else {
            int t = (get_logical_time() -
                self->prompt_time) /
                MSEC(1);
            printf("Time in ms: %d\n", t);
            self->prompt_time = 0LL;
        }
        SET(another, true);
    =}
    reaction(prompt) {=
        self->prompt_time =
            get_physical_time();
    =}
}

main reactor ReflexGame {
    p = new RandomSource();
    g = new GetUserInput();
    p.out -> g.prompt;
    g.another -> p.another;
}
```

</details>

**Hewitt-style actors.** In the classic [actor model](https://en.wikipedia.org/wiki/Actor_model), concurrent objects communicate by send-and-forget messaging, and the order in which an actor's handlers are invoked is left unspecified. Even assuming reliable in-order delivery on each channel and mutually exclusive handlers, determinism is fragile: merely forwarding a message through a "no-op" relay actor can introduce a race. The intended order is simply not stated by the program. Workarounds within the model are unsatisfactory. Blocking on a future until a reply arrives forfeits the asynchrony that send-and-forget is meant to provide, while hard-coding the order into the receiving actor makes it much more restrictive and fragile, since the order is baked in regardless of what senders intend. Testing suffers too: under nondeterminism, the set of known-good results can be too vast to enumerate. A related, easily overlooked source of nondeterminism is state representing the "most recent" message or reading, whose value depends on timing.

**Coordination for determinism.** Enforcing an intended order across a distributed system requires some coordination, and several established models provide it:

- [Kahn process networks](https://en.wikipedia.org/wiki/Kahn_process_networks) use blocking reads on input streams and are deterministic regardless of timing. However, a blocking read cannot observe the absence of a message, so guarding conditions for blocking reads tend to be replicated throughout the network.
- [Dataflow](https://en.wikipedia.org/wiki/Dataflow_programming) models with _firing rules_, preconditions on the available inputs for an actor to fire, have a similar issue: firing conditions need to be shared across the network.
- [Synchronous-reactive](https://en.wikipedia.org/wiki/Synchronous_programming_language) (SR) models let all components react, conceptually simultaneously and instantaneously, at each tick of a global logical clock. Determinism follows from a fixed-point semantics, and the global clock adds a notion of time. They can be distributed as "physically asynchronous, logically synchronous" systems.
- [Discrete-event](https://en.wikipedia.org/wiki/Discrete-event_simulation) (DE) models generalize SR with a quantitative measure of time between ticks: every message carries a tag from a totally ordered set, and messages are processed in tag order. Traditionally used for simulation, DE can also serve as an execution model.

These models tend to require centralized control, make modular design difficult (blocking and conditions don't compose well), or introduce a single point of failure.

**Reactors.** Reactors combine ideas from these models while keeping much of the actor style. A reactor is a deterministic stateful actor composed of _reactions_, event handlers that may also produce events. An event pairs a value with a _tag_, its logical time. State is private to a reactor, and a reaction has exclusive access to it while executing. Reactors don't refer to their peers directly; they communicate only through named, typed ports. This indirection allows composition by wiring and a containment hierarchy of composite reactors, with a closed (i.e. port-less) main reactor at the root.

Within a tag, reactions execute in dependency order: a reaction that may produce an event runs before any reaction it may trigger. Reactions of the same reactor additionally run in the order of their definition. These constraints are sufficient: any schedule satisfying them is deterministic. They induce an _acyclic_ dependency graph over reactions (not reactors, which may well be wired with feedback loops).

Dependencies are declared, not inferred, and are conservative. A reaction declares every port it may write to, even if it only sometimes does, so downstream reactions may wait unnecessarily. Exact dependencies would be undecidable, since reads and writes can be data-dependent. The benefit is that the coordination is independent of the target language, whose code stays a black box to the LF compiler. Soundness is still guaranteed: reaction code using an undeclared port fails to compile in the target language, so declared dependencies always cover the actual ones.

Events enter through _actions_. A logical action is scheduled from within a reaction, at a logical time relative to the current tag. A physical action is scheduled from outside, e.g. from a callback or an interrupt, and tagged from a reading of the physical clock. LF also offers timers, delays, startup and shutdown triggers, and deadlines, which bound the physical time by which a reaction must start (and provide a fault handler for when it doesn't). Program structure could, in principle, change at run time through mutations, and reactors can have modes of operation, i.e. mutually exclusive sub-behaviors; in both cases, changes take effect between tags.

Overall, the reactor model cleanly separates the structure of coordination from computation: what happens when, and in which order, is stated in the coordination layer and enforced by the runtime, independently of the code inside reactions.

**Logical time.** Tags follow a _superdense_ model of time: a tag is a pair $(t, n)$ of a metric time $t$ and a microstep $n$, ordered lexicographically. Events with tags $(t, n)$ and $(t, m)$ for $n \ne m$ are not simultaneous, which is what makes it possible to schedule an event "with zero delay" without ambiguity: it lands at the next microstep $(t, n + 1)$. A port carries at most one event per tag, and absence is definitive: if an input is absent at some tag during a reaction, no event with that tag or an earlier one will appear on it later. Outputs carry the tag of the triggering input, i.e. they are logically simultaneous with it, as in SR models.

Logical time is related to physical time only at well-defined synchronization points: at startup and when interacting with the physical world. By default, logical time never passes ahead of physical time: the runtime waits for physical time to catch up before advancing logical time, a constraint that can be relaxed with further analysis. Tags assigned to physical actions, as well as outcomes of nondeterministic choices in target code such as random seeds, count as inputs. Given them, a run is reproducible, much like a DE simulation driven by a seed and a timestamped input trace.

There are always at least two timelines, logical and physical, and distribution multiplies the physical ones. Logical time need not be single either: several logical timelines can coexist and be coordinated only where they interact. Examples are mode-local time in modal reactors (which is suspended or reset on mode transitions); _enclaves_, groups of reactors within one process that advance logical time independently, so that e.g. a long-running reaction in one enclave doesn't hold back others and their deadlines; and _federates_, the same idea across processes or machines.

Once timestamps fix the order of inputs, deterministic processing yields the same results wherever it happens. This is the familiar principle behind [state machine replication](https://en.wikipedia.org/wiki/State_machine_replication), seen from a different angle.

**Semantics.** Determinism can be shown formally using the semantics of DE systems. A _signal_ is a partial function $s : T \rightharpoonup V$ from tags ($T = \mathbb{N} \times \mathbb{N}$) to values, undefined for the tags that carry no event, and a program's behavior is the set of all its signals. A reactor with $N$ input and $M$ output ports is modeled as a function on tuples of signals

$$F : (T \rightharpoonup V)^N \to (T \rightharpoonup V)^M,$$

with nondeterministic choices in target code and tags of physical actions treated as inputs. (It is reactors, not reactions, that are modeled as functions: a reaction may overwrite an output written earlier at the same tag, but only the final value is visible downstream.)

Signals form a generalized [ultrametric space](https://en.wikipedia.org/wiki/Ultrametric_space), in which the distance $d(s_1, s_2)$ between two tuples of signals is the tag set of their longest common prefix, ordered by reverse inclusion. A reactor is causal, i.e. no output depends on an input with a later tag, so the common prefix of its outputs is at least that of its inputs, $d(F(s_1), F(s_2)) \le d(s_1, s_2)$; that is, the reactor function is [contracting](https://en.wikipedia.org/wiki/Contraction_mapping).

The whole program with $P$ signals in total is then modeled by a single [endofunction](https://en.wikipedia.org/wiki/Endomorphism) over all signals
 
$$G : (T \rightharpoonup V)^P \to (T \rightharpoonup V)^P,$$
 
whose fixed point is the program's behavior. The argument proceeds in three steps:
 
- _Normal form_: reactor functions composed along the connections, possibly in cycles.
- _Feedback form_: all reactor functions put in parallel as $G$, with outputs fed back to inputs. $G$ is contracting, but not strictly, because of possible same-tag paths from inputs to outputs.
- _Unrolled form_: $G$ applied to its own outputs $K$ times. Because the reaction graph is acyclic (every cycle among reactions contains a delay of at least one microstep), $K$ no larger than the number of reactions suffices to remove all such paths, so $G^K$ is strictly contracting. Its unique fixed point is then also the unique fixed point of $G$, hence the program has exactly one behavior.

<img width="1125" height="501" alt="Image" src="images/Overview-of-deterministic-concurrency-with-logical-time/2.png" />

A constructive generalization of the [Banach fixed-point theorem](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) gives an operational semantics that coincides with the denotational one. Zeno behaviors, where one part of the program advances only by microsteps while others move on, are excluded by assumption, since detecting them is undecidable. Any dynamic restructuring takes effect between tags, so a program with it is a sequence of deterministic programs. Determinism thus follows from structural constraints on the program, not from any discipline expected of the code inside reactions.

**Parallel and distributed execution.** The reaction dependency graph defines a partial order at each tag, and the runtime can transparently execute independent reactions in parallel. Logical delays may help break dependencies within a tag, so e.g. the stages of a pipeline separated by delays could run in parallel, each on a different item.

For distribution across federates, the challenge is to preserve tag order without a central event queue. Classic distributed DE simulation techniques, based on null messages or rollback, are ill-suited to real deployments: they make every node a single point of failure, and real side effects cannot be rolled back. LF instead offers two coordination schemes:

- _Centralized coordination_: a runtime infrastructure (RTI) grants each federate permission to advance its tag. No clock synchronization is needed, but the RTI is a potential bottleneck and single point of failure.
- _Decentralized coordination_ ([Ptides](https://ptolemy.berkeley.edu/publications/papers/07/RTAS/), also at the core of [Spanner](https://en.wikipedia.org/wiki/Spanner_(database))): a federate processes an event once its physical clock passes the event's tag plus bounds on clock synchronization error, network latency and execution time. By then, all earlier-tagged messages must have arrived. The decision is local and needs no extra coordination messages. The bounds are explicit, so a latency budget translates into hardware requirements, and violations are detectable as out-of-order tags, triggering fault handling.

The price of determinism here is latency. If that is too high, tags can be reassigned at the receiver from its local clock. Nondeterminism is then confined to cross-machine messages, chosen by the designer rather than forced by the framework. A given run remains reproducible from the assigned tags, although testing now has to cover the space of possible tag assignments.

Making such assumptions explicit and quantified exposes the classic trade-off of the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem). Centralized coordination keeps consistency at the cost of availability. With decentralized coordination, the waiting threshold is a knob: waiting longer favors consistency, waiting less favors availability; once the assumed bounds are actually exceeded, consistency is given up, detectably. The CAL theorem<sup><a href="#note-2">2</a></sup> generalizes CAP by quantifying the trade-off between inconsistency, unavailability and (apparent) latency, with a network partition as the special case of unbounded latency.

The approach, as it stands, apparently assumes only benign faults, such as violated timing bounds, which are detected and handled. A participant with [Byzantine](https://en.wikipedia.org/wiki/Byzantine_fault) behavior could assign arbitrary tags or send conflicting messages to different peers, undermining the tag order itself. Moreover, decentralized coordination relies on timing bounds for consistency, whereas Byzantine fault-tolerant protocols typically rely on such bounds only for liveness. Carrying the approach over to that setting would require agreeing on the tags themselves, which the reactor work doesn't seem to address.

_Note: pictures and code snippets are taken from: [Lohstroh, M., Menard, C., Bateni, S. and Lee, E. A. (2021) Toward a Lingua Franca for Deterministic Concurrent Systems. ACM Transactions on Embedded Computing Systems, 20(4), Article 36.](https://doi.org/10.1145/3448128)_

## Notes

1. <a id="note-1"></a>Lohstroh, M., Menard, C., Bateni, S. and Lee, E. A. (2021) [Toward a Lingua Franca for Deterministic Concurrent Systems](https://doi.org/10.1145/3448128). ACM Transactions on Embedded Computing Systems, 20(4), Article 36.
2. <a id="note-2"></a>Lee, E. A., Bateni, S., Lin, S., Lohstroh, M. and Menard, C. (2021) [Quantifying and Generalizing the CAP Theorem](https://arxiv.org/abs/2109.07771). arXiv:2109.07771.

## Key points

The most interesting and relevant points from this exploration:

- **Determinism is a property of the model**: whether a system is deterministic depends on what counts as its state, inputs, and behavior, not on its physical realization. With a suitable choice, even a geo-distributed system can be deterministic.
- **State the intended order, leave the rest open**: if a program expresses exactly the order that matters, through logical time and declared dependencies, every schedule respecting it yields the same behavior. Parallel and distributed execution then doesn't cost determinism, and nondeterminism appears only where explicitly asked for.
- **Behavior includes ordering**: nondeterministic components with the same input–output relation can behave differently once composed, so a compositional notion of behavior has to cover the order of events, not just the results.
- **Nondeterminism captured at the boundary**: arrival times of external events and outcomes of random choices can be recorded as inputs on entry to the system. Everything inside is then a deterministic function of them, so any run can be reproduced.
- **Coordination separate from computation**: components interact only through ports, and each event handler declares which ports it uses. Together with logical time, these declarations let the runtime enforce the right order of execution, treating the code inside the handlers as opaque. A handler has to declare even the ports it uses only sometimes; this may cause unnecessary waiting, but never an incorrect order.
- **Definitive absence**: processing events in logical time order makes it possible to know that a message is absent at a given time, not merely late. Components can then react to absence deterministically, which blocking reads on streams don't allow.
- **Many logical timelines**: logical time need not be global; parts of a system can advance along their own timelines, coordinated only where they interact, so slow work in one part doesn't hold back the others.
- **Ordering by waiting instead of messaging**: given bounds on clock error, latency, and execution time, a node can decide locally, as in Ptides, when it is safe to process a timestamped event, with no extra coordination messages. Because the bounds are explicit, their violation is detectable as an event arriving out of order.
- **Consistency vs. availability as a matter of degree**: how long a node waits for possibly delayed events before proceeding turns the CAP trade-off into a quantitative one between inconsistency, unavailability, and latency, where a partition is just unbounded latency.
- **Timing for safety vs. for liveness**: ordering events by timing bounds makes consistency depend on timing assumptions, whereas BFT protocols typically rely on them only for liveness. Under Byzantine faults, the timestamps themselves would need agreement.
