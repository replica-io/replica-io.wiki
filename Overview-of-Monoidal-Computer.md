This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/84).

The monoidal computer is an _abstract_ model of computation based on category theory, aiming at identifying a general schema of computation and unifying various other models of computation by abstracting away details and peculiarities from the essence of computation. In this model, an abstract computer can be boiled down to a single-instruction programming language, called `Run`, with `run` as its only instruction. To aid comprehension, it makes use of string diagrams to represent the abstract constructions visually.

The basic idea is that:

> Computers and programs are the two sides of the same coin. Programs are programs because there are computers to run them. A computer is a computer because there are programs to compute.

Computation can be viewed as evaluation of programs in order to compute the corresponding functions, i.e. produce outputs from inputs, which can be depicted as follows:

<img width="732" height="298" alt="Image" src="images/Overview-of-Monoidal-Computer/1.png" />

This picture highlights that the process of running a program is purely mechanical and that a universal computer must be capable of evaluating any computable function represented as its program, whereas the process of synthesizing a program for a function is a non-trivial task that usually takes some creativity and luck.

## String-Diagrammatic Notation

### Wires, Products, and the Unit Type

In the string-diagrammatic notation, which is primarily used for describing the monoidal model of computation, _typed_ wires play the role of variables carrying values of that type, e.g. variables $x$, $y$, $u$, $v$ of types $A$, $B$, $C$, $D$, denoted $x : A$, $y : B$, $u : C$, $v : D$, can be depicted as follows:

<img width="345" height="342" alt="Image" src="images/Overview-of-Monoidal-Computer/2.png" />

Parallel wires correspond to _product types_, e.g. $\langle x_1, x_2, \ldots , x_n \rangle : A_1 × A_2 × \ldots × A_n$:

<img width="314" height="162" alt="Image" src="images/Overview-of-Monoidal-Computer/3.png" />

_Note: according to the convention followed here, the diagrams are to be read bottom-up with parallel composition depicted as horizontal juxtaposition._

There is also the _unit type_ $I$, which remains invisible in diagrams, satisfying $I×A = A = A×I$ for any type $A$. Denoting $n$ copies of the string $A$ as $A^n$, the unit type I can be viewed as the product
of 0 copies of $A$, i.e. $I = A^0$, whereby the element of $I$ is $\langle \rangle$.

Wires _can be freely twisted_ using the function $ς : A × B \to B × A$ where $ς(x, y) = \langle y, x \rangle$:

<img width="154" height="209" alt="Image" src="images/Overview-of-Monoidal-Computer/4.png" />

### Data Services: Copying and Deleting

The monoidal computer's model assumes that any variable can be _copied or discarded_ whenever needed. This is referred to as the _data services_, consisting of two operations:
- _copying_ $∆: A \to A × A$, and 
- _deleting_ $\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}} : A \to I$:

<img width="193" height="118" alt="Image" src="images/Overview-of-Monoidal-Computer/5.png" />

i.e., $∆(x) = \langle x, x \rangle$ and $\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}(x) = \langle \rangle$, obeying the following equations:

<img width="681" height="344" alt="Image" src="images/Overview-of-Monoidal-Computer/6.png" />

### Functions as Black Boxes

Functions are treated as "black boxes" described in terms of their observable behavior, abstracting away any internal details, e.g. a function $f : A \to B$ is depicted as follows:

<img width="109" height="136" alt="Image" src="images/Overview-of-Monoidal-Computer/7.png" />

with the input flowing in from the bottom, and the output flowing out at the top. Note that functions are not assumed to be necessarily pure and total — in general, they may represent partial or effectful computations, as well.

### Sequential and Parallel Composition

Functions can be _composed sequentially and in parallel_, obeying typing constraints:

$$
\dfrac{A \xrightarrow{f} B \qquad B \xrightarrow{g} C}
      {A \xrightarrow{g \circ f} C}
\qquad
\dfrac{A \xrightarrow{f} B \qquad U \xrightarrow{t} V}
      {A \times U \xrightarrow{f \times t} B \times V}
$$

as well as the usual _associativity_ law $h ◦ (g ◦ f) = (h ◦ g) ◦ f$. The units for the composition operations are the type-indexed _identity_ function $id$, e.g. $id_A$ and $id_B$ for the sequential composition and the identity $id_I$ on the unit type $I$ for the parallel composition, obeying the identity laws: $id_B ◦ f ◦ id_A = f = id_I × f × id_I$. In addition, the two compositions satisfy the interchange law $(g ◦ f) × (s ◦ t) = (g × s) ◦ (f × t)$, naturally captured by the string diagram's geometry:

<img width="370" height="363" alt="Image" src="images/Overview-of-Monoidal-Computer/8.png" />

The usual sliding and twisting laws are also assumed, e.g.:

<img width="748" height="245" alt="Image" src="images/Overview-of-Monoidal-Computer/9.png" />

