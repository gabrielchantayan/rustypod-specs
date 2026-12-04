<!-- Trusted provenance: F-66bbffa09efb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-66bbffa09efb

## Purpose

F-66bbffa09efb performs an ordered sequence of indirect calls, shared-state accesses, and memory writes, then enters a loop with no represented exit. Direct accesses include 8-bit byte operations, 16-bit halfword stores, and 32-bit word operations. Many destinations are formed by scaling numeric addresses rather than by ordinary buffer indexing.

**Established static evidence:** the supplied representation contains no normal return, explicit validation branch, or explicit error-reporting path. If execution reaches the final loop and every invoked dependency returns normally, execution continues indefinitely.

**Inferred intent:** the repeated clears and updates could serve initialization followed by continuing control or status work. No device, protocol, application purpose, or coherent object model is established.

The contract preserves unusual address calculations and repeated accesses. It does not replace low-address operations with null checks or reinterpret numeric address multiplication as conventional pointer-relative indexing.

## Interface

### Explicit inputs and output

| Input | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to a signed 16-bit element, also converted to a 32-bit integer | Supplies a direct halfword destination and numeric seeds for shifted or multiplied destinations and call arguments. |
| Fourth | Opaque 16-bit value | Supplies data for the initial halfword stores. |

No return value or normal completion is represented.

The third input is not established as an array. Providing one writable halfword at that address is insufficient: the function also accesses addresses numerically equal to multiples of that address.

The unused appearance of the first two inputs does not establish their machine-level irrelevance to unresolved dependencies. The actual calling convention is not supplied.

### Additional incoming state

Three incoming execution-state quantities affect the visible body:

- A continuation-related value contributes to the first indirect target.
- Another incoming 32-bit quantity supplies a left-shifted opening argument.
- An incoming signed 16-bit quantity supplies initial halfword data after a left shift.

These quantities are not initialized by the body and are not among the four explicit inputs. The explicit signature therefore does not determine the complete invocation state.

### Preconditions

For execution to progress through a reached operation:

- Its indirect target must be executable under the actual entry and calling conventions.
- Its memory accesses must be supported at their represented addresses and widths.
- Dependency-produced addresses and secondary outputs must designate storage suitable for their subsequent uses.
- Any target-specific alignment requirements must be met.
- Referenced storage must remain accessible throughout its use.

The function visibly enforces none of these conditions. Address zero and other low addresses must not be rejected solely by importing an unrelated host-platform memory model.

### Widths and arithmetic

The representation distinguishes 8-bit, 16-bit, 32-bit, and 64-bit quantities. Some 64-bit call results contribute separately through their low and high 32-bit halves. Secondary outputs outside an ordinary return value also affect later behavior.

“Low byte” and “low halfword” mean truncation to 8 and 16 bits respectively. Byte selectors are unsigned and are zero-extended before address calculation.

For conditional arithmetic examples, a **32-bit bit-vector interpretation** means that shifts and multiplication retain the low 32 bits. This is not an unconditional assertion of the target semantics: signed overflow, signed left shifts, and integer-to-address conversions remain unresolved.

Endianness, alignment-fault behavior, and the physical widths of some named shared objects are not established.

## Behavior

### Opening calls and initial halfword writes

Four indirect calls precede the first explicit store.

The first receives twice the numeric third-input address and the additional incoming 32-bit value shifted left by four. The second has no represented explicit arguments. The third receives twice the third-input address in both represented argument positions. The fourth again has no represented explicit arguments.

The first target depends on incoming execution state; later target expressions in this opening sequence use constants. All four calls are observable boundaries with unresolved effects.

For the initial stores, let:

- **P** be the numeric third-input address.
- **D** be the fourth input.
- **H** be the low halfword of the incoming signed 16-bit quantity shifted left by five.
- **T** be the low halfword of P shifted left by seven.

The initial store trace has 18 halfword writes:

| Portion | Ordered destinations and data |
|---|---|
| Opening pair | D at twice P, then H at P |
| Next pair | D at 128 times P, then H at 64 times P |
| Three repeated pairs | D at 128 times P, then T at 64 times P |
| Four repeated pairs | Zero at 128 times P, then T at 64 times P |

