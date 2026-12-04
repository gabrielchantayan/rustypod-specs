<!-- Trusted provenance: F-2d0c6e52de3a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2d0c6e52de3a

## Purpose

F-2d0c6e52de3a performs an ordered sequence of indirect dependency invocations, computed-address memory reads and writes, and global-state updates, followed by an unconditional loop.

**Established static evidence:** the visible body has no normal return. Reaching its terminal loop commits execution to continued iterations unless a dependency fails to return, a memory access faults, or execution is interrupted externally.

**[INFERENCE] Intent:** repeated clearing and publication of narrowed or shifted values may form an initialization or control sequence. No particular device, object model, protocol, or application purpose is established.

This contract describes the supplied static representation, not a verified execution. Repeated accesses remain distinct events even when their addresses or values coincide.

## Interface

### Explicit inputs

| Position | Represented input | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the visible body. |
| Second | Opaque 32-bit value | No explicit use in the visible body. |
| Third | Pointer to 16-bit storage, also treated as a 32-bit numerical address | Supplies call arguments, scaled destinations, and truncated store values. |
| Fourth | Opaque 16-bit value | Supplies the initial halfword publications. |

Let **P** mean the third argument’s numerical address and **V** the fourth argument. These are contract labels, not source identifiers.

The third argument is not used as a conventional bounded array pointer. A valid two-byte object at P is insufficient: destinations include numerical multiples of P.

The absence of explicit uses of the first two arguments does not establish their irrelevance to the executable calling convention. Indirect dependencies have incompletely represented interfaces.

### Implicit inputs and storage roles

Execution also depends on incoming machine state, including a return-address-related value and another incoming register value; unresolved dependency results and secondary register outputs; and computed-address memory.

The following descriptive labels distinguish global roles without assigning application semantics:

- **Initial address global:** read three times before a six-store clearing sequence.
- **Reset-associated storage:** explicitly cleared at several setup boundaries.
- **Auxiliary storage:** explicitly cleared twice and separately read three times.
- **Address-like global:** read at three distinct publication points.
- **Supervisor-associated storage:** receives an unsigned dependency result shifted right by 18.

Declarations are incomplete. The arithmetic uses word-sized values, but the full declared widths and overlapping storage extents of these globals are **documented_only**.

### Outputs, ownership, and preconditions

There is no represented return value or checked error result. Observable outputs are memory accesses, global updates, and dependency invocations.

No allocation, release, reference-count change, or ownership transfer is established. Passing an address to an unresolved dependency does not establish borrowing, retention, modification, or release behavior.

To reach any described event, all preceding dependencies must return and all preceding accesses must be permitted at their computed addresses and widths. Required alignment, memory mappings, executable targets, and incoming machine state are environmental preconditions. The routine visibly validates none of them.

## Behavior

### Widths, arithmetic, and observation order

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and addresses, and results represented as 64 bits. Byte and halfword stores retain only their destination widths. Unsigned byte reads yield 0 through 255.

A represented 64-bit result is sometimes separated into low and high 32-bit portions. This establishes result propagation, not whether the actual dependency returns one scalar or independent register values.

Address multiplication is numerical scaling, not demonstrated array indexing. Multiplication by two does not mean advancing one halfword from a base object.

Unsigned 32-bit reductions and logical right shifts support bit-level deductions. Some multiplications and left shifts instead involve signed expressions; overflow and signed-left-shift behavior remain **documented_only**. Bit-vector consequences below are conditional on the target realizing the corresponding 32-bit operations.

Access order matters. Calls, overlapping storage, earlier stores, or asynchronous actors may change memory between reads. Distinct reads cannot be replaced by one capture. Conversely, an explicitly retained value is not a fresh global read merely because calls intervene.

### Entry calls and argument-derived halfword publications

Indirect invocations precede the first explicit data-memory store. The first target depends on incoming return-address-related state. Later targets use code-associated values and fixed displacements. Several returned words are multiplied by four and passed onward.

Before the first stores, calls also receive doubled forms of P and a form of the additional incoming register value shifted left by four. No visible status check governs progression.

The initial store sequence is:

| Store group | Destination and 16-bit value |
|---|---|
| Opening stores | At 2P: V; then at P: the narrowed value of P shifted left by 15. |
| First pair | At 128P: V; then at 64P: the narrowed value of P shifted left by 15. |
| Next three pairs | At 128P: V; then at 64P: the narrowed value of P shifted left by 7. |
| Final four pairs | At 128P: zero; then at 64P: the same retained shift-by-seven value. |

There are eight ordered pairs after the opening stores. Repetition cannot be collapsed to final contents.

Under a 32-bit bit-vector interpretation, narrowing P shifted left by 15 retains P’s least significant bit in bit 15. Narrowing P shifted left by seven retains its low nine bits in bits 7 through 15.

### Three-read global clearing

The initial address global supplies **three separate reads**, all before the first clear:

1. The first read supplies a retained value for the four later repeated clears.
2. The second read supplies the destination scaled by 32.
3. The third read supplies the first clear destination, scaled by 64.

The six ordered 16-bit zero stores are:

| Order | Destination |
|---|---|
| 1 | Third read × 64 |
| 2 | Second read × 32 |
| 3 | First read × 1,048,576 |
| 4 | First read × 524,288 |
| 5 | First read × 1,048,576 |
| 6 | First read × 524,288 |

The final four destinations use the first retained value, not additional reads. Nothing establishes that the three reads return equal values, even though no dependency invocation intervenes.

Reset-associated storage is then cleared. Subsequent setup interleaves further clears with calls receiving zeros, earlier results, shifted results, and separated result halves. A clear before a call does not establish the global’s value after that call.

### Dependency-derived halfword updates

Further call sequences form address quantities primarily by shifting dependency-produced words left by 16.

The visible halfword operations include:

- Stores at twice a derived address and at the derived address itself.
- Stores at the derived address plus its low 24 bits logically shifted right by 14.
- Repeated writes to twice an address, separated by another store.
- Four later publication batches using destinations scaled by 256.

Within each of those four scaled batches, the offset destination is written first: 256 times the derived address plus a dependency-produced offset. The unoffset destination, 256 times that same address, is written afterward. Even if the destinations alias, both stores remain observable.

Values include zero, retained earlier halfwords, narrowed shifted addresses, and an extracted field shifted into a halfword’s high bit. The first of the four batches uses such an extracted field at its offset destination; the later offset writes explicitly use zero. The unoffset writes narrow a shift by eight, except that one batch narrows a shift by ten.

Many narrowed values become zero under the bit-vector interpretation because their address sources already have zero low 16 bits. That does not remove the writes.

The phase finishes with further stores through a reduced address, repeated pairs at a retained derived address, and four clears alternating between two scaled destinations. Reset-associated storage is cleared again.

### Explicit zero-address stores and secondary outputs

A later sequence explicitly reduces its address-producing quantities to zero. Under the literal represented dataflow, it performs **twelve separate 16-bit zero stores at address zero**, followed by another reset-associated clear.

These are not guarded null-pointer cases. No rejection, fallback, or recovery is visible.

Subsequent calls provide another address and several secondary register outputs. The body clears halfwords at each such address and twice that address, with repeated pairs for several outputs. Their provenance, validity, and dependency-level meaning are unknown.

Auxiliary storage is then explicitly assigned zero through arithmetic whose input is explicitly zero.

### Byte-selected publication and computed word storage

A long publication phase alternates indirect calls with byte and word accesses.

For the recurring **byte-selected** pattern, an unsigned byte is read from a computed source address. Its value becomes an absolute numerical base, and the destination is that value plus 0x11. Consequently:

- Destinations range from 0x11 through 0x110 inclusive.
- Addition occurs after widening; a selector of 0xFF does not wrap the destination to 0x10.
- No separate object base is established.
- A later clear rereads selector memory and may target a different destination.

Source addresses vary. They include scaled dependency results, scaled retained quantities plus one, and addresses derived from earlier byte values. Publications use low bytes of scaled results or loaded words; later writes use zero or extracted upper fields.

Associated word operations use four-byte reads and stores at computed destinations, frequently a scaled quantity plus 0x14. Scale factors vary. Neither the recurring 0x14 offset nor the byte offsets establish a validated structure layout.

Later accesses include direct byte writes at retained bases plus 0x11 and plus one. These do not read a selector to choose the final destination and therefore are not subject to the selector pattern’s 0x110 upper bound.