$(g × id) ◦ (f × t) = (g × id) ◦ (id × t) ◦ (f × id) = (g × t) ◦ (f × id)$;

<img width="605" height="225" alt="Image" src="images/Overview-of-Monoidal-Computer/10.png" />

### Cartesian Functions

Functions that are _total_ and _single-valued_ are called _cartesian_ and depicted as boxes with a dot. Cartesian functions preserve deletions and copying, which can be described diagrammatically as follows:

<img width="627" height="225" alt="Image" src="images/Overview-of-Monoidal-Computer/11.png" />

The left-hand equation says that $s$ preserves the deletions: whenever an input $a$ can be deleted by $\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}_A(a) = \langle \rangle$ then the output $s(a)$ can be deleted as $\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}_B \circ s(a) = \langle \rangle$. The right-hand equation says that $s$ preserves copying: when an input $a$ is cloned by $∆_A(a) = \langle a, a \rangle$ and two copies of $s$ output $\langle s(a), s(a) \rangle$, the output is the same as when the output $b = s(a)$ is cloned by $∆_B(b) = \langle b, b \rangle$. With respect to cartesian functions, the data services provide the cartesian structure, i.e. make the products cartesian. The black bead $•$ on the output port of $s : A \mathrel{\rule[0.24em]{1.2em}{0.4pt}\mkern-3mu\bullet} B$ indicates that $s$ is a cartesian function. The usual function notation $f : A \to B$ is left for _monoidal_ functions, that do not necessarily preserve the data services, i.e. functions that may be non-deterministic or effectful.

### Projections, Pairing, and Elements

The cartesian structure consists of two components, for all $A$ and $B$:
- the projections:
  
  <img width="543" height="75" alt="Image" src="images/Overview-of-Monoidal-Computer/12.png" />
  
-  the pairing:
  
  <img width="409" height="98" alt="Image" src="images/Overview-of-Monoidal-Computer/13.png" />
  
which can be depicted as follows:

<img width="684" height="194" alt="Image" src="images/Overview-of-Monoidal-Computer/14.png" />

Together, the pairing and the projections provide a bijective correspondence between the pairs of cartesian functions to $A$ and $B$ and the cartesian functions to $A × B$. One direction of the correspondence is given above, the other by

<img width="684" height="124" alt="Image" src="images/Overview-of-Monoidal-Computer/15.png" />

The correspondence is summarized by the equations: 

$$
a = π_A \langle a, b \rangle \qquad h = \langle π_A h, π_B h \rangle \qquad b = π_B \langle a, b \rangle
$$

An _element_ $a: A$ is a single-valued function from $I$ to $A$. A _total_ element is a cartesian function $a : I \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} A$. A _partial_ element is an element that is not total.

Functions with side-effects are not cartesian. Therefore, _computable functions are generally not cartesian, but monoidal_. That is why the computer is monoidal.

### The Categorical Setting

