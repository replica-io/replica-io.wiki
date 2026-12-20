This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/60).

[Varda](https://hal.science/hal-04015827) is a research language and an approach to formalizing the architecture of distributed systems in terms of components, their interfaces, and orchestration logic. It is focused on ensuring correctness of high-level system specifications while providing high performance with fine control over runtime properties. It allows formally define the constituent components of a distributed system, interfaces between those components, and their physical or logical placement within the system. The Varda compiler is supposed to statically check the architecture description and generate the interaction code.

Distributed systems in Varda are represented as interconnected components communicating by sending messages through _channels_. Individual components are called _activations_, which are instances of _schemas_, specifications of component interaction interfaces. Activations are the smallest units of distribution and concurrency, i.e. computations within individual activations are sequential. Components may contain sub-components, and groups of activations can be created enclosed into so-called _interception_ scopes that can alter communication between the enclosed activations and the rest of the system.

Communication interfaces in schemas are expressed in terms of _signature_, _protocol_, and _port_ descriptions. _Signatures_ define names and types of messages that components can exchange, using declarative types and imperatively expressed safety assertions. _Protocols_ define allowed sequencing (type and order) of messages, expressed in binary [_session types_](https://en.wikipedia.org/wiki/Session_type). _Ports_ define named communication entry and exit points, associated with a specific protocol. Schemas can also have _procedural interfaces_ binding to _implementations_, external black-box executable components.

Component activations can establish typed communication sessions between each other through their ports connected with channels. The communication sessions are dynamic instances of the specific protocols statically attached to channels and ports at the type level. Channels in Varda are asymmetrical: they have an active and passive ends; bidirectional channels can be constructed by specifying union types for the ends. Channels are _first-class values_, so they can be exchanged in messages. _Network assumptions_ can be expressed in architecture descriptions as channel properties (reliable and ordered by default). Messages are strongly typed, with support for subtyping, but serializable types can be conveniently sent directly, thanks to _auto-boxing_. There are the following communication primitives in Varda:
 - asynchronous fire-and-forget sending of messages;
 - asynchronous receiving of messages with callbacks or with the `receive` call;
 - nondeterministic session branching;
 - recursive protocols.

The generic _interception_ mechanism allows grouping and scoping activations with controlling sessions establishment and message exchange between the intercepted and external activations. Interceptions can arbitrarily interfere with communication across its scope by altering, delaying, or forwarding sessions and messages, though they cannot arbitrarily change protocol types. Interception logic is expressed as generic schema using method annotations. It allows achieving:
 - message redirection,
 - dynamically constraining the communication topology (access control),
 - encapsulation of messages and piggy-backing metadata,
 - changing communication behavior,
 - any combination of the above.

Dynamic behavior in Varda is expressed in a Turing-complete imperative _orchestration_ sub-language, which concerns with runtime interactions between components. It provides means for spawning activations and interconnecting their ports with channels, maintaining local state, sending messages, invoking implementations, etc. The orchestration performs static and runtime checks and automatically generates interaction glue code.

## Key points

The most interesting and relevant points from this exploration:

- **Architecture as code**: the system's components, their interfaces, placement, and interactions are described in a formal language, from which a compiler both checks the design and generates the communication code, instead of leaving the architecture implicit in handwritten glue.
- **Orchestration apart from computation**: creating components, connecting them, and exchanging messages is expressed separately from the computation inside them, which plugs in as opaque external implementations behind declared interfaces.
- **Concurrency only between components**: each component instance runs sequentially and is the smallest unit of both concurrency and distribution, so all concurrency is confined to communication between instances.
- **Protocols as types**: the allowed order and types of messages between two parties are specified as a session type of the channel connecting them, so a component's interface captures its communication behavior, not only its message formats, and conformance can be checked statically.
- **Channels as first-class values**: channels can themselves be sent in messages, so the communication topology can change at run time while staying typed.
- **Explicit network assumptions**: guarantees such as reliability and ordering can be specified per channel as part of the architecture, rather than fixed globally or buried in the implementation.
- **Interception scopes**: a group of components can be enclosed in a scope whose generic logic mediates all communication crossing its boundary, without being able to arbitrarily change the protocols. This single mechanism can express redirection, access control, or added metadata separately from the components' own logic.
