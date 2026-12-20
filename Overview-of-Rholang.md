This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/74).

[Rholang](https://rholang.github.io/docs/rholang/), programming language for distributed systems based on the [ρ-calculus](https://www.sciencedirect.com/science/article/pii/S1571066105051893). This is a _process-oriented_ language in the sense that everything is treated as a concurrent process, and processes can interact with each other through _asynchronous, unordered_ message passing.

Rho-calculus is a reflective, higher-order [process calculus](https://en.wikipedia.org/wiki/Process_calculus) largely based on [π-calculus](https://en.wikipedia.org/wiki/%CE%A0-calculus). In ρ-calculus, unlike π-calculus, names are structured and processes can be packaged as names and communicated between processes. Specifically, names in ρ-calculus are structured as quoted processes, so that name passing acts as passing of quoted processes. Processes can be extracted from names (de-quoted) and thus become executable. Since ρ-calculus is a higher-order calculus, there is no need in primitives for process replication or recursion.

The sole atom in ρ-calculus grammar is the null process, out of which can be constructed processes of different shapes, which being quoted give rise to names. Central is the notion of name equivalence, which is crucial for defining substitution and synchronization rules. Name equivalence in ρ-calculus is defined in terms of structural congruence over processes. It's worth mentioning that the set of names in ρ-calculus is _global_, so it is impossible to guard terms from potentially exposing communication in a context.

Rholang allows expressing programs based on ρ-calculus. It defines syntax for quoting and de-quoting processes, parallel composition of processes, sending and receiving processes over names, which act as asynchronous, unordered buffers, as well as some syntactical sugar and extensions. Most notably, Rholang provides a syntax for introducing new names that cannot be otherwise constructed within the language; this appears similar to restriction in π-calculus, which is not present in pure ρ-calculus.

## Key points

The most interesting and relevant points from this exploration:

- **Everything is a process**: programs consist solely of concurrent processes interacting by asynchronous, unordered message passing; concurrency is the foundation rather than an addition to a sequential core, and no order is imposed beyond causality.
- **Names made of processes**: the channel names over which processes communicate need not be a separate primitive; a name can be a process in quoted form, so both processes and names are built up from a single atom, the process that does nothing.
- **Passing channels is passing code**: if a channel name is a quoted process, whoever receives the name can also unquote and run it; this makes processes higher-order, so recursion and replication can be expressed through communication, without dedicated primitives.
- **Privacy requires unforgeable names**: if names are identified by their structure, anyone can construct any name, so no communication can be protected from outside interference; isolation needs a separate way to create fresh names that cannot be constructed otherwise.
