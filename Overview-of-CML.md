This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/90).

[Concurrent ML](https://en.wikipedia.org/wiki/Concurrent_ML) (CML)<sup><a href="#note-1">1</a></sup> extends [Standard ML](https://en.wikipedia.org/wiki/Standard_ML) with lightweight threads and typed channels for synchronous, rendezvous-style message passing in the tradition of [CSP](https://en.wikipedia.org/wiki/Communicating_sequential_processes) (cf. [#72](Overview-of-process-calculi)). It treats concurrency as a program-structuring paradigm rather than a means of parallel speedup: interactive and distributed systems are naturally concurrent, and their sequential implementations end up simulating concurrency with event loops and callbacks.

The key idea of CML is _higher-order concurrency_: synchronous operations, i.e. potentially blocking ones that complete only by synchronizing with another thread or with the environment (I/O readiness, the clock), become first-class values called _events_. This resolves the conflict between abstraction and selective communication, and makes choice (select) and cancellation compose like ordinary combinators. The design has been adopted, for instance, by OCaml's [`Event`](https://ocaml.org/manual/latest/api/Event.html) module and Racket's [synchronizable events](https://docs.racket-lang.org/reference/sync.html); Go's [`select`](https://go.dev/ref/spec#Select_statements), by contrast, stems from a parallel CSP lineage and remains a built-in statement rather than a first-class value.

## Abstraction vs. Selective Communication

_Selective communication_ lets a thread wait on several communications at once and commit to exactly one of them, which is necessary for interacting with multiple partners. In its generalized (symmetric) form, as in Go's `select`, the alternatives may include both inputs and outputs. Input-only selection falls short even for something as simple as a buffered channel, whose server thread must simultaneously offer to accept a new message and to deliver the oldest one.

Selective communication is at odds with abstraction, though. Simply encapsulating a protocol, such as a request/reply exchange with a server, in a function ensures that the protocol is followed correctly, but hides the synchronization it involves: a client blocked in such a function cannot respond to anything else, and the call cannot serve as an alternative in a selection, e.g. against a timeout. Procedural abstraction hides too much.

## Events

An event is a first-class value representing a synchronous operation not yet performed. It can be stored, passed around, and combined with other events, and it is performed, possibly repeatedly, by synchronizing on it. This is analogous to how a function value describes a computation that is performed by applying the function:

| | Functions | Events |
|---|---|---|
| Type | function type | event type |
| Introduction | λ-abstraction | base events: send/receive on a channel, waiting for thread termination, I/O readiness, timeout |
| Elimination | application | synchronization (`sync`) |
| Combinators | composition, `map`, … | choice (select), wrapping, guarding, … |

Base events correspond to primitive synchronous operations; a blocking send, for instance, is just synchronization on a send event. _Choice_ combines events into one that, when synchronized on, performs exactly one of the _enabled_ ones (i.e. those ready to complete), chosen nondeterministically. _Wrapping_ attaches a post-synchronization action, a function applied to the result once the event is performed. From the implementation perspective, an event is a synchronous operation abstracted over the [continuation](https://en.wikipedia.org/wiki/Continuation) at its synchronization point, which wrapping simply extends.

Since protocols can now be exposed as event-valued functions, user-defined communication abstractions, such as RPC and buffered or multicast channels, become first-class citizens that can take part in a choice just like built-in channel operations. A common idiom is a thread encapsulating state behind such an interface, similar to a [monitor](https://en.wikipedia.org/wiki/Monitor_(synchronization)) or an [actor](https://en.wikipedia.org/wiki/Actor_model).

CML events resemble passive [futures](https://en.wikipedia.org/wiki/Futures_and_promises) in Rust: both are inert until driven, and both are composed with combinators (mapping ≈ wrapping, `select` ≈ choice). However, a CML event is an immutable description instantiated afresh by each synchronization, whereas a Rust future is single-use and becomes stateful once polled. More importantly, they differ in how partial progress is handled. Synchronization in CML commits atomically to exactly one base event; any actions preceding the commit are confined to guards, and for each alternative not chosen, an abort handler can inform the counterparty (see below). A Rust future losing a `select` may have progressed through any of its await points, yet it is simply dropped, with its destructor as the only hook for cleanup; this is the root of the so-called [cancellation safety](https://docs.rs/tokio/latest/tokio/macro.select.html#cancellation-safety) problem.

## Commit Points and Cancellation

When a multi-step protocol c₁;…;cₙ is packaged as an event, one of its steps serves as the _commit point_: the communication at which a choice selects the event. Wrapping only appends actions performed after the commit, so with wrapping alone, no step of the protocol can precede the commit point, which therefore has to be c₁, with c₂…cₙ going into the wrapper. This is often the wrong choice: an RPC event committing when the server accepts the request, rather than when it delivers the reply, makes selecting it against a timeout pointless.

_Guarding_, the dual of wrapping, attaches a pre-synchronization action. The guard function is invoked at each synchronization, may perform actions including communications, and yields the event that is actually synchronized on. Thus, c₁…cₖ₋₁ can be performed in the guard, cₖ becomes the commit point, and cₖ₊₁…cₙ go into the wrapper; for RPC, the request is sent in the guard, and receiving the reply is the commit point. Complementing wrapping, an _abort handler_ is an action attached to run only if the event is _not_ chosen. The three combinators can then be characterized by when their actions run relative to the commit point:

- **Guard:** before the commit, unconditionally. These actions are speculative: their effects are visible to others even if the event ends up not chosen.
- **Wrapper:** after the commit, only if the event is chosen. These actions are safe.
- **Abort handler:** after the decision, only if the event is not chosen. It may notify the counterparty of the guard-phase effects, so that it can coordinate, e.g. cancel or undo its part.

An abort handler is thus a [compensation](https://en.wikipedia.org/wiki/Compensating_transaction) trigger rather than a rollback in the transactional sense: nothing is undone automatically, and guard-phase effects are not isolated. The only atomicity is at the commit point itself, where a rendezvous commits both sides at once. For example, a server that has received a request waits for either an abort notice or the client accepting the reply, so that both sides agree on the outcome. Where no notice is needed, a reply can simply be delivered from a separate thread, which blocks forever and gets garbage-collected if the client has chosen something else. This relies on garbage collection, though; without it, even such abandoned alternatives need explicit cleanup, which further widens the role of cancellation handling.

In the original design, the abort handler was a callback spawned in a new thread (`wrapAbort`). In later versions of CML, it was superseded by `withNack`, a variant of guarding whose guard function receives a _negative acknowledgment_ event, which becomes enabled if the event is not chosen. Cancellation thereby becomes an event itself, which the counterparty can include directly in its own choice. (Exception handling, provided by `wrapHandler`, complements this for failures rather than lost choices.)

## Notes

1. <a id="note-1"></a>J. H. Reppy, [CML: A Higher-order Concurrent Language](https://people.cs.uchicago.edu/~jhr/papers/1991/pldi-cml.pdf), PLDI 1991.

## Key points

The most interesting and relevant points from this exploration:

- **Concurrency as program structure**: concurrency is primarily a way to structure programs, not a means of parallel speedup; implementing inherently concurrent (interactive, distributed) systems sequentially ends up simulating concurrency with event loops and callbacks.
- **Abstraction conflicts with selection**: wrapping an interaction protocol in a function ensures its correct use, but also hides where it blocks, so the caller cannot wait on it alongside other alternatives, such as a timeout.
- **Synchronous operations as first-class values**: separating the description of a potentially blocking operation from performing it makes such operations composable, much like functions; a user-defined protocol can then be offered as an alternative in a choice just like a built-in communication primitive.
- **Symmetric choice**: waiting on alternatives needs to cover sending as well as receiving; even a simple buffer must offer to accept a new message and to deliver an old one at the same time.
- **Explicit commit point**: a multi-step protocol used as an alternative in a choice needs a designated step at which it is chosen, and which step that is matters. For example, racing a remote call against a timeout is pointless if the call is chosen once the request is accepted rather than when the reply arrives.
- **Compensation instead of rollback**: only the communication at the commit point is atomic. Steps before it are speculative, with effects visible to others even if the alternative is not chosen; nothing is undone automatically, so undoing them takes explicit compensating actions.
- **Cancellation as an ordinary event**: not being chosen can itself be an event that the counterparty waits on along with other alternatives, so handling cancellation needs no separate mechanism, such as callbacks.
- **Dropping is not cancelling**: an operation that may have made partial progress before losing a choice needs a defined way to cancel it; silently discarding it at an arbitrary intermediate step is the root of the cancellation safety problem.
