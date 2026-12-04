<!-- Trusted provenance: F-4bfabafd1b45; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4bfabafd1b45

## Purpose

F-4bfabafd1b45 performs a finite sequence of indirect calls, calculated-address memory accesses, and global updates, followed by an unconditional repeating phase. No normal return is visible.

**Established static evidence:** Its observable behavior includes ordered 8-bit, 16-bit, and 32-bit accesses; addresses derived from an input pointer’s numeric representation; destinations supplied by call results; distinct snapshots of global storage; and selector-mediated byte writes.

**Inferred intent:** Repeated clearing and paired writes could serve initialization or device-control purposes. Neither interpretation establishes an application-level operation, successful reset, or valid device protocol.

The contract describes the supplied representation, not a conventional buffer API. Normal completion of the finite prefix, reachability of the loop, and the behavior of indirect dependencies remain unresolved.

## Interface

### Declared inputs

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the visible body. |
| Second | 32 bits | No explicit use in the visible body. |
| Third | Pointer converted to 32-bit integers | Supplies a direct halfword destination and numeric operands for other destinations and payloads. |
| Fourth | 16 bits | Supplies repeated initial halfword payloads. |

The third input is not established to identify an array. Scaling its numeric address by 2, 64, or 128 does not describe ordinary successive-element access. Its signed-halfword pointer annotation does not establish signed application data; its initial direct access is a write.

Additional required entry state includes:

- A link-related value determining the first indirect target.
- A 32-bit incoming register value shifted left by four for the first call.
- A signed 16-bit incoming register value used in early halfword payloads.
- Global and addressable memory state.

The four declared arguments therefore do not establish a complete independently callable interface. The actual calling convention is **documented_only**.

### Outputs, preconditions, and errors

No explicit return value, success status, or normal return is represented.

Normal execution requires every reached target to be callable and every reached address to support the specified access width. No visible null, bounds, alignment, or indirect-target checks enforce these requirements.

There is no explicit error-reporting, rollback, or recovery path. A fault or nonreturning dependency may interrupt execution after earlier effects have occurred. Invocation is not established to be atomic.

## Behavior

### Widths, notation, and observation boundaries

Addresses and most scalar calculations are represented at 32 bits. Halfword, byte, and word accesses are respectively 16, 8, and 32 bits. Some calls produce represented 64-bit results split into low and high 32-bit portions.

The following are specification labels:

- **P:** numeric representation of the third input.
- **H:** fourth input’s 16-bit pattern.
- **R:** additional incoming 16-bit register state.
- **low8** and **low16:** truncation to the indicated width.
- **Initial-address global:** the 32-bit global read before the first global-derived clearing stores.
- **Selector global:** the later global directly supplying byte-write address operands.
- **Auxiliary global:** another global explicitly cleared and later reread.
- **Clear-control global:** storage repeatedly assigned zero.
- **Final-control global:** storage assigned a logically right-shifted call result.

These labels do not establish independent storage. The supplied material warns of overlapping global symbols.

Fixed-width conclusions below assume the represented 32-bit bit-pattern interpretation. Signed overflow, signed left shifts, and integer-to-address conversion are not independently defined by this material. Machine semantics are **documented_only**.

Ordering refers to distinct represented events. Where a single expression combines a payload read and selector read, the representation does not necessarily establish their machine-level evaluation order. Both reads precede the resulting store.

### Entry and initial halfword writes

Four indirect calls precede the first explicit memory store:

1. A call receiving twice P and the additional incoming 32-bit state shifted left by four.
2. A call with no explicit arguments.
3. A call receiving twice P in both shown argument positions.
4. Another call with no explicit arguments.

The first target depends on incoming link-related state. No result is checked for success before the stores begin.

If these calls return, the ordered 16-bit stores are:

| Sequence | Destination and payload |
|---|---|
| First | At twice P, store H. |
| Second | At P, store low16 of R shifted left by five. |
| Third and fourth | At 128 times P, store H; then at 64 times P, store low16 of R shifted left by five. |
| Next three pairs | At 128 times P, store H; then at 64 times P, store low16 of P shifted left by seven. |
| Final four pairs | At 128 times P, store zero; then at 64 times P, store low16 of P shifted left by seven. |

Repeated stores are separate events. They cannot be replaced by final memory contents without potentially changing device-memory behavior. Destinations need not be distinct; represented ordering also applies when they alias.

### Three initial global reads and clearing order

Before the first global-derived clearing store, the initial-address global is read **three separate times**:

- The first 32-bit read is retained for the later large-scale destinations.
- The second read supplies a destination scaled by 32.
- The third read supplies a destination scaled by 64.

The routine then performs these 16-bit zero stores:

| Order | Destination |
|---|---|
| 1 | 64 times the third snapshot |
| 2 | 32 times the second snapshot |
| 3 | 1,048,576 times the first snapshot |
| 4 | 524,288 times the first snapshot |
| 5–6 | Repeat the preceding two destinations, in that order |

Thus all three loads precede the first clearing store, but the first two stores use the third and second snapshots respectively. A single retained global value does not govern all six destinations.

No calls separate these three reads. Their equality nevertheless is not established for changing or side-effectful storage. Conversely, stores that alias the global do not retroactively change the already retained snapshots.

### Early call chains and call-derived halfwords

The clear-control global is assigned zero repeatedly, with indirect-call groups between assignments. Its designation does not prove a hardware reset.

Call groups include four-zero and two-zero argument combinations, forwarding of previous scalar results, a result shifted left by eight, and low/high portions of represented 64-bit results. No explicit branch interprets these results as success or failure.

The subsequent halfword phase repeatedly forms a 32-bit address **B** from a high result portion shifted left by 16. Relevant destinations include:

- Twice B.
- B plus the unsigned quantity obtained by masking B to 24 bits and shifting right by 14.
- B itself.
- 256 times B, sometimes plus a separate scalar call result.

The first group clears twice B, clears the masked-offset destination, stores low16 of B shifted left by two at twice B, and stores low16 of B shifted left by eight at B.

Later groups carry a previously calculated halfword into a new masked-offset destination, clear doubled destinations, and write at scaled destinations. Some repeat the doubled-address store with another store intervening.

For a represented 32-bit B formed by a left shift of 16, its low 16 bits are zero. Consequently, narrowing B, B shifted left by two, B shifted left by eight, or B shifted left by ten to a halfword yields zero.

A different payload extracts bits 20–29 of a 32-bit quantity, shifts that field left by 15, and narrows to 16 bits. Only the original bit 20 survives: the halfword is zero or hexadecimal 8000.

Later stores also use a reduced address obtained from the low 24 bits of a halfword destination shifted right by eight, and destinations derived from its upper 16 bits scaled by 8,388,608 and 4,194,304. Repeated writes remain distinct.

### Explicit zero-address phase

A later phase explicitly zeroes arithmetic state before further calls. Under the represented value flow, twelve subsequent halfword stores have numeric destination zero and zero payload.

No guard makes these accesses optional. Whether address zero is writable, device-mapped, or faulting is **documented_only**.

Following call groups provide additional halfword addresses through primary or secondary result state. The routine clears each address and its numeric double; several pairs repeat.

### Selector-mediated bytes and word relationships

A recurring byte operation reads an unsigned byte, zero-extends it, and writes a byte at the resulting numeric value plus 17. For these byte-loaded selectors, destinations range from decimal 17 through 272. They are not relative to the selector’s source address.

Selector sources include scaled call results, scaled retained values, record-derived quantities, and numeric address 1. Payloads include zero, narrowed shifted call results, low bytes of word reads, and narrowed right-shifted or masked fields.

Calls often separate a data write from a later selector reread and another write. The later selector may differ, so the two stores need not address the same byte.

The routine also writes bytes directly at calculated addresses, without a selector lookup. Examples include paired offsets 17 and 1, a calculated offset 28, and a byte assigned 8 and later 5 with calls between the assignments.

