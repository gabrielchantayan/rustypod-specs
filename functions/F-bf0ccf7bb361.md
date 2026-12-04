<!-- Trusted provenance: F-bf0ccf7bb361; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bf0ccf7bb361

## Purpose

F-bf0ccf7bb361 performs an ordered sequence of indirect calls, address-derived memory accesses, and global-state updates, followed by a loop with no represented exit. It has no represented result value.

An application-level purpose is not established. Reset, initialization, and device programming are possible interpretations, not contractual meanings. Repeated zero stores do not establish that the function clears a valid object, restores a known system state, or completes successfully.

This contract distinguishes:

- **Established static evidence:** operations, widths, ordering, and dataflow represented in the supplied material.
- **Inferred intent:** possible interpretations that do not define acceptance.
- **documented_only:** unresolved behavior requiring target, interface, or dependency evidence.

All descriptions are conditional on execution reaching the operation, preceding calls returning, and required accesses completing. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established consumption |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the represented body. |
| Second | Opaque 32-bit value | No explicit use in the represented body. |
| Third | Pointer with a represented 32-bit numeric address and signed 16-bit referent | Direct write destination; numeric basis for scaled destinations and call operands. |
| Fourth | Opaque 16-bit value | Repeated halfword-store value near entry. |

The third argument is not established as an array base. Multiplication of its numeric address by 2, 64, and 128 does not mean indexing within a known object.

The absence of explicit consumption of the first two arguments does not prove that their incoming register contents are irrelevant to unresolved dependencies.

### Additional entry state

The represented execution also consumes:

- An incoming 32-bit register value shifted left four bits for the first call.
- An incoming signed 16-bit register value shifted left five bits for early stores.
- Incoming link state used to construct the first call target.
- Secondary result-register contents after later calls.

These are unresolved interface requirements. The four arguments alone do not fully determine execution.

### Completion, validity, and ownership

There is no represented normal return, status result, or error result. Reaching the terminal loop does not constitute successful completion.

Every reached destination must support its access width, and every reached call target must be executable. No null, alignment, bounds, extent, or result-validity checks are represented. A valid two-byte object at the third argument is insufficient to establish safety for derived accesses.

No ownership transfer, retention policy, allocation, or release obligation is established. Unknown dependencies must not be assumed to preserve memory, preserve globals, or own or release any buffer.

## Behavior

### Widths and interpretation

Explicit accesses include unsigned byte loads, byte stores, halfword stores, and 32-bit loads and stores. Some call results occupy 64-bit containers whose low and high 32-bit halves are consumed separately.

Byte stores retain the low eight bits; halfword stores retain the low 16 bits. Explicit unsigned byte loads widen to values from 0 through 255.

Address arithmetic is represented through 32-bit quantities. Numerical examples below conditionally use low-32-bit address arithmetic. This is not a portable signed-arithmetic guarantee: signed overflow, signed left shifts, pointer conversion, alignment, and byte order remain documented_only.

The following independent storage labels describe roles, not application meanings:

| Label | Role in this contract |
|---|---|
| Global A | Initially read to derive zero-store destinations. |
| Global B | Explicitly assigned zero five times. |
| Global C | Initially zeroed, later captured and reloaded for distinct uses. |
| Global D | Read three times for selector/address uses. |
| Global E | Assigned a logically shifted dependency result. |

Global A is represented as a 32-bit integer source. Global C is consumed as 32-bit integer values. Exact storage widths and overlap relationships of the other recovered globals remain unresolved. In particular, Global D is not automatically equivalent to an explicit unsigned byte load.

### Entry calls and caller-derived halfword stores

Four indirect calls occur before the first explicit memory store. The first consumes twice the third argument’s numeric address and the additional incoming 32-bit value shifted left four bits. The third receives the doubled address in both visible operand positions. The second and fourth have no explicit operands.

Let **P** be the third argument’s numeric address, **V** the fourth argument, and **S** the low 16 bits of the additional incoming signed 16-bit value shifted left five bits.

The initial store sequence contains 18 ordered halfword writes:

- V at twice P, followed by S at P.
- V at 128 times P, followed by S at 64 times P.
- Three pairs of V at 128 times P followed by the low 16 bits of P shifted left seven bits at 64 times P.
- Four pairs of zero at 128 times P followed by that same shifted-address halfword at 64 times P.

Multiplicity is observable. These events cannot be replaced with final-value assignments.

No explicit read through the third argument precedes these stores. The preceding calls may nevertheless access memory.

### Three Global A reads and the first clearing boundary

After the caller-derived stores, Global A is read **three separate times before the first global-derived zero store**:

| Read order | Captured value’s destination use |
|---|---|
| First | Destinations scaled by 1,048,576 and 524,288. |
| Second | Destination scaled by 32. |
| Third | Destination scaled by 64. |

The six halfword zero stores then occur in this order:

1. At 64 times the third read’s value.
2. At 32 times the second read’s value.
3. At 1,048,576 times the first read’s value.
4. At 524,288 times the first read’s value.
5. Again at 1,048,576 times the first read’s value.
6. Again at 524,288 times the first read’s value.

There is no dependency call between these reads, but that does not justify merging represented reads. External changes, access-sensitive storage, and aliasing are not ruled out.

Global B is then assigned zero for the first time.

### Five explicit Global B zero assignments

The represented body assigns zero to Global B exactly five times:

| Assignment | Position |
|---|---|
| First | Immediately after the six Global A-derived zero stores. |
| Second | After the next four indirect calls. |
| Third | After the following eight indirect calls. |
| Fourth | After the long result-derived halfword region and its final alternating scaled zero stores. |
| Fifth | After a subsequent call sequence and twelve halfword zero stores at address zero. |

Between the first and second assignments, calls visibly consume four zero operands and later two zero operands.

Between the second and third assignments, dependency results are reused without validation, including a result paired with its eight-bit-left-shifted form and a result supplied in multiple operand positions.

The assignments establish zero only at those write events. They do not establish that Global B remains zero across calls or other potentially aliasing accesses.

### Result-derived halfword region

After the third Global B assignment, indirect calls exchange 32-bit values and low/high result halves. High halves shifted left 16 bits repeatedly become address-building values.

The explicit halfword effects include:

- Stores at twice a constructed address.
- Stores at that address plus its low 24 bits logically shifted right 14 bits.
- Stores at the constructed address itself.
- Stores at 256 times a constructed address plus a later dependency result, followed by stores at the scaled address without that result offset.
- Repeated pairs at identical destinations.
- Later destinations derived from masked or logically right-shifted versions of a prior address.

Some stored values come from earlier captures rather than the immediately preceding call. One offset-store value is obtained by masking a constructed value to 30 bits, shifting right 20 bits, then left 15 bits before halfword narrowing.

Under the conditional 32-bit interpretation, a value formed by a 16-bit left shift has a zero low halfword. Further left shifts followed by halfword narrowing therefore yield zero in several stores. That arithmetic does not remove the stores.

Near the end of this region, a dependency result’s low halfword is written repeatedly at derived destinations. Alternating zero stores follow at destinations scaled by 8,388,608 and 4,194,304 from an address’s upper half. Global B’s fourth zero assignment follows.

### Explicit address-zero and secondary-result stores

The following call region uses explicitly zeroed address-building captures. It culminates in **twelve distinct halfword zero stores at address zero**, followed by Global B’s fifth zero assignment.

These are not guarded null-input cases. If address zero is inaccessible, later behavior need not occur; no recovery path is represented.

After further calls, another result-derived destination receives zero at twice its address and at the address itself. Four subsequent groups use secondary result-register destinations:

- The first three groups each perform four halfword zero stores, alternating doubled and original addresses.
- The fourth performs two such stores.

The validity and calling-convention status of these secondary results remain documented_only.

Global C is then explicitly assigned zero.

### Byte-selected and 32-bit state effects

A long region interleaves dependency calls with unsigned byte reads, selector-based byte writes, and 32-bit accesses.

An explicit unsigned byte selector followed by a destination displacement of 17 selects numeric addresses 17 through 272. This is not an established object-relative offset. Some selectors instead come from globals whose widths are unresolved; the byte-selector range must not be applied to those without further evidence.

