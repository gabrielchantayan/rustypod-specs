<!-- Trusted provenance: F-fbf5b9cef2de; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fbf5b9cef2de

## Purpose

F-fbf5b9cef2de performs an extended sequence of indirect dependency interactions, transforms their results and incoming execution-context values, mutates storage through calculated addresses, and reaches a terminal indirect transfer.

The supplied static representation establishes interaction-level behavior, not an application-level purpose. It does not establish allocation, formatting, initialization of a recognized object, or protocol processing. Constants resembling character values do not establish text output.

This contract distinguishes:

- **Established static evidence:** represented accesses, explicit conversions, arithmetic relationships, and ordering.
- **Inferred intent:** interpretations that impose no acceptance requirements.
- **documented_only:** behavior unresolved by the supplied representation.

All execution requirements are conditional on the representation accurately describing the function. No runtime tests have been performed.

## Interface

### Inputs and outputs

The represented interface has no explicit parameters and no explicit return value. Its implicit inputs include:

- An incoming execution-context word and control address.
- Dependency results, including primary and secondary result channels.
- Storage reached through calculated addresses and memory-derived addresses.
- Undeclared globals associated with fixed addresses 0x01, 0x05, 0x15, 0x21, 0x3A, 0x54, 0x60, 0x67, and 0xA9.
- A separate undeclared global whose value is captured for publication-address calculations.
- The unresolved target and execution context of the terminal transfer.

Observable outputs consist of dependency interactions, storage accesses and assignments, and the final control transfer. No success indicator, error code, returned object, output buffer, or output length is established.

### Widths and layout

Explicitly typed indirect accesses establish widths independently of the undeclared globals:

| Access or value | Established property |
|---|---|
| Explicit unsigned byte load | 8-bit access; value 0–255 |
| Explicit one-byte indirect store | 8-bit destination |
| Explicit halfword indirect store | 16-bit destination |
| Explicit word indirect access | 32-bit access |
| Most retained arithmetic values | 32-bit local representation |
| Selected dependency results | 64-bit local representation |
| Undeclared global access | Source or destination access width is documented_only |

An explicit eight-bit value conversion does not establish an eight-bit destination access. Likewise, receiving a global value in a 32-bit local does not establish a 32-bit source access.

The global-specific distinctions are:

| Global address or role | Established value relationship | documented_only |
|---|---|---|
| 0x01 | Assigned an explicitly one-byte-converted doubled masked base | Destination width, declared type, and assignment conversion |
| 0x05 | Read and explicitly converted to an unsigned 32-bit value | Source width, source signedness, and admissible source values |
| 0x15 | Assigned an explicitly one-byte-converted doubled masked base | Destination width, declared type, and assignment conversion |
| 0x21 | Assigned a freshly read value from global 0x67 | Both globals’ access widths and the assignment conversion |
| 0x3A | Assigned an arithmetic expression involving an eight-bit character conversion, multiplication by eight, and addition of 0x30 | Character signedness, destination width, and assignment conversion |
| 0x54 | Assigned the captured previous field shifted left by one | Destination width and assignment conversion; signed-shift validity |
| 0x60 | Assigned the integer constant 0x20 | Destination width and assignment conversion |
| 0x67 | Assigned a one-byte conversion of the retained 0xA9-derived value; read again later | Destination and source access widths, signedness, and conversions |
| 0xA9 | Read into a 32-bit retained value | Source width, signedness, and conversion into that local |
| Publication-base global | Read into a signed-looking 32-bit address input | Source width, signedness, and conversion into that local |

The overlapping-symbol warning does not supply any missing declaration or access width.

Offsets are byte offsets. Repeated offsets do not establish a shared object type. No object extent, alignment, or non-aliasing guarantee is supplied. Explicit byte access at offset 0x15 overlaps an explicit word beginning at offset 0x14 when their bases coincide.

