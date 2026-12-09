<!-- Trusted provenance: F-e7ef0d5bd2f8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7ef0d5bd2f8

## Purpose

F-e7ef0d5bd2f8 performs an ordered sequence of indirect invocations, transformations of dependency-produced values, mixed-width computed memory accesses, named-global accesses, and an unresolved final control transfer.

No application-level purpose is established. Address-bearing writes and numeric constants do not establish object initialization, string processing, collection traversal, or protocol handling.

This contract distinguishes:

- **Established static evidence:** relationships, explicit access types, conversions, and ordering visible in the supplied representation.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **`documented_only`:** unresolved properties, including named-global storage declarations and executable fidelity.

All ordering is conditional on reaching the relevant operation. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First input | 32 bits | Forwarded unchanged to the first invocation. |
| Second input | Signed 32 bits | Forwarded unchanged and used in left-shifted arguments. |

The first invocation receives three represented arguments: the first input, the second input, and the second input shifted left by six positions.

No validation, permitted range, nullability requirement, or direct dereference of either explicit input is established.

### Additional execution inputs

Behavior also depends on incoming control-link state, indirect-invocation results, additional register-produced words, computed-address memory, and named-global values.

The explicit inputs alone do not determine the resulting addresses, memory effects, or final transfer arguments.

### Outputs, completion, and errors

No explicit return value is represented. Observable outputs include dependency interactions, memory effects, and the final transfer.

A return follows that transfer in the representation. This does not establish normal completion: dependencies may not return, accesses may fail, and the final transfer may not return.

Reaching completion requires executable targets, compatible execution conventions, and permitted accesses at every reached address and width. Addresses may be low, overlapping, or unaligned. No checks enforce these requirements.

No returned error, recovery path, rollback, skipped-access behavior, or exception interface is established. Target-specific failures remain `documented_only`.

## Behavior

### Interpretation of widths and globals

Explicit computed accesses establish represented widths: byte accesses are 8 bits, halfword accesses 16 bits, and word accesses 32 bits. Explicit unsigned-byte reads produce values from `0` through `255`; their conversion to unsigned 32-bit values is zero-extension.

**Named-global accesses are different. Their declarations are absent.** A conversion applied after a global read establishes the converted value, not the read width or the global’s signedness. Likewise, assigning an explicitly narrowed value to a global establishes the assignment’s input value, not the destination’s storage width.

The following distinctions apply throughout:

| Named-global location or role | Established value operation | Unresolved storage properties |
|---|---|---|
| `0x05` | Read, then converted to unsigned 32 bits for addressing. | Read width, declared type, signedness, and whether extension or truncation occurs. |
| `0x01`, `0x15` | Assigned values explicitly narrowed to 8 bits. | Destination width and assignment conversion. |
| `0x54` | Assigned the anchor shifted left by one. | Destination width, signedness, and assignment conversion. |
| `0x60` | Assigned `0x20`. | Destination width and type. |
| `0xa9` | Read into a represented 32-bit captured value. | Source read width, signedness, and conversion details. |
| `0x3a` | Assigned an expression involving an 8-bit conversion, multiplication by eight, and addition of `0x30`. | Destination width and final conversion. |
| `0x67` | Assigned an explicitly 8-bit-narrowed captured value; subsequently read three times. | Storage width, signedness, and read conversions. |
| `0x21` | Assigned directly from the first subsequent read of `0x67`. | Both sides’ declared types and resulting stored representation. |
| Separate destination-base storage | Read into a signed 32-bit working value. | Source storage width, signedness, and conversion details. |

These are location references, not evidence of disjoint storage. No authoritative declarations are supplied to resolve these properties.

### Invocation phase and arithmetic

A long straight-line sequence of indirect invocations precedes the direct-memory region. No explicit loop or conditional branch governs that represented sequence.

The first target depends on incoming control-link state plus displacement `0xffe`. Later targets use fixed location-related values with that displacement. Similar-looking sites are not established to invoke the same dependency.

