<!-- Trusted provenance: F-4ff785db4cda; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4ff785db4cda

## Purpose

F-4ff785db4cda validates a request, initializes a selected descriptor, optionally invokes a payload-processing dependency, and conditionally processes subsequent descriptors in a reduced-extent chain.

Image upload and reduced-resolution generation are **inferred intent**. The established behavior consists of validation, ordered dependency calls, context and descriptor reads, one conditional context-byte write, and format-dependent sample processing.

This contract describes static evidence only. It does not establish dependency internals, successful allocation, averaging behavior, ownership transfer, or preservation of global state.

## Interface

### Inputs

The interface has ten positional inputs and no explicit return value. Scalars and addresses in the supplied representation are 32 bits.

| Position | Name | Representation and use |
|---|---|---|
| 1 | Context | Address used in dependency calls and context-relative accesses. |
| 2 | Target | 32-bit token; must equal `0x0DE1`. |
| 3 | Level | Unsigned 32-bit index; must be less than 12. |
| 4 | Primary format | Opaque 32-bit token converted by F-c2d002d7d74c. |
| 5 | Width argument | Address-shaped 32-bit value used as a dimension-like scalar, including a signed nonnegativity test. Not directly dereferenced. |
| 6 | Height argument | Signed 32-bit dimension-like scalar. |
| 7 | Reserved | 32-bit value; must be zero. |
| 8 | Secondary format | Opaque 32-bit token independently converted by F-c2d002d7d74c. |
| 9 | Representation | Address-sized opaque value passed unchanged to F-3fd89e053ff6 and used in optional-transfer preparation. Not directly dereferenced. |
| 10 | Payload | Address-sized value; zero skips the optional payload operation. |

Both dimension arguments must have their sign bit clear and independently receive a nonzero result from F-0a4d875268a5. Zero is not directly rejected; its acceptance depends on that dependency.

### Outputs and storage requirements

There is no explicit success result. Observable outcomes include error-reporting calls, dependency effects, the indexed context-byte write, and generated-buffer stores.

All context, descriptor, and sample addresses reached on the selected path must designate suitably accessible storage. No direct null, capacity, alignment, or overlap validation is visible.

### Descriptor and context layout

Descriptors have a 20-byte stride.

| Descriptor offset | Visible interpretation |
|---|---|
| 0 | 32-bit buffer address |
| 4 | 32-bit horizontal exponent field |
| 8 | 32-bit vertical exponent field |
| 12 | Field whose low byte is interpreted as a signed format selector |
| 16 | Not directly interpreted |

Only the low eight bits of each exponent field participate in extent construction.

Relevant context accesses are:

| Context offset | Access |
|---|---|
| `0x24C` | 32-bit index read for the level-zero format-byte write |
| `0x90A` | One-byte generation-enable read |
| `0x910` | 32-bit read during optional payload preparation |
| `0x985 + 36 × index` | One-byte write after successful level-zero initialization |
| Global-supplied offset | A 32-bit read before initial descriptor initialization |

These offsets do not establish a complete context structure.

## Behavior

### Validation, precedence, and error selection

If the target differs from `0x0DE1`, or the unsigned level is at least 12, the function calls F-375c8199e7c2 with the context and `0x500`, then returns. Neither format conversion occurs.

Otherwise, the primary format is converted first and the secondary format second by F-c2d002d7d74c. Both calls occur before either result is rejected. If either signed 32-bit result is −1, the error is `0x500`. Other conversion results are not explicitly rejected at this stage.

The next gate requires:

- Reserved equals zero.
- Width and height are nonnegative as signed 32-bit values.
- The width-check call to F-0a4d875268a5 returns nonzero.
- The height-check call to F-0a4d875268a5 returns nonzero.

A failing scalar condition prevents both dimension-check calls. Width is checked before height; a zero width-check result prevents the height-check call.

The error value for this gate, **E-dimensions**, is read from a global source before the scalar conditions and reloaded after each dimension-check call that executes. A failing dependency check therefore uses the post-call load, not necessarily the original value.

F-3fd89e053ff6 next receives the two converted formats and the representation input. Its represented 64-bit result contains a low 32-bit success indicator and a high 32-bit selector. A global-sourced value, **E-representation**, is loaded after the call. A zero low half reports that error and stops; a nonzero low half permits descriptor acquisition using the high half.

F-1411dcc31aed receives the context and selector. The selected descriptor is its returned table address plus 20 times the requested level. There is no visible null check.