### Ordered global interactions

The following global reads are distinct from the initial three-read clearing sequence.

**First address-like read.** During the long byte-publication phase, the address-like global is read and converted to a word-sized unsigned quantity. Zero is written directly at that captured value plus 0x11. The capture then supplies dependency arguments. After intervening calls, a byte is read at twice the retained value plus one and selects another zero-store destination. This is not another read of the global.

**First auxiliary read.** Later, after a computed word store and direct byte publications, auxiliary storage is read once and captured. Calls intervene before the capture shifted left by five is stored as a 32-bit word at four times a later dependency result plus 0x14. The stored value comes from that retained first auxiliary read.

**Later explicit auxiliary clear and second read.** Still later, auxiliary storage is explicitly cleared. A call sequence follows; then a computed word destination is cleared. Only afterward is auxiliary storage read for the second time. This read is not known to return zero.

Following additional calls:

- The address-like global is read for the **second** time.
- The low byte of the retained second auxiliary value is written directly at that fresh address-like value plus 0x11.
- Dependencies receive forms of the retained auxiliary value, including shifts left by two and right by six.
- After another call sequence, the address-like global is read for the **third** time.
- The low byte of the second auxiliary capture shifted right by 22 is written at this new address-like value plus 0x11.

The second and third address-like reads may differ. Neither may reuse the first capture.

**Third auxiliary read and retained destination.** After further calls, a 32-bit word is read at 64 times the retained third address-like value. Call this loaded word **W**. W is stored at four times W plus 0x14.

Auxiliary storage is then read for the **third** time. This fresh value multiplied by 33,554,432 supplies a retained destination base. After intervening calls, W is stored at that base plus 0x14. The destination does not use either earlier auxiliary capture and is not recomputed from a later global read.

### Distinct fixed-address and extracted-address word reads

Four word-read events require separate treatment:

| Event | Ordered behavior |
|---|---|
| First fixed read | After a direct byte store of 8 at a retained base plus 0x11, a 32-bit word is read at address 0x44 and passed to a dependency. |
| Second fixed read | After intervening calls and a direct byte store of 5 at that same retained byte destination, address 0x44 is read again for another dependency argument. |
| Third fixed read | Much later, a fresh word read at 0x44 supplies a 32-bit store at eight times a new unsigned dependency result plus 0x14. |
| Extracted-address read | After additional calls, a fresh word is read at an extracted value plus 0x44 and stored at four times a later dependency result plus 0x14. |

The last address uses the third event’s unsigned dependency result, masked to its low 30 bits and logically shifted right by 20. The extracted value ranges from 0 through 1,023; the read address ranges from 0x44 through 0x443.

Thus the fourth read is not necessarily at 0x44. Even when the extracted value is zero, it remains a separate read after intervening calls. None of the four values may be substituted for another merely because addresses coincide.

### Supervisor publication and terminal loop

An unsigned dependency result shifted right by 18 is written to supervisor-associated storage. The resulting value ranges from zero through 16,383 and is also passed onward. Subsequent dependencies need not preserve the global.

Another unsigned result is later reduced by the same shift. Shifting either reduced 14-bit value right by 19 necessarily gives zero.

Before the terminal loop, a retained address-producing value is explicitly zero. An unsigned byte is therefore read at address one, and the low byte of a dependency result scaled by four is written at that selector plus 0x11.

Each loop iteration:

- Begins with a call receiving the current scaled result and the current selector shifted left by 18.
- Performs additional calls before rereading the unsigned byte at address one.
- Writes a byte at the newly selected address plus 0x11.
- Makes further calls that produce the next iteration’s scaled result.

The first iteration’s publication uses the initial scaled value logically shifted right by 22 and narrowed to a byte. Its separate retained publication source is then explicitly set to zero. Every later iteration reaching that publication writes zero, although the destination may change with each selector reread.

No timeout, cancellation check, completion notification, or normal exit appears.

## Side effects

Established effects comprise ordered dependency invocations; 8-, 16-, and 32-bit memory accesses; repeated global clears; publication of a reduced word to supervisor-associated storage; and indefinite loop activity.

There is no visible rollback. A later fault or nonreturning dependency can leave earlier effects intact.

