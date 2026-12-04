<!-- Trusted provenance: F-e559c048edfb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e559c048edfb

## Purpose

F-e559c048edfb performs an ordered sequence of indirect calls and width-specific memory accesses, then enters an unconditional loop. The supplied representation contains no normal return.

Its observable behavior depends on explicit arguments, additional incoming execution state, global reads, memory contents, and unresolved dependency results. The accessed addresses are not established to identify ordinary objects, device registers, executable storage, or safely mapped memory.

Repeated clearing and paired writes suggest low-level initialization or control sequencing. That is **inferred intent**, not an established service or protocol.

This contract describes the supplied static representation. It does not establish a complete executable replacement where calling-convention, dependency, or instruction-level details remain unavailable.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the body. |
| Second | 32-bit opaque value | No explicit use in the body. |
| Third | Pointer to a signed 16-bit quantity | Direct write destination and numeric basis for other addresses and call arguments. |
| Fourth | 16-bit opaque value | Repeatedly stored during the opening phase. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit bit pattern. These are specification notation, not additional inputs.

Unused explicit arguments are not proven irrelevant to the actual calling convention.

### Additional entry state

The opening behavior also uses:

- An incoming value shifted left by four for the first call.
- An incoming signed 16-bit value shifted left by five for opening stores.
- Incoming return-link-related state used to construct the initial call target.

Later calls expose ordinary results, apparent pairs of 32-bit result components, and secondary result-register values. Supplying only the four explicit arguments does not define the complete execution environment.

### Results and preconditions

No return value, success indicator, or output-buffer extent is represented. If execution reaches the terminal loop and all subsequent operations continue completing, the routine does not return.

Following the represented path requires callable indirect targets and accessible memory at every executed access, with whatever alignment and execution-mode requirements the environment imposes. A writable two-byte object at P is insufficient: destinations include scaled numeric addresses, low addresses, and dependency-derived locations.

No null, bounds, range, alignment, or dependency-result validation is represented. No explicit error-return or rollback mechanism is shown.

## Behavior

### Widths and notation

The representation uses 8-bit, 16-bit, and 32-bit memory accesses; 32-bit address calculations; and some apparent 64-bit call results. Apparent 64-bit results are sometimes consumed as low and high 32-bit components, without establishing a language-level scalar return convention.

For the arithmetic examples, **32-bit bit-vector interpretation** means retaining the low 32 bits after multiplication, addition, or left shift. Stores retain the destination width. Unsigned right shifts are logical. This interpretation is conditional: signed overflow, signed left shifts, and original instruction semantics are not independently established.

Numeric scaling is not object-relative indexing. For example, 64P denotes 64 times the numeric address, not a field 64 bytes from P.

Byte order and complete structure layouts are unknown. Visible offsets establish individual accesses only.

For global ordering, this contract uses descriptive designations:

- **Basis global:** read three times before the first reset-clear.
- **Reset-clear global:** explicitly cleared five times.
- **Scratch global:** explicitly assigned zero twice and read three times.
- **Selector global:** read separately three times.
- **Fixed word:** the 32-bit location at numeric address 68.
- **Published-state global:** assigned one shifted dependency result.

These designations do not establish independence or non-overlap.

### Opening calls and halfword writes

Four indirect calls precede the first explicit store:

1. A call receiving 2P and the incoming value shifted left by four.
2. A call with no explicit arguments.
3. A call receiving 2P in both represented argument positions.
4. A call with no explicit arguments.

Let **S** be the low 16 bits of the incoming signed halfword shifted left by five, and **T** the low 16 bits of P shifted left by seven.

The opening halfword writes are:

| Order | Destination | Stored value |
|---|---|---|
| 1 | 2P | V |
| 2 | P | S |
| 3 | 128P | V |
| 4 | 64P | S |
| Next three pairs | 128P, then 64P | V, then T |
| Final four pairs | 128P, then 64P | Zero, then T |

All 18 writes remain observable accesses. Repetition, equal values, or aliasing does not authorize collapsing them.

