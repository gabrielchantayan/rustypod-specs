<!-- Trusted provenance: F-6a3fe7cc283a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6a3fe7cc283a

## Purpose

F-6a3fe7cc283a performs an ordered sequence of indirect dependency invocations, transforms returned and implicit register values, modifies memory through calculated and memory-derived addresses, and reaches a final unresolved transfer with four arguments.

The supplied static representation does not establish an application-level purpose. Repeated offsets do not establish object types or linked-structure invariants. Character-like constants do not establish text formatting or an output encoding.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, constants, data dependencies, and ordering.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior requiring dependency contracts, ABI information, instruction-level evidence, or execution-environment details.

All described later effects are conditional on execution reaching them. No dependency is guaranteed to return, and no calculated address is guaranteed to be accessible.

## Interface

### Entry and exit

The visible interface has no explicit parameters and no explicit return value. Its effective inputs nevertheless include:

- Incoming control-address state used to derive the first invocation target.
- An incoming 32-bit register-derived value used in early arguments.
- Primary and secondary register results of dependency invocations.
- Contents of fixed-address storage.
- Contents of memory reached through calculated addresses and loaded values.

A parameterless declaration is therefore insufficient to define a callable ABI. Required register initialization, control-state interpretation, register preservation, executable mappings, and stack requirements are **documented_only**.

The represented endpoint invokes an unresolved target and then returns. Whether the underlying transfer is a returning call, a nonreturning transfer, or another control-flow form is **documented_only**. No explicit success or failure value is produced.

### Widths and arithmetic

| Quantity | Represented width | Required distinction |
|---|---:|---|
| Byte access | 8 bits | A byte store writes only the narrowed byte |
| Halfword access | 16 bits | Must not be treated as a byte or word access |
| Word access and ordinary integer value | 32 bits | Includes loaded address-producing values |
| Selected dependency result | 64 bits | Low and high portions are extracted numerically |
| Calculated address | Apparently 32 bits | Actual wrapping and address interpretation remain unresolved |

A byte read is zero-extended where converted to an unsigned word. A word read through an address derived from that byte is a separate access, not an extension of the byte read.

The arithmetic examples use a **conditional 32-bit bit-vector model**: multiplication, addition, and left shifts retain the low 32 bits. This model does not establish portable behavior for every represented signed expression. Signed overflow, signed left shifts, and pointer arithmetic require instruction-level or environmental confirmation.

Unsigned right shifts are zero-filling. The final variable-distance signed right shift is separately unresolved.

Splitting a 64-bit result into numerical low and high 32-bit portions does not establish memory byte order. Alignment requirements and byte order are **documented_only**.

### Memory, lifetime, and ownership

No explicit buffer, size, allocation handle, or ownership token is supplied. Direct accesses require all reached locations to support their represented widths and permissions.

There is no identified allocation or release operation in the visible body. This does not establish that dependencies neither allocate nor release memory. Ownership, borrowing, lifetime extension, and ownership transfer remain **documented_only**.

There is no established null-address exclusion. Fixed low addresses and byte-derived addresses are used without visible validation.

## Behavior

### Ordered dependency phase

The initial phase is a long, straight-line sequence of indirect invocations. No explicit loop, conditional branch, retry, or recovery path is represented.

F-D001 is reached through a target derived from incoming control-address state plus `0xFFE`. Subsequent invocation targets in F-D002 are derived from embedded control-location values with the same displacement. Distinct invocation sites must not be assumed to share an implementation.

The first represented 64-bit result supplies a low portion shifted left by 18 and an unchanged high portion to a later invocation. Two other displayed arguments derive from the incoming 32-bit register value shifted left by 22. Later invocation sites frequently use a low return portion shifted left by eight.

Other argument relationships include:

- Passing high portions unchanged, shifted, or masked.
- Repeating the same transformed value in multiple argument positions.
- Reusing a retained value after intervening invocations.
- Passing explicit zeros.
- Passing secondary register results whose production and ABI meaning are unresolved.
- Invoking dependencies with no displayed arguments and ignoring selected results.

No displayed arguments does not mean no implicit inputs. An unused result does not make an invocation removable.

Under the conditional bit-vector model, representative transformations preserve the following information:

| Transformation | Retained source bits |
|---|---|
| Left shift by eight | Bits 0–23 move to bits 8–31 |
| Mask to 24 bits, then left shift by six | Bits 0–23 move to bits 6–29 |
| Mask to 22 bits, then left shift by seven | Bits 0–21 move to bits 7–28 |
| Mask to 20 bits, then left shift by ten | Bits 0–19 move to bits 10–29 |
| Mask to 19 bits, then left shift by two | Bits 0–18 move to bits 2–20 |
| Mask to 24 bits, then right shift by eight | Bits 8–23 become a value of at most 16 bits |

Some extraction occurs before narrowing: right-shifting a 64-bit result by 34, 36, or 44 yields its high portion shifted right by two, four, or twelve. These are not operations on an already narrowed low portion.

Several retained quantities are explicitly set to zero before later transformations. Their represented arithmetic descendants remain zero under the conditional model. This says nothing about unrelated globals, implicit registers, or dependency state.

### Address-producing values

The following descriptive roles identify values, not object types:

- **Shifted base:** a recent low return portion shifted left by 25.
- **Scaled base:** a later 32-bit result multiplied by `0x02000000`.
- **Compact offset:** another result shifted left by eight, masked with `0x7FFF`, then shifted right by six.
- **Doubled offset:** twice the compact offset.
- **Shifted payload:** a separate retained result shifted left by eight.
- **Final pair:** the numerical low and high portions of the last 64-bit result before direct mutation.

Under the conditional bit-vector model, the compact offset is four times the originating result’s low seven bits. Its range is 0–508 in multiples of four. The doubled offset ranges from 0–1016 in multiples of eight.

These values serve directly as address bases. No separate containing-buffer base or bounds check is shown.

### Opening direct-memory effects

The opening accesses have these established relationships and order:

- A word store at the final pair’s high portion plus `0x14` writes the shifted base.
- A byte store at shifted base plus nine writes the low byte of that high portion.
- A word store at the final pair’s low portion multiplied by 256, plus `0x54`, writes the scaled base.
- A second byte store at shifted base plus nine writes the shifted base’s low byte.

Under the conditional bit-vector model, that second byte is zero because the shifted base was formed by a left shift of 25. Both stores remain part of the represented trace.

A zero word store at scaled base plus `0x14` precedes a byte read at scaled base plus five. A zero word store at doubled offset plus `0x14` intervenes before the byte’s zero-extended value is written as a word at scaled base plus `0x34`.

The word at scaled base plus `0x14` is then read. Another zero word store at doubled offset plus `0x14` precedes two byte stores at doubled offset plus `0x15`, both using the low byte of the word just read.

The byte destination lies within the four-byte region beginning at offset `0x14`. A byte is **written**, but its value need not change. The two word stores and subsequent byte stores must not be collapsed merely because their values can be zero.

Next, the function reads a byte at fixed address `0x05` and uses its zero-extended value as a base. It writes the low byte of the doubled offset at fixed address `0x01`.

Further effects include writing the compact offset’s low byte at the byte-derived base plus `0x15`, writing and then zeroing the byte at scaled base plus `0x11`, and using the previously loaded word as a base for a word store at offset `0x54`.

Earlier zero writes do not justify replacing later reads with constants without resolving aliasing and memory semantics.

### Memory-derived and scaled updates

The next region combines word reads, byte reads, overlapping writes, and address production from loaded values.

A word read at the byte-derived base plus `0x54` supplies a retained value before that location is overwritten. That retained value subsequently supplies address bases and values scaled by two, four, and eight.

Additional address-producing reads occur at offsets `0x04`, `0x64`, and `0x74`. The decimal offset 100 is `0x64`, not `0x54`.

A byte loaded at a calculated base plus five becomes the base of a word read at offset `0x74`. No separate table base is identified. Some word destinations depend on another word read from memory; repeated appearances of such reads do not establish that they return the same value.

The region includes:

- Repeated word stores at offsets `0x14`, `0x24`, `0x34`, `0x44`, and `0x54`.
- Byte stores at offsets one, nine, `0x0D`, `0x11`, and `0x15`.
- Stores of a retained value into storage addressed from that value.
- Repeated overwrites of the same destination.
- Writes to fixed addresses `0x54` and `0x15`.

