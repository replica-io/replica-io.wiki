This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/101).

[Unison](https://www.unison-lang.org/) is a statically typed, strictly evaluated functional language, written in direct style, with effects tracked in types. It started as an attempt to rethink programming from first principles ([2019 talk](https://thestrangeloop.com/2019/unison-a-new-distributed-programming-language.html)), including how code is stored, versioned, and deployed. The language is general-purpose and open source, and reached version 1.0 in November 2025; Unison Cloud is a platform for running distributed programs written in it.

Two ideas set it apart. First, [code is *content-addressed*](https://www.unison-lang.org/docs/the-big-idea/): a definition is identified by a hash of its content, not by its name. Second, effectful code is written against *abilities* (algebraic effects): interfaces whose meaning is given separately, by handlers. The two complement each other: the hash fixes *what* a computation is, whereas abilities state *what it needs from its context*. The hash makes code transferable, while abilities leave open how those needs are met. Together, they make a computation a self-contained value, which can be moved, cached, stored, and reinterpreted.

## Identity by content

**Code as a database.** Code is stored as normalized syntax trees ([ASTs](https://en.wikipedia.org/wiki/Abstract_syntax_tree)) in a database (the *codebase*), not as text files; text is only a view for editing. To change a definition, one pulls it into a scratch file and edits it in the usual editor; a codebase manager then typechecks it and stores the result. The text form is recovered from the tree with the current names labeling the hashes (formatting and ordinary comments are not part of the code). A consequence is dedicated tooling in place of the usual Git and other file-based tools.

**Hashing.** A definition is normalized before hashing: variables are replaced by their positions, and dependencies by their hashes. Names are separate metadata pointing to hashes; one hash may have several names, or none. As a hash covers the hashes of all dependencies, it pins down the whole graph of transitive dependencies, as in a [Merkle DAG](https://en.wikipedia.org/wiki/Merkle_tree). Git and [Nix](https://en.wikipedia.org/wiki/Nix_(package_manager)) build on the same idea, but for files and packages rather than single definitions. Mutually recursive definitions cannot be hashed one after another, as each refers to the others, so they are hashed together as one unit and told apart by index.

**Types** come in two kinds. *Structural* types are considered the same if they have the same shape, which suits abstract types: `Maybe` and `Optional` are then treated as one type. *Unique* types, the default, carry meaning beyond their shape, which suits domain types: two types of the same shape may mean different things. For a unique type, a freshly generated ID goes into the hash; the name only helps to find and reuse that ID when the type is redefined.

**Equality is syntactic.** Equal hashes imply the same behavior, but not necessarily the other way round: the same behavior written differently gives a different hash. This cannot be avoided in general, as behavioral equivalence is undecidable.

Identity is thus separated from naming: a name is a local, changeable opinion about an immutable thing.

## Benefits of immutability

Since the content behind a hash cannot change, much of the usual machinery around code gets simpler:

- **Caches need no invalidation.** Results of parsing, typechecking, and deterministic tests are keyed by hash. A changed definition is simply a new key, while the old entries stay valid; a test reruns only if its code or a dependency has changed.
- **There are no builds in the usual sense**: the codebase also serves as a shared compilation cache. A definition is typechecked once, on being added. Its type is stored and hashed with it, so others who trust the source need not check it again.
- **Typical dependency conflicts disappear.** Different versions coexist, as they do not compete for a name, so the [diamond dependency](https://en.wikipedia.org/wiki/Dependency_hell) problem turns into ordinary duplication. Two versions of a type are just two distinct types: both can be used at once, with a function to convert between them, if needed.
- **Renames are instant and non-breaking.** Only metadata changes, since dependents refer to the hash.
- **Any value can be stored and loaded without extra encoders**, functions included (but not live resources such as open handles), because a hash means the same thing at loading as at storing. References into storage are typed natively within the language, with no separate schema. However, stored values keep the old version when their type changes, so migration is up to the programmer, e.g., by versioning types and converting explicitly.

The common thread is immutability. Moreover, the set of hash → definition pairs only grows. Its copies can therefore be shared, cached, and merged without coordination: in effect, it is a grow-only [CRDT](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type) (cf. the [CALM theorem](https://arxiv.org/abs/1901.01930)). Only names may need agreement.

## Change on top of immutability

Definitions never change, but programs do, so something has to reflect changes: the mapping from names to hashes.

**Namespaces.** Such mappings are organized in [namespaces](https://www.unison-lang.org/docs/tooling/projects-codebase-organization/), which are local and independent: an update in one does not affect the others. A project has branches, each with its own mapping, and its dependencies live in a dedicated namespace within. A library, in turn, carries its own dependencies.

**Updates.** Updating a definition creates new versions of everything in the same namespace that depends on it, with new hashes and hence new cache keys. As long as types still fit, this is done automatically. Otherwise, the affected definitions are handed back as a to-do list, to be fixed on a temporary branch, so the main one stays consistent. Library upgrades work the same way. This is the flip side of pinning: a fix in a deep dependency reaches its users only once each library on the way has been updated in turn.

**Version control** compares normalized definitions, not text, so formatting, ordering, or moving code around causes no conflicts. A merge conflict means that both sides changed the same definition in different ways; changes merely propagated from a dependency do not count. A conflict-free merge may fail to typecheck, though, e.g., if one side changes the type of a definition that the other side starts using.

This confines mutability to the name → hash mapping.

## Abilities

Abilities are Unison’s version of [algebraic effects with handlers](https://www.unison-lang.org/docs/language-reference/abilities-and-ability-handlers/) (cf. [#92](Overview-of-algebraic-effects-and-capability-based-direct-style)), influenced by [Frank](https://github.com/frank-lang/frank). An ability declares operations; a handler gives them meaning, receiving each request together with its [continuation](https://en.wikipedia.org/wiki/Continuation), which it may resume any number of times. A handler may interpret one ability in terms of others, down to the built-in `IO`, which only the runtime handles.

Abilities belong to the type of the function, not of its result, and higher-order functions pass the abilities of their arguments through. Unlike in Frank, functions are generic over abilities by means of ordinary type variables, and an empty set of abilities means pure rather than “whatever the context allows”. As evaluation is strict, effects happen as soon as an expression is evaluated, so a computation is passed to a handler (or sent to a location, see below) unevaluated, as a [thunk](https://en.wikipedia.org/wiki/Thunk).

Code is thus written against ability interfaces, and its meaning is chosen later. Together with the means to move code (see below), this is what lets distributed computing be provided as a library rather than a language feature.

## Moving code

**Syncing by hash.** To send a computation, one ships its compiled form, in which dependencies appear as hashes; the receiver asks for those it lacks, then caches them. This may take several round trips at first, but later only the new ones need to be transmitted. Any peer holding the code can serve it, as content can be verified against its hash (the compiled form has a hash of its own). Deployment and [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) both reduce to “run this computation there”, with no separate packaging step. A computation also takes along the data it captures, though, so large or secret values may travel unintentionally.

**Old versions keep running.** In a rolling upgrade, new calls use the new hashes, while old ones finish undisturbed. This is safe, but different versions may coexist and have to interoperate.

**Sandboxing.** Types limit what the sender’s code can do, but they do not suffice across a trust boundary: the sender’s typechecker is not the receiver’s. Received code can therefore be checked at run time, by scanning its transitive dependencies for built-in operations that are not allowed.

## Distribution as an ability

Once code can move, a program still has to say what should run where, and to get the results back. In Unison, this takes no special language construct, only another ability. `Remote` is such an ability: it lets a program [start a computation at a location](https://www.unison.cloud/docs/core-concepts/) and await its result.

**Tasks.** `forkAt` starts a computation and returns a task (cf. [future](https://en.wikipedia.org/wiki/Futures_and_promises)); `await` blocks until the result is there, in direct style. Failures surface on awaiting: raised by default, or returned as a value.

**Locations.** A location may stand for one node or a whole region. Its type, `Location g`, lists the abilities `g` available there, so sending code that needs more abilities does not typecheck.

**Structured concurrency.** Tasks form a tree: when a task completes, its still-running subtasks are canceled (cf. [structured concurrency](https://en.wikipedia.org/wiki/Structured_concurrency)). `forkAt` itself is built from a lower-level, unstructured primitive, [`detachAt`](https://github.com/unisonweb/oss-transcripts/blob/06574714092f35d2905cd545d5b097bb72bde6e4/src/unison/cloud/scratch.u), along with scopes, finalizers, and promises; racing, parallel map, etc. are ordinary functions on top of that. However, finalizers are lost if their location crashes, so they cannot reliably release remote resources.

**Interpreters and policies.** The same program can be run by different handlers: sequentially and deterministically for tests, on local threads, or in the cloud. Policies such as retries can likewise be handlers wrapped around a program rather than mixed into it. This suits coarse-grained policies for a whole job, while fine-grained handling stays possible in the code.

As a result, location and authority become explicit in types, yet network details stay out of the logic.

## Distributed data

The same means can also distribute data. As in [Spark](https://en.wikipedia.org/wiki/Apache_Spark), large datasets can be spread over many nodes and processed where they reside, but here this takes only a small library on top of `Remote`.

**Remote values.** A remote value is a value that may live elsewhere and is computed or moved on demand. Any immutable structure can become distributed by [wrapping its fields as remote values](https://www.unison-lang.org/articles/distributed-datasets/). A tree whose branches are remote values, for example, can span many nodes and exceed the memory of any one, while operations on it keep nearly the shape of their local in-memory versions.

**Moving computation to data.** On a remote value, `map` sends the function to the data, whereas `get` brings the data to the caller. Thus `get (map f v)` and `f (get v)` give the same result but differ in what travels. This works because a remote value is represented as a function taking a continuation: `map` adds the function to the continuation, which runs at the data before the result travels back.

**Laziness and parallelism.** Nothing runs until such a structure is reduced, and consecutive maps fuse into one pass. Parallelism can be added by divide and conquer: work is forked asynchronously to where the parts live, and the results are combined on the way back, so only reduced results cross the network.

**Memoization.** Results can be cached along the way, keyed by the hash of the computation, i.e., its code and inputs. After a small change (e.g., an incremental append), only the affected path is recomputed; unchanged parts are not even visited. This is the same principle as for build and test caches, applied to run-time data. However, it is sound only for deterministic computations (which the types do not enforce).

Where things run thus becomes a choice separate from what is computed.

## Trade-offs and limits

**Coordination is a separate concern.** Moving code and data around is largely taken care of, but partial failure, ordering, and agreement remain: the [Volturno](https://www.unison-lang.org/blog/volturno-design/) stream processor, for instance, still needs leases, heartbeats, and view changes. Agreeing on immutable code is easy; agreeing on changing state is not. What helps is that basic building blocks are provided (promises, mutable references, and transactional storage), and that such protocols can be written as ordinary libraries, without serialization and deployment code in the way.

**It is a closed world.** Both ends have to run Unison, though calling foreign code is possible. The benefits hold only inside: at the boundary, the usual concerns of encoding, versioning, and uncontrolled effects come back, and existing libraries have to be rewritten or wrapped.

## Key points

The most interesting and relevant points from this exploration:

- **Identity by content, not by name**: a definition can be identified by a hash of its normalized content, including the hashes of its dependencies. The hash then pins down exactly what the code means, while names become separate, changeable metadata.
- **Immutability removes the need for coordination**: what a content hash refers to never changes, and a store of such content only grows, so copies can be cached, shared, and merged without agreement. Mutability is confined to the mapping from names to hashes, the only part that may need coordinating.
- **Computation as a self-contained value**: if a content hash fixes what a computation is, and its effect types state what it needs from its context, it can be moved, stored, and reinterpreted like any other value.
- **One program, many interpretations**: code written against declared effects, whose meaning is supplied separately by handlers, can run unchanged in a deterministic test, on local threads, or across a cluster. Policies such as retries can wrap the program instead of being mixed into its logic.
- **Distribution as a library**: when code can be sent by hash, with missing definitions fetched on demand, running a computation elsewhere and awaiting its result is just another effect rather than a language feature. Deployment and remote calls become the same operation.
- **Locations typed by what they offer**: the type of a location can list the effects available there, so that sending it a computation that needs anything more is a compile-time error. This makes explicit where code may run and with what authority.
- **Where to compute, separate from what to compute**: the same result can be obtained by bringing the data to a function or sending the function to the data. With this choice explicit but kept out of the logic, distributed data structures can look nearly the same in code as their in-memory versions.
- **Memoization by hash of code and inputs**: the result of a computation can be reused wherever the same hash occurs, so a small change can recompute only what it affects. This is sound only if the computation is deterministic.