No dependency call intervenes within this trace. Repeated writes remain separate operations even if destinations coincide, arithmetic wraps, or the memory map aliases them.

### Three shared-seed reads and six zero stores

Immediately after those writes, a shared 32-bit address seed is read **three times**, in this order:

| Read | Use |
|---|---|
| First | Captured and retained for all four later large-scale destination calculations |
| Second | Used to prepare the destination equal to 32 times that read value |
| Third | Used for the destination equal to 64 times that read value |

The six ensuing stores are all 16-bit zero stores. Their destination order is:

1. The destination derived from the **third** read, scaled by 64.
2. The prepared destination derived from the **second** read, scaled by 32.
3. The retained **first** read, scaled by 1,048,576.
4. The retained first read, scaled by 524,288.
5. The retained first read, scaled by 1,048,576 again.
6. The retained first read, scaled by 524,288 again.

Thus, the value retained for the large-scale calculations is captured **before** the other two reads, not afterward. All three reads precede these six stores, and no explicit dependency call intervenes.

The three observations must not be replaced by a single read without an external guarantee that such coalescing preserves behavior. The representation does not establish stable shared memory, ordinary-RAM semantics, or absence of external changes.

### Shared clears and dependency-derived halfword groups

The next phase repeatedly clears a shared object and invokes indirect dependencies. Some represented arguments are zero; others are shifted forms of earlier results. A later read of shared storage is not determined solely by a preceding clear because dependencies can intervene.

Several results are represented as 64 bits. High halves contribute to shifted address seeds; low halves are passed onward. A single 32-bit result cannot substitute for these paired dependencies.

Recurring halfword groups use a seed formed by shifting a dependency-produced 32-bit quantity left by 16. Destinations include:

- Twice that seed.
- The seed itself.
- The seed plus its low 24 bits shifted right by 14.
- 256 times the seed.
- A dependency-produced displacement plus 256 times the seed.

Data include zero, low halfwords of shifted seeds, a halfword retained from an earlier group, and a masked-and-shifted value derived from an earlier seed. Some destinations are written repeatedly within a group. Some groups have calls between their early stores and later displacement-dependent stores.

Under the conditional 32-bit interpretation, a seed formed by shifting left by 16 has a zero low halfword. Its low-halfword values after further left shifts by two, eight, or ten are also zero. This simplifies certain **data values**, not the existence or order of the stores.

One masked transformation retains the low halfword after shifting a masked seed right by 20 and then left by 15. Under that interpretation, its result can be zero or 0x8000; it is not necessarily zero.

Later, a derived destination uses the earlier seed’s low 24 bits shifted right by eight. Stores through that destination and the original seed include a truncated dependency result, retained halfword data, and repeated zeros. Further zero-store pairs use the earlier seed shifted right by 16 and then scaled by 8,388,608 and 4,194,304.

### Twelve constant-zero halfword stores

A subsequent phase explicitly establishes zero-valued quantities that remain the visible seeds for the following stores despite intervening calls.

The represented sequence contains **twelve 16-bit stores**, all with destination zero and data zero:

| Portion | Store pairs | Destination forms before zero substitution |
|---|---:|---|
| Repeated pointer-like pair | 2 | Twice the zero pointer-like seed, then the seed itself |
| First scaled pair | 1 | Zero seed scaled by 256, then by 128 |
| Large-scale pair | 1 | Zero seed scaled by 134,217,728, then by 67,108,864 |
| Additional scaled pairs | 2 | Zero seed scaled by 256, then by 128 |

These six pairs are not ten stores and are not a single effective clear. No represented conditional bypass treats zero as a sentinel.

Whether address-zero stores are executable in the actual environment is **documented_only**. The representation alone does not resolve whether these accesses reflect meaningful low-address storage, an incomplete entry convention, or reconstruction limitations.

After this phase, another dependency-produced pointer-like result receives a zero halfword at twice its numeric value and then at its own value. Four subsequent groups use secondary outputs as destinations. The first three groups each perform two zero-write pairs; the fourth performs one. An ordinary single-return-value interface does not account for these secondary outputs.

### Byte selectors and word fields

