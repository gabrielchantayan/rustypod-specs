<!-- Trusted provenance: F-f3a55aca507a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f3a55aca507a

## Purpose

F-f3a55aca507a performs an ordered sequence of indirect invocations, derives numeric values from their results and implicit machine state, and mutates computed-address storage and named globals. Its final represented action is an unresolved invocation with four arguments.

No application-level purpose is established. Address-like values, recurring offsets, and constants resembling characters do not establish formatting, parsing, initialization, object linking, or device-control semantics.

This contract distinguishes:

- **Established static evidence:** operations, conversions, dataflow, and ordering visible in the supplied representation.
- **Inferred intent:** possible interpretations that create no behavioral requirements.
- **documented_only:** behavior not resolved by the supplied evidence.

The contract is conditional on the representation accurately describing execution. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits, signed presentation | Forwarded to the first dependency, also supplied after a six-bit left shift. |
| Second argument | 32 bits, uninterpreted | Forwarded as the first dependency’s second argument. |

Neither argument has an established pointer, length, string, enumeration, or ownership interpretation. No explicit validation precedes the first invocation.

### Implicit inputs and preconditions

Execution also depends on entry control state, register-held state, dependency results, secondary machine-result values, and accessible memory.

The first destination is formed by adding `0xffe` to an entry-state control value. Register-held state observed after the second invocation supplies another shifted value. Its relationship to entry state is **documented_only**; intervening dependencies are not established to preserve registers or globals.

Normal progress requires each reached destination to be callable and each reached memory operation to be permitted. There is no established null exemption, low-address exemption, bounds check, alignment repair, or recovery path.

### Outputs and completion

No explicit return value, success indicator, error code, returned allocation, or output-buffer interface is established.

The terminal invocation receives four represented words, beginning with `0x72`. A return follows in the representation. Whether the destination returns normally, transfers control elsewhere, or requires additional machine state is **documented_only**.

Identical explicit inputs do not guarantee identical behavior.

## Behavior

### Widths, conversions, and addressing

Explicit computed-address accesses establish 8-bit, 16-bit, and 32-bit operations. Some dependency results use 64-bit containers.

Under a conditional 32-bit machine-word interpretation:

- Word arithmetic retains its low 32 bits.
- Explicit byte and halfword stores retain the low eight and sixteen bits.
- Explicit unsigned-byte reads converted to words are zero-extended.
- Explicitly unsigned right shifts are logical.
- Shifts of 64-bit containers occur before subsequent narrowing.

For example, a 64-bit result shifted right by 36 yields its high word shifted logically right by four, not a 32-bit shift by 36. Two successive 28-bit left shifts of a 32-bit word produce zero under this interpretation, without eliminating intervening invocations.

Signed overflow, signed right shifts, oversized shift counts, executable address wrapping, byte order, and alignment behavior require a platform model not supplied here.

**Named globals have a separate evidentiary limitation.** Their declarations are absent. A conversion applied to a value read from a global establishes the converted value’s type, not the underlying load width or extension behavior. Likewise, narrowing an assignment operand does not establish the destination’s storage width.

Accordingly, the named-global operations below have established ordering and value relationships, but their storage widths and declaration-dependent conversions remain **documented_only**. This limitation does not apply to explicitly typed computed-address dereferences.

### Dependency-driven phase

Before the explicit memory-update region, the function performs a long straight-line sequence of indirect invocations. No conditional branch or loop is represented in this phase.

The first invocation receives the two explicit inputs and the first input shifted left by six. Its primary result later contributes an argument shifted left by five.

Subsequent sites have varying represented argument counts, including no explicit arguments. Their arguments include shifted low words, extracted high words, secondary machine-result values, masks, logical shifts, repeated values, literal zeros, and values retained across intervening invocations.

These patterns establish neither a shared signature nor a common destination. Ignored primary results do not imply absent side effects. The complete site-by-site dependency interface is **documented_only** in this contract.

### Numeric roles

The following terms describe saved values, not object types or ownership:

| Term | Meaning under the machine-word interpretation |
|---|---|
| Shifted base | A dependency-derived word shifted left by 25 bits. |
| Multiplied base | Another result word multiplied by `0x02000000`. |
| Shifted-word value | Another result word shifted left by eight. |
| Compact value | A result shifted left by eight, masked to fifteen bits, then shifted logically right by six. |
| Doubled compact base | Twice the compact value. |
| Final low/high words | The low and high words of the last represented 64-bit dependency result before explicit stores. |

The compact value is four times its source’s low seven bits: zero through 508 in multiples of four. Its doubled base ranges from zero through 1016 in multiples of eight.