For a retained 64-bit result, the high word means bits 32–63, independently of memory byte order. Unsigned shifts by 34, 36, and 44 bits extract that high word shifted right by 2, 4, and 12 bits.

### Preconditions and completion

Normal progression requires valid reached addresses, executable control targets, arithmetic supported by the environment, and dependencies that continue normally.

No visible checks enforce these conditions. Invalid accesses, invalid targets, dependency failure, or unresolved arithmetic do not have an established recovery path. No rollback or ordinary error return is represented.

## Behavior

### Indirect preparation and arithmetic

Preparation is a finite, straight-line sequence of indirect invocations. No visible loop or conditional branch governs progression. An invoked dependency can nevertheless fail, diverge, mutate state, or redirect execution.

The first target is formed by adding 0xFFE to the incoming control address. Later targets generally use the same displacement with embedded address-like construction inputs. These inputs do not establish dependency identities.

The first displayed argument is the incoming context shifted left by seven bits. Early subsequent interactions combine a returned word shifted left by eight with the incoming context shifted left by seven and thirteen.

Throughout preparation:

- Invocations have zero to four displayed argument positions.
- Low result words are frequently shifted left by eight.
- High result words appear separately, sometimes shifted or masked.
- Arguments may be duplicated or explicitly zero.
- Captured results remain in use across intervening invocations.
- Secondary result channels are consumed without a fully established defining ABI.
- Some invocation results are discarded.

Discarding results does not establish absence of side effects. An invocation with no displayed arguments may still consume implicit inputs. Unknown dependencies must not be assumed to preserve globals, memory, result channels, or ownership.

Calculations include shifts, masks, scaling, subtraction, and address addition. Retained subfield widths include 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits.

Explicitly unsigned right shifts are zero-filling. Left shifts may lose high bits; later right shifts do not restore them. Under a **conditional 32-bit bit-vector interpretation**, arithmetic truncates to 32 bits, and successive left shifts totaling at least 32 discard all original bits. That interpretation does not resolve signed-looking overflow or signed left-shift validity.

Scaling and subtraction must retain intermediate widths and represented order. Subtracting 0x96 before multiplying by four is not equivalent to subtracting it afterward.

### Opening mutation region

The opening region uses these descriptive roles:

- **Final low word** and **final high word:** portions of the last paired preparation result.
- **Shifted base:** a retained result shifted left by 25.
- **Multiplied base:** another retained result multiplied by 0x02000000.
- **Doubled masked base:** twice a masked preparation value.
- **Retained shifted result:** a separate result already shifted left by eight.

These are arithmetic roles, not validated pointers.

The opening explicit word store writes the shifted base at final-high-word offset 0x14. An explicit byte store at shifted-base offset 9 receives the final high word’s low byte. Next, an explicit word store at offset 0x54 from 0x100 times the final low word receives the multiplied base. A second explicit byte store at shifted-base offset 9 receives the shifted base’s low byte.

Both offset-9 stores precede the multiplied-base clear.

The multiplied-base offset-0x14 word is then cleared before its offset-5 unsigned byte is captured. The doubled-masked-base offset-0x14 word is cleared before that captured byte is widened to an unsigned word and stored at multiplied-base offset 0x34.

Next, the multiplied-base offset-0x14 word is read and retained as the **opening retained word**. Only afterward is doubled-masked-base offset 0x14 cleared again. Two distinct byte stores then write the opening retained word’s low byte at doubled-masked-base offset 0x15.

The two doubled-base clears therefore straddle the widened-byte store and retained-word read. They cannot be grouped together without potentially changing observable intermediate states. The retained word is not unconditionally zero: aliasing, read-sensitive storage, or external mutation can invalidate that simplification.

### Global-derived and address-derived updates

After those duplicate byte stores, global 0x05 is read and converted to an unsigned 32-bit value, the **converted-global base**. This read and conversion precede the assignment to global 0x01.