Before initializing that descriptor, the function reads a global offset and performs a 32-bit read at context plus that offset. The loaded value does not control a later visible decision, but the access precedes initialization.

F-97c64eb78487 receives the selected descriptor address, original width and height arguments, and converted primary format. After this call, the function loads another global-sourced value, **E-initialization**. A zero initialization result reports that error; a nonzero result continues.

Every visible rejection path that returns normally makes one F-375c8199e7c2 call. The three named global error values have unknown numeric values and are not established to be numerically distinct. No rollback is visible.

### Successful initialization and optional payload handling

For level zero only, successful initialization is followed by:

1. Reading the 32-bit index at context offset `0x24C`.
2. Computing context plus `0x985 + 36 × index`.
3. Writing the low eight bits of the converted primary format there.

No index bounds or sign check is visible.

If the payload is nonzero, F-88c9f3519397 is called with the converted primary format. After it returns, the selected descriptor’s buffer address is read, followed by the context field at `0x910`. Additional temporary preparation includes dimensions, the representation input, the converted primary format, zero values, and a value of one.

F-bc50f39e8b7e is then called with three explicit arguments: payload, original width, and original height. The prepared values do not establish additional explicit arguments or an independently verified extended interface. The call has no checked result.

For a nonzero requested level, execution returns after this optional operation. It does not inspect the generation-enable byte.

### Generation gate and counts

For level zero, the context byte at `0x90A` is read after optional payload handling. Zero returns; any nonzero value enables generation. A payload dependency’s change to this byte can therefore affect the branch.

F-1411dcc31aed is called again. No explicit arguments are shown for this invocation. Its returned table address becomes the generation table base; identity with the first table is not established.

The base descriptor’s horizontal exponent is read and used to construct a shifted 32-bit extent passed to F-4e8f26adb996. Its unsigned 32-bit result is designated H. Only after that call does the function read the vertical exponent and obtain V through another call to the same dependency. Changes made by the first call can therefore affect the subsequent descriptor read.

H and V are retained generation counts. Their mathematical relationship to their inputs is unknown.

### Generated-level sequence

Destination indices begin at 1; the immediately preceding descriptor supplies each level’s source.

| Phase | Destination indices | Extents requested from F-97c64eb78487 |
|---|---|---|
| Both axes | 1 through min(H, V) | Both source extents halved |
| Vertical only | Remaining indices through V when V > H | Horizontal unchanged; vertical halved |
| Horizontal only | Remaining indices through H when H > V | Horizontal halved; vertical unchanged |

Requested extents are reconstructed from the source descriptor’s exponent fields. The initialization format argument is the signed interpretation of its format byte.

Generated-level initialization results are ignored. A zero result does not report E-initialization or stop processing. The function proceeds to read the destination exponent fields and then dispatch on the source format byte. Thus, the dispatch reads the format after initialization rather than necessarily using the earlier format argument unchanged.

There is no explicit 12-level generation cap. The input-level restriction does not bound H or V.

### Per-level snapshots and access order

After each generated initialization, the destination horizontal exponent and then vertical exponent are read to obtain destination width W and height T. These extents are retained throughout that level’s sample loops.

Each supported processing branch also reads the source and destination buffer addresses **once before its loops** and retains them across all sample-processing calls. The address-read order is:

| Phase and format | Buffer-address read order |
|---|---|
| Both axes, format 0 or 1 | Destination, then source |
| Both axes, format 2, 5, 6, or 7 | Source, then destination |
| Vertical only, format 0 or 1 | Source, then destination |
| Vertical only, format 2, 5, 6, or 7 | Destination, then source |
| Horizontal only, every supported format | Source, then destination |

Changing descriptor buffer-address or exponent fields during a decode, combination, or encoding call does **not** redirect subsequent accesses or resize the loops for the current level. The selected processing branch likewise remains selected.

This snapshot rule does not freeze buffer contents. Later sample reads can observe content changes made through aliases or dependencies. Subsequent levels perform fresh descriptor reads and can observe descriptor mutations made during earlier levels. The generation table base and H/V counts remain retained.

Formats without a processing branch still incur generated initialization, destination exponent reads, and source-format dispatch, but do not perform these branch-specific buffer-address reads.

### Sample traversal and addressing

Supported branches traverse ascending rows, then ascending columns. For destination column x and row y, the destination sample index is yW + x.

Source sample indices are:

| Phase | Indices, in processing order |
|---|---|
| Both axes | 4Wy + 2x; 4Wy + 2x + 1; 2W(2y + 1) + 2x; 2W(2y + 1) + 2x + 1 |
| Vertical only | 2Wy + x; W(2y + 1) + x |
| Horizontal only | 2Wy + 2x; 2Wy + 2x + 1 |