No nonaliasing or address-validity guarantee follows from these definitions.

### Initial computed-memory effects

The first five explicit stores occur in this order:

| Order | Destination and width | Value |
|---:|---|---|
| 1 | Word at final high word plus `0x14` | Shifted base |
| 2 | Byte at shifted base plus nine | Low byte of final high word |
| 3 | Word at final low word multiplied by 256, plus `0x54` | Multiplied base |
| 4 | Byte at shifted base plus nine | Low byte of shifted base |
| 5 | Word at multiplied base plus `0x14` | Zero |

The fourth store writes zero under the machine-word interpretation. The second can also write zero; both remain separate ordered accesses.

An explicitly unsigned byte is then read at multiplied base plus five. The word at doubled compact base plus `0x14` is cleared before the byte’s zero-extended value is written as a word at multiplied base plus `0x34`.

The word at multiplied base plus `0x14` is subsequently read and saved. Another clear at doubled compact base plus `0x14` precedes two byte stores of the saved word’s low byte at doubled compact base plus `0x15`.

Aliasing must be considered across all intervening writes, including the word written at multiplied base plus `0x34`.

### Early named-global state and seed acquisition

The next global read, associated with address `0x05`, is explicitly converted to an unsigned 32-bit value. Call the result the **saved converted global value**.

Its underlying load width, signedness, and conversion behavior are **documented_only**. It is not established to be an unsigned-byte read, to undergo zero-extension, or to produce a value restricted to zero through 255.

Immediately afterward, the global associated with `0x01` receives an assignment operand narrowed to eight bits from the doubled compact base. The actual storage width and any further assignment conversion remain unresolved.

The saved converted global value supplies the base for:

- A byte store at offset `0x15`, containing the compact value’s low byte.
- A word read at offset `0x54`, establishing the **seed word**.
- A subsequent word store at that same offset, containing the earlier saved word from multiplied base plus `0x14`.

Between these effects, the multiplied base’s offset-`0x11` byte receives the shifted-word value’s low byte and is then cleared; an address derived from the earlier saved word receives the full shifted-word value at offset `0x54`.

The seed is saved numeric state, not a promise that its source location remains unchanged.

Before the next fixed-global assignment, offset-`0x74` word lookups supply destinations for offset-`0x54` stores. One expression contains two represented word reads at doubled compact base plus `0x74`, separately contributing destination construction and stored value. Their within-expression evaluation order is unresolved; merging them requires additional evidence.

The seed is stored twice at seed plus `0x24`, with intervening address-derived byte and word stores. The doubled compact base’s offset-`0x14` word receives a dependency-derived value shifted left by 26.

The global associated with `0x54` then receives an assignment expression representing twice the seed. Its storage width is not established. Afterward, the doubled compact base’s offset-`0x14` word receives the seed twice. Two byte stores at its offset `0x15` contain the low byte of four times the seed, followed by an assignment to the global associated with `0x15` whose operand is the doubled compact base narrowed to eight bits.

Computed writes may overlap named globals. Global reads observe state at their actual positions, not presumed entry values. Exact overlap footprints require the missing declarations and memory model.

### Seed-derived mutation and constants

The next region uses the seed, its fourfold and eightfold values, and words and explicitly unsigned bytes read through computed addresses.

Established relationships include word mutations at offsets `0x14`, `0x24`, `0x44`, and `0x54`; repeated byte stores at offsets nine and `0x15`; offset-five unsigned-byte reads used as bases for offset-`0x74` word lookups; and further word loads at offsets four and `0x64`.

These operations resemble address publication or self-linking only by inference. No container layout or ownership protocol is established.

For the remaining descriptions:

- **Payload root:** the word produced by the later offset-`0x74` lookup through an explicitly unsigned offset-five byte.
- **Final computed base:** twice the payload root.
- **Adjusted seed address:** four times the seed minus decimal 150.
- **Publication base:** four times the adjusted seed address.

The payload root produces three explicit stores of numeric `0x3a`: a byte at four times the root, a halfword at eight times the root, and a word at four times the root plus `0x20`.

At publication base plus `0x20`, four word stores occur: `0x20`, `0x2f`, the zero-extended byte read at publication base plus four, and `0x20` again. The read follows the first two stores, so aliasing may affect its result.

No text encoding or stream-output interpretation is established.

### Cached publication destination

A named global associated with `0x087fbbbc` is read into a represented signed 32-bit value, establishing the **cached publication destination**. The underlying global’s load width and conversion are **documented_only**.

