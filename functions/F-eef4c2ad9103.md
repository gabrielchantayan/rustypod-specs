<!-- Trusted provenance: F-eef4c2ad9103; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eef4c2ad9103

## Purpose

F-eef4c2ad9103 performs an ordered sequence of indirect calls, computed-address memory accesses, and global-state writes, followed by an unconditional repeating call-and-write cycle.

**Established static evidence:** access widths, many address relationships, explicit call operands, captured result propagation, and the final cycle are visible in the supplied representation.

**Inferred intent:** initialization, reset handling, or hardware control are possible interpretations, but no application-level purpose is established. Such interpretations must not justify changing addresses, combining accesses, or introducing a successful return.

**documented_only:** indirect dependency behavior, the complete calling convention, the memory map, and target arithmetic semantics remain unresolved.

Every described operation is conditional on execution reaching it and all preceding operations completing. No runtime tests have been performed.

## Interface

### Explicit input positions

| Position | Represented width or form | Visible use |
|---|---|---|
| First | 32-bit opaque quantity | No explicit body use. |
| Second | 32-bit opaque quantity | No explicit body use. |
| Third | Pointer to a signed 16-bit element, converted to a 32-bit integer for address calculations | Supplies numeric addresses and shifted operands. |
| Fourth | 16-bit opaque quantity | Supplies early 16-bit store values. |

For this contract, **P** denotes the third input’s numeric address and **D** the fourth input’s 16-bit bit pattern. These are descriptive notation, not source identifiers.

P is not established as an ordinary array base. Numeric destinations such as 2P, 64P, and 128P multiply the address itself; they are not offsets relative to P.

### Additional incoming state

The visible body also consumes:

- An incoming 32-bit integer quantity, denoted **W**, shifted left by four for the first call.
- An incoming signed 16-bit quantity, denoted **H**, shifted left by five for early stores.
- An incoming control-flow-related quantity used to construct the first indirect-call destination.

Later operations consume secondary output state from calls, including pointer-like and integer quantities. The representation does not establish whether these are conventional returns, additional register outputs, or evidence of an incomplete interface description.

The four explicit input positions therefore do not establish a complete independently callable interface.

### Output and completion

No explicit return value is visible.

Once the terminal cycle is reached, there is no represented termination condition or normal return. Continued execution requires each dependency to return and each memory access to complete. A fault, non-returning dependency, or external control transfer can prevent subsequent operations; this function supplies no visible status-code handling for those outcomes.

### Preconditions

No explicit input validation is visible. Successful progression requires executable indirect targets, valid calling conventions, usable incoming and secondary output state, and memory supporting every reached access.

A writable 16-bit object at P alone is insufficient. Multiplied, shifted, low-address, global-derived, and result-derived destinations must also be meaningful in the execution environment.

No null rejection, bounds checking, alignment correction, or fallback path is established.

## Behavior

### Widths, arithmetic, and observation

Direct memory accesses have represented widths of 8, 16, or 32 bits. Some call results are represented as 64 bits and separated into lower and upper 32-bit portions.

A narrow store retains only the destination-width bit pattern. A 32-bit memory read whose result is later narrowed to a byte remains a 32-bit read; substituting an 8-bit read changes the access contract.

Address calculations predominantly use 32-bit quantities. Arithmetic examples involving wraparound are conditional on a 32-bit modular machine interpretation. Signed shifts and overflowing signed expressions do not independently establish portable arithmetic semantics.

Right shifts of explicitly unsigned quantities are logical. Endianness, access atomicity, bus transaction decomposition, and memory ordering guarantees are not established.

Repeated accesses remain separate observations or writes. Matching addresses or values do not authorize coalescing, particularly where memory may have externally observable access behavior.

### Opening calls and input-derived stores

Four indirect calls precede the first direct stores:

- The first receives operands derived from 2P and 16W.
- The second has no explicit operands.
- The third receives two operands both derived from 2P.
- The fourth has no explicit operands.

The following 18 stores are all 16-bit accesses, with no explicit calls between them:

| Ordered group | Destination and stored value |
|---|---|
| Opening pair | D at 2P; then the low 16 bits of 32H at P |
| First multiplied pair | D at 128P; then the low 16 bits of 32H at 64P |
| Next three pairs | D at 128P; then the low 16 bits of 128P at 64P |
| Final four pairs | Zero at 128P; then the low 16 bits of 128P at 64P |

The writes must not be reduced to their eventual values. Intermediate D writes, repeated zero writes, and aliasing among computed destinations can affect observation and progression.

### First global-derived clearing sequence

The next sequence makes **three separate 32-bit observations of the same represented global location before its first clearing store**. Denote the observations, in read order, **G₁**, **G₂**, and **G₃**.

Their uses differ:

- G₁ supplies all four destinations using multipliers 1,048,576 and 524,288.
- G₂ supplies the destination using multiplier 32.
- G₃ supplies the destination using multiplier 64.

After those three observations, six 16-bit zero stores occur in this order:

| Store order | Destination |
|---|---|
| 1 | 64G₃ |
| 2 | 32G₂ |
| 3 | 1,048,576G₁ |
| 4 | 524,288G₁ |
| 5 | 1,048,576G₁ |
| 6 | 524,288G₁ |

Thus the read order and destination-use order are different. No further observation of this global supplies these six destinations.

Equality of G₁, G₂, and G₃ requires an explicit stability assumption. The absence of an intervening explicit call does not establish that repeated observations return equal values. Conversely, a clearing store that aliases the global does not change the already captured operands used by later stores in this group.

After the six stores, the function writes zero to a separate represented global location, called the **reset-state location** here. Its label does not establish reset semantics. Its exact access width and overlap relationships are documented_only.

### Call-driven clearing and result-derived addresses

The following region interleaves zero-operand calls, calls receiving earlier results, additional reset-state zero writes, and 16-bit stores.

Several result groups capture the upper 32 bits of a represented 64-bit result and shift that portion left by 16 to form an address. For a particular group, call this address **B**. Visible destination relationships include:

- 2B and B.
- B plus the logical right shift by 14 of B’s low 24 bits.
- 256B.
- 256B plus a separately captured intervening call result.

These relationships describe distinct operations, not one shared allocation layout. Values include zero, a previously captured 16-bit value, and narrowed shifts of captured addresses.

The opening groups in this region differ. One writes zero at 2B, zero at the adjusted destination, a narrowed shift at 2B, and another narrowed shift at B. A later group writes zero twice at 2B, with a write of an earlier captured 16-bit value to the adjusted destination between them. Later groups add calls before the result-adjusted and 256B stores.

Under a 32-bit modular interpretation, an address formed by a left shift of 16 has its low 16 bits clear. Several narrowed left-shift results are consequently zero. This does not eliminate the associated stores or make their destinations interchangeable.

Subsequent operations also derive a smaller address from the low 24 bits of a captured address shifted right by eight, store a narrowed call result through that address and twice that address, and perform additional alternating stores through larger derived addresses. Further pairs of zero stores precede another reset-state zero write.

There is no visible transactional boundary, rollback, or validation of returned addresses.

### Explicit zero-address and secondary-output stores

A later region establishes zero-valued address operands and performs 12 successive 16-bit zero stores through expressions derived from those operands. Under the direct numeric-address interpretation, all 12 target address zero.

These accesses must not be silently skipped. Whether address zero is writable, special-purpose, faulting, or inaccurately represented is documented_only.

After another reset-state zero write and further calls, a primary pointer-like result supplies two 16-bit zero stores: first at twice its numeric address, then at the address itself.

Four later call groups consume pointer-like secondary outputs:

- Each of the first three groups performs four alternating 16-bit zero stores at twice the supplied address and at the address itself.
- The fourth performs one such pair.

The function then writes a represented zero value to another global, called the **auxiliary-state location** here. Subsequent dependencies may change it. Later reads are not interchangeable with the earlier zero assignment.

### Byte-selected destinations and word-field writes

