<!-- Trusted provenance: F-bf39c02a56dd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bf39c02a56dd

## Purpose

F-bf39c02a56dd performs an ordered sequence of indirect dependency invocations, derives values from their results and implicit entry state, updates memory through mixed-width accesses, and makes a final unresolved indirect transfer.

The established output is an effect trace: dependency invocations, memory reads, and memory writes. No application-level purpose or meaningful return value is established. Repeated offsets do not prove a record layout; constants resembling characters do not prove textual output.

This contract distinguishes:

- **Established static evidence:** relationships explicitly represented by operations in the supplied material.
- **Inferred intent:** interpretations that impose no acceptance requirements.
- **documented_only:** behavior that cannot be resolved from the available evidence.

Requirements are conditional on the represented control flow being accurate and execution reaching the relevant operation.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no defined result value. It nevertheless depends on:

- Incoming control-link state selecting the first indirect target.
- An incoming register-carried word used in early shifted arguments.
- Primary and secondary result channels from dependencies.
- Memory at fixed and dynamically derived addresses.
- An unresolved final transfer target.

“No explicit parameters” therefore does not imply that the function is independently callable or input-free.

Observable outputs are dependency invocations and memory effects. No success indicator, output-buffer contract, allocation result, or ownership transfer is established.

### Widths and layouts

Explicitly typed pointer accesses establish these represented widths:

| Access | Width | Value relationship |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits; unsigned loads yield 0–255 |
| Halfword | 16 bits | Stores affect two bytes |
| Word | 32 bits | Used for payloads, address-bearing values, and constants |
| Combined dependency result | 64 bits | Low and high portions are selected separately |

A combined result does not establish an eight-byte memory object, endianness, or a physical return convention.

**Named fixed globals require a separate qualification.** Their declarations are absent. Converting a global’s value to an unsigned 32-bit value establishes the conversion result, not the global’s access width. Similarly, assigning an eight-bit-narrowed expression does not establish an eight-bit destination.

Accordingly, storage/access widths for the named globals at `0x01`, `0x05`, `0x15`, `0x21`, `0x3A`, `0x54`, `0x60`, `0x67`, and `0xA9`, and for the publication-base global at `0x087FBBBC`, are **documented_only**. Their represented value relationships and ordering remain evidence.

Most calculations use represented 32-bit words. Unsigned operations discard overflow modulo \(2^{32}\). Signed-looking shifts, multiplication overflow, address overflow, and signed narrowing require target-specific interpretation; portable arithmetic semantics are not established. Extraction above bit 31 of a combined result occurs at 64-bit width before narrowing.

### Preconditions

Normal progress requires callable indirect targets and accessible memory at every reached address and width. Alignment, low-address validity, and device-access rules are unavailable. No represented checks enforce these preconditions.

## Behavior

### Ordered dependency phase

The function begins with a long, straight-line sequence of indirect invocations. F-000000000001 uses incoming control-link state. Subsequent invocations belong to F-000000000002, an unresolved family whose targets have fixed code-relative relationships, commonly involving `0xFFE`.

The sequence contains calls with no represented arguments, calls receiving one through four arguments, word results, combined results, and uses of a secondary result channel.

Recurring relationships include:

- Shifting a returned low word left by eight bits before forwarding it.
- Forwarding a combined result’s high word independently of its low word.
- Shifting or masking either result portion.
- Repeating a transformed value in multiple argument positions.
- Forwarding explicit zero values.
- Retaining values across intervening invocations.

For example, an early invocation receives eight-bit-left-shifted and fourteen-bit-left-shifted forms of one returned word, with an eight-bit-left-shifted form of the implicit incoming word between them.

Masks include widths of 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits. Unsigned right shifts discard low bits and introduce zeros. Some transformations operate on an already shifted or masked value; their order matters.

A call without a consumed scalar result remains an observable dependency invocation. It cannot be removed or reordered on the assumption that it has no effects. Displayed arguments do not establish complete dependency interfaces or exclude implicit inputs.

The full invocation-by-invocation contract and secondary-channel definitions remain **documented_only**.

### Entry into direct memory mutation

The following semantic labels describe value relationships, not source identifiers or application fields:

| Label | Meaning |
|---|---|
| Shifted base | A retained result low word shifted left by 25 bits |
| Scaled base | Another returned word multiplied by \(2^{25}\) |
| Shifted payload | Another returned word shifted left by eight bits |
| Selector | A returned word shifted left by eight bits, masked with `0x7FFF`, then shifted right by six bits |
| Selector base | Twice the selector |
| Terminal pair | Low and high words of the last combined result before direct mutation |

Under 32-bit bit-vector interpretation, selector values are multiples of four from 0 through 508. The selector base is consequently a multiple of eight from 0 through 1016.

The first direct effects have this order:

1. A word containing the shifted base is written at the terminal high word plus `0x14`.
2. Its terminal-high-derived low byte is written at the shifted base plus `0x09`.
3. The scaled base is written as a word at 256 times the terminal low word plus `0x54`.
4. The byte at shifted base plus `0x09` is overwritten with the shifted base’s low byte, which is zero under bit-vector interpretation.

The first byte write is not eliminated by the overwrite.

Next, the function clears a word at scaled base plus `0x14`, reads an unsigned byte at scaled base plus `0x05`, clears a word at selector base plus `0x14`, and writes the zero-extended loaded byte as a word at scaled base plus `0x34`. It then reloads the word at scaled base plus `0x14`.

That reload is an actual read, not a guaranteed zero. Aliasing or special memory behavior can invalidate replacement with the earlier assigned value.

After another clear at selector base plus `0x14`, the low byte of the reloaded word is written twice at selector base plus `0x15`. These byte writes overlap the previously addressed word.

### Early fixed-global relationships

The next named-global events occur amid dynamic accesses:

- The global at `0x05` is read and its value converted to an unsigned 32-bit value. Call this the **early global base**. The evidence does not establish an eight-bit load or restrict this base to 0–255.
- The global at `0x01` receives the eight-bit-narrowed selector base.
- A byte at early global base plus `0x15` receives the selector’s low byte.
- A byte at scaled base plus `0x11` receives the shifted payload’s low byte. A word at the earlier reloaded value plus `0x54` receives the shifted payload. The byte at scaled base plus `0x11` is then cleared.
- A word is read at early global base plus `0x54`, before that location receives the earlier reloaded word.

Call the word retained from that last read the **retained base**. It drives much of the remaining address arithmetic.

Before the next named-global write, dynamic effects include a word load from scaled base plus `0x74`, selector-base-relative word loads, stores using loaded destinations, and repeated retained-base self-reference writes and byte writes. A word at selector base plus `0x14` receives a shifted call-derived value.

The global at `0x54` then receives the retained base shifted left by one bit. Afterward:

- The word at selector base plus `0x14` receives the retained base twice.
- The byte at selector base plus `0x15` receives the low byte of four times the retained base twice.
- The global at `0x15` receives the eight-bit-narrowed selector base.

These global events occur in that order, but not contiguously. Their destination widths remain **documented_only**. Dynamic accesses may alias either global.

### Intermediate dynamic updates and constants

Subsequent calculations use fourfold and eightfold forms of the retained base, loaded words, and zero-extended byte values as address bases.

A byte-loaded value is used directly as the base for a word read at offset `0x74`. This does not establish an index into an invented table.

Define the **fourfold base** as four times the retained base and the **eightfold base** as eight times that retained base, subject to the arithmetic qualifications above. The intermediate effects include:

- Word stores and reloads at offsets `0x04`, `0x14`, `0x34`, `0x44`, `0x54`, `0x64`, and `0x74`.
- Byte stores at offsets `0x09`, `0x0D`, and `0x15`.
- Self-reference stores, where a base value is written at an offset from that base.
- Repeated byte loads from a previously loaded base plus `0x05`.

A later such byte load selects a word at the byte value plus `0x74`. Call that word the **publication seed**, and twice that word the **late dynamic base**. Its value must come from the reached load, not from an earlier apparently equivalent lookup.

The publication seed determines three constant writes, in order:

| Destination | Explicit width | Value |
|---|---:|---:|
| Four times publication seed | 8 bits | `0x3A` |
| Eight times publication seed | 16 bits | `0x3A` |
| Four times publication seed plus `0x20` | 32 bits | `0x3A` |