### Three distinct basis reads

After those writes, the basis global is read three times, in this order:

- **B1:** captured first; supplies the final four destinations below.
- **B2:** captured second; supplies the second destination.
- **B3:** read third; supplies the first destination.

The six subsequent halfword-zero destinations, in store order, are:

| Store | Destination |
|---|---|
| 1 | 64B3 |
| 2 | 32B2 |
| 3 | 1,048,576B1 |
| 4 | 524,288B1 |
| 5 | 1,048,576B1 |
| 6 | 524,288B1 |

All three reads precede the first of these stores; no indirect call intervenes among them. The representation nevertheless establishes three read occurrences, not one stable snapshot. Equality requires an additional stability assumption.

### Five reset-clear occurrences

The reset-clear global has five explicit zero assignments:

| Occurrence | Position and following activity |
|---|---|
| First | Immediately after the six basis-derived stores. Four calls follow: a four-zero-argument call, a no-explicit-argument call, a two-zero-argument call, and another no-explicit-argument call. |
| Second | After those four calls. Eight calls follow, progressively incorporating a returned value, its left shift by eight, and later returned values. |
| Third | After those eight calls, immediately before the long result-component and halfword-write phase. |
| Fourth | At the end of that phase, after masked-address writes and repeated clearing pairs. Fourteen calls then precede the twelve zero-derived halfword stores. |
| Fifth | Immediately after those twelve stores, before the call sequence producing another destination for paired halfword clearing. |

The body does not explicitly read this global. None of these assignments guarantees a lasting zero: intervening dependencies and potentially overlapping accesses have unresolved effects.

### Result-derived halfword phase

Following the third reset-clear, call results provide low and high 32-bit components. Calls consume those components and shifted forms; later results supply address offsets.

A recurring basis **B** is a result component shifted left by 16. Halfword destinations include:

- 2B.
- B.
- B plus the low 24 bits of B logically shifted right by 14.
- 256B, sometimes plus a separately returned offset.

The ordered groups are not identical. They include clearing 2B before an adjusted-address write, writing a carried halfword at the adjusted address, rewriting 2B, and then writing B. Later groups write at an offset-adjusted 256B before writing unadjusted 256B, with calls between address preparation and stores.

Under 32-bit bit-vector interpretation, B has zero low 16 bits. Some stored halfwords and sufficiently large further shifts are consequently zero. This does not remove the associated accesses or calls.

The phase concludes with halfword writes through a masked-and-shifted address, repeated writes at twice a result-derived address followed by clears at that address, and two repeated clearing pairs at larger scaled addresses. The fourth reset-clear follows.

### Zero-derived writes and returned destinations

After the fourth reset-clear, explicit zero-valued calculations feed fourteen indirect calls. The following twelve halfword stores all have numeric destination zero and value zero under the represented dataflow.

These are actual represented stores, not validated no-ops. They may fault or affect special mappings.

After the fifth reset-clear, four calls expose an apparent result pair and then a returned destination. The routine clears twice that numeric destination, then the destination itself.

Four additional two-call groups expose secondary-result addresses. The first three groups each perform two pairs of halfword clears; the fourth performs one pair. Each pair writes twice the numeric address before the address itself. Results are not checked before use.

### Byte-selected accesses and word processing

Many later writes use a zero-extended byte read as a numeric destination selector. A selector value **b** produces a byte destination b + 17, within 17 through 272 inclusive.

Selector sources include scaled dependency results, captured values, and literal address 1. These byte-selected destinations must not be confused with direct destinations derived from the selector global, whose width is unresolved.

Stored byte values include zero, truncated shifted results, low bytes of word reads, and low bytes after logical right shifts by 22. Calls frequently separate a value write from a later clear. Where the selector is read again, the later destination may differ.

Word accesses frequently use scaled values plus 20. Values include zero, captured values, scaled results, and separately read words. Other established accesses include:

- Two byte writes at destinations separated by 16 bytes.
- A byte write at a computed base plus 28.
- Reads of the first two consecutive 32-bit words of a region, with the address 12 bytes from its base passed onward.
- Reads at computed addresses plus 68.