The 0x01 assignment supplies a one-byte-converted doubled masked base. Its destination access width remains documented_only.

The converted-global base supplies an explicit byte destination at offset 0x15 and an explicit word field at offset 0x54. That word is captured before replacement and becomes the **captured previous field**. The replacement receives the opening retained word.

Other interleaved effects include:

- An explicit byte write at multiplied-base offset 0x11, followed by a zero overwrite.
- An explicit word store at opening-retained-word offset 0x54.
- Repeated self-valued word stores at captured-previous-field offset 0x24.
- An offset-0x74 word load from the multiplied base that supplies another address base.
- Two represented reads of doubled-masked-base offset 0x74 within one assignment: one supplies a value, the other a destination base.

The relative evaluation order of those last two reads is unresolved. Replacing them with one captured read is unsupported for read-sensitive storage.

Global 0x54 is assigned the captured previous field shifted left by one. This is not an established word store. Global 0x15 is assigned a one-byte-converted doubled masked base; this is not an established byte store.

Explicit indirect mutations continue at offsets 9, 0x0D, 0x14, 0x15, 0x34, 0x44, and 0x54. Their widths remain established by their individual access types, unlike the undeclared globals.

An offset-0x74 word is doubled to create another base. Separately, an explicit unsigned byte load at offset 5 from four times the captured previous field supplies the address input for an offset-0x74 word load.

Later offset-0x64 and offset-4 word loads occur after intervening mutations and consume then-current storage. An unsigned byte at offset 5 from a loaded base is read twice, with mutations between the reads. An offset-0x74 word reached through the second byte result becomes the **constant-source word**. These explicitly byte-derived addresses must not be conflated with the earlier converted-global base.

### Constants and publication

The constant-source word supplies three explicitly typed destinations:

- An eight-bit store of 0x3A at four times that word.
- A sixteen-bit store of 0x3A at eight times that word.
- A thirty-two-bit store of 0x3A at offset 0x20 from four times that word.

These are distinct from the later assignment to undeclared global 0x3A.

Twice the constant-source word becomes the **doubled constant base**. Four times the captured previous field, reduced by 0x96, becomes the **adjusted value**. Four times the adjusted value becomes the **publication-region base**.

At publication-region offset 0x20, explicit word-store values occur in this order: 0x20, 0x2F, a zero-extended unsigned byte captured from publication-region offset 4, and 0x20 again. The byte capture occurs after the 0x2F store and before its widened replacement.

The publication-base global is then captured into the 32-bit **global publication base**. Its source access width is undocumented. This capture precedes the assignment of 0x20 to global 0x60, whose destination width is also undocumented.

Publication uses the retained base rather than reloading that global after the 0x60 assignment or subsequent aliasing writes.

Each publication group has four ordered explicit indirect effects:

| Order | Effect |
|---|---|
| First | Word store of four times the constant-source word at offset 0x54 from an eight-times-scaled base |
| Second | Byte store of the publication-region base’s low byte at global-publication-base offset 0x19 |
| Third | Byte store of the global publication base’s low byte at publication-region offset 0x11 |
| Fourth | Word store of the group’s eight-times-scaled base at global-publication-base offset 0x34 |

The initial group uses eight times the captured previous field. Subsequent repeated groups use eight times the adjusted value. These are separate, non-atomic effects. Exact repetition multiplicity is documented_only in this contract; repeated effects are not thereby optional or collapsible.

### Final mutations and transfer

After publication, global 0xA9 is read into a 32-bit retained value, the **captured global value**. This establishes the local width, not the source access width or signedness. An explicit word at offset 0x74 from four times the constant-source word is also captured before the assignment to global 0x3A.

The 0x3A assignment expression converts the adjusted value to an eight-bit character value, multiplies it by eight, and adds 0x30. The character conversion’s signed interpretation and the global’s destination conversion remain documented_only. The expression is not established to undergo a final eight-bit conversion, and the destination is not established to be one byte.

