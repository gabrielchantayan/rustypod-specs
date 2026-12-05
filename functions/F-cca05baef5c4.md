<!-- Trusted provenance: F-cca05baef5c4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cca05baef5c4

## Purpose

F-cca05baef5c4 performs a long, state-mutating sequence of indirect calls and memory accesses, then enters an unconditional loop. Its visible effects include repeated 16-bit stores, byte-selected writes into low numeric addresses, 32-bit field updates, shared-state assignments, and continuing indirect calls.

No domain-level purpose is established. Initialization, reset, and low-level device control are possible interpretations of the repeated clears, but remain **inferred intent**, not contractual outcomes.

This contract describes the supplied static representation. Reaching any later operation is conditional on preceding calls returning and preceding accesses completing. It does not establish that all displayed addresses are usable in an ordinary process.

## Interface

### Explicit arguments

| Position | Displayed width or interpretation | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit use |
| Second | 32-bit opaque value | No explicit use |
| Third | Pointer to a nominal signed 16-bit element, converted to 32-bit numeric addresses | Direct store destination and basis for scaled addresses |
| Fourth | 16-bit opaque value | Payload for early 16-bit stores |

The third argument does not establish an array or bounded object. Multiplication applies to its numeric address, not to an index within a declared allocation.

### Additional inputs

Execution also depends on incoming execution-context values not represented by the four arguments:

- A control-flow-related value used to construct the first indirect target.
- A 32-bit value shifted left by four for an entry call.
- A signed 16-bit value whose shifted low 16 bits become store payloads.
- Primary, paired, and auxiliary result channels from indirect calls.
- Shared locations and memory reached through computed addresses.

The calling convention and the initialization requirements for these inputs are **documented_only**.

For clarity, this contract assigns descriptive roles to shared locations: **address basis**, **reset state**, **secondary state**, **shared selector**, **fixed low-address word**, and **publication state**. These labels do not assert purpose, ownership, or non-aliasing.

### Results and preconditions

There is no established returned payload or normal completion. The displayed body ends in an unconditional loop. It provides no explicit success result, error code, cancellation interface, or completion notification.

For a particular execution prefix to complete:

- Every reached indirect target must support the actual calling convention.
- Each computed destination or source must permit the specified access width and direction.
- Required alignment must hold.
- Dependency results used as addresses must be suitable for subsequent accesses.
- Incoming execution-context values must support the operations that consume them.

A valid third-argument destination alone is insufficient. The function also accesses scaled addresses, dependency-derived memory, shared locations, numeric address zero, and numeric address one. No visible checks enforce these requirements.

## Behavior

### Widths, arithmetic, and ordering

Working words and numeric address calculations are represented as 32 bits. Earlier stores are predominantly 16 bits; later accesses include 8-bit and 32-bit operations.

Arithmetic examples below use a **32-bit bit-pattern interpretation**: multiplication and left shifts retain the low 32 bits; narrow stores retain the destination width. This is not a claim that every displayed signed expression has defined source-language overflow behavior.

Unsigned right shifts insert zeros. In particular:

- Right shift by 22 produces at most 1,023.
- Right shift by 18 produces at most 16,383.
- Retaining the low 30 bits and then shifting right by 20 produces at most 1,023.

Displayed sequencing is significant. Repeated stores remain distinct events. A captured value remains distinct from a later reload, even when both originate at the same shared location.

No finer operand-evaluation order is established where multiple reads occur within one expression. Endianness, atomicity, and inter-thread memory ordering are not established.

### Entry calls and argument-derived stores

Four indirect calls precede the first direct store. They are arranged as two call pairs. Entry arguments include twice the third argument’s numeric address and the additional incoming 32-bit value shifted left by four.

The first direct stores are:

1. A 16-bit store of the fourth argument at twice the third argument’s address.
2. A 16-bit store at the third argument itself, containing the low 16 bits of the incoming signed 16-bit value shifted left by five.

Eight alternating store pairs follow, each targeting the 128-times address and then the 64-times address:

