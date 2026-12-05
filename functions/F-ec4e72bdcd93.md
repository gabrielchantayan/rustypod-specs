<!-- Trusted provenance: F-ec4e72bdcd93; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ec4e72bdcd93

## Purpose

F-ec4e72bdcd93 performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state changes, then enters an unconditional infinite loop.

**Established static behavior:** the supplied representation contains no reachable normal return. Observable behavior consists of calls, reads, writes, and any failure or loss of progress caused by those operations.

**Inferred intent:** repeated clearing, paired halfword stores, and temporary byte-field changes suggest initialization or low-level control activity. They do not establish a device, protocol, descriptor format, or application-level purpose.

This is a **documented_only** static contract. It specifies the relationships described below, including distinct global observations and selected call boundaries. The repetitive middle region is described partly by access families rather than an exhaustive event trace; omitted call arguments and interleavings remain outside this description. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the body. |
| Second argument | 32 bits | No explicit use in the body. |
| Third argument | Address interpreted through 32-bit quantities | Direct halfword destination and numeric source for scaled addresses and call arguments. |
| Fourth argument | 16 bits | Repeated halfword-store value. |

Let \(P\) denote the third argument’s numeric address and \(V\) the fourth argument.

The third argument is not established as an array with a length. Multiplication of its numeric address determines destinations; it is not ordinary indexing within a supplied buffer.

The first two arguments’ lack of explicit use does not establish machine-level irrelevance under an unknown ABI.

### Implicit inputs and storage

Execution also depends on an incoming continuation-related value, an incoming 32-bit machine value, an incoming signed 16-bit value \(H\), dependency results, secondary machine-result values, and memory contents.

The following neutral storage labels distinguish meaningful accesses without assigning application semantics:

| Label | Established role |
|---|---|
| **Multiplier storage** | Three separately evaluated 32-bit reads provide scaled halfword destinations. |
| **Reset storage** | Receives five explicit zero assignments. Its declared storage width is unavailable. |
| **Auxiliary storage** | Receives two zero assignments and has three distinct later reads, used through 32-bit quantities. |
| **Selector storage** | Read three times; each observation contributes to a byte destination. Its declared width and extension rules are unavailable. |
| **Status storage** | Receives an unsigned dependency result shifted right by 18. |

These locations are not established to be disjoint from other accessed memory.

### Outputs, ownership, and preconditions

There is no explicit return value, success indication, error status, timeout, or cancellation mechanism.

Reaching the final loop requires every preceding dependency to return and every encountered call target and memory access to be supported. There is no single sufficient buffer-size precondition: addresses depend on incoming state, globals, loaded contents, and dependency results.

No visible operation establishes allocation, release, ownership transfer, or object lifetime. A dependency-produced address is not evidence of allocated memory or permission to release it.

## Behavior

### Widths and arithmetic

Visible memory operations include 8-bit byte accesses, 16-bit halfword stores, and 32-bit word accesses. Some dependency results are represented as 64-bit quantities and separated into low and high 32-bit halves.

Narrowing to a byte or halfword retains the low 8 or 16 bits. Unsigned right shifts are zero-filling. Result-half extraction establishes bit selection, not memory endianness.

Where examples use wrapping arithmetic, they are conditional on a 32-bit bit-vector interpretation: arithmetic retains its low 32 bits. This is not an independently verified machine specification. Signed overflow and signed left shifts in the representation do not establish portable arithmetic behavior.

All address offsets below are byte offsets.

### Entry calls and argument-derived stores

Four indirect calls precede the first direct store. The first receives \(2P\) and the incoming 32-bit machine value shifted left by four. The third receives \(2P\) twice. The second and fourth have no explicit arguments shown.

If all four return, eighteen halfword stores follow:

- First, \(V\) at \(2P\), then narrowed \(32H\) at \(P\).
- Next, \(V\) at \(128P\), then narrowed \(32H\) at \(64P\).
- Three successive pairs each write \(V\) at \(128P\), then narrowed \(128P\) at \(64P\).
- Four successive pairs each write zero at \(128P\), then narrowed \(128P\) at \(64P\).

