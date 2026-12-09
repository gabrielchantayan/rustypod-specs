<!-- Trusted provenance: F-386fbaafe437; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-386fbaafe437

## Purpose

F-386fbaafe437 invokes a long, ordered chain of indirect dependencies, transforms dependency-produced values, and then performs an extensive sequence of computed-address and fixed-address memory accesses. It finishes with an unresolved indirect transfer represented as a four-argument invocation.

No application-level purpose is established. Recurring offsets do not establish an object type, and character-like constants do not establish text generation or encoding.

This contract distinguishes:

- **Established static evidence:** represented accesses, transformations, data dependencies, and relative ordering.
- **Conditional conclusions:** consequences under explicitly stated arithmetic and memory assumptions.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** unresolved behavior that must not be supplied by assumption.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established consumption |
|---|---:|---|
| First argument | 32 bits | No explicit body-level read. |
| Second argument | 32 bits | No explicit body-level read. |
| Third argument | Signed 32 bits | Passed to an early dependency after a left shift by 14 positions. |

The first two arguments are not established to be observationally irrelevant: incompletely specified indirect dependencies may consume incoming machine state not expressed as displayed arguments.

There is no local validation of the third argument before shifting. Its domain meaning, permitted sign, and overflow requirements are **documented_only**.

### Implicit inputs

Behavior additionally depends on:

- An incoming control-link value determining the first indirect target.
- Primary and secondary machine-state outputs from dependencies.
- Fixed-global values loaded during execution.
- Bytes and words loaded through computed addresses.
- An unresolved final transfer target.

The explicit arguments alone are insufficient to determine the memory trace.

### Outputs and completion

There is no represented explicit return value. Outputs are dependency invocations, memory mutations, and any additional effects of dependencies.

The final invocation receives, in order:

1. The constant `0x72`.
2. A word loaded late from offset `0x64` of a computed base.
3. A word saved earlier from offset `0x14` of another computed base.
4. A later word loaded from offset `0x74` of the base used for the second argument.

The representation returns after this invocation. Whether the actual final transfer returns, and whether ordinary completion is possible, remain **documented_only**.

### Preconditions

Successful progression requires executable indirect targets, compatible calling conventions, and permission for every reached access at its represented width. Computed addresses and low fixed addresses must be mapped appropriately. Alignment restrictions must either be satisfied or supported by the execution environment.

There are no represented bounds checks, null checks, error returns, or recovery branches enforcing these conditions.

## Behavior

### Indirect-dependency phase

The initial target is the incoming control-link value plus `0xFFE`. Subsequent targets are generally formed from embedded control-location values plus the same displacement.

Invocations occur in a long straight-line sequence. Distinct invocation sites are not established to share an implementation. A displayed invocation without arguments is not proof of a zero-input machine interface.

The chain consumes and forwards:

- Primary 32-bit results.
- Low and high 32-bit portions of represented 64-bit results.
- Secondary machine-state outputs whose complete signatures are unavailable.
- Saved results retained across intervening invocations.
- Literal zeros, shifted and masked fields, and repeated copies of transformed values.

An unused primary result does not make an invocation dispensable. Dependencies may modify globals, memory, registers, devices, or control flow. Their preservation, allocation, release, and ownership behavior are not established.

### Arithmetic and field interpretation

Most represented arithmetic is 32-bit. Some extraction explicitly operates on a 64-bit result before narrowing.

Transformations include left shifts, unsigned right shifts, masks, multiplication by powers of two, and subtraction of `0x96` before scaling. Left-shift amounts extend through 31 positions. Masks select fields of widths including 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, and 24 bits.

A 64-bit right shift by 34, 36, or 44 followed by 32-bit narrowing extracts the upper word shifted right by 2, 4, or 12 respectively. These operations must not be interpreted as oversized 32-bit shifts.

Established unsigned field bounds include:

| Transformation | Maximum result |
|---|---:|
| Low 24 bits, then left shift by 6 | `0x3FFFFFC0` |
| Low 22 bits, then left shift by 8 | `0x3FFFFF00` |
| Low 19 bits, then left shift by 2 | `0x001FFFFC` |