The next extensive phase interleaves dependency calls with byte and word accesses.

A recurring selector operation reads one unsigned byte from a computed address, zero-extends that byte, adds 17, and writes one byte at the resulting numeric address. Consequently, the destination lies from 17 through 272 before memory-map aliasing. The selector is neither a pointer-sized load nor an 8-bit destination calculation.

Selector-derived byte data include:

- Zero.
- The low byte of a shifted dependency result.
- The low byte of a 32-bit memory read.
- The low byte of an unsigned saved value shifted right by 22.
- Bytes obtained from other masked and shifted 32-bit values.

Selectors are repeatedly reread after calls. A later reread uses the then-current memory state; no callee preservation guarantee permits substituting an earlier selector.

Many word accesses use a scaled numeric value plus 20 bytes. Scale factors differ, so the repeated displacement does not establish one uniform structure.

| Byte displacement | Represented use |
|---|---|
| 0 | Word read from a computed base |
| 1 | Selector-byte read and, in some groups, direct byte write |
| 4 | Word read, sometimes subsequently truncated or transformed |
| 12 | Address passed onward from a word-oriented base |
| 17 | Direct or selector-derived byte write |
| 20 | Word-field read or write |
| 28 | Direct byte write relative to a computed base |

Some direct byte updates write the same value at base plus 17 and then base plus 1. Elsewhere, base plus 17 receives 8 and later 5, with calls between them. These intermediate states are part of the represented behavior.

For compound operations involving both a selector read and a separate word read, no stronger operand-evaluation ordering is asserted than the representation establishes. Both must supply the ensuing byte store.

### Shared-state rereads and low-address word data

A second shared object is assigned a zero-derived expression, later read and shifted into word data, explicitly cleared again, and read after additional calls. Its later values cannot be replaced with zero merely because earlier assignments cleared it.

Another shared value supplies direct byte-write bases at several points. These direct-base accesses differ from selector-derived accesses: they do not universally reduce to the range 17 through 272.

A 32-bit memory datum at numeric address 0x44 is read and supplied to dependencies. It also supplies later word-store data. Another word read uses a computed displacement from that low-address region. These are memory observations, not embedded literal constants.

No general preservation relationship among the shared objects, overlapping storage, and computed destinations is established.

### Final preparation and nonterminating loop

Near the end, an unsigned dependency result is shifted right by 18 and written to shared storage before a subsequent call. A separate later dependency result undergoes the same extraction for further computation.

For 32-bit unsigned inputs, each extracted value is from 0 through 16,383. Shifting such an extracted value right by 19 yields zero. That conclusion concerns the extracted value, not a later reread of mutable shared storage.

The final preparation also includes selector reads from address 1, selector-derived zero writes, and further word writes. Immediately before the loop, another address-1 selector read determines where to write the low byte of a dependency-derived value shifted left by two.

Each loop iteration contains ten represented indirect calls. Five precede its selector read and byte write; five follow that write and produce the next shifted 32-bit value used in loop computation.

The selector is reread from address 1 on every iteration. The first iteration writes the low byte of the saved pre-loop shifted value after an unsigned right shift by 22. At the end of that iteration, the saved value used for this particular extraction becomes zero. Every subsequent iteration therefore writes zero at its newly selected destination.

Other call arguments continue to depend on results and selectors. There is no represented break, normal return, or explicit loop error check.

## Side effects

Established direct effects include ordered byte, halfword, and word writes; shared-state assignments and rereads; low-address accesses; and indirect calls.

The order and multiplicity of writes matter independently of final memory contents. Aliased storage, externally observable locations, or dependency effects can expose intermediate values.

No explicit allocation, release, ownership transfer, or restoration of entry state appears. This does not establish that dependencies allocate nothing, release nothing, retain no addresses, or preserve globals.

No normal return marks completion of borrowing or restoration of ownership. Any externally imposed lifetime contract must support every reached access and any independently established dependency retention.

The body represents no rollback, explicit failure status, exception translation, synchronization primitive, or memory-ordering operation. Effects preceding an invalid access or nonreturning dependency are not visibly undone. Reentrancy and thread safety are not established.

## Dependencies