The global associated with `0x60` then receives the assignment value `0x20`. Its storage width is likewise unresolved. If that assignment changes storage used by the preceding read, it does not retroactively alter the cached numeric destination.

Each publication group contains four ordered computed-address effects:

1. A word at scaled source plus `0x54` receives four times the payload root.
2. A byte at cached destination plus `0x19` receives the publication base’s low byte.
3. A byte at publication base plus `0x11` receives the cached destination’s low byte.
4. A word at cached destination plus `0x34` receives the scaled source.

The first group uses eight times the seed as its scaled source. Subsequent groups use eight times the adjusted seed address.

The cached destination is not reloaded between groups. The region consists of static repetitions, not an advancing array traversal. Exact repetition multiplicity is **documented_only** in this contract; neither collapsing the groups nor inventing an iteration count is justified here.

### Audit of named-global access claims

Every named global used in the represented memory-update region is covered below. Addresses identify the referenced global locations; they do not supply missing declarations.

| Associated address | Established operation or value relationship | Not established |
|---|---|---|
| `0x05` | Read followed by explicit unsigned 32-bit conversion; converted result saved as a base | Load width, source signedness, zero/sign extension, byte-range restriction |
| `0x01` | Assignment operand narrowed to eight bits from doubled compact base | Store width and destination conversion |
| `0x54` | Assignment expression representing twice the seed | Store width and destination conversion |
| `0x15` | Assignment operand narrowed to eight bits from doubled compact base | Store width and destination conversion |
| `0x087fbbbc` | Read into represented signed 32-bit cached destination | Load width and conversion details |
| `0x60` | Assignment value `0x20` | Store width and destination conversion |
| `0xa9` | Read into a saved 32-bit container | Load width and conversion details |
| `0x3a` | Assignment expression derived from character-converted adjusted seed, multiplied by eight, plus decimal 48 | Store width and exact signed-character/conversion behavior |
| `0x67` | Assignment operand narrowed to eight bits from saved `0xa9` result; later read three times | Store/load widths and declaration-dependent conversions |
| `0x21` | Assignment from a fresh evaluation of global `0x67` | Source load width, destination store width, and assignment conversion |

In particular, “eight-bit assignment operand” does not mean “byte store.” The direct assignment from global `0x67` to global `0x21` does not establish a byte-to-byte copy.

### Final saved-state dataflow and global rereads

After publication, the global associated with `0xa9` is read into a saved 32-bit container. A computed word read at four times the payload root plus `0x74` follows. Only then does the assignment to global `0x3a` occur.

Words are next saved from final computed base plus `0x14` and publication base plus four. Computed byte stores affect final computed base plus `0x0d` and publication base plus eight, `0x0d`, and nine. The offset-eight byte is `0x6c`; the other values come from the cached bases’ low bytes. Final computed base plus `0x54` receives that base’s numeric value.

The saved `0xa9` result supplies an eight-bit-narrowed assignment operand to global `0x67`. A computed word read at final computed base plus `0x44` intervenes before a fresh read of global `0x67` supplies the assignment to global `0x21`.

Further mutations precede the remaining two reads of global `0x67`:

- The offset-`0x44` word contributes a byte at publication base plus `0x10` and a word at cached destination plus `0x54`.
- A signed-presented right-shift result contributes a byte at final computed base plus one. Its count is the publication base’s low eight bits.
- Cached destination plus `0x54` is overwritten with the publication base.
- A word read at publication base plus `0x40` is saved; cached destination plus `0x74` then receives the previously saved publication offset-four word; publication base plus `0x10` receives the saved offset-`0x40` word.
- Cached destination plus `0x44` receives the final computed base.

A fresh global `0x67` evaluation supplies an explicit byte store at publication base plus nine. Its result is converted as required by that byte destination; the global load itself has no established byte width.

Next, final computed base plus nine receives the publication base’s low byte, and publication base plus `0x44` receives the saved 32-bit `0xa9` result. A word read at publication base plus `0x54` establishes the **late destination**. Another fresh global `0x67` evaluation supplies another byte store at publication base plus nine.

Intervening computed writes may change storage backing global `0x67`. These fresh evaluations must not be replaced by the initially assigned operand. Conversely, using the saved `0xa9` result is not a reread of that global.

### Terminal state transfer

The computed word saved immediately after the `0xa9` read supplies low-byte stores at late destination plus `0x0d` and final computed base plus `0x11`. Between them, the saved final-base offset-`0x14` word is restored at final computed base plus `0x54`, and a word is read at publication base plus `0x14`.

Publication base plus nine and `0x44` subsequently receive the late destination’s low byte and full word.