Arguments include shifted words, separate halves of represented 64-bit results, masked fields, zeros, and additional register-produced values. Some results survive intervening invocations and are reused. An empty represented argument list does not establish the absence of machine-state inputs.

Unsigned right shifts are logical. Some unsigned 64-bit results are shifted right by 34, 36, or 44 before narrowing; those operations use the complete 64-bit value.

Under a **conditional 32-bit modular interpretation**, left shifts discard bits above bit 31. A shift by 25 retains contributions only from the original low seven bits; shifts by 30 and 31 retain only the low two bits and lowest bit. A left shift followed by a right shift need not recover the original value.

Signed multiplication, signed left shifts, narrowing conversions, and address arithmetic retain execution uncertainties. Modular examples do not resolve them.

A late variable right shift has a signed 32-bit left operand. Its count is the working base’s low eight bits, ranging from `0` through `255`. Counts of at least 32 are unresolved. For negative operands, sign-extending versus other behavior remains independently `documented_only`.

### Captured-value vocabulary

These terms describe values, not application objects:

| Term | Relationship |
|---|---|
| Payload | A dependency-produced lower word shifted left by 25. |
| Primary base | A dependency-produced word multiplied by `0x02000000`. |
| Retained shifted word | Another dependency-produced word shifted left by eight. |
| Small index | A dependency word shifted left by eight, masked to 15 bits, then logically shifted right by six. |
| Small base | Twice the small index. |
| Final pair | Lower and upper 32-bit portions of the last represented 64-bit invocation result before direct stores. |
| Fixed-global base | The unsigned 32-bit result of converting the value read from named global `0x05`. |
| Anchor | The signed word captured at fixed-global-base offset `0x54` before replacement there. |
| Quadruple base | Four times the anchor. |
| Adjusted value | Quadruple base minus `0x96`. |
| Working base | Four times the adjusted value, represented as unsigned 32 bits. |
| Lookup word | A later signed word read at offset `0x74` using a freshly captured unsigned byte as its base. |
| Double base | Twice the lookup word. |
| Publication value | Four times the lookup word. |
| Captured destination base | The signed 32-bit value obtained from separate destination-base storage. |

In particular, the fixed-global base is **not established to be byte-derived or bounded by `255`**.

### Initial effects and fixed-global capture

Initial stores publish the payload as a word at final-pair-upper offset `0x14`, then write the upper portion’s low byte at payload offset `9`. A word at offset `0x54` of 256 times the final pair’s lower portion receives the primary base. Payload offset `9` then receives the payload’s own low byte.

Primary-base offset `0x14` receives a zero word. An explicit unsigned byte read at primary-base offset `5` is captured; after an intervening zero word store at small-base offset `0x14`, that byte is zero-extended into a word store at primary-base offset `0x34`.

A fresh word read at primary-base offset `0x14` establishes an **early saved word**. Another zero word store at small-base offset `0x14` precedes two distinct byte stores at small-base offset `0x15`, both containing the early saved word’s low byte.

Only then is named global `0x05` read and converted to the fixed-global base. Named global `0x01` is assigned the small base narrowed to eight bits. Next, an explicit byte store at fixed-global-base offset `0x15` receives the small index’s low byte.

The fixed-global base is a captured conversion result. Later changes to its source storage do not retroactively change it.

### Anchor capture and interleaved updates

Primary-base offset `0x11` receives the retained shifted word’s low byte and later zero. Between those byte writes, early-saved-word offset `0x54` receives the retained shifted word as a word.

The anchor is read at fixed-global-base offset `0x54` before that word location receives the early saved word. Small-base offset `0x34` receives the small index.

A fresh word at primary-base offset `0x74` establishes another destination. Its offset `0x54` receives a dependency-derived word shifted left by 26 and later the retained shifted word. Its offset `9` receives repeated anchor-low-byte writes.