F-66bbffa09efb is the only supplied resolved opaque function ID. No opaque dependency IDs are provided for its indirect callees; their identities cannot be verified from the supplied map.

The visible dependency boundaries include calls with no represented explicit arguments, calls with one to four represented arguments, ordinary word results, paired 64-bit results, and secondary outputs used as addresses or integer data.

The following dependency properties remain **documented_only**:

- Target identity, validity, and whether different target expressions resolve to the same dependency.
- Complete argument lists and calling conventions.
- Meaning and availability of paired or secondary outputs.
- Memory and global-state effects.
- Allocation, release, retention, and ownership behavior.
- Fault behavior and whether a call returns normally.

Repeated target-expression patterns do not establish shared semantics. No dependency is classified as an allocator, reset operation, hardware accessor, serializer, or delay routine.

## Acceptance examples

These examples are conditional static expectations, not executed tests. They assume execution reaches the relevant phase and its accesses are supported.

1. **Opening order.** With normally returning opening dependencies, all four calls precede the first explicit store. That store writes the fourth input as a halfword at twice the third-input address; the next writes through the third input itself.

2. **Initial truncation.** If the incoming signed 16-bit quantity is −1, its shifted initial halfword is 0xFFE0 under the 32-bit bit-vector interpretation. The operation remains a 16-bit store.

3. **Shared-seed read order.** Suppose the three ordered shared-seed observations yield 1, 2, and 3. The six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Capturing the retained seed after the other reads would not satisfy this trace.

4. **Repeated initial writes.** If the scaled third-input destinations are externally observable locations, all four final zero/T pairs occur. Retaining only their final memory contents does not preserve the trace.

5. **Twelve zero-address stores.** If the constant-zero phase is reached and address-zero halfword stores are supported, twelve zero halfwords are stored there, preserving all six pairs. Skipping null destinations or issuing only ten stores is not accepted.

6. **Unsigned selector arithmetic.** A selector byte of 255 produces destination 272. The addition is not truncated to one byte, and the selector is not interpreted as a loaded pointer.

7. **Mutation across calls.** If a dependency changes a selector or shared object between represented reads, the later read observes the changed value. Earlier loads and clears do not establish preservation.

8. **Direct state transition.** Where the represented direct offset-17 byte receives 8 and later 5, the intervening calls occur between those writes. Replacing the sequence with a single write of 5 loses an observable transition.

9. **Loop transition.** If the saved pre-loop shifted value is 0xFFC00000, the first loop extraction stores 0xFF. Corresponding stores in later iterations are zero; their destinations can still change with address-1 selector reads.

10. **No normal completion.** Once the final loop is reached, continued normal dependency returns produce continued iterations, not a success result or normal return.

## Uncertainties

The following remain **documented_only**:

- Complete machine-level entry convention and hidden incoming state.
- Accuracy of the apparent function boundary and represented reachability.
- Indirect dependency identities and contracts.
- Target semantics for signed overflow, shifts, and address conversions.
- Endianness, alignment, permissions, and externally observable memory-access semantics.
- Physical shared-object widths and overlapping-storage relationships.
- Complete application-level layout or purpose.
- Meaning and validity of low-address operations.
- Whether a dependency faults or transfers control permanently.
- Whether the final infinite loop is intended service behavior.

These uncertainties do not remove the established three-read order or the twelve explicitly represented zero-address halfword stores. They limit claims about actual execution and intended meaning.

## Evidence

This contract is based solely on static inspection of the supplied representation. Embedded comments, labels, the prior draft, and reviewer feedback are not independent authority for behavior.

The source representation establishes three separate shared-seed observations before the six ensuing zero stores, with the first observation retained for the four large-scale calculations. It also establishes six two-store pairs in the constant-zero halfword phase, totaling twelve stores.

Other supporting evidence comprises explicit access widths, repeated stores, dependency-result dataflow, separate uses of paired result halves, secondary outputs, shared-state rereads, and an unconditional final loop.

No runtime tests, executable traces, dependency inspection, or implementation-access checks have been performed. Conditional arithmetic claims state their width assumptions; unresolved behavior remains documented rather than assigned guessed semantics.
