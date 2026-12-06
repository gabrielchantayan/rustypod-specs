<!-- Trusted provenance: F-a7fa2cd81cab; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a7fa2cd81cab

## Purpose

F-a7fa2cd81cab performs a long, ordered sequence of indirect calls, computed-address memory accesses, bit-field transformations, and low-address state writes. The supplied representation exposes no reliable application-level purpose.

The defensible contract is a **conditional memory-and-call trace**, not a conventional operation on a validated object. The explicit input supplies the first stored value and address index. Subsequent addresses and values depend heavily on indirect-call results, secondary machine-state outputs, memory contents, and implicit entry state.

The visible sequence includes a software interrupt with immediate value `0xa8`. Its endpoint is an invalid-instruction termination marker, not a demonstrated normal return. Completion, successful initialization, allocation, serialization, or cleanup are not established.

All behavior below is conditional on execution reaching the relevant operation. In particular, an earlier memory fault, nonreturning dependency, interrupt transfer, or inaccurate control-flow recovery can prevent later effects.

## Interface

### Explicit input and output

The represented interface accepts one unsigned **32-bit input**, referred to here as the input word. No input domain restrictions or validation are visible.

The represented interface has no explicit return value. This does not establish that execution returns normally, nor that incidental output registers are meaningful to a caller.

### Implicit inputs

Execution additionally depends on:

- An incoming machine-state value used to form the first indirect-call target.
- An incoming address-like machine-state value whose byte at offset `+1` is read later.
- Secondary machine-state outputs associated with several calls. These outputs subsequently supply addresses, indices, and call arguments.
- Memory at numerous computed addresses, including very low addresses.
- Resolvable executable targets for the indirect transfers.
- The platform’s software-interrupt and invalid-instruction behavior.

These are not established as additional formal parameters. A portable caller cannot reproduce the visible sequence from the explicit input alone.

### Width and layout conventions

The representation distinguishes:

| Quantity or access | Width |
|---|---:|
| Explicit input, ordinary arithmetic words, most stored results | 32 bits |
| Byte selector reads and byte stores | 8 bits |
| One narrowing store | 16 bits |
| Several composite call results | 64 bits, consumed as separate low and high 32-bit parts |

Repeated address patterns include:

- Four-byte-indexed storage at offset `+0x14`.
- Sixteen-byte-indexed storage at offset `+0x14`.
- Word fields at offsets `+0x24`, `+0x34`, `+0x68`, and `+0x74`.
- Byte fields at offsets `+1`, `+7`, `+0x0d`, and `+0x0f`.
- An indirect byte-write destination formed by reading an unsigned byte from an address at offset `+1`, then adding `0x11` to that byte’s numeric value.

These patterns do not establish arrays, object types, headers, or separate allocations. Regions may overlap.

For the indirect byte-write pattern, the destination lies between `0x11` and `0x110`, inclusive. The selector is a byte-sized integer used as an address component; it is not a full-width pointer loaded from memory.

### Arithmetic qualifications

Unsigned 32-bit arithmetic has the visible effect of discarding bits beyond bit 31. Byte and halfword stores retain only the lowest 8 and 16 bits respectively.

Logical right shifts of unsigned quantities introduce zero bits. Masks preceding right shifts are significant. For example, masking with `0x3fffffff` before shifting right by 20 excludes original bits 30 and 31.

Some address calculations and left shifts are represented using signed 32-bit intermediates. Overflow and signed-shift semantics cannot safely be specified as portable language behavior. Conditional examples using wrapping addresses explicitly assume the underlying machine performs 32-bit modular arithmetic.

Byte order, alignment requirements, pointer width, and the legality of low-address accesses are not established.

## Behavior

### 1. Entry write and initial call sequence

The first visible operation stores the input word as a 32-bit value at address:

**`0x14 + 4 × input word`**

There is no preceding bounds check, null check, or visible dependency call.

The first indirect call receives three explicit word arguments: the input shifted left by four bits, followed by the input twice. Its target depends on implicit incoming machine state.

Four further calls follow before the next visible memory write. The last of those calls supplies a new 32-bit result, called the first result word below.

The next word store uses the first result word as the four-byte index and stores the input’s masked bit field:

**Address:** `0x14 + 4 × first result word`  
**Value:** input bits 20 through 29, placed in bits 0 through 9.

The next call receives four times the first result word. Several additional calls intervene before selector-based byte writes begin.

Calls without explicit arguments in the representation are not evidence of pure operations or of an ABI-level zero-argument interface.

### 2. Initial selector writes and clears

The function reads an unsigned byte at offset `+1` from the implicit incoming address-like state. It writes the low byte of twice the masked first result word to the selector-derived destination.

A subsequent call receives three transformed forms of the first result word:

- Its masked value shifted right by 21.
- Twice its masked value.
- Its value shifted left by four.

After intervening calls, the selector byte is read again from the same address. The function writes the low byte of the masked first result word shifted right by 21 to the destination selected by this new read.