| Pair positions | Payload at 128-times address | Payload at 64-times address |
|---|---|---|
| First | Fourth argument | Incoming 16-bit value shifted left by five, truncated |
| Second through fourth | Fourth argument | Third argument’s address shifted left by seven, truncated |
| Fifth through eighth | Zero | Same truncated shifted-address payload |

There are no intervening visible calls within this store sequence.

### Address-basis reads and clearing

Before the first address-basis clearing store, the shared address basis is read **three separate times**, in this order:

1. A value is captured for the final four destinations.
2. Another value is read and multiplied by 32 to capture a destination.
3. Another value is read and multiplied by 64 to select the first destination.

The six subsequent stores are all 16-bit zero stores:

- First, at 64 times the **third** read.
- Second, at 32 times the **second** read.
- Third through sixth, at alternating factors **1,048,576** and **524,288** of the **first** read, with that pair repeated twice.

Thus, the final four destinations use one retained value; the first two do not. No visible call separates the three reads, but concurrent modification and other access-sensitive behavior are not excluded.

The reset state is then cleared. Setup call chains include zero argument groups, forwarding of returned words, and shifted returned values. Two further reset-state clears occur among these initial chains.

Some calls expose results represented as two 32-bit components of a 64-bit quantity. Both components are forwarded, and upper components subsequently supply address calculations and call arguments. This does not establish a conventional 64-bit return convention.

### Dependency-derived 16-bit accesses

A substantial phase constructs addresses by shifting dependency-produced words left by 16. Store destinations include:

- Twice a constructed address.
- The constructed address itself.
- The constructed address plus a masked displacement.
- 256 times a constructed address.
- That 256-times address plus another dependency-produced word.

The displacement retains the low 24 bits of the constructed address, then shifts right by 14. It is a byte displacement, not a 16-bit element count. Its general bound is 1,023; for an address already shifted left by 16, its possible values are multiples of four no greater than 1,020.

Payloads include zero, retained narrow values, truncated shifted addresses, and a masked bit selection shifted left by 15 before a 16-bit store. That last form retains only the selected value’s low bit, giving either zero or 0x8000.

An address formed by a 16-bit left shift has zero low 16 bits. Storing that address, or a further left-shifted version, into 16 bits therefore produces zero under the stated bit-pattern interpretation. This observation does not remove the stores or validate their destinations.

The phase also includes narrower-address stores derived from a masked address fragment, repeated doubled-address/direct-address stores carrying a dependency result’s low 16 bits, and four zero stores alternating factors **8,388,608** and **4,194,304** of a retained upper-address fragment. Another reset-state clear follows.

### Zero-derived and auxiliary-result destinations

A subsequent phase explicitly sets relevant working values to zero and passes zero-derived arguments through indirect calls. The particular retained values used for twelve following 16-bit store addresses are not visibly replaced by those calls.

All twelve destinations therefore evaluate to numeric address zero, and all twelve payloads are zero under the displayed dataflow. These are not established buffer-relative operations.

After another reset-state clear, a call chain supplies a primary-result destination. Two 16-bit zero stores target twice that address and then the address itself.

Four later groups obtain destinations through an auxiliary result channel:

- The first three groups each perform the doubled-address/direct-address zero-store pair twice.
- The fourth performs that pair once.

The auxiliary channel’s ABI meaning is unresolved.

Immediately after the fourth group, the **secondary state is explicitly assigned zero**. This is its first visible assignment and precedes the long byte-mediated phase.

### Byte-mediated updates and partial layouts

Many later operations read an unsigned byte from a computed address, then use the byte’s **value plus 17** as the destination of a byte store. For this explicit byte-selector pattern, destinations range from 17 through 272 inclusive.

Payloads include low bytes of words, shifted words, and zero. A subsequent clear often reads a selector again after intervening calls. It need not target the earlier destination. Some clears instead use a different source-address calculation altogether.

Selector-source calculations include scaled words plus one, dependency-derived record fields, and retained selector values used in further address calculations. Factors include two, four, 16, 64, 128, 1,024, 2,048, and larger powers of two.

These accesses do not establish one uniform table or object format. Visible partial layouts include:

| Relationship | Established access |
|---|---|
| Derived base plus zero | 32-bit read |
| Derived base plus four | 32-bit read |
| Derived base plus 12 | Address forwarded to calls |
| Various bases plus 20 | 32-bit reads or stores |
| Some bases plus one and plus 17 | Byte accesses |
| A separately scaled base plus 28 | Byte store |

In the record-oriented portions, words at offsets zero and four supply a selector-source basis and a payload, while an address at offset 12 is forwarded. Calls may modify those records; captured values are not automatically reloaded.

### Shared-location capture and reload boundaries

The following shared accesses must remain distinct from the generic patterns above.

**Secondary state: complete visible sequence**

1. Its first explicit zero assignment occurs immediately after the fourth auxiliary-result destination group.
2. Much later, after additional calls and field operations, it is read and captured. Further calls intervene before a 32-bit store places that **captured value shifted left by five** at a dependency-derived four-times base plus 20. The value is not reloaded for that store.
3. Later still, after further record-oriented operations and calls, the secondary state is explicitly cleared again.
4. A call chain follows, then a 32-bit zero store at a dependency-derived four-times base plus 20. Only afterward is the secondary state read and retained.
5. That retained value supplies the low-byte payload of a shared-selector-addressed write, a call argument shifted left by two, another call argument shifted right by six, and a later byte payload shifted right by 22.
6. Subsequently, the secondary state is read **again**, separately. This new value is multiplied by **33,554,432** to capture a destination basis. After intervening calls, a 32-bit store writes at that captured basis plus 20.

Neither zero assignment proves any later read is zero. Calls and potentially aliasing stores intervene. The two later captures are also not interchangeable: one supplies payloads and call arguments; the other supplies a destination.

**Shared selector: three distinct reads**

- The first read occurs during the long byte-mediated phase. Its captured value selects a zero-byte destination at value plus 17 and is reused in subsequent call arguments before a later byte read derives a new selector.
- The second read occurs after the secondary state’s second clear and subsequent capture. Its value selects the destination receiving the retained secondary state’s low byte.
- The third read occurs after another intervening call chain. Its captured value selects a byte destination receiving the retained secondary state shifted right by 22. After further calls, that **same final capture**, without another shared-selector read, addresses a 32-bit read at **64 times its value**. The resulting word is then stored at four times that word plus 20 and retained for later effects.

The declaration width of the shared selector is not supplied. Its direct reads must not automatically inherit the 0–255 bound established for explicit byte reads.

**Fixed low-address word**

At one captured base, the function reads a 32-bit word at offset zero and shifts it left by ten. It then writes byte value 8 at that base plus 17. A call receives the shifted word and an independent read of the fixed word at numeric address **68**.

After intervening calls, byte value 5 is written at the same captured base plus 17. The next call receives a newly produced shifted argument and a **second, independent read** of the fixed low-address word.

Much later, a **third read** of the fixed word supplies a 32-bit store at eight times a dependency result plus 20. A masked portion of that dependency result is retained across further calls. A subsequent 32-bit read at that masked value **plus 68** supplies another field store. This is a separate derived-address access, not necessarily another access to numeric address 68.

### Publication and terminal execution

A dependency-produced unsigned word is shifted right by 18 and assigned to the publication state. The retained value is at most 16,383; shifting that retained value right by 19 for later arguments therefore yields zero. A later, separate dependency result also undergoes an 18-bit right shift without another visible publication-state assignment.

Additional field stores and low-address selector operations precede the terminal loop.

Immediately before the loop, an unsigned byte is read at numeric address one. The function writes the low byte of a dependency-produced word shifted left by two at the selector value plus 17.

Each loop iteration:

- Performs an ordered five-call chain using the current shifted word and the preceding selector.
- Rereads the unsigned byte at address one.
- Writes a byte at that freshly selected value plus 17.
- Performs another five-call chain and retains a newly produced word shifted left by two for the next iteration.

The first loop-body payload is the pre-loop shifted word logically shifted right by 22, truncated to eight bits. The retained payload source is subsequently set to zero and is not visibly replaced thereafter. Later loop-body payloads are therefore zero, although call arguments and selector values may continue changing.

There is no visible break, timeout, cancellation check, or return.

## Side effects