Reads at small-base offset `0x74` support a self-valued word store through the address obtained there. That read expression occurs twice within the represented operation; a single-load guarantee is not established. Two self-valued word stores at anchor offset `0x24` remain separate effects.

Named-global assignments are interleaved:

- After a dependency-derived word store at small-base offset `0x14`, global `0x54` is assigned the anchor shifted left by one.
- Two word stores of the anchor at small-base offset `0x14` follow.
- After two byte stores of the quadruple base’s low byte at small-base offset `0x15`, global `0x15` is assigned the small base narrowed to eight bits.

The global assignments are not established word or byte stores. Their placement remains significant because overlap is unresolved.

### Byte-derived addressing and intermediate publication

Quadruple-base offset `0x54` receives the retained shifted word and subsequent anchor multiples. Small-base offset `0x34` receives four times the anchor.

A fresh word at small-base offset `0x74`, multiplied by two, establishes an **earlier doubled base**. Anchor offset `0x44` receives that value.

Separately, an explicit unsigned byte read at quadruple-base offset `5` supplies the base for a word read at offset `0x74`. The resulting **earlier byte-derived destination** initially receives the earlier doubled base as a word at offset `0x44`.

Its low byte is published through quadruple-base offset `0x0d`, through offset `0x0d` of a base freshly read at quadruple-base offset `0x64`, and through earlier-doubled-base offset `9`. Self-valued word stores and publications of four and eight times the anchor are interleaved.

A fresh word at quadruple-base offset `4` establishes the **byte-source base**. Two subsequent explicit unsigned-byte reads at byte-source-base offset `5` are distinct:

- The intermediate read follows the byte store at earlier-doubled-base offset `9` and a word store there at offset `0x44`. Quadruple-base offset `9` then receives the earlier doubled base’s low byte. The captured byte is subsequently zero-extended and stored as a **32-bit word** at earlier-byte-derived-destination offset `0x44`.
- After further stores, a fresh read of the same byte-source expression supplies the base for the word read at offset `0x74` that establishes the lookup word. A byte store at quadruple-base offset `0x15` separates this later byte capture from that lookup.

The intervening effects include an eight-times-anchor word store at quadruple-base offset `0x14`, a byte store of the byte-source base’s low byte at earlier-doubled-base offset `0x15`, and a quadruple-base word store at earlier-doubled-base offset `0x44`.

The intermediate publication is neither a lookup nor a byte write. The two explicit byte reads cannot be merged when intervening stores may alias their source.

### Constants, working-base updates, and repetition

The constant `0x3a` is stored explicitly at three widths:

- One byte at four times the lookup word.
- One halfword at eight times the lookup word.
- One word at publication-value offset `0x20`.

Working-base offset `0x20` receives four successive word stores: `0x20`, `0x2f`, a zero-extended unsigned byte freshly read at working-base offset `4`, and `0x20` again.

The destination-base global is then captured into a signed 32-bit value. **This capture precedes the assignment of `0x20` to named global `0x60`**, which precedes the repeated stores. Neither global access has an independently established storage width.

The initial repeated-store group, in order:

- Publishes the publication value as a word at eight-times-anchor offset `0x54`.
- Writes the working base’s low byte at captured-destination-base offset `0x19`.
- Writes the captured destination base’s low byte at working-base offset `0x11`.
- Publishes eight times the anchor as a word at captured-destination-base offset `0x34`.

Recurring groups retain that ordering and both byte writes. Their first word destination instead uses eight times the adjusted value, and their last word value is eight times the adjusted value.

Destinations do not advance. This is not an established traversal. Equal repeated stores remain distinct represented effects; exact executable multiplicity is `documented_only`.

### Final snapshots and three fresh global reads

After repetition, named global `0xa9` is captured into a represented 32-bit value, the **saved fixed value**. Its source access width and signedness are unresolved.

That capture precedes:

1. A word read at publication-value offset `0x74`, producing the **saved publication word**.
2. An assignment to named global `0x3a`.
3. A word read at double-base offset `0x14`, producing the **saved double field**.
4. A word read at working-base offset `4`, producing the **saved working field**.

