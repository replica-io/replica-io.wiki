This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/96).

Rules-based programming is a style for code whose behavior is inherently nondeterministic. Instead of an algorithm that progresses from start to finish, behavior is described by a set of small *rules*, each pairing a condition (a predicate on the module's state) with an action; the execution order emerges from how the state evolves, not from control flow. It targets so-called DCFT modules (distributed, concurrent, fault-tolerant): code that coordinates distributed resources (e.g., replicating data, propagating membership changes, coordinating parallel workers, recovering from crashes) while hiding distribution, concurrency, and faults behind a simple, fault-free API. Often, a single coordinator drives a number of subordinate servers; in symmetric protocols (e.g., consensus), every node runs such a module. The core idea is a clean split between the deterministic parts (actions) and the nondeterministic ones (events): *events only update state, and rules fire on state predicates*. Only such modules are written this way; the rest of the code stays ordinary sequential code.

The approach was discovered bottom-up rather than designed upfront.<sup><a href="#note-1">1</a></sup> In the corresponding paper's case study, [RAMCloud](https://github.com/PlatformLab/RAMCloud) (a low-latency in-memory storage system), the code of every such module kept splitting under concurrency and fault handling until it took this shape; then the rules-based approach was adopted deliberately, with supporting infrastructure. The account was mostly an experience report, without formal treatment.

## Why sequential code breaks down

The foremost source of difficulty is concurrency. Typically, many requests are in flight at once, and distributed nodes progress at different rates, so there is no single global sequence to write down; the code tends to split into fragments that run relatively independently. Faults split it even further: they "undo" completed work, and different faults may require different amounts to be redone, sometimes in the middle of recovering from other faults. So there can be no start-to-finish algorithm, only relatively independent steps that each make incremental progress.

Sequential code imposes strict ordering. The [program counter](https://en.wikipedia.org/wiki/Program_counter) and the call stack implicitly record progress and fix the ordering of steps, often beyond what real dependencies require, and such ordering is hard to interrupt, resume, or rewind. Real constraints between steps do exist, but they are mostly partial. Exceptions do not help either: they assume nesting, but faults may occur outside the current call chain.

Threads are no good remedy. A full-fledged thread per concurrent activity is too costly at scale, and it addresses only concurrency, not the splitting induced by faults; staged pipelines (as in [SEDA](https://en.wikipedia.org/wiki/Staged_event-driven_architecture)) add too much latency for ultra-low-latency use cases. Usually there is little parallel computation to exploit anyway, as such code mostly waits on a few outstanding requests, and even lightweight threads would need to re-check for faults after every resumption.<sup><a href="#note-2">2</a></sup> In this light, a deadlock may serve as a canary for an over-constrained execution order. The general lesson: the execution order should be highly unconstrained, unless real dependencies demand specific ordering. Imposed order is hidden coupling, and it surfaces as deadlocks and brittle error paths.

## The model: rules, events, goals

A rules-based module is described by three kinds of elements:

- **Rules.** A rule pairs a condition, a predicate on the module's state, with an action. Actions modify state or start external operations; they do not block, and outside events cannot interfere with an action once it has started. Nondeterminism thus shows up only between actions, in the form of events. Anything that would block or be exposed to faults has to be split across rules; e.g., starting a request and handling its completion would become separate rules. Each rule is thus a small, basic step.
- **Events.** An event is an occurrence outside the module's control, such as a request completing or failing, a server failing or joining, or new data arriving. Event handlers only update state; they never trigger actions directly.
- **Goals.** A goal is also a predicate on state. The engine repeatedly picks a rule whose condition holds and runs its action until the goal is reached; events can knock the module out of its goal, and rule execution resumes. Goals resemble [invariants](https://en.wikipedia.org/wiki/Invariant_(mathematics)#Invariants_in_computer_science), but whereas invariants must always hold, goals stay unmet during much of the operation: they say where the module is heading.

Failure recovery thus becomes a reset: a failure handler resets the affected state, and the normal rules redo the work. No separate recovery path is needed, as long as steps are safely repeatable.

To make sure that every state is covered, rules can be written as nested if/else statements with unconditional else branches, so that exactly one action runs per pass and every state is considered explicitly; an empty branch then means waiting for an event. Ordering rules in code by the normal flow may help to keep the intended progression readable.

## Asynchronous requests as state

Since rule actions cannot block, remote requests have to be asynchronous, and their completion has to come back as a state update. Each request can be implemented as an object that sends the request upon creation and exposes completion as pollable state, from which results or failure are fetched later; this is essentially a pollable [future](https://en.wikipedia.org/wiki/Futures_and_promises). The same object offers a blocking wait for sequential code outside the module. Pending request objects are part of the module state, and rule conditions can simply test them for completion. Completion callbacks, in contrast, would need to synchronize with the rules.

Request–response calls (RPCs) also fit better than raw messages: the RPC layer pairs each response with its request and handles many error modes below the module, e.g., by reconnecting and retrying, or by redirecting a request when the target no longer holds the data, so that many calls might fail only on bad arguments. Reporting completion as state is what makes asynchrony compose with rules; the same applies to local work offloaded to worker threads (see below).

## Rules vs event-driven state machines

The rules-based approach is a special case of an [event-driven state machine](https://en.wikipedia.org/wiki/Event-driven_finite-state_machine), the common alternative approach, which is often employed in practice. The difference is subtle: a typical state machine determines actions directly from the event and the current state, (event, state) → action, whereas rules take two steps, event → state update → action. Since the current state usually matters more than how it was reached (or could, even should, be shaped so), structuring code around state is often cleaner: one event may need many actions, and one action may follow from many events, so transitions triggered by events rather than just state tend to duplicate each other.<sup><a href="#note-2">2</a></sup>

In other words, this is level-triggered rather than edge-triggered behavior (the same pattern as in reconciliation loops): the code reacts to the gap between the current and the desired state, not to each of the changes that caused it. Merged or reordered events thus matter less, since the state reflects their cumulative sum.

## Structuring and running rules

A few abstractions help make the rules-based approach practical:

- **Tasks.** A task bundles state with a set of rules and a goal, and serves as the unit of modularity. It resembles a [monitor](https://en.wikipedia.org/wiki/Monitor_(synchronization)): whereas a monitor bundles state with synchronized operations, a task bundles state with rules and events, toward a goal. All rules of a task are kept close together in one place.
- **Pools.** A pool is a simple scheduler over tasks that evaluates rules only for tasks with unmet goals. Tasks deactivate on reaching their goal and reactivate when events invalidate it.
- **Threads.** With each pool running in a single thread, no locks are needed inside it, and rules may freely read and modify other tasks' state; different modules can run in parallel. Concurrency comes from in-flight requests, not from the module's own code, and external events synchronize with the engine via a lock. Heavy local work can be offloaded to worker threads that report completion as state, just like requests; though a worker touching module state has to synchronize with the engine.
- **Polling vs sleeping.** Polling, i.e., re-evaluating rule conditions in a busy loop, pays off when requests complete within microseconds; otherwise, the engine should sleep. To allow sleeping, a task may be simply deactivated whenever none of its rules fire and reactivated on an event, so each event has to be associated with a task to wake. A reached goal is then just one case of nothing to do.

## Some related ideas

- **Verification.** [TLA+](https://en.wikipedia.org/wiki/TLA%2B) and [model checking](https://en.wikipedia.org/wiki/Model_checking) likewise describe systems by actions as guarded state transitions, which makes them a natural fit for verifying rules-based code (cf. [#61](Overview-of-Quint-and-TLA-Plus)). TLA+ specifies but does not implement, so rules-based programming could narrow the gap between specification and code.
- **Concurrency models.** [Actors](https://en.wikipedia.org/wiki/Actor_model) (cf. [#73](Overview-of-Actor-model)) usually behave as event-driven state machines but could follow the rules-based approach internally, possibly with asynchronous RPCs rather than raw messages. The same goes for [CSP](https://en.wikipedia.org/wiki/Communicating_sequential_processes)-style processes and DSLs for state machines, such as [P](https://github.com/p-org/P) (cf. [#66](Overview-of-P-programming-language)).
- **Reactive programming.** [Reactive programming](https://en.wikipedia.org/wiki/Reactive_programming) also recomputes on change, spreadsheet-like; rule actions, however, are *effectful* steps, not derived values.<sup><a href="#note-2">2</a></sup>

## Costs and limits

- **Comprehension.** Global behavior can be hard to visualize from a set of rules, which is, to a large extent, inherent to nondeterminism; ordering rules in code according to the normal flow may partly mitigate this.
- **Debugging.** There is no stack context to inspect, so debugging would rely on dumping state when goals stay unmet and on extensive logging. Threads, however, too, lose the same context once faults interrupt them.<sup><a href="#note-2">2</a></sup>
- **Adoption.** It may be hard to tell when to switch the approach: the default tendency is to write sequential code first, which then breaks up gradually under corner cases. The switch requires a mental shift away from monolithic algorithms; once it is made, the rules tend to follow more naturally.
- **Scope.** This is not a whole-system architecture: asynchronous nondeterministic code is harder to write, so it should probably stay confined to the small parts where it is necessary.
- **Open issues.** [Livelocks](https://en.wikipedia.org/wiki/Deadlock_(computer_science)#Livelock), [fairness](https://en.wikipedia.org/wiki/Starvation_(computer_science)), interference between rules, and verification were not addressed in the report:<sup><a href="#note-1">1</a></sup> which of the enabled rules fires is implicit in code order, correctness rests on inspection and testing without a link to specifications, and atomicity rests on a single thread per pool.

## Notes

1. <a id="note-1"></a>R. Stutsman, C. Lee, J. Ousterhout, [Experience with Rules-Based Programming for Distributed, Concurrent, Fault-Tolerant Code](https://www.usenix.org/conference/atc15/technical-session/presentation/stutsman), USENIX ATC 2015.
2. <a id="note-2"></a>R. Stutsman, C. Lee, J. Ousterhout, [talk slides](https://files.usenix.org/s3fs-public/conference/protected-files/atc15_slides_stutsman.pdf), USENIX ATC 2015.

## Key points

The most interesting and relevant points from this exploration:

- **Imposed order is hidden coupling**: sequential code fixes the order of steps beyond what real dependencies require, and that excess surfaces as deadlocks and brittle error paths; order should stay unconstrained unless a dependency demands it.
- **Rules instead of an algorithm**: with many requests in flight and faults undoing completed work, there is no single sequence to write down. Behavior can instead be described as a set of small independent steps, each enabled by a predicate on the state, with the execution order emerging from how the state evolves.
- **React to state, not to events**: events only update the state, and the state alone determines what to do next. Code then responds to what remains to be done rather than to each individual change, so merged or reordered events matter less.
- **Nondeterminism only between steps**: if steps never block and nothing can interfere with a step once it has started, each is plain deterministic code; anything that has to wait is split into separate steps.
- **Goals as state predicates**: unlike an invariant, which must always hold, a goal states where the system is heading. Events may invalidate it at any time, and steps then run until it holds again.
- **Recovery as state reset**: a failure handler can simply reset the affected state and let the normal rules redo the lost work; if steps are safely repeatable, no separate recovery path is needed.
- **Asynchronous completion as state**: a pending operation can be kept as an object in the state, its completion tested like any other condition, whereas callbacks would need to synchronize with the rest of the logic.
- **Concurrency without parallelism**: coordination code mostly waits on outstanding requests, so its concurrency comes from those requests rather than from its own execution; it can run in a single thread, without internal locking.
- **Code shaped like a specification**: guarded state transitions are also how TLA+ and model checkers describe systems, so writing code this way could narrow the gap between specification and implementation.