The two destinations need not match. An intervening dependency may change the selector memory.

Later, the first result word masked to 30 bits and shifted right by eight supplies another address-like value. The function reads a selector byte at that value plus one and writes zero to its selector-derived destination. After more calls, it repeats the selector read and zero write. The second clear is a distinct visible operation, not a guaranteed redundant store.

One intervening call receives half of a previously captured selector byte, using an unsigned right shift.

### 3. Composite results and initial word-field updates

Several calls produce results represented as 64-bit quantities. Their low and high 32-bit portions are passed separately to later calls.

In the first such group:

- A call receives a low result part shifted left by two, the corresponding high part, and the low part shifted left by 29.
- A later call receives another result’s low part, its high part, an address in the current stack region, and the same low part again.
- Following another call, that retained low part is written to four-byte-indexed storage using a secondary machine-state output as the index.
- A later call supplies another index, and the retained low part is stored again at four-byte-indexed storage.

The stack address is passed outward. No size, lifetime beyond the invocation, initialization state, or ownership transfer for the referenced stack region is established.

A word obtained earlier is shifted right by nine to form an address-like value. At that address plus `0x34`, the function performs two consecutive 32-bit writes: first four times a later index, then eight times that index.

Both writes belong to the contract. With no intervening call, the second overwrites the first in ordinary memory, but a device or observer may distinguish them.

Another later result, shifted left by two, is written twice consecutively to a different `+0x34` field.

### 4. Narrowing store and repeated scaled-index updates

Further selector writes use masked high portions of a retained index, followed later by a selector-based zero write.

A later call supplies a 32-bit result that is stored as a **16-bit value** at a previously computed four-byte-indexed address plus `0x14`. A following call receives the full result, and another call supplies an index used to store the full 32-bit result elsewhere.

The halfword write must not be expanded into a word write: bytes outside its two-byte extent are not visibly written by that operation.

The following groups repeatedly:

- Store a call-derived value shifted left by four into four-byte-indexed storage.
- Store four times a call-derived index into sixteen-byte-indexed storage.
- Forward scaled indices to further calls.
- Copy retained scaled values into later four-byte-indexed destinations.
- Use a large scale factor to form an address from which a selector byte is read.

These groups contain intervening calls. A retained arithmetic value may remain the same while memory reached through it changes.

### 5. Captured selectors, self-derived fields, and later scaling

After a selector-based clear, one selector byte is retained as an unsigned word. Following additional calls, the function stores that retained selector:

1. At the retained selector value plus `0x68`.
2. At four times the retained selector value plus `0x14`.

A subsequent call receives the retained selector twice, zero, and the retained selector again. A later call-derived index selects another word destination for the retained selector.

Another sequence writes a scaled call result through a selector-derived destination, then later rereads the selector and writes a masked high portion of that result. Following additional calls, it stores the captured selector at its own `+0x68` address and a retained scaled result at its four-byte-indexed `+0x14` address.

That indexed word is later overwritten with the captured selector shifted right by two. This later value derives from the captured byte, not from a fresh selector read.

Subsequent word writes use offsets `+0x24` and `+0x14`, with addresses formed from scaled call results or masked high portions. Secondary machine-state outputs also become indices and operands for large shifts. No range checks are visible.

### 6. Interrupt and post-interrupt continuation

Before the software interrupt, the function performs several selector-based writes, including transformed-result bytes and zero clears, with calls between them.

It then computes a call result shifted left by two and issues software interrupt `0xa8`.

If execution resumes along the represented continuation:

- Another selector-derived destination is cleared.
- A call receives the shifted result three times and zero as its fourth explicit argument.
- The shifted result, logically shifted right by two, supplies another address used for repeated selector reads and clears.
- A separately represented global storage location is assigned zero.
- Further calls and selector clears occur.

The global’s width is not established by the supplied representation. The interrupt’s service meaning, clobbers, memory effects, return behavior, and failure behavior remain unknown.

### 7. Word-to-byte transfers and later state updates

Several later operations read a 32-bit word at an address plus `0x74`, then write the low byte of that word at the same address plus one.

One occurrence performs another `+0x74` read for a subsequent call argument. These are distinct reads. They may observe different values for volatile, device-backed, concurrently modified, or otherwise unstable memory.

Other occurrences retain the word and later store it into four-byte-indexed storage using a secondary machine-state output.

Further groups:

- Store zero into a call-selected word destination.
- Read a word at a scaled address plus `0x14` and extract its top byte.
- Use that byte-derived value in later selector-address calculations.
- Write a transformed result byte at a direct address plus `0x0f`, then through a selector-derived destination.
- Traverse additional word fields at offset `+4` before subsequent selector operations.
- Copy a retained word into later indexed storage.
- Update word fields at `+0x34`, followed by byte fields at `+0x0d`.

The visible order is byte write before word write for certain paired `+1` and `+0x34` updates. It must not be reversed on the assumption that these are independent fields.

