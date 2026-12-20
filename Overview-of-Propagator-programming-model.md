This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/57).

The [Propagator model](https://groups.csail.mit.edu/mac/users/gjs/propagators/) is an intrinsically parallel, multi-directional programming model of additive, incremental computation. Computations in this model are performed by networks of _propagators_ interconnected with _cells_. Cells act as memory locations accumulating (partial) information whereas propagators examine, compute, and add information to attached cells. Propagators are not restricted to examining "input" cells and adding content to "output" cells; they can work in any direction. Multi-directional propagators are called _constraints_. Propagator networks are not only capable of incrementally absorbing partial information, but can also incorporate redundant computations which can help in achieving to high integrity and resiliency.

The propagator cells are the primitive components for accumulating and holding content, which support the following operations:
 - adding new content by _merging_ it with the current content of the cell,
 - examining the accumulated content,
 - registering propagators to be notified on content changes.

Cell content is treated as _partial information_, which gets incrementally refined by merging with new pieces of (partial) information. There can be different kinds of partial information, e.g. complete absence of information, completely known value, contradictory state of information, or some other partial information structure. All kinds of partial information provides means of testing whether two information structures represent the same information, merging given information structures, and testing whether a given information structure represents an impossible (contradictory) state. It is crucial that merging of partial information contained in cells is _commutative_, _associative_, and _idempotent_, i.e. cell content must be _monotonic_.

There is a special kind of partial information structure called _truth maintenance system_ (TMS) that support dependency tracking for partial information in the system. A TMS is a collection of contingent values, or _contingences_, which are partial information with a set of _premises_. Each contingency is treated as implication: the conjunction of the premises implies the contingent information. The result of computations preformed by propagators on contingent information should be contingent on the premises of the ingredients that contribute to that result. This allows examining the consequences of different subsets of premises on the result of computation.

Cells can be combined together, e.g. in pairs, and for _compound_ data structures, e.g. lists. Compound data is merged recursively. Cells can also appear as the contents of cells or other structures, which is interpreted as indirection. Should multiple cells be added directly into another cell, the contained cells are _identified_ with each other by merging their content and keeping them in sync by attaching them to the special _identity propagator_.

Primitive propagators can be constructed from normal functions; compound propagators can be made out of (partial) propagator networks. Propagators are normally placed into cells and can be attached to cells during network construction or with late binding by the special _apply propagator_.

Propagator networks can be constructed dynamically using the special _conditional propagators_, which allow delaying construction of certain parts of the network depending on the information circulating in the network. Conditional network construction is essential for supporting _recursive_ propagator networks.

## Key points

The most interesting and relevant points from this exploration:

- **State as accumulated information**: a piece of state holds everything learned so far about a value, rather than the value itself to be overwritten. It ranges from nothing, through partial knowledge, to a fully known value; even a contradiction is an explicit state of the data rather than a failure of the computation.
- **Order-insensitive by construction**: if new information is merged into existing state by a commutative, associative, and idempotent operation, neither the order nor the repetition of updates affects the result, so concurrent computations can contribute to the same state without coordination.
- **Order emerging from information flow**: a program is a network of autonomous computations connected only through cells that accumulate information, each reacting whenever the information it depends on grows; no execution order is prescribed, and parallelism is inherent rather than added.
- **Relations instead of directed functions**: a computation needn't have fixed inputs and outputs; it can express a constraint among several values and derive whichever of them the available information allows.
- **Redundancy as a strength**: several independent ways of computing the same value can coexist, their results refining and cross-checking each other, which improves integrity and resilience.
- **Uniform composition**: a network of computations can itself serve as a single computation in a larger network, and compound data merges part by part, so the same model applies at every scale.
- **Tracking the premises of derived information**: each piece of information can carry the assumptions it rests on, and results inherit them from their ingredients; this allows examining what follows from different subsets of the assumptions.
- **Structure driven by data**: a network of computations can extend itself at run time, once the information flowing through it calls for new parts, which is what makes recursion expressible in such a model.