Order matters. Shifting before masking can impose additional zero bits; repeated 32-bit shifts cannot be replaced with unlimited-precision arithmetic. Under truncating 32-bit semantics, left shifting by 31 and subsequently by 30 yields zero. Explicitly zeroed unsigned values also remain zero through subsequent local shifts. Neither conclusion removes intervening dependency effects.

The actual execution semantics of signed overflow, signed left shifts, high-bit-set signed conversions, and address wraparound remain **documented_only**. Conclusions below that use ordinary 32-bit address arithmetic are expressly conditional.

### Opening memory accesses

The following descriptive names identify values, not objects or allocations:

- **Base A:** a saved dependency low word shifted left by 25.
- **Base B:** another saved dependency result multiplied by `0x02000000`.
- **Small field:** a result shifted left by 8, masked to 15 bits, then shifted right by 6.
- **Small base:** twice the small field.

The small field ranges from 0 through 508 in multiples of 4. Small base therefore ranges from 0 through 1016 in multiples of 8.

Before the opening zero/readback sequence, the function stores a word at the final dependency result’s high-word-derived base plus `0x14`; writes a byte at base A plus `0x09`; stores a word through an address formed from the final low word multiplied by 256 plus `0x54`; and overwrites the byte at base A plus `0x09`. The two byte values are respectively the low byte of the final high word and the low byte of base A.

The critical zero/readback schedule is:

| Relative position | Observable access |
|---:|---|
| 1 | Write a zero word at base B plus `0x14`. |
| 2 | Read a byte at base B plus `0x05`. |
| 3 | Write a zero word at small base plus `0x14`. |
| 4 | Write the zero-extended byte from position 2 as a word at base B plus `0x34`. |
| 5 | Read a word at base B plus `0x14` and retain it. |
| 6 | Write a second zero word at small base plus `0x14`. |
| 7 | Write the retained word’s low byte twice at small base plus `0x15`. |

The readback precedes the second small-base zero store.

Under ordinary byte-addressed memory and 32-bit address arithmetic, with no external mutation or read-triggered effects, the retained word is **zero**:

- The base B plus `0x34` word is separated from the readback word by `0x20` bytes and cannot overlap it, including under modular 32-bit addressing.
- Both base B plus `0x14` and small base plus `0x14` are congruent to 4 modulo 8. Their four-byte ranges can overlap only by coinciding; the small-base store also writes zero.
- Other preceding computed stores occur before the explicit zeroing.

Thus, these intervening stores do not justify an unconstrained readback. Device behavior, read side effects, or asynchronous writers could change this conclusion, but those are separate environmental unknowns.

The retained value is a saved word, not a later reread. Subsequent byte stores can change memory without changing that saved value.

### Fixed-global schedule and intervening computed updates

After the duplicate small-base byte writes, the function reads the global at address `0x05`. Its read width is not reliably established; the resulting value is used as a 32-bit base. This read occurs **before** the byte write to fixed address `0x01`, which receives the low byte of small base.

Computed writes then update fields at the global-derived base plus `0x15` and base B plus `0x11`. A word is written at the retained readback value plus `0x54`. Under the ordinary-memory conditions above, this is a fixed-address write to `0x54`. Its value is a separately saved shifted dependency result. A subsequent byte write clears base B plus `0x11`.

A word at the global-derived base plus `0x54` is loaded and saved before that field is overwritten with the retained opening readback value. Intervening computed accesses can alias global storage; the global-derived load is not an entry-state snapshot.

The saved word drives later self-referential and scaled writes. Updates include:

- Destinations obtained from words at offset `0x74`.
- Repeated writes at offsets `0x24` and `0x09`.
- Successive word values at small base plus `0x14`.
- A later explicit word write to fixed address `0x54`, containing twice the saved word.
- Two further writes of the saved word at small base plus `0x14`, followed by duplicate byte writes at small base plus `0x15`.
- A byte write to fixed address `0x15`, containing the low byte of small base.

The fixed `0x54` write therefore precedes the fixed `0x15` byte write, with computed stores between them.

Further updates use two-, four-, and eight-times-scaled saved values. Byte reads at offset `0x05` are zero-extended and can become address components for word reads at offset `0x74`. Two reads of the same computed byte field are represented at different points; intervening stores have no established non-aliasing guarantee.

