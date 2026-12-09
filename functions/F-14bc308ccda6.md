<!-- Trusted provenance: F-14bc308ccda6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-14bc308ccda6

## Purpose

F-14bc308ccda6 performs an ordered sequence of indirect dependency invocations, transforms dependency-produced bit patterns, carries out mixed-width memory accesses, and finishes with an unresolved indirect transfer receiving four explicit arguments.

No application-level purpose is established. Character-like literals do not establish text formatting, an encoding, a string, or an output channel. Repeated offsets do not establish objects, allocation boundaries, or a particular data structure.

This contract distinguishes:

- **Established static evidence:** represented input uses, invocation order, access widths, captured values, and address provenance.
- **[INFERENCE]:** consequences conditional on 32-bit machine-bitvector arithmetic and stated memory assumptions.
- **documented_only:** unresolved behavior that is not an executable acceptance requirement.

All acceptance examples are conditional static requirements. No runtime tests have been performed.

## Interface

### Explicit inputs and result

| Input | Width | Established use |
|---|---:|---|
| First input | 32 bits, represented with signed interpretation | Forwarded unchanged to the initial dependency and shifted left by six for another argument |
| Second input | 32 opaque bits | Forwarded unchanged to the initial dependency |

The initial dependency receives three explicit arguments, in order: the first input, the second input, and the first input shifted left by six.

No explicit return value is represented. A return follows the terminal transfer if that transfer returns normally. Earlier dependencies may also prevent continuation by not returning.

No explicit buffer, length, capacity, allocation, ownership, or error-result parameter is established.

### Implicit inputs and preconditions

Execution depends on entry control-link state, indirect destinations derived from embedded anchors, dependency results, auxiliary register results, and existing memory.

Completing the represented path requires executable control destinations and supported memory accesses. These include low absolute addresses, computed addresses, and potentially unaligned four-byte locations. The function performs no represented checks for executability, bounds, alignment, lifetime, or address validity.

These are environmental requirements, not validated input conditions. No dependency contract establishes that a returned address designates usable storage.

### Widths and layout

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities:

- Explicit unsigned byte reads extend to values from zero through 255.
- Byte writes retain the low eight bits.
- Two-byte writes retain the low 16 bits.
- Four-byte reads and writes transfer 32 bits.
- Some dependency results are represented as 64 bits and divided into lower and upper 32-bit portions.

Offsets describe access locations, not authenticated fields. Recurring offsets include `0x04`, `0x05`, `0x09`, `0x0d`, `0x11`, `0x14`, `0x15`, `0x19`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, and `0x74`. Terminal processing also accesses offsets `0x01`, `0x08`, and `0x10`.

Byte order, alignment enforcement, and access atomicity are unresolved. Fixed and computed addresses may overlap.

### Ownership

No ownership transfer is established. Using a value as an address does not establish allocation or lifetime.

No recognizable direct allocation or release appears. Indirect dependencies may allocate, release, retain, or invalidate resources; their effects cannot be excluded.

## Behavior

### Dependency-mediated processing

The initial and middle regions contain a fixed represented succession of indirect invocations interleaved with arithmetic. No explicit loop or conditional branch controls this succession, although each later invocation requires earlier invocations to return.

Invocations have zero through four explicit arguments. An invocation without explicit arguments is not established to consume no implicit state. Results may be ignored, used as 32-bit patterns, or treated as 64-bit pairs. Auxiliary register results also feed subsequent arguments.

Established argument relationships include:

- Left shifts by fixed counts from one through 31.
- Unsigned right shifts and low-bit masks.
- Multiplication by powers of two.
- Separate forwarding of a shifted lower result portion and an upper result portion.
- Reuse of captured results across intervening invocations.
- Explicit zero arguments, including values derived by shifting zero.

Masks include `0xffffff`, `0x3fffff`, and smaller low-bit selections. These establish bit-pattern relationships, not an application encoding.

Invocations with ignored results remain observable events. They cannot be removed or reordered on an assumption of purity. No dependency is established to preserve globals or memory.

### Arithmetic interpretation

**[INFERENCE]** Under 32-bit bitvector semantics, left shifts, multiplication, addition, and subtraction retain the low 32 result bits. Unsigned right shifts introduce zeros. Computed addresses use the resulting 32-bit patterns.

This interpretation is conditional: represented signed shifts and arithmetic can exceed signed ranges, and the supplied representation does not independently establish every underlying instruction rule.

Observable widths, rather than internal representation choices, govern equivalence:

- Two successive left shifts by 28 yield zero after 32-bit truncation.
- A left shift by 30 followed by a left shift by seven also yields zero.
- Wider intermediates followed by final truncation give the same results for those left-shift-only cases.
- Preserving discarded bits through a subsequent unsigned right shift can change an observable result and is not equivalent.

Shifts of represented 64-bit results by 34, 36, or 44 operate on the full 64-bit quantity. They must not be interpreted as shifts of only its lower portion. Mask placement can also affect results.

### Entry into direct memory processing

The following are descriptive contract labels, not implementation identifiers:

- **First scaled base:** a dependency-produced 32-bit pattern shifted left by 25.
- **Second scaled base:** a separate dependency result multiplied by `2^25`.
- **Small index:** another result shifted left by eight, masked with `0x7fff`, then shifted unsigned right by six.
- **Doubled index:** twice the small index.
- **Cached payload:** a separate result shifted left by eight.

Under the bitvector interpretation, the small index is divisible by four and lies from zero through `0x1fc`; the doubled index lies from zero through `0x3f8`.

The first four direct stores, in represented order, are:

| Destination | Width | Supplied value |
|---|---:|---|
| Latest upper result portion plus `0x14` | Four bytes | First scaled base |
| First scaled base plus `0x09` | One byte | Latest upper portion’s low byte |
| Latest lower portion multiplied by 256, plus `0x54` | Four bytes | Second scaled base |
| First scaled base plus `0x09` | One byte | First scaled base’s low byte |

The two byte writes remain distinct effects even when the second supersedes the first.

### Initial zero-store and readback

The second scaled base plus `0x14` receives a four-byte zero. Before its four-byte readback, the function reads a byte at that base plus `0x05`, writes a four-byte zero at doubled index plus `0x14`, and publishes the unsigned byte as a four-byte value at second scaled base plus `0x34`.

**[INFERENCE]** With ordinary stable memory and modular 32-bit addressing, the readback at second scaled base plus `0x14` is zero. An overlapping intervening zero store preserves zero. The other intervening word destination is separated from the readback destination by `0x20`, so those four-byte regions cannot overlap under that addressing interpretation.

External writers, device behavior, faults, and unusual address mappings remain outside this conclusion.

The doubled-index location plus `0x14` then receives another four-byte zero. Two consecutive byte writes at doubled index plus `0x15` use the readback’s low byte.

### Fixed-address state and captured values

The following fixed accesses preserve the listed relative order; computed accesses occur between some entries.

| Address | Access | Relationship |
|---|---|---|
| `0x05` | Unsigned byte read | Captured after the initial doubled-index byte writes |
| `0x01` | Byte write | Receives the doubled index’s low byte |
| `0x54` | Four-byte write | Later receives twice a captured computed-address word |
| `0x15` | Byte write | Later receives the doubled index’s low byte |
| `0x087fbbbc` | Four-byte read | Captures an address used throughout repeated publication |
| `0x60` | Four-byte write | Receives `0x20` after that address capture |

The byte captured from `0x05` contributes to a byte destination at that value plus `0x15` and a word location at that value plus `0x54`. The old word at the latter location is captured before replacement with the initial zero-store readback.

That old word becomes a central scaling and address input. The later explicit store at absolute `0x54` publishes twice the captured word, not twice a reread of its overwritten source.

Under ordinary stable-memory conditions, an earlier store addressed through the zero readback plus `0x54` also targets absolute `0x54`; it writes the cached payload. This earlier publication and the later fixed store are distinct.

The address captured from `0x087fbbbc` is not reloaded. It supplies subsequent destinations at offsets `0x19`, `0x34`, `0x44`, `0x54`, and `0x74`.

### Computed state evolution and literals

The direct-memory region captures old words before replacement, uses loaded words as addresses, and publishes scaled values. Important relationships include:

- The second scaled base plus `0x11` receives the cached payload’s low byte and subsequently zero.
- Words obtained through offset `0x74` supply destinations at offset `0x54`.
- The old word captured through the fixed-byte-derived location supplies repeated self-publications at offset `0x24` and values scaled by two, four, and eight.
- Byte reads through offset `0x05` contribute to further low-address word reads at offset `0x74`.
- Reads through offsets `0x04`, `0x14`, `0x44`, and `0x64` feed later stores or address calculations.

A captured value remains available independently of later changes to its source memory. A later explicit read observes memory at that later point. No general non-aliasing assumption is established.

One fourfold-scaled value is reduced by `0x96` before further scaling. No range check or saturation is represented.

Literal effects include byte, two-byte, and four-byte publications of `0x3a` at different computed destinations. Another destination receives four consecutive word writes: `0x20`, `0x2f`, an unsigned byte-derived value, and `0x20`. The byte-derived value comes from a read at the associated scaled base plus `0x04`.

