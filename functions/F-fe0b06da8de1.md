<!-- Trusted provenance: F-fe0b06da8de1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fe0b06da8de1

## Purpose

F-fe0b06da8de1 performs an ordered sequence of indirect invocations, width-sensitive arithmetic, memory reads and writes, repeated publications, and a final indirect transfer with four arguments.

The observable behavior is not adequately described by a final memory snapshot. Retained invocation results, fresh reads, access widths, overlapping destinations, and the placement of stores between captures are material.

No application-level purpose is established. Constants resembling character encodings do not establish text generation. Pointer-shaped arithmetic and self-referential stores do not establish object types, collection semantics, or ownership transfer.

This contract distinguishes **established static evidence**, **inferred intent**, and **documented_only** limitations. No runtime tests have been performed.

## Interface

### Entry, outputs, and completion

The represented interface has no explicit parameters and no explicit return value. It consumes implicit state, including:

- An incoming control-related value used to determine the first indirect target.
- An incoming unsigned 32-bit value used in early argument transformations.
- Primary and secondary result channels from indirect invocations.
- Memory reached through calculated addresses, loaded words, and zero-extended bytes.
- A global word captured during publication setup.

A conventional parameterless call alone does not establish a valid entry environment.

Outputs consist of dependency effects, direct memory accesses, and the terminal indirect transfer. No success code, error code, returned object, or ownership token is established. A return is represented after the terminal transfer, but whether control reaches it is **documented_only**.

### Widths and arithmetic

| Quantity or access | Width | Contract significance |
|---|---:|---|
| Byte | 8 bits | Stores retain the low eight bits; specified numerical byte loads are zero-extended. |
| Halfword | 16 bits | Its access width must not be replaced by an 8-bit or 32-bit access. |
| Word and numerical address component | 32 bits | Narrowing, masks, scaling, and address calculations depend on this width. |
| Selected invocation result | 64 bits | Low and high 32-bit portions are consumed separately. |

Unsigned 32-bit shifts discard bits beyond bit 31 and use zero-filling right shifts. Selected unsigned 64-bit extractions occur before narrowing to 32 bits.

Some shifts, multiplications, subtractions, and address additions are represented with signed 32-bit operands. Signed overflow, left shifts of negative values or into the sign bit, right shifts of negative values, and variable shift counts outside the supported range require an execution model not supplied here. Their exact execution semantics remain **documented_only**.

An unsigned bit-pattern simplification does not establish that a corresponding signed expression is defined. Mathematical descriptions of scaled addresses below identify data relationships, not permission to replace the represented arithmetic with unbounded arithmetic.

Byte order, alignment requirements, address wrapping, and low-address mappings are unresolved.

### Preconditions and ownership

Progress requires initialized implicit inputs, executable indirect targets, and permitted memory accesses at the represented widths. No explicit checks establish these conditions.

No allocation, release, reference-counting, or ownership-transfer protocol is identified. Dependencies must not be assumed to preserve globals, maintain memory validity, or allocate or release memory in any particular way.

## Behavior

### Execution structure and invocation prefix

The represented body contains a long indirect-invocation prefix followed by direct memory mutations and the terminal transfer. No explicit conditional branch or runtime loop appears in the body. Repeated publication groups are statically repeated; they are not evidence of a runtime-controlled iteration count.

The first indirect target depends on incoming control state plus displacement 0xffe. Subsequent targets use represented control-location values with the same displacement. Their domain identities are unresolved.

Invocations carry zero through four explicit arguments. Zero explicit arguments do not exclude implicit inputs or side effects. Material transformations include:

- Forwarding a 32-bit result shifted left by eight.
- Separating low and high portions of 64-bit results.
- Forwarding shifted low portions alongside unchanged or shifted high portions.
- Masking before subsequent scaling or shifting.
- Passing explicit or arithmetically derived zeroes.
- Retaining earlier results across intervening invocations.

In particular, one later extraction consumes an earlier retained 64-bit result rather than a newer intervening result.

The entry-derived unsigned value undergoes a right shift by three followed by a left shift by 22. At 32-bit unsigned bit-pattern width, a further left shift by ten retains no set bits. The represented forwarding expression uses a signed intermediate, so its execution remains subject to the signed-shift limitation above. Explicitly zero-initialized unsigned quantities remain zero through their subsequent shifts; this does not make the invocations receiving them effect-free.

Unsigned 64-bit right shifts by 34, 36, and 44 respectively extract the high 32-bit portion shifted right by two, four, and twelve. These are numerical relationships, not evidence of byte order.