Byte write values include:

- Low bytes of dependency-derived values.
- Low bytes of 32-bit memory reads.
- Shifted portions of captured 32-bit values.
- Explicit zero.

Calls frequently intervene before another selector read at the same calculated address. A later zero write may therefore target a different destination.

The 32-bit effects include stores at scaled result addresses plus 20, stores of captured address-derived values, and reads used to form later destinations or call operands. Repeated displacement 20 does not establish a shared record layout.

Other established layouts include:

- Byte-store pairs at a calculated base plus 17 and plus 1, in that order.
- A two-word read region at a calculated base and base plus 4, with base plus 12 passed to calls. No extent or ownership guarantee follows.
- A byte write at a calculated address plus 28.
- A byte field assigned 8 and later 5, with dependency calls between those assignments.

For expressions containing both a selector load and a source-word load, both reads precede the associated store. Their mutual evaluation order is not independently established unless a separate capture makes it explicit.

### Global C captures and reloads

Global C has this explicit access sequence:

1. **Initial zero assignment:** after the secondary-result halfword groups, before the long byte-selected region.
2. **First read:** after a later 32-bit store of a masked-and-shifted value. This read is captured before intervening calls. A subsequent 32-bit store at four times a dependency result plus 20 uses the captured value shifted left five bits.
3. **Second zero assignment:** much later, after another byte-write region.
4. **Second read:** after five intervening calls and an explicit 32-bit zero store. This value is captured before additional calls.
5. **Third read:** later, after a Global D-derived word read and associated word store. This fresh Global C value is multiplied by 33,554,432 to form a destination basis.

The second captured value supplies a byte write through Global D, call operands including left shifts by two and a logical right shift by six, and a later byte write using its logical right shift by 22.

The third read’s scaled destination is retained across calls before a 32-bit store at that destination plus 20.

Neither an earlier zero assignment nor an earlier capture substitutes for these later reads.

### Three Global D reads

Global D is read three times, with distinct lifetimes:

| Read | Established uses |
|---|---|
| First | Selects a byte zero-store destination at the captured value plus 17. After calls, the same capture supplies repeated call operands, a fourfold-scaled call operand, and a byte-load address equal to twice the capture plus 1. |
| Second | Occurs after Global C’s second read and additional calls. Selects a byte destination at its value plus 17, receiving the low byte of the captured Global C value. |
| Third | Occurs after further calls. Selects another byte destination at its value plus 17, receiving the low byte of the captured Global C value logically shifted right 22 bits. After another call group, this same Global D capture supplies a 32-bit read address scaled by 64. |

The word loaded using the third capture is written at four times its own value plus 20. Global C’s third read follows that store.

These are three global reads, not one stable selector reused throughout. The byte read at twice the first capture plus 1 is also a separate memory access, not another read of Global D.

### Address 68 reads and later calculated access

Fixed-address 32-bit storage at numeric address 68 is read three separate times:

- After the calculated byte field is assigned 8, the first read supplies an operand to an indirect call.
- Five calls later, the byte field is assigned 5. The second address-68 read supplies an operand to the next call.
- Much later, a third address-68 read supplies a 32-bit store at eight times a dependency result plus 20.

The first two reads are separated by dependency invocations and a byte write. They are not interchangeable captures.

After the third fixed-address read and store, the corresponding dependency result is masked to 30 bits and logically shifted right 20 bits. Following another five-call group, a **distinct 32-bit read at that calculated value plus 68** supplies a store at four times a newer result plus 20.

The calculated addition ranges from 68 through 1,091 under this width interpretation. Even when it equals 68, it remains a later, distinct access.

### Final global update and terminal loop

Later, a dependency result logically shifted right 18 bits is assigned to Global E. Subsequent calls consume the captured shifted result, not a demonstrated reread of Global E.

The remaining pre-loop sequence includes fresh byte reads from address 1, selector-based zero writes, and additional 32-bit stores.

Immediately before the loop, an unsigned byte is read from address 1. The low byte of a dependency-derived value is written at that selector plus 17.

Each loop iteration contains:

- Five indirect calls before the next selector read.
- A fresh unsigned byte read from address 1.
- A byte write at the newly selected address plus 17.
- Another five indirect calls.
- Preparation of the next iteration’s first operand from the final call result shifted left two bits.

The first call also consumes the previously captured selector shifted left 18 bits.

The first loop-body byte write uses bits 22 through 29 of the captured pre-loop value. Its value source is then explicitly set to zero, so later iterations write zero. Destinations can still vary because the selector is reloaded.

No exit condition, timeout, cancellation, or return is represented.

## Side effects

Established effects are the explicit memory reads and writes, global accesses, and indirect calls described above.

Ordering, multiplicity, and capture lifetimes are contractual features of the representation. In particular:

- Global A’s three reads precede its six derived zero stores.
- Global B has five explicit zero-write boundaries.
- Global C and Global D reloads remain distinct from earlier captures.
- Fixed address 68 is read separately at each represented occurrence.
- Calls remain between surrounding accesses.
- Loop selector reads continue even after stored values become zero.

No transaction, rollback, cleanup-on-failure, synchronization, or reentrancy guarantee is established. Earlier effects may remain if a later call or access prevents progress.

## Dependencies

The supplied mapping identifies F-bf0ccf7bb361 but supplies no opaque function IDs for the indirect callees. No callee identity is invented, and similar target-construction patterns are not treated as proof of a shared dependency.

Visible call shapes range from no explicit operands to four operands. Consumed results include 32-bit values, paired 32-bit halves, and secondary result-register contents.

These shapes do not establish verified calling conventions. Dependency contracts for global preservation, memory effects, ownership, exceptions, non-returning behavior, and validation are documented_only.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial stores

For P = 0x1000, V = 0x1234, and additional incoming signed 16-bit value 1, assuming entry calls return:

- The first stores are 0x1234 at 0x2000 and 0x0020 at 0x1000.
- Subsequent scaled destinations are 0x80000 and 0x40000.
- The later shifted-address halfword is zero.
- All 18 stores remain distinct events.

### Independent Global A reads

If the first, second, and third reads yield 1, 2, and 3 respectively, the six halfword zero-store addresses are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Deriving every destination from 1 would not preserve the represented dataflow.

### Global C capture versus reload

If Global C’s first read yields 3 and a subsequent dependency changes it to 9, the specified later shifted-value store still receives 96 from the capture. A later explicit reread must consume the then-current storage value instead.

### Distinct Global D selections

If Global D’s second read yields 7 and its third yields 9, their byte destinations are 24 and 26. The subsequent scaled word read uses address 576 from the third capture, not address 448 from the second.

### Fixed and calculated word reads

If the two call-feeding address-68 reads yield different values, each call receives its corresponding read. If the later calculated addition is 1, the distinct calculated read occurs at address 69, not address 68.

### Terminal-loop values

For captured pre-loop value 0x00C00000, the first loop-body byte write is 3; later iterations write zero. Each loop-body destination uses a fresh address-1 selector read.

### Access failure

If address-zero stores are prohibited, execution may stop before later globals, calls, and the terminal loop. No error result or cleanup behavior is established.

## Uncertainties

The following remain **documented_only**:

- Complete entry state and verified calling convention.
- Indirect dependency identities and contracts.
- Reliability of recovered control flow.
- Signed arithmetic, pointer conversion, byte order, and alignment semantics.
- Global storage widths and overlap relationships where not established.
- Ordinary-memory versus device-memory interpretation.
- Access permissions, concurrency, and externally changing storage.
- Allocation, retention, release, and reentrancy behavior.
- Application meaning and concrete reachability of the terminal loop.

These unknowns do not erase explicitly represented accesses or justify replacing reloads with earlier captures.

## Evidence

This contract uses only the supplied static representation. Embedded comments, symbolic meanings, prior prose, and reviewer feedback are not independent authority.

The representation establishes the described access events, widths where explicit, capture-versus-reload distinctions, call/result dataflow, five Global B zero assignments, and unconditional terminal loop. Recovery warnings and unresolved register inputs limit stronger conclusions.

No implementation inspection, dependency inspection, runtime execution, or testing has been performed. No snapshot hash or independently verified provenance is asserted.