The abstract foundation of the monoidal computer is [monoidal category](https://en.wikipedia.org/wiki/Monoidal_category). A [category](https://en.wikipedia.org/wiki/Category_(mathematics)) $𝒞$ has monoidal structure when it is equipped with the _parallel composition_ operation $×$: $(𝒞, \times, I)$. The monoidal structure is strictly _associative_ and _unitary_, and assumed to be also _symmetric_ here.  

Keeping all of the objects of $𝒞$ but restricting to the cartesian functions yields the _cartesian_ category $𝒞^\bullet$. The universal property of cartesian products with respect to the cartesian functions, which implies that they are unique up to isomorphism, is defined by the following bijective correspondence:

<img width="455" height="95" alt="Image" src="images/Overview-of-Monoidal-Computer/16.png" />

## Computability as a Structure

### Programs and Program Evaluators

A _categorical model_ of a computer is a category where every function is _computable_, in the sense that there is a _program_ for it, and a _program evaluator_ evaluates that program to the function. Programs are the elements of the program type $ℙ$, representing a _programming language_. The program evaluators are _computable functions_ of type $ℙ × A \to B$, one for each pair of types $A$, $B$, representing _typed interpreters_.

In this view, a computer is a _monoidal category_ with _data services_ and a _distinguished program type_ $ℙ$ equipped with a program evaluator $`\{\}^B_A : ℙ × A  \to B`$ for every pair of types $A$, $B$. It evaluates _parametrized programs_ $G : X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ by composition:

<img width="374" height="81" alt="Image" src="images/Overview-of-Monoidal-Computer/17.png" />

where $X$ is an arbitrary type. The defining property of program evaluators is that they are _universal_ for _parametrized families_ of functions. Intuitively, the parameters convey to the program the _external states of the world_ that may impact computations in advance of processing the input data internally.

### Universality and the Role of Parameters

The programming language $ℙ$ is _universal as a parameter space_ because it carries a _universal parametrized function_ for any pair of types, their program evaluator. For any type $X$ and any function $g: X × A \to B$ there is an $X$-parametrized program, presented as a cartesian function $G : X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ that evaluates to $g$:

<img width="392" height="300" alt="Image" src="images/Overview-of-Monoidal-Computer/18.png" />

The formal difference between the parameters and the inputs is that the program evaluators are _natural_ along cartesian functions into the parameter type $X$ but not into the input type $A$ or out of the output type $B$. Suppose that the parameterized family $g: X × A \to B$ is implemented by a parameterized program $G : X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$, in the sense that $`g_x = \{Gx\} : A \to B`$. The difference can be illustrated diagrammatically:

<img width="759" height="261" alt="Image" src="images/Overview-of-Monoidal-Computer/19.png" />

A function $f : A \to B$ can be viewed either as a function with a trivial parameter $f : I × A → B$, or as a parameterized function with a trivial input $f : A × I → B$:

<img width="457" height="303" alt="Image" src="images/Overview-of-Monoidal-Computer/20.png" />

### Partial Evaluation

Setting the parameter type $X$ to be a product $ℙ × Y$ and $g$ to be the program evaluator $`\{\} : ℙ × Y × A \to B`$ gives a _partial evaluator_ $[] :ℙ × Y \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ for any $Y$, $A$, $B$ as a $(ℙ × Y)$-indexed program satisfying $`\{[Γ] y\} a = \{Γ\}(y, a)`$:

<img width="551" height="327" alt="Image" src="images/Overview-of-Monoidal-Computer/21.png" />

Any $X$-indexed program for a computable function $g : X × A \to B$ can be construed as a partial evaluation of a constant program $Γ$ on data $x : X$:

<img width="724" height="533" alt="Image" src="images/Overview-of-Monoidal-Computer/22.png" />

### Composing Programs

Similarly to functions, _programs can be composed sequentially and in parallel_:

$$
( \mathrm{;} ) : ℙ × ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ \qquad ( \mathrm{∥} ) : ℙ × ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ
$$

<img width="861" height="301" alt="Image" src="images/Overview-of-Monoidal-Computer/23.png" />

### Programs are Data, Data are Programs

As in von Neumann's stored-program concept, in a monoidal computer containing a type $ℙ$ of programs, _programs are data_. The universality of the programming language as a carrier of the evaluators of all types implies the converse inclusion, that _data are programs_. More precisely, data can be encoded as programs, and their types can be checked by program evaluations.

### Types as Idempotents

This stems from the fact that the identity function $id_A$ for any type $A$ can be represented as follows:

<img width="298" height="294" alt="Image" src="images/Overview-of-Monoidal-Computer/24.png" />

Any data item $a : A$ is thus encoded as a program $\ulcorner a \urcorner : ℙ$ and decoded by $`\{\ulcorner a \urcorner\} = a`$. Every type $A$ is thus a _retract_ of the programming language $ℙ$, embedded into it by $\ulcorner − \urcorner : A \mathrel{\rightarrowtail\mkern-13mu\bullet} ℙ$ and projected back by $`\{\} : ℙ \twoheadrightarrow A`$, which is a surjective partial function. Then changing the order of composition yields:

<img width="543" height="471" alt="Image" src="images/Overview-of-Monoidal-Computer/25.png" />

The function $ρ_A$ is idempotent, i.e. it satisfies $ρ_A ◦ ρ_A = ρ_A$. So every element of datatype $A$ corresponds to the programs fixed by an idempotent $ρ_A$, where $x = ρ_A(x)$ holds if and only if the program $x$ is an encoding of an element of type $A$.  The idempotent $ρ_A$ fixes the encodings of the elements of $A$ and filters out all other programs, and the label $A$ could be used as the name of a program for the idempotent: 

```math
x: A \; \Leftrightarrow \; x = \rho_A(x) \; \Leftrightarrow \; x = \{A\} x
```

The type statement for a function $f : A \to B$ can be summarized by the equations: 

```math
(f : A \to B) \; \Leftrightarrow \; (f = \rho_B ◦ f ◦ \rho_A) \; \Leftrightarrow \; (f = \{B\} ◦ f ◦ \{A\})
```

Moreover, any idempotent $r : A \to A$ induces a type $R$ as a splitting of $r$:

<img width="770" height="437" alt="Image" src="images/Overview-of-Monoidal-Computer/26.png" />

Therefore, _types induce idempotents and the idempotents induce types_. Given just a few native types, or even none, we can use this to define further checkable types.

### Booleans, Branching, and Predicates

Taking a program $\top$ for the first projection and $\bot$ for the second projection, which would play the roles of true and false booleans, respectively:

<img width="783" height="156" alt="Image" src="images/Overview-of-Monoidal-Computer/27.png" />

$`\mathit{ifte} = \{\}`$ gives rise to the _branching operation_:

```math
\mathit{ifte}(𝔟, x, y) \;=\; \{𝔟\}\,(x, y) \;=\;
\begin{cases}
  x & \text{if } 𝔟 = \top \\
  y & \text{if } 𝔟 = \bot
\end{cases}
```

Given further a decidable predicate $(\stackrel{?}{=}) : ℙ × ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} 𝔹$ which captures the _program equality_, we can define the idempotent corresponding to the boolean type $𝔹$:

$$
\begin{aligned}
ρ: ℙ &\mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ \\
x &\mapsto \mathit{ifte}(x \stackrel{?}{=} ⊤, ⊤, ⊥)
\end{aligned}
$$

as well as the usual propositional connectives.

A single-valued function of the form $𝔮: X \to 𝔹$ is called _predicate_, which assigns a unique truth value $𝔮(x): 𝔹$ to each $x: X$. The equation $𝔮(x) = ⊥$ is abbreviated to $¬𝔮(x)$. Predicates may not be total, i.e. they can diverge; but if a predicate is total then it is _decidable_, i.e. it converges and outputs $𝔮(x) = ⊤$ or $𝔮(x) = ⊥$ for all $x: X$.

### The Monoidal Computer, Formally

Formally, a _monoidal computer_ is a (symmetric, strict) monoidal category $𝒞$ with 
  a) a data service $A × A \mathrel{\bullet\mkern-3mu\overset{∆}{\rule[0.23em]{2em}{0.05em}}} A \mathrel{\overset{\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}}{\rule[0.23em]{2em}{0.05em}}\mkern-3mu\bullet} I$ (copying and deletion) on every type A,
  b) a distinguished type $ℙ$ of programs with a decidable equality predicate $(\stackrel{?}{=}) : ℙ × ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} 𝔹$, and
  c) a program evaluator $`\{\} : ℙ × A \to B`$ for all types $A$, $B$, such that for any type $X$ and any function $g: X × A \to B$ there is an $X$-parametrized program, presented as a cartesian function $G: X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ that evaluates to $g$, i.e.  $`g(x, a) = \{Gx\}a`$.

In the presence of the structures from (a–b), the program evaluator condition (c) can be equivalently stated as follows:
  c') an $X$-natural family of surjections $𝒞(X × A , B) \xtwoheadleftarrow{\mathrm{run}^{AB}_X} 𝒞^• (X, ℙ)$ for each pair of types $A$, $B$.

## Fixpoints, Decidability, and Computability

### Programmability and Its Consequences

The basic idea of the universal evaluators is that _a function is computable when it is programmable._ A function $f : A \to B$ is programmable when there is a program $F : ℙ$ such that for all $y : A$ $`f(y) = \{F\} y`$. And programmability leads to consequences.

The first consequence of programmability is that any computable endofunction in the form $e : A \to A$ must have a fixpoint $a$ :

```math
e(y) = \{E\} y \implies ∃a. e(a) = a
```

The second consequence says that for any computable function in the form $g : ℙ × A \to B$ there is a program $Γ : ℙ$ such that 

```math
g(p, y) = \{G\} (p, y) \implies ∃Γ. g(Γ, y) = \{Γ\} y
```

The latter is due to Kleene known as the Second Recursion Theorem. But since the use of recursion is inessential for it and it turned out to be one of the most fundamental theorems of computability theory, it can be called the Fundamental Theorem of Computation.

### Fixpoints and Divergence

A fixpoint of a computable endofunction $e : A \to A$ can be constructed by precomposing $e$ with the program self-evaluation $`\{x\} x`$ and defining $Ω_e$ to be a program satisfying $`\{Ω_e\} x = e (\{x\} x)`$, then $`\{Ω_e\} Ω_e`$ yields a fixpoint of $e$ since $`\{Ω_e\} Ω_e = e (\{Ω_e\} Ω_e)`$, which can be depicted as follows:

<img width="870" height="361" alt="Image" src="images/Overview-of-Monoidal-Computer/28.png" />

Since the boolean datatype $𝔹$ contains precisely two cartesian elements $\top, \bot ∈ 𝒞^•(I, 𝔹)$, the existence of a fixpoint for the operation of negation $¬: 𝔹\to 𝔹$ that, by definition, must satisfy $¬\bot = \top$ and $¬\top = \bot$ yields an element of $𝔹$ that cannot be cartesian (unless $\top = \bot$ and the whole universe collapses to a point) implying a _divergent_ computation. Thus a computer $𝒞$ always contains divergent computations, and is therefore strictly larger than its cartesian core $𝒞^•$, or else it collapses to a point, where $\top = \bot$. In general, it follows that any datatype $A$ contains a divergent element $\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}_A$, which can be depicted as follows:

<img width="445" height="148" alt="Image" src="images/Overview-of-Monoidal-Computer/29.png" />

Setting $`\{Ω\} x = \{\{x\} x\} (\{x\} x)`$ yields a purely diverging program $`\{Ω\} Ω`$:

<img width="838" height="773" alt="Image" src="images/Overview-of-Monoidal-Computer/30.png" />

The upshot is that _computable functions are generally just monoidal and not cartesian._

### The Fundamental Theorem: Kleene Fixpoints