These are separate events even when destinations or values coincide. There is no visible alignment, extent, overlap, or address validation.

### Three multiplier observations and the first clearing phases

Multiplier storage is read **three times before the associated clearing stores**, in this order:

| Observation | Subsequent use |
|---|---|
| First | Saved for the later destinations scaled by \(2^{20}\) and \(2^{19}\). |
| Second | Supplies the saved destination scaled by 32. |
| Third | Supplies the first clearing destination, scaled by 64. |

The halfword clearing order is therefore: third-observation value multiplied by 64; second-observation value multiplied by 32; then first-observation value multiplied by \(2^{20}\), multiplied by \(2^{19}\), and the same two destinations again.

There is no basis for replacing these three reads with one snapshot. Their equality requires an additional environmental assumption.

The five explicit zero assignments to reset storage occur at these ordered boundaries:

1. Immediately after those six multiplier-derived halfword clears.
2. After a four-call sequence whose explicit arguments include four zeros and, later, two saved zeros.
3. After an eight-call sequence forwarding ordinary results, including a result shifted left by eight.
4. After the extensive result-derived halfword region described next.
5. After the subsequent twelve zero-address halfword stores.

Dependencies intervene between these assignments. Each assignment establishes a zero write at that point, not preservation of zero afterward.

### Result-derived halfword region

Following the third reset-storage clear, call chains consume and forward 64-bit result halves. High halves contribute arguments shifted left by 2, 16, or 19; saved values are reused after intervening calls.

Repeated subregions form an address \(A\) from a high 32-bit result half shifted left by 16. Halfword destinations include:

- \(2A\).
- \(A + ((A \mathbin{\&} \text{0x00ffffff}) \gg 14)\).
- \(A\).
- \(256A\).
- An ordinary dependency result added to \(256A\).

Store values include zero, saved halfwords, narrowed address-derived values, and narrowed dependency results. Calls separate some accesses to related destinations.

Under 32-bit bit-vector arithmetic, \(A\) has sixteen zero low bits. Narrowing \(A\), \(A\) shifted left by eight, or \(A\) shifted left by ten therefore yields a zero halfword. This does not eliminate the store events. A different expression that masks \(A\), shifts right by 20, then left by 15 is not generally a zero halfword.

Near this region’s end, a smaller address is obtained by masking \(A\) to 24 bits and shifting right by eight. Halfword writes through that smaller address precede writes through the earlier address. A logical right shift of the earlier address by 16 then supplies paired clearing destinations scaled by \(2^{23}\) and \(2^{22}\), repeated twice.

This section describes access families and selected ordering, not every intervening call or store.

### Zero-address and secondary-result stores

After the fourth reset-storage clear, address-generating quantities are explicitly zeroed. Intervening calls do not visibly replace those saved quantities. Twelve successive halfword stores consequently have represented destination address zero and value zero.

These are zero-address accesses, not merely zero values written somewhere unspecified. No visible guard protects them. The fifth reset-storage clear follows.

A subsequent call sequence produces an ordinary result used as an address; zero halfwords are written at twice that address and at the address itself.

Four later groups use secondary machine-result values as addresses. The first three groups each write two successive pairs at twice the address and at the address. The fourth writes one pair. All these values are zero.

The ABI relationship between a secondary result and its preceding calls remains unresolved.

### Auxiliary storage: complete meaningful access sequence

After the fourth secondary-result group, auxiliary storage receives its **initial zero assignment**. A long byte- and word-access region follows.

Its remaining accesses occur in this order:

1. **Saved read before calls.** After a result-derived offset-20 word store, auxiliary storage is read into a saved 32-bit quantity. Calls intervene before that saved value, shifted left by five, is written to another result-derived offset-20 field. The global is not reread for that store.
2. **Second zero assignment.** Much later, after a word-backed byte-transfer sequence and further calls, auxiliary storage is explicitly cleared again.
3. **Post-call saved read.** A call chain follows that clear. A zero word is written at a result-derived address scaled by four plus 20, and auxiliary storage is then freshly read. This observation is saved across further calls. Its low byte and, later, its unsigned right-shift-by-22 value supply separate byte writes.
4. **Separate address-producing read.** After additional calls and a word read based on the latest saved selector-storage value, auxiliary storage is read again. This fresh observation is multiplied by \(2^{25}\) to form a saved address component. Following another call chain, a word is written at that saved component plus 20.

