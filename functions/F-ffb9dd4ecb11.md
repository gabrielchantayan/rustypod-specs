<!-- Trusted provenance: F-ffb9dd4ecb11; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ffb9dd4ecb11

## Purpose

F-ffb9dd4ecb11 performs an ordered sequence of indirect calls, memory reads, and byte-, halfword-, and word-sized writes, followed by an unconditional repeating call-and-write phase. The supplied representation contains no normal return.

Its application-level purpose is unresolved. Address scaling and repeated zero writes suggest low-level state manipulation, but do not establish an initialization, reset, copying, or device-control API.

This contract distinguishes:

- **Established static evidence:** represented accesses, widths, value dependencies, and ordering.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** behavior not established by the supplied material.

Every requirement is conditional on execution reaching the corresponding operation. An earlier nonreturning call, fault, or target-specific execution effect can prevent later behavior.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Signed integer, apparently 32 bits | Supplies the address basis for the entry byte write and two equal arguments to the first call. |
| Second | 32-bit value | No explicit use in the visible body. |
| Third | Pointer to 16-bit storage, apparently represented by a 32-bit address | Used numerically in shifted call arguments and scaled write destinations. |
| Fourth | 16-bit value | Supplies repeated halfword writes during the initial memory-write phase. |

The third input is not established as an ordinary output buffer. Multiplication of its numeric address by 2, 64, and 128 does not imply contiguous storage, an allocation size, or an array layout.

The unused second input has no visible body-level effect. This does not establish that unknown dependencies cannot observe its incoming machine location.

### Implicit inputs

Execution also consumes:

- Incoming byte-valued state used by the first store.
- Incoming integer-valued state used in a shifted call argument.
- Incoming return-link-like state used to derive the first call target.
- Shared storage and fixed-address memory.
- Scalar, apparent two-word, and additional machine-register outputs from dependencies.

Their meanings, initialization requirements, and original calling convention are **documented_only**.

### Outputs, errors, and ownership

No result value or normal completion path is represented. The observable outputs are memory effects, shared-state assignments, and dependency invocations.

There is no visible input validation, error-code handling, recovery branch, rollback, allocation, release, or ownership transfer. Reached addresses must support the represented accesses, and reached call targets must be executable, for execution to continue normally. The routine does not establish these conditions itself.

Pointer-shaped dependency outputs do not establish ownership or lifetime. Dependencies may allocate, release, mutate shared storage, or fail to return; none of those behaviors is excluded.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-, 16-, 32-, and apparent 64-bit quantities. Numeric pointer calculations appear to use 32-bit words.

For conditional arithmetic examples, this contract uses a **32-bit bit-vector interpretation**: scaling and left shifts retain the low 32 bits; byte and halfword stores retain the low 8 and 16 bits respectively. This is an explicit example assumption, not proof of the original executable’s signed-overflow or pointer-conversion semantics.

Apparent two-word results are separated into low and high 32-bit portions. Unsigned right shifts introduce zeros. Endianness, alignment, atomicity, and the ABI governing multiword results are unresolved.

The shared-storage labels below are descriptive contract labels, not established object boundaries:

| Label | Observed role |
|---|---|
| Clearing-basis storage | Read three times before a group of scaled halfword clears. |
| Repeated-zero storage | Assigned zero at multiple phase boundaries. |
| Scratch storage | Assigned zero, sampled across calls, and later freshly read for a scaled destination. |
| Byte-base storage | Read directly to obtain numeric byte-address bases. |
| Shift-result storage | Assigned a dependency result after an unsigned right shift. |

Declaration widths and alias relationships are not supplied for all these locations. A 32-bit use does not independently establish a location’s declared width.

### Entry and preliminary calls

The first effect is a byte write at twice the numeric first input. Its value is the implicit incoming byte.

Only after that store does the first indirect call occur. Its target depends on incoming return-link-like state. Both displayed arguments equal the first input shifted left by twelve bits.

A long preliminary call sequence follows. Recurring groups obtain a scalar and pass that scalar shifted left by two bits to a subsequent dependency. Other calls have no displayed arguments; their true machine-state inputs are not established.

