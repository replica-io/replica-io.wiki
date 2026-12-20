Following is an overview of the [Atlas](https://github.com/SecureSolutionsLab/Atlas) framework, as of commit [f732f64](https://github.com/SecureSolutionsLab/Atlas/tree/f732f6404c3fb3e9f0877e2e34e7edb71bb7dbb3) (April 2024). This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/30).

Atlas is a modular framework for building distributed mechanisms, such as state machine replication (SMR) and various kinds of broadcast, focused on configurability and performance. Atlas is implemented in the Rust language and provides interfaces and implementation for some common building blocks of distributed systems, such as communication, client request handling, decision log, as well as ordering, reconfiguration, log and state transfer protocols. Atlas is a relatively new project; at the time of this writing, it is under active development and still provides quite limited documentation.

### Model

 Distributed mechanisms are implemented with Atlas using OS threads communicating in [message-passing](https://en.wikipedia.org/wiki/Message_passing) style through channels; it avoids using mutable shared memory and  discourages from asynchronous programming. According to the framework's author, the code based on asynchronous runtimes like [Tokio](https://tokio.rs/) observed non-negligible performance overhead compared to the code based on native OS threads.

### Structure and Notation

Main components in Atlas spawn a thread, or a number of threads, that execute the component's logic and interact with the rest of the system using bounded buffered channels. There is usually one channel to send messages to the component and another channel to receive messages from the component; some components provide convenience methods wrapping operations on the component's channels, e.g. the [`timeouts`](https://github.com/nuno1212s/Atlas-Core/blob/3c4a2c03ea77db5a393062e0bc1ce347eeea5b77/src/timeouts/mod.rs) module form the [`atlas-core`](https://github.com/nuno1212s/Atlas-Core/tree/3c4a2c03ea77db5a393062e0bc1ce347eeea5b77) package.

A common pattern in Atlas is to separate the implementation of the protocol logic and the orchestration of its interaction with the rest of the system. The protocol logic is represented with a passive interface, e.g. [`OrderingProtocol`](https://github.com/nuno1212s/Atlas-Core/blob/3c4a2c03ea77db5a393062e0bc1ce347eeea5b77/src/ordering_protocol/mod.rs#L81), [`StateTransferProtocol`](https://github.com/nuno1212s/Atlas-SMR-Core/blob/b9e96888a01ff46e4c40dc29033d5d9ed9e098e8/src/state_transfer/mod.rs#L118), typically defining the following methods:
 - `poll` to determine the next step required by the protocol instance;
 - `process_message` to handle messages destined for the protocol;
 - `handle_off_ctx_message` to handle protocol messages while the protocol is not active.

If the protocol logic need to handle timeouts, its interface should be declared a sub-trait of [`TimeoutableMod`](https://github.com/nuno1212s/Atlas-Core/blob/3c4a2c03ea77db5a393062e0bc1ce347eeea5b77/src/timeouts/timeout/mod.rs#L11), defining the `handle_timeout` method for handling timeout events. To setup timeouts, the protocol logic can use [`TimeoutModHandle`](https://github.com/nuno1212s/Atlas-Core/blob/3c4a2c03ea77db5a393062e0bc1ce347eeea5b77/src/timeouts/timeout/mod.rs#L20), which provides methods for requesting timeouts requiring a specified number of acknowledgements in order to get disarmed, acknowledge timeouts, or cancel timeouts.

Apart from the interface, Atlas does not seem to suggest any particular approach to implementing the protocol logic; it is just supposed to be implemented in plain Rust, satisfying the interface definition.

The protocol instance is then driven by an orchestrator, such as [`Replica`](https://github.com/nuno1212s/Atlas-SMR-Replica/blob/0306adfa2f66ee1336be678dbf7fe4edcf445514/src/server/mod.rs#L138), that dispatches messages and coordinates the execution of protocol instances. It is the orchestrator's task to receive protocol messages from the communication layer when indicated by the protocol instance's `poll` method and supply them to the `process_message` method for handling; on the other hand, protocol instances enqueue outgoing messages to the communication layer directly. The orchestrator does not guarantee the ordering of messages it supplies to the protocol instance; the implementation of the protocol is responsible for processing the supplied messages in correct order. The protocol instance is supposed to buffer any messages supplied out-of-order and later return the buffered messages as they become ready for processing through the `poll` method, so that the orchestrator can supply them again to the protocol instance.

Interfaces and components in Atlas are highly polymorphic, with numerous type parameters, which get erased at compile time. The framework can be compiled against different [serialization mechanisms](https://github.com/nuno1212s/Atlas-Common/blob/35eac656e82f14808195348cebb4041a23eef7c1/src/serialization_helper/mod.rs) (`serde`, `capnp`) and [channel implementations](https://github.com/nuno1212s/Atlas-Common/blob/35eac656e82f14808195348cebb4041a23eef7c1/src/channel/mod.rs) (`crossbeam`, `flume`).

### Communication Mechanisms

Atlas implements communication between nodes following the fire-and-forget, best effort message delivery style, i.e. it does not provide reliable delivery guarantee. The communication layer is responsible for signing messages and verifying signatures of incoming messages, in addition to serialization and deserialization of messages.

The communication layer provides the following basic interfaces, generic in the message type:
 - [`ModuleOutgoingStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L24) for sending messages;
 - [`ModuleIncomingStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L76)/[`BatchedModuleIncomingStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L93) for receiving messages.

`ModuleOutgoingStub` provides nonblocking methods to enqueue outgoing messages, with or without signature, to one or multiple destinations; it also allows serializing messages to be sent later. `ModuleIncomingStub`/`BatchedModuleIncomingStub` provides methods to block waiting for incoming messages from the network, either until a message is available or until a specified timeout expires.

Instances of the outgoing and incoming stubs are normally obtained from the [`NetworkStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L108) and [`RegularNetworkStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L126)/[`BatchedNetworkStub`](https://github.com/nuno1212s/Atlas-Communication/blob/3bde1001d5120e69cc3a0b772445716d209c859e/src/stub/mod.rs#L136) interfaces. Such a network stub represents a communication port for a particular module or protocol. Complex systems would require several network stubs.

### Tracing and Controlling Execution

Atlas uses the [`tracing`](https://docs.rs/tracing/latest/tracing/) crate to emit diagnostic log messages; it also collects some metrics with the [`atlas-metrics`](https://github.com/nuno1212s/Atlas-Metrics/tree/cdf5178b14fa01b2f04f5eafb3caa92af6a931d9) package. It does not seem to support functionality to otherwise trace or control execution of the protocol.

### Key points

The most interesting and relevant points from this exploration:

- **Passive protocol logic**: the protocol doesn't run on its own; a separate orchestrator asks it what it needs next and feeds it messages accordingly. This keeps threading, receiving messages, and coordination with other protocols out of the protocol logic.
- **Message readiness decided by the protocol**: the orchestrator delivers messages in any order; the protocol itself sets aside those that arrive too early and hands them back, when asked for its next step. The orchestrator thus needs no knowledge of protocol-specific ordering.
- **Messages for an inactive protocol**: some protocols, such as state transfer, run on a node only when needed, but messages for them can arrive at any time. Such a protocol therefore defines, as part of its interface, how to handle messages that arrive while it isn't running, separately from its normal message handling.
- **Quorum as part of the timeout**: a timeout can require a given number of acknowledgements to be disarmed, so waiting for a quorum within a time limit is expressed as a single condition.
- **Native threads over async**: components run on OS threads and interact only through channels, with no shared mutable state. Async is discouraged because, according to the framework's author, runtimes such as Tokio showed noticeable overhead.