Define the **adjusted base** as the fourfold base minus `0x96`, and the **publication address** as four times that adjusted base.

At publication address plus `0x20`, the function performs four word writes: `0x20`, `0x2F`, a zero-extended byte read from publication address plus `0x04`, and `0x20` again. The byte read occurs after the first two writes and before the third. Aliasing can therefore affect its value.

### Publication-base global and repeated writes

After those constant writes, the global at `0x087FBBBC` is read into a represented 32-bit base value, the **publication base**. The global at `0x60` then receives `0x20`, before the first publication write group.

Each publication group has four ordered effects:

| Position | Explicit access | Value |
|---|---|---|
| First | Word at a scaled destination plus `0x54` | Four times publication seed |
| Second | Byte at publication base plus `0x19` | Low byte of publication address |
| Third | Byte at publication address plus `0x11` | Low byte of publication base |
| Fourth | Word at publication base plus `0x34` | The scaled destination |

The initial group uses the eightfold base as its scaled destination. Subsequent groups use eight times the adjusted base.

The publication base is retained from its single represented global read; the groups do not reread that global. A later store aliasing the global does not itself change this retained value.

The repetitions are finite explicit writes, not a demonstrated loop or convergence mechanism. Exact multiplicity is **documented_only** here; no deduplication permission follows.

### Late fixed globals and intervening dynamic effects

After the publication stretch, the function reads the global at `0xA9` into a retained 32-bit value. Call this the **late global value**. Its original storage/access width is unresolved.

A word read at four times publication seed plus `0x74` follows. The global at `0x3A` then receives an expression derived by narrowing the adjusted base to a character-sized value, multiplying that value by eight, and adding `0x30`. Character signedness, narrowing, and destination conversion require unavailable type information; this is not an established byte-sized global store.

Next, words are retained from late dynamic base plus `0x14` and publication address plus `0x04`. Dynamic writes then:

- Put the publication address’s low byte at late dynamic base plus `0x0D`.
- Put `0x6C` at publication address plus `0x08`.
- Put the publication base’s low byte at publication address plus `0x0D` and plus `0x09`.
- Write the late dynamic base as a word at its own plus-`0x54` location.

Only after these effects does the global at `0x67` receive the eight-bit-narrowed late global value.

The function then reads a word at late dynamic base plus `0x44`. After that read, it reads the global at `0x67` to populate the global at `0x21`. Neither global’s access width or destination conversion is established.

Before the next `0x67` read, dynamic effects include:

- A byte write at publication address plus `0x10`.
- Two word writes at publication base plus `0x54`, first using the newly loaded word and then the publication address.
- A byte write at late dynamic base plus `0x01`, derived from a signed-looking right shift by the publication address’s low byte.
- A word read at publication address plus `0x40`.
- Word writes at publication base plus `0x74`, publication address plus `0x10`, and publication base plus `0x44`.

The next read of `0x67` supplies a byte store at publication address plus `0x09`.

Further intervening effects write a byte at late dynamic base plus `0x09`, write the retained late global value as a word at publication address plus `0x44`, and read a word at publication address plus `0x54`. A third represented read of `0x67` then supplies another byte store at publication address plus `0x09`.

These are three separate reads after the assignment to `0x67`: one for `0x21`, then two for dynamic byte stores. They cannot be replaced unconditionally with the originally assigned value. Intervening dynamic writes can alias the global; external or device behavior may also change read results.

### Final updates and transfer

The final section forwards retained words and low bytes through further dynamic accesses. It includes:

- Restoring the previously retained word to late dynamic base plus `0x54`.
- Reading a word at publication address plus `0x14`.
- Writing a halfword constant `0x65` at twice a newly loaded base.
- Writing word constant decimal 100 at a subsequently loaded destination plus `0x54`.
- Loading words at offsets `0x64` and `0x74`.
- Writing a loaded word at another loaded base plus `0x54`.
- Writing a word at twice the base forwarded as the final transfer’s second argument.

F-000000000003 receives four represented arguments: `0x72`, a word loaded from the final intermediate base plus `0x64`, the earlier word retained from late dynamic base plus `0x14`, and a word loaded from that final intermediate base plus `0x74`.

