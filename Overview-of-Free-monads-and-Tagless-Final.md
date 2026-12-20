This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/85).

In the realm of programming languages, [Free Monads](https://okmij.org/ftp/Computation/free-monad.html) and [Tagless Final](https://okmij.org/ftp/tagless-final/) are techniques in functional programming useful for encoding syntax of embedded DSLs, separately from the semantics. Both allow abstracting computational effects and deferring them to a specific interpretation. Free monads are applicable to so-called _initial_ encodings where computational expressions directly materialize in a form of an abstract syntax trees (ASTs), representing the program as data. On the other hand, the tagless final approach, as the name suggests, represents an alternative, the so-called _final_ style of encoding where expressions of the embedded language are represented as expressions in the host language and the resulting values standing for the denotations (meaning) of the embedded expressions.

## Free Monads

Free monads, being a [free object](https://en.wikipedia.org/wiki/Free_object) construction, provide a _canonical_ way of turning an algebraic interface into a monad. They represent computations as syntax trees built from primitive operations, with sequencing expressed through the monadic interface. The generic monadic operations are provided by the construction itself, rather than having to be implemented separately for each particular instruction set, and the resulting construction satisfies the monad laws. This separates the syntactic structure of computations from their semantics, allowing the implementation to focus on the latter.

Free monads basically allow obtaining a monad from any type constructor that is a lawful _functor_ and can be thought of as a template or factory for monads. In Haskell, that means obtaining a monad from any type constructor `f` implementing the `Functor` typeclass (i.e., supporting the `fmap` operation) without having to implement either `Monad` or `Applicative` by hand, using the `Free` monad construction:

```haskell
data Free f a where
	Pure   :: a -> Free f a
	Impure :: f (Free f a) -> Free f a

liftF :: Functor f => f a -> Free f a
liftF = Impure . fmap Pure
```

The functor type parameter `f` describes the shape of primitive operations. Individual operations represented by `f` can then be lifted into the free monad using `liftF`. The resulting value is a syntax tree for a computation, while its semantics are supplied separately by an interpreter that recursively pattern-matches on `Pure` and `Impure`. Thus the same computational syntax can be given different interpretations.

There is also _Freer monad_ that goes one step further and removes the requirement that the underlying type constructor be a functor. Instead of requiring the effect constructor to map a continuation, the freer representation stores an effect together with its continuation explicitly. This allows continuations to be composed by the freer monad construction itself and applied only when the computation is interpreted.

In Rust, free (and freer) monads can also be used to represent effectful computations as typed, composable data structures, with Rust’s algebraic data types, generics, and trait system providing much of the necessary type-level structure (e.g., see [`ordofp::free`](https://docs.rs/ordofp/latest/ordofp/free/)). This can be useful when a computation needs to be represented as a syntax tree that can be inspected, transformed, or interpreted in different ways. However, monads are only one way of achieving such reification: Rust’s enums, structs, closures, Futures, etc. may provide more idiomatic, direct representations.

## Tagless Final

Tagless Final is an approach in functional programming to implementing embedded DSLs, leveraging the host language's type system. In contrast to the traditional _initial_ approach, which _introduces_ algebraic data types as an encoding for the embedded (object) language's terms and treats their interpretation as ordinary data processing, the _final_ style _eliminates_ the need for explicit intermediate representation by treating the terms of the object language and their compositions as expressions in the host language with their values representing their semantic denotations.

Basically, the object language syntax is defined as a trait (typeclass) where each method corresponds to a form of expression in the object language, and expressions built by composing those methods are essentially host language's code, polymorphic over all interpretations. Interpreters are then implemented as instances of the trait (typeclass) specifying concrete semantics of the interpretation.

Tagless-final encodings are highly extensible: they allow adding new interpreters as well as enriching the object language without changing any of already existing interpreters or DSL programs, i.e. this approach is effective in solving the [expression problem](https://en.wikipedia.org/wiki/Expression_problem). Tagless-final interpreters don't require pattern-matching on an AST and therefore there is no associated syntax-dispatch overhead. In fact, interpretation is all that can be done with embedded terms in the final approach, so any transformation, such as optimization or reification, is implemented as a kind of interpretation, usually with explicit context, which represents the transformation's internal state.

The final approach is particularly good for embedding typed languages, as it represents the object language's types directly as types in the host language, taking advantage of the host language's type system and its type checking mechanisms, so that only well-typed terms are representable, without implementing sophisticated type analysis on type tags, requiring, other than higher-rank polymorphism and traits (typeclasses), no advanced type system features like GADTs or dependent types in the host language. The final approach is even capable of representing typing disciplines in the object language that are distinct from the one adopted in the host language, e.g. resource-sensitivity like linear types. 

There is, however, a significant difficulty when handling object language programs stored as data at run time, a so-called de-serialization problem, since it inevitably requires explicit type-checking without being able to delegate this task to the host language at compile time. Fortunately, type systems can themselves be described as embedded languages in the tagless-final style; then type-checking of a reified (e.g., de-serialized) expression in the object language and its transformation into a final encoding can be realized as a blend of an initial-style, pattern-matching interpretation of the reified AST and a final-style interpretation of the object language's type-level expressions; so the final approach can alleviate some of that difficulty preserving extensibility and partly delegating the verification of the object language's type checker itself to the host language.

Although Rust lacks direct support for higher-kinded types (HKT), which is usually relied on, much of the tagless final approach can be implemented in stable Rust, as well, taking advantage of Generic Associated Types (GATs). However, Rust's strictness, monomorphization, and limited type inference make the task more challenging, so some extra type-level and macro-level trickery may be required. Some notable examples related to the tagless-final approach include:
 - [`kurtschelfthout/finally-tagless`](https://github.com/kurtschelfthout/finally-tagless) following [Kiselyov's lecture notes](https://okmij.org/ftp/tagless-final/#course-oxford) closely, translating the examples to Rust;
 - [Hypershell](https://github.com/contextgeneric/hypershell) — not exactly tagless final, but closely related to it — representing embedded programs entirely at the type level rather than at the term level.

## Key points

The most interesting and relevant points from this exploration:

- **Effects separated from their meaning**: a program can be written against a set of abstract operations, leaving their effects to an interpreter; the same program can then be executed, simulated, tested, or analyzed by changing only the interpreter.
- **Program as data**: an effectful computation can be represented as a syntax tree of primitive operations, which can be inspected and transformed before anything runs.
- **Operation paired with its continuation**: a freer monad represents a computation as a requested operation together with an explicit continuation awaiting its result; running the continuation is then left to the interpreter.
- **Free monads provide sequencing generically**: given only the primitive operations of an embedded language, a free monad supplies the means to chain them into programs, where each step can depend on the results of the previous ones. The programs are represented as syntax trees, so only an interpreter remains to be written.
- **Language as an interface**: in the tagless final style, an embedded language is defined as a trait with a method per construct; programs are then ordinary host-language code generic over the trait, and each implementation is an interpreter, with no intermediate representation in between.
- **Extensibility in both directions**: when an embedded language is defined as an interface and its interpreters as implementations, both new constructs and new interpreters can be added without changing existing programs or interpreters.
- **Transformation as interpretation**: even without a syntax tree to manipulate, programs can be optimized or converted to data, as each such transformation is just another interpretation carrying the context it needs.
- **Type checking delegated to the host language**: mapping an embedded language's types directly to host types makes ill-typed programs unrepresentable without a custom type checker; this can enforce even disciplines the host language itself lacks, such as linear typing.
- **Computations as ordinary Rust values**: turning a computation into a value doesn't require monads; Rust's enums, closures, and futures can do so more directly.
