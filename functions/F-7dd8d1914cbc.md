<!-- Trusted provenance: F-7dd8d1914cbc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7dd8d1914cbc

## Purpose

F-7dd8d1914cbc performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, followed by unconditional repetition.

No domain-level purpose is established. The access pattern does not prove initialization, device control, command submission, or manipulation of a conventional object layout. Address-like values and repeated stores do not establish whether the destinations are ordinary memory, device registers, or another mapped resource.

The supported contract is conditional on execution reaching each operation:

- The first direct effect is a byte write, before any represented dependency call.
- Dependency outputs influence later arguments, addresses, and stored values.
- An early optional phase depends on whether the low 30 bits of a 32-bit result are zero.
- Later phases include ordered byte, 16-bit, and 32-bit accesses.
- Shared locations are read separately at specific points; intervening calls are not known to preserve them.
- The terminal phase has no exit condition.
- No normal return, returned status, or recovery path is represented.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First | Signed 32-bit integer | Supplies the first byte-write destination and two equal arguments to the first call. |
| Second | Opaque 32-bit value | No explicit use appears in the represented body. |
| Third | Address of 16-bit storage, handled through 32-bit address arithmetic | Its numeric address is captured, shifted, multiplied, and passed to dependencies. No buffer length is supplied. |
| Fourth | Opaque 16-bit value | Supplies data for an early group of halfword stores. |

The third input is not used merely as an array base. Validity of the original address does not establish validity of its scaled destinations.

The second input's absence from explicit expressions does not prove machine-interface irrelevance: dependency signatures and implicit argument channels are incomplete.

### Implicit inputs and shared locations

Execution additionally depends on an incoming byte-valued machine state, incoming control-address state, dependency outputs, and memory contents.

This contract assigns descriptive labels to shared storage without asserting disjointness:

| Label | Established role |
|---|---|
| G-H | A represented 32-bit shared value captured before the branch-related byte write. |
| G-S | A represented 32-bit scalar evaluated three times before six halfword zero stores. |
| G-A | Shared storage explicitly assigned zero at five points. Its underlying width is not independently established. |
| G-B | Represented 32-bit shared state assigned zero twice and read three separate times. |
| G-C | Shared destination assigned an unsigned dependency result shifted right by 18. Its underlying width is not independently established. |
| G-D | A shared scalar read directly three times during later byte-write phases. Its declared width is unavailable. |
| G-E | A represented 32-bit shared value read separately for two call arguments and a later word store. |

Aliasing among these locations, explicit inputs, and computed destinations is unresolved. The labels do not confer ownership or stability.

### Completion, validity, and errors

The represented interface has no return value or normal return path. If the terminal repetition is reached and its operations continue completing, the invocation does not return.

There is no represented argument validation. Execution requires all reached call targets and memory accesses to be supported by the environment. This includes accesses at address zero and byte reads at address one.

No explicit allocation, release, ownership transfer, or lifetime extension appears. Passing an address to a dependency does not establish whether that dependency retains, modifies, or releases associated storage.

Fault delivery, alignment requirements, address-zero semantics, and dependency failure behavior are **documented_only**. No returned error code, rollback, or recovery branch is established.

## Behavior

### Widths and arithmetic

Direct accesses have widths of 8, 16, or 32 bits. Some dependency outputs are represented as 64-bit quantities and separated into low and high 32-bit portions. Whether those portions constitute one logical result or separate output channels is unresolved.

Byte and halfword stores retain the low 8 and low 16 bits respectively. Explicitly unsigned right shifts are logical. Endianness is not established.

Numerous address expressions involve signed multiplication, signed left shifts, or conversion between pointers and 32-bit integers. Portable overflow and negative-input semantics cannot be inferred. Any interpretation that reduces address arithmetic modulo \(2^{32}\) is an additional machine-arithmetic assumption, not a general language-level guarantee.

Access order matters independently of final contents. Repeated equal stores remain distinct operations. A shared read cannot be replaced with an earlier captured value merely because an earlier assignment wrote zero.

### Entry and early calls

The first operation attempts to store the incoming implicit byte at twice the first input's numeric value.

