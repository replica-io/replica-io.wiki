This overview was prepared in the scope of [this issue](https://github.com/replica-io/replica-io/issues/95).

The [Noise Protocol Framework](https://noiseprotocol.org/)<sup><a href="#note-1">1</a></sup> is a framework for secure-channel protocols based on [Diffie–Hellman](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) (DH) key agreement: two parties run an authenticated [key exchange](https://en.wikipedia.org/wiki/Key-agreement_protocol), then exchange encrypted transport messages. It underlies widely deployed protocols (e.g., [WireGuard](https://en.wikipedia.org/wiki/WireGuard) and WhatsApp's transport encryption). Its core idea is that a protocol is described by a *handshake pattern*, a short sequence of messages in a tiny token language, while the state machine, the key derivation, and the transcript hashing all follow mechanically from one fixed set of processing rules. The designer writes only the pattern; the rest belongs to the framework, written and scrutinized once. Even the security properties of each message follow from the pattern's syntax: from which keys have been sent and which DH operations have happened before that message.

This contrasts with established secure-channel protocols, each specified in its own notation and designed by its own methodology, despite shared primitives and security goals; there, even extracting the core protocol is hard, let alone comparing variants. Noise thus trades expressiveness for uniformity, and uniformity is what makes it analyzable. [Noise Explorer](https://noiseexplorer.com/)<sup><a href="#note-2">2</a></sup> builds on this: it gives Noise a formal semantics by translating any handshake pattern into the applied [pi-calculus](https://en.wikipedia.org/wiki/%CE%A0-calculus), so that one pattern yields both a [ProVerif](https://en.wikipedia.org/wiki/ProVerif) model for automated verification and an implementation in Go or Rust; its compendium collects the verification results per pattern.

## Pattern language

A handshake message consists of tokens. The `e` and `s` tokens send the sender's ephemeral or static public key. The `ee`, `es`, `se`, and `ss` tokens perform a DH operation between the parties' keys; the letters name the initiator's key first and the responder's second, regardless of who sends the message. The `psk` token mixes a pre-shared symmetric key into the state.

A *message pattern* is a sequence of tokens, and a *handshake pattern* is a sequence of message patterns, optionally preceded by *pre-messages*: public keys known in advance (e.g., the responder's static key), supplied at initialization. Messages strictly alternate, starting with the initiator, and transport messages follow the handshake. For example, the `XX` pattern, which transmits both static keys during the handshake, reads as follows:

```
-> e
<- e, ee, s, es
-> s, se
```

A handshake pattern thus reads like a [session type](https://en.wikipedia.org/wiki/Session_type) of the handshake (cf. [#86](Overview-of-session-types-as-linear-logic-propositions)): a fixed, alternating sequence of typed messages. It allows no choice or branching, though: that requires protocol switching (see Composition below).

Protocol names are systematic: a name says what the pattern does. The first letter describes the initiator's static key, the second the responder's: `N` for none, `K` for known in advance, `X` for transmitted, and `I` for transmitted immediately (initiator only). A `1` marks an authentication DH deferred to a later message, and modifiers such as `psk0` or `fallback` alter the base pattern; derivation rules turn a name into its pattern. The designer's choices thus reduce to the number of messages, which keys are sent and when, and which DH operations are performed. The specification catalogs 3 one-way and 12 interactive (two-way) fundamental patterns, plus their deferred and PSK variants. The cryptographic primitives (DH function, [AEAD](https://en.wikipedia.org/wiki/Authenticated_encryption) cipher, and hash function) are separate parameters, and the full protocol name, primitives included, is hashed into the initial state, so parties disagreeing on any part of it fail the handshake.

## Processing rules: one state machine for all patterns

Each party keeps three nested state objects. A `CipherState` holds an AEAD key `k` and a nonce counter `n`; a `SymmetricState` adds a chaining key `ck` and a handshake hash `h`; a `HandshakeState` adds the party's own and the peer's static and ephemeral keys, along with the remaining message patterns. A party initializes its `HandshakeState` once, then calls write or read once per handshake message; afterwards, the `HandshakeState` may be deleted, except for `h`.

Each token triggers a fixed transition: public keys and payloads are hashed into `h`, and DH outputs are chained into `ck` via [HKDF](https://en.wikipedia.org/wiki/HKDF), yielding a fresh encryption key. Since `h` serves as associated data for every encryption, it binds both parties' views of the transcript: tampering with any earlier message makes later decryption fail. A *prologue*, data that both parties must agree on without sending it in the handshake, is hashed in at the start, e.g., to bind a preceding negotiation. After the handshake, `h` can be exported for channel binding, i.e., to tie higher-level authentication to this particular session.

Processing the final handshake message splits the state into two `CipherState` objects, one per direction, for transport messages. As the nonce is a counter, in-order delivery is assumed unless the application adds explicit nonces. Payloads are encrypted as soon as any key exists, which allows 0-RTT and 0.5-RTT data: e.g., in `IK`, the initiator's first payload is already encrypted to the responder's static key, known in advance. (Such early payloads, however, come with weaker guarantees.)

## Syntactically derived guarantees

A handshake pattern is valid only if it follows a few rules:

- messages alternate
- DH operations use only keys already known
- every key sent is used in a later DH operation
- no key is sent and no DH operation performed twice
- `psk` requires an `e`
- no encryption follows a DH operation involving a party's static key unless the matching ephemeral DH has happened too

Noise Explorer recasts these rules as typing rules over a context of the tokens seen so far: each token checks its preconditions and extends the context, so a valid pattern is simply a well-typed one, and this is checked before anything is generated.

The security properties of each payload are likewise read off its position in the pattern, and the specification tabulates them per message for every fundamental pattern. *Source* properties (authentication, graded 0–2) range from none to sender authentication that holds even if the receiver's private key has leaked (resistance to key-compromise impersonation). *Destination* properties (confidentiality, 0–5) range from cleartext to strong [forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy). *Identity-hiding* properties (0–9) describe who can learn each party's static key, and when. Guarantees grow along the handshake, with early payloads weaker; the application decides what is safe to send when.

## Composition

One handshake pattern describes one protocol; switching between protocols is outside the core framework. Yet after the first message, the responder may have reasons to switch: it may not support the initiator's choice, or the initiator's 0-RTT attempt may fail, e.g., because the responder's static key has changed. The party initiating a protocol switch plays the role of the initiator in the new protocol. Noise introduces *Alice* and *Bob* roles that, unlike initiator and responder, persist across such a switch. The `fallback` modifier supports such switching by turning the first message received into a pre-message of a Bob-initiated pattern. Composition thus reuses state by reinterpreting a received message rather than through a new construct.

Some things still remain the application's responsibility: protocol negotiation, which must be bound into the handshake (e.g., via the prologue) to resist [downgrade attacks](https://en.wikipedia.org/wiki/Downgrade_attack); whether to trust a peer's static key, e.g., via certificates, pinning, or out-of-band checks carried in payloads; and message framing. This is where the complexity returns: advertising options and switching securely fall outside the per-pattern guarantees and their analysis.

## Verification: Noise Explorer

Noise Explorer verifies patterns in the *symbolic model*: a [Dolev–Yao](https://en.wikipedia.org/wiki/Dolev%E2%80%93Yao_model) attacker controls the network and can read, drop, and forge messages, while cryptographic primitives are *perfect black boxes*, with, e.g., DH captured by algebraic equations. [ProVerif](https://en.wikipedia.org/wiki/ProVerif) then proves the security properties automatically, without incurring manual proof burden, for unboundedly many sessions. Each model combines a fixed, curated header (primitives and state-transition functions) with a part generated per pattern: read and write functions for each message, invoking exactly the transitions its tokens imply, along with events, queries, and the top-level process. In that process, Alice and Bob talk to each other and to Charlie, who stands for a compromised participant whose whole state is held by the attacker.

The specification's security grades become event-based queries per message, i.e., checkable claims. Authentication is a correspondence property: if Alice accepts a message from Bob, then Bob sent it, unless certain keys have leaked. Confidentiality is a secrecy property: the attacker learns a payload only if certain keys leak. The model has limits, though. Session identifiers are split per party for performance, an approximation; integer grades cannot express which combination of secrets must leak, which matters with PSKs; identity hiding is not modeled; and symbolic proofs give no concrete security bounds, and applying computational tools such as CryptoVerif was left as future work.

## Implementations from the same pipeline

From the same pattern, Noise Explorer also generates readable implementations in Go and Rust. They are small: hundreds of lines, against thousands for typical TLS libraries. Each pattern compiles to a fixed sequence of per-message steps, leaving no general state machine to get wrong. The model and the code correspond by construction, as they share one generator (though the code itself is not verified).

Rust's type-system features are used only in part. In Noise Explorer's generated Rust, types guard sizes, nonce use, and key erasure ([zeroization](https://en.wikipedia.org/wiki/Zeroisation)), but there is no [typestate](https://en.wikipedia.org/wiki/Typestate_analysis): handshake progress is a run-time message counter. The established [snow](https://github.com/mcginty/snow) crate is also run-time, except for the type-level switch from handshake to transport. Newer crates, such as [hiss](https://docs.rs/crate/hiss), derive per-message typestate from the pattern, which thus acts as a type-level protocol specification, in line with the session-type reading mentioned in Pattern language above.

## Notes

1. <a id="note-1"></a>T. Perrin, [The Noise Protocol Framework](https://noiseprotocol.org/noise.html), revision 34, 2018-07-11.
2. <a id="note-2"></a>N. Kobeissi, G. Nicolas, K. Bhargavan, [Noise Explorer: Fully Automated Modeling and Verification for Arbitrary Noise Protocols](https://eprint.iacr.org/2018/766), IEEE EuroS&P 2019.

## Key points

The most interesting and relevant points from this exploration:

- **Protocol as a minimal description**: a protocol is written as just a short sequence of messages in a tiny token language; one fixed set of processing rules, designed and scrutinized once, determines all the intricate state handling.
- **Uniformity over expressiveness**: deliberately restricting what can be expressed gives a whole family of protocols the same form, which makes them easy to compare and to analyze by the same means.
- **Guarantees read off the description**: the security properties of each message follow from the steps that precede it in the protocol description; they are graded per message and grow as the protocol progresses, rather than being stated only for the protocol as a whole.
- **Well-formedness as typing**: the validity rules for protocols can be expressed as typing rules, where each step is checked against the context of the steps so far and extends it; invalid designs are rejected before any model or code is generated.
- **Model and code from one source**: the same short description generates both a formal model, verified automatically, and a small, readable implementation, so the two correspond by construction.
- **Protocol description as a type**: a fixed sequence of messages reads as a session type, from which a type for each stage of the protocol can be derived, so that the compiler rejects steps taken out of order.
- **Agreement on history by hashing**: each party keeps a running hash of the agreed context and all messages so far, and cryptographically binds every further message to it; any divergence between the parties' views then makes the protocol fail, with no explicit comparison.
- **Composition by continuation**: switching to another protocol midway needs no special construct, because a message already received can be treated as prior knowledge that the next protocol starts from.
- **Guarantees stop at protocol boundaries**: analyzing each protocol separately doesn't cover negotiating which one to run or switching between them, so the complexity avoided within a protocol returns where protocols are combined.