Word operations commonly use a scaled quantity plus 20. Payloads include zero, retained scalar values, scaled address-like values, and copied words. Some groups access words at offsets 0 and 4 from a calculated base and pass base plus 12 to a call. This establishes those address relationships, not a complete record layout or allocation size.

### Selector-global snapshots and their word-address consequence

The selector global is read at distinct points separated by calls:

| Snapshot | Established consumers |
|---|---|
| First | Supplies the address operand for a zero-byte store at snapshot plus 17. It is also retained for subsequent call arguments and a later byte-selector source at twice its value plus 1. |
| Second, later fresh read | Supplies the destination for a data-derived byte store at snapshot plus 17. The payload is low8 of a retained auxiliary-global snapshot. |
| Third, another fresh read | Supplies the destination for a byte store carrying low8 of that same auxiliary snapshot logically shifted right by 22. This selector-global snapshot is then retained across calls for a 32-bit read at **64 times its value**. |

The second and third reads occur after the later auxiliary-global zero assignment and intervening calls. Neither reuses the first selector-global snapshot.

Let **W** denote the word subsequently read at 64 times the third snapshot. The routine stores W at numeric address four times W plus 20. W also remains the payload for a later store whose destination is derived from a fresh auxiliary-global read.

Unlike ordinary byte-loaded selectors, the selector global’s declared width and signedness are not supplied. Its direct address operands are not independently established to lie in the 17–272 range.

### Auxiliary-global snapshot lifetimes

The auxiliary global is explicitly assigned zero early in the byte/word phase. Its important later loads have different lifetimes:

1. **Earlier retained snapshot.** A read occurs after a call-result-derived word store. Across subsequent calls, this snapshot is retained and later shifted left by five for a word payload stored at four times another call result plus 20.

2. **Fresh snapshot after the later clear.** Much later, the global is assigned zero again. Calls follow, then a calculated word destination is cleared. Only then is the auxiliary global freshly read. Further calls precede the second selector-global snapshot described above. This auxiliary snapshot supplies:
   - The low-byte payload at the second selector-global destination.
   - A call argument shifted left by two.
   - Another call argument logically shifted right by six.
   - The later byte payload logically shifted right by 22.

3. **Subsequent fresh destination snapshot.** After the third selector-global snapshot has supplied the word-read address at 64 times its value, and after W has been stored at four times W plus 20, the auxiliary global is read again. This new value is multiplied by **33,554,432** to form a retained destination base. Calls intervene before W is stored at that base plus 20.

The second snapshot supplies retained data; the third supplies a later address. Neither may be replaced with the earlier zero assignment or with another snapshot.

### Fixed and calculated word reads near hexadecimal 44

The routine separately reads the fixed word at numeric address hexadecimal 44 and forwards its contents to calls. Such reads do not imply that the word’s value equals its address or remains unchanged.

A later copy sequence distinguishes two sources:

- For a 32-bit call result **Q**, a fresh word read from fixed address hexadecimal 44 is stored at eight times Q plus 20.
- The routine retains **K**, obtained by masking Q with hexadecimal 3FFFFFFF and logically shifting right by 20.
- After intervening calls produce another destination operand, it reads a word at **K plus hexadecimal 44** and stores that word at four times the new operand plus 20.

K ranges from 0 through 1,023. The calculated source therefore ranges from hexadecimal 44 through hexadecimal 443, subject to the represented address model. It equals fixed address hexadecimal 44 only when K is zero. Word alignment is not guaranteed.

### Final updates and repeating phase

A scalar result logically shifted right by 18 is assigned to the final-control global, giving a value from 0 through 16,383. This assignment does not establish a privilege transition or operating-system request.

The remaining prefix includes fresh selector reads from numeric address 1 and calculated word stores. Immediately before the loop, a call result shifted left by two becomes the current payload. A selector byte is read from address 1, and low8 of the payload is stored at selector plus 17.

Each loop iteration then:

- Calls dependencies using the current payload and the retained selector shifted left by 18.
- Rereads the selector byte at address 1.
- Stores low8 of a separate retained payload logically shifted right by 22 at the new selector plus 17.
- Executes further calls.
- Obtains the next current payload from a call result shifted left by two.
- Sets the separate retained payload to zero.

The first iteration’s right-shifted byte can be nonzero. Corresponding writes from the second iteration onward are zero. Clearing that retained state does not force the next current call-derived payload to zero.

The pre-loop low-byte write is not represented as repeating inside the loop. No exit condition or normal return follows.

## Side effects

Direct effects include ordered byte, halfword, and word accesses; global assignments and fresh global reads; and an unbounded sequence of calls and selector writes if execution continues normally.

No explicit allocation or release operation is identifiable. This does not establish that dependencies allocate nothing, release nothing, retain no pointers, or preserve any global.

Ownership transfer, borrowing duration, pointer retention, synchronization, concurrency guarantees, and device-access semantics are **documented_only**. Aliasing may connect calculated destinations, selector sources, and global storage.

## Dependencies

F-4bfabafd1b45 is the only resolved opaque function ID supplied. No distinct dependency identities are established for the indirect targets.

Dependencies consume explicit arguments and potentially implicit execution state. Their scalar, paired, and secondary results feed later addresses, payloads, and calls.

Repeated target-construction patterns do not establish a common dependency identity. Calls with no explicit arguments are not established to be pure. No dependency is assumed to preserve globals, preserve memory, own or release passed storage, or return normally.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Three initial snapshots:** If the initial-address reads yield 1, 2, and 3, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order, provided all accesses are valid.

2. **Aliased initial destinations:** If input-derived destinations coincide, all specified halfword writes still occur in order. Observing only the final value is insufficient.

3. **Byte selector:** A byte selector of 200 directs its store to decimal address 217, regardless of where the selector was read.

4. **Selector-global snapshots:** If the three relevant reads yield 3, 9, and 12, their direct byte destinations are 20, 26, and 29. The third snapshot additionally selects a word read at address 768, not 192 or 576.

5. **Auxiliary data snapshot:** If the second auxiliary snapshot is hexadecimal 00400003, its two byte payloads are 3 and 1. An intervening global change does not replace the retained payload.

6. **Fresh auxiliary address:** If the subsequent auxiliary snapshot is 2, the later retained-W store targets decimal 67,108,884, under valid fixed-width address interpretation.

7. **Calculated word source:** If Q is hexadecimal 00100000, K is 1. The calculated copy reads at hexadecimal 45, not hexadecimal 44; successful execution additionally requires support for that word address.

8. **Zero-address access:** An unmapped address zero may fault during the zero-derived phase. Silently skipping those writes is not equivalent behavior.

9. **Terminal writes:** A pre-loop payload of hexadecimal 00400000 permits a first loop right-shifted byte of 1. Later corresponding payloads are zero, while future first-call payloads remain call-derived.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and actual execution boundaries.
- Indirect target identities, result conventions, and side effects.
- Signed arithmetic, address conversion, alignment, endianness, and memory mapping.
- Width and signedness of globals not explicitly declared in the supplied material.
- Global overlap, aliasing, ownership, lifetime, and concurrent modification.
- Machine-level read ordering within compound expressions.
- Faults, interrupts, nonlocal transfers, and real-environment loop reachability.

The unconditional represented loop is established. Real-world uninterrupted execution is not.

## Evidence

This contract uses only the supplied static representation. The prior draft and reviewer feedback are not independent behavioral authority.

Static inspection supports the access widths, initial write sequence, three initial global reads, distinct selector-global snapshots, retained auxiliary-global payload and address snapshots, calculated word source at a masked offset plus hexadecimal 44, and unconditional terminal loop.

Notices concerning removed unreachable regions and overlapping globals limit completeness and storage interpretation; they do not establish additional behavior.

No implementation access, dependency inspection, runtime execution, or tests have been performed. No acceptance example is claimed as observed output.
