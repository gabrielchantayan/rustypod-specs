<!-- Trusted provenance: F-b7442bafa3d0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b7442bafa3d0

## Purpose

F-b7442bafa3d0 performs an ordered sequence of indirect calls, transforms call-derived values, modifies memory through computed and fixed addresses, and ends with an unresolved indirect transfer represented as a call.

**Established static evidence:** The supplied representation exposes call ordering, integer masks and shifts, 64-bit result extraction, overlapping-width memory operations, repeated stores, fixed-storage accesses, and four visible terminal arguments.

**Inferred intent:** Some address relationships resemble interconnected records. No application-level operation, object model, text-output behavior, or data-structure invariant is established. Numeric constants that also represent characters do not establish formatting or output.

**Contract status:** Partially **documented_only**. The explicit effects support conditional behavioral requirements, but unresolved dependencies, implicit inputs, arithmetic semantics, and terminal control flow prevent an unconditional executable specification.

## Interface

### Explicit input and output

The visible interface accepts one integer represented as 32 bits. It supplies no explicit buffer, length, capacity, pointer ownership, or error-output parameter.

The first indirect call receives the input shifted left by 26 bits, followed by zero as its second visible argument. No later direct use of the original input is represented. Later behavior may still depend on that input through dependency results or shared-state changes.

No return value is declared. An apparent normal return follows the terminal indirect operation; whether that operation returns is unresolved.

### Implicit inputs

Execution also depends on:

- An entry-time link/control value determining the first indirect destination.
- Results of indirect calls, including values represented as 64-bit pairs.
- Register-derived values without fully established definitions or calling conventions.
- Memory contents at computed addresses.
- Fixed storage, including a byte at 0x05 and a word at 0xA9.
- A global word captured before the repeated-store region.
- The terminal indirect destination and its behavior.

A call with no displayed arguments is not evidence that its destination consumes no registers, memory, or global state.

### Widths, layouts, and arithmetic

| Representation or access | Width |
|---|---:|
| Byte | 8 bits |
| Halfword | 16 bits |
| Word, ordinary address-derived integer | 32 bits |
| Paired result | 64 bits, with separately extracted 32-bit halves |

Byte stores retain only the low eight bits of their supplied values. Explicit unsigned byte reads widen to values from 0 through 255. Halfword and word stores are distinct operations, not interchangeable encodings of byte stores.

Observed displacements include 0x01, 0x04, 0x05, 0x08, 0x09, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74. These establish accesses, not structure boundaries or field types.

Unsigned 32-bit left shifts discard bits beyond bit 31; unsigned right shifts insert zeros. Some other expressions use signed operands. Their overflow and signed-shift behavior are **documented_only** rather than silently assigned unsigned wrapping semantics. Address calculations involving multiplication, addition, subtraction, or doubling inherit that limitation where applicable.

Endianness, alignment requirements, memory permissions, and device-memory semantics are unresolved.

### Preconditions

Reaching the apparent return requires every reached indirect destination and memory access to be valid under the actual execution environment. Dependencies must return when subsequent effects are expected. The terminal operation must return for the apparent final return to occur.

No checks enforcing those conditions are visible. A value used as an address is not thereby established to identify allocated, live, aligned, or sufficiently large storage.

## Behavior

### Indirect-call phase

The initial phase contains a long, visibly ordered series of indirect calls. Most destinations are formed from embedded control-location values plus 0xFFE. The first instead depends on the entry-time control value.

Arguments include shifted results, zero values, extracted result halves, masked fields, duplicated transformed values, and values saved across intervening calls. The transformations extend beyond a uniform packing rule: different sites shift low halves, high halves, or previously captured values by different amounts.

Representative established unsigned bounds include:

- A low-24-bit field shifted left by six is at most 0x3FFFFFC0.
- A low-22-bit field shifted left by eight is at most 0x3FFFFF00.
- A low-19-bit field shifted left by two is at most 0x001FFFFC.

Some extractions shift the full unsigned 64-bit representation by more than 32 bits before narrowing. Those operations select a reduced portion of the high half; they are not ordinary 32-bit shifts by the same count.

