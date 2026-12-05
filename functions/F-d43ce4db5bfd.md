<!-- Trusted provenance: F-d43ce4db5bfd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d43ce4db5bfd

## Purpose

F-d43ce4db5bfd performs a long sequence of indirect calls, computed-address memory accesses, global updates, and selector-directed byte writes, followed by an unconditional repeating call-and-write cycle.

**Established static behavior:** the supplied representation contains no normal return path. If all preceding calls return and all accesses complete, execution enters a loop with no visible exit condition. No explicit input validation, error return, or rollback is present.

**Inferred intent:** repeated clearing and field-like writes could represent initialization followed by persistent servicing. No device, protocol, subsystem, or application-level purpose is established.

This contract describes the supplied static representation. It does not establish that the recovered interface, function extent, or memory model accurately describes executable behavior.

## Interface

### Presented inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use |
| Second | Opaque 32-bit value | No explicit use |
| Third | Pointer to a signed 16-bit quantity | Numeric address used in scaled-address calculations; destination of a direct 16-bit store |
| Fourth | Opaque 16-bit value | Source for repeated initial 16-bit stores |

The third input is not used merely as an array base. Multiplying its numeric address by 2, 64, or 128 produces absolute computed destinations, not element offsets from the original pointer. The original pointed-to halfword is not explicitly read before being overwritten.

The first two inputs’ apparent nonuse does not establish that the executable ignores their incoming machine-state values.

### Additional entry state

Early operations also depend on:

- A continuation-related entry value used to form the first indirect-call target.
- An incoming 32-bit machine value shifted left by four for the first call.
- An incoming signed 16-bit machine value shifted left by five for initial stores.

These are represented environmental dependencies, not verified additional public parameters.

### Outputs and completion

There is no explicit result value or successful-return indication. Observable outputs are memory accesses, global updates, and dependency-visible calls.

Nonreturn alone does not distinguish entry into the terminal loop from a blocked dependency, fault, or nonlocal transfer.

### Preconditions

Uninterrupted execution requires executable indirect targets, compatible calling conventions, readable and writable computed addresses, and valid access alignment where required. This includes low addresses such as zero, one, and 68.

A valid ordinary buffer at the third input does not establish these conditions. No visible checks enforce them.

## Behavior

### Widths, arithmetic, and observation

The representation uses 32-bit address calculations and scalar values, 16-bit stores, 8-bit selectors and stores, and 32-bit word accesses. Some call results are represented as 64-bit quantities split into low and high 32-bit portions; this does not verify a public 64-bit return convention.

For conditional numerical examples, address arithmetic and left shifts are interpreted as 32-bit bitvector operations, discarding excess high bits. This is an analytical model, not a claim about portable signed arithmetic. Signed overflow, negative signed shifts, pointer conversion, and actual machine semantics remain unresolved.

A halfword store retains the low 16 bits; a byte store retains the low eight bits. Unsigned byte reads yield 0–255.

Access order is significant. Repeated stores remain separate operations even when they write the same value to the same address. Fresh reads must not be replaced by earlier values. Conversely, a captured value retained across calls must not be replaced by a later reread.

The following global labels are contract notation, not recovered semantic names:

| Label | Represented role |
|---|---|
| G1 | 32-bit scalar used for initial clearing addresses |
| G2 | Repeatedly cleared global view |
| G3 | Global view explicitly cleared and separately read later |
| G4 | Global value used in byte destinations and a retained word-read address |
| G5 | Global view assigned a dependency result logically shifted right by 18 |

Their physical overlap, and widths not established by their visible uses, remain unresolved.

### Initial calls and input-derived stores

Four indirect calls precede the first explicit store. The first and third display arguments; the second and fourth display none. Both argument-bearing calls receive twice the third-input numeric address. The first additionally receives the incoming 32-bit machine value shifted left by four; the third receives the already computed doubled address as its other displayed argument.

The initial halfword-store order is:

1. Fourth input at twice the third-input address.
2. Incoming signed 16-bit machine value shifted left by five, truncated to 16 bits, at the third-input address.
3. Eight pairs of stores, each targeting the address scaled by 128 before the address scaled by 64.