### Descriptive address roles

The following roles describe values, not verified structures or source identifiers:

| Role | Meaning |
|---|---|
| Scaled base | A late invocation result multiplied by \(2^{25}\). |
| Shifted base | An earlier retained result shifted left by 25. |
| Small index | A late result shifted left by eight, masked to 15 bits, then shifted right by six. |
| Doubled-index base | Twice the small index. |
| Retained word | A word captured at offset 0x54 from an address obtained by zero-extending the fixed byte at 0x05. |
| Quadrupled retained base | Four times the retained word. |
| Adjusted value | The quadrupled retained base minus decimal 150. |
| Publication base | Four times the adjusted value, represented as unsigned. |
| Loaded publication base | The global word captured immediately before the fixed word store at 0x60. |
| Chased word | The later word reached at offset 0x74 through a freshly read, zero-extended byte. |
| Final doubled base | Twice the chased word. |
| Final quadrupled base | Four times the chased word. |

Under the represented 32-bit shift-and-mask interpretation, the small index has set bits only at positions two through eight: 0–508 in multiples of four. Its double is 0–1016 in multiples of eight. These bounds establish neither address validity nor signed-shift validity.

### Initial mutations and the fixed read at 0x05

The last represented 64-bit invocation result contributes separate low and high portions. Before the fixed read at 0x05, the body establishes this ordered sequence:

- A word at the high portion plus 0x14 receives the shifted base.
- The shifted base’s offset-9 byte receives the high portion’s low byte.
- A word at 256 times the low portion plus 0x54 receives the scaled base.
- The shifted base’s offset-9 byte is overwritten with the shifted base’s low byte.
- The scaled base’s offset-0x14 word is cleared, then its offset-5 byte is read.
- The doubled-index base’s offset-0x14 word is cleared.
- The byte just read is zero-extended into the scaled base’s offset-0x34 word.
- The scaled base’s offset-0x14 word is freshly read.

That last read is not specified as reuse of the earlier zero. Aliasing and special-memory behavior remain relevant.

Another clear of the doubled-index base’s offset-0x14 word precedes two successive byte stores at its offset 0x15, both using the freshly loaded word’s low byte. **Only after both stores is fixed byte address 0x05 read.**

The fixed byte is zero-extended and retained as an address component. Fixed byte address 0x01 next receives the doubled-index base’s low byte. A computed byte store at the byte-derived address plus 0x15 follows.

Additional writes publish a retained shifted invocation result at the scaled base’s offset 0x11 and through the freshly loaded word’s offset 0x54, then clear that offset-0x11 byte. The body subsequently reads the word at the fixed-byte-derived address plus 0x54 before overwriting the same destination. The original read becomes the retained word.

### Pointer chasing and fixed word 0x54

A word loaded from the scaled base plus 0x74 becomes a destination base for offset-0x54 and offset-9 stores. Reads from the doubled-index base plus 0x74 participate in a self-referential offset-0x54 store. Where a memory expression contains multiple reads, their internal evaluation order is not independently established.

The retained word’s offset-0x24 self-store and a byte store through the loaded destination base plus 9 are repeated. A later ordering-sensitive group has this relationship:

1. The doubled-index base’s offset-0x14 word receives a retained late invocation result shifted left by 26.
2. Fixed word address 0x54 receives twice the retained word.
3. The computed offset-0x14 word receives the retained word.
4. That computed store is repeated.

The fixed store is a definite event between the computed updates. It must not be treated as merely a possible destination or moved outside the group.

Two byte writes at doubled-index base plus 0x15 then receive the quadrupled retained base’s low byte. Fixed byte address 0x15 receives the doubled-index base’s low byte.

Further effects publish scaled values and loaded bases through offsets 0x0d, 0x14, 0x24, 0x34, 0x44, and 0x54, with byte updates at offsets 9 and 0x15. Pointer chasing includes word reads at offsets 4, 0x64, and 0x74 and byte reads at offset 5.

Two reads of a particular loaded base’s offset-5 byte are distinct. The later read is zero-extended and used directly as the numerical address component for the offset-0x74 word load that supplies the chased word. It must not be replaced with the earlier byte capture. This behavior establishes neither checked indexing nor handle semantics.

### Constants and repeated publication

The chased word determines three stores of numeric 0x3a:

- An 8-bit store at the final quadrupled base.
- A 16-bit store at eight times the chased word.
- A 32-bit store at final quadrupled base plus 0x20.