No explicit branch or loop is represented in this phase. Dependencies may nevertheless branch, fail, mutate shared state, or not return. Calls with unused visible results remain observable operations; no purity or eliminability follows.

The complete site-by-site call and argument trace is **documented_only** here. This contract does not imply that the representative transformations exhaust that trace.

### Entry into direct memory mutation

The following descriptive roles identify captured values without asserting an object model:

- **Terminal pair:** the last captured 64-bit result before direct memory mutation.
- **Shifted token:** a preceding result shifted left by 25 bits.
- **Scaled base:** another preceding result multiplied by 0x02000000.
- **Small index:** a preceding result shifted left by eight, masked to 0x7FFF, then shifted right by six.
- **Saved shifted value:** a separate preceding result shifted left by eight.

Under 32-bit truncating execution semantics, the small index ranges over 0, 4, 8, through 508. Its double is at most 1016. These bounds do not validate the resulting low-address accesses.

The first mutation region writes the shifted token as a word at the terminal pair’s high-half address plus 0x14. It then writes that high half’s low byte at shifted-token plus 0x09. A word store of the scaled base at 256 times the terminal pair’s low half plus 0x54 separates that byte store from a second byte store to shifted-token plus 0x09, this time using the token’s own low byte.

Next, the word at scaled-base plus 0x14 is cleared, and the byte at scaled-base plus 0x05 is captured. A word clear at twice the small index plus 0x14 precedes the widened-byte word store at scaled-base plus 0x34. The subsequent read of scaled-base plus 0x14 therefore occurs after both intervening stores.

These effects must not be reduced to independent record updates. Computed destinations can overlap, so the later read is governed by the preceding mutations and actual alias relationships.

### Address chasing and offset-0x74 accesses

The next region combines repeated clears, duplicate byte stores, overwrites, and word reads whose results supply further addresses. It includes self-relative word stores and address scaling by two, four, and eight.

The offset-0x74 accesses require separate treatment:

- An earlier word read uses **scaled-base plus 0x74**. Its result supplies a destination for subsequent offset-0x54 writes.
- A later assignment contains **two word reads at twice the small index plus 0x74**: one contributes the destination base, and the other supplies the stored word. Both reads precede that assignment’s destination store. The representation does not establish their relative evaluation order.
- A still later word read again uses the small-index-derived offset-0x74 address, after intervening mutations, and its value is doubled for further use.

The earlier scaled-base-derived address and the small-index-derived address are different address expressions. Neither equality nor disjointness of their resulting addresses is established. In particular, the assignment containing two reads does **not** establish a read/store/reload sequence through its offset-0x74 source.

The byte at fixed address 0x05 is separately captured and widened for use as an address base. Later byte reads at computed offset 0x05 also feed address calculations, including word reads at byte-value plus 0x74. Where such byte reads recur after mutations, they remain reloads rather than unconditional reuse of an earlier byte.

There are no visible null, bounds, type, or lifetime checks.

### Constants and repeated stores

A later region stores 0x3A at three derived destinations, respectively as a byte, halfword, and word. Their widths are part of the behavior.

Another word destination, at a derived base plus 0x20, receives 0x20, then 0x2F, then an unsigned byte value read from that base plus 0x04, then 0x20 again. The byte read follows the first two stores. If those accesses overlap, the read observes the state resulting from those preceding stores, subject to the environment’s memory semantics.

For the repeated region, the **captured global base** is the word read from global storage. That read occurs **before** the word store of 0x20 to fixed address 0x60. The repeated destinations use the captured value, not an unconditional reread of the global location. This matters if the fixed-address store or later computed stores overlap the global storage.

After the fixed 0x60 store, a derived word store precedes the repeated groups. Each complete recurring group contains, in order:

- A byte store at captured-global-base plus 0x19.
- A byte store at another captured derived base plus 0x11.
- A word store at captured-global-base plus 0x34.
- A word store at a further derived address plus 0x54.

The first group’s offset-0x34 value differs from the recurring value. Destinations do not visibly advance as array elements. The region ends with the first three stores of the recurring pattern before the following fixed-address read; no matching fourth store is represented at that boundary.

An independently verified exact repetition count remains **documented_only**. Repeated stores cannot be replaced by their final memory image when access traces are observable.