| Pair | Value at address scaled by 128 | Value at address scaled by 64 |
|---|---|---|
| 1 | Fourth input | Incoming signed halfword shifted left by five, truncated |
| 2–4 | Fourth input | Third-input address shifted left by seven, truncated |
| 5–8 | Zero | Third-input address shifted left by seven, truncated |

Address aliasing does not remove any operation. Later overlapping stores determine the later explicit contents, subject to the actual memory model.

### Global-derived clearing: three distinct reads

The clearing region contains **three separate reads of G1**, in this order:

1. A read captured for the final four stores.
2. A fresh read used to retain the destination scaled by 32.
3. A fresh read used to form the destination of the first store, scaled by 64.

No call or explicit store intervenes between these three reads. Nevertheless, the representation does not express a single shared capture.

Six 16-bit zero stores then occur:

| Store order | Destination source |
|---|---|
| 1 | Third G1 read, scaled by 64 |
| 2 | Second G1 read, scaled by 32 |
| 3 | First G1 read, scaled by 1,048,576 |
| 4 | First G1 read, scaled by 524,288 |
| 5 | First G1 read, scaled by 1,048,576 |
| 6 | First G1 read, scaled by 524,288 |

G2 is cleared afterward. It is cleared again at several subsequent phase boundaries. Coalescing its overlapping views into a verified object layout is not supported.

### Dependency-driven setup and halfword updates

A lengthy setup region alternates calls with result-dependent address calculations and halfword stores. Displayed arguments include zero, shifted addresses, captured values, and low or high portions of two-word results. No allocation, mapping, conversion, or device operation is established for these dependencies.

Recurring halfword destinations include:

- Twice a captured address.
- The captured address itself.
- That address plus its low 24 bits logically shifted right by 14.
- That address scaled by 256.
- A dependency-produced displacement added to the address scaled by 256.

These relationships do not establish a common object layout or interchangeable operation. One group writes zero at twice an address, zero at its masked-offset destination, a shifted-address halfword at twice the address, and then another shifted-address halfword at the address itself. Later groups differ in values and intervening calls.

Several bases originate from a 32-bit value shifted left by 16. Under the bitvector model, their low 16 bits are zero. Further shifts followed by halfword truncation can therefore produce zero even for a nonzero originating result.

Near this region’s end, explicit accesses include writes through a masked-and-shifted derivative of a captured address, repeated writes at twice that address and at the address itself, and repeated clears at two larger scalings of its upper portion.

### Explicit zero-address stores

A later group derives destinations from quantities explicitly set to zero and not visibly made nonzero before use. It contains **twelve distinct 16-bit zero stores to numeric address zero** under the stated arithmetic model.

These include repeated pairs and differently scaled expressions that all evaluate to zero. Another G2 clear follows.

Whether these accesses are valid, faulting, device-directed, or consequences of incomplete static recovery is **documented_only**. They must not be silently redirected to an unspecified valid buffer.

### Result-directed clearing

Further calls supply a primary pointer-like result and unresolved secondary machine outputs. The function clears halfwords at twice an output address and then at the output address itself. Several pairs repeat immediately.

The visible store widths and order are established; the secondary outputs’ calling-convention provenance is not.

G3 is then explicitly assigned zero through an expression based on an already-zero quantity. Later reads of G3 are not thereby fixed at zero.

### Selector-directed bytes and word fields

A substantial middle section repeatedly combines calls, byte-selector reads, byte writes, and 32-bit word accesses.

For a destination formed solely from an unsigned selector byte plus 17, the destination lies between numeric addresses 17 and 272. This is an absolute address, not an established field of a larger object.

Selector sources vary: address one, scaled dependency results plus one, retained computed bases plus one, and addresses derived from previously read selectors. A subsequent clear may reread the same selector address or use a different derived selector source. Calls can change selector memory, so a clear need not target the earlier write.

Word accesses use computed bases with offsets including 4, 12, 20, and 68. Offset 20 recurs frequently, but differing base scalings prevent inference of one coherent structure.