### Constant writes and repeated stores

Let **adjusted value** denote four times the saved global-derived word, minus `0x96`, and **peer base** denote four times that adjusted value.

A later loaded link value determines destinations receiving `0x3A` as:

- One byte at four times the link value.
- One halfword at eight times the link value.
- One word at four times the link value plus `0x20`.

At peer base plus `0x20`, successive word writes contain `0x20`, `0x2F`, a zero-extended byte read from peer base plus `0x04`, and `0x20` again. The byte read occurs after the first two writes and before the last two. Other overlapping destination relationships are not excluded.

The function next loads and saves a word from a fixed global to obtain **saved global base**. This load precedes the word write of `0x20` to fixed address `0x60`. Even if the write or later computed stores overlap the global’s storage, the retained base is not implicitly reloaded.

A long, finite sequence then repeats four related effects in order:

- A word write at a scaled destination plus `0x54`.
- A byte write at saved global base plus `0x19`, containing the low byte of peer base.
- A byte write at peer base plus `0x11`, containing the low byte of saved global base.
- A word write at saved global base plus `0x34`.

The first occurrence uses eight times the original saved word for its scaled destination and final word value. Later occurrences use eight times the adjusted value. The word at the scaled destination plus `0x54` receives four times the loaded link value.

There is no represented loop condition, traversal test, or dependency invocation within this repeated-store region. Repetitions are distinct represented accesses, not one assignment. Their exact count is **documented_only** in this contract.

### Final region and fresh global reads

After the repeated stores, a word is read from fixed address `0xA9`. Another computed word is loaded before the byte write to fixed address `0x3A`. That byte contains eight times the adjusted value plus `0x30`, reduced to eight bits.

For this region, **node base** denotes twice the earlier loaded link value. Words from node base plus `0x14` and peer base plus `0x04` are saved before subsequent mutations.

The region writes `0x6C` at peer base plus `0x08`, copies saved low bytes into several fields, and writes node base into node base plus `0x54`.

The fixed `0x67` schedule is material:

1. A byte is written to `0x67`, using the low byte of the saved word from `0xA9`.
2. A word is read from node base plus `0x44`.
3. The byte at `0x67` is read to supply the byte write at fixed `0x21`.
4. After multiple computed accesses, `0x67` is read again to supply a byte store at peer base plus `0x09`.
5. After further computed stores and a word read at peer base plus `0x54`, `0x67` is read separately once more to supply another byte store at peer base plus `0x09`.

These are three reads of `0x67`, not three uses of one saved byte. The intervening computed accesses can overlap `0x67`; equality among the values is not guaranteed.

Other final effects include:

- Overwriting saved global base plus `0x54` first with the loaded node-field word and later with peer base.
- Copying a word from peer base plus `0x40` to peer base plus `0x10`.
- Writing the saved peer field into saved global base plus `0x74`.
- Overwriting word and byte fields at offsets `0x09`, `0x0D`, `0x11`, `0x44`, and `0x54`.
- Writing halfword `0x65` through twice a newly loaded address.
- Writing word value 100 at a computed base plus `0x54`.
- Loading words at offsets `0x64` and `0x74` for the final transfer.
- Performing a final word store through twice the loaded `0x64` value before that transfer.

One byte store uses a signed right shift with a count taken from peer base’s low eight bits. Counts may exceed 31; no count-masking or oversized-shift rule is established.

## Side effects

### Layout and widths

No complete structure layout, allocation boundary, or buffer capacity is known.

| Width | Established access relationships |
|---|---|
| 8 bits | Computed offsets including `0x01`, `0x04`, `0x05`, `0x08`, `0x09`, `0x0D`, `0x10`, `0x11`, `0x15`, `0x19`; fixed-byte locations |
| 16 bits | Scaled destinations receiving `0x3A` and `0x65` |
| 32 bits | Computed offsets including `0x04`, `0x10`, `0x14`, `0x20`, `0x24`, `0x34`, `0x40`, `0x44`, `0x54`, `0x64`, `0x74`; fixed-word locations |

Byte-to-unsigned-word conversions zero-extend. Byte stores retain only eight bits. Endianness is unresolved.