Neither post-clear read is established to return zero. The last read is distinct from the earlier saved observation used for byte values.

### Byte-selected writes and word fields

A recurring byte operation reads an unsigned selector byte from a computed address containing an offset of one, then writes a byte at the selector’s numeric value plus 17. Such destinations range from 17 through 272 inclusive; no object base is added.

Values include zero, a loaded word’s low byte, scaled-result low bytes, and narrowed right-shifted words. Calls often separate an initial write from a later selector reread and clearing write. The clearing destination can therefore differ from the initial destination.

Word fields commonly occur at offset 20 from bases scaled by four, eight, or sixteen. They receive zeros, saved scaled results, loaded words, and result-derived values. These patterns establish neither a structure definition nor valid index bounds.

The repetitive middle trace is not enumerated completely here. In particular, this inventory does not specify every selector-source address, outgoing argument, or interleaving.

### Saved pointers and ordered field activity

Several relationships must remain distinct despite that trace limitation:

- A pointer formed from a dependency result scaled by four is saved across multiple calls and byte writes. It is later dereferenced to obtain a word that is multiplied by 1024, producing another address. The dereference observes memory at the later time; it is not a word captured when the pointer was formed.
- Another saved base is formed from an ordinary result multiplied by 128. Intervening call chains and byte-selected accesses precede a fresh word read at this saved base. That word, shifted left by ten, is saved for later arguments.
- Immediately after that word read, the byte at saved-base-plus-17 is written with **8**. A fresh 32-bit read at numeric address **0x44** then supplies an argument to the following call.
- After the ensuing call chain, the same saved-base-plus-17 byte is written with **5**. A second, fresh read at numeric address **0x44** supplies an argument to a separate call.
- Later still, a third direct 32-bit read at numeric address **0x44** supplies a word stored at a dependency-result-derived destination scaled by eight plus 20.
- Following intervening calls, a different word is read at a **computed base plus 0x44** and copied to another offset-20 destination. It is not interchangeable with the three direct reads at numeric address 0x44.

Other established paired byte writes target a common base at offsets 17 and 1, in that order.

Later word-backed regions expose words at offsets zero and four, with base-plus-12 passed to dependencies. A word from offset zero supplies a selector-source address scaled by 1024; the low byte of the offset-four word supplies the selected write. Calls intervene before a selector reread and another byte write. In a subsequent such sequence, the offset-four word is saved and its unsigned right-shift-by-22 value supplies the later byte value.

These offsets do not establish total object extent or ownership.

### Three selector-storage observations

Selector storage is read three separate times:

1. In the long middle byte region, its converted numeric value supplies a destination at value-plus-17 for a zero byte. That observation is saved and reused in call arguments and a later computed selector-byte read; those uses do not reread selector storage.
2. After the second auxiliary clear, the post-call auxiliary read, and further calls, a fresh selector-storage observation supplies the destination for the low byte of that saved auxiliary value.
3. Following another call chain, selector storage is freshly read again. This third observation supplies the destination for the saved auxiliary value shifted right by 22 and narrowed to a byte.

The third selector observation is then retained across calls and multiplied by 64 to address a fresh word read. That loaded word supplies an offset-20 word store and later call arguments.

The 17–272 destination bound applies to explicitly unsigned-byte selectors, not automatically to selector storage: its declaration and extension behavior are unavailable.

### Status update and final loop

Near the end, an unsigned dependency result is shifted right by 18 and written to status storage. The saved shifted value is also passed to calls. A later, independently obtained result undergoes the same shift but is not visibly assigned to that storage.

Further word-field activity precedes the loop. A dependency result shifted left by two provides an initial 32-bit value. The function reads an unsigned byte at numeric address one and writes the initial value’s low byte at selector-plus-17.