The function retains explicit words from doubled-constant-base offset 0x14 and publication-region offset 4 before later replacements. It then performs explicit byte-field writes, including 0x6C at publication-region offset 8, and a self-valued word store at doubled-constant-base offset 0x54.

Global 0x67 is assigned a one-byte conversion of the captured global value. Its destination width remains unknown. An explicit word read at doubled-constant-base offset 0x44 occurs before the fresh global-0x67 read used by the assignment to global 0x21.

The 0x21 assignment has no evidenced explicit byte conversion. Its source and destination types, access widths, and assignment conversion remain documented_only.

Two additional reads of global 0x67 occur later, each supplying an explicitly one-byte indirect destination at publication-region offset 9. Those destinations establish eight-bit stores; they do not establish eight-bit source reads. Conversion of each global value into the explicit destination remains dependent on its missing declaration. The reads must not be replaced by reuse of the earlier assigned value.

Further ordered transitions include:

- A byte write at publication-region offset 0x10, later superseded by a word overwrite beginning there.
- Global-publication-base offset 0x54 receiving a loaded word, then the publication-region base.
- The retained publication-region offset-4 word being stored at global-publication-base offset 0x74.
- Publication-region offset 0x44 receiving the captured global value, then a later loaded word.
- The retained doubled-constant-base offset-0x14 word replacing its offset-0x54 field.
- A halfword store of 0x65 at twice a later loaded word.
- A word store of decimal 100 at a derived offset 0x54.
- A final word store at twice a late-loaded address value, carrying another late-loaded address value.

One explicit byte store uses a signed-looking word shifted right by the low eight bits of the publication-region base. Signed right-shift behavior and counts outside 0–31 remain documented_only. Reducing the count modulo 32 is unsupported.

The terminal transfer has four displayed argument positions:

| Position | Value |
|---|---|
| First | 0x72 |
| Second | A late word loaded at offset 0x64 from a base obtained from doubled-constant-base offset 4 |
| Third | The earlier retained word from doubled-constant-base offset 0x14 |
| Fourth | A late word loaded at offset 0x74 from the same base used for the second argument |

Retained arguments are not fresh terminal-time reads. A return is represented afterward, but actual normal return, further dispatch, and additional implicit arguments remain documented_only.

## Side effects

Effects are broad and non-transactional.

Explicit indirect stores have established widths of 8, 16, or 32 bits. Assignments to the undeclared globals do not inherit those widths from nearby operations, right-hand-side conversions, constants, or receiving locals.

Unknown global widths can affect overlap, adjacent storage, later reads, and alias-dependent behavior. In particular, this contract does not require the assignments at 0x54 or 0x60 to modify exactly four bytes, or assignments at 0x01, 0x15, 0x21, 0x3A, and 0x67 to modify exactly one byte.

Repeated writes, overlapping accesses, and read-after-write relationships may be observable. No synchronization, bounds checking, null checking, rollback, or access-failure handling is established.

No allocation, release, reference counting, ownership transfer, or lifetime extension is established. Dependencies must not be assumed either to acquire ownership or to preserve existing ownership. Thread safety, reentrancy, atomicity, and idempotence remain unresolved.

## Dependencies

F-fbf5b9cef2de is the only supplied opaque function ID. No opaque IDs are available for the indirect dependencies, so none are invented.

| Interaction | Established | documented_only |
|---|---|---|
| Initial invocation | Entry-derived target and shifted context argument | Identity, complete ABI, effects, termination |
| Preparation invocations | Ordered displayed arguments and result consumption | Implicit inputs, target equivalence, result meanings |
| Secondary result channels | Values consumed by later arithmetic | Defining interaction, validity, preservation |
| Terminal transfer | Four displayed arguments | Target, dispatch, ownership, actual return |

No dependency is established as an allocator, formatter, destructor, validator, or pure computation.

