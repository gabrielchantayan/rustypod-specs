<!-- Trusted provenance: F-be27d6b6fedf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-be27d6b6fedf

## Purpose

F-be27d6b6fedf executes a long sequence of indirect calls and memory updates, then enters an unconditional, side-effecting repetition. The supplied representation contains no normal return path.

**Established static behavior:** ordered calls, address calculations, byte/halfword/word accesses, repeated global accesses, and terminal repetition.

**Inferred intent:** initialization or state programming. No particular subsystem, successful initialization outcome, or conventional buffer-processing purpose is established.

Every described continuation is conditional on preceding calls returning and memory accesses completing. Explicit accesses to address zero, low numeric addresses, and unchecked result-derived addresses prevent a promise of successful execution in an ordinary process.

## Interface

### Explicit arguments and output

| Argument | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit use. |
| Second | 32 bits | No explicit use. |
| Third | 32-bit address, represented as a pointer to signed 16-bit storage | Direct destination and numeric source for scaled addresses and narrowed values. |
| Fourth | 16 bits | Repeated initial halfword-store value; signedness unspecified. |

There is no represented return value and no visible normal completion.

Let **P** denote the third argument’s numeric 32-bit address and **N** the fourth argument’s 16-bit pattern. These are specification notation, not additional inputs.

P is not established to identify an array, allocation, or object of known extent. Merely providing one writable halfword at P is insufficient: addresses such as 2P, 64P, and 128P are accessed as numeric destinations.

### Additional inputs

The representation also consumes entry machine state not accounted for by the four explicit arguments:

- A value used to derive the first indirect target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for early halfword stores.
- Global contents and primary or secondary outputs of calls.

The recovered explicit interface is therefore incomplete as an executable calling convention.

### Access and arithmetic conventions

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Selected call results are represented as 64 bits, with separately consumed low and high 32-bit portions.

Narrow stores retain only the destination width’s low bits. They do not clear adjacent bytes. Address quantities are represented using 32-bit arithmetic; signed overflow and signed left-shift semantics remain **documented_only**. Where conclusions rely on 32-bit bit-pattern arithmetic, that condition is stated.

Byte order, alignment requirements, and a complete object layout are not established. Displacements such as 1, 4, 12, 17, 20, 28, and 68 bytes identify accesses or passed addresses, not a shared record definition.

For global-access descriptions, this document assigns these descriptive labels:

- **Address global:** the early source of scaled clearing destinations.
- **Reset global:** explicitly cleared five times.
- **State global:** explicitly written twice and subsequently read three times.
- **Address-selector global:** read three times during later byte-directed updates.
- **Supervisor global:** receives a logically shifted call result.

These labels do not establish storage disjointness. The widths of symbol-based accesses lacking explicit types are not independently established; casts to 32 bits do not alone establish an underlying access width.

## Behavior

### Sequencing and validity

The visible body has no argument-validation branch, success-status test, rollback, or recovery path.

Calls are observable sequencing boundaries even when their arguments simplify to zero or their results are ignored. Unknown dependencies may modify global or selector storage. Saved values remain saved values; subsequent explicit reads are fresh accesses and must not be replaced by earlier values.

The order of explicit stores and reads across statements is preserved below. No extra ordering is imposed between independent operand reads within an expression.

Aliasing is permitted. If destinations coincide, the writes take effect in their visible sequence. Repeated writes cannot be collapsed merely because their final values agree.

### Initial calls and argument-derived stores

Four indirect calls precede the first direct store. The first receives 2P and the additional 32-bit entry value shifted left by four. The third receives 2P in both visible argument positions. The second and fourth have no explicit arguments shown.

If those calls return, the halfword stores occur in this order:

1. N at 2P.
2. The narrowed, five-position-shifted signed entry value at P.
3. Four alternating pairs at 128P and 64P. Each 128P write contains N. The first 64P write contains the shifted entry value; the next three contain the low 16 bits of P shifted left by seven.
4. Four further alternating pairs at 128P and 64P. Each 128P write contains zero; each 64P write contains the same narrowed P-derived value.