Each loop iteration contains two five-call chains separated by another selector read and byte write. The first chain receives the current shifted result and the previously saved selector shifted left by 18. After that chain, address one is reread and the saved byte-source value shifted right by 22 is narrowed and written at the new selector-plus-17 destination.

The second chain produces the next result to shift left by two. At the iteration’s end, the byte-source value becomes zero. Thus the first loop write uses the initial saved value shifted right by 22; later loop writes are zero.

There is no exit condition, iteration bound, or explicit delay.

## Side effects

Direct effects are indirect calls, memory accesses, five reset-storage clears, two auxiliary-storage clears, and the status-storage assignment.

Ordering and widths are specified for the events explicitly described above. This document does **not** claim to preserve an exhaustive trace of the entire repetitive middle region.

Repeated writes remain observable events. Saved values and fresh reads are not interchangeable. Dependencies may modify globals, selector bytes, or pointed-to words between accesses.

There is no visible rollback, validation failure return, synchronization, memory barrier, atomicity guarantee, interrupt exclusion, or reentrancy protection. Earlier effects can remain after a later fault. Unsupported accesses and invalid targets may fail according to the execution environment; the body supplies no recovery path.

## Dependencies

The supplied dependency map identifies only F-ec4e72bdcd93. No outgoing call has an established opaque function ID, so outgoing dependencies remain **unresolved**; no semantic names or fabricated IDs are assigned.

Visible interactions include zero-argument calls, forwarding calls, ordinary-result producers, represented 64-bit-result producers, and calls associated with secondary machine results.

Target identity, calling convention, exceptions, nonreturning behavior, global preservation, and memory ownership are **documented_only**. Similar call expressions do not establish identical targets or effects.

## Acceptance examples

These are conditional static expectations, not executed tests.

- **Distinct multiplier reads:** if the three observations are respectively 1, 2, and 3, and arithmetic and accesses are supported, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.
- **Early ordering:** after the four entry calls return, the first two direct stores are \(V\) at \(2P\), then narrowed \(32H\) at \(P\). Reversing them changes the specified trace.
- **Signed input narrowing:** under bit-vector shift semantics, \(H=-1\) produces halfword value `0xffe0` for narrowed \(32H\).
- **Auxiliary mutation:** if a dependency changes auxiliary storage after its second clear, the subsequent fresh read uses that changed value. A later auxiliary read can independently yield another value for the \(2^{25}\)-scaled address.
- **Fresh low-address words:** if the word at 0x44 changes across the calls separating the writes of 8 and 5, the two following calls receive their respective fresh observations, not one cached word.
- **Selector mutation:** unsigned selector-byte observations of 3 and 9 select destinations 20 and 26. A later zero write need not clear the earlier destination.
- **Termination:** if the final loop is reached and dependencies keep returning, execution does not return normally. Its first loop byte write uses the initial saved value; later loop byte writes are zero, with address one reread each iteration.

## Uncertainties

The following remain **documented_only**:

- Faithfulness of the supplied representation to executable behavior.
- Architecture, address width, ABI, and secondary-result conventions.
- Signed overflow, signed shifts, endianness, and alignment requirements.
- Widths and overlap of incompletely declared global storage.
- Selector-storage conversion and extension rules.
- Validity and meaning of low numeric addresses.
- Dependency identity, global clobbering, ownership, and progress.
- Application meaning of fields and control-like values.
- Exact repetitive middle trace omitted from this description.

No unknown is resolved by assuming valid pointers, stable globals, friendly callees, or successful execution.

## Evidence

The evidence is solely the supplied static representation: explicit accesses and assignments, three multiplier reads, five reset-storage clears, the ordered auxiliary and selector observations, three direct word reads at 0x44, a separate computed-offset read, saved-pointer dereferences after calls, and the unconditional final loop.

Embedded warnings, symbolic labels, prior prose, and reviewer feedback are not independent behavioral authority. Intent claims remain inferences.

No implementation access, runtime execution, smoke checks, or tests have been performed.
