This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/91).

Stream processing handles possibly unbounded sequences of elements that become available over time and are typically produced and consumed through effectful computations: elements come from sources (e.g., files, network, timers, computations), pass through transformations (e.g., mapping, filtering, grouping, accumulating, combining streams), and end in sinks that act on each element or reduce the stream to a result. The aim is to build such pipelines from decoupled, reusable stages that know nothing of each other beyond the element type, to describe the whole pipeline declaratively, and to run it in bounded memory, ideally as one tight loop, processing elements one at a time or in chunks. This is compositional rather than sequential thinking: instead of one hand-written loop, a pipeline is assembled from components connected through interfaces, so that each component can be reasoned about on its own and the pipeline in terms of their composition. Typical concerns are bounded memory and efficiency (throughput, latency), together with correct handling of effects, termination and cancellation, and resources, without leaks or deadlocks. When stages run at different rates, keeping memory bounded requires backpressure: a producer must not outpace what its consumer can take. Demand-driven flow is the usual way to get it without unbounded buffering, and how demand is expressed depends on whether stages are synchronously coupled or separated by an asynchronous boundary.

**Representation.** Stream processing can be expressed either with first-class stream values that functions transform, or with processors as values that are connected end to end. Either way, streams can be seen as generalizing [lazy][wp-lazy] lists with effects: elements are produced on demand, and effects are interleaved with element processing in an explicit order, without having to materialize the whole sequence. The two representations are dual and of equal expressive power. With *streams as values*, transformations are plain functions on streams and compose by function composition; the API stays close to that of lists, and the stream type's own algebraic structure remains free for higher-level composition: [monoidal][wp-monoid] for appending and concatenating, [applicative][wp-applicative]/[monadic][wp-monad] for nesting and cross products. With *stream processors as values*, each stage is a box with input and output ends, written as a program over receive and emit primitives. That program's own sequencing (monadic, where available) orders the processor's steps, threads its result value, and appends one processor after another; data flows between processors only through a separate composition operator. Hybrids are also common: streams as values, complemented by first-class processor or consumer types where plain functions on streams fall short, such as for stateful consumption or multiple inputs.

[wp-lazy]: https://en.wikipedia.org/wiki/Lazy_evaluation
[wp-monoid]: https://en.wikipedia.org/wiki/Monoid
[wp-applicative]: https://en.wikipedia.org/wiki/Applicative_functor
[wp-monad]: https://en.wikipedia.org/wiki/Monad_(functional_programming)

<details><summary>Streams as values vs. stream processors as values</summary>

```
  stream as value: functions applied to a value

    s ==f==> f s ==g==> g (f s) ==h==> h (g (f s))     i.e. (h . g . f) s

  stream processors as values: boxes connected end to end

    .-------.       .-------.       .-------.
    |   p   |======>|   q   |======>|   r   |          i.e. p | q | r
    '-------'       '-------'       '-------'
```
</details>

**Roles.** Producers, transducers, consumers, and closed pipelines appear in both representations, distinguished either by signatures or by which ends of a processor remain open. With streams as values, a producer is a stream, a transducer a function from stream to stream, and a consumer a function from a stream to a result. With processors as values, roles are typically specializations of one general processor type, obtained by closing some of its ends; a composite's type reflects the ends that remain open, and a closed pipeline has nothing left to connect, so it runs without anyone feeding or draining it. A connection between stages has two directions: elements flow downstream, from producer toward consumer, and demand flows upstream. Generalizing, the upstream direction can carry values too, so that requests and responses flow both ways through a four-ended box. In most implementations, the upstream direction carries demand only, implicitly, so processors have just an input and an output end. Coupling stays loose: processors interact only through their ends, and functions on streams only through the stream's elimination (deconstruction) interface: taking the head and the rest, or folding. A stream value, however, can be shared or traversed multiple times, re-running its effects, so it may need a single-use discipline, by convention or enforced by [linear or affine types][wp-substructural].

In typed designs, which ends are open or closed is expressed in types. A closed end can be given an [uninhabited type][wp-bottom], so nothing can ever pass through it. An open end can be generic in two ways: chosen by the user of the component (an ordinary generic parameter), or kept polymorphic inside the component value itself ([higher-rank][wp-higher-rank]). The latter is maximally reusable as a result (a covariant position) but over-demanding as an argument (a contravariant position). Without first-class higher-rank types over types, it can be encoded through an interface with generic methods (in Rust, a trait with a generic method, with GATs for the instantiated type; HRTBs only cover lifetimes), potentially at a cost in dynamic dispatch and ergonomics.

[wp-substructural]: https://en.wikipedia.org/wiki/Substructural_type_system
[wp-bottom]: https://en.wikipedia.org/wiki/Bottom_type
[wp-higher-rank]: https://en.wikipedia.org/wiki/Parametric_polymorphism#Higher-rank_polymorphism

<details><summary>Ends and roles</summary>

```
  two-ended (demand implicit)             four-ended (values both ways)

          .-----------.                           .-----------.
          |           |                     a' <==|           |<== b'
    a  ==>|           |==> b                      |           |
          |           |                     a  ==>|           |==> b
          '-----------'                           '-----------'
  demand flows back implicitly            a', b': requests carrying values


  roles by closed ends (closed ends omitted)

                      closed pipeline
                           [...]
                        /         \
               producer             consumer
             [...] ==> b         a ==> [...]
                        \         /
                         transducer
                      a ==> [...] ==> b
```
</details>

**Composition.** Composition comes for free with streams as values, whereas processors need dedicated composition operators with laws of their own, several of which can coexist over one type. For streams as values, composition is function composition, and its laws hold automatically. For processors, each composition operator's [category][wp-category] laws (identity, associativity) have to be established. A processor can be seen as syntax, a program over emit and receive (a [free monad][nlab-free-monad] transformer over request and respond operations), and each composition operator as an interpretation that fills one side's "holes" with something else:

- *for-each* (cf. [generators][wp-generator]): each emitted element is passed to a body that is run for that element and may itself emit (flat-map);
- *feed* (cf. [iteratees][wp-iteratee]): each receive is answered by the result of a computation that is run for it and may itself receive from its own upstream (a fold or parser per receive);
- *pull* and *push*: two processors run as [coroutines][wp-coroutine], with the downstream or the upstream one holding the initiative;
- plus ordinary sequencing of processors.

These can be read as [effect handlers][wp-effect-system]: pull and push as shallow handlers, as in the effect-handler literature, and for-each and feed as deep ones. The laws, in turn, enable equational reasoning and safe refactoring. Besides the elements, components may yield results: a processor's final value, a fold's result, or control handles such as completion signals and kill switches; composition has to say which side's result to keep or how to combine them.

[wp-category]: https://en.wikipedia.org/wiki/Category_(mathematics)
[nlab-free-monad]: https://ncatlab.org/nlab/show/free+monad
[wp-generator]: https://en.wikipedia.org/wiki/Generator_(computer_programming)
[wp-iteratee]: https://en.wikipedia.org/wiki/Iteratee
[wp-coroutine]: https://en.wikipedia.org/wiki/Coroutine
[wp-effect-system]: https://en.wikipedia.org/wiki/Effect_system

Producers and consumers compose dually, and folds come in variants of increasing power. Both can be first-class values: generators or unfolds (seed to stream) and folds (stream to result). Producers combine by merging, appending, or zipping (many sources into one), consumers by distributing (one stream to many consumers, with their results combined); transducers support both. Common variants are plain folds, which reduce the stream to a result; scans, folds that also emit their intermediate results as a stream (and thus act as transducers); and parsers, folds that can fail and backtrack, which cannot be distributed over one stream as freely, since each may need to rewind the input differently. Some consumers, parsers in particular, may need more than one element to decide, which calls for look-ahead, backtracking buffers, or pushback (unconsumed input returned to the stream for the next consumer). Taking the head (the next element plus the rest of the stream) is a minimal consumer primitive; all of this typically stays local to the consuming stage and requires bounded buffering.