Other explicit effects include:

- Two same-value byte stores at offsets 17 and 1 of one captured base, in that order; another such pair occurs later.
- Byte value 8 and subsequently byte value 5 at offset 17 of a retained base.
- A byte store at offset 28 of a computed base.
- Word stores containing zero, retained selectors, scaled results, and values obtained from fresh word reads.

### G3 and G4: distinct reads and retained values

The relevant chronology is not a single reread of each global.

**Earlier G4 read.** During the selector-processing region, G4 is read and captured. Zero is written to that captured value plus 17. Following calls use the captured value in arguments and in a later selector-source calculation; they do not establish a fresh G4 read at those uses.

**First later G3 read.** After subsequent processing and a word-field update, G3 is read before a call sequence. Its captured value survives that sequence and supplies a later 32-bit store after being shifted left by five. The store destination is dependency-result-derived. Replacing this retained source with a fresh G3 read would change the represented behavior.

**Second G3 clear and read.** Much later, G3 is explicitly assigned zero again. Five calls follow, then a zero word is stored at a dependency-derived base plus 20. G3 is read afresh after that store. Intervening calls mean this second captured value is not established to equal the explicit zero assignment.

That captured G3 value is retained across another call sequence. A **fresh, second G4 read** supplies the destination base for a byte store of its low byte at G4 plus 17.

Further calls occur. A **fresh, third G4 read** is then captured, and the byte corresponding to the retained G3 value logically shifted right by 22 is written at this newly captured G4 value plus 17.

The third G4 capture is retained across five additional calls. It then supplies the address of a fresh 32-bit read at **64 times that capture**. The returned word is stored at four times its own numeric value plus 20.

**Third G3 read.** After that store, G3 is read afresh to form an address scaled by \(2^{25}\). This computed address is retained across another five-call sequence; the previously read word is then stored at that retained address plus 20.

These global reads must remain distinct. Unknown calls may modify globals. Retained captures must remain retained even if those globals subsequently change.

### Three absolute-address-68 reads and a later computed read

Three separate 32-bit reads of absolute address 68 have distinct consumers and timing:

1. **After byte value 8:** the function first reads a word through a retained base and shifts it left by ten, then writes byte value 8 at that base plus 17. A fresh word read at absolute address 68 supplies an argument to the next indirect call. Four more calls follow before the byte value 5 store.
2. **After byte value 5:** a second, fresh word read at absolute address 68 supplies an argument to the next indirect call. Additional calls and word/byte updates separate this occurrence from the third.
3. **Later word-store source:** a third, fresh word read at absolute address 68 supplies a 32-bit store at eight times a newly obtained dependency result plus 20.

For the third occurrence, that dependency result is also reduced by retaining its low 30 bits and logically shifting right by 20. This retained field lies in 0–1023.

Five calls follow the third absolute read and its destination store. A subsequent word store obtains its source from a **fresh 32-bit read at the retained field plus 68**, and writes to four times a later dependency result plus 20.

Even if the retained field is zero, making this final source address also 68, the final read remains a separate occurrence after intervening calls. None of these reads may be replaced by an earlier captured word.

### Final preparation and terminal cycle

A later unsigned dependency result is logically shifted right by 18 and assigned to G5. The represented value is therefore 0–16,383. A separately obtained result is later shifted the same way; equality is not established.

Additional selector-directed clears and word stores occur. These include a retained selector stored through a secondary-output-derived address, a zero word store, and stores of scaled dependency results. No explicit success marker appears.

Immediately before the terminal loop, the function reads the byte at numeric address one and writes the low byte of a captured dependency result shifted left by two to selector plus 17.

Each loop iteration performs:

- Five indirect calls.
- A fresh byte read at address one.
- A byte store at the newly read selector plus 17.
- Five further indirect calls.
- Capture of a new result shifted left by two for subsequent call arguments.

The first loop-body byte store uses bits obtained by logically shifting the captured pre-loop value right by 22, then truncating to eight bits. Its separately retained source becomes zero at the end of that iteration. Every later loop-body byte store therefore contains zero, assuming continued execution.