Later literals include byte value `0x6c`, two-byte value `0x65`, and four-byte decimal 100. These do not establish a contiguous string or text output.

### Repeated publication

After the fixed-location address capture and the `0x60` store, a long unrolled region repeatedly performs a four-effect publication group:

1. A four-byte scaled value at a scaled destination plus `0x54`.
2. A byte at captured fixed-location address plus `0x19`.
3. A byte at another computed base plus `0x11`.
4. A four-byte scaled value at captured fixed-location address plus `0x34`.

The byte values are low portions of the associated computed base and captured address. The first group differs from later groups in its scaled destination and the value published at offset `0x34`.

The repetition is explicit, not controlled by a represented loop. Exact repeat-count acceptance is **documented_only** here; that limitation does not permit collapsing the trace into one group or only its final state.

### Terminal captures and fixed-byte behavior

For terminal discussion:

- **Adjusted base** is four times the value remaining after the subtraction of `0x96`.
- **Literal base** is the fourfold-scaled value associated with the earlier `0x3a` publications.
- **Companion base** is the corresponding twofold-scaled value.

Terminal processing first captures the four-byte word at absolute `0xa9`, then a word at literal base plus `0x74`. The byte write at absolute `0x3a` follows those reads and receives the low eight bits of eight times the adjusted scaling value plus `0x30`.

A word at companion base plus `0x14` and a word at adjusted base plus `0x04` are then captured for later use.

The low byte of the captured `0xa9` word is written to absolute `0x67`. A subsequent read at companion base plus `0x44` precedes the fresh byte read at `0x67` supplying the write to absolute `0x21`.

Two more fresh byte reads at `0x67` separately supply byte publications at adjusted base plus `0x09`. Computed reads and writes separate these accesses. Intervening stores may alias `0x67`; therefore the fresh reads cannot generally be replaced by the low byte cached from `0xa9`.

The complete cached `0xa9` word is separately published at adjusted base plus `0x44`, without another read at `0xa9`.

### Terminal destination provenance

Three address sources must remain distinct:

| Captured source | Established terminal use |
|---|---|
| Word read at adjusted base plus `0x54` | Supplies the address whose offsets `0x0d`, `0x11`, and `0x54` receive later publications; the four-byte decimal-100 store targets this captured address plus `0x54` |
| Later word read at companion base plus `0x04` | Supplies the doubled-address destination for the two-byte `0x65` store and the base for subsequent offset-`0x64` and offset-`0x74` reads |
| Words read through offset `0x64` | Supply subsequent word publications and one terminal argument, not the decimal-100 destination |

The decimal-100 address is captured before the second late read of absolute `0x67`, before restoration of the earlier companion-offset-`0x14` word, and before the later companion-offset-`0x04` read.

The decimal-100 store does not reload adjusted base plus `0x54`. Later writes to that source location do not themselves change the captured destination. Nor do the later offset-`0x04` or offset-`0x64` results replace it.

Other terminal effects include:

- Successive word publications at captured fixed-location address plus `0x54`, first from a loaded word and then from the adjusted base.
- A byte publication using a signed right shift of the companion-offset-`0x44` word, with a count derived from the adjusted base’s low eight bits.
- A fresh word read at adjusted base plus `0x40` supplying a word store at adjusted base plus `0x10`.
- Publication of the earlier adjusted-offset-`0x04` capture at captured fixed-location address plus `0x74`.
- Restoration of the cached companion-offset-`0x14` word at companion base plus `0x54`.

The variable shift count can exceed 31. Oversized-count handling and signed right-shift behavior for negative values remain **documented_only**.

### Final publications and transfer

The later companion-offset-`0x04` word supplies an address whose doubled value receives two-byte `0x65`. A word read at that address plus `0x64` is captured for the second terminal argument.

Afterward, the earlier captured decimal-100 address receives a byte at offset `0x11`, followed by four-byte decimal 100 at offset `0x54`. The byte comes from a separate word read at adjusted base plus `0x14`.

A subsequent word read at the later offset-`0x04` address plus `0x74` supplies the fourth terminal argument. Another word read at companion base plus `0x64` supplies a publication destination at offset `0x54`. That destination receives the captured second terminal argument; twice that argument supplies a word destination receiving the companion-offset-`0x64` result.

The terminal dependency receives, in order:

1. `0x72`.
2. The word captured through offset `0x64` of the later offset-`0x04` address.
3. The earlier cached companion-offset-`0x14` word.
4. The later word read through offset `0x74` of the later offset-`0x04` address.

No local recovery follows. Normal return is represented only if this transfer returns.