### Late fixed-storage ordering and reloads

For this region, the **late working base** is the derived base used for accesses at offsets 0x04, 0x08, 0x09, 0x10, 0x40, and 0x44. The **doubled-link base** is a previously loaded word doubled for subsequent addressing. Neither is established to designate a conventional object.

The late capture order is:

1. Read the word at fixed address 0xA9.
2. Read a word at a previously scaled link value plus 0x74.
3. Write a byte at fixed address 0x3A.
4. Read the word at doubled-link-base plus 0x14.
5. Read the word at late-working-base plus 0x04.

The fixed 0x3A byte is derived from eight times an earlier adjusted value plus 0x30, narrowed to a byte under truncating arithmetic. Because that store precedes the last two captures, aliasing with their source storage cannot be ignored.

Subsequent computed mutations include byte stores at doubled-link-base plus 0x0D and late-working-base plus 0x08, 0x0D, and 0x09, followed by a self-relative word store at doubled-link-base plus 0x54. The offset-0x08 byte value is 0x6C.

The function then writes the low byte of the captured 0xA9 word to fixed address 0x67. It next reads a word at doubled-link-base plus 0x44, then reads the byte at 0x67 for the byte store to fixed address 0x21.

That fixed-byte capture is not the last read of 0x67. Before a later copy to late-working-base plus 0x09, the function performs further computed stores, including word writes relative to the captured global base, a variable-shift-derived byte write, and a word replacement at late-working-base plus 0x10. The later offset-0x09 copy uses a **fresh read of 0x67**.

After that copy, intervening effects include a byte store at doubled-link-base plus 0x09, a word store at late-working-base plus 0x44, and a word read at late-working-base plus 0x54. A second computed-address copy to late-working-base plus 0x09 then uses **another fresh read of 0x67**.

Computed stores may alias fixed address 0x67. Consequently, neither later copy is contractually tied to the initially stored byte or to the value copied to 0x21. The three subsequent byte reads are distinct observations at their respective positions.

### Final mutation and transfer

The variable-count right shift uses the low byte of the late working base as its count and a recently loaded signed word as its operand. The resulting low byte is stored at doubled-link-base plus 0x01. Behavior for counts of 32 or greater, and right shifting negative values, remains **documented_only**; no five-bit count mask is established.

The late-working-base word at offset 0x40 is captured before replacing its offset-0x10 word. Other writes connect previously captured words to destinations at offsets 0x44, 0x54, and 0x74. An earlier offset-0x14 capture from the doubled-link base is retained across intervening mutations, later stored back at offset 0x54, and also supplied to the terminal operation.

Final effects include a halfword store of 0x65 at twice a loaded word, a word store of decimal 100 at a derived base plus 0x54, additional word reads at offsets 0x64 and 0x74, and a final word store at twice another loaded value.

The terminal indirect operation has four visible positional arguments: 0x72, a recently loaded word, the retained earlier offset-0x14 word, and a later offset-0x74 word. No public callback convention, character-output meaning, status interpretation, or return guarantee is established.

## Side effects

Established direct effects include computed-address reads and writes, byte/halfword/word stores, narrow stores of address-derived values, and repeated writes to captured destinations.

Fixed-address effects include:

| Address | Explicit effect |
|---|---|
| 0x01 | Byte write |
| 0x05 | Byte read |
| 0x15 | Byte write |
| 0x21 | Byte write from a read of 0x67 |
| 0x3A | Byte write between late word captures |
| 0x54 | Word write |
| 0x60 | Word write after capturing the repeated-region global base |
| 0x67 | Byte write, followed by three distinct byte reads |
| 0xA9 | Word read before the late derived captures and 0x3A store |

The word read at 0xA9 is not naturally four-byte aligned. Its success is environment-dependent.

This table does not imply disjoint storage: computed accesses can overlap these addresses, and word accesses can overlap narrower storage. The ordering requirements in Behavior remain essential.

No purity, atomicity, transaction, synchronization, or rollback guarantee is established. Dependencies can add effects not bounded by the visible direct-memory region.

### Ownership and failures