There is also an explicit byte write to absolute address `0x11`.

### 8. Final visible groups and endpoint

Near the end, a captured selector byte is doubled to form an address-like value. The function:

- Writes a byte derived from a retained call result to a `+0x0d` field.
- Writes the captured selector byte to absolute address `0x0d`.
- Calls a dependency with the doubled selector and constants `0x98` and `0x260`.
- Makes further calls, including one consuming a secondary output shifted right by three.
- Writes the retained result-derived byte at the doubled-selector address plus `0x0d`.
- Writes byte value `0xc0` to absolute address `0x0d`.

Later operations update `+0x24` fields, read `+0x74` words, split additional composite results, and perform more indexed stores and selector writes. The final visible memory effects include two selector-based zero clears separated by calls. Further indirect calls precede the invalid-instruction endpoint.

No normal-return state or rollback is established.

## Side effects

The function visibly modifies caller-unidentified memory, low absolute addresses, stack-referenced state through possible dependency effects, and a separately represented global location.

There is no visible allocation, release, reference-count operation, ownership transfer, transaction boundary, or explicit cleanup guarantee. Unknown dependencies may perform any of those actions; their absence from the visible body is not proof of their absence during execution.

Memory regions and executable targets are not shown to be disjoint. A store may affect a later read, selector, global, or indirect target.

No explicit error result or recovery branch is visible. Faults may occur after earlier writes and calls have already taken effect. Atomicity, reentrancy, thread safety, and idempotence are not established.

## Dependencies

The private mapping identifies only F-a7fa2cd81cab. No trusted opaque IDs are supplied for its callees.

For documentation only, **F-opaque-01** denotes the unresolved indirect-call dependency set. It is not a claim that the call sites share one target or implementation.

F-opaque-01 includes:

- The first target derived from implicit entry state.
- Numerous later computed targets.
- Calls exposing primary 32-bit results.
- Calls exposing composite 64-bit results.
- Calls associated with secondary machine-state outputs.

No dependency is assumed to preserve globals, preserve selector memory, return normally, retain or release memory, or obey an inferred high-level service contract.

The software interrupt is a platform operation, not an identified function dependency.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **First observable write.** If the input is `3`, arithmetic and addressing support the represented operation, and execution reaches the first store, a 32-bit value `3` is written at address `0x20` before the first indirect call.

2. **Input-field extraction.** If the input is `0xffffffff` and the initial calls return normally, the value stored using the first result word as index is `0x3ff`, not `0xfff`. The top two input bits are excluded.

3. **Selector changes across calls.** If an initial selector read yields `5` and a later reread yields `9`, their selector-derived byte destinations are `0x16` and `0x1a`. Reusing the earlier selector would violate the represented read order.

4. **Byte truncation.** If a byte store receives a shifted value of `0x104`, it stores `0x04`. This does not imply the full value passed to a neighboring dependency is also truncated.

5. **Halfword preservation.** If the narrowing result is `0x89abcdef`, the halfword store writes `0xcdef`. It does not itself overwrite the following two bytes. Their final contents remain conditional on aliasing and dependency effects.

6. **Repeated word writes.** If the index for the consecutive `+0x34` updates is `7`, the first stored word is `28` and the second is `56`. Observing only the final value is insufficient to establish that both writes occurred.

7. **Modular addressing.** Assuming 32-bit wrapping arithmetic, input `0x40000000` makes the first store address wrap to `0x14`. No visible guard rejects that input.

8. **Interrupt nonreturn.** If interrupt `0xa8` does not resume at the represented continuation, no post-interrupt write or final termination behavior is required by this trace.

9. **Partial failure.** If the first store succeeds but the first indirect target faults, the contract does not require restoration of the stored word.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and intended valid input range.
- Accuracy and completeness of the recovered control flow.
- Actual calling convention, target identities, and preservation rules.
- Signed overflow and signed-left-shift behavior.
- Address-space mapping, alignment, byte order, and device-memory semantics.
- Width and identity of the separately represented global clear.
- Stack-region extent and dependency retention of its address.
- Interrupt semantics and actual invalid-instruction handling.
- Normal completion, ownership obligations, and recoverable errors.

Repeated arithmetic and low-address access patterns may reflect a specialized execution environment or imperfect recovery. Neither explanation is established and neither justifies replacing the visible effects with a guessed higher-level operation.

## Evidence

Established static evidence consists of the supplied representation’s explicit accesses, arithmetic widths, call ordering, result splitting, software-interrupt marker, and invalid-instruction endpoint.

The representation itself reports unreliable instruction/control-flow recovery and overlapping global symbols. Accordingly, this contract distinguishes visible static operations from claims about executable behavior.

Names such as “selector,” “indexed storage,” and “field” describe access patterns only. They do not establish intent or object types.

No runtime tests, executable inspection, dependency inspection, or environmental validation have been performed. No snapshot hash is asserted.