Fixed effects include byte writes at `0x01`, `0x15`, `0x21`, `0x3A`, and `0x67`; word writes at `0x54` and `0x60`; the word read at unaligned address `0xA9`; and the width-unresolved global read at `0x05`.

### Ownership and failures

No direct allocation or release is identified. Dependency-produced address ownership and lifetime are **documented_only**.

There is no represented rollback, cleanup, error status, or atomic transaction. Failure or nonreturn can follow partial side effects. Thread safety, reentrancy, access atomicity, and asynchronous observation guarantees are not established.

## Dependencies

Only F-386fbaafe437 has a verified opaque identity in the supplied mapping.

| Documentary opaque ID | Role | Limitation |
|---|---|---|
| F-U001 | Initial control-link-relative dependency | Target and signature unresolved |
| F-U002 | Reference grouping for subsequent indirect sites | Not one verified shared function |
| F-U003 | Final unresolved transfer | Target provenance and returning behavior unresolved |

F-U002 encompasses different displayed argument counts and result uses. Complete call-site signatures, register effects, memory effects, preservation rules, ownership transfers, and error conventions remain **documented_only**.

## Acceptance examples

These examples are conditional static consequences, not executed tests.

1. **Third input:** If the third argument is 1 and the relevant invocation is reached, its displayed fourth argument is `0x00004000`.

2. **Unsigned boundary:** An all-ones low word masked to 24 bits and shifted left by 6 produces `0x3FFFFFC0`.

3. **Small-base boundary:** An all-ones field-producing result yields small field 508 and small base 1016, not 511 and 1022.

4. **Opening readback:** With ordinary 32-bit byte-addressed memory, no external mutation, and no device/read side effects, the opening readback is zero. Its access follows the first small-base zero store and base B plus `0x34` store, but precedes the second small-base zero store. Small-base coincidence does not permit a nonzero result because that store also writes zero.

5. **Fixed-global order:** Reaching the opening fixed-global sequence requires the `0x05` read before the `0x01` byte write. The later explicit `0x54` word write precedes the `0x15` byte write; intervening computed stores remain part of the trace.

6. **Saved global base:** If a subsequent store overlaps the fixed global supplying saved global base, the repeated region still uses the retained base rather than automatically reloading that global.

7. **Fresh `0x67` values:** If an intervening computed write changes `0x67`, the next represented read uses the changed byte. The byte copied to `0x21` need not equal either later byte stored at peer base plus `0x09`.

8. **Overwrites:** Where individual accesses are observable, the four successive word writes at peer base plus `0x20` remain distinct events despite ending with `0x20`.

9. **Partial progress:** A dependency that does not return prevents later accesses from being reached; no undo of earlier effects is represented.

10. **Final transfer:** If all preceding operations complete, F-U003 receives `0x72` followed by the three retained or loaded words specified in the interface. Normal return from that transfer is followed by represented return from F-386fbaafe437.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and field semantics.
- Complete dependency identities and machine interfaces.
- Indirect observation of incoming arguments.
- Signed-overflow, address-width, wraparound, and oversized-shift semantics.
- Endianness, alignment handling, and validity of low-address mappings.
- Width of the fixed-global read at `0x05`.
- Device-memory behavior, read-triggered effects, and asynchronous mutation.
- Allocation boundaries, general aliasing relationships, and ownership.
- Exact count of accesses in the repeated-store region.
- Final target provenance, actual transfer form, and dependency-driven failures.

The ordinary-memory zero-readback conclusion is not uncertain because of the intervening computed stores. Environmental behavior outside that model is a separate unresolved condition.

**Inferred intent:** reciprocal-looking writes may update linked state, and character-like constants may participate in encoded output. Neither interpretation is an established requirement.

## Evidence

This contract uses only the supplied static source representation. Comments and prior prose are not independent authority. No dependency bodies, execution traces, implementation tools, or runtime tests were available.

Static evidence establishes the access widths and ordering described above, including the opening readback between the two small-base zero stores, the fixed-global schedule, and the separate reads of `0x67`.

Arithmetic bounds and the zero-readback conclusion follow from the displayed operations under the stated width and ordinary-memory assumptions. Unknown dependency semantics and execution-environment behavior are retained explicitly rather than replaced with guessed high-level behavior.
