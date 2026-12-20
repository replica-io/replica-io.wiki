This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/100).

HVM (Higher-order Virtual Machine) is a family of experimental runtimes for functional programs. A program is represented as a graph and evaluated by [rewriting](https://en.wikipedia.org/wiki/Graph_rewriting) it with small, local rules, instead of using a conventional call stack or environment. HVM is meant as a compile target for high-level languages (such as the initial version of Bend, a.k.a. Bend1; cf. [#93](Overview-of-Bend)) rather than something to write by hand. Its theoretical basis is Lafont's [interaction combinators](https://en.wikipedia.org/wiki/Interaction_nets#Interaction_combinators) (cf. [#56](Overview-of-Interaction-nets-and-Interaction-Combinators)), together with Lamping's [algorithm](https://doi.org/10.1145/96709.96711) for optimal reduction of lambda terms.

The model aims at two things at once. One is parallelism implied by the program: independent rewrites can happen in any order, so also simultaneously. The other is sharing of computation even inside lambdas, known as [optimal reduction](https://en.wikipedia.org/wiki/Reduction_strategy), which goes beyond conventional lazy evaluation. Both rest on one restriction: every value is used at most once, i.e., the underlying calculus is [affine](https://en.wikipedia.org/wiki/Substructural_type_system), so copying a value is an explicit step of the computation (and in nets, with strictly linear wiring, so is dropping). Different versions of HVM explored and weighed parallelism vs. on-demand, shared computation differently: [HVM2](https://github.com/HigherOrderCO/HVM2) is eager and parallel<sup><a href="#note-1">1</a></sup>, while [HVM4](https://github.com/HigherOrderCO/HVM4) is lazy but, so far, single-threaded.

## From interaction nets to a calculus

An interaction net consists of nodes connected by wires. Each node has one *principal* port and possibly some auxiliary ones, and each port is connected to exactly one wire. Only nodes joined by their principal ports, an *active pair* (also called a *redex*), can interact: the pair gets replaced according to a fixed rewriting rule. As it [turned out](https://doi.org/10.1006/inco.1997.2643), three kinds of nodes suffice to simulate any other such system, preserving its computational complexity and degree of parallelism (hence achieve Turing completeness): *constructors*, *duplicators*, and *erasers*. Two nodes of the same kind annihilate, which connects their neighbors directly; two nodes of different kinds commute, i.e., pass through and copy each other; and an eraser just deletes whatever it meets.

Constructors and duplicators each play two roles. A constructor serves as a lambda or an application and, equally, as the construction or destructuring of a pair (a lambda is in essence a pair of its variable reference and body). A duplicator serves as a duplication or a superposition, explained in the next section. The wiring context tells the roles apart: a node reached through its principal port is a value, whereas one reached through an auxiliary port is consuming a value (see [Bend1 docs](https://github.com/bendlang/bend/blob/0945efcafa84b399e23534d9d5c0194b97168f2a/docs/compilation-and-readback.md)).

These roles can be pictured as follows, where the single line is the principal port and `res` denotes the result:

```text
constructor ( )                 duplicator { }

lambda      application         superposition   duplication
λx.body     f(a)                &L{a, b}        ! x &L= v

  user        f                   user            v
   |          |                    |              |
  ( )        ( )                  { }            { }
  / \        / \                  / \            / \
 x   body   a   res              a   b          x0  x1
```

Nets can be brought closer to ordinary functional programs by writing them as terms of the [interaction calculus](https://github.com/HigherOrderCO/HVM4/blob/6defdfc7dae2a3cca5dd6e74ed0612385b5646a8/docs/theory/interaction_calculus.md). It is both a compact textual notation for interaction combinator nets and a term language in its own right. A wire becomes a variable used at most once, the syntax fixes each node's role, and duplicators additionally carry labels (see the next section). It can be read as the [lambda calculus](https://en.wikipedia.org/wiki/Lambda_calculus) extended with pairs and completed, in that every combination of a value and its consumer gets a meaning: applying a pair (a superposition) applies both of its components, and projecting a lambda, as if it were a superposition, gives two lambdas with a shared body and superposed bound variables.

## Duplication and superposition

Duplication and superposition are dual forms: duplication puts one value in many places, and superposition puts many values in one place. Each form creates the other as a by-product of interacting with other terms: a superposition duplicates whatever it is combined with, so that each of its values gets a copy; a duplication superposes what differs between the copies, so that they can share the rest. When the two forms meet (with the same label, see below), they cancel out, giving back the original values.

Together, they make it possible to share computation even inside lambdas. [Lazy evaluation](https://en.wikipedia.org/wiki/Lazy_evaluation) with [thunks](https://en.wikipedia.org/wiki/Thunk) shares values, but not computation under a lambda that involves its bound variable, because the body is evaluated anew on every call. For example, in `λx. (λy. y)(x)` the inner step is the same for any `x`, yet it is re-evaluated on each call. The interaction calculus instead clones a value incrementally, layer by layer, on demand, so that the rest stays shared: copying a list, for instance, copies its first cell and leaves a pending duplication of the tail. This works for functions too, not only for data.

The four core rules are instances of just two patterns. Applying a lambda (`APP-LAM`) and duplicating a superposition (`DUP-SUP`) are annihilation, where a value meets its matching consumer and both nodes disappear. Applying a superposition (`APP-SUP`) and duplicating a lambda (`DUP-LAM`) are commutation, where the two do not match, so they pass through and copy each other. The rest (numbers, datatypes, pattern matching) are just extensions.

The rules of interaction combinators and the calculus compare as follows (each row is one pattern, headed by its general form in textual net notation (`~` joins principal ports); the columns are applying and duplicating, and each cell shows the rule first as a net, then in the calculus):

```text
ANNIHILATE (same kind):  (A B) ~ (C D)  =>  A ~ C,  B ~ D

APP-LAM                             DUP-SUP (same label)

 a   res         a   res             x0  x1          x0  x1
  \ /            |   |                \ /            |   |
  ( )            |   |                { }            |   |
   |      =>     |   |                 |      =>     |   |
  ( )            |   |                { }            |   |
  / \            |   |                / \            |   |
 x   body        x   body            a   b           a   b

 (λx.body)(a)                        ! x &L= &L{a, b}; t
 ------------                        -------------------
 x <- a                              x0 <- a
 body                                x1 <- b
                                     t

COMMUTE (different kinds):  (A B) ~ {C D}  =>  {x y} ~ A,  {z w} ~ B,
                                               (x z) ~ C,  (y w) ~ D

APP-SUP                             DUP-LAM

 a   res         a     res           f0  f1          f0    f1
  \ /            |     |              \ /            |     |
  ( )           { }   { }             { }           ( )   ( )
   |      =>     | \ / |               |      =>     | \ / |
  { }            | / \ |              ( )            | / \ |
  / \           ( )   ( )             / \           { }   { }
 f   g           |     |             x   body        |     |
                 f     g                             x     body

 (&L{f, g})(a)                       ! f &L= λx.body; t
 ----------------                    ------------------
 ! c &L= a                           f0 <- λx0.b0
 &L{f(c0), g(c1)}                    f1 <- λx1.b1
                                     x  <- &L{x0, x1}
                                     ! b &L= body; t
```

**Cloning a lambda** (`DUP-LAM`) gives each copy its own variable but keeps the body shared, with the original variable replaced by a superposition of the two new ones. Computation in the shared body is thus done once, until the two copies really differ. Meanwhile, the new variables occur in the shared body, i.e., outside their lambdas. These variables temporarily escape lexical scope, so they are global.

**Node labels** decide what happens when a duplication meets a superposition (both labeled). With the same label, they annihilate, so values combine pairwise: `[&L{a, b}, &L{c, d}]` gives `[a, c]` and `[b, d]`. With different labels, they commute, which yields all combinations: `[&L{a, b}, &M{c, d}]` gives `[a, c]`, `[a, d]`, `[b, c]`, and `[b, d]`.

**Reading back** ([collapse](https://github.com/HigherOrderCO/HVM4/blob/6defdfc7dae2a3cca5dd6e74ed0612385b5646a8/docs/hvm/collapser.md)) recovers ordinary lambda terms from a result that may still hold duplications and superpositions. It clones the duplications away, lifts superpositions to the top, and enumerates their branches. The enumeration is breadth-first, so even infinitely many alternatives can be listed lazily.

Superposition thus turns alternatives into first-class data: a function can be applied to many candidates at once, and computation that doesn't depend on the choice can be done once, not repeated for each alternative.

## Issues with incremental cloning

Duplicator nodes behave like ordinary copying only under certain conditions; otherwise, the net still reduces in a well-defined way, but the result may be wrong as a lambda term. The trouble comes from cloning a function that itself clones its variable: duplicators of different origin meet and annihilate, whereas they should commute in order to preserve the desired semantics, but without further information nothing tells them apart. An example is `map` cloning the function for each element, with `λx. x + x` as the function cloning its variable (see [Bend1 docs](https://github.com/bendlang/bend/blob/0945efcafa84b399e23534d9d5c0194b97168f2a/docs/dups-and-sups.md)). Cloning plain data is safe, and so is cloning a function that does no cloning itself. First-order code, including loops and recursion, is thus unaffected.

Several remedies were considered:

- *Labels* to let distinct duplicators commute, which narrows the problem (HVM2 has no labels, only a single kind of duplicator).
- *Bookkeeping nodes*, as in Lamping's algorithm, to track nesting at run time. This is general, but reportedly costly.
- *Typing discipline* to reject the unsafe cases by static checks, possibly with bookkeeping as a fallback.

## Parallel evaluation

**Order does not matter.** A node has one principal port, so it belongs to at most one active pair, and at most one rule applies to each pair (a lookup table by node kinds). Rewrites of different pairs therefore do not conflict, which gives [strong confluence](<https://en.wikipedia.org/wiki/Confluence_(abstract_rewriting)#Strong_confluence>): the result and the number of rewrites are independent of the ordering, if every pair gets rewritten. Scheduling becomes a matter of performance, not correctness, and the evaluation loop can be simple: keep a set of active pairs and rewrite them until none is left.

**Ownership is implicit.** By linearity, a thread holding an active pair owns both sides, so it can read and write those nodes without locks. Memory can be freed as it is consumed, and unused values are erased step by step, also in parallel, so no global garbage collection is needed.

**Only wire references need synchronization.** Two rewrites, potentially in different threads, may share a wire, and each rewrites its end concurrently. HVM2 resolves this with a *substitution map*: one slot per variable, updated with a single atomic exchange. The first thread places its end in the slot; the second picks it up and continues. If both ends turn out to be nodes, they form a new active pair. This is [lock-free](https://en.wikipedia.org/wiki/Non-blocking_algorithm), and any arrival order leads to an equivalent net. Coordination thus shrinks to single-use, two-party meeting points.

**Effects stay outside.** Only pure code runs in parallel. In HVM2, effects are handled outside the rewriting, one at a time: the net reduces to a request with a [continuation](https://en.wikipedia.org/wiki/Continuation), then the host performs it and resumes with the result.

## Efficient execution on CPU and GPU

The model provides independence, but locality and grouping of work have to be engineered. Some techniques from HVM2<sup><a href="#note-1">1</a></sup> are discussed below.

**Compact memory representation.** Principal ports are left implicit: a node is just its two auxiliary ports, whereas its kind is stored in the reference to it. A node thus fits into one machine word, so ordinary atomic operations suffice. Similarly, an active pair is just two such references, fitting into one word, which can be handed over in one atomic operation.

**Pragmatic extensions.** Some additions are not needed for expressiveness, only for speed. Machine-native numbers and operations on them replace expensive [Church encoding](https://en.wikipedia.org/wiki/Church_encoding) (numbers as functions). Global definitions are expanded in one step, which makes calls cheap by eliminating incremental copying of the code. They are unfolded only when interacted with, which brings some laziness to the eager setting. A reference to a definition can be copied as is, as long as the definition does not contain duplicators (even indirectly, see Issues with incremental cloning above); otherwise, it is expanded first.

**Work distribution on CPU** is done by [work stealing](https://en.wikipedia.org/wiki/Work_stealing). Each thread uses its own bag of active pairs from one end, and idle threads steal them from the other. The oldest pair goes first, since it is likely the largest independent chunk, and there is little contention.

**On GPU**, threads run in blocks, and three more concerns arise:

- *Local memory.* Threads work in fast scratch memory within their block. A node escaping to another block is replaced by placeholders, resolved later like [futures](https://en.wikipedia.org/wiki/Futures_and_promises), so local work can go on without waiting.
- *Uneven work.* Work is rebalanced often within a block, by fast shared-memory operations, but across blocks only between kernel runs (launches of the GPU code) by transposing the global grid of active pairs, as global synchronization is costly.
- *Heterogeneous work.* Within a block, groups of threads execute the same instruction at a time ([SIMT](https://en.wikipedia.org/wiki/Single_instruction,_multiple_threads)), so doing different things effectively serializes them. Hence only specially marked recursive calls are passed between threads, to keep the work similar.

## Trade-offs and limits

**Eager vs. lazy.** Eager evaluation is simple to parallelize, but it may do unneeded computation, and unguarded recursion does not terminate: a recursive call in a branch unfolds even if the branch is not taken, unless moved to a separate definition. So even with sharing, evaluation is not yet truly optimal. Lazy evaluation does only the needed computation, but finding it requires navigating from the root of the graph, which complicates parallel scheduling.

**Optimality is defined narrowly.** It concerns only the number of function applications (a shared one counts once), not the total cost. The copying involved can cost vastly more, but this is [argued](https://arxiv.org/abs/1701.04240) to be inherent to lambda terms, not a flaw of the technique: any other would have to copy at least as much. Bookkeeping, where needed, comes on top, and how much all this matters in practice remains unclear (see [talk](https://www.youtube.com/watch?v=PqufdZ5skWQ)).

**Not every program benefits.** There is implicit parallelism only if the algorithm allows for it, so inherently sequential code gains little. Each rewrite also carries a constant overhead: lacking specific optimizations, plain loops favor conventional compiled code. The best fit for HVM is heavily higher-order or allocation-heavy code.

**Maturity.** HVM is a research prototype; HVM2, for instance, is based on a 32-bit architecture, so it is limited in address space and number width. At the time of writing, Bend has moved away from interaction nets, giving up optimal sharing for fast sequential code (cf. [#93](Overview-of-Bend); see [talk](https://www.youtube.com/watch?v=PqufdZ5skWQ)).

## Notes

1. <a id="note-1"></a>V. Taelin, [HVM2: A Parallel Evaluator for Interaction Combinators](https://github.com/HigherOrderCO/HVM2/blob/654276018084b8f44a22b562dd68ab18583bfb5b/paper/HVM2.pdf), Higher Order Company, 2024 (work in progress).

## Key points

The most interesting and relevant points from this exploration:

- **Computation as local graph rewriting**: a program can be a graph that evolves by small, local rules, with no call stack or other central control. Parallelism then follows from the program's structure rather than being added explicitly.
- **A tiny universal core**: three kinds of nodes and two symmetric patterns of interaction, where matching nodes cancel out and non-matching ones pass through and copy each other, suffice to express any computation while preserving its parallelism.
- **Order independence by construction**: if each node can take part in at most one rewrite at a time, and at most one rule applies to it, rewrites never conflict. The result and the total amount of work are then the same in any order, so scheduling affects performance, not correctness.
- **Ownership from linearity**: when every value is used at most once, and copying is an explicit step, whoever performs a rewrite exclusively owns the data involved. It can thus update the data without locks and free it once consumed, with no need for global garbage collection.
- **Synchronization as a one-time handover**: when two parallel rewrites share a wire, neither can reconnect it alone. A single atomic exchange settles it: whoever comes first leaves its new end and moves on, and the second picks it up and connects the two, with the same outcome either way.
- **Alternatives as first-class data**: copying, which puts one value in many places, has a natural dual, superposition, which puts many values in one place. A function can thus be applied to many alternatives at once, doing the work that doesn't depend on the choice only once.
- **Effects as requests to the host**: pure code reduces to a description of an effect paired with a continuation; the host performs the effect and resumes the code with the result. Evaluation itself thus stays pure and free to run in parallel.