The first indirect call follows that write. Its two explicit arguments are equal: each is the first input shifted left by 12. The target is derived from incoming control-address state by adding `0xffe`; its validity and calling convention are unresolved.

A long ordered chain of indirect calls follows. Many results are forwarded after a two-bit left shift. At an early boundary, a result determines a byte destination through a three-bit left shift, followed by a call receiving two copies of that result shifted left by 14.

These boundaries are not pure computations. Dependency side effects can affect subsequent calls and memory accesses.

### Low-30-bit conditional phase

An unsigned 32-bit dependency result controls the early conditional phase. The relevant order is:

1. G-H is read and captured.
2. The implicit incoming byte is written at the branch result shifted left by three.
3. The low 30 bits of the branch result are tested.

The extra call sequence executes exactly when masking with `0x3fffffff` produces zero. The first call on that path explicitly receives zero. Later in that sequence, the captured G-H value is forwarded after a two-bit left shift.

G-H is not re-read for that use. Thus a branch-related byte write that aliases G-H occurs after the capture, not before it. Calls between capture and forwarding likewise do not cause an explicit reload.

Following the conditional phase, further dependency calls and computed byte writes occur. These include additional three-bit-shift destinations, a destination using a 23-bit left shift, and a call explicitly receiving two zero arguments.

### First halfword group

Let P be the captured numeric address of the third input, and V the fourth input's 16-bit value. Subject to the arithmetic limitations above, the first substantial halfword group contains 18 stores:

- V at twice P, then the low 16 bits of P shifted left by 15 at P.
- V at 128 times P, then that same shift-derived halfword at 64 times P.
- Three further pairs: V at 128 times P, followed by the low 16 bits of P shifted left by seven at 64 times P.
- Four further pairs: zero at 128 times P, followed by the seven-bit-shift-derived halfword at 64 times P.

Consequently, the 128-times-P destination receives four V-valued stores followed by four zero stores. Each retains its corresponding intervening store at 64 times P.

### Three G-S reads and six zero stores

After that group, G-S is evaluated three separate times before the first of the following six stores. No dependency call separates these three evaluations.

Their uses differ:

| Read order | Use of the captured value |
|---|---|
| First | Supplies the final four store destinations. |
| Second | Supplies the second store destination, scaled by 32. |
| Third | Supplies the first store destination, scaled by 64. |

The six 16-bit zero stores occur at these destinations, in order:

- 64 times the third observed value.
- 32 times the second observed value.
- 1,048,576 times the first observed value.
- 524,288 times the first observed value.
- The same two first-value-derived destinations again, in that order.

One stable scalar can describe these destinations only under an additional stability assumption. Absence of intervening calls does not establish such stability for externally changing or specially mapped storage.

### Further halfword phases and G-A clearing

G-A is explicitly assigned zero at five points across the halfword-related phases. Calls and other accesses separate these assignments; none establishes that G-A remains zero afterward.

Subsequent halfword destinations depend on dependency results and additional output channels. Established address relationships include:

- A base formed by shifting a 32-bit output left by 16.
- Stores at twice that base.
- Stores at the base plus an offset obtained from its low 24 bits shifted right by 14.
- Stores at 256 times a computed base.
- A dependency-returned offset added to that scaled destination, followed by a store at the unoffset destination.

The low-24-bit extraction alone has range 0–1023. For a base formed by a 16-bit left shift, ordinary 32-bit bit-vector arithmetic narrows that offset to multiples of four from 0 through 1020. Platform access validity remains unresolved.

Several data expressions become zero after halfword truncation under that same bit-vector interpretation. This does not make all writes in the phase zero: other stores retain dependency-derived halfwords or a mask-and-shift-derived value.

A later phase explicitly fixes its address-producing intermediates to zero and performs twelve 16-bit zero stores at the resulting address-zero destinations. No guard skips them.

Further dependency outputs supply addresses for additional zero-valued halfword pairs. One output supplies a single pair; subsequent additional output channels supply repeated pairs, with the final channel supplying one pair. These outputs do not establish ownership, allocation, or address validity.

