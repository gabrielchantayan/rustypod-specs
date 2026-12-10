<!-- Trusted provenance: F-c7cc9d35cdf2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c7cc9d35cdf2

## Purpose

F-c7cc9d35cdf2 performs an ordered sequence of indirect invocations, transforms captured results, and then accesses memory through computed addresses and named fixed-address globals. Its final represented interaction is an unresolved invocation receiving four 32-bit values.

**Established static evidence:** argument forwarding, shifts and masks, apparent 64-bit dependency results, reuse of captured values, explicit mixed-width memory accesses, repeated stores, declaration-dependent global accesses, and a terminal invocation.

**[INFERENCE] Inferred intent:** some address-bearing values and stores resemble relationships between records. No application-level purpose, data-structure invariant, allocation protocol, or textual-output operation is established. Constants that coincide with character encodings remain numeric values.

This contract describes static evidence and conditional consequences. It does not establish successful execution or normal completion.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | Forwarded to the first invocation. |
| Second argument | 32 bits | No explicit use in the represented body. |
| Third argument | Unsigned 32 bits | Logically shifted right by four for early invocations. |
| Fourth argument | Unsigned 32 bits | Logically shifted right by two for an early invocation. |

No direct dereference of the first or second argument is represented. Their interpretation and ownership are **documented_only**.

The second argument has no established direct effect. This does not establish independence from incoming machine state omitted by the representation.

### Implicit inputs and outputs

Execution depends on incoming control state, computed invocation destinations, dependency results, additional call-produced register values, mutable memory, and undeclared fixed-address globals.

There is no explicit returned value. Observable outputs are invocation interactions and memory effects. A return is represented after the terminal invocation, but whether that invocation returns is **documented_only**.

### Preconditions

Every reached invocation destination must support execution under the applicable calling convention. Every reached memory access must be permitted at its actual width and address.

The body establishes no pointer, bounds, alignment, mapping, lifetime, or executable-destination validation. Low-address accesses prevent assuming suitability for an environment with unmapped low memory.

For named globals, their missing declarations are prerequisites for determining actual access widths and assignment conversions. A receiving 32-bit value or an explicitly byte-converted assignment value does not supply those declarations.

## Behavior

### Widths, arithmetic, and ordering

A **word** is 32 bits, a **halfword** 16 bits, and a **byte** eight bits. Explicitly sized pointer accesses establish their represented widths. Explicit unsigned-byte reads used as words are zero-extended; explicit byte and halfword destinations retain the corresponding low bits.

These rules do **not** determine the underlying widths of named-global accesses.

Unsigned right shifts are logical. The shifted third argument is at most 0x0fffffff; the shifted fourth argument is at most 0x3fffffff. Logical extraction from an apparent 64-bit result above bit 35 yields at most 28 bits; extraction above bit 43 yields at most 20 bits.

Several expressions use signed intermediates. Arithmetic deductions below use a conditional **32-bit bitvector model**, reducing word results and addresses modulo 2³². This does not establish portable signed-overflow, signed-left-shift, or pointer-arithmetic behavior.

Ordering means the sequence represented by the body, not atomicity, synchronization, or physical bus transactions. Separately represented reads and writes remain separate events even when ordinary memory would make some repetitions redundant.

### Dependency-mediated phase

The first invocation receives the first argument. Two invocations without represented arguments follow; the latter supplies a word whose left-shift-by-eight result is passed onward.

The remaining invocation sequence includes:

- Calls without represented arguments and calls with up to four represented word arguments.
- Forwarding of the shifted third and fourth arguments.
- Consumption of word results, apparent 64-bit results, and additional call-produced register values.
- Separate use of low and high word portions.
- Reuse of captured results across intervening invocations.
- Explicit zero arguments and expressions that reduce to zero under bitvector arithmetic.
- Masks selecting low 24, 21, 20, 19, 18, 17, 16, 15, 13, and 11 bits.

Masks describe value transformations, not memory-access widths. A zero argument does not authorize eliminating an invocation.

No local input-dependent branch or retry loop is established. The complete invocation-site trace is not independently tabulated here and remains **documented_only as acceptance coverage**. Invocation order, destination equivalence, and dependency effects must not be inferred from this omission.

### Values entering the memory phase

The following roles identify captured values, not declared objects:

| Role | Conditional derivation |
|---|---|
| Scaled base | A dependency-produced word multiplied by 2²⁵. |
| Shifted base | A separately captured dependency-derived word shifted left by 25. |
| Masked quantity | A dependency-produced word shifted left by eight, masked to fifteen bits, then logically shifted right by six. |
| Small base | Twice the masked quantity. |
| Final pair | Low and high words of the last apparent 64-bit result before the stores. |

Under the bitvector model, the scaled and shifted bases have 25 low zero bits. The masked quantity is a multiple of four from zero through 508; the small base is a multiple of eight from zero through 1016.

### Initial stores and read-back

The initial stores, in represented order, are:

- A word containing the shifted base at final-pair high word + 0x14.
- A byte containing the high word’s low byte at shifted base + 9.
- A word containing the scaled base at 256 times final-pair low word + 0x54.
- A byte containing the shifted base’s low byte at shifted base + 9.

The last byte value is zero under bitvector arithmetic. The earlier byte value need not differ.

Next, a zero word is written at scaled base + 0x14, and an unsigned byte is captured from scaled base + 5. Before reading back the word at scaled base + 0x14, the function writes a zero word at small base + 0x14 and writes the captured byte, zero-extended, as a word at scaled base + 0x34.

**Under bitvector addressing, ordinary sequential memory, and no external mutation, that word read-back is zero.** Both relevant bases are multiples of eight, so their offset-0x14 word ranges either coincide or do not overlap. The offset-0x34 store cannot overlap the offset-0x14 word. No dependency invocation intervenes.

The function then repeats the small-base zero-word store and performs two byte stores at small base + 0x15 using the captured read-back’s low byte. Both byte values are conditionally zero. Device-memory behavior and asynchronous mutation are outside this proof.

### Named fixed-address globals

The supplied body does not include declarations for the named globals. For **every named-global read or assignment below**, underlying access width, declared signedness, and declaration-dependent conversion details are **documented_only**.

| Address or role | Represented value handling |
|---|---|
| 0x00000005 | Read and convert to an unsigned 32-bit address-bearing value. |
| 0x00000001 | Assign an explicitly eight-bit-converted small base. |
| 0x00000054 | Assign the loaded scale word shifted left by one. |
| 0x00000015 | Assign an explicitly eight-bit-converted small base. |
| Repeated-region anchor source | Read and capture as a represented 32-bit signed value. |
| 0x00000060 | Assign numeric value 0x20. |
| 0x000000a9 | Read and capture as a represented 32-bit value. |
| 0x0000003a | Assign an expression formed from a character-sized conversion of the adjusted value, multiplication by eight, and addition of 0x30. |
| 0x00000067 | Assign an explicitly eight-bit-converted captured 0x000000a9 value; subsequently read afresh at three represented sites. |
| 0x00000021 | Assign from the first fresh global read at 0x00000067, subject to the source and destination declarations. |

In particular:

- The assignments at 0x00000001, 0x00000015, and 0x00000067 are not established to be byte-wide stores.
- The assignments at 0x00000054 and 0x00000060 are not established to be word-wide stores.
- The assignments at 0x0000003a and 0x00000021 likewise have no established destination width.
- Capturing the anchor or 0x000000a9 value in 32 bits does not establish a 32-bit source access.
- The converted value from 0x00000005 is not established to be between zero and 255.
- The character-sized intermediate at 0x0000003a does not establish the final destination width or resolve character signedness.

These are distinct from explicitly sized pointer accesses that happen to reach fixed addresses.

### Reads and mutations before the repeated region

After the initial repeated byte stores, the function reads the global at 0x00000005 and converts its value to an unsigned word. The assignment at 0x00000001 follows. A computed byte store then uses the converted global-derived base + 0x15.

Subsequent operations mix byte stores, word loads used as addresses, self-valued stores, and repeated writes. Offsets include 0x04, 0x05, 0x09, 0x0d, 0x11, 0x14, 0x15, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. These offsets do not establish a record layout.

The **loaded scale word** is the explicit 32-bit load through the converted global-derived base + 0x54. That load precedes a word store of the initial read-back to the same computed address. Later computations retain the earlier loaded scale word.

Address-bearing values obtained at offset 0x74 become bases for offset-0x54 stores. Other stores place captured bases into their own offset-0x24 or offset-0x14 locations. Repeated reads of the same expression remain separate represented reads; aliasing or external mutation may distinguish them.

The named-global assignment at 0x00000054 receives twice the loaded scale word under bitvector arithmetic. It occurs between a computed word store at small base + 0x14 and subsequent stores at that location. The named-global assignment at 0x00000015 occurs after two further byte stores at small base + 0x15.