These destinations are scaled numeric addresses, not successive elements relative to P.

### Early global reads and six clearing writes

The address global is read **three separate times**, without an intervening call:

- The first read is saved for later use.
- The second read supplies a destination scaled by 32, which is saved.
- The third read supplies a destination scaled by 64.

Only after those reads do the following six halfword-zero stores occur:

| Store order | Destination |
|---:|---|
| 1 | Third read × 64 |
| 2 | Second read × 32 |
| 3 | First saved read × 1,048,576 |
| 4 | First saved read × 524,288 |
| 5 | First saved read × 1,048,576 |
| 6 | First saved read × 524,288 |

The reads are not interchangeable. No static guarantee makes their values equal, including in a memory-mapped or externally mutable environment.

### Five explicit reset-global clears

Each reset-global clear is a distinct global write of zero. Their positions are:

| Clear | Position and following activity |
|---:|---|
| 1 | Immediately after the six global-derived halfword stores. Four indirect calls follow before clear 2: a four-zero-argument call, a call without explicit arguments, a two-zero-argument call, and another call without explicit arguments. |
| 2 | Before an eight-call stage passing zeros, a result shifted left by eight, and later results in selected or duplicated argument positions. |
| 3 | Immediately after that eight-call stage, before the extended result-derived halfword-programming region. |
| 4 | After that region’s final result-derived clearing stores, before fourteen indirect calls whose visible arithmetic arguments simplify to zero under the represented zero assignments. |
| 5 | Immediately after the twelve address-zero halfword stores described below, before the next primary-result-derived clearing sequence. |

These five writes do not prove that the reset global remains zero between clears. Their effective access width follows the unresolved global representation, not the surrounding halfword-store widths.

### Result-derived halfword programming

Between reset clears 3 and 4, calls produce primary results, represented 64-bit results, and values subsequently used as addresses. Calls consume low/high result portions, duplicated values, and shifts of earlier results.

Several destination bases are formed by shifting a 32-bit result left by 16. Observable halfword-store forms include:

- Twice such a base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- The base scaled by 256.
- That scaled base plus a later call result.

The writes include zero, retained halfword values, narrowed shifted addresses, and a field extracted from a saved unsigned value. Calls separate some writes and remain required even when visible arguments simplify.

Under 32-bit bit-pattern arithmetic, a base formed by a 16-position left shift has zero low 16 bits. Further left shifts followed by halfword narrowing can therefore yield zero. An apparently address-derived stored value must not be presumed nonzero.

The region ends with additional writes through extracted or scaled addresses: a narrowed call result is written at doubled destinations, zero at corresponding base destinations, and repeated zero pairs at destinations scaled by 8,388,608 and 4,194,304 from an unsigned extracted value. Reset clear 4 follows.

### Address-zero stores and secondary-output clearing

Following reset clear 4 and fourteen intervening calls, twelve explicit halfword stores write zero to numeric address zero. Their destinations and values simplify from quantities explicitly assigned zero; no null-check branch suppresses them.

Reset clear 5 follows. Four calls then lead to a primary pointer-like result. Two halfword-zero stores target twice that result and the result itself.

Four subsequent call groups supply secondary outputs used as unchecked addresses. For each of the first three groups, the exact halfword-zero store order is:

**Twice the output address; the output address; twice the output address; the output address.**

The fourth group performs only:

**Twice the output address; the output address.**

There are no calls between stores within one such group. No validation, allocation provenance, or ownership contract is established for these outputs.

### Byte-directed and word-directed updates

The later body interleaves call chains with byte and word accesses. A recurring pattern reads an unsigned byte and writes at the numeric address equal to that byte plus 17. Such a destination lies between 17 and 272 inclusive; no surrounding object base is retained.

Other sites use a global-derived address rather than a byte selector. Those destinations must not be assigned the byte-selector range without evidence of the global’s width and value.

The region also performs:

- Word writes at computed addresses displaced by 20.
- Word reads at computed addresses displaced by 4 or 20.
- Byte writes containing narrowed word values or unsigned shifted fields.
- Byte writes at selected bases plus 1 and plus 17.
- A byte write at a computed base plus 28.
- Reads of adjacent words at a saved base and base plus 4, with base plus 12 passed onward.

Address scales vary across sites. A uniform record size is not established. Several selectors are reread after calls; their later destinations may differ from earlier destinations.

### Ordered later global-access ledger

The following events occur in the listed order. Intervening calls and memory updates remain significant.

| Event | Established access and use |
|---|---|
| State write 1 | After the fourth secondary-output clearing group, the state global is written with an expression derived from an explicitly zero unsigned value. Its represented value is zero. Call chains, an initial word-zero write, and byte-directed updates follow. |
| Address-selector read 1 | During the byte-update sequence, the address-selector global is freshly read and converted to a 32-bit unsigned value. A zero byte is written at that saved value plus 17. Later calls receive the saved value and shifted forms; a later selector comes from a separate byte read at twice the saved value plus 1. |
| State read 1 | After a word write using a high call-result component as the destination source, the state global is freshly read and saved. Calls intervene before a word store writes that saved value shifted left by five. The first state write does not establish this read as zero. |
| Fixed-word read 1 | Later, a word at a saved base is read and shifted left by ten. A byte value eight is written at the saved base plus 17. The fixed-address word at **0x44** is then read as an argument to the next call. |
| Fixed-word read 2 | After that call and four further calls, byte value five is written at the same saved base plus 17. The word at **0x44** is freshly read for the next call. The earlier fixed-word value is not reused. |
| State write 2 | After further word/byte programming and calls, including a byte write from a saved word logically shifted right by 22, the state global is explicitly written zero again. |
| State read 2 | Five calls follow state write 2. A word-zero store occurs at four times the latest result plus 20; the state global is then freshly read and saved. |
| Address-selector read 2 | Five more calls follow, ending in a represented 64-bit result. The address-selector global is freshly read to select a byte destination at its value plus 17. The byte written is the low byte of saved state read 2. |
| Address-selector read 3 | Calls consume the preceding result, saved state shifted left by two, and saved state logically shifted right by six. After the following call chain, the address-selector global is freshly read again and saved. At this new address plus 17, the function writes the low byte of saved state read 2 logically shifted right by 22. |
| State read 3 | Five calls follow address-selector read 3. A word is read at 64 times that saved selector; that word is written at four times itself plus 20. The state global is then freshly read and multiplied by 33,554,432 to form a saved destination base. After five calls, the earlier word is written at this saved base plus 20. |
| Fixed-word read 3 | Following further calls and byte-selected writes, the word at **0x44** is freshly read and copied to a word destination at eight times a new unsigned call result plus 20. |

After fixed-word read 3, a separate word read occurs at **68 plus an extracted field of that call result**. The field is obtained by masking to 30 bits and logically shifting right by 20, giving a range of 0–1,023. Its read address therefore ranges from 68 to 1,091 before considering alignment.

This computed-address read is not categorically a fourth read of the fixed word at 0x44. It aliases that word only when the extracted field is zero.

### Supervisor update and terminal repetition

A later unsigned call result is logically shifted right by 18. The resulting value, in the range 0–16,383, is written to the supervisor global and passed to a call. Its subsequent logical right shift by 19 necessarily yields zero. Calls can change the global; this arithmetic conclusion concerns the retained value.

After further word programming, execution captures a call result shifted left by two. It reads an unsigned byte at numeric address one and writes the captured value’s low byte at the selector plus 17.

Each terminal iteration then:

- Executes a five-call chain using the current shifted result and retained selector in visible arguments.
- Freshly reads the byte at address one.
- Writes at that fresh selector plus 17.
- Executes another five-call chain and refreshes the shifted result.

The first iteration’s byte value is the low eight bits of the initially captured unsigned value logically shifted right by 22. The retained source for this particular write becomes zero after that iteration; corresponding writes thereafter contain zero.

There is no visible exit condition, normal cleanup, or completion indication.

## Side effects