The Fundamental Theorem of Computation concerns itself with Kleene fixpoints. A _Kleene fixpoint_ of a computation $g: ℙ × A \to B$ is a program $Γ$ that encodes $g$ evaluated on $Γ$, i.e. $`g(Γ, y) = \{Γ\} y`$:

<img width="363" height="260" alt="Image" src="images/Overview-of-Monoidal-Computer/31.png" />

The Theorem says: Every computation that takes a program as an input has a Kleene fixpoint for that input.

A Kleene fixpoint of any function $g(p, a)$, where $p : ℙ$ can be constructed by substituting partial evaluation $[x] x$ for $p$ and naming a program for the composite $G$, then a Kleene fixpoint $Γ$ of $g$ can be defined to be a partial evaluation of $G$ on itself $Γ = [G]G$ since

```math
g(Γ, y) = g([G]G, y) = \{G\} (G, y) = \{[G]G\} y = \{Γ\} y
```

<img width="449" height="347" alt="Image" src="images/Overview-of-Monoidal-Computer/32.png" />

<img width="920" height="390" alt="Image" src="images/Overview-of-Monoidal-Computer/33.png" />

There is a program transformer version of the Theorem. A program transformer is a cartesian function $γ : ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ that transforms programs. The Fundamental Theorem of Computation is equivalent to the statement that every program transformer has a fixpoint, a program $Γ$ that does the same as its transform:

<img width="390" height="262" alt="Image" src="images/Overview-of-Monoidal-Computer/34.png" />

A transformer fixpoint can be constructed as a Kleene fixpoint of $`g(p, x) = \{γp\} x`$, by applying the Fundamental Theorem.

### $\Upsilon$-Combinators

Since computable functions are programmable, the Fundamental Theorem can be implemented as a computable program transformer, that inputs programs and outputs Kleene fixpoints of the computations that they implement. Such program transformers are called the $\Upsilon$-_combinators_. 

There is an $\Upsilon$-_combinator for fixpoints_, a program $\dot{\Upsilon}$ for a function $\dot{υ} : ℙ \to A$ that inputs programs for functions $A \to A$ and outputs their fixpoints $\dot{υ}(p): A$, which can be constructed as a Kleene fixpoint as follows:

<img width="342" height="281" alt="Image" src="images/Overview-of-Monoidal-Computer/35.png" />

There is also an $\Upsilon$-_combinator for fixed computations_, a program $\ddot{\Upsilon}$ for a program transformer $\ddot{υ} : ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ that inputs programs for functions $A \to A$ and outputs programs for some fixed functions $A \to A$, i.e. for every $p: ℙ$, the program $\ddot{υ}(p): ℙ$ satisfies $`\{p\} ◦ \{\ddot{υ}(p)\} = \{\ddot{υ}(p)\}`$. This combinator can also be constructed by applying the Fundamental Theorem:

<img width="651" height="305" alt="Image" src="images/Overview-of-Monoidal-Computer/36.png" />

And there is an $\Upsilon$-_combinator for Kleene fixpoints_, a program $\dddot{\Upsilon}$ for a program transformer $\dddot{υ} : ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$, which inputs programs and outputs their Kleene fixpoints, i.e. satisfies $`\{p\}(\dddot{υ}(p), x) = \{\dddot{υ}(p)\}(x)`$ for all $p : ℙ$ and $x : A$. The uniform Kleene fixpoint constructor can, again, be constructed itself as a Kleene fixpoint:

<img width="675" height="316" alt="Image" src="images/Overview-of-Monoidal-Computer/37.png" />

The $\Upsilon$-combinators allow synthesizing mutually-dependent systems of programs as joint fixpoints of systems of computable program transformer equations.

### Natural Numbers as Programs

Natural numbers can be represented as programs in a monoidal computer as follows:

<img width="429" height="251" alt="Image" src="images/Overview-of-Monoidal-Computer/38.png" />

where $\overline{n}$ is a program denoting the natural number $n$. Thus counting can be implemented with the following program constructors:
$$\overline{0} = ⌈\top, \overline{0}⌉ \qquad \mathbf{s}(\overline{n}) = ⌈\bot, \overline{n}⌉ = \overline{n + 1}$$

where $\overline{0}$ is obtained as a fixpoint by the Fundamental Theorem. Placing $\top$ as the prefix of $\overline{0}$ and $\bot$ as the prefixes of the non-zero numbers $\overline{1 + n}$ allows using the first projection as a zero-test, and the second projection as the predecessor operation:
$$0^?(\overline{n}) = ⌊\overline{n}⌋_0 \qquad \mathbf{r}(\overline{n}) = ⌊\overline{n}⌋_1$$

Diagrammatically:

<img width="663" height="575" alt="Image" src="images/Overview-of-Monoidal-Computer/39.png" />

Note that different numbers are represented by different programs, i.e. if any $\overline{m} = \overline{n}$ then either $m = n$, or the computer is degenerate.

### Counting, Induction, and Recursion