These relationships do not establish self-links, list membership, object initialization, or a serialization layout.

One retained base is reduced by `0x96` before subsequent multiplication by four and eight. No underflow, overflow, or bounds guard is represented.

### Constant and repeated writes

One loaded-value family supplies three destinations for the constant `0x3A`:

- A byte destination at four times the loaded value.
- A halfword destination at eight times that value.
- A word destination at four times that value plus `0x20`.

These are distinct accesses with distinct widths.

A separate calculated word destination at offset `0x20` receives, in order, `0x20`, `0x2F`, a zero-extended byte read from the same base plus four, and `0x20` again. The byte read occurs after the first two stores. Its value cannot be determined from an assumed earlier snapshot.

A word at fixed address `0x60` receives `0x20`. A base is loaded from fixed storage before an extended repeated-update region.

That region writes four destination classes in a recurring order:

1. A scaled-base word at offset `0x54`.
2. A byte at the fixed-storage-derived base plus `0x19`.
3. A byte at another calculated base plus `0x11`.
4. A word at the fixed-storage-derived base plus `0x34`.

The opening scaled destination and corresponding fourth value differ from those of the subsequent repeated groups. The representation contains finite straight-line repetition, not an explicit loop.

Exact repetition multiplicity is **documented_only** in this contract. No trace-equivalence claim may discard repeated accesses or substitute their apparent final contents.

### Final retained-word copy and transfer

After the repeated region, a word is read at fixed address `0xA9`, followed by a calculated word read at offset `0x74`. A byte at fixed address `0x3A` then receives a value derived by truncation, multiplication by eight, addition of `0x30`, and narrowing to eight bits. This does not establish decimal formatting.

The function next reads a word from a retained base plus `0x14`. Call this the **retained-copy word**, and call that base the **copy base**. A word from another calculated base plus four is also retained.

The ensuing updates include a byte `0x6C` at a calculated base plus eight, several byte-field overwrites, and a word store of the copy base itself at copy base plus `0x54`.

Later, the retained-copy word is written at **copy base plus `0x54`**. Its source was **copy base plus `0x14`**. This is a retained-word copy between distinct offsets. It is not restoration of the previous destination value: no read of the old word at copy base plus `0x54` supplies this copy.

The retained-copy word also remains the final transfer’s third argument. Subsequent memory writes do not imply that this argument is reloaded from either offset.

Other established final-region effects include:

- Writing the low byte of the fixed-address word to `0x67`, then reading that byte for a write to `0x21`.
- Reading a word at calculated base plus `0x44`.
- Using that signed retained value in a right shift whose distance is the low eight bits of another calculated base, then narrowing the result for a byte store.
- Reading a word at calculated base plus `0x40` before writing it as a word at that base plus `0x10`.
- Repeatedly reading fixed byte storage for byte-field writes.
- Loading further address bases from offsets four, `0x54`, `0x64`, and `0x74`.
- Writing halfword `0x65` at twice a newly loaded value.
- Writing word 100 at offset `0x54` from a loaded base.
- Writing a loaded word to twice another loaded value.

The variable shift distance can exceed 31. Signed right-shift behavior and excessive-distance handling are **documented_only**; masking the distance is not an established requirement.

The final unresolved transfer, F-D003, receives:

1. `0x72`.
2. A recently loaded 32-bit value from offset `0x64`.
3. The retained-copy word originally read at copy base plus `0x14`.
4. A recently loaded word from offset `0x74`.

No explicit result handling follows.

## Side effects

Established effects comprise indirect control transfers and mixed-width memory accesses, including fixed low addresses.

Aliasing is not excluded. Calculated destinations can overlap one another, fixed storage, or later address-producing inputs. Some overlapping byte and word accesses are explicit. Consequently, width, order, read timing, and repeated accesses are potentially observable.

A store does not guarantee a numerical change. Writing the same byte or word already present still constitutes the represented access.

No atomicity, transactionality, rollback, reentrancy, thread safety, or synchronization guarantee is established. A fault or nonreturning dependency can leave a reached prefix of effects completed.

There is no visible validation, error code, exception handler, or cleanup path. Invalid accesses are not specified as silent no-ops. Fault delivery and partial effects of an individual failing access are **documented_only**.