One-byte formats use these as byte offsets. Two-byte formats multiply them by two.

These calculations use retained destination width W, not a separately validated source stride. Source dimensions, source capacity, and consistency between descriptors are not checked.

Both-axis reads or decode calls occur upper-left, upper-right, lower-left, then lower-right. One-axis processing uses top-before-bottom or left-before-right order. Combination follows preparation of the inputs, followed by any encoding call and the destination store. For decoded formats, later source reads occur after earlier decode calls, so earlier calls can affect later source contents.

### Format-dependent processing

Temporary byte offsets below are offsets from the pointer supplied to a dependency, not numeric bit positions. Channel meanings are unknown.

| Format | Input preparation | Destination processing |
|---|---|---|
| 0 | One-byte samples; phase-specific preparation described below | Store combined-output byte at offset 3 |
| 1 | One-byte samples; phase-specific preparation described below | Store combined-output byte at offset 0 |
| 2 | Read each 16-bit sample and pass it with a temporary-output address to F-f339059eb412 | Store a 16-bit numeric value with combined-output byte 0 in bits 0–7 and byte 3 in bits 8–15 |
| 5 | Decode each 16-bit sample through F-f8f71a41aea5 | Encode combined temporary through F-6b28779cd5df; store its 16-bit result |
| 6 | Decode each 16-bit sample through F-231b16b6ddfa | Encode through F-65630a061053; store its 16-bit result |
| 7 | Decode each 16-bit sample through F-76da787533d2 | Encode through F-b2ea4f0ce539; store its 16-bit result |

For **both-axis and vertical-only** processing, format 0 places each sample directly at temporary memory offset 3 and sets offsets 0–2 to `0xFF`. Format 1 places each sample at offset 0 and sets offsets 1–3 to `0xFF`.

For **horizontal-only** processing, the two inputs are constructed differently:

- Format 0’s first input is a 32-bit numeric value with the first sample in bits 24–31 and all lower 24 bits set. Its second input places the second sample directly at memory offset 3 and sets offsets 0–2 to `0xFF`.
- Format 1’s first input is a 32-bit numeric value with the first sample in bits 0–7 and all upper 24 bits set. Its second input places the second sample directly at memory offset 0 and sets offsets 1–3 to `0xFF`.

The first horizontal-only input’s in-memory sample position depends on endianness. It is not established to match the second input’s direct byte placement.

Both-axis processing prepares four temporaries but calls F-948d9970c429 with an output pointer and only three explicit input pointers. Availability of the fourth temporary to that dependency is unresolved. Four-sample averaging is not an established behavior.

One-axis processing calls F-6791937fd22b with an output pointer and two input pointers. Its arithmetic and rounding are unknown.

Formats 3, 4, and other unmatched signed-byte values perform no direct sample processing. They do not imply copied, cleared, or otherwise valid destination contents.

### Arithmetic and execution boundaries

Extent construction uses a 32-bit left shift of one by the low eight bits of an exponent field. Halving is an unsigned right shift.

Counts 0–31 have ordinary 32-bit bit-vector results; exponent 31 yields `0x80000000`. Counts 32–255 remain unresolved without target shift semantics. An eight-bit mask does not establish a five-bit shift-count mask.

Descriptor indexing, context indexing, sample-offset arithmetic, and loop counters use 32-bit quantities without visible overflow protection. Safe execution requires representable accessible addresses, sufficient descriptor and buffer capacity, and valid alignment for reached accesses.

Generation loops use inclusive unsigned bounds. A count of `0xFFFFFFFF` introduces increment wraparound and potentially nonterminating traversal; termination is not guaranteed for that case.

## Side effects

Direct effects include:

- Ordered context, descriptor, and sample reads.
- The indexed context-byte write after successful level-zero initialization.
- Generated sample stores for formats 0, 1, 2, 5, 6, and 7.
- All listed dependency calls.

No direct allocation, deallocation, or persistent pointer assignment is visible. This does not establish that dependencies neither retain nor release memory.

No source/destination non-overlap check exists. Earlier stores can affect later reads when buffers alias. Cached addresses remain fixed within a level, while contents accessed through them remain mutable.

Failure can leave partial state. Initial descriptor initialization may mutate storage before returning zero; no undo follows. Generated initialization failure is ignored and may lead to invalid accesses unless it leaves usable storage and fields.

## Dependencies

