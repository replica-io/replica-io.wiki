This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/72).

Process calculi (process algebras) is a diverse family of approaches to formally model and reason about concurrent systems. The central notions in process calculi are _processes_ (actors) and _named communication channels_. A process is a structure exhibiting certain behavior, whereas channels are the means of interaction between processes. Process calculi usually rely on small collections of primitives and operators for defining processes. Based on a set of axioms and algebraic laws, one can formally reason about behavior of processes and their equivalence. 

The basic primitives in most process calculi are _channel names_, which represent means of communication, and the corresponding _actions_, which represent the act of interaction between processes. Actions usually come in _dual polarities_ for each channel name (subject of interaction): input (positive) actions and output (negative) actions. Actions can be seen as offering or demanding communication. Interaction between processes is considered as communication, which typically happens atomically (i.e. synchronously) between a pair of opposite actions on the same subject channel and results in substituting or identifying (fusing) the corresponding object names on both ends.

Operators allow combining the primitives in order to define processes of complex behavior. Some common operators in various process calculi are:
  - _Parallel composition_, combining processes that can operate concurrently and may interact if they have compatible actions;
 - _Choice_ (summation), combining alternative processes, so that only one of them can operate (chosen by the environment or non-deterministically);
 - _Prefixing_, combining an action and a follow-up process, so that the process can only operate after the action is resolved in interaction;
 - _Restriction_ (encapsulation), limiting the visibility scope of names;
 - _Replication / Recursion_, allowing finite descriptions of indefinite behaviors by defining repeated processes.