The `0x3a` assignment’s expression first converts the adjusted value to a represented character-width value, multiplies by eight, and adds `0x30`. Under conditional low-eight-bit modular semantics, its low byte equals eight times the adjusted value plus `0x30`, reduced modulo 256. The global’s full stored value and width are not established.

Subsequent explicit byte stores publish the working base’s low byte at double-base offset `0x0d`, `0x6c` at working-base offset `8`, and the captured destination base’s low byte at working-base offsets `0x0d` and `9`.

A self-valued word store at double-base offset `0x54` precedes assigning the saved fixed value narrowed to eight bits to global `0x67`.

Three distinct reads of global `0x67` follow:

- After a signed word read at double-base offset `0x44`, the first supplies an assignment to global `0x21`. Neither global’s access width or assignment conversion is established.
- After intervening computed effects, the second supplies an explicit 8-bit store at working-base offset `9`.
- After a word store of the saved fixed value at working-base offset `0x44` and a fresh word read at working-base offset `0x54`, the third supplies another explicit 8-bit store at working-base offset `9`.

These are fresh global reads, **not established unsigned-byte reads**. Intervening overlap may change their observations. Only the latter two destinations establish 8-bit writes.

### Late effects and final transfer

The signed word captured at double-base offset `0x44` supplies its low byte to working-base offset `0x10` and its full value to captured-destination-base offset `0x54`. Its variable-right-shift result supplies a byte at double-base offset `1`. Captured-destination-base offset `0x54` then receives the working base.

A fresh word at working-base offset `0x40` supplies a word store at working-base offset `0x10`, overlapping the earlier byte destination. Captured-destination-base offsets `0x74` and `0x44` receive the saved working field and double base respectively.

The word captured at working-base offset `0x54` establishes the **late destination**. Its offset `0x0d` receives the saved publication word’s low byte. Double-base offset `0x54` receives the saved double field.

A distinct word read at working-base offset `0x14` supplies a later byte write. Before the final-base read, double-base offset `0x11` receives the saved publication word’s low byte; working-base offset `9` receives the late destination’s low byte; and working-base offset `0x44` receives the late destination as a word.

A fresh word at double-base offset `4` establishes the **final base**. A halfword containing `0x65` is stored at twice that base. A word read at final-base offset `0x64` captures the final transfer’s second argument.

After that capture, late-destination offset `0x11` receives the low byte of the previously captured working-base-offset-`0x14` word, and late-destination offset `0x54` receives decimal `100`. A fresh word at final-base offset `0x74` captures the fourth argument.

Finally, in order:

- A word read at double-base offset `0x64` captures the **final destination**.
- Double-base offset `9` receives the final base’s low byte.
- Final-destination offset `0x54` receives the second argument as a word.
- The word at twice the second argument receives the final destination.

The final transfer receives four represented words: `0x72`, the second argument, the saved double field, and the fourth argument.

## Side effects

Explicit computed byte writes affect 8 bits; halfword writes affect 16 bits; word accesses affect 32 bits. Those rules do not determine named-global widths.

Offsets establish access relationships, not structure layouts, disjoint objects, allocation extents, valid pointer provenance, or ownership.

Fixed-location globals and computed addresses may overlap. Captured values remain snapshots; fresh reads may observe intervening modifications. Later overwrites do not justify omitting earlier effects.

No allocation, release, reference-count protocol, or ownership transfer is identifiable in the direct-memory region. Unknown dependencies may perform such operations. No callee preservation guarantee is assumed.

Endianness, alignment restrictions, memory-map classification, synchronization, atomicity, concurrency, and reentrancy remain unresolved.

## Dependencies

Only F-e7ef0d5bd2f8 has a supplied resolved opaque identity. The following IDs are document-local boundary references, not resolved dependency identities.