Later calls receive twice the third input’s numeric address, another doubled copy of that address, and a sixteen-fold shift of implicit incoming integer state. No visible result check makes the following write sequence optional.

### Initial halfword writes

Let P denote the third input’s numeric address and H the fourth input.

The initial halfword access order is:

1. H at 2P.
2. The low sixteen bits of P shifted left by fifteen, at P.
3. Four alternating pairs at 128P and 64P.
4. Four further alternating pairs at those same destinations.

In the first four pairs, every 128P write contains H. The first 64P write contains the fifteen-bit-shifted value; the remaining three contain the low sixteen bits of P shifted left by seven.

In the final four pairs, every 128P write contains zero and every 64P write contains the seven-bit-shifted value.

These are repeated access events, not just a final-memory requirement. Destinations can alias.

### Clearing-basis reads and scaled clears

**Three distinct reads occur before the first clearing store.** They must not be replaced by one assumed-stable snapshot.

| Read order | Retained use |
|---|---|
| First | Supplies all four later destinations scaled by 1,048,576 and 524,288. |
| Second | Supplies the destination scaled by 32. |
| Third | Supplies the first destination, scaled by 64. |

The six halfword zero writes then occur in this order:

- Third-read value multiplied by 64.
- Second-read value multiplied by 32.
- First-read value multiplied by 1,048,576.
- First-read value multiplied by 524,288.
- Those last two destinations again, in the same order.

No dependency call intervenes between these three reads, but equality still requires an additional storage-stability assumption. Read-sensitive memory or external mutation is not excluded.

After these stores, repeated-zero storage is assigned zero. Further zero assignments to that storage occur between call phases. They do not establish persistent zero contents across unknown calls or aliased accesses.

### Call-dependent halfword phases

Subsequent call chains consume zeros, earlier scalar results, and separated words of apparent 64-bit results. High words shifted left by sixteen commonly supply new address bases.

Halfword destinations include:

- Twice a derived base.
- The base itself.
- The base plus an offset obtained by masking it to 24 bits and shifting right by fourteen.
- The base multiplied by 256.
- That multiplied base plus a dependency-provided scalar.

The writes include zeros, truncated shifted quantities, and values retained from earlier groups. Some doubled-base destinations are written twice before the next phase.

Under the conditional bit-vector model, a base formed by a sixteen-bit left shift has zero low sixteen bits. Several halfword values obtained by shifting such a base further therefore truncate to zero. That arithmetic observation neither removes the store nor establishes address validity.

A later group has twelve explicit halfword zero writes whose represented numeric destinations are all zero. These are actual represented accesses, not null checks.

Further groups use a dependency-returned address and additional machine-register outputs as halfword destinations. Calls separate the groups. Those outputs are not established as ordinary return values under a known ABI.

Scratch storage is initially assigned an expression that evaluates to zero because its input was explicitly set to zero. Unknown calls occur before its later reads.

### Byte- and word-directed operations

A lengthy phase alternates dependency chains with two main access families.

**Byte-directed operations** read an unsigned byte from a computed source and use that byte numerically as an address basis. The resulting store is seventeen bytes beyond the loaded value. Such destinations range from 17 through 272. Values include zero, truncated shifted scalars, and low bytes of loaded words.

**Word-directed operations** store 32-bit quantities at a scaled scalar plus twenty bytes. Factors include 4, 8, 16, and larger powers of two. Stored values include zero, address-derived values, shared-state snapshots, and shifted dependency results.

Other accesses use a full word or shared value directly as an address basis; those destinations do not inherit the unsigned-byte range restriction.

Local word reads occur four bytes apart, with some retained address progressions of eight or twelve bytes. This does not establish a complete record schema, table length, or bounds.

Repeated source addresses are read again after intervening calls. A retained scalar is a snapshot; unchanged address arithmetic does not make a later memory read equivalent to that snapshot.

### Meaningful shared-state snapshot boundaries

The following boundaries are established independently of any assumption that dependencies preserve globals.

#### Scratch storage

Its important observations occur in three separated phases:

1. **Early retained read.** After a word store derived from the high word of an apparent two-word result, scratch storage is read and retained. Several calls follow. A later word store writes that retained value shifted left by five to a call-derived destination scaled by four plus twenty. It does not freshly read scratch storage at the store.
2. **Read after a later zero assignment.** Much later, scratch storage is explicitly assigned zero. Five dependency calls and a 32-bit zero store to a call-derived destination occur before scratch storage is read and retained again. Subsequent calls precede uses of this second snapshot in byte writes and shifted call arguments. Its value is not established as zero.
3. **Fresh destination-forming read.** Still later, after additional calls and a word store, scratch storage is freshly read. This value is multiplied by 33,554,432 to form a destination basis. Calls then intervene before a word store at that retained basis plus twenty.

The third observation is not a reuse of the second snapshot. Likewise, later uses of the second snapshot do not automatically follow changes to scratch storage.

#### Byte-base storage

There are three meaningful separated direct reads:

- During the earlier byte-copy phase, a read supplies a retained basis for a zero byte write at basis plus seventeen. Calls and another byte-copy operation follow. Further calls use the retained basis before a byte is read from twice that basis plus one. That new byte is a different observation, not another direct read of byte-base storage.
- After the second scratch snapshot and intervening calls, byte-base storage is freshly read for a byte store at its value plus seventeen. The stored byte comes from the retained scratch snapshot.
- After another dependency chain, byte-base storage is freshly read again. Its value supplies a byte destination for the scratch snapshot shifted right by twenty-two.

The last byte-base snapshot is retained across further calls and then multiplied by 64 to locate a word read. That loaded word contributes to subsequent word destinations and byte-directed operations.

These direct shared reads are not established as 8-bit reads: the shared location’s declaration is absent. They must be distinguished from explicitly unsigned-byte loads.

#### Fixed word at address 68

At least three accesses explicitly read the word at numeric address 68:

1. A byte location is written with 8; the fixed word is then read as an argument to the following dependency.
2. After intervening calls, that byte location is written with 5; address 68 is read again for the next dependency’s arguments.
3. Much later, after further calls and memory operations, address 68 is read again and its word is stored at a call-derived destination scaled by eight plus twenty.

A subsequent word read uses address 68 plus a retained masked-and-shifted quantity. This is a computed address, not unconditionally another read of address 68.

The three explicit fixed-address reads cannot be merged. The byte writes, dependency calls, and other memory operations separate their observation points.

### Remaining late behavior and terminal loop

Late operations include byte writes at both one and seventeen bytes beyond retained bases, further word reads and stores, and an assignment to shift-result storage from a dependency result unsigned-shifted right by eighteen.

Before the terminal loop, a retained zero basis makes the byte-source address equal to 1. A dependency supplies a scalar, which is shifted left by two. The routine reads an unsigned byte at address 1 and writes the low byte of the shifted scalar at the loaded byte plus seventeen.

Each loop iteration then:

- Executes a dependency chain using the current shifted scalar and a retained byte-derived argument.
- Freshly reads the unsigned byte at address 1.
- Writes a byte seventeen bytes beyond that newly loaded value.
- Executes another dependency chain that supplies the next shifted scalar.

The first loop write contains the low byte of the initially retained shifted scalar unsigned-shifted right by twenty-two. At the end of that iteration, the retained value supplying this particular store is replaced by zero. Subsequent loop writes at this point therefore contain zero.

The scalar passed to dependencies continues to be refreshed; it is distinct from the retained store-value state that becomes zero. The freshly loaded byte is also retained for the next iteration’s call argument.

There is no exit test, iteration bound, or normal return.

## Side effects

Established effects include ordered memory accesses, shared-state assignments, indirect calls, and indefinite repetition if execution continues successfully.

No transaction, synchronization, restoration, or rollback is established. Earlier effects remain possible when later execution faults or stops.

Repeated equal stores remain distinct represented events. Unknown calls may modify storage that is subsequently read; computed destinations may also alias shared locations or other accesses.

Whether memory is ordinary storage, read-sensitive hardware, inaccessible low memory, or another mapping is **documented_only**. This contract describes represented access events, not a verified processor or bus trace.

