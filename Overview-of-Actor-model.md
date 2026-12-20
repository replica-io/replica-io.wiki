This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/73).

The [actor model](https://en.wikipedia.org/wiki/Actor_model) is an inherently concurrent model of computation inspired by modern physics. It models distributed computational systems as collections of actors interacting by means of one-way direct asynchronous message passing. In this model, there is no shared mutable state between actors or _unique_ global view of the system; everything is local and relative to a frame of reference (view-point), but necessarily causally consistent.

Each actor is essentially a unique address and an associated behavior. Computation in the actor model is performed in response to communications (messages) accepted by target actors. The actor's behavior determines the effects of accepting a message and consists of the following parts:
 - sending a finite number of messages targeting some actors known to the actor;
 - creating a finite number of new actors;
 - determining a replacement behavior for the actor.

The order of accepting messages is indeterminate, and different actors can accept messages concurrently. Moreover, the effects of accepting a single message by an actor can also happen concurrently.

There is a strict partial ordering of events according to causal relationships. First, there is _activation ordering_ that relates an event of accepting a message to the preceding event sending that message. Second, there is _arrival ordering_ that relates an event of accepting a message by an actor to the preceding event determining the actor's replacement behavior. Third, there is _precursor ordering_ that relates the event of accepting the first message by an actor to the preceding event creating that actor. Those orderings together form the _combined ordering_, which reflects all causal relationships in the actor system.

Interaction between actors is direct and fully asynchronous. Any actor, as a result of accepting a message, can simply send a new message to any other actor whose address it knows (either because it created the target actor or received its address from another actor). The sender of a message can accept subsequent messages without waiting until the target actor accepts the communication. The order in which an actor accepts messages is indeterminate. However, there is a _guarantee of eventual delivery_ of all messages sent, which is considered a form of fairness. This implies conceptually _unbounded_ buffers (a.k.a. mail queues), similar to how some other models of computation imply conceptually unbounded stacks, since imposing particular limits at the conceptual level would lead to different behaviors. Ensuring delivery guarantees using physically bounded buffers is thus treated as an engineering problem.

The ability to create new actors in response to communication and sending actor addresses in messages opens up possibility of creating systems with dynamic topologies and _non-hierarchical_ structure. The ability to assign a distinct replacement behavior for the actor as a result of accepting a message means that actor behavior is in general _recursive_ (inductive). Actors can send messages targeting themselves, which is another way to express recursion. Although the actor model is inherently concurrent and asynchronous, equivalents of _sequentiality_ and _synchrony_ can be built upon causally dependent events. Such patterns as continuations, delayed evaluation, request-reply, message buffering and forwarding, etc. can also be expressed in the actor model.

There are means of abstraction for achieving modularity in the actor model. A collection of actors, can have a list of distinguished actors, _receptionists_ that can accept messages from outside, and a list of actor addresses, _external_ actors that represent some actors from outside that the internal actors can send messages to. The receptionists and the external actors can be considered as an abstract interface for the collection of actors.

Although there is no _unique_ global view of the system other than the initial configuration, one can construct a _possible_ view of the system according to some frame of reference, which is consistent with _some_ total order of events. Combining all possible orderings of events and the corresponding configuration transitions results in a tree that can be used for reasoning about the system.

## Key points

The most interesting and relevant points from this exploration:

- **Concurrency as the starting point**: computation is concurrent and asynchronous by default; sequential and synchronous behavior is not primitive but arises as a pattern of causally dependent messages.
- **Order only from causality**: events are ordered only where one causally depends on another: a message is sent before it is received, an actor is created before it receives anything, and its next behavior is determined before it receives the next message. Everything else is unordered, even the effects of handling a single message.
- **No unique global view**: state is local, and the system can only be observed from some frame of reference. Any global view is just one of many total orders of events consistent with causality, so reasoning about the system means considering all of them.
- **Minimal set of effects**: in response to a message, an actor can only send messages, create actors, and determine its own behavior for the next message. This is enough to express patterns such as request-reply, continuations, and buffering.
- **State change as behavior replacement**: instead of mutating state, an actor determines the behavior with which it will handle the next message, so its evolution over time is expressed as recursion.
- **Topology through address passing**: an actor can send messages only to actors it created or whose addresses it received in messages. This alone allows the structure of the system to be non-hierarchical and to change dynamically.
- **Unbounded buffers as an abstraction**: guaranteed eventual delivery, with senders never waiting for receivers, implies conceptually unbounded buffers, much like recursion implies an unbounded stack. A fixed bound in the model would change behavior, so coping with finite resources is left to the implementation.
- **Interface as a set of addresses**: a group of actors can be abstracted as a module by specifying only which of its actors accept messages from outside and which outside actors it can send messages to.