At publication base plus 0x20, the successive word values are 0x20, 0x2f, a freshly read and zero-extended byte from publication base plus 4, and 0x20 again. The byte read follows the first two stores.

The body then captures the global word supplying the loaded publication base. **Fixed word address 0x60 receives 0x20 after that capture and before the initial publication group.** The global capture cannot be assumed equivalent to a reread after the fixed store.

The initial publication group orders four effects:

- Store the final quadrupled base at eight times the retained word plus 0x54.
- Store the publication base’s low byte at loaded publication base plus 0x19.
- Store the loaded publication base’s low byte at publication base plus 0x11.
- Store eight times the retained word at loaded publication base plus 0x34.

Subsequent statically repeated groups retain the same two byte publications but use eight times the adjusted value for both the first destination’s base and the final stored word. Thus the initial group differs in both destination and value.

These repeated stores remain distinct represented effects. Their exact numerical count is a **documented_only trace-detail limitation** of this contract, not a claim that the repetition count varies at runtime.

### Final captures and overlapping mutations

The final phase first reads fixed word address 0xa9, then captures the word at final quadrupled base plus 0x74. Fixed byte address 0x3a next receives the low eight bits of eight times the adjusted value plus 0x30. Only afterward are the words at final doubled base plus 0x14 and publication base plus 4 captured.

Subsequent updates publish low address portions at final doubled base plus 0x0d and publication base plus 0x0d and 9, write byte 0x6c at publication base plus 8, and store the final doubled base at its own offset 0x54.

Fixed byte address 0x67 receives the low byte of the captured 0xa9 word. The body then reads the word at final doubled base plus 0x44. After that word read, fixed byte address 0x21 receives a **fresh** byte read from 0x67.

The offset-0x44 capture supplies:

- A byte store at publication base plus 0x10.
- A word store at loaded publication base plus 0x54.
- A variable right shift whose count is the publication base’s low eight bits.

The shifted result’s low byte is written at final doubled base plus 1. Signed right-shift and out-of-range-count behavior remain **documented_only**.

Loaded publication base plus 0x54 is then overwritten with the publication base. A fresh word read from publication base plus 0x40 precedes publication of the earlier offset-4 capture at loaded publication base plus 0x74. The newly read word is then stored at publication base plus 0x10, overlapping the earlier byte publication.

After loaded publication base plus 0x44 receives the final doubled base, publication base plus 9 receives a fresh byte read from 0x67. A byte store at final doubled base plus 9 and publication of the captured 0xa9 word at publication base plus 0x44 follow. The body then captures the word at publication base plus 0x54 and performs another independent read from 0x67 for another publication-base offset-9 store.

These three reads from 0x67—the one supplying fixed 0x21 and the two supplying computed offset-9 stores—are not reuse of one retained byte.

The captured publication-base offset-0x54 word becomes the **late destination base**. The low byte of the earlier final-quadrupled-base offset-0x74 capture is published at its offset 0x0d. The earlier final-doubled-base offset-0x14 capture is restored at final doubled base plus 0x54.

A fresh word is captured from publication base plus 0x14. Another byte publication uses the earlier final-quadrupled-base capture at final doubled base plus 0x11. Publication base plus 9 and plus 0x44 are overwritten with, respectively, the low byte and full word of the late destination base.

### Final pointer chase and terminal arguments

The terminal arguments are captured across intervening mutations, not in a single mutation-free capture phase.

A word read from final doubled base plus 4 supplies the **terminal source base**. A 16-bit store of 0x65 occurs at twice that base. The body then reads the word at terminal source base plus 0x64, retaining it for the second terminal argument.

**Between that offset-0x64 read and the offset-0x74 read**, two stores occur:

- The late destination base’s offset-0x11 byte receives the low byte of the recent publication-base offset-0x14 capture.
- Its offset-0x54 word receives decimal 100.

Only after both stores is the word at terminal source base plus 0x74 read for the fourth terminal argument. Either intervening store may overlap this source and affect the captured argument.

Next, the body reads the word at final doubled base plus 0x64, retaining it as the **final destination value**. A byte store at final doubled base plus 9 then publishes the terminal source base’s low byte. **This byte store occurs after the final destination capture and before both remaining direct word stores.**

Those last word stores, in order, are:

- At final destination value plus 0x54, publish the retained terminal-source offset-0x64 word.
- At twice that retained offset-0x64 word, publish the final destination value.