Natural numbers $ℕ$ are important for understanding sequence building through counting, induction, and recursion, which are schemas used to specify sequences of increasing generality:
 - _counting_ building the sequence of numbers $0, 1, 2, \ldots : ℕ$  from $\emptyset: ℕ$ and $\mathbf{s} :ℕ \to ℕ$ by 
   $$0 = \emptyset \qquad\qquad\qquad n + 1 = \mathbf{s}(n)$$
 - _induction_ building sequences of elements $φ_0, φ_1, φ_2, \ldots : B$ from $b : B$ and $q : B \to B$ by 
   $$φ_0 = b \qquad\qquad\qquad φ_{n+1} = q(φ_n)$$
 - _recursion_ building sequences of functions $f_0, f_1, f_2, \ldots : A \to B$ from $g : A \to B$ and $h_0, h_1, h_2, \ldots : B × A \to B$ by 
   $$f_0(x) = g(x) \qquad\qquad\qquad f_{n+1}(x) = h_n(f_n(x), x)$$

Counting is a special case of induction, and induction is a special case of recursion. They are the methods for _computing by counting down_. In monoidal computers, this is captured by program evaluations within program evaluations.

The induction schema can be represented with the _banana sequence_ $⦇b,q⦈$ as follows:

<img width="598" height="257" alt="Image" src="images/Overview-of-Monoidal-Computer/40.png" />

which evaluates by counting $\mathbf{s}$-beads and replacing them with $q$-boxes:

<img width="859" height="350" alt="Image" src="images/Overview-of-Monoidal-Computer/41.png" />

This can be constructed in a monoidal computer as a Kleene fixpoint:

<img width="768" height="642" alt="Image" src="images/Overview-of-Monoidal-Computer/42.png" />

The recursion schema can be represented with _banana function sequence_ $⦇g,h⦈$ as follows:

<img width="677" height="277" alt="Image" src="images/Overview-of-Monoidal-Computer/43.png" />

which evaluates by replacing the $n$-th $\mathbf{s}$-bead by $h_n$:

<img width="723" height="558" alt="Image" src="images/Overview-of-Monoidal-Computer/44.png" />

This, too, can be constructed in a monoidal computer as a Kleene fixpoint:

<img width="910" height="608" alt="Image" src="images/Overview-of-Monoidal-Computer/45.png" />

### Unbounded Search and Loops

As opposed to inductive recursion, which computes by counting down, _unbounded search_ goes in the other direction, counting up and computing the values of a given function $g_n(x)$ until the result satisfies a certain condition, upon which it returns the index $n$. The schema can be implemented in a monoidal computer as follows:

<img width="647" height="500" alt="Image" src="images/Overview-of-Monoidal-Computer/46.png" />

Unbounded search is often expressed as a _loop_ construct, which executes function $h : A × B \to A$ while predicate $t : A × B \to 𝔹$ holds. The loop construct can be implemented in a monoidal computer as follows:

<img width="505" height="416" alt="Image" src="images/Overview-of-Monoidal-Computer/47.png" />

## Intension and Extension

In computation, different programs provide (indefinitely many) different _intensional_ descriptions of the same _extensional_ objects, the computable functions. The general view of this in the monoidal computer is quite simple: the intensional descriptions are the elements of $𝒞^•(X, ℙ)$, the function extensions are the elements of $𝒞(X × A, B)$, and the $X$-indexed instruction $\mathrm{run}_X : 𝒞^•(X, ℙ) \twoheadrightarrow 𝒞(X × A, B)$, represented by $`\mathrm{run}_ℙ(id) = \{\}^B_A`$, collapses the intensional descriptions $G: X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ to the corresponding function extensions $`\mathrm{run}_X(G) = \{G\}^B_A`$.

_Extensional equivalence_ can be defined as the binary relation $(\mathrel{\underset{A}{\overset{B}\equiv}})$ on programs induced by running them as functions from $A$ to $B$:

```math
F \mathrel{\underset{A}{\overset{B}\equiv}} G \quad \Longleftrightarrow \quad \{F\}^B_A = \{G\}^B_A
```

The Fundamental Theorem says that any program transformer $γ: ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ has an extensional fixpoint $Γ \mathrel{\underset{A}{\overset{B}\equiv}} γ(Γ)$. Systems of equations specifying software systems can also be formulated as _extensional equivalence constraints_. In general, since every computable function corresponds to a unique equivalence class of programs modulo $(\mathrel{\underset{A}{\overset{B}\equiv}})$, there is a bijection:
$$𝒞(A, B) \cong 𝒞^•(I, ℙ) / \mathrel{\underset{A}{\overset{B}\equiv}}$$
An extensional property takes the same value on a program transformer's extensional fixpoint $Γ$ and on $γ(Γ)$. Were a non-trivial extensional property decidable, a transformer flipping it would contradict this. So no non-trivial extensional property is decidable. The collapse from intensions to extensions is realized by the computable evaluator $`\{\}^B_A`$, but nothing non-trivial about the extension can be computed back from the intension.