These accesses do not establish ownership, record extent, or semantic field names.

### Scratch-global accesses

The scratch global’s two zero assignments and three reads occur as follows.

**First assignment.** After the fourth secondary-result clearing group, the routine assigns zero to the scratch global. A long call, byte-write, and word-processing sequence follows.

**First read, N1.** Much later, immediately after a word store derived from a masked dependency result, the routine captures the scratch global. Seven calls follow before a word store writes N1 shifted left by five at a separately returned value scaled by four plus 20.

The early clear does not determine N1. Once captured, N1 supplies that later store even if a dependency subsequently changes the global.

**Second assignment.** After later two-word-region processing, a byte write from a captured word shifted right by 22, and a five-call group, the scratch global is explicitly assigned zero again.

**Second read, N2.** Five calls follow that assignment. Their final result determines a word-zero destination at four times that result plus 20. After that word store, the routine captures the scratch global as N2.

Another five calls precede the second selector-global read and a byte write of N2’s low byte. Later calls consume shifted forms of N2. A subsequent byte write uses the low byte of N2 logically shifted right by 22.

**Third read, N3.** After that shifted-byte write and five more calls, the routine reads a word at 64 times the captured third selector-global value. Let **Q** be that word. It writes Q at 4Q + 20, then reads the scratch global again. This fresh read supplies the captured basis 33,554,432N3. Five calls intervene before Q is written at that basis plus 20.

N3 is not a reuse of N2. Neither the second zero assignment nor the N2 snapshot establishes N3.

### Three selector-global reads

The selector global is read at three distinct positions:

1. **D1:** During the long byte-processing phase, after a five-call group. Zero is written directly at D1 + 17. D1 is then retained for later arguments, including a left shift by two, and for a later byte read at 2D1 + 1 whose result selects another zero-byte destination.
2. **D2:** After the second scratch assignment, the N2 capture, and the following five calls. The low byte of N2 is written directly at D2 + 17.
3. **D3:** Nine calls after the D2 write. The low byte of N2 shifted logically right by 22 is written at D3 + 17. After five further calls, the routine reads the word at 64D3 described above.

D2 and D3 are separate reads despite sharing a role in paired writes. D3 remains captured for the later word read; the global is not freshly read for that address.

### Three fixed-word reads

The fixed word at numeric address 68 is read separately three times:

1. After reading a word from a captured region and shifting it left by ten, the routine writes byte value 8 at that region’s base plus 17. It then reads the fixed word for the second argument of the next call.
2. After that call and four further calls, byte value 5 is written at the same captured base plus 17. A fresh fixed-word read supplies the second argument of the next call.
3. Much later, after the late scratch-global processing and further calls and byte writes, a dependency returns a value **U**. A fresh fixed-word read supplies a 32-bit store at 8U + 20.

The first two values are not reused for the third store. Between the second and third reads are substantial observable activity and both later scratch reads.

Subsequent processing reads another word at a computed value plus 68 and copies it to a separately returned destination scaled by four plus 20. That computed-address read is not automatically the fixed-word read, even if addresses happen to coincide.

### Published state and terminal loop

Later, a returned unsigned 32-bit value is shifted logically right by 18 and assigned once to the published-state global. The assigned numeric value is at most 16,383. The same captured value is passed three times to the next call; another call follows before a zero-byte write selected by a fresh read at address 1.

The global’s lasting contents are not established. Its storage width and overlap remain unresolved. Additional right shifts by 19 of values already shifted right by 18 yield zero for a 32-bit unsigned original value.

After more calls and word stores, the routine reads the byte at address 1 and writes the low byte of a dependency result shifted left by two at the selected value plus 17.

It then repeats unconditionally:

- A five-call group uses the current shifted result and the captured selector shifted left by 18.
- A fresh byte read at address 1 selects a byte write.
- A second five-call group begins with the first group’s last result shifted left by two.
- The second group’s final result, shifted left by two, becomes the next forwarded value.