There are different approaches to define the semantics of processes in process calculi. Traditionally, it was the _transition semantics_ where the semantics was defined based on the labeled [transition system](https://en.wikipedia.org/wiki/Transition_system) describing the possible operation of the process. Alternatively, the semantics can be defined based on the unlabeled transition system, similar to term rewriting systems ([reduction systems](https://en.wikipedia.org/wiki/Rewriting)), yielding the _reduction semantics_. In some cases, the reduction semantics may be more simple than than transition semantics.

One of the central notions for equational reasoning in process calculi is the [_congruence_ relation](https://en.wikipedia.org/wiki/Congruence_relation), which relates processes that exhibit identical behavior _in all contexts_. The rules for describing semantics and equational reasoning are usually split into two groups: _structural congruence_ and _operational transitions/reductions_. Structural congruence equates processes that will be never distinguished for any semantic reason; it usually includes such rules as [alpha-conversion](https://en.wikipedia.org/wiki/Lambda_calculus#%CE%B1-conversion), [associativity](https://en.wikipedia.org/wiki/Associative_property), [commutativity](https://en.wikipedia.org/wiki/Commutative_property), and [identity](https://en.wikipedia.org/wiki/Identity_element). Transition/reduction rules deal with interaction between processes.

One of the fundamental methods for defining and verifying behavioral equivalence is the concept of [bisimulation](https://en.wikipedia.org/wiki/Bisimulation) (bisimilarity). Intuitively, processes are bisimilar iff every behavior of one process is matched by the behavior of the other and vice versa. There are different forms of bisimilarity yielding different versions of congruence, such as _strong congruence_ that requires every action be matched exactly in all contexts and _weak (observational) congruence_ that requires only observable actions be matched in all contexts.

In most process calculi there is an _expansion law_ that provides a rule for expressing the parallel composition of processes in terms of sequential choice. The expansion law is valuable in reasoning about complex process interactions, as it provides a way to systematically "expand" parallel compositions into a sum of simpler terms.

There is a number of branches of process calculi with numerous variants and extensions. In the scope is this issue were explored:
 - [Calculus of Communicating Systems (CCS)](https://en.wikipedia.org/wiki/Calculus_of_communicating_systems), 
 - [Communicating Sequential Processes (CSP)](https://en.wikipedia.org/wiki/Communicating_sequential_processes), 
 - [Algebra of Communicating Processes (ACP)](https://en.wikipedia.org/wiki/Algebra_of_communicating_processes), 
 - [π-calculus](https://en.wikipedia.org/wiki/%CE%A0-calculus), 
 - [Asynchronous π-calculus](https://inria.hal.science/inria-00076939), 
 - [Fusion Calculus](https://www2.it.uu.se/research/group/concurrency/basic/fusion), 
 - [D-Fusion (Distinctive Fusion) Calculus](http://groups.di.unipi.it/~buscemi/DFusionAPLAS04.pdf), 
 - [Fusion Calculus of Solos](https://user.it.uu.se/~victor/tr/solos.shtml) and  [Solo Diagrams](https://user.it.uu.se/~victor/tr/solodiagrams.shtml). 

CCS, CSP, and ACP are the major branches of process calculi. Historically CCS was the first followed by CSP; they share a lot of similarity and mostly agree on the fundamental operations such as sequencing, nondeterministic choice, and parallel composition, though CCS uses a smaller set of operations. ACP uses more abstract communication scheme and is more focused on the algebraic aspects and axiomatization.

The central idea in pi-calculus was to enable process mobility by allowing processes create new communication channels and share them over already established communication channels, thus dynamically establishing connections between processes. This turned out to be a fundamental change that made pi-calculus a self-contained model of concurrent computation where everything can be expressed as a process accessed through named channels, similar to the actor model and lambda calculus.

Asynchronous pi-calculus is a variant of pi-calculus where output actions cannot act as prefixes for continuation processes. This essentially removes synchronization effects of communication. Despite the limitations, it was shown that this process calculus is quite expressive, e.g. it can even express the construct of choice guarded by input or output actions using parallel composition, though it is not capable of representing choice guarded by mixed input and output actions.

Fusion calculus was a generalization of pi-calculus with symmetry between input and output actions and a single unified operator for introducing new names and restricting their scope. The effect of interaction in fusion calculus is identification (fusion) of the object names rather than combined binding and substitution of object names in the input action. D-Fusion calculus is a variant of fusion calculus with another operator for introducing new names that must be unique, i.e. never fused together by interaction actions. Fusion calculus of solos is a surprisingly expressive asynchronous variant of fusion calculus where continuations are removed altogether, i.e. there is no prefix operation. There is a simple graphical representation for Solos calculus, called solo diagrams.

## Key points

The most interesting and relevant points from this exploration:

- **Algebra of concurrency**: complex concurrent behavior can be composed from a handful of operators (parallel composition, choice, sequencing, name scoping, and repetition) governed by algebraic laws, so that one can reason about it by equational rewriting.
- **Interaction as the only synchronization**: processes are independent except where they communicate, and communication is a single atomic step in which an input and an output on the same channel meet.
- **Equivalence in every context**: two processes are considered equal only if no surrounding system can tell them apart, which makes it safe to replace one with the other as part of any larger system and thus makes reasoning compositional.
- **Equivalence by matching steps**: processes can be proven equivalent by bisimulation, i.e., by showing that each can match every step of the other; requiring this only for externally observable steps abstracts away internal differences.
- **Concurrency as choice**: parallel composition can be systematically expanded into a nondeterministic choice among its possible next steps, which reduces reasoning about concurrent behavior to reasoning about sequential alternatives.
- **Channels as values**: in the pi-calculus, letting processes create channels and pass them over other channels makes the communication topology dynamic; this single change is enough to turn the calculus into a self-contained model of computation.
- **Asynchrony by removal**: asynchronous communication doesn't need an additional construct such as a message buffer; it is enough to disallow sequencing anything after an output, as in the asynchronous pi-calculus. The resulting model is simpler, yet loses surprisingly little expressiveness.
- **Interaction as unification**: instead of the receiver binding a name to the received value, interaction can simply identify the names offered by both sides, as in the fusion calculus. This makes input and output fully symmetric, and a single operator suffices for introducing and scoping names.
- **Sequencing is not fundamental**: if interaction identifies names throughout their scope, rather than passing a value to a continuation, explicit sequencing (continuations) can be dropped altogether, as in the calculus of solos. Individual inputs and outputs composed in parallel, with name scoping and repetition, still make a surprisingly expressive model.