No atomicity, synchronization, reentrancy, or interrupt-safety guarantee is established. Overlapping global symbols and computed destinations prevent assuming independent storage. Repeated equal-valued stores and repeated reads remain separate events when access count, ordering, or special-memory behavior is observable.

## Dependencies

No indirect dependency has a resolved opaque function ID in the supplied mapping. F-2d0c6e52de3a is the only identified function. Dependency identity is therefore **documented_only**; no source-symbol or guessed identity is substituted.

Visible invocation shapes include no displayed arguments, one through four displayed arguments, word results, paired-word results, and secondary register outputs. These shapes do not establish complete calling conventions or equivalence between targets.

No unresolved dependency is assumed to preserve globals, selectors, passed memory, or retained storage. Nor is it assumed to return normally, own or release memory, or report failure through any particular result. Dependency effects must be considered before interpreting subsequent reads.

## Acceptance examples

These are conditional static criteria, not runtime results. Each assumes execution reaches the events, accesses are permitted, and the stated arithmetic interpretation applies.

### Initial halfword values

If P’s low nine bits equal one and V is 0x1234, the opening stores publish 0x1234 at 2P and 0x8000 at P.

Across the eight later pairs, writes at 128P contain 0x1234 four times and then zero four times. Writes at 64P contain 0x8000 once and 0x0080 seven times. Aliasing may alter final contents, not the ordered store events.

### Independent initial global reads

If the three initial address-global reads return 2, 3, and 4 respectively, the zero-store destinations are, in order:

256; 96; 2,097,152; 1,048,576; 2,097,152; 1,048,576.

Using one captured value for all six destinations would violate the read and destination requirements.

### Independent auxiliary and address-like reads

If the three auxiliary reads yield 1, 0x004000AB, and 3:

- The first retained capture supplies a later word-store value of 32.
- The second supplies byte publications 0xAB and 1, despite the preceding explicit auxiliary clear.
- The third supplies destination 0x06000014 for the later store of W.

If the address-like global’s second and third reads yield 0x200 and 0x300, those two direct byte publications target 0x211 and 0x311. The subsequent W read uses address 0xC000, derived from the retained third address-like capture.

### Fresh fixed-address reads

If the first two reads at 0x44 return different words, the respective dependencies receive those different words.

If the third fixed read supplies another word, that fresh word is copied to its computed destination. If the dependency result used for extraction is 0x00400000, the subsequent extracted-address read occurs at 0x48, not 0x44.

### Selector boundaries and loop transition

A selector of 0x20 targets 0x31; a selector of 0xFF targets 0x110. Successive selectors of 3 and 7 target 0x14 and 0x18, so a later zero publication need not clear the earlier destination.

For an initial loop publication source of 0x00C00000, the first iteration publishes byte 3. Later iterations publish zero through freshly read selectors.

### Reduction and failure

A supervisor-publication source of 0xFFFFFFFF produces 0x00003FFF at the explicit global write, without guaranteeing its persistence across calls.

An unmapped required access at zero, one, or another computed destination has no specified error-return conversion. No visible recovery path handles it.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention, implicit inputs, dependency identities, and dependency semantics.
- Global declarations, overlap extents, and address-like global conversion details.
- Endianness, alignment requirements, memory-map meanings, and fault handling.
- Signed arithmetic overflow and signed-left-shift behavior.
- Ownership, lifetime, concurrency, and asynchronous mutation rules.
- Completeness of the supplied representation and contents of reported omitted regions.
- Application meanings of clearing, publication, supervision, or initialization.

These unknowns do not erase established separate reads, retained captures, access widths, or visible ordering. The unconditional visible loop also does not establish that a real execution reaches it.

## Evidence

This contract is based solely on the supplied static body. No dependency inspection, implementation access, runtime execution, or tests were performed.

Established evidence includes explicit memory-access widths, three initial address-global reads, three auxiliary reads, three address-like global reads, distinct fixed and extracted-address word reads, dependency-result propagation, global updates, and the unconditional terminal loop.

Reports of omitted unreachable regions and overlapping global symbols are limitations, not proof of omitted behavior or exact alias layout. Acceptance examples are conditional deductions. No snapshot hash or trusted publication provenance is asserted.