No explicit allocation, release, reference-count operation, or ownership transfer is established. Unknown dependencies must not be assumed to preserve globals, retain storage, or release memory.

There is no visible error result, recovery branch, exception translation, or compensating action. A fault or nonreturning dependency can leave earlier effects observable.

## Dependencies

Only F-b7442bafa3d0 has a supplied resolved opaque identity. The following opaque references are documentary labels, not resolved callee identities:

| Opaque reference | Meaning |
|---|---|
| F-000000000001 | First, entry-control-derived indirect destination |
| F-000000000002 | Collective reference to intermediate indirect destinations; not one asserted shared callee |
| F-000000000003 | Terminal indirect destination |

For each unresolved destination, consumed implicit inputs, memory effects, global preservation, register preservation, ownership behavior, failure behavior, and return behavior are **documented_only**.

The global word captured after the call phase reflects its value at that read, not necessarily its entry value.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial packing

Assuming 32-bit truncating shift semantics, inputs 0, 1, 63, and 64 produce first visible arguments 0, 0x04000000, 0xFC000000, and 0 respectively to F-000000000001. The second visible argument is zero.

Matching packed arguments do not establish matching executions because implicit state remains relevant.

### Extraction and widening

For a paired result with high half 0x12345678 and low half 0x00ABCDEF, a site forwarding the high half unchanged and shifting the low half left by eight receives 0x12345678 and 0xABCDEF00 in those respective argument positions.

If the captured byte at scaled-base plus 0x05 is 0xFE, its later widened word store contains 254, not a negative sign extension.

### Offset-0x74 ordering

For the assignment using two reads at twice the small index plus 0x74, an access trace must place both source reads before its destination store. No additional reload after that store is required by that assignment.

The earlier scaled-base-plus-0x74 read is a separate access. It cannot be identified with these reads without an established address relationship. The later small-index-derived read also remains separate because mutations intervene.

### Captured global base

If the global-base read obtains a particular address and the subsequent store to 0x60 changes the underlying global storage through aliasing, repeated-region destinations still derive from the captured address. Reloading the altered global would change the represented behavior.

### Fixed-byte reloads

If computed mutations change the byte at 0x67 after its initial write but before a later copy, that copy uses the byte observed by its own read.

If an intervening computed store changes 0x67 between the two computed-address copies, the second copy can differ from the first. Reusing either the initial low byte or the byte previously copied to 0x21 is not generally acceptable.

### Late capture ordering

If the fixed byte store at 0x3A overlaps a subsequent derived word source, that derived capture must reflect the preceding store under the applicable memory semantics. The earlier word capture at 0xA9 is not retroactively updated.

### Repetition, failure, and return

The word sequence 0x20, 0x2F, widened byte, 0x20 is not equivalent to one final store when individual accesses are observable.

If a later memory access fails, unchanged memory and rollback are not required. If F-000000000003 returns normally, the representation reaches its apparent return without another visible direct store; otherwise return is not established.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and object layouts.
- Complete per-site indirect-call trace and resolved dependency contracts.
- Calling conventions and implicit register inputs.
- Signed overflow, signed shifts, and affected address arithmetic.
- Variable-count shift behavior outside ordinary counts.
- Endianness, alignment, access permissions, and device-memory behavior.
- Relative evaluation order of the two reads within the offset-0x74 assignment.
- Complete alias relationships and storage lifetimes.
- Independently verified repeated-store count.
- Terminal destination, exceptional behavior, and return behavior.

These gaps do not justify assuming safe pointers, disjoint records, pure dependencies, stable fixed bytes, ownership transfer, or successful termination.

## Evidence

The contract is based on static inspection of the supplied representation. Comments, prior prose, and reviewer claims were not treated as independent behavioral authority.

Established evidence consists of explicit access widths, constants, transformations, call order, captured values, repeated stores, expression dependencies, and the positions of fixed-storage reads and writes. In particular, the two offset-0x74 reads precede their assignment’s store, the repeated-region global capture precedes the 0x60 store, and three distinct reads of 0x67 follow its explicit write.

No tools, external implementation inspection, runtime execution, or runtime tests were used. Acceptance examples are conditional reasoning criteria, not observed results.