The intervening byte write uses the low byte of the loop-entry value shifted right by 22 on the first iteration. Its source is set to zero after the second call group, so later such writes are zero. The separately refreshed forwarded value need not be zero.

No exit condition or return follows.

## Side effects

The routine directly reads and writes memory at byte, halfword, and word widths. Its side-effect boundary extends far beyond P.

Observable ordering includes separate global reads, repeated stores, captured values retained across calls, and fresh reads performed after calls. A later clear does not erase an earlier observed write. Failure need not roll back completed effects.

No allocation, release, ownership transfer, locking, interrupt masking, or cleanup is directly established. Dependencies may have additional effects, but neither preservation nor modification of globals or pointed-to memory may be assumed.

No thread-safety, atomicity, idempotence, or stable final-state guarantee is established.

## Dependencies

The only supplied opaque function identity is F-e559c048edfb. No recursive call to it is established.

Indirect targets have no supplied opaque dependency IDs. Their identities and contracts are **documented_only**; assigning service names or invented stable identities would add unsupported information.

The unresolved boundary includes computed call targets, zero through four explicitly represented arguments, ordinary results, secondary result state, and apparent two-component results. Similar target-construction patterns do not prove dependency identity or complete argument lists.

No dependency is assumed to return valid storage, preserve globals, own an address, or release memory.

## Acceptance examples

These are conditional static trace requirements, not executed tests.

1. **Opening order.** With returning calls and accessible destinations, V is first stored as a halfword at 2P, then S at P. All subsequent opening pairs retain their counts and order.

2. **Distinct basis values.** If the three ordered basis reads yield 1, 2, and 3, the six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This example does not assume how the differing reads arise.

3. **Zero P.** If P is zero and opening calls return, opening stores target zero. No rejection path is represented.

4. **Captured first scratch read.** If N1 is `0x12345678`, the later shifted word store writes `0x468ACF00` under 32-bit bit-vector interpretation, even if a dependency changes the scratch global after capture.

5. **Late scratch reads differ.** If N2 is `0x00C000AB`, its two direct selector-global writes carry bytes `0xAB` and 3. If N3 later equals 1, its separate destination basis is `0x02000000`, giving destination `0x02000014` for Q.

6. **Selector-global changes.** If D2 is 100 and D3 is 200, their byte destinations are 117 and 217. The subsequent word read uses address 12,800 from captured D3, not a new selector-global read.

7. **Fixed-word changes.** If the three fixed-word reads differ, the first two values reach their respective calls and the third reaches the later word store. One cached value cannot replace them.

8. **Selector reread.** If an ordinary byte selector changes from 3 to 7 across intervening calls, the fresh selection targets 24 rather than 20.

9. **Terminal distinction.** A loop-entry source of `0x00C00000` produces first intervening byte value 3, then zero on subsequent completed iterations.

10. **Partial failure.** A fault after earlier completed writes has no represented status conversion or rollback.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and incoming-register requirements.
- Dependency identities, effects, result conventions, and address lifetimes.
- Original instruction-level arithmetic and shift semantics.
- Endianness, alignment, mappings, volatility, and concurrency rules.
- Global storage widths and overlap relationships.
- Intended subsystem and meaning of low-address accesses.
- Behavior excluded from the supplied representation.

These uncertainties do not make the visible global-access counts, ordering, or captured-versus-fresh distinctions unknown.

## Evidence

**Established static evidence:** The supplied representation shows the explicit interface, additional incoming state, indirect calls, width-specific accesses, three basis reads, five reset-clears, two scratch zero assignments and three reads, three selector-global reads, three fixed-word reads, one published-state assignment, and an unconditional terminal loop.

**Inferred intent:** Repeated clearing and paired writes may implement initialization or low-level control. No acceptance condition depends on that interpretation.

**Limitations:** Warnings identify removed unreachable regions and overlapping global symbols. They constrain completeness and object-boundary claims without supplying missing semantics.

No runtime tests have been performed. No executable, dependency body, or memory map was examined.