## Metaprogramming

The basic idea of _metaprogramming_, i.e. of programs that compute other programs, can be expressed in the monoidal computer model diagrammatically as follows:

<img width="982" height="298" alt="Image" src="images/Overview-of-Monoidal-Computer/48.png" />

where the computation $f$ is encoded by a program $F$ such that $`f = \{F\}`$, and $F$ is computed by a _metaprogram_ $ℱ$ as $`F = \{ℱ\}`$.

### Compilation

A particularly important case of metaprogramming is that of _compilation_. A compiler can be viewed as a metaprogram optimizing program code while translating it from a high-level language $ℍ$, with a slow universal evaluator $h$, into a low-level language $𝕃$, with a fast universal evaluator $ℓ$:

<img width="982" height="298" alt="Image" src="images/Overview-of-Monoidal-Computer/49.png" />

### Futamura Projections

Compilation can also systematically improve efficiency of computations by _partially evaluating the evaluators on code_, which is referred to under the name _supercompilation_ or _Futamura projections_. This relies on the fact that the program evaluators $h$ and $ℓ$ being universal can be programmed on each other, i.e. there are _interpreters_ $H$ and $L$ interpreting $ℍ$ to $𝕃$ and vice versa, respectively, such that $`\{H\}_𝕃 = h`$ and $`\{L\}_ℍ = ℓ`$.

Partially evaluating the $ℍ$-to-$𝕃$-interpreter $H$ on $ℍ$-programs thus compiles the $ℍ$-programs to $𝕃$. A program transformer in the form $C_1 = [H]_𝕃$ is an instance of the _first Futamura projection:_

<img width="849" height="350" alt="Image" src="images/Overview-of-Monoidal-Computer/50.png" />

Since $ℓ$ is a universal evaluator, there is also an $𝕃$-program $S$ that implements the partial $𝕃$-evaluator. Metaprograms implementing partial evaluators are usually called _specializers_. Partially evaluating a specializer on an interpreter gives a compiler. A compiler in the form $C_2 = [S]_𝕃 H$ is called a _second Futamura projection:_

<img width="830" height="526" alt="Image" src="images/Overview-of-Monoidal-Computer/51.png" />

Going one more step further and partially evaluating a specializer on a specializer, we can obtain a _compiler generator_ in the form $C_3 = [S]_𝕃 S$ , called _the third Futamura projection:_

<img width="1212" height="718" alt="Image" src="images/Overview-of-Monoidal-Computer/52.png" />

## Stateful Computational Processes

### Processes, States, and Transitions

_Computational processes_, as opposed to pure functions, represent computations that take time and space to transform an input into an output. The space and the time thus can be presented as states and state transitions. A computation process can be formalized as a function $q: X × A \to X × B$ computing function $g: X × A \to B$ that depends on the state $x: X$ and producing a future state $x' : X$ for subsequent computations. It is often convenient to view a process $q: X × A \to X × B$ as a pair of functions $q = \langle q^▷ , q^⊙ \rangle$, assuming $q$ is recoverable from its projections, where:
 - $q^⊙ : X × A \to B$ instantiates to the _input-output maps_ $q^⊙_x : A \to B$, whereas 
 - $q^▷ : X × A \to X$ determines the _state update maps_ $q^▷_x : A \to X$ representing the transitions $x \mapsto x' = q^▷_x(a)$.

### Implementation and Simulation

A cartesian function $s: X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} Y$ can be a morphism between functions $g$ and $h$ that _implements_ $g$ in terms of $h$ by reparametrizing the states:

<img width="454" height="308" alt="Image" src="images/Overview-of-Monoidal-Computer/53.png" />

The same function $s$ can be viewed as a morphism between processes $q$ and $r$ that _simulates_ $q$ in terms of $r$:

<img width="454" height="308" alt="Image" src="images/Overview-of-Monoidal-Computer/54.png" />

### Program Execution as a Process

A process is computational when there is a program whose execution simulates it. In a monoidal computer, a _computational process_ is a process of updating a stateful program, and _program execution_ is a computational process realized by a program evaluator:
```math
⦃⦄^B_A = \{\}^{ℙ × B}_A : ℙ × A \to ℙ × B
```

which evaluates programs $F : ℙ$ on inputs $a: A$ to produce update $`⦃F⦄^▷ a: ℙ`$ and output $`⦃F⦄^⊙ a: B`$. Program executors are program evaluators that produce program updates, in addition to the data outputs. 

A function $`\{\} : ℙ × A \to B`$ is universal when any function $g: X × A \to B$ has an implementation $G: X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} ℙ$ evaluated by $`\{\}`$:

<img width="423" height="371" alt="Image" src="images/Overview-of-Monoidal-Computer/55.png" />

### Universal Processes and Universal State Spaces