A separate byte-selected word drives explicitly sized constant stores:

- Byte 0x3a at four times that word.
- Halfword 0x003a at eight times that word.
- Word 0x0000003a at four times that word + 0x20.

Those widths are established independently of the undeclared global at 0x0000003a.

Define the **adjusted value** as four times the loaded scale word minus 150. Define the **arithmetic base** as four times the adjusted value. Under bitvector arithmetic, the arithmetic base equals sixteen times the loaded scale word minus 600. No underflow or bounds check is represented.

At arithmetic base + 0x20, ordered word stores supply 0x20, then 0x2f, then a freshly read unsigned byte from arithmetic base + 4, zero-extended, then 0x20 again.

### Repeated four-store region

The function next reads the named fixed-address anchor source into a captured 32-bit value, the **repeated-region anchor**. The source read’s width remains declaration-dependent. The named-global assignment of 0x20 at 0x00000060 follows that capture.

Each represented group contains, in order:

1. A word store at a scale-derived destination + 0x54.
2. A byte store at repeated-region anchor + 0x19 carrying the arithmetic base’s low byte.
3. A byte store at arithmetic base + 0x11 carrying the anchor’s low byte.
4. A word store at repeated-region anchor + 0x34.

The first group derives its first destination and last stored word from eight times the loaded scale word. Later groups derive them from eight times the adjusted value. The first store’s value is a separately captured four-times-scaled byte-selected word.

Different derivations can coincide. With loaded scale word 50, both eight-times-derived values are 400, and both first-store destinations are 0x1e4.

The region contains literal repetitions using captured values, not refreshed anchor reads. Its exact multiplicity is not independently tabulated here and is **documented_only as acceptance coverage**, not intrinsically unknowable. Collapsing repetitions is not established as equivalent.

### Late captures, globals, and overlapping stores

After the repeated region, the function captures the declaration-dependent global at 0x000000a9 into 32 bits and performs an explicit word load at offset 0x74 through the retained four-times-scaled byte-selected base. The named-global assignment at 0x0000003a follows.

A **late anchor** is the retained doubled byte-selected word used for subsequent offset-0x14, offset-0x44, and other accesses. The function captures a word at late anchor + 0x14 and another at arithmetic base + 4.

Computed byte and word mutations follow, including byte 0x6c at arithmetic base + 8 and a self-valued word store at late anchor + 0x54.

The global sequence is significant:

- Assign the low eight bits of the captured 0x000000a9 value to the global at 0x00000067, subject to its declaration.
- Explicitly load a word from late anchor + 0x44.
- Read the global at 0x00000067 afresh and assign its value to the global at 0x00000021.
- Later, read the global at 0x00000067 afresh for each of two separate explicit byte stores at arithmetic base + 9.

The latter two destinations enforce eight-bit destination conversion. They do not establish byte-wide global reads. Intervening computed stores may alias the global; no later read is required to reproduce its earlier value.

A byte store at arithmetic base + 0x10 precedes a word store at that same address. The word value is captured from arithmetic base + 0x40 before that word store. Intervening accesses must be preserved.

Another explicit byte store uses a signed right shift of the captured late-anchor offset-0x44 word. Its count is the arithmetic base’s low byte. Under bitvector arithmetic, possible counts are 8, 24, 40, …, 248. Only 8 and 24 are below 32. Negative-operand right-shift behavior and counts at least 32 remain **documented_only**.

### Terminal accesses and invocation

The **terminal base** is explicitly loaded as a word from late anchor + 4. It is distinct from the late anchor and arithmetic base.

The function writes halfword 0x0065 at twice the terminal base, then captures a word from terminal base + 0x64. Additional mutations follow, including a word store of 100 at a separately captured computed base + 0x54.

It then captures the word at terminal base + 0x74 and separately loads late anchor + 0x64. Final stores:

- Write the terminal base’s low byte at late anchor + 9.
- Write the retained terminal-base offset-0x64 word at the later late-anchor-derived value + 0x54.
- Write that later late-anchor-derived value as a word at twice the retained terminal-base offset-0x64 word.

The final unresolved invocation receives:

| Position | Value |
|---|---|
| First | 0x00000072 |
| Second | Retained word from terminal base + 0x64 |
| Third | Earlier captured word from late anchor + 0x14 |
| Fourth | Captured word from terminal base + 0x74 |

