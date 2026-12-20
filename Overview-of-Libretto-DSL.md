This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/69).

[Libretto](https://github.com/TomasMikula/libretto) is a _declarative_ concurrency and stream processing library for Scala. Libretto adopts a _highly concurrent_ programming model based on the principles of _locality_ and _linearity_. Libretto programs are strongly typed with interaction interfaces represented via [session types](https://en.wikipedia.org/wiki/Session_type).<sup><a href="#note-1">1</a></sup>

Being concurrent by design, it achieves seamless _automatic concurrency restricted only by natural causal dependencies_. Indeed, in Libretto, there are neither special-purpose control flow operators nor imperative-style concurrency primitives. Libretto programs are _maximally concurrent by default_; forcing sequentiality requires introducing explicit causal dependencies.

The _principle of locality_ manifests itself in that interactions within Libretto programs are explicitly reflected in type signatures and can only occur with the immediate surroundings, i.e. there is _no action at a distance_ such as through callbacks, indirection, resource capture, or side effects.

The _principle of linearity_ states that each resource (value) in a Libretto program must be consumed _exactly once_. (This is inspired by the [linear logic](https://en.wikipedia.org/wiki/Linear_logic), wich is adopted by Libretto with a twist of interpreting the multiplicative conjunction in a concurrent fashion.) Linear resources in a type-safe program cannot be implicitly cloned or dropped, though some types can be marked as safe for duplication.

Libretto programs are interpreted as pure values, i.e. as computation descriptions/blueprints. Expressed in Scala code, a Libretto program first gets assembled into a description/blueprint of the program (in a form of an abstract syntax tree), which is then can be executed by an interpreter (which, in principle, can be a code generator). Thus, there are two distinct stages: assembly time and execution time.

Libretto programs that are expressed in a [point-free notation](https://en.wikipedia.org/wiki/Tacit_programming) are statically-checked for linearity, even though the host language (Scala) does not have direct support for linear types; linearity checking of Libretto's lambda-expressions (pointful notation) is performed at assembly time, wich may cause assembly-time errors. In any case, non-linear Libretto program descriptions are unrepresentable, i.e. Libretto programs are _linear by construction_.

Libretto supports _recursive data types and computations_, and its expressive power allows naturally building _custom streams and dynamic dataflow topologies_ directly from declarative primitives, without having to resort to low-level imperative programming.

Libretto is actually a hierarchy of DSLs, which is rooted in Puro. Puro is the core DSL, the "pure" part of Libretto, where "pure" means absence of Scala functions inside. The main extension of Puro is Scaletto, which supports manipulating Scala values via pure Scala functions. Scaletto allows wrapping Scala objects as Libretto resources, manipulating those objects with wrapped Scala functions, even performing effects on those objects and making (appropriately marked) thread-blocking Scala calls, though such effectful programming is strongly discouraged in Libretto.

Libretto programs are composed of concurrent components represented as _linear functions_ (also called Libretto arrows). Each linear function defines an _in-port_ and an _out-port_, which represent its _interaction interface_. Libretto linear functions' type has the following form: `A -⚬ B`, where `A` and `B` are the types of in- and out-port, respectively. It is important to note that _data may flow in both directions_ through each port; however the distinction between in- and out-ports must be respected when composing linear functions together. Although a component can only have one in- and one out-port, each port can be of composite type and thus effectively represent multiple ports combined together. 

Port types in Libretto are used to define the interface of interaction between components, and the role of a port, e.g. direction of data flow, depends whether it is used an an in- or out-port. Ports are, in general, linear resources, which are subject to linearity constraints. Therefore, each port must be connected _exactly once_. Moreover, a port must be used for interaction _exactly once_, though port types may be recursive and thus enable recurring interaction in a recursive manner. In fact, port types in Libretto is a form of [session types](https://en.wikipedia.org/wiki/Session_type).

Ports can be composed together to form a composite type using the following basic primitives: concurrent pair `|*|`, producer choice `|+|`, and consumer choice `|&|`. A _concurrent pair_ combines two ports that _both_ are used for interaction independently; the _producer and consumer choice_ primitives denote an interaction that happens _exclusively through one_ of the ports. The producer choice represents positive control flow direction, i.e. the out-port deciding which of the ports to interact through and the in-port is obliged to handle the choice; the consumer choice — negative control flow direction, i.e. the in-port deciding and the out-port handling the choice. The port composition primitives enjoy some nice algebraic properties, e.g. `|*|` is associative and commutative and distributed over `|+|` and `|&|` from left and right.

Libretto functions can be composed together in a number of useful ways. The _sequential composition_ forms a linear function by connecting the out-port of one linear function to the in-port of the same type of the other linear function: 
```scala
def andThen[A, B, C](f: A -⚬ B, g: B -⚬ C): A -⚬ C
```
which has a convenient infix alias `>` (`f > g` being equivalent to `andThen(f, g)`). 

The _parallel composition_ forms a linear function by putting a pair of linear functions alongside each other combining their in- and out-port into concurrent pairs:
```scala
def par[A, B, C, D](f: A -⚬ B, g: C -⚬ D,): (A |*| C) -⚬ (B |*| D)
```

There are also primitives for introducing and handling producer and consumer choices:
```scala
def injectL[A, B]: A -⚬ (A |+| B)
def injectR[A, B]: B -⚬ (A |+| B)
def either [A, B, C](f: A -⚬ C, g: B -⚬ C): (A |+| B) -⚬ C

def chooseL[A, B]: (A |&| B) -⚬ A
def chooseR[A, B]: (A |&| B) -⚬ B
def choice[A, B, C](f: A -⚬ B, g: A -⚬ C): A -⚬ (B |&| C)
```

This is also the _identity function_, which simply wires its in-port to its out-port, relaying data unchanged: `id[A]: A -⚬ A`; it is trivial, but comes useful in certain function compositions.

There is a special port type `One` that acts as a unit type and represents a no-flow port, i.e. there is no data/control flow in either direction; it is also trivial, but again comes useful in certain function compositions. Since `One` is a no-flow port, it does not introduce any causal dependency. `One`-typed ports can be freely added and removed using the following primitives:
```scala
def introFst[A]: A -⚬ (One |*| A)
def introSnd[A]: A -⚬ (A |*| One)
def elimFst[A]: (One |*| A) -⚬ A
def elimSnd[A]: (A |*| One) -⚬ A
```

There are four special port types called _signals_ for inducing causal dependencies without any associated data payload. They can serve as a notification that a certain event has happened. There are four types of signals that are classified based on the direction of signal flow and whether they can be dismissed (explicitly ignored). The following table summarizes the signal classification:

|                                               | Non-dismissible | Dismissible |
| --------------------------------------------- | --------------- | ----------- |
| **Positive direction** (to the right of `-⚬`) | `Done`          | `Ping`      |
| **Negative direction** (to the left of `-⚬`)  | `Need`          | `Pong`      |

Positively directed signals `Done` and `Ping` roughly correspond to futures, whereas negative ones `Need` and `Pong` — to promises. There are primitive components (`done`, `need`, `ping`, and `pong`) that fire a signal immediately. Non-dismissible signals `Done` and `Need` represent an obligation to wait for a certain event, whereas dismissible signals `Ping` and `Pong` are simply extra notifications that can be freely dismissed. The following primitives are defined for working with signals:
```scala
def done: One -⚬ Done
def need: Need -⚬ One
def ping: One -⚬ Ping
def pong: Pong -⚬ One

def dismissPing: Ping -⚬ One
def dismissPong: One -⚬ Pong

def fork     : Done -⚬ (Done |*| Done)
def forkPing : Ping -⚬ (Ping |*| Ping)
def forkNeed : (Need |*| Need) -⚬ Need
def forkPong : (Pong |*| Pong) -⚬ Pong

def join     : (Done |*| Done) -⚬ Done
def joinPing : (Ping |*| Ping) -⚬ Ping
def joinNeed : Need -⚬ (Need |*| Need)
def joinPong : Pong -⚬ (Pong |*| Pong)

def lInvertSignal   : One -⚬ (Need |*| Done)
def rInvertSignal   : (Done |*| Need) -⚬ One
def rInvertPingPong : (Ping |*| Pong) -⚬ One
def lInvertPongPing : One -⚬ (Pong |*| Ping)
```

Libretto also allows _racing_ signals against each other in order to test which of the concurrent signals arrived first. Since the order of concurrently occurring events is uncertain, the outcome of racing introduced non-determinism. There are corresponding primitives for both dismissible and non-dismissible signals:
```scala
def racePair   : (Ping |*| Ping) -⚬ (One |+| One)
def selectPair : (One |&| One) -⚬ (Pong |*| Pong)

def raceDone   : (Done |*| Done) -⚬ (Done |+| Done)
def selectNeed : (Need |&| Need) -⚬ (Need |*| Need)
```

Most of the basic Libretto types represent an inverse of each other w.r.t. the flow direction, e.g. `Done` and `Need`, `Ping` and `Pong`. In fact, any port type in Libretto has its negative dual, e.g. `Done |*| Ping` and `Need |*| Pong`, producer and consumer choices (`|+|` and `|&|`) are also inverses of each other with inversion of arguments. So Libretto provides a _universal inversion_ type constructor `-[_]`, which can be used to convert any port type `A` into its inverse `-[A]`, which can be referred to as a _demand_ for `A`. Libretto takes advantage of negative types to avoid callbacks. There are some primitive operations for working with inverses:
```scala
def demand[A]: One -⚬ (-[A] |*| A)
def supply[A]: (A |*| -[A]) -⚬ One

def demandSeparately[A, B] : -[A |*| B] -⚬ (-[A] |*| -[B])
def demandTogether[A, B]   : (-[A] |*| -[B]) -⚬ -[A |*| B]
```

Libretto supports type and function recursion. To define recursive port-types, Libretto provides a recursive type constructor `Rec[F[_]]` primitive, as well as operations to hide and expand levels of recursion:
```scala
type Rec[F[_]]
def pack[F[_]]: F[Rec[F]] -⚬ Rec[F]
def unpack[F[_]]: Rec[F] -⚬ F[Rec[F]]
```

`Rec` is analogous to the [Fix](https://hackage.haskell.org/package/data-fix-0.3.4/docs/Data-Fix.html) type constructor in Haskell and can be thought of as a recursive type alias: `type Rec[F[_]] = F[Rec[F]]`. 

In order to work with such recursive structures, Libretto supports recursive functions, as well. Recursive functions can be defined the primitive `rec` function:
```scala
def rec[A, B](f: (A -⚬ B) => (A -⚬ B)): A -⚬ B
```
which has a fix-point semantics, namely if converts a Scala function `f` that constructs the desired linear function given a linear function of the same signature provided by `rec` for recursively handling substructures.

Libretto provides standard types representing recurring interaction with uni-directional flow control `LList` and its dual `Endless`, as well as with bi-directional flow control `Stream`/`Source` and their duals `Drain`/`Sink`:
```scala
//   LList[T]   ≈                       One  |+| (  T  |*| List[T]   )
//   Endless[T] ≈                       One  |&| (  T  |*| Endless[T])
//   Stream[T]  ≈             Done |+| (Done |&| (  T  |*| Stream[T] ))
//   Source[T]  ≈             Done |&| (Done |+| (  T  |*| Source[T] ))
//   Drain [T]  ≈             Need |+| (Need |&| (-[T] |*| Drain[T]  ))
//   Sink  [T]  ≈             Need |&| (Need |+| (-[T] |*| Sink[T]   ))
type LList[T]   = Rec[[X] =>>           One  |+| (  T  |*| X         ) ]
type Endless[T] = Rec[[X] =>>           One  |&| (  T  |*| X         ) ]
type Stream[T]  = Rec[[X] =>> Done |+| (Done |&| (  T  |*| X         ))]
type Source[T]  = Rec[[X] =>> Done |&| (Done |+| (  T  |*| X         ))]
type Drain [T]  = Rec[[X] =>> Need |+| (Need |&| (-[T] |*| X         ))]
type Sink  [T]  = Rec[[X] =>> Need |&| (Need |+| (-[T] |*| X         ))]
```

Since expressing programs using only point-free notation quickly becomes tedious and obscure, Libretto also provides _lambda-expression syntax_ `λ` for constructing linear functions using named arguments, i.e. in pointful notation. Essentially, it converts a pointful Scala function into a corresponding point-free Libretto linear function _at assembly time_. It basically works by wrapping each Libretto type `A` into an auxiliary type `$[A]`, so that the Scala function does not have access to a value of type `A`, and takes a Scala function of type `$[A] => $[B]`, which has to construct an expression of type `$[B]` from an expression of type `$[A]`. The  `λ` implementation then analyzes the resulting `$[B]` expression and infers a (point-free) Libretto function `A -⚬ B`. The wrapper `$[_]` supports convenience operations corresponding to Libretto primitives. This is referred to as the _delambdification technique_.

The lambda-expression syntax has the following Scala definition:
```scala
def λ[A, B](f: $[A] => $[B]): A -⚬ B
```

There is also an interesting piece of syntax called `producing`, which is similar to `λ`, except it introduces variables that stand for the out-ports instead of the in-ports. The out-ports are represented with another wrapper type `??[_]`, which supports the "assignment" operation `:=` to connect the out-port to an in-port of the same type. These (purely syntactic) constructs can be used to construct a linear function of type `A -⚬ B` as follows:
```scala
λ { (a: $[A]) =>
  producing { (b: ??[B]) =>
    // Here we can work from both ends until we "connect all the loose ends."
    // We may transform `a` to `x: $[X]`
    val x = f(a)
    // and `b` to `y: ??[X]`
    val y = g(b)
    // and then connect them
    y := x
  }
}
```

Apart from that, linear functions in Libretto are first-class objects, so they can be passed to or returned from other linear functions, so-called higher-order functions. Unlike linear function, which have the type form `A -⚬ B`, _function objects_, which represent linear functions as a resource in a running program, have the type of form `A =⚬ B`. A function object are linear resources, and, therefore, are subject to linearity constraints, i.e. each function object has to be consumed _exactly once_. Internally, function objects in Libretto are defined via inversion as follows:
```scala
type =⚬[A, B] = -[A] |*| B
```

There are the following primitives for introducing and eliminating function objects:
```scala
def curry[A, B, C](f: (A |*| B) -⚬ C): A -⚬ (B =⚬ C)
def eval[A, B]: ((A =⚬ B) |*| A) -⚬ B
```

There is also a form of lambda-expression syntax `λ.closure` for constructing function objects defined as follows:
```scala
def closure[A, B](f: $[A] => $[B]): $[A =⚬ B]
```

Libretto programs have a natural _graphical representation_, so they can be visualized while preserving close correspondence between code and graphical representations. Below is an example of such visualization:

![Image](images/Overview-of-Libretto-DSL/1.png)

_(Image source: https://continuously.dev/presentations/Concurrent-All-The-Way-Down_20230606.pdf)_

## Notes

1. <a id="note-1"></a>For introduction to Libretto, see the [tutorial](https://continuously.dev/libretto/docs/latest/tutorial/basics.html).

## Key points

The most interesting and relevant points from this exploration:

- **Concurrent by default**: everything runs concurrently unless causally dependent, so no construct is needed to introduce concurrency; it is sequential order that must be asked for, by adding an explicit causal dependency.
- **No action at a distance**: a component interacts only with what it is directly connected to, and its type shows all of its interactions; callbacks, captured references, and side effects would break this.
- **Linearity of interaction**: each end of a connection must be used exactly once, so no interaction can be accidentally dropped or duplicated, and no pending obligation forgotten.
- **Interfaces as protocols**: the type of a connection describes the whole interaction through it, built from just a few constructs: independent parts proceeding concurrently, a choice made by a specified side, and recursion. This is enough to define streams with flow control rather than build them in.
- **Demands as values**: every interface type has a dual with all directions of flow reversed, so a demand for a value is itself a value that can be passed around and fulfilled later. This replaces callbacks, and even a function value is just a demand for its input paired with its output.
- **Composition independent of data flow**: components compose like functions, from input to output, yet data and control can flow both ways through each connection, so two-way protocols compose as simply as functions do.
- **Causality without data**: dataless signals express that one event must wait for another, separately from any data exchange; their types distinguish obligations that must be awaited from notifications that may be ignored.
- **Explicit racing**: nondeterminism is introduced by a dedicated primitive that observes which of two concurrent signals arrived first and turns the outcome into an ordinary choice to handle.
- **Programs as descriptions**: code first assembles a description of the program, which is then executed separately; this allows checking linearity before execution, even though the host language has no linear types.
- **Diagram-like core, familiar syntax**: at the core, programs are compositions of components without named variables, which map closely to diagrams; since this style quickly becomes obscure, ordinary-looking lambda expressions are translated into it.