A process $`⦃⦄`$ is _universal_ when any process $q: X × A \to X × B$ has process morphism $Q: X \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} 𝕊$ to $`⦃⦄`$, and a state space $𝕊$ is said to be _universal_ when it carries a universal process for every pair $A, B$:

<img width="441" height="405" alt="Image" src="images/Overview-of-Monoidal-Computer/56.png" />

In that sense, programming languages are universal state spaces:
- program executions $`⦃⦄^B_A = (ℙ × A \stackrel{\{\}}{\to} ℙ × B)`$ are universal processes; and
- universal processes $Ψ: 𝕊 × A \to 𝕊 × B$ make the universal state space $𝕊$ into a programming language with the program evaluators $`\{\}^B_A = (𝕊 × A \stackrel{Ψ}{\to} 𝕊 × B \mathrel{\overset{\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}} × B}{\rule[0.23em]{2em}{0.05em}}\mkern-3mu\bullet} B) = Ψ^⊙`$.

## Computability as a Property

### Well-Ordered Program Types

Any pair of well-ordered programming languages that are universal in the same computable universe are isomorphic. Moreover, the isomorphism preserves the meaning of programs.

This result depends on the types of programs being well-ordered. A type is _well-ordered_ if it is totally ordered and every nonempty decidable predicate on it has the bottom, i.e. the minimal inhabitant satisfying the predicate. Abstract program constructs can be assigned a well-ordering, e.g. by positing
$$[G]x \succeq G \qquad [G]x \succeq x \qquad p, q \preceq (p;q), (p∥q), ⌈p,q⌉$$
Well-ordering on program type $ℙ$ induces well-ordering of every other decidable type in the computable universe.

### Program-Closed Categories

A _program-closed category_ is a monoidal computer $𝒞$ whose programming language $ℙ$ is well-ordered. The program-closed structure of $𝒞$ essentially reduces to:
  a) a data service $A × A \mathrel{\bullet\mkern-3mu\overset{∆}{\rule[0.23em]{2em}{0.05em}}} A \mathrel{\overset{\overset{\textstyle\bullet}{\smash{\rule{0.08em}{0.70em}}\rule{0pt}{0.45em}}}{\rule[0.23em]{2em}{0.05em}}\mkern-3mu\bullet} I$ (copying and deletion) on every type A,
  b') a distinguished type $ℙ$ of programs with a decidable well-order $(\preceq) : ℙ × ℙ \mathrel{\rule[0.23em]{1.2em}{0.05em}\mkern-3mu\bullet} 𝔹$, and
  c'') universal program evaluators $`\{\}^B_A : ℙ × A \to B`$ or, equivalently, universal program executions $`⦃⦄^B_A = (ℙ × A \stackrel{\{\}}{\to} ℙ × B)`$ for all types $A$, $B$.

Any pair of programming languages in a program-closed category are isomorphic, i.e. a monoidal category with data services may be program-closed essentially in at most one way. Therefore _computability is an intrinsic property_ of the universe, not an external structure.

_Note: pictures and many phrases are taken from: [[Dusko Pavlovic, Programs as Diagrams: From Categorical Computability to Computable Categories](https://arxiv.org/abs/2208.03817)](https://arxiv.org/abs/2208.03817)_

## Key points

The most interesting and relevant points from this exploration:

- **Concurrency as geometry**: in a two-dimensional notation, with data dependencies drawn as wires and independent computations placed side by side, the order of independent steps is not expressed at all. Descriptions that differ only in that order become the same diagram, whereas linear syntax needs explicit laws to equate them.
- **Purity as a special case**: computations are in general effectful, partial, or nondeterministic; pure ones are exactly those for which copying the result is the same as running twice, and discarding the result is the same as not running at all. This draws the line by behavior alone, without modeling any specific effect.
- **Computation from a single instruction**: running a program on data, along with basic means to compose computations, copy and discard data, and compare programs for equality, is enough to derive the rest, including branching, numbers, recursion, loops, and data types.
- **Simulation as a mapping of states**: if a stateful process is a function from the current state and an input to the next state and an output, then one process simulates another when a pure function maps the other's states to its own, preserving outputs and state transitions.
- **Programs as universal state**: the state of any computational process can be represented as a program that, given an input, produces an output and the program to continue with. State and remaining behavior are then the same notion.
- **Equations always have programs as solutions**: if a program's behavior is described by an equation that may refer to the program itself, then a program satisfying it, called a Kleene fixpoint, always exists, as long as the description is computable. The program may never terminate, though. This allows defining recursive, looping, and mutually dependent programs by the equations they satisfy.
- **Compilation as partial evaluation**: fixing some of a program's inputs in advance yields another, specialized program. Specializing a language's interpreter to a given program amounts to compiling that program (the first Futamura projection), so an executable definition of a language is, in principle, enough to obtain an efficient implementation.
- **Types as computations**: a type can be represented by an idempotent function that leaves the type's values unchanged and filters out everything else. Type checking is then ordinary computation, and new types can be defined without extending the language.
