This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/64).

[mCRL2](https://www.mcrl2.org/web/index.html) is a formal specification language and a tool set that can be used for modelling, validation and verification of concurrent systems and protocols. The tool  set supports a collection of tools for linearization, simulation, state-space exploration and generation and tools to optimize and analyse specifications. Moreover, state spaces can be manipulated, visualized and analysed.

Model specifications in mCRL2 are based on the [Algebra of Communicating Processes (ACP)](https://en.wikipedia.org/wiki/Algebra_of_communicating_processes), with data types, time, and parameterized processes; desired properties are specified as formulas in [regular](https://en.wikipedia.org/wiki/Regular_modal_logic) [modal](https://en.wikipedia.org/wiki/Modal_logic) [μ-calculus](https://en.wikipedia.org/wiki/Modal_%CE%BC-calculus), with quantification and parametrization with data.

Systems in mCRL2 are modeled as collections of _concurrent processes_ communicating by means of _synchronized actions_. Actions are the basic primitive in ACP; they represent atomic events, and processes representing behavior can be constructed out of actions and other processes by means of _algebraic operations_, such as sequential and parallel composition, choice, and action hiding abstraction. Processes in mCRL2 can be recursive and _parameterized_, i.e. carry data as process parameters, thus exhibiting _data-dependent behavior_; actions can be parameterized, as well. There is experimental support for probabilistic processes.

A minimal system specification in mCRL2 consists of a declaration of actions and a definition of the _initial process_. Apart from that, system specification may contain declaration of sorts (types), equationally-defined typed mappings (pure functions) and variables, as well as process definitions. The specification language provides usual ACP-style operators for constructing processes (sequential and parallel composition, choice, and hiding); the communication operator in mCRL2 _synchronizes_ of a set of concurrently occurring actions (a multi-action), which can be taken by the parallel processes in the context of the communication operator, by _renaming_ the multi-action. Usually, only a subset of actions is allowed to be taken, which can be explicitly expressed with the allow operator. The sum operator allows to formulate the choice between a possibly infinite number of processes in a concise way; the variable in the sum operator can be restricted by a condition. There is also an if-then-else operator for constructing conditional processes.

In mCRL2, ACP is extended with equational abstract data types (sorts). There are predefined, commonly used primitive and composite sorts, such as booleans, different kinds of arbitrary-precision numbers, lists, sets, and bags. User-defined sorts can be defined, as well. Each data expression is must be well typed. There is support for guarded expressions, pattern-matching, higher-order partial functions, conditional and lambda expressions; universal and existential quantification is also supported in expressions.

System properties are specified in mCRL2 as formulas in regular modal µ-calculus extended with data. The formula syntax covers the usual features of the µ-calculus, such as the must and may (box and diamond) operators, the greatest and smallest fixed point (nu and mu) operators. Formulas can use universal and existential quantification and can contain expressions referring to the data in action parameters. Propositional variables are only allowed to appear positively, i.e. under an even number of negations.

In the mCRL2 tool set, the central notion is of a _linear process_. A linear process is a process from which was removed parallelism and most of other operators. Linear processes are recursive parameterized processes that have a normal form that is a sum of condition-action-effect rules, where the effect is recursive, namely the same linear process with modified arguments. Any regular mCRL2 specification can be transformed into a linear process (Linear Process Specification, LPS) using linearization tools. Most of the tools in the tool set can only operate on linear process specifications.

An LPS can be transformed into a _labeled transition system_, LTS (symbolic representation of the process' state space). LTSs can be visualized and manipulated (e.g. performing state-space reductions). LTSs can also be checked for _behavioral equivalence_ and converted back into LPSs.

In order to perform verification by means of model checking, a linear process specification (or the corresponding TLS) and a property formula can be transformed into a Parameterized Boolean Equation System (PBES), which can be passed to a solver tool. Since solving PBESs is _generally undecidable_, the solver may fail, so model checking of mCRL2 specification may require in-depth analysis of the PBES.

An overview of the mCRL2 tool set is presented in the picture below:
![Image](images/Overview-of-mCRL2/1.png)
_(Image source: https://www.mcrl2.org/web/home/introduction.html)_

## Key points

The most interesting and relevant points from this exploration:

- **Algebra of behavior**: concurrent behavior can be built from atomic actions with a few operators, such as sequence, choice, and parallel composition, whose algebraic laws allow reasoning about the resulting processes.
- **Interaction as joint action**: processes interact by performing actions together, as a single atomic event, rather than through a separate mechanism such as shared variables or message queues.
- **Interaction defined at composition**: which actions synchronize, and which may occur at all, is specified where processes are composed, so the processes themselves need not know how they are connected.
- **State without mutable variables**: a process carries its state as parameters and updates it by recursing with new arguments; computation on data is left to pure functions, separate from behavior.
- **Input as choice over data**: the same choice operator, generalized to range over a possibly infinite set of values restricted by a condition, expresses readiness to accept any suitable input.
- **Abstraction by hiding**: making internal actions invisible leaves only the externally observable behavior, by which a detailed model can be checked for equivalence with a simpler, more abstract one.
- **Concurrency reducible to guarded transitions**: any composition of concurrent processes that meets certain regularity restrictions can be automatically flattened into a single process without parallelism, a set of rules of the form "condition, action, next state". Simulation, state-space generation, and verification can then all work on this one simple form.
- **Properties over actions**: correctness requirements are temporal logic formulas about which actions, with what data, may or must occur, so they refer to observable behavior rather than internal state.