<details><summary>Combining producers vs. distributing to consumers</summary>

```
  combining producers (many -> one)

    .----.
    | P1 |====.     .-----------.
    '----'    '====>|           |
                    |  combine  |====> merged / appended / zipped
    .----.    .====>|           |
    | P2 |===='     '-----------'
    '----'

  distributing to consumers (one -> many, results combined)

                    .-----------.     .----.
                    |           |====>| C1 |--- r1 ---.
                    |           |     '----'          v
         stream ===>| distrib.  |                     +--> f r1 r2
                    |           |     .----.          ^
                    |           |====>| C2 |--- r2 ---'
                    '-----------'     '----'
```
</details>

**Nesting.** Flattening a stream of streams requires choosing how inner and outer streams progress:

- *depth-first*: each inner stream runs to completion before the next one starts;
- *breadth-first*: all inner streams advance in round-robin, which needs a finite outer stream;
- *fair*: no inner stream is starved, even when outer and inner streams are infinite, as complete search in [logic programming][wp-logic-programming] requires; diagonal ([Cantor-style][wp-cantor]) enumeration and recursive binary interleaving are two such strategies;
- *concurrent*: inner streams are evaluated in parallel, with results delivered in order or as soon as they become available.

How effects are encoded per step decides whether nested streams actually stream, as the list transformer illustrates. An effect returning a whole list collects all elements before any is seen, and is not even a lawful monad for non-commuting effects: left- and right-associated binds run the same effects in different orders (all of the first stage's effects before any of the second's, versus per element), so associativity holds only if effects commute. Encoding each step instead as an effect that yields the next element together with the rest of the stream runs the effects element by element; this encoding satisfies the monad laws and, as a consequence, makes elements available one by one. Some encodings (e.g., Haskell's [`streaming`][streaming-stream]) generalize each stream step to an arbitrary functor layer, plain elements being one choice, and can thereby represent a stream of streams directly, each inner stream consumed before the next becomes available. Splitting, the dual of flattening, benefits from this: substreams by key or predicate can be exposed as such nested streams, or folded incrementally; both avoid accumulating whole groups in memory.

[wp-logic-programming]: https://en.wikipedia.org/wiki/Logic_programming
[wp-cantor]: https://en.wikipedia.org/wiki/Pairing_function#Cantor_pairing_function
[streaming-stream]: https://hackage.haskell.org/package/streaming-0.2.4.0/docs/Streaming.html#t:Stream

<details><summary>Visiting order of a nested stream</summary>

```
  outer: a, b;   inner: a -> a1 a2 a3,   b -> b1 b2 b3

  depth-first        a1 a2 a3 b1 b2 b3
  breadth-first      a1 b1 a2 b2 a3 b3
  fair (diagonal)    a1 a2 b1 a3 b2 b3
```
</details>

**State and control.** Every stage is a state machine of some form; the stage decides what to consume and emit, while the driver decides how and when to run it. Representations differ: explicit state with a step function, or state implicit in a suspended continuation (coroutines, closures); this choice resurfaces in execution. Stages can be classified by input/output ratio: one-to-at-most-one (map, filter, scan), one-to-many (unfold, flatten), many-to-one (fold, group), and many-to-many (a general processor). The driver (the composition or runtime) invokes the step, supplies input, and takes output, while the stage's decisions are limited by its kind. The driver may still choose among options the stage leaves open: which ready input to serve first, scheduling, batching, prefetching, and degree of concurrency. Outputs can come from the state, as in a [Moore machine][wp-moore], giving an initial output before any input, or from the transition, as in a [Mealy machine][wp-mealy], giving a final output at the end of input; the two are interconvertible. Initial state can be injectable (a seed supplied from outside, allowing reuse across seeds and fusable nesting) or closed; more generally, state can be observable (current result at any point) and capturable (snapshot, resume, migrate).

[wp-moore]: https://en.wikipedia.org/wiki/Moore_machine
[wp-mealy]: https://en.wikipedia.org/wiki/Mealy_machine

<details><summary>Stage kinds</summary>

| kind | input/output ratio | stage decides | examples |
|---|---|---|---|
| producer | 0 : n | emit or stop | unfold, generator, source |
| simple transducer | 1 : 0..1 | emit or skip per input; stop | map, filter, scan |
| expanding transducer | 1 : n | emit more or ask for next input | flatten, unfold each |
| consumer | n : 1 | continue or finish with result | fold, parser |
| general processor | n : m | receive, emit, or stop at each step | grouping, protocol stage |
</details>

**Demand and backpressure.** Whether backpressure needs explicit demand depends on coupling: synchronous handoff provides it inherently, while asynchronous boundaries need demand to be signalled. Synchronously coupled stages (coroutines, rendezvous) hand each element over only when the receiver is ready, with no buffers and constant memory; push versus pull then only decides which side holds the initiative (who starts, who resumes whom), not whether backpressure holds. Across an asynchronous boundary, stages run independently; without signalled demand, an unbounded queue or mailbox grows without limit, and a bounded one must block or drop elements.

Explicit demand is commonly expressed as credits or, alternatively, as data. Credits are a form of credit-based [flow control][wp-flow-control]: an additive count the producer never exceeds, so that outstanding credit bounds the receiver's buffer. This gives a dynamic push/pull mode: the producer pushes while credit remains and effectively waits to be pulled once it is exhausted. Batched credits amortize acknowledgment (windowed), as opposed to one-at-a-time [stop-and-wait][wp-stop-and-wait]. The protocol can be stated as one signal grammar per direction: upstream, any number of demand requests and at most one cancellation; downstream, any number of elements and at most one terminal signal (completion or error); the two are coupled by the invariant that elements delivered never exceed demand requested. Demand as data means that the stage states which input it can accept next, and the driver decides how to satisfy it (e.g., racing two sources), separating policy (stage) from mechanism (driver). Sources whose rate cannot be adjusted (clocks, user input, network) typically call for one of a few strategies: buffering with an overflow strategy, dropping or aggregating (conflating, batching) when the source is faster than the consumer, or extrapolating when it is slower.

[wp-flow-control]: https://en.wikipedia.org/wiki/Flow_control_(data)
[wp-stop-and-wait]: https://en.wikipedia.org/wiki/Stop-and-wait_ARQ

<details><summary>Synchronous handoff vs. asynchronous boundary</summary>

```
  synchronous handoff (no buffer)

    .------.    demand    .------.
    |      |<-------------|      |     P suspended until C asks,
    |  P   |              |  C   |     C suspended until v arrives
    |      |----- v ----->|      |
    '------'              '------'

  asynchronous boundary (credits, bounded buffer)

    .------.  request(n)   .----------.   take    .------.
    |      |<--------------|          |<----------|      |
    |  P   |               |  buffer  |           |  C   |
    |      |= 1..n elems =>|          |==========>|      |
    '------'               '----------'           '------'
    runs independently    n: free buffer space    runs independently
```
</details>

**Topologies.** Stages with several inputs or outputs connect into graphs rather than linear pipelines, joined directly or through junctions. A partial graph, with some ports left open, can itself be used as a component, while a closed one can run. Junctions come in two directions: fan-in and fan-out. Fan-in can be deterministic, when the stage decides which input to read next (zip, alternation, ordered merge of sorted inputs), or nondeterministic, when arrival timing decides (merge, race). Fan-out either broadcasts every element to all branches or distributes elements among them (balancing or partitioning); broadcast proceeds at the pace of the slowest branch, unless buffered (up to the buffer) or lossy for slow branches. Interface shapes can be reflected in types that fix the number and kinds of inputs and outputs, often asymmetrically: several typed inputs but a single output, with multiple outputs expressed via sum types or downstream splitting.

**Feedback.** Feedback within a stage needs no coordination with other stages, whereas cycles across stages need care to stay live and bounded. Feedback confined to a single stage (state threaded within it, as in a scan or unfold) cannot deadlock the pipeline, though the stage's own state still has to stay bounded. A cycle across stages has to satisfy two conditions. Liveness: something has to put an element into the cycle before any stage on it can proceed, since each stage waits for input from its predecessor; this can be an element entering from outside through a fan-in on the cycle, or an initial element placed on the cycle itself. Boundedness: the number of elements in flight on the cycle must stay bounded. If stages on the cycle emit more than they consume (e.g., a merge that admits fresh input while nothing leaves the cycle), elements accumulate until a buffer fills and the cycle [deadlocks][wp-deadlock]. If they emit fewer, the cycle drains, which is fine as a way to terminate but stalls the pipeline if some stage keeps waiting for feedback that never comes (e.g., a zip pairing external input with fed-back elements). An element to start with and balanced rates together meet both conditions, even synchronously; otherwise, buffering has to be combined with a way to give way under pressure (dropping elements, or a merge that prefers the feedback input). Recursive expansion is a structured alternative: one combinator feeds outputs back as inputs to be expanded again (tree or graph traversal); the cycle becomes an internal work list (queue or stack), though memory grows with the frontier.

[wp-deadlock]: https://en.wikipedia.org/wiki/Deadlock

**Structure and execution.** Static structure enables whole-pipeline optimization such as fusion; dynamic structure trades it for flexibility. Static structure is described up front as an immutable, reusable blueprint, then compiled, materialized, or interpreted to run, which allows analysis and optimization. Dynamic structure emerges while running through flattening, substreams, or consumers attached at run time: more flexible, but opaque until run (cf. [arrow][wp-arrow]- or applicative-style versus monadic composition). Fusion compiles a statically known pipeline into one loop by inlining and specialization (e.g., GHC stream fusion, monomorphized iterator chains in Rust). Recursion or run-time-determined structure generally forces an indirect representation, with per-element indirection.

This leads many implementations to offer two representations: a static one (explicit state machine, fusable) for fixed pipelines, and a dynamic one, reaching the next step through an indirection (a [continuation][wp-cps] or closure, a boxed state machine behind [dynamic dispatch][wp-dynamic-dispatch], a heap-allocated step), for recursive or run-time composition. They are convertible both ways but not equivalent: static to dynamic wraps the machine, while dynamic to static only uses the indirection as opaque state, so fusion does not come back. Chunks can amortize the indirection cost, and chunking improves throughput more generally. Asynchronous boundaries split a pipeline into fused islands with buffers between them, and per-stage attributes (buffer sizes, executors, names) can configure execution separately from logic.

[wp-arrow]: https://en.wikipedia.org/wiki/Arrow_(computer_science)
[wp-cps]: https://en.wikipedia.org/wiki/Continuation-passing_style
[wp-dynamic-dispatch]: https://en.wikipedia.org/wiki/Dynamic_dispatch

<details><summary>One pipeline, two executions</summary>

```
  description     src ==> map f ==> filter p ==> fold g

  fully fused     acc := initial
                  for each x from src:
                      y := f x
                      if p y then acc := g acc y

  islands         [ src ==> map f ] ==|buffer|==> [ filter p ==> fold g ]
                   one loop, thread 1               one loop, thread 2
```
</details>

**Termination, cancellation, resources, and errors.** Termination flows both ways, and since composition may abandon a side, cleanup must not depend on stages running to completion. Completion or error travels downstream, cancellation upstream, independently of outstanding demand. For a processor with several inputs, the end of one input can itself be an input it reacts to. Composition also has to decide what happens to one side when the other finishes; often the first side to finish ends the composite and the other is simply abandoned, never reaching its own end. Finalization therefore has to be guaranteed separately, e.g., by scoped resources with finalizers that run on completion, error, and interruption. Cancellation acts as an input or signal; across asynchronous boundaries it takes effect eventually and should be idempotent. An error can travel in-band as an ordinary element, which downstream stages may handle, or as a failure, a terminal signal that ends the stream; failures can be handled, e.g., by recovering with a fallback stream, restarting the failed part, or supervision policies.

**Concurrency.** Concurrency can be an evaluation strategy of the same API rather than a separate one, introducing asynchronous boundaries with their buffers and demand. Typical operations are concurrent map, merge, and join, broadcast and publish-subscribe, and signals (current values). Time-based operations (sampling, throttling, debouncing, rate limits) rely on timers and so run asynchronously with respect to the element flow. The degree of concurrency can be driven by consumer demand, with workers dispatched only while the consumer keeps pulling and the output buffer has room, possibly under rate control and switching between serial and batched execution at run time. Concurrent evaluation can preserve order through a reordering buffer or deliver results as soon as they become available.

**Relation to reactive programming.** Event-stream reactive programming is close to push-based stream processing, and some forms of functional reactive programming to stream processors as values. [Reactive programming][wp-reactive] broadly means propagating changes through a graph of dependent computations; its event-stream flavor (as in [ReactiveX][reactivex]) is essentially push-based stream processing over asynchronous events. Backpressure came later there and remains optional: RxJava, for instance, keeps `Observable` without it and offers `Flowable`, which implements Reactive Streams. [Functional reactive programming][wp-frp] proper models time-varying values (behaviors) alongside discrete events, with a denotational semantics; its arrowized and monadic variants represent systems as signal functions, i.e., stream processors as values that are stepped through time, which is where stream-processing libraries meet it.

[wp-reactive]: https://en.wikipedia.org/wiki/Reactive_programming
[reactivex]: https://reactivex.io/
[wp-frp]: https://en.wikipedia.org/wiki/Functional_reactive_programming

## Pipes

[Pipes][pipes] is a Haskell library built around the following idea: a single, bidirectional [coroutine][wp-coroutine] type from which all stream roles are derived, with every way of connecting them forming a lawful category. It keeps its core minimal and leaves resources, concurrency, and parsing to companion libraries.

**Core type.** [`Proxy a' a b' b m r`][pipes-proxy] is a four-ended box over a base monad `m` with result `r`: requests of type `b'` arrive from downstream and are answered with responses of type `b`; to produce them, the proxy may send requests of type `a'` upstream and receive responses of type `a`. Internally, it is a [free monad][nlab-free-monad] transformer over these request and respond operations. The familiar types are synonyms that specialize these ends. [`Producer`][pipes-producer], [`Consumer`][pipes-consumer], [`Pipe`][pipes-pipe], and [`Effect`][pipes-effect] reduce requests to the plain demand token `()`, whereas [`Server`][pipes-server] and [`Client`][pipes-client] keep requests general. Producers and servers additionally close their upstream side, consumers and clients their downstream side, and effects both: a closed side never sends anything, which the uninhabited type [`X`][pipes-x] enforces, and the type it would receive in return is then unobservable, so `()` is used there. Each synonym also has a primed variant (e.g., [`Producer'`][pipes-producer']) that leaves the ends it would close polymorphic via a rank-2 type; as discussed earlier, it better suits results, while the concrete synonyms better suit arguments and also give better inference and error messages. In general, though, this generality can make types and error messages complex.

[pipes]: https://hackage.haskell.org/package/pipes-4.3.16
[pipes-proxy]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Proxy
[pipes-producer]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Producer
[pipes-consumer]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Consumer
[pipes-pipe]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Pipe
[pipes-effect]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Effect
[pipes-server]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Server
[pipes-client]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Client
[pipes-x]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:X
[pipes-producer']: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#t:Producer-39-

<details><summary>Proxy and its synonyms</summary>

```haskell
data Proxy a' a  b' b  m r

type Effect'        m r = forall x' x  y' y  . Proxy x' x  y' y  m r
type Effect             =                      Proxy X  () () X

type Server'   b' b m r = forall x' x        . Proxy x' x  b' b  m r
type Server    b' b     =                      Proxy X  () b' b
type Producer' b    m r = forall x' x        . Proxy x' x  () b  m r
type Producer  b        =                      Proxy X  () () b

type Client'   a' a m r = forall       y' y  . Proxy a' a  y' y  m r
type Client    a' a     =                      Proxy a' a  () X
type Consumer' a    m r = forall       y' y  . Proxy () a  y' y  m r
type Consumer  a        =                      Proxy () a  () X

type Pipe      a b      =                      Proxy () a  () b
```

Function arguments enter from above, results leave below through the base-monad boundary `'~ m ~~~'`; a side without arrows is closed.

```
                           Proxy

                      .-------------.
                a' <==|             |<== b'
                      |             |
                a  ==>|             |==> b
                      '~ m ~~|~~~~~~'
                             v
                             r


      Effect                                     Pipe

 .-------------.                           .-------------.
 |             |                     () <==|             |<== ()
 |             |                           |             |
 |             |                     a  ==>|             |==> b
 '~ m ~~|~~~~~~'                           '~ m ~~|~~~~~~'
        v                                         v
        r                                         r


Server / Producer                         Client / Consumer

 .-------------.                           .-------------.
 |             |<== b' / ()     a' / () <==|             |
 |             |                           |             |
 |             |==> b                a  ==>|             |
 '~ m ~~|~~~~~~'                           '~ m ~~|~~~~~~'
        v                                         v
        r                                         r
```

Labels around a slash follow the order of the box title (e.g., `b' / ()`: `b'` for `Server`, `()` for `Producer`), and a primed synonym is the same box with each closed side opened (left polymorphic).
</details>

**Primitives.** The basic operations are [`request`][pipes-request] and [`respond`][pipes-respond], with [`await`][pipes-await] and [`yield`][pipes-yield] as their unit-demand special cases. Two more, [`pull`][pipes-pull] and [`push`][pipes-push], start by injecting their argument, `pull` as a first request upstream and `push` as a first response downstream, and then forward every request upstream and every response downstream forever, so they have no result.

[pipes-request]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:request
[pipes-respond]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:respond
[pipes-await]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:await
[pipes-yield]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:yield
[pipes-pull]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:pull
[pipes-push]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:push

<details><summary>Primitives</summary>

```haskell
-- send a' upstream, then wait for an a
request :: Functor m => a' -> Proxy a' a y' y m a
-- request ()
await   :: Functor m =>       Consumer' a m a

-- send a downstream, then wait for an a'
respond :: Functor m => a  -> Proxy x' x a' a m a'
-- respond
yield   :: Functor m => a  -> Proxy x' x () a m ()

-- forward requests followed by responses
pull    :: Functor m => a' -> Proxy a' a a' a m r
-- forward responses followed by requests
push    :: Functor m => a  -> Proxy a' a a' a m r
```

`*` marks an open (polymorphic) end; an `o` junction merges or splits wires, each value passing through it travelling along exactly one of its branches.

```
           request / await                       respond / yield

              a' / ()                                  a
                 |                                     |
                 |                                     |
           .-----|-------.                       .-----|-------.
a' / () <==|-----'       |<== *            *  <==|     | .-----|=== a' / ()
           |             |                       |     | |     |
     a  ===|-------.     |==> *            *  ==>|     '-|-----|==> a
           '~ m ~~~|~~~~~'                       '~ m ~~~|~~~~~'
                   v                                     v
                   a                                  a' / ()


                 pull                                  push

                  a'                                    a
                  |                                     |
                  |                                     |
           .------v------.                       .------|------.
     a' <==|======o<=====|=== a'           a' <==|======|======|=== a'
           |             |                       |      v      |
     a  ===|=============|==> a            a  ===|=====>o======|==> a
           '~ m ~~~~~~~~~'                       '~ m ~~~~~~~~~'
```
</details>

**Composition.** Each of the composition styles described earlier is a category here, with one of the primitives (or `return`) as its identity:

| style | composition | variants | identity |
|---|---|---|---|
| for-each ([generator][wp-generator]) | [`/>/`][pipes-respond-comp] | [`for`][pipes-for], [`~>`][pipes-for-pf], `//>` | [`respond`][pipes-respond] ([`yield`][pipes-yield]) |
| feed ([iteratee][wp-iteratee]) | [`\>\`][pipes-request-comp] | [`>~`][pipes-feed], `>\\` | [`request`][pipes-request] ([`await`][pipes-await]) |
| pull | [`>+>`][pipes-pull-comp] | [`>->`][pipes-pipe-comp], `+>>` | [`pull`][pipes-pull] ([`cat`][pipes-cat]) |
| push | [`>~>`][pipes-push-comp] | `>>~` | [`push`][pipes-push] |
| Kleisli | `>=>` | | `return` |

In pull composition `f >+> g`, the first request `g` sends becomes `f`'s argument; in push composition `f >~> g`, the first response `f` sends becomes `g`'s argument. Either way, the two run as coroutines until one of them returns, and its result becomes the composite's ("first to finish"). The default `>->` is pull-based with `()` as the request token; both pull and push composition are synchronous. A for-each or feed composite returns the result of the side whose emits or receives were handled. On the consumer side, [`next`][pipes-next] steps a producer into its head and the rest, and [`runEffect`][pipes-runeffect] runs a closed `Effect`. Pipes also provides a [`ListT`][pipes-listt] "done right", lawful and streaming as described earlier.

[pipes-respond-comp]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:-47--62--47-
[pipes-for]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:for
[pipes-for-pf]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:-126--62-
[pipes-request-comp]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:-92--62--92-
[pipes-feed]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:-62--126-
[pipes-pull-comp]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:-62--43--62-
[pipes-pipe-comp]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:-62--45--62-
[pipes-cat]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:cat
[pipes-push-comp]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes-Core.html#v:-62--126--62-
[pipes-next]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:next
[pipes-runeffect]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#v:runEffect
[pipes-listt]: https://hackage.haskell.org/package/pipes-4.3.16/docs/Pipes.html#t:ListT

<details><summary>Compositions</summary>

```haskell
-- sequence proxies (Kleisli composition)
(>=>) :: Functor m
      => (x  -> Proxy a' a b' b m y )
      -> (y  -> Proxy a' a b' b m r )
      -> (x  -> Proxy a' a b' b m r )

-- chain unfolds (respond category)
(/>/) :: Functor m
      => (a  -> Proxy x' x b' b m a')
      -> (b  -> Proxy x' x c' c m b')
      -> (a  -> Proxy x' x c' c m a')

-- chain folds (request category)
(\>\) :: Functor m
      => (b' -> Proxy a' a y' y m b )
      -> (c' -> Proxy b' b y' y m c )
      -> (c' -> Proxy a' a y' y m c )

-- connect pull-based streams (pull category)
(>+>) :: Functor m
      => (b' -> Proxy a' a b' b m r )
      -> (x  -> Proxy b' b c' c m r )
      -> (x  -> Proxy a' a c' c m r )

-- connect push-based streams (push category)
(>~>) :: Functor m
      => (x  -> Proxy a' a b' b m r )
      -> (b  -> Proxy b' b c' c m r )
      -> (x  -> Proxy a' a c' c m r )
```

A dotted stretch `. . .` inside a box passes another proxy's messages through it while it is suspended.

```
f >=> g

                         x
                         |
                         v
                  .-------------.
 a' <=====o<======|             |<======o<=== b'
          ^       |      f      |       |
 a  ======|=>o===>|             |===>o==|===> b
          |  |    '~ m ~~|~~~~~~'    ^  |
          |  |           | y         |  |
          |  |           v           |  |
          |  |    .-------------.    |  |
          '==|====|             |<===|=='
             |    |      g      |    |
             '===>|             |===='
                  '~ m ~~|~~~~~~'
                         v
                         r

                        =

                         x
                         |
                         v
                  .-------------.
            a' <==|             |<== b'
                  |   f >=> g   |
            a  ==>|             |==> b
                  '~ m ~~|~~~~~~'
                         v
                         r


f />/ g

                 a          .===== b ======.
                 |          |              |
                 v          |              v
          .-------------.   |       .-------------.
          |             |<==|===.   |             |
    x' <==| . . . . . <=====|===|===|             |<== c'
          |      f      |   |   |   |      g      |
    x  ==>| . . . . . ======|===|==>|             |==> c
          |             |==='   |   |             |
          '~ m ~~|~~~~~~'       |   '~ m ~~|~~~~~~'
                 v              |          |
                 a'             '=== b' ==='

                            =

                             a
                             |
                             v
                      .-------------.
                x' <==|             |<== c'
                      |   f />/ g   |
                x  ==>|             |==> c
                      '~ m ~~|~~~~~~'
                             v
                             a'


f \>\ g

                .==== b' ====.            c'
                |            |            |
                v            |            v
         .-------------.     |     .-------------.
         |             |     '=====|             |
   a' <==|             |<============= . . . . . |<== y'
         |      f      |           |      g      |
   a  ==>|             |=============> . . . . . |==> y
         |             |     .====>|             |
         '~ m ~~|~~~~~~'     |     '~ m ~~|~~~~~~'
                |            |            v
                '==== b ====='            c

                            =

                             c'
                             |
                             v
                      .-------------.
                a' <==|             |<== y'
                      |   f \>\ g   |
                a  ==>|             |==> y
                      '~ m ~~|~~~~~~'
                             v
                             c


f >+> g

                 .-------------------.             x
                 |    first value    |             |
                 v                   |             v
          .-------------.            |      .-------------.
    a' <==|             |<==== b' ===o<=====|             |<== c'
          |      f      |                   |      g      |
    a  ==>|             |===== b ==========>|             |==> c
          '~ m ~~|~~~~~~'                   '~ m ~~|~~~~~~'
                 |                                 |
                 |         first to finish         |
                 '--------------->o<---------------'
                                  |
                                  v
                                  r

                                =

                                 x
                                 |
                                 v
                          .-------------.
                    a' <==|             |<== c'
                          |   f >+> g   |
                    a  ==>|             |==> c
                          '~ m ~~|~~~~~~'
                                 v
                                 r


f >~> g

                 x                   .-------------.
                 |                   | first value |
                 v                   |             v
          .-------------.            |      .-------------.
    a' <==|             |<==== b' ===|======|             |<== c'
          |      f      |            |      |      g      |
    a  ==>|             |===== b ===>o=====>|             |==> c
          '~ m ~~|~~~~~~'                   '~ m ~~|~~~~~~'
                 |                                 |
                 |         first to finish         |
                 '--------------->o<---------------'
                                  |
                                  v
                                  r

                                =

                                 x
                                 |
                                 v
                          .-------------.
                    a' <==|             |<== c'
                          |   f >~> g   |
                    a  ==>|             |==> c
                          '~ m ~~|~~~~~~'
                                 v
                                 r
```

| Operator | Definition in the source | Covered by |
|---|---|---|
| `(//>)`, `for` | `for = (//>)`; `(f />/ g) a = f a //> g` | `/>/` without `f`'s argument |
| `(~>)` | `(~>) = (/>/)` | `/>/` |
| `(>\\)` | `(f \>\ g) c' = f >\\ g c'` | `\>\` without `g`'s argument |
| `(>~)` | `p1 >~ p2 = (\() -> p1) >\\ p2` | `\>\` with a handler that ignores its `()` |
| `(+>>)` | `(f >+> g) c' = f +>> g c'` | `>+>` without `g`'s argument |
| `(>->)` | `p1 >-> p2 = (\() -> p1) +>> p2` | `>+>` with an upstream side that ignores its first `()` |
| `(>>~)` | `(f >~> g) a = f a >>~ g` | `>~>` without `f`'s argument |
| `cat` | `cat = pull ()` | `pull` |
| `yield`, `await` | `yield = respond`; `await = request ()` | `respond`, `request` |
| `(<~)`, `(~<)`, `(<-<)`, ... | arguments flipped | the same diagrams |
</details>

**Companion libraries.** Their designs are instructive in themselves. [`pipes-safe`][pipes-safe] registers finalizers in a monad layer underneath the pipeline ([`SafeT`][pipes-safe-safet]), since an abandoned producer never reaches its own cleanup code; unreleased finalizers then run when that layer's scope ends, not necessarily as soon as the producer is abandoned. [`pipes-parse`][pipes-parse] models a parser as a state transformer over the remaining producer, with [`draw`][pipes-parse-draw] and [`unDraw`][pipes-parse-undraw] providing pushback ("leftovers"). [`pipes-group`][pipes-group] represents grouping as a stream of producers, one per group ([`Groups`][pipes-group-groups], a `FreeT` over `Producer`). [`pipes-concurrency`][pipes-concurrency] connects pipelines through mailboxes whose buffer kinds (bounded, unbounded, latest value, newest elements) mirror overflow strategies.

[pipes-safe]: https://hackage.haskell.org/package/pipes-safe-2.3.5/docs/Pipes-Safe.html
[pipes-safe-safet]: https://hackage.haskell.org/package/pipes-safe-2.3.5/docs/Pipes-Safe.html#t:SafeT
[pipes-parse]: https://hackage.haskell.org/package/pipes-parse-3.0.9/docs/Pipes-Parse.html
[pipes-parse-draw]: https://hackage.haskell.org/package/pipes-parse-3.0.9/docs/Pipes-Parse.html#v:draw
[pipes-parse-undraw]: https://hackage.haskell.org/package/pipes-parse-3.0.9/docs/Pipes-Parse.html#v:unDraw
[pipes-group]: https://hackage.haskell.org/package/pipes-group-1.0.12/docs/Pipes-Group.html
[pipes-group-groups]: https://hackage.haskell.org/package/pipes-group-1.0.12/docs/Pipes-Group.html#t:Groups
[pipes-concurrency]: https://hackage.haskell.org/package/pipes-concurrency-2.0.14/docs/Pipes-Concurrent.html

## FS2

[FS2][fs2-guide] is a Scala library of streams as values, built on [Cats Effect][cats-effect], around three ideas: streams as an ordinary effectful monad, a separate `Pull` type for stateful consumption, and resource safety through nested scopes.

**Streams as values.** A [`Stream[F, O]`][fs2-stream] is parameterized by an effect type and an output type and is a monad via [`flatMap`][fs2-flatmap]. A stream may be pure or effectful; [`eval`][fs2-eval] lifts an effect into a single-element stream of its result, and [`exec`][fs2-exec] runs an effect for its side effects only, emitting nothing. Streams are chunked internally, with [`Chunk`][fs2-chunk] exposed for efficiency. [`compile`][fs2-compile] interprets a stream into `F`, draining it, collecting it, or folding it.

[fs2-guide]: https://fs2.io/#/guide
[cats-effect]: https://typelevel.org/cats-effect/
[fs2-stream]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L166
[fs2-flatmap]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L1301
[fs2-eval]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L3509
[fs2-exec]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L3558
[fs2-chunk]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Chunk.scala#L65
[fs2-compile]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L523

**Pull and pipes.** Stateful consumption of one or more streams goes through [`Pull[F, O, R]`][fs2-pull], a monad in its result type `R` that may emit elements of type `O` along the way. Calling [`s.pull.uncons`][fs2-uncons] on a stream gives a pull that emits nothing and returns the next chunk together with the rest of the stream (or `None` at the end); [`Pull.output`][fs2-output] emits a chunk, [`s.pull.echo`][fs2-echo] emits all of `s`, and [`Pull.done`][fs2-done] ends. A `Pull[F, O, Unit]` becomes a stream again via [`.stream`][fs2-pull-stream]. A [`Pipe`][fs2-pipe] is simply a function from stream to stream, written via `Pull` where state is needed.

[fs2-pull]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Pull.scala#L122
[fs2-uncons]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L4793
[fs2-output]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Pull.scala#L409
[fs2-echo]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L4922
[fs2-done]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Pull.scala#L365
[fs2-pull-stream]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Pull.scala#L311
[fs2-pipe]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/fs2.scala#L31

<details><summary>Stream, Pull, and Pipe</summary>

```scala
// a Pipe written via Pull (here, simply mapping chunk by chunk)
def mapChunks[F[_], I, O](f: I => O): Pipe[F, I, O] = {
  def loop(s: Stream[F, I]): Pull[F, O, Unit] =
    s.pull.uncons.flatMap {
      case Some((chunk, rest)) => Pull.output(chunk.map(f)) >> loop(rest)
      case None                => Pull.done
    }
  in => loop(in).stream
}
```

```
  Stream[F, I]
      |  .pull.uncons
      v
  Pull[F, Nothing, Option[(Chunk[I], Stream[F, I])]]
      |  .flatMap { ... Pull.output(...) ... }
      v
  Pull[F, O, Unit]
      |  .stream
      v
  Stream[F, O]
```
</details>

**Resources and concurrency.** Resources are managed with [`bracket`][fs2-bracket] and nested scopes, whose finalizers run on completion, error, and interruption; errors are handled with [`handleErrorWith`][fs2-handleerrorwith], and interruption with [`interruptWhen`][fs2-interruptwhen] and [`interruptAfter`][fs2-interruptafter]. Concurrency comes as combinators ([`merge`][fs2-merge], [`either`][fs2-either], [`concurrently`][fs2-concurrently], [`parEvalMap`][fs2-parevalmap], [`parJoin`][fs2-parjoin]) and primitives: [`Channel`][fs2-channel], [`Topic`][fs2-topic] for publish-subscribe, and [`Signal`][fs2-signal] for current values.

[fs2-bracket]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L3390
[fs2-handleerrorwith]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L1636
[fs2-interruptwhen]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L1777
[fs2-interruptafter]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L1757
[fs2-merge]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L2052
[fs2-either]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L971
[fs2-concurrently]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L548
[fs2-parevalmap]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L2296
[fs2-parjoin]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/Stream.scala#L4580
[fs2-channel]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/concurrent/Channel.scala#L31
[fs2-topic]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/concurrent/Topic.scala#L39
[fs2-signal]: https://github.com/typelevel/fs2/blob/v3.14.0/core/shared/src/main/scala/fs2/concurrent/Signal.scala#L38

**Predecessor: scalaz-stream.** FS2 grew out of [scalaz-stream][szs], which took the processor-as-value route. Its [`Process[F, O]`][szs-process] encoded the input shape in the request type: [`Process1`][szs-process1] for one input, [`Tee`][szs-tee] for two inputs read deterministically, and [`Wye`][szs-wye] for two inputs read nondeterministically. A `Wye` requests input from the left, the right, or both sides (`L`, `R`, `Both`) and receives a [`ReceiveY`][szs-receivey] (`ReceiveL`, `ReceiveR`, `HaltL`, or `HaltR`), so the end of one side is just another input. The request is data: a [driver][szs-wye-driver], a single-threaded event loop, serializes side completions and downstream requests, runs the requested sides asynchronously, and feeds the wye whichever completes, with an alternating bias; fairness and chunking policy stay in the wye, not in the driver. Wyes such as [`merge`][szs-merge], [`either`][szs-either], [`yipWith`][szs-yipwith], [`interrupt`][szs-interrupt] (cancellation as an input), [`dynamic`][szs-dynamic], and bounded or timed queues form a library. Haskell's [machines][machines-machinet] generalize this further: a machine is parameterized by an arbitrary request type, so one input ([`Is`][machines-is]), two deterministic inputs ([`T`][machines-tee]), and two nondeterministic inputs ([`Y`][machines-wye]) are just three instances, and new input shapes can be defined. FS2 dropped these processor types in favor of streams as values, `Pull`, and concurrency primitives.

[szs]: https://github.com/scalaz/scalaz-stream/tree/release/0.8.5a
[szs-process]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/Process.scala#L30
[szs-process1]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/package.scala#L17
[szs-tee]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/package.scala#L24
[szs-wye]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/package.scala#L30
[szs-receivey]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/ReceiveY.scala#L6
[szs-wye-driver]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L615
[szs-merge]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L103
[szs-either]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L61
[szs-yipwith]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L185
[szs-interrupt]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L90
[szs-dynamic]: https://github.com/scalaz/scalaz-stream/blob/release/0.8.5a/src/main/scala/scalaz/stream/wye.scala#L31
[machines-machinet]: https://hackage.haskell.org/package/machines-0.7.4/docs/Data-Machine-Type.html#t:MachineT
[machines-is]: https://hackage.haskell.org/package/machines-0.7.4/docs/Data-Machine-Is.html
[machines-tee]: https://hackage.haskell.org/package/machines-0.7.4/docs/Data-Machine-Tee.html
[machines-wye]: https://hackage.haskell.org/package/machines-0.7.4/docs/Data-Machine-Wye.html

<details><summary>Wye and its driver</summary>

```
     .------.
     |  pl  |=== ReceiveL l ===.
     '------'                  v      .-------------.
                               o=====>|     wye     |=====> out
     .------.                  ^      '-------------'
     |  pr  |=== ReceiveR r ==='
     '------'

  the wye states its request (L, R, or Both); the driver runs the
  requested side(s) and delivers whichever completes first through o;
  the end of a side arrives as HaltL / HaltR
```
</details>

## Reactive Streams

[Reactive Streams][rs] is a JVM interoperability standard for asynchronous stream processing with non-blocking backpressure: a minimal protocol for credit-based demand ([flow control][wp-flow-control]) across asynchronous boundaries, with no operators. It defines only the exchange between components: [`Publisher`][rs-publisher], [`Subscriber`][rs-subscriber], [`Subscription`][rs-subscription] (with `request(n)` and `cancel`), and [`Processor`][rs-processor], all with void-returning methods so that every signal can be asynchronous. After `subscribe`, the publisher's signals to the subscriber follow `onSubscribe onNext* (onError | onComplete)?`, and the subscriber's signals through the subscription follow `request* cancel?`, with the number of `onNext` signals never exceeding the total requested; outstanding demand thus bounds the subscriber's buffer. Signals to each side must be serialized, and synchronous recursion between `request` and `onNext` must be bounded, so that synchronous implementations cannot overflow the stack. The standard was adopted into the JDK as [`java.util.concurrent.Flow`][jdk-flow].

[rs]: https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md
[rs-publisher]: https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md#1-publisher-code
[rs-subscriber]: https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md#2-subscriber-code
[rs-subscription]: https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md#3-subscription-code
[rs-processor]: https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md#4processor-code
[jdk-flow]: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Flow.html

<details><summary>Signals and demand</summary>

```
   Publisher                                     Subscriber
       |                                              |
       |<------------- subscribe(subscriber) ---------|
       |-------------- onSubscribe(subscription) ---->|
       |<------------- request(n) --------------------|
       |============== onNext x 1..n ================>|
       |<------------- request(m) --------------------|
       |============== onNext x 1..m ================>|
       |-------------- onComplete | onError --------->|
       |                                              |

   cancel may travel upstream at any time
```
</details>

## Akka Streams

[Akka Streams][akka-intro] puts bounded, backpressured streams on top of [actors][wp-actor], whose mailboxes are otherwise either unbounded (risking memory) or bounded and lossy. Its key ideas are topologies as immutable, typed blueprints, explicit materialization, and fused execution with explicit asynchronous boundaries. Its [design principles][akka-design] favor a minimal, consistent API, avoid magic, and stress compositionality.

[akka-intro]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-introduction.html
[wp-actor]: https://en.wikipedia.org/wiki/Actor_model
[akka-design]: https://doc.akka.io/libraries/akka-core/2.10/general/stream/stream-design.html

**Linear pipelines and materialization.** Linear pipelines use [`Source[O, M]`][akka-source], [`Flow[I, O, M]`][akka-flow], and [`Sink[I, M]`][akka-sink] ([basics][akka-basics]), where `M` is the [materialized value][akka-matval], a per-run result such as a completion future or a control handle. When stages are connected, `toMat` with [`Keep`][akka-keep]`.left`, `.right`, `.both`, or `.none` selects which side's materialized value to keep; [`preMaterialize`][akka-prematerialize] runs a source's materialization ahead of time, so that its materialized value (e.g., a handle to feed it) is available before the source is connected.

[akka-basics]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-flows-and-basics.html
[akka-source]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Source.html
[akka-flow]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Flow.html
[akka-sink]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Sink.html
[akka-keep]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Keep$.html
[akka-matval]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-composition.html#materialized-values
[akka-prematerialize]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/preMaterialize.html

**Graphs.** Non-linear topologies are built with the [Graph DSL][akka-graphs] ([`GraphDSL`][akka-graphdsl]), which makes them first-class. A graph is assembled in a builder that is mutable only during construction and yields an immutable blueprint; `~>` connects outlets to inlets, and junctions are ordinary fan-in and fan-out stages: [`Broadcast`][akka-broadcast], [`Balance`][akka-balance], [`Partition`][akka-partition], [`Merge`][akka-merge], [`MergePreferred`][akka-mergepreferred], [`Zip`][akka-zip], and [`Concat`][akka-concat]. A [`Shape`][akka-shape] ([`SourceShape`][akka-sourceshape], [`FlowShape`][akka-flowshape], [`SinkShape`][akka-sinkshape], [`ClosedShape`][akka-closedshape], or custom) is a graph's typed interface: a partial graph exposes its unconnected ports and becomes a reusable component, and a [`RunnableGraph`][akka-runnablegraph] results only once all ports are connected, checked at construction. Graphs can be nested inside other graphs. [`BidiFlow`][akka-bidiflow] models protocol layers with one flow in each direction (e.g., encoding outgoing and decoding incoming messages), joined pairwise into stacks. [Graph cycles][akka-cycles] (feedback loops) are subject to the liveness and boundedness conditions above and typically need buffers, or a [`MergePreferred`][akka-mergepreferred] with dropping, to avoid [deadlock][wp-deadlock]. [Custom stages][akka-customize] ([`GraphStage`][akka-graphstage]) implement their logic through port handlers ([`onPush`][akka-inhandler], [`onPull`][akka-outhandler]) and operations ([`push`][akka-push], [`pull`][akka-pull], [`grab`][akka-grab]), exposing the demand protocol directly.

[akka-graphs]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-graphs.html
[akka-graphdsl]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/GraphDSL$.html
[akka-shape]: https://doc.akka.io/api/akka-core/2.10/akka/stream/Shape.html
[akka-sourceshape]: https://doc.akka.io/api/akka-core/2.10/akka/stream/SourceShape.html
[akka-flowshape]: https://doc.akka.io/api/akka-core/2.10/akka/stream/FlowShape.html
[akka-sinkshape]: https://doc.akka.io/api/akka-core/2.10/akka/stream/SinkShape.html
[akka-closedshape]: https://doc.akka.io/api/akka-core/2.10/akka/stream/ClosedShape$.html
[akka-runnablegraph]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/RunnableGraph.html
[akka-graphstage]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/GraphStage.html
[akka-inhandler]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/InHandler.html
[akka-outhandler]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/OutHandler.html
[akka-push]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/GraphStageLogic.html#push[T](out:akka.stream.Outlet[T],elem:T):Unit
[akka-pull]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/GraphStageLogic.html#pull[T](in:akka.stream.Inlet[T]):Unit
[akka-grab]: https://doc.akka.io/api/akka-core/2.10/akka/stream/stage/GraphStageLogic.html#grab[T](in:akka.stream.Inlet[T]):T
[akka-broadcast]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Broadcast.html
[akka-balance]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Balance.html
[akka-partition]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Partition.html
[akka-merge]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Merge.html
[akka-mergepreferred]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/MergePreferred.html
[akka-zip]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Zip.html
[akka-concat]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/Concat.html
[akka-bidiflow]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-graphs.html#bidirectional-flows
[akka-cycles]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-graphs.html#graph-cycles-liveness-and-deadlocks
[akka-customize]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-customize.html

<details><summary>Graph blueprint and materialization</summary>

```scala
val f, g: Flow[A, B, NotUsed] = ...
val h:    Flow[B, C, NotUsed] = ...

val blueprint: Flow[A, C, NotUsed] =
  Flow.fromGraph(GraphDSL.create() { implicit builder =>
    import GraphDSL.Implicits._
    val bcast = builder.add(Broadcast[A](2))
    val merge = builder.add(Merge[B](2))
    val last  = builder.add(h.async)   // h in its own island

    bcast ~> f ~> merge
    bcast ~> g ~> merge ~> last

    FlowShape(bcast.in, last.out)
  })
```

```
  blueprint: partial graph with one inlet and one outlet (FlowShape)

       .--------------------------------------------------------.
       |  .-----------.    .-----.    .-------.                 |
       |  |           |===>|  f  |===>|       |                 |
       |  |           |    '-----'    |       |      .-----.    |
 in ==>|=>| Broadcast |               | Merge |=|===>|  h  |===>|==> out
       |  |           |    .-----.    |       | |    '-----'    |
       |  |           |===>|  g  |===>|       | async           |
       |  '-----------'    '-----'    '-------'                 |
       '--------------------------------------------------------'

  materialization (running the blueprint): running stages
  plus a materialized value

       [ Broadcast, f, g, Merge ] ==|buffer|==> [ h ]
              fused island 1                fused island 2
```
</details>

**Execution and rate.** Stages are [fused][akka-fusion] by default; an `async` [attribute][akka-attributes] marks an asynchronous boundary, and further attributes configure buffer sizes and dispatchers. [Rate decoupling][akka-rate] is explicit: [`buffer`][akka-buffer] with an [`OverflowStrategy`][akka-overflow], [`conflate`][akka-conflate], [`batch`][akka-batch], [`expand`][akka-expand], and [`extrapolate`][akka-extrapolate].

[akka-fusion]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-flows-and-basics.html#operator-fusion
[akka-rate]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-rate.html
[akka-attributes]: https://doc.akka.io/api/akka-core/2.10/akka/stream/Attributes.html
[akka-overflow]: https://doc.akka.io/api/akka-core/2.10/akka/stream/OverflowStrategy$.html
[akka-buffer]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/buffer.html
[akka-conflate]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/conflate.html
[akka-batch]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/batch.html
[akka-expand]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/expand.html
[akka-extrapolate]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/extrapolate.html

**Dynamic structure and errors.** Dynamic structure comes through [substreams][akka-substreams] ([`groupBy`][akka-groupby], [`splitWhen`][akka-splitwhen]) and through [hubs and kill switches][akka-dynamic] ([`MergeHub`][akka-mergehub], [`BroadcastHub`][akka-broadcasthub], [`KillSwitch`][akka-killswitch]). Akka [distinguishes][akka-error] errors, carried as ordinary elements, from failures, which terminate the stream. Failures can be handled by recovery operators ([`recover`][akka-recover], [`recoverWithRetries`][akka-recoverwithretries]) and by [restarting with backoff][akka-restart], while exceptions thrown from user functions in operators can be handled by a [supervision strategy][akka-supervision] (resume, restart, or stop). At its boundaries, Akka Streams [speaks Reactive Streams][akka-rs].

[akka-substreams]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-substream.html
[akka-groupby]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/groupBy.html
[akka-splitwhen]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/splitWhen.html
[akka-dynamic]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-dynamic.html
[akka-mergehub]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/MergeHub$.html
[akka-broadcasthub]: https://doc.akka.io/api/akka-core/2.10/akka/stream/scaladsl/BroadcastHub$.html
[akka-killswitch]: https://doc.akka.io/api/akka-core/2.10/akka/stream/KillSwitch.html
[akka-supervision]: https://doc.akka.io/api/akka-core/2.10/akka/stream/Supervision$.html
[akka-error]: https://doc.akka.io/libraries/akka-core/2.10/stream/stream-error.html
[akka-recover]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/recover.html
[akka-recoverwithretries]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/Source-or-Flow/recoverWithRetries.html
[akka-restart]: https://doc.akka.io/libraries/akka-core/2.10/stream/operators/RestartSource/withBackoff.html
[akka-rs]: https://doc.akka.io/libraries/akka-core/2.10/stream/reactive-streams-interop.html

## Streamly

[Streamly][streamly-unified] is a Haskell library of streams as values that claims to unify streaming, list transformers and logic programming, concurrency, reactive programming, and arrays over one stream abstraction. Its key ideas are stream fusion into tight loops (with a continuation-based fallback), a systematic family of producer, transducer, and consumer types, and concurrency as an evaluation strategy of the same API. Its documentation also likens its core to the monadic stream functions of functional reactive programming, i.e., stream processors as values (see "Relation to reactive programming" above).

[streamly-unified]: https://github.com/composewell/streamly/blob/streamly-core-0.3.2/docs/User/Explanatory/unified-abstractions.md

**Nesting.** Streams have no `Monad` instance; instead, several binds ([`concatFor`][streamly-concatfor], [`fairConcatFor`][streamly-fairconcatfor], [`bfsConcatFor`][streamly-bfsconcatfor]) and applicative cross products ([`cross`][streamly-cross], [`fairCross`][streamly-faircross]) make the nesting order explicit.

[streamly-concatfor]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Stream.html#v:concatFor
[streamly-fairconcatfor]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Stream.html#v:fairConcatFor
[streamly-bfsconcatfor]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-StreamK.html#v:bfsConcatFor
[streamly-cross]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Stream.html#v:cross
[streamly-faircross]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Stream.html#v:fairCross

**Two representations.** Core types come in two interconvertible representations: a fused one ([`Stream`][streamly-stream], [`Parser`][streamly-parser]) for static pipelines and a [CPS][wp-cps] one ([`StreamK`][streamly-streamk], [`ParserK`][streamly-parserk]) for recursive use, the latter [Scott-encoded][wp-scott] rather than [Church-encoded][wp-church].

[streamly-stream]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Stream.html#t:Stream
[streamly-parser]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Parser.html#t:Parser
[streamly-streamk]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-StreamK.html#t:StreamK
[streamly-parserk]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-ParserK.html#t:ParserK
[wp-scott]: https://en.wikipedia.org/wiki/Mogensen%E2%80%93Scott_encoding
[wp-church]: https://en.wikipedia.org/wiki/Church_encoding

**Type taxonomy.** The [type taxonomy][streamly-taxonomy] (a design document ahead of the current release, so some names, such as `Rescan`, `Rescanl`, and `Scan`, are not yet released at the time of writing) maps onto the generic stage kinds, with an injectable-state and a closed-state variant per role. `Scan` is the simplest transducer, emitting neither an initial nor a final extra output; [`Scanl`][streamly-scanl] adds [Moore][wp-moore]-style initial output, while [Mealy][wp-mealy]-style final output appears in operations such as `mapAccumEnd`.

| role | injectable initial state | closed state |
|---|---|---|
| producer | [`Unfold`][streamly-unfold] | [`Stream`][streamly-stream] |
| transducer | `Rescan` | `Scan` |
| transducer, Moore-style | `Rescanl` | [`Scanl`][streamly-scanl] |
| consumer | [`Refold`][streamly-refold] | [`Fold`][streamly-fold], [`Parser`][streamly-parser] |

The experimental [`Pipe`][streamly-pipe] is two-ended and unidirectional, switching freely between consume and produce states; `UniPipe` (`concatMapAccum`) is restricted to a fixed rhythm of consuming one input and then emitting the sub-stream it expands to. The same input can be distributed to several folds with their results combined ([`Tee`][streamly-tee]; not available for [`Parser`][streamly-parser]); sliding windows (over ring arrays) and sessions are built from folds and scans.

[streamly-taxonomy]: https://github.com/composewell/streamly/blob/1e6a1c0abf803e9addfa51994192059a3830c943/docs/Developer/Data.Scanl.md
[streamly-scanl]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Scanl.html#t:Scanl
[streamly-unfold]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Unfold.html#t:Unfold
[streamly-refold]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Internal-Data-Refold-Type.html#t:Refold
[streamly-fold]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Fold.html#t:Fold
[streamly-pipe]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Internal-Data-Pipe.html#t:Pipe
[streamly-tee]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Data-Fold.html#t:Tee

**Concurrency.** Concurrency is exposed as combinators, [`parMapM`][streamly-parmapm], [`parBuffered`][streamly-parbuffered], [`parConcatMap`][streamly-parconcatmap], and [`parConcatIterate`][streamly-parconcatiterate], the latter a concurrent counterpart of the recursive expansion [`concatIterate`][streamly-concatiterate]. Behind them is a [channel][streamly-channel] between worker threads and the consumer. Streams to evaluate are placed in a work queue, and an event loop on the consumer side dispatches workers on demand, up to a maximum thread count and only while the output buffer has room. Workers append their results to a shared output queue, using atomic compare-and-swap updates, and wake the consumer through a "doorbell". In ordered mode, results are reordered through a heap keyed by sequence number; under rate control, the number of workers follows the measured consumption rate.

[streamly-parmapm]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:parMapM
[streamly-parbuffered]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:parBuffered
[streamly-parconcatmap]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:parConcatMap
[streamly-parconcatiterate]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:parConcatIterate
[streamly-concatiterate]: https://hackage.haskell.org/package/streamly-core-0.3.2/docs/Streamly-Internal-Data-Stream.html#v:concatIterate
[streamly-channel]: https://github.com/composewell/streamly/blob/streamly-0.11.1/src/Streamly/Internal/Data/Stream/Channel/Type.hs

**Resource management** is designed for this concurrent setting: stream-level combinators ([`bracket`][streamly-bracket], [`finally`][streamly-finally]) aim at prompt cleanup also when a concurrent stream is abandoned early, and worker threads can be tied to an enclosing resource scope so that the channel is cleaned up when that scope ends.

[streamly-bracket]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:bracket
[streamly-finally]: https://hackage.haskell.org/package/streamly-0.11.1/docs/Streamly-Data-Stream-Prelude.html#v:finally

## Key points

The most interesting and relevant points from this exploration:

- **Streams and processors are dual**: a pipeline can be built either from streams as values, transformed by plain functions, or from processors as values, connected end to end. Both are equally expressive, but streams get composition and its laws for free from functions, whereas processors need dedicated operators with laws of their own.
- **One component type for all roles**: producers, transformers, consumers, and complete pipelines can all be special cases of a single component type that exchanges requests and responses with its neighbors on both sides. Each role results from closing some of the ends, which the type system can enforce.
- **Composition as filling holes**: in a component's code, sending and receiving are like holes: the code says when they happen, but not what they do. Connecting components fills the holes, e.g., a send can run a loop body or resume another component. Each way of filling them obeys simple algebraic laws, so pipelines can be refactored safely.
- **Demand as data**: a component with several inputs can state which of them it is ready to accept next, including whichever comes first, and leave it to a separate driver to obtain one. This keeps the concurrency mechanics out of the component's logic.
- **Backpressure follows from coupling**: synchronous handoff between components bounds memory inherently, with push or pull only determining which side holds the initiative. Only across an asynchronous boundary does demand have to be signalled explicitly.
- **Interaction protocol as grammars plus an invariant**: the protocol between a producer and a consumer that signal asynchronously can be specified as a grammar of allowed signals for each direction, coupled by a single invariant: never more elements delivered than requested. The same invariant bounds the consumer's buffer.
- **Description separate from execution**: a pipeline can be an immutable description that does nothing until run, so the same logic can be fused into a single loop or split by asynchronous boundaries into concurrently running parts. Structure that only emerges at run time rules out such fusion and costs an indirection at each step.
- **Conditions for safe feedback**: a cycle between components stays live only if something can put a first element into it, and bounded only if its components don't keep emitting more than they consume.
- **Cleanup independent of completion**: when one side of a composition finishes first, the other may simply be abandoned and never reach its own end. Releasing resources therefore has to be guaranteed from outside the component's own control flow, e.g., by an enclosing scope.