## Dependencies

Only F-ffb9dd4ecb11 has a supplied opaque identity mapping. The following opaque labels distinguish unresolved dependency boundaries, not proven callee identities:

| Opaque ID | Boundary |
|---|---|
| F-U001 | Entry-state-derived indirect call receiving two equal twelve-bit-shifted arguments. |
| F-U002 | Other indirect calls with displayed scalar arguments or no displayed arguments. |
| F-U003 | Calls represented as returning an apparent two-word quantity. |
| F-U004 | Calls exposing additional machine-register outputs used later. |

These categories can overlap. They establish neither target equality nor distinctness.

For all dependencies, termination, errors, global preservation, register preservation, allocation, release, and ownership behavior remain **documented_only**. A call with no displayed arguments is not proven to have an argument-free ABI.

## Acceptance examples

All examples are conditional static consequences, not execution results.

### Entry ordering

With first input 6 and incoming byte 0xA7, a valid entry destination receives byte 0xA7 at address 12 before the first call. Under the bit-vector model, that call receives two arguments of 24,576.

Calling first and storing afterward would violate the represented order.

### Repeated initial writes

For P = 0x100 and H = 0xBEEF:

- Address 0x200 receives 0xBEEF.
- Address 0x100 receives zero.
- Four writes of 0xBEEF at 0x8000 alternate with writes at 0x4000.
- The first interleaved value is zero; the next three are 0x8000.
- Four further zero writes at 0x8000 each precede a 0x8000 write at 0x4000.

Final-memory equality alone does not establish acceptance.

### Independent clearing-basis observations

Suppose the three clearing-basis reads yield 1, 2, and 3, respectively. With valid destinations, the halfword zero stores target:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using the third observation for all six addresses would be incorrect. If all three reads instead return the same value, the destinations coincide with the corresponding single-value arithmetic, but all three read events remain represented.

### Scratch snapshots survive later mutation

Suppose the early scratch read yields 3 and a later dependency changes scratch storage to 9. The subsequent snapshot-based word store carries 96 under the bit-vector interpretation, not 288.

Separately, after the later zero assignment, a dependency may change scratch storage to 7 before the post-store read. Uses of that second snapshot must then use 7 rather than substitute the earlier assigned zero.

### Fresh byte bases and fixed-word reads

If the two later direct byte-base reads yield 0x20 and 0x30, their byte destinations are 0x31 and 0x41. The retained scratch snapshot supplies both values; their destinations use separate shared observations.

If the fixed-word reads surrounding the byte values 8 and 5 observe different words, the corresponding calls receive their respective observations. Reusing the first word would erase a represented read boundary.

### Terminal transition and interrupted execution

If the initial shifted scalar is 0x00800000, the first loop store contains 2. Later loop stores at that point contain zero, while address 1 is still freshly read each iteration.

If an earlier dependency never returns, later effects need not occur. If a reached zero-address access faults, no local recovery or error return is established.

## Uncertainties

The following remain **documented_only**:

- Original ABI, instruction mode, entry boundary, and signed-arithmetic semantics.
- Exact shared declarations, aliasing, memory mapping, and access rules.
- Dependency identities, contracts, and hidden effects.
- Fidelity of the supplied representation to every reachable executable operation.
- Evaluation order between multiple memory operands within a single compound expression where no separate boundary is represented.
- The complete site-by-site trace of the long dependency and computed-access sequences; the phase summaries do not claim to enumerate every event.
- Ownership and lifetime effects inside dependencies.
- Application-level purpose and intended meaning of the infinite loop.

Annotations about omitted regions and overlapping symbols are untrusted metadata. They do not independently prove reachability properties or storage independence.

## Evidence

This contract uses static inspection of the supplied restricted representation only. No implementation access, dependency inspection, runtime execution, or tests have been performed.

The strongest evidence establishes access widths, separate shared reads, retained-versus-fresh value dependencies, repeated writes, explicit zero assignments, and the unconditional terminal loop. It does not establish a safe public calling convention or a higher-level subsystem role.

No snapshot hash or independently verified provenance is asserted.