Dependencies may affect global memory or lifetimes. Their invocation cannot be assumed to preserve globals merely because a value is later read again.

## Dependencies

The following opaque IDs are contract-local references, not resolved external identities.

| ID | Role | Established boundary |
|---|---|---|
| F-D001 | Initial indirect dependency | Target derives from incoming control state; result is represented as 64 bits |
| F-D002 | Ordered family of subsequent indirect invocation sites | Arguments include transformed results, retained values, zeros, and secondary register results |
| F-D003 | Final unresolved transfer | Receives the four arguments specified above |

F-D002 does not denote a single interchangeable implementation. Its sites must retain their represented order.

For every dependency, termination, exceptional exit, allocation, release, memory access, global preservation, and ABI obligations are **documented_only**.

## Acceptance examples

These are conditional criteria, not executed tests.

### Numerical result splitting

**Given** a 64-bit result with high portion `0x12345678` and low portion `0x89ABCDEF`,  
**when** an invocation passes the low portion shifted left by eight and the high portion unchanged under the conditional bit-vector model,  
**then** those arguments are `0xABCDEF00` and `0x12345678`.

Discarded low-portion bits do not carry into the high argument.

### Compact-offset boundary

**Given** an originating result whose low seven bits are all one,  
**then** the compact offset is 508 and the doubled offset is 1016.

Higher bits do not increase either bound.

### Overlapping access without guaranteed change

**Given** valid ordinary storage for the word at doubled offset plus `0x14`,  
**when** a subsequent byte store targets doubled offset plus `0x15`,  
**then** one byte of that word region is written.

The written byte may equal its existing value. In particular, preceding zero word stores followed by zero byte stores need not change the stored numerical word. No particular resulting word is required without byte-order and value assumptions.

### Distinct-offset retained-word copy

**Given** nonaliasing ordinary memory where copy base plus `0x14` contains `0x11223344` and copy base plus `0x54` initially contains `0x55667788`,  
**when** execution reaches the retained-word read and later copy,  
**then** the later word store at copy base plus `0x54` supplies `0x11223344`.

It does not restore `0x55667788`. If execution reaches F-D003, its third argument is the retained `0x11223344`, regardless of unrelated later changes to the source location.

### Low-address consequence

**Given** nonaliasing ordinary memory where the zero word written at scaled base plus `0x14` is subsequently read as zero,  
**then** the later store addressed from that loaded value plus `0x54` targets address `0x54`.

No automatic null rejection is established.

### Nonreturning dependency

**Given** a dependency that does not return,  
**then** no subsequent effect of this function is required. No rollback follows.

### Final argument order

**Given** successful execution through preceding accesses and a valid final target,  
**then** F-D003 receives `0x72`, the recent offset-`0x64` value, the retained-copy word, and the recent offset-`0x74` word, in that order.

The criterion does not require F-D003 to return.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and semantic field layout.
- Full ABI, implicit entry state, and secondary-result production.
- Dependency identities, contracts, and side effects.
- Instruction-level confirmation of control flow and arithmetic.
- Endianness, alignment, access permissions, and low-address mappings.
- Signed-overflow and variable-distance signed-shift behavior.
- Object boundaries, aliasing, ownership, and lifetimes.
- Exact repeated-region multiplicity in this contract.
- Fault behavior and final-transfer return semantics.

**Inferred intent:** repeated offsets resemble field manipulation, and selected constants resemble character data. Neither observation establishes an object model or textual output contract.

## Evidence

This contract is based solely on the supplied static representation. No implementation access, dependency-body inspection, instruction inspection, runtime execution, or tests were performed.

The retained-word copy is supported by the represented read at copy base plus `0x14`, the later store of that retained value at copy base plus `0x54`, and its subsequent use as the final transfer’s third argument. No destination-old-value restoration is established.

The overlapping-access criterion follows from the four-byte store at offset `0x14` and byte stores at offset `0x15`. Their widths establish that one byte within the region is written; they do not establish that its value changes.

Other established claims are limited to represented widths, constants, masks, shifts, invocation order, memory-access relationships, and argument dependencies. Arithmetic examples remain conditional on the stated 32-bit bit-vector interpretation.