## Acceptance examples

These are conditional static requirements, not executed tests.

### Global conversion versus source width

If the unsigned conversion of global 0x05 yields 0x00001234, the converted-global base is 0x00001234, not 0x34. Whether that result is admissible depends on the absent declaration.

Likewise, if reading global 0xA9 and converting into the retained 32-bit local yields 0x123456AB, later explicit word stores using that retained value receive 0x123456AB. This does not prove that the original global read accessed four bytes.

### Converted assignment versus destination width

If the one-byte conversion supplied to global 0x01 has bit pattern 0xAB, that conversion result is established. A one-byte destination access is not.

Conditionally, an unsigned eight-bit destination receives 0xAB; an unsigned thirty-two-bit destination can receive the converted value through a four-byte assignment. The missing declaration prevents selecting an access width.

### Arithmetic assigned to global 0x3A

Suppose the adjusted value’s character conversion yields positive 0x21 under ordinary eight-bit character and integer-promotion rules. Multiplication by eight followed by addition of 0x30 yields 0x138.

An unsigned eight-bit global destination would receive 0x38. An unsigned sixteen-bit or thirty-two-bit destination could receive 0x138. Requiring an unconditional byte store of 0x38 is unsupported.

### Explicit widening and opening interleaving

If the explicit opening unsigned byte load yields 0xE3, the widened explicit word store receives 0x000000E3.

If doubled-masked-base offset 0x14 aliases multiplied-base offset 0x34 in ordinary mapped memory, its first clear precedes that widened store. The second clear follows the opening retained-word read. Moving the second clear earlier changes the intermediate state.

### Captured publication base and repeated effects

If the publication-base capture yields a valid base, later publication uses that retained value. Even if the subsequent 0x60 assignment changes overlapping source storage, a fresh capture is not equivalent. The changed byte range depends on the missing declarations.

A write-recording explicit destination observes the four publication-region offset-0x20 word stores separately. The final value alone is insufficient.

### Fresh global reads and retained terminal arguments

If global 0x67 changes after its assignment but before a later read, subsequent consumers use the freshly read value, subject to their respective conversions. Neither source access width nor equality with the earlier one-byte conversion is guaranteed.

If terminal transfer is reached, its third argument uses the earlier retained word even when intervening stores changed the original location. If an earlier dependency does not continue normally, later effects are not guaranteed and no rollback is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and constant meanings.
- Function-boundary and parameterless-interface validity.
- Dependency identities, complete ABIs, and secondary-channel definitions.
- Access widths and declared types of every undeclared global discussed above.
- Global source signedness and implicit source/destination conversions.
- Character signedness and the ultimate stored representation at global 0x3A.
- Endianness, alignment tolerance, permissions, and special-memory behavior.
- Signed overflow, signed shifts, and excessive dynamic shift counts.
- Evaluation order within expressions containing multiple accesses.
- Object extents, alias restrictions, ownership, and lifetimes.
- Exact publication-run multiplicity in this contract.
- Exceptional control flow and actual return behavior.

**Inferred intent:** repeated publication groups may expose linked state. This establishes no object model, synchronization guarantee, or ownership rule.

## Evidence

The supplied static representation supports the indirect interaction chain, paired-result extraction, explicit indirect access widths, arithmetic transformations, mutation ordering, repeated publication groups, and displayed terminal arguments.

It distinguishes explicit typed indirect accesses from undeclared global references. Explicit conversions establish intermediate value widths; assignments and captures involving undeclared globals do not independently establish destination or source access widths.

The representation places the opening doubled-base clears on opposite sides of the widened-byte store and retained-word read. It also places the publication-base capture before the assignment to global 0x60 and the doubled-constant-base offset-0x44 read before the global-0x67 read used for global 0x21.

Comments, prior prose, and reviewer feedback are not independent authority. This contract relies on the supplied static representation only. No tools, implementation access, or runtime tests were used.