The selector is reread each iteration. Destinations need not remain constant. There is no visible exit, termination check, iteration limit, or normal return.

## Side effects

Direct effects include 8-, 16-, and 32-bit stores; global, selector, and word reads; repeated global clearing; the G5 assignment; and an unbounded indirect-call sequence.

No identifiable allocation or release establishes ownership. The third input and dependency-produced addresses have no verified ownership transfer, retention, or lifetime contract.

Dependencies may modify shared memory, allocate or release storage, invalidate addresses, block, fault, terminate, or transfer control nonlocally. Their absence from the visible body is not a preservation guarantee.

No visible locking, atomic operation, memory barrier, or reentrancy guard establishes concurrent safety or hardware transaction ordering.

## Dependencies

Only **F-d43ce4db5bfd** has a supplied opaque function ID. No opaque IDs identify the indirect callees; their identities and contracts are **documented_only**. Similar target calculations do not establish equivalent callees.

Calls display zero through four arguments. Results are consumed as 32-bit values, two-word quantities, and unresolved secondary outputs. An empty displayed argument list does not prove absence of machine-state inputs.

Later effects require preceding calls to return. No dependency is assumed to preserve globals, selectors, pointed-to memory, ownership, or address validity.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial propagation:** with fourth input 0xABCD and completing early calls, the first explicit halfword store and the first four scaled-by-128 stores contain 0xABCD. The remaining four scaled-by-128 stores contain zero.

2. **Truncation:** an incoming signed halfword of −1 produces 0xFFE0 in its shift-by-five halfword stores under the bitvector model.

3. **Absolute scaling:** third-input address 0x1000 produces initial destinations including 0x1000, 0x2000, 0x40000, and 0x80000. Validity of the first alone is insufficient.

4. **Distinct G1 observations:** if the three ordered G1 reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. If all three yield zero, six separate stores target zero.

5. **Retained G3:** if the first later G3 capture is 3 and intervening calls change G3 to 7, its specified shift-by-five word store contains 96, not 224.

6. **Retained G4:** if the third G4 capture is 9 and subsequent calls change G4, the later word read still targets address 576. It does not use the changed global value.

7. **Fresh address-68 observations:** if the three absolute reads yield 0x11, 0x22, and 0x33, the first two supply their respective calls and the third supplies its later word store. A subsequent computed read must still occur, even if its address also resolves to 68.

8. **Selector change:** selector values 3 and 9 at separate reads produce destinations 20 and 26. A later clear need not clear the earlier destination.

9. **Terminal transition:** a captured pre-loop value of 0x00400000 produces initial byte zero, first loop-body byte one, and subsequent loop-body bytes zero.

10. **Completion and faults:** completing calls and valid accesses lead to the unconditional loop, not a success return. An unwritable zero address instead encounters an access with no visible error return or rollback.

## Uncertainties

The following remain **documented_only**:

- Actual entry point, function extent, calling convention, and hidden-state validity.
- Indirect dependency identities, signatures, secondary outputs, and preservation rules.
- Global widths where unspecified, overlap, and alias relationships.
- Endianness, alignment, concurrency, and device-memory semantics.
- Actual arithmetic and pointer-conversion semantics beyond the conditional bitvector model.
- Intended layouts, ownership, subsystem purpose, and error handling.
- Whether low-address accesses reflect executable behavior or incomplete recovery.
- Whether dependencies return and whether the terminal loop is reachable at runtime.

## Evidence

Evidence consists solely of the supplied static representation and its single-entry opaque dependency map. The representation supports the described widths, distinct read occurrences, retained-value flows, explicit access order, and unconditional terminal loop.

Warnings about omitted unreachable regions and overlapping global views limit conclusions about completeness and layout. Earlier prose and reviewer feedback are not independent evidence.

No tools, implementation access, independent instruction inspection, runtime execution, or runtime tests were used. Acceptance examples are analytical conditions only. No independently verified provenance or snapshot hash is asserted.