The terminal indirect transfer receives four explicit arguments:

1. Numeric 0x72.
2. The retained word from terminal source base plus 0x64.
3. The earlier capture from final doubled base plus 0x14.
4. The word from terminal source base plus 0x74, captured after the byte and decimal-100 stores.

Later aliasing writes do not imply rereading these retained arguments.

## Side effects

Offsets describe access locations, not a verified structure layout. Access widths and ordering remain material even when successive stores contain equal values.

A byte at offset 0x15 overlaps a word beginning at 0x14. A word at offset 0x10 overlaps bytes at 0x10 and 0x11. Further overlap depends on calculated-address aliasing and byte order.

Fixed locations include byte source 0x05; byte destinations 0x01, 0x15, 0x21, 0x3a, and 0x67; fresh byte reads at 0x67; word destinations 0x54 and 0x60; and word source 0xa9. Low numerical addresses are not grounds for omitting these accesses.

No explicit bounds, null, alignment, or target checks appear. No retry or rollback is established. A fault or nonreturning dependency may prevent later effects while leaving earlier effects visible. Fault classification, atomicity, synchronization, reentrancy, and thread safety remain **documented_only**.

## Dependencies

F-fe0b06da8de1 is the only supplied verified opaque function ID. No verified opaque IDs are available for the indirect dependencies; none are invented here.

Dependency identities, hidden arguments, secondary result conventions, global mutation, memory lifetime, ownership effects, and return discipline remain unresolved. An unused visible result does not establish an effect-free invocation. The terminal transfer is not equivalent to successful completion.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Width:** At unsigned 32-bit width, shifting left by 22 and then by ten retains zero. This does not resolve a signed forwarding expression’s validity.
- **Small index:** Under valid represented shift semantics, setting the relevant result’s low seven bits produces index 508 and doubled-index base 1016.
- **Zero extension:** A numerical byte load of 0xe3 propagated into a word store supplies 227.
- **Fixed read:** The read at 0x05 follows both duplicate computed offset-0x15 byte stores and precedes the fixed store at 0x01.
- **Fixed-word interleaving:** If the retained word is 7 and arithmetic is representable, fixed word 0x54 receives 14 between the specified computed offset-0x14 updates.
- **Publication capture:** If the global source overlaps fixed 0x60, the loaded publication base comes from the read before the store of 0x20.
- **Fresh bytes:** If aliasing writes change 0x67 between its reads, fixed 0x21 and the two later computed offset-9 stores may receive different bytes.
- **Fourth argument:** If either late-destination store overlaps terminal source base plus 0x74, the fourth argument reflects the subsequent word read, including the intervening stores’ effects under the applicable memory model.
- **Retained second argument:** If those same stores overlap terminal source base plus 0x64, the second argument still uses its earlier capture rather than a reread.
- **Late byte ordering:** The final doubled-base offset-9 byte publication follows the final doubled-base offset-0x64 read and precedes both final word stores, even when addresses alias.
- **Interrupted execution:** A nonreturning prefix invocation prevents later body effects; rollback is not required.
- **Terminal transfer:** Its first argument is 0x72, with the other arguments captured at the specified times; no conventional success return is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose, actual caller, complete calling convention, and reachability.
- Indirect dependency identities and the interpretation of 64-bit results as scalars or paired channels.
- Signed arithmetic, address-overflow, variable-shift, and internal expression-evaluation rules.
- Byte order, alignment, mappings, alias relationships, and special-memory semantics.
- Exact invocation-prefix and repeated-publication trace enumeration.
- Ownership, memory lifetime, concurrency, function-boundary accuracy, and eventual control-flow outcome.

Text-generation and object-link interpretations are inferred intent only, not acceptance requirements. The documented trace-enumeration limitations do not weaken the explicit ordering relationships stated above.

## Evidence

The supplied static representation establishes the indirect-invocation prefix, width-sensitive transformations, direct memory effects, repeated publications, and terminal four-argument transfer.

The final pointer-chase ordering is directly supported by the represented accesses: halfword 0x65 store; terminal-source offset-0x64 capture; late-destination byte and decimal-100 word stores; terminal-source offset-0x74 capture; final-doubled-base offset-0x64 capture; final-doubled-base offset-9 byte store; and the final two word stores.

These ordering claims do not depend on assumed dependency semantics or reviewer assertions. No tools, external implementation inspection, runtime execution, smoke runs, or tests were performed. No snapshot hash is asserted.