| Opaque ID | Established role |
|---|---|
| F-c2d002d7d74c | Converts format tokens; −1 is rejected |
| F-0a4d875268a5 | Checks dimension-like arguments; zero is rejected |
| F-3fd89e053ff6 | Supplies represented 64-bit success/selector result |
| F-1411dcc31aed | Supplies descriptor-table addresses |
| F-97c64eb78487 | Initializes selected and generated descriptors |
| F-88c9f3519397 | Called before optional payload preparation |
| F-bc50f39e8b7e | Optional payload operation |
| F-4e8f26adb996 | Produces retained generation counts |
| F-948d9970c429 | Both-axis combination; three explicit input pointers |
| F-6791937fd22b | One-axis combination; two explicit input pointers |
| F-f339059eb412 | Format-2 decoding |
| F-f8f71a41aea5 / F-6b28779cd5df | Format-5 decoding / encoding |
| F-231b16b6ddfa / F-65630a061053 | Format-6 decoding / encoding |
| F-76da787533d2 / F-b2ea4f0ce539 | Format-7 decoding / encoding |
| F-375c8199e7c2 | Error reporting with context and selected error value |

These roles establish neither purity nor ownership, allocation, release, retention, or global-preservation guarantees.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Outer rejection:** An invalid target or level `0xFFFFFFFF` produces the `0x500` error call without format conversions.

2. **Conversion precedence:** Even if primary conversion returns −1, secondary conversion occurs before rejection.

3. **Dimension short-circuit:** A nonzero reserved input prevents both dimension-check calls. A zero width-check result prevents the height check and selects the error token reloaded after the width call.

4. **Representation failure:** A zero low half from F-3fd89e053ff6 reports E-representation without table acquisition.

5. **Nonzero level:** Successful level 2 initialization performs no indexed context-byte write and no generation. A nonzero payload still invokes the optional operation.

6. **Generation flag timing:** If optional payload processing changes the level-zero generation flag, the subsequent gate reads the changed byte.

7. **Phase boundaries:** H = 1 and V = 3 produce one both-axis level followed by two vertical-only levels. H = 3 and V = 1 instead produce two horizontal-only continuation levels, subject to valid storage and normal completion of dependencies.

8. **Ignored generated failure:** A zero generated initialization result does not itself report E-initialization. Processing continues if subsequent accesses remain valid.

9. **Unsupported format:** Source format 3 still causes generated initialization and destination extent reads, but no branch-specific buffer-address reads, sample reads, combination calls, or sample stores.

10. **Horizontal numeric construction:** For first sample `0x12`, format 0 constructs numeric value `0x12FFFFFF`; format 1 constructs `0xFFFFFF12`. Under little-endian storage their sample bytes occupy offsets 3 and 0 respectively; under big-endian storage they occupy offsets 0 and 3. Neither platform choice is established here.

11. **Current-level snapshots:** If a sample-processing dependency changes descriptor buffer fields and exponents, subsequent current-level accesses still use the previously captured addresses and W/T. Later levels can observe the changed fields.

12. **Format-2 packing:** Combined-output bytes 0 and 3 equal to `0x12` and `0xAB` produce stored numeric value `0xAB12`. Its memory-byte order remains platform-dependent.

## Uncertainties

The following remain **documented_only**:

- Numeric values and stability of global error tokens and the global context offset.
- Complete calling conventions, especially the second table-acquisition call and optional-transfer preparation.
- Whether the fourth both-axis temporary is accessible to F-948d9970c429.
- Dependency arithmetic, output completeness, channel meanings, rounding, saturation, and failure behavior.
- The relationship between generation counts and exponent-derived inputs.
- Endianness, oversized-shift semantics, and address-overflow behavior.
- Valid context-index range, descriptor capacity, sample capacity, alignment, and aliasing guarantees.
- Whether ignored initialization failure leaves storage safe for continued processing.
- Allocation, release, retention, and global mutations performed by dependencies.

## Evidence

**Established static evidence:** validation precedence; global-load timing; explicit dependency arguments; descriptor stride and field accesses; context mutation; generation phases; per-level address and extent snapshots; sample traversal; phase-specific temporary construction; format dispatch; and unchecked generated initialization results.

**Inferred intent:** image-level initialization, payload transfer, reduced-resolution generation, exponent-encoded dimensions, and packed-sample conversion.

**Unknown:** dependency internals and the calling-convention and platform details listed above.

No runtime tests have been performed. Acceptance examples express conditional consequences of the supplied static representation, not observed executions.