The memory footprint is broad and execution-dependent. No bounded output region, exclusive ownership, or transactional boundary is established.

Observable effects include repeated narrow stores, stores at numeric address zero, byte-selector reads, low-address writes, field updates, shared-state accesses, and unbounded calls and writes in the terminal loop.

No allocation or release operation can be identified by semantics. Unknown calls may allocate, release, retain references, modify globals or pointed-to memory, perform I/O, fail, or never return. Passing an address does not establish ownership transfer.

No explicit synchronization, rollback, validation failure, or recovery path is visible. Failure may leave all preceding effects in place. Aliasing can connect nominally separate shared locations and derived destinations.

## Dependencies

The supplied identity mapping resolves only **F-cca05baef5c4** itself. No opaque function IDs or contracts are supplied for the indirect callees.

Indirect dependency identities are therefore **documented_only**; assigning invented function IDs would imply unsupported resolution.

Their visible roles include entry-context-derived targets, calls exposing primary or auxiliary results, calls exposing paired result components, and consumers of shifted words, zero groups, and record-relative addresses.

Call order remains observable even when a result is ignored. No call is assumed to preserve globals, retain memory unchanged, preserve ownership, or return normally.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Early widths.** With third-argument address 0x1000, fourth argument 0xBEEF, and incoming 16-bit value 3, successful entry calls are followed by 16-bit stores of 0xBEEF at 0x2000 and 0x0060 at 0x1000. The 64-times and 128-times destinations are 0x40000 and 0x80000.

2. **Address-fragment truncation.** For that third argument, shifting its address left by seven gives a zero low 16-bit payload. The corresponding repeated narrow stores contain zero.

3. **Distinct basis reads.** If the first, second, and third address-basis reads yield 1, 2, and 3, the six zero-store destinations are, in order: 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

4. **Byte-selected destination.** An explicit byte selector of 0x7F and payload word 0x123456AB produce byte 0xAB at numeric address 0x90, not relative to the selector source.

5. **Reload across calls.** If repeated selector reads yield 2 and then 9, the initial write targets 19 and the later clear targets 26.

6. **Secondary-state capture.** If the earlier secondary-state capture yields 3, its dependent shifted 32-bit store contains 96 even if calls subsequently change the shared location. A later destination capture yielding 2 selects address 67,108,884 after multiplication and the 20-byte displacement.

7. **Final shared-selector reuse.** If the third shared-selector read yields 3, the later dependent word read targets address 192 despite intervening changes to the shared selector. The earlier selected byte store targets 20.

8. **Independent low-address reads.** If the first two fixed-word reads yield 10 and 20, their respective calls receive those distinct values. A later read at masked value plus 68 is not constrained by either value.

9. **Zero-address segment.** Reaching the twelve-store segment requires support for twelve 16-bit zero stores at numeric address zero. No null-address rejection is implemented.

10. **Terminal behavior.** A pre-loop shifted word of 0xFFC00000 gives first loop-body payload 0xFF; later payloads are zero. Fresh selectors still choose destinations. If calls and accesses continue succeeding, execution never returns.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and completeness of the displayed interface.
- Meaning of incoming execution-context values and auxiliary result channels.
- Indirect dependency identities, signatures, errors, and ownership rules.
- Whether paired result components represent one 64-bit return.
- Shared-location widths absent explicit declarations.
- Memory mapping, alignment enforcement, endianness, atomicity, and exception behavior.
- Aliasing and concurrent modification.
- Whether low-address operations represent intended mapped-memory behavior.
- Behavior of omitted regions and the intended purpose of the terminal loop.

## Evidence

**Established static evidence:** the supplied representation displays four argument positions, ordered indirect calls, width-specific memory operations, distinct shared-location captures and reloads, exact scaling factors, and an unconditional terminal loop.

**Evidence limitations:** accompanying diagnostics report overlapping symbols and omitted unreachable regions. They do not establish omitted behavior or justify reconstructing additional paths.

**Inferred intent:** repeated clearing and state updates resemble initialization or low-level control. No domain interpretation is required by this contract.

**Verification status:** static analysis only. No runtime tests have been performed. No dependency implementations, executable behavior, memory map, or external interface documentation were inspected.