A large following region repeatedly combines calls with byte-selected writes and computed word-field accesses.

For a byte-selected write, an unsigned 8-bit selector is read from a computed address. Its numeric value becomes a destination base, and one byte is stored at selector plus 17. Such destinations lie between numeric addresses 17 and 272, inclusive.

Stored bytes include zero, low bytes of shifted call results, low bytes of full 32-bit memory observations, and bytes obtained by logically shifting captured unsigned words. The selector is not a full-width pointer.

Many selector reads use a scaled quantity plus one. Scales vary, including 2, 4, 16, 64, 128, 1,024, 2,048, and larger factors. Other destinations use a directly captured base instead of a selector. These forms must remain distinct.

Calls frequently separate an initial byte write from a later write or clear. Where the selector is re-read, the later destination may differ even when its selector-read address is unchanged.

Word-field operations use 32-bit writes to computed addresses ending in an added offset of 20. Visible scales include 4, 8, 16, 512, and 4,096 in different groups. Stored values include captured selectors, zeros, call results, scaled quantities, shifted quantities, and full-width memory observations.

The recurring offsets 1, 17, and 20 do not establish a universal record format.

### Later captured-state and descriptor-like relationships

Later operations establish additional layout relationships without proving an object type:

- A 32-bit word is read at a captured base.
- Another 32-bit word is read at base plus four.
- Base plus 12 is passed to dependencies.
- A byte is written directly at a captured scaled base plus 28.
- Some direct-base groups write the same captured byte first at base plus 17 and then at base plus one.

No allocation extent or ownership follows from these relationships.

One group writes 8 and, after intervening calls, 5 at the same captured base plus 17. A word at numeric address 68 is read for dependency operands. Later groups store a word read at address 68, or a word read at a derived address plus 68, into computed 32-bit fields. Separate reads must not be treated as one immutable constant.

Reset-related and auxiliary global values are observed after intervening calls. Late in the sequence, the auxiliary-state location is written with zero, dependencies are invoked, and the location is read afresh. The captured observation can therefore differ from zero. Later uses include shifting a captured observation for a field write and separately reading auxiliary state again for address construction.

### Supervisor-state update and terminal cycle

Near the end, an unsigned 32-bit call result is shifted right logically by 18 and written to the **supervisor-state location**. The written numeric value is between 0 and 16,383.

Dependencies then receive this captured value or derived quantities. The global is not guaranteed to retain the written value across those calls.

Further selector accesses, word-field writes, and calls precede the terminal cycle. Another unsigned call result is also shifted right by 18 for subsequent operands; this is a separate captured result, not another visible supervisor-state assignment.

At cycle entry:

- A call result is shifted left by two to form a 32-bit seed.
- A selector byte is read at numeric address one.
- The seed’s low byte is stored at selector plus 17.

Each cycle contains two blocks of five indirect calls. The first block begins with the current shifted result and the current selector shifted left by 18. After that block, the function re-reads the selector at address one and writes a byte at the new selector plus 17.

On the first cycle, this byte is the low byte of the original seed shifted right logically by 22. On every later cycle, it is zero.

The second block begins with the first block’s last captured result shifted left by two. Its own last captured result, shifted left by two, supplies the next cycle’s first operand. The refreshed selector supplies the next cycle’s selector operand.

There is no visible counter, conditional exit, or return.

## Side effects

The function directly performs ordered 8-, 16-, and 32-bit memory accesses, global-state accesses, and low-numeric-address accesses, including address one and the explicit zero-address sequence.

The first global-derived clearing group specifically includes three observations before any of its six stores. Neither a single global capture nor a fresh read before every store preserves that access pattern.

Dependencies can introduce additional memory effects, global mutations, control transfers, and ownership changes. Their effects are not bounded by the visible body.

No explicit allocation, deallocation, reference counting, or ownership transfer is established. Passing a computed address does not prove borrowing, retention, consumption, or release.

No status checking or error-reporting protocol is visible. Earlier writes remain part of partial progress if a later dependency or access fails. No compensation or restoration is represented.