Direct effects include repeated writes through argument-derived, global-derived, call-result-derived, zero, and low numeric addresses. Direct reads include byte selectors, words, and the individually identified global accesses.

Overlapping global storage is explicitly warned about in the supplied material. Different descriptive labels must not be treated as proof of non-aliasing.

No allocation, release, ownership transfer, atomicity, synchronization, or device-memory semantics are established. Unknown callees may allocate, release, retain references, modify globals, block, or transfer control elsewhere.

There is no visible error-reporting mechanism or rollback. A fault or non-returning call may stop execution after earlier effects. Address accessibility and appropriate alignment are environmental preconditions for reaching later operations, not checked requirements enforced by this function.

## Dependencies

No independently resolved dependency contracts are supplied.

| Opaque ID | Document-local unresolved call-site family |
|---|---|
| F-opaque-01 | Four initial calls, including the entry-state-derived target. |
| F-opaque-02 | Staged calls around reset clears and result-derived halfword programming. |
| F-opaque-03 | Calls supplying primary and secondary clearing destinations. |
| F-opaque-04 | Calls interleaved with byte, word, and later global accesses. |
| F-opaque-05 | Terminal-loop call sites. |

These are grouping IDs, not assertions that grouped sites share an implementation. A call without explicit arguments may have hidden inputs. Target identities, preservation rules, return guarantees, ownership, and the formal status of secondary outputs remain **documented_only**.

## Acceptance examples

All examples are conditional static obligations, not executed tests.

1. **Initial repetitions:** if destinations are accessible and preceding calls return, 128P receives four halfword writes of N followed by four halfword-zero writes, interleaved with the specified 64P writes.

2. **Distinct early reads:** if the address global’s three reads produce 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Deriving every destination from the first read is incorrect.

3. **Reset-clear preservation:** if dependencies alter the reset global between stages, all five explicit clears still occur at their specified boundaries.

4. **Alternating secondary stores:** if one of the first three secondary outputs is 100, its four destinations are 200, 100, 200, 100—not 200, 200, 100.

5. **Null input:** P equal to zero makes the first direct store target address zero. No visible rejection prevents it.

6. **Narrowing:** under the represented shift-and-narrow interpretation, an additional signed entry value of 2,048 produces a zero halfword after shifting left by five.

7. **Selector boundary:** an unsigned byte selector of 255 selects numeric destination 272, without an additional object base.

8. **Fresh global values:** state read 2 may observe a nonzero value despite state write 2, because five calls intervene. The two later selector-global reads can also select different destinations.

9. **Fixed-word freshness:** changes to address 0x44 between the three explicit fixed-word reads must be observable in their respective arguments or copied value. A later computed read at field plus 68 is tracked separately.

10. **Terminal transition:** if execution continues indefinitely, the first loop write uses the retained shifted field; subsequent corresponding writes contain zero. Address-one selectors remain fresh reads, and the function does not return.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete calling convention.
- Correctness of the represented function boundary and indirect-target recovery.
- Symbol-based access widths not explicitly established.
- Global alias relationships and external mutation mechanisms.
- Byte order, alignment, memory map, and accessibility of zero or low addresses.
- Signed-shift and overflowing signed-arithmetic semantics.
- Dependency ownership, retention, preservation, and control-transfer behavior.
- Concurrency, interrupt, and reentrancy behavior.

These unknowns do not erase explicit accesses. In particular, the three early address-global reads, five reset clears, two state writes and three state reads, three address-selector reads, and three fixed-word reads are visible behavior, not inferred dependency effects.

## Evidence

This contract uses only the supplied static representation. The prior draft and reviewer feedback are not independent evidence.

Static evidence establishes the access sequences, explicit widths where typed, separate fresh reads, retained values, narrowing operations, and unconditional terminal repetition. Warnings about removed unreachable regions and overlapping globals limit confidence in recovered structure without establishing additional reachable behavior.

No runtime tests, dependency executions, smoke runs, alignment checks, or memory-map validation have been performed. Acceptance examples express conditional requirements rather than observed outcomes.