The second argument is not the later late-anchor offset-0x64 value. Aliasing writes do not retrospectively refresh captured arguments.

## Side effects

Effects include dependency interactions, explicitly sized computed-address accesses, declaration-dependent global accesses, overlapping writes, repeated stores, and the terminal invocation.

No allocation, release, retention, ownership transfer, or reference-counting obligation is established. Storing or forwarding an address-bearing word does not establish ownership.

No purity, transactionality, atomicity, reentrancy, or thread-safety guarantee is established. Unknown global widths also prevent defining all affected byte ranges or global-overlap relationships.

No explicit error return, rollback, compensation, or cleanup sequence is represented. A fault or non-returning dependency may leave earlier effects in place.

## Dependencies

The supplied opaque identity identifies only **F-c7cc9d35cdf2**. No outgoing destination has a supplied opaque function ID; outgoing identities remain **documented_only** rather than being invented.

Unknown dependency properties include signatures, return conventions, global preservation, memory mutations, retention, allocation, release, exceptions, faults, and non-return. Different invocation sites are not established to share a destination.

The first destination depends on incoming control state. The terminal destination is unresolved. Neither is established to be an ordinary returning function.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Input extraction

Third-argument values 0x120 and 0x12f both contribute 0x12 after their logical shift. This does not establish equivalent whole-function behavior.

A fourth argument of 0xffffffff contributes 0x3fffffff.

### Initial overwrite and read-back

Under bitvector arithmetic, a final-pair high word ending in 0xab causes the two initial byte stores at shifted base + 9 to carry 0xab and then zero. If it ends in zero, both values are zero.

Under the stated ordinary-memory assumptions, the initial word read-back is zero even when the intervening small-base zero store coincides with it.

### Access width versus value conversion

An explicit unsigned-byte read of 0x80 produces word value 0x00000080 when zero-extended.

An eight-bit-converted value assigned to the global at 0x00000001 does not justify acceptance requiring a one-byte destination access. Likewise, assigning 0x20 at 0x00000060 does not justify requiring a four-byte destination access.

A 32-bit capture from 0x000000a9 does not justify requiring a four-byte source read.

### Fresh global reads

If a computed store changes the global at 0x00000067 between its two later uses, the explicit byte destinations must use their respective fresh global-read values after destination conversion. Acceptance must not substitute the original captured 0x000000a9 low byte.

The assignment at 0x00000021 follows its own fresh global read; neither access width is established.

### Coincidence and shift boundaries

Loaded scale word 50 makes the adjusted value 50. Both repeated-group derivations then yield 400.

Loaded scale words 38, 39, and 40 produce arithmetic bases and shift counts 8, 24, and 40 respectively. The last case establishes no defined shift result. Counts zero and 255 are excluded under the bitvector model.

### Intermediate effects and terminal snapshots

Where individual writes are observable, the four arithmetic-base offset-0x20 writes must not be reduced to the final 0x20 alone.

If the terminal invocation is reached, it must receive the specified snapshots, not newer similarly offset loads. A late fault need not undo earlier successful stores.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and normal-return reachability.
- Fidelity of represented types, invocation boundaries, and control flow.
- Complete invocation-trace coverage and exact repeated-group multiplicity in this contract.
- Dependency identities, effects, preservation guarantees, and ownership obligations.
- Declarations, underlying widths, signedness, and assignment conversions of all named globals.
- Character-conversion details in the 0x0000003a expression.
- Signed overflow, signed shifts, excessive shift counts, and address wrapping.
- Byte order, alignment, mapping, atomicity, object lifetimes, aliasing, and external mutation.

These limitations do not erase conditional facts such as the initial zero read-back, coincident group derivations, or the constrained shift-count residue.

## Evidence

The contract is based on static inspection of the supplied body. Embedded comments, prior prose, and feedback are not independent behavioral authority.

Explicit access forms support the stated computed-access widths. Named-global declarations are absent; assignment values and receiving widths therefore support value-handling descriptions, not underlying global-access widths.

The initial zero-read-back conclusion follows from base divisibility, intervening zero stores, nonoverlapping word ranges, and absence of intervening dependency invocations.

The repeated-group coincidence follows from comparing eight times the loaded scale word with eight times its adjusted value. The shift-count constraint follows from the arithmetic base being sixteen times the loaded scale word minus 600, followed by low-byte selection.

No runtime tests, dependency execution, executable inspection, or independent memory-layout validation have been performed.