### Selector-based byte accesses and word fields

A large later phase repeatedly reads an unsigned byte selector and writes a byte at the selector's numeric value plus `0x11`.

For these explicitly byte-valued selectors, destinations range from `0x11` through `0x110`, inclusive. The selector is an absolute address component, not an established object pointer.

Stored data includes:

- Low bytes of dependency-derived shifted results.
- Low bytes of 32-bit memory reads.
- Bytes obtained by logically shifting retained unsigned values right by 22.
- Explicit zeros.

Selectors are frequently re-read after calls, including when a later zero store follows an earlier nonzero store. The later destination need not match the earlier one.

Some 32-bit reads supply data from offset `0x04`, while other accesses use offsets `0x14` and `0x44`. Dependency calls may receive addresses advanced by `0x0c`. These relationships do not establish a complete record type, array extent, or ownership model.

The phase also contains many 32-bit stores at computed bases plus `0x14`, byte stores at offsets `0x01` and `0x11`, and a byte store at offset `0x1c`. Two direct byte stores to one base's `0x11` offset write 8 and later 5, with calls between them.

### Distinct direct shared reads

The following chronology supplements the selector behavior; these direct reads must not be hidden behind a generic selector description.

**G-D:** Its first direct read occurs during the long byte-write phase. The observed value, converted for 32-bit use, supplies a zero-byte destination at value plus `0x11`. After intervening calls, that captured value also participates in arguments and a separate byte read at twice the value plus one.

G-D is read directly a second time much later, after G-B's second clear, a computed word zero store, and a G-B read. The second G-D value supplies the destination for storing the low byte of that captured G-B value.

After further calls, G-D is read directly a third time. This new value supplies the destination for storing the low byte of the captured G-B value shifted right by 22. Following additional calls, the third G-D observation also determines a 32-bit read at 64 times its value.

These three G-D reads are separate. Because its declared width is unavailable, the destination range established for explicit byte selectors cannot automatically be applied to G-D.

**G-E:** Its first direct read supplies the second explicit argument of a call after the direct byte store of 8. Following intervening calls and the direct byte store of 5, G-E is read again for another call's second argument.

Much later, after additional calls and byte accesses, G-E is read a third time as the data for a 32-bit store at eight times a dependency result plus `0x14`. These are not uses of one cached observation.

A subsequent word read at a computed offset plus `0x44` is a separate access. It is not necessarily another read of G-E.

### Complete G-B chronology

G-B has two explicit assignments and three direct reads:

| Event order | Established behavior |
|---|---|
| Initial assignment | G-B receives zero before the long byte-write phase. |
| First read | After many calls and a computed word store, G-B is captured. Following more calls, that captured value shifted left by five is stored at four times a dependency result plus `0x14`. |
| Second assignment | G-B receives zero again after later selector-based writes and calls. |
| Second read | Five calls follow that assignment; a computed 32-bit zero store then occurs, followed by a fresh G-B read. |
| Third read | After further calls, the second and third G-D reads, another call group, and a computed word store, G-B is read again to form a later store destination. |

The second G-B observation supplies the two G-D-directed byte writes described above: first its low byte, then the low byte after a logical right shift by 22.

Before the third G-B read, a 32-bit value is loaded from 64 times the third G-D observation. That loaded value is stored at four times itself plus `0x14`. Only then is G-B read again.

The third G-B observation is multiplied by `0x02000000` and captured as an address component. Following five further calls, the previously loaded word is stored at that component plus `0x14`.

Neither clear permits replacing later G-B reads with zero. The intervening calls and computed stores are not known to preserve G-B or avoid aliasing it.

### Final state updates and repetition

A later unsigned 32-bit dependency result is shifted right by 18 and assigned to G-C before subsequent calls. The assigned numeric value lies between 0 and 16,383; it is not a guaranteed final state.

Further zero-based selector reads, word stores, and calls precede the terminal repetition. Its index is explicitly zero, so the selector read at 32 times that index plus one is a byte read at address one.

Before entering the repetition, the low byte of a dependency result shifted left by two is stored at selector plus `0x11`. That shifted value is also retained separately.