The target, dispatch rules, and return behavior are unresolved. A represented return after the transfer does not establish normal termination.

## Side effects

Access order is part of the contract, not merely final memory state. Repeated writes, overwritten values, and intervening reads may be observable.

No validated structure layout is established. Explicit byte and word accesses can overlap; for example, a byte at relative `0x15` lies inside a word beginning at relative `0x14`. Endianness affects the resulting word value.

Dynamic addresses may also coincide with named fixed globals. Their interactions cannot be calculated without the globals’ declarations, actual addressing, and target memory rules.

No locking, atomicity, barrier, rollback, retry, or transaction is represented.

No explicit allocation or release operation is identified. Dependencies may nevertheless allocate, free, retain, invalidate, or mutate memory. Returned values are not proven owned pointers, borrowed references, or stable storage.

There is no represented validation or failure-result handling. Zero results participate in later arithmetic and addressing. Faults or nonreturning dependencies may leave earlier effects intact.

## Dependencies

These opaque IDs are contract-local boundary labels, not resolved physical identities:

| ID | Boundary |
|---|---|
| F-000000000001 | First invocation, selected through incoming control-link state |
| F-000000000002 | Ordered family of code-relative indirect invocations |
| F-000000000003 | Final unresolved four-argument transfer |

Members of F-000000000002 are not assumed identical, interchangeable, pure, or signature-compatible.

No dependency is assumed to preserve globals, preserve returned storage, own or release memory, report errors, or return normally. Dependency-internal effects remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Word truncation

For an eight-bit-left-shifted 32-bit input `0x12345678`, the bit-vector result is `0x34567800`, not a widened result retaining the original high byte.

### Independent result portions

For combined-result low word `0x12345678` and high word `0x9ABCDEF0`, a shifted-low/unchanged-high consumer receives `0x34567800` and `0x9ABCDEF0` in the respective positions.

### Selector boundary

An all-ones selector input produces 508. An input whose low seven bits are zero produces zero. Allowing arbitrary values through 511 changes the relationship.

### Global conversion is not load width

Conditionally, if the `0x05` global’s unavailable declaration permits a read value of `0x1234`, its unsigned-word conversion yields `0x1234`, not `0x34`. Restricting it to one byte without declaration evidence is unsupported.

### Global ordering

The `0x54` assignment precedes the `0x15` assignment, with the described selector-base writes between them. The publication-base read precedes the `0x60` assignment, which precedes the publication groups.

### Fresh `0x67` reads

If an intervening dynamic store changes storage observed by `0x67`, a subsequent read may differ from its assigned value. Both dynamic byte stores must use their respective reached reads, not a cached earlier value.

### Observable overwrites

If terminal high has low byte `0xAB`, the initial shifted-base-plus-`0x09` stores are `0xAB` and then zero under the stated bit-vector conditions. A single zero store loses an event.

Similarly, the publication-address-plus-`0x20` word-write sequence remains `0x20`, `0x2F`, loaded-byte value, `0x20`.

### Partial progress

If a dependency faults or the final transfer never returns, earlier completed effects remain relevant. No rollback or normal return is required by this evidence.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended invariant.
- Complete call trace, dependency identities, and secondary-result conventions.
- Exact publication repetition count.
- Named-global declarations, access widths, signedness, and assignment conversions.
- Signed arithmetic, character narrowing, overflow, and out-of-range shift behavior.
- Endianness, alignment, low-address validity, and memory volatility.
- Dynamic aliasing, concurrency, and external mutation.
- Dependency ownership, lifetime, and preservation behavior.
- Final target selection, termination, and return behavior.

**Inferred intent:** repeated relative accesses may concern linked records; some constants may encode text. Neither interpretation establishes types, encoding, formatting, or container semantics.

## Evidence

This contract uses only the supplied static operations and their represented relationships. No implementation access, runtime observations, or runtime tests have been performed.

Explicit pointer accesses support width claims. Named-global value conversions and assignments support value-flow and ordering claims, but do not supply missing storage declarations.

Comments, labels, prior prose, and reviewer feedback are not independent evidence. Unresolved behavior is retained rather than replaced with guessed application semantics. No snapshot hash or independently verified provenance is asserted.