| Opaque ID | Established boundary | Unknown properties |
|---|---|---|
| F-000000000001 | First invocation with the explicit inputs and shifted second input. | Target, complete interface, effects, ownership, termination. |
| F-000000000002 | Final transfer with the four specified words. | Target, return behavior, results, effects, ownership. |

Intervening invocation sites remain individually unresolved. No equivalence among their targets is asserted. An unused result does not make an invocation unobservable.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Forwarding:** with second input `1`, the first invocation’s third represented argument is `64`. The first two arguments retain the explicit inputs.

2. **Width-sensitive transformation:** under 32-bit modular semantics, `0x12345678` shifted left by eight becomes `0x34567800`. Unsigned 64-bit `0x123456789abcdef0` shifted right by 36 and narrowed becomes `0x01234567`.

3. **Small-base bounds:** under those semantics, the small index ranges from `0` to `508` in multiples of four; the small base ranges from `0` to `1016` in multiples of eight. Accessibility does not follow.

4. **Global-derived addressing:** if conversion of the value read from global `0x05` yields `0x00000123`, the fixed-global base is `0x123`, not `0x23`. The supplied evidence does not prohibit this outcome by establishing an 8-bit source.

5. **Intermediate publication:** if the explicit intermediate unsigned-byte read observes `0xe2`, earlier-byte-derived-destination offset `0x44` receives the 32-bit value `0x000000e2`.

6. **Separate reread:** if intervening overlap changes byte-source-base offset `5` from `0xe2` to `0x17`, the later lookup uses `0x17`, not the earlier capture.

7. **Captured destination:** if the assignment to global `0x60` changes destination-base storage through overlap, repeated stores still use the previously captured destination value.

8. **Global assignment versus storage width:** assigning an explicitly narrowed value `0x12` to global `0x67` does not establish a one-byte store. If a later read supplies a value whose low eight bits are `0x34`, an explicit byte destination receives `0x34`; the direct assignment to global `0x21` still depends on absent declarations.

9. **Final ordering:** if the final base ends in `0xab`, double-base offset `9` receives byte `0xab` after final-destination capture and before both final word stores, even if a subsequent store overlaps it.

10. **Failure:** an inaccessible destination does not imply a returned error, skipped store, completed final transfer, or reversal of earlier effects.

## Uncertainties

The following remain `documented_only`:

- Fidelity of the supplied representation to executable instructions.
- Named-global declarations, storage widths, signedness, and assignment/read conversions.
- Indirect target identities, execution conventions, and additional register provenance.
- Complete per-site invocation interfaces and trace details not individually enumerated here.
- Signed overflow, signed shifts, character conversions, narrowing, and out-of-range shift counts.
- Address wrapping, endianness, alignment, mapped-memory behavior, and concrete alias relationships.
- Exact executable multiplicity of recurring stores.
- Ownership, lifetime, allocation extent, and application-level validity.
- Final-target identity and normal-return behavior.

The supplied overlap warning does not establish a concrete alias map or any global declaration.

**Inferred intent:** address-bearing publications might express relationships. No object identity, linkage invariant, or ownership transfer follows.

## Evidence

The supplied static representation supports the explicit computed access widths, captured-value relationships, distinct read occurrences, and stated ordering. Prior prose, comments, and reviewer feedback are not independent behavioral evidence.

The conversion following the `0x05` global read supports an unsigned 32-bit addressing value, not an unsigned-byte source read. Explicitly narrowed inputs to global assignments similarly do not establish destination storage widths.

The three `0x67` read occurrences and their placements are visible. Their source widths and signedness are not. Two feed explicit byte destinations; the first feeds another undeclared global.

Explicit computed accesses support the intermediate unsigned-byte capture, its zero-extended 32-bit publication, the later separate byte reread, and the final byte store between final-destination capture and the two final word stores.

No authoritative global declarations, dependency bodies, caller contracts, memory-map documentation, instruction-level validation, or runtime observations were available. No runtime tests have been performed.