A word read at final computed base plus four establishes the **terminal root**. An explicit halfword `0x65` is stored at twice that root before a word is read at terminal root plus `0x64`.

Late destination plus `0x11` receives the saved publication offset-`0x14` word’s low byte; its offset `0x54` receives word decimal 100.

A word read at terminal root plus `0x74` precedes a word read at final computed base plus `0x64`. Final stores write the terminal root’s low byte at final computed base plus nine, the terminal offset-`0x64` word at the latter loaded address plus `0x54`, and the latter loaded address at twice the terminal offset-`0x64` word.

The terminal invocation receives:

1. `0x72`.
2. The word loaded at terminal root plus `0x64`.
3. The earlier saved final-base offset-`0x14` word.
4. The word loaded at terminal root plus `0x74`.

## Side effects

Observable effects include dependency invocations, mixed-width computed-address accesses, named-global evaluations and assignments, repeated writes, and reads affected by preceding mutations.

No transaction, rollback, synchronization, or failure cleanup is represented. Failure after earlier writes has no established undo guarantee.

Purity, idempotence, reentrancy, and thread safety are not established. No direct allocation or release primitive is identified. Dependencies may allocate, retain, transfer, or release resources; their ownership behavior is **documented_only**.

Storage must remain valid through its last reached access. Storing an address-like number does not establish ownership transfer.

## Dependencies

Only the subject function has a supplied resolved opaque identity. The following are local opaque references, not published identity assignments:

| Opaque ID | Scope | Established interface |
|---|---|---|
| F-opaque-001 | First indirect invocation | Three represented arguments: both inputs, then first input shifted left six |
| F-opaque-002 | Remaining pre-update sites | Site family; no common destination or signature asserted |
| F-opaque-003 | Terminal invocation | Four represented words specified above |

For each unresolved dependency, calling convention, global preservation, memory effects, ownership, failure behavior, and normal return remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Forwarding:** Inputs `3` and `0x11223344` produce first-invocation arguments `3`, `0x11223344`, and `192`, assuming the stated arithmetic model.
- **Truncation:** Word `0x01000001` shifted left eight contributes `0x00000100`.
- **Established byte extension:** An explicitly unsigned computed-address byte read of `0xfe` contributes word 254.
- **Unresolved global conversion:** If the `0x05` global evaluation converts to `0xfffffffe`, that saved converted value supplies the downstream base. The contract must not replace it with 254 merely because the address label is small.
- **Assignment width:** An operand narrowed to `0x34` for global `0x01` does not establish that only one byte of backing storage changes.
- **Compact range:** Source low seven bits of 127 produce compact value 508 and doubled compact base 1016.
- **Repeated early stores:** A final high word ending in `0x5a` produces ordered bytes `0x5a`, then zero, at shifted base plus nine.
- **Caching:** If the global `0x60` assignment changes storage backing the publication-destination global, publication still uses the previously saved destination.
- **Fresh global evaluation:** If intervening mutations cause a later `0x67` evaluation to convert to a value whose low byte is `0x34`, the corresponding computed byte store uses `0x34`, not the earlier assignment operand.
- **Intermediate visibility:** Publication offset `0x20` receives all four represented word writes, not merely the final `0x20`.
- **Invalid access:** An inaccessible reached address has no established explicit error result or rollback guarantee.

## Uncertainties

The following remain **documented_only**:

- Application purpose, valid input domain, and entry-state requirements.
- Dependency identities, signatures, full site interfaces, and effects.
- Scalar versus multiple-register interpretation of 64-bit results.
- Every named global’s declaration, storage width, signedness, and declaration-dependent conversion.
- Address-space validity, alignment, byte order, aliases, lifetimes, and ownership.
- Signed arithmetic, oversized shifts, and executable address wrapping.
- Exact publication repetition multiplicity as an acceptance parameter.
- Evaluation order of multiple reads within one expression.
- Failure propagation, nonreturn, and terminal transfer semantics.
- Fidelity of the representation to executable behavior.

Possible formatting or linking intent is inference only.

## Evidence

The evidence is the supplied static function representation and its one-entry opaque identity map. Prior prose, comments, and reviewer feedback are not independent behavioral evidence.

Explicit computed-address dereferences support the stated byte, halfword, and word widths. Explicit conversions and saved-container types support converted-value widths. They do not supply the absent declarations of named globals.

Static evidence supports the invocation sequence, arithmetic relationships, access ordering, cached publication destination, fresh global evaluations, saved-value reuse, and terminal arguments described above.

No dependency implementation, independent executable inspection, platform memory model, or runtime observation is available. No runtime tests have been performed.