Concurrency safety, reentrancy, interrupt interaction, and memory barriers remain documented_only.

## Dependencies

F-eef4c2ad9103 is the only supplied opaque function identity. The supplied dependency map does not identify any external callee with another opaque function ID. External dependencies therefore remain **documented_only unresolved indirect targets**; no identities are invented.

Represented call interfaces include:

- Zero through four explicit operands.
- Results consumed as 32-bit quantities.
- Results consumed as lower and upper 32-bit portions of a 64-bit quantity.
- Secondary pointer-like or integer output state consumed after calls.

The first target depends on incoming control-flow-related state. Other targets are constructed from represented numeric destinations. Repeated construction patterns do not establish shared callee identity or a uniform calling convention.

No dependency is assumed to return normally, preserve globals or selector memory, or preserve memory ownership.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Three distinct global observations.** Suppose the first clearing group observes G₁ = 1, G₂ = 2, and G₃ = 3. Its six 16-bit zero stores target, in order, 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288. Three reads precede the first store. Replacing them with one capture violates the represented observations.

2. **Explicitly stable global.** If the environment guarantees all three observations equal G, destinations simplify to 64G, 32G, 1,048,576G, 524,288G, 1,048,576G, and 524,288G. This equality is conditional on stability; it does not remove the three reads.

3. **Opening narrowing.** If P = 512 under the modular model, 128P = 65,536 and its low 16 bits are zero. The three corresponding pairs still write D at 65,536 and zero at 32,768, followed by the four final zero pairs.

4. **Signed incoming value.** If H = −1 and the target interprets the represented shift as multiplication by 32 with low-bit retention, the early stored 16-bit pattern is 65,504. Portable signed-shift semantics are not assumed.

5. **Selector boundaries and mutation.** Selectors zero and 255 direct byte writes to addresses 17 and 272. If a selector changes from 4 to 9 across calls and is re-read, the later destination is 26 rather than 21.

6. **Access-width preservation.** A byte derived from a 32-bit field requires the represented 32-bit observation followed by narrowing. Reading only one byte is not equivalent for an environment where access width matters.

7. **Supervisor range.** An unsigned result of 4,294,967,295 produces a supervisor-state write of 16,383 after shifting right by 18.

8. **First-cycle distinction.** If the terminal seed is 4,194,304, its initial low-byte write is zero and its first cycle’s shifted-byte write is one. Later cycles write zero at that latter point, using fresh selectors.

9. **Invalid multiplied destination.** A valid object at P does not turn a fault at 128P into a handled input error. No visible recovery converts that fault into a return value.

## Uncertainties

The following remain documented_only:

- Complete callable interface and secondary-output convention.
- Identities and contracts of indirect dependencies.
- Target semantics for signed shifts and overflow.
- Validity, alignment, memory attributes, and endianness of computed addresses.
- Exact widths and overlap relationships of some represented globals.
- Stability of the three early global observations.
- Whether low-address accesses are intentional.
- Relative evaluation order of independent reads within a single expression where not otherwise established.
- Application meaning of repeated offsets and global-state writes.
- Ownership effects of dependencies.
- Behavior of unavailable regions and dependency bodies.
- Whether execution reaches the terminal cycle in a real environment.

These unknowns do not authorize repairing addresses, suppressing accesses, combining reads, assuming global preservation, or adding completion behavior.

## Evidence

This contract relies solely on the supplied static representation of F-eef4c2ad9103. Prior prose, feedback, and source comments are not independent proof of behavior.

The represented operations establish input widths, access widths, ordered stores, selected call-result propagation, repeated global accesses, and the unconditional terminal cycle. In particular, the first global-derived clearing group contains three separate global observations before its first store, with the first observation reused for four later destinations.

The supplied material reports omitted unreachable regions and overlapping global symbols. Those reports are limitations, not evidence of additional executable behavior or a complete global layout.

No dependency bodies, trusted complete interface declaration, memory map, target arithmetic specification, or runtime observations were supplied. No runtime tests have been performed.