Each iteration:

- Begins with a call receiving the current shifted result and the previous selector shifted left by 18.
- Performs further ordered calls.
- Re-reads the byte selector at address one.
- Writes the low byte of the retained value shifted right by 22 at the newly selected destination.
- Performs additional calls that produce the next shifted result.

At the end of the first iteration, the separately retained value becomes zero. Therefore the specified retained-value byte write is zero from the second iteration onward. Its destination still depends on a fresh selector read.

No loop exit is represented.

## Side effects

Direct effects include computed-address writes of all three widths, repeated identical stores, address-zero halfword stores, selector reads, word reads, and the shared-state accesses detailed above.

There is no represented transactional boundary, synchronization, rollback, or restoration mechanism. Earlier effects are not specified to be undone if a later call or access fails.

Dependency effects may include further reads, writes, allocation, release, or non-returning behavior. None of those effects is established or excluded by the apparent arguments.

## Dependencies

F-7dd8d1914cbc is the only supplied opaque function ID. No opaque IDs are supplied for the indirect dependency targets; this contract does not invent canonical identities or equate them with F-7dd8d1914cbc.

For each unresolved dependency, the following remain **documented_only**:

- Target identity and calling convention.
- Complete arguments and output channels.
- Return behavior and failure behavior.
- Shared-state preservation and aliasing effects.
- Ownership, retention, allocation, and release.

A call displaying no explicit arguments is not proven argument-free. Calls separating shared accesses remain effect boundaries; they cannot be treated as preserving globals without additional evidence.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Entry ordering

With first input 3 and incoming byte `0xA5`, the first attempted access writes that byte at address 6. If execution continues, the first call receives two arguments of 12,288. No dependency call precedes the initial write.

### Conditional capture survives an aliasing write

Suppose G-H yields a captured value and the branch-related byte destination overlaps G-H. The capture occurs before that byte write. On the taken path, forwarding uses the captured value shifted left by two, not a reload of overwritten storage.

A branch result of `0x40000000` takes the optional phase; a result of 1 skips it. Under modulo-\(2^{32}\) shift interpretation, the former attempts the preceding byte write at address zero.

### Three scalar observations remain distinct

If successive G-S reads yield 1, 2, and 3, the six zero-halfword destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using one observation for all six destinations does not satisfy this trace unless stability is separately established.

### Separate G-E argument reads

If G-E yields one word for the call following the byte store of 8 and a different word after the intervening calls and byte store of 5, the second call receives the later observation. Its argument cannot be cached from the first read.

### G-B clears do not fix later values

If calls change G-B after its second clear, the second read captures the changed value for the later G-D-directed byte writes.

If the third G-B read yields 1, the later word destination is `0x02000014`, subject to the stated address-arithmetic interpretation. It is not forced to address `0x14` by the earlier clear.

### Fresh destinations and non-returning behavior

A selector of `0x20` gives destination `0x31`; a later selector of `0x40` gives `0x51`. A later zero write need not clear the earlier destination.

If terminal operations continue completing, repetition is indefinite. From the second iteration onward, its retained-value byte write is zero.

## Uncertainties

**Established static evidence:** represented access widths, ordering, separate shared evaluations, truncations, branch predicate, explicit assignments, and unconditional terminal repetition.

**Inferred intent:** the pattern is consistent with a stateful low-level operation. No specific application or hardware purpose is established.

**Documented_only:** actual phase reachability; function-boundary fidelity; complete call interfaces; signed arithmetic and pointer-conversion semantics; endianness; alignment; mapping behavior; unspecified shared-location widths; aliasing; concurrency; ownership; and effects inside dependencies.

Diagnostic comments and symbol labels are not independent proof of behavior.

## Evidence

This contract is derived from the supplied static function representation, independently of the prior draft's claims and reviewer assertions. The three G-S evaluations, pre-store G-H capture, distinct G-D and G-E accesses, and complete G-B chronology are supported by the represented accesses and their ordering.

No dependency bodies, executable, memory map, or runtime observations were available. No runtime tests have been performed. Acceptance examples state conditional consequences, not observed execution results.