## Side effects

Direct effects include ordered byte, two-byte, and four-byte writes; byte and four-byte reads; repeated overwrites; and reuse of captured memory values.

No atomic update group, synchronization, barrier, transaction, rollback, or mutual exclusion is established. Aliasing may make intermediate writes observable or affect later fresh reads.

No explicit error result, diagnostic, exception translation, or cleanup path appears. Invalid memory or control destinations may stop execution. Earlier effects are not represented as undone.

Dependency side effects remain unrestricted by the available evidence.

## Dependencies

Only F-14bc308ccda6 has a supplied identity mapping. These dependency IDs are opaque contract-local labels:

| ID | Role | Known interface |
|---|---|---|
| F-unknown-001 | Initial indirect destination | Three explicit arguments; destination depends on entry control-link state plus `0xffe` |
| F-unknown-002 | Intermediate indirect destinations | Site-dependent arguments, ordinary results, and auxiliary register results |
| F-unknown-003 | Terminal indirect destination | Four explicit arguments described above; transfer convention unresolved |

F-unknown-002 denotes a family, not one established shared implementation. Individual invocations remain distinct and ordered. No dependency is known to preserve globals, provide valid addresses, or own or release memory.

## Acceptance examples

### Input forwarding and widths

With first input one and 32-bit shift semantics, F-unknown-001 receives one, the unchanged second input, and 64.

A byte publication supplied `0x123456ab` writes `0xab`. An explicitly unsigned byte read of `0xfe` extends to word value 254, not −2.

### Arithmetic truncation

For input pattern `0x01000001`, a 32-bit left shift by eight followed by an unsigned right shift by eight yields one. Retaining discarded upper bits through the right shift would violate that interpretation.

Two successive left shifts by 28 yield zero after final 32-bit truncation even with wider intermediates. Wider representation alone is not a behavioral difference.

### Stable zero readback

With ordinary stable memory and supported accesses, the initial word readback at second scaled base plus `0x14` returns zero. The intervening zero store cannot invalidate this result by ordinary overlap.

### Cached address independence

If the read at `0x087fbbbc` captures `0x1000`, the corresponding publications use `0x1019` and `0x1034`. Changing the fixed source location afterward does not replace the captured address.

### Decimal-100 destination versus later addresses

Suppose terminal execution reaches the relevant operations with supported accesses:

- Adjusted base plus `0x54` yields captured address `0x1000`.
- The later companion-offset-`0x04` read yields `0x2000`.
- Its offset-`0x64` read yields `0x5000`.

The decimal-100 word store targets `0x1054`. The two-byte `0x65` store targets `0x4000`. The second terminal argument is `0x5000`.

Neither `0x2054` nor `0x5054` substitutes for the decimal-100 destination. A later change to the memory that originally supplied `0x1000` does not itself redirect that store.

### Cached word versus fresh byte reads

If absolute `0xa9` yields `0x123456ab`, the initial write to `0x67` supplies `0xab`. If an intervening computed store changes `0x67`, a subsequent explicit read must use the new byte. The separately cached complete word remains `0x123456ab`.

### Ordering and partial execution

A destination receiving word values `0x20`, `0x2f`, a byte-derived value, and `0x20` must preserve that order. Publishing only the final value is insufficient.

If an intermediate dependency never returns, subsequent direct writes and F-unknown-003 are not reached. No rollback is required by the represented behavior.

## Uncertainties

The following remain **documented_only**:

- Application purpose and successful consumer-visible outcome.
- Boundary accuracy and indirect calling conventions.
- Dependency identities, auxiliary-result meanings, and side effects.
- Executability, address validity, allocation extent, alignment, and lifetime.
- Byte order, atomicity, concurrency, and device-mediated behavior.
- Underlying signed-overflow and unresolved shift rules.
- Exact repeated-publication count acceptance.
- Ownership, retention, and cleanup obligations.
- Whether the terminal transfer is an ordinary returning call.

These uncertainties do not erase established widths, ordered effects, captured-value relationships, or terminal address provenance.

## Evidence

This contract uses only the supplied static representation. Prior prose, feedback, comments, and warnings are claims to check, not independent behavioral authority.

The terminal provenance follows the represented capture from adjusted base plus `0x54`, its continued use through the decimal-100 publication, and the separate later reads through offsets `0x04` and `0x64`. Those later results have distinct consumers: the doubled-address two-byte store, subsequent publications, and terminal arguments.

Arithmetic consequences and the stable zero-readback invariant are explicitly conditional on the stated machine and memory interpretations.

No tools, external implementation inspection, runtime execution, or runtime tests were performed.
