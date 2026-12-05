<!-- Trusted provenance: F-d4b785ac8a4c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d4b785ac8a4c

## Purpose

F-d4b785ac8a4c performs an ordered sequence of indirect calls, computed-address memory accesses, and global updates, followed by an unconditional repeating call-and-byte-write cycle.

No ordinary return path is established. If all reached dependencies return and all accesses complete, execution continues indefinitely. A fault, nonreturning dependency, or external transfer of control can interrupt any prefix.

**Inferred intent:** Repeated clearing and narrow writes suggest low-level control activity. No device, protocol, initialization objective, or success state is established.

This contract describes static evidence from the supplied representation. It does not establish that the apparent four-argument interface is sufficient for invocation.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use is visible. |
| Second argument | 32 bits | No explicit use is visible. |
| Third argument | Pointer-shaped; used as a 32-bit address quantity | Supplies initial destinations and numerically scaled addresses. |
| Fourth argument | 16 bits | Supplies early 16-bit store values. |

The third argument is not used solely as an array base. Scaling its numeric address by 2, 64, or 128 is not ordinary element indexing.

### Ambient inputs

Execution also consumes:

- An incoming control-related quantity used to construct the first indirect target.
- An incoming 32-bit quantity shifted left by four for the first call.
- An incoming signed 16-bit quantity shifted left by five for early stores.
- Secondary dependency-result channels not fully represented by ordinary return signatures.
- Globals and memory at computed and low numeric addresses.

The ambient calling convention and initialization requirements are **documented_only**.

### Outputs and completion

No returned scalar, status, or object is established. Observable outputs are calls, memory writes, global updates, and continuing execution.

There is no visible error-result interpretation, rollback, or normal completion condition.

### Widths and arithmetic

Explicit accesses include 8-bit bytes, 16-bit narrow values, and 32-bit words. Apparent 64-bit dependency results are sometimes separated into low and high 32-bit portions.

Arithmetic consequences below are conditional on a 32-bit machine interpretation: scaled addresses and left shifts retain their low 32 bits. Exact signed-overflow and signed-left-shift semantics are unresolved. Narrow stores retain the low 8 or 16 bits; unsigned right shifts introduce zeros. Endianness is unknown.

The following labels identify global observations, not semantic field names:

- **Address-source global:** read three times before an early six-store clearing group.
- **Repeated-clear global:** assigned zero at several early phase boundaries.
- **Retained-state global:** initially cleared after secondary-result clearing groups, later read three times and explicitly cleared again.
- **Pointer-like global:** observed separately for three direct byte destinations.
- **Shifted-result global:** receives an unsigned dependency result shifted right by 18.

Their storage widths, disjointness, and alias relationships are not fully established.

## Behavior

### Preconditions and observation boundaries

Uninterrupted execution requires every reached indirect target to be callable, every access to be permitted at its represented width, and every consumed result channel to be valid.

No null, bounds, alignment, target-validity, or success checks are visible. Numeric addresses zero and 1 are accessed without guards.

Dependencies may mutate memory and globals. A retained observation remains the value already obtained; a later explicit read is a new observation. Distinct accesses must not be merged merely because ordinary memory would commonly return equal values. Concurrency and memory-mapped behavior are not established.

### Initial argument-derived activity

Four indirect calls precede the first explicit store:

- The first receives twice the third argument’s numeric address and the ambient 32-bit input shifted left by four.
- The third receives two quantities each representing twice that address.
- The second and fourth have no explicit arguments in the representation.

The subsequent 16-bit stores are ordered as follows:

1. The fourth argument is stored at twice the third argument’s address.
2. The shifted ambient signed 16-bit input is stored at the original address.
3. Four destination pairs follow, each targeting the original address multiplied by 128, then by 64. The first destination receives the fourth argument. The second receives the shifted ambient input in the first pair, then the narrowed original address shifted left by seven in the remaining three pairs.
4. Four more pairs use those same destinations. The first receives zero; the second receives the narrowed original address shifted left by seven.

Repeated stores are separate events, including when destinations alias.

### Three address-source observations

The address-source global is read three times before the next six stores, with no intervening dependency call.

| Read order | Retained association |
|---|---|
| First | Final four destinations, with scales 1,048,576; 524,288; 1,048,576; 524,288 |
| Second | Second destination, with scale 32 |
| Third | First destination, with scale 64 |

The six stores are 16-bit zeros. Thus their destination order is: third observation × 64; second observation × 32; first observation × 1,048,576; first observation × 524,288; then the last two destinations again.

Equality among the three observations is not established.

### Early calls and result-derived narrow writes

The repeated-clear global is assigned zero before and between early call groups. Calls receive explicit zeros, forward earlier results, shift one result left by eight, and split apparent 64-bit results into 32-bit portions. No result is tested for failure.

Several later bases are formed by shifting high 32-bit result portions left by 16. Associated 16-bit destinations include:

- Twice such a base.
- The base itself.
- The base plus its low 24 bits shifted right by 14.
- The base multiplied by 256.
- That multiplied base plus a dependency result.

Calls separate some derivations from their eventual stores. Retained quantities are not implicitly recomputed after those calls.

Under the conditional 32-bit interpretation, each such base has 16 low zero bits. Narrowing the base, or the base shifted left by eight or ten, produces zero. This does not eliminate the destination access.

One narrow value is formed by retaining 30 bits, shifting right by 20, then left by 15. After 16-bit narrowing, only original bit 20 can contribute; the stored value is zero or 0x8000.

The phase finishes with narrow writes using a base reduced through a 24-bit mask and right shift by eight, repeated doubled-base/original-base pairs, and four zero stores whose addresses derive from another base’s upper 16 bits.

### Unconditional address-zero stores

A subsequent call group operates on retained quantities explicitly set to zero. The following direct operations perform twelve 16-bit zero stores at numeric address zero.

This is not conditional on a null caller argument. If the first access faults, later accesses and phases are not guaranteed.

### Dependency-supplied clearing destinations

A primary-result-derived address receives one doubled-address/original-address pair of 16-bit zero stores.

Four further destinations arrive through secondary result channels. The first three each receive that pair twice; the fourth receives it once.

The retained-state global is then assigned a computed value that reduces to zero. Later dependencies and aliasing prevent assuming that every subsequent observation also sees zero.

### Byte routing and word accesses

A long interleaving of calls, byte accesses, and word accesses follows.

A recurrent routing operation reads an unsigned selector byte, adds 0x11 to its promoted value, and stores one byte at the resulting address. Its destination range is 0x11 through 0x110 inclusive. Routed values include zero, low bytes of dependency results, low bytes of word reads, and narrowed retained quantities shifted right by 22.

Other byte stores use direct computed or global-derived destinations and are not restricted to that range.

Established word-store destination patterns formed as a scaled quantity plus 0x14 include scales **4, 8, 16, 512, and 4,096**. This is not an exhaustive inventory of every global-derived destination.

**Scaling by 128 has a different role:** it occurs in retained bases, byte-access bases, and values later stored as words. It does not independently establish a word-store destination pattern of a quantity multiplied by 128 plus 0x14. In particular, one retained dependency result is multiplied by 128 to form a value, while its associated word destination uses that result multiplied by 512 plus 0x14.

Other established layout facts are:

- Some regions are read as words at offsets 0 and 4; offset 12 is subsequently passed as an address.
- Paired direct byte stores use offsets 0x11 and 1, in that order.
- One direct byte store at a computed base plus 0x1c contains the low byte of that base.
- Selector bytes are explicitly reloaded around intervening calls, including from previously used addresses.

These facts do not establish a common object type, record layout, ownership model, or invariant memory contents.

### Retained-state global chronology

The three reads of the retained-state global serve distinct purposes.

**First observation: delayed stored value.** Following the first large routing sequence and additional word updates, a word store receives an extracted result field shifted left by five. The global is then read once.

Seven indirect calls intervene before a word store at a dependency-derived address multiplied by four plus 0x14. That store contains the retained global observation shifted left by five. It does not reload the global at the destination store.

**Second observation: after a later clear and calls.** Much later, another routed byte write and its following calls precede an explicit clear of the global.

Five calls follow the clear. A dependency-derived destination multiplied by four plus 0x14 receives a 32-bit zero. Only then is the global read a second time.

This second observation survives further calls. It supplies a later direct byte value and call arguments, including its left shift by two and unsigned right shift by six. Another later byte store uses its unsigned right shift by 22.

**Third observation: delayed destination.** After those byte writes, five calls precede a pointer-derived word read described below. The read word is then stored at its own numeric value multiplied by four plus 0x14.

The retained-state global is read a third time after that store. This observation, multiplied by 33,554,432, becomes a retained destination base. Five indirect calls intervene before a word store at that base plus 0x14. The stored value is the preceding pointer-derived word, not the third global observation.

No equality among these three observations is established.

### Pointer-like global chronology

There are three distinct observations:

1. **Earlier zero-byte destination.** During the first long routing phase, after a five-call sequence, the global is read. A zero byte is stored at the observed address plus 0x11 before the next call. That observation also supplies a later selector-read address at twice its value plus 1.
2. **Later retained-value destination.** Following the retained-state global’s second observation, five calls occur. A new pointer-like observation supplies a byte destination at its value plus 0x11. The byte is the low byte of the retained-state observation.
3. **Shifted-value destination and retained base.** Nine indirect calls separate the preceding byte store from the third pointer-like read. A byte at this third observation plus 0x11 receives the low byte of the retained-state observation shifted right by 22.

Five calls follow the third observation and byte store. A word is then read at 64 times the retained third observation. This is not a fourth global read. The word is stored at its own numeric value multiplied by four plus 0x14.

The retained-state global’s third observation follows that word store.

### Address-0x44 chronology

Three fixed-address word reads at numeric address 0x44 are established, followed by a variable-displacement word read.

| Observation | Ordering and use |
|---|---|
| First fixed read | A word at a retained computed base is read and shifted left by ten. The byte at that base plus 0x11 is set to 8. A fresh word read at 0x44 supplies an argument to the next call. |
| Second fixed read | Five calls follow the byte store of 8, beginning with the call consuming the first fixed read. The same retained base plus 0x11 is set to 5. A new word read at 0x44 supplies an argument to the next call. |
| Third fixed read | Much later, following the retained-state and pointer-like activity and further routing, a dependency result supplies a destination. A fresh word from 0x44 is stored at that result multiplied by eight plus 0x14. |
| Displaced read | Five calls follow that word store. A word at 0x44 plus a retained extracted displacement is stored at a new dependency-derived address multiplied by four plus 0x14. |

The displacement is obtained by retaining 30 bits of the earlier dependency result and shifting right by 20. Its range is 0 through 1,023. Zero displacement gives another read at 0x44, not reuse of an earlier observation.

The byte writes of 8 and 5 precede their associated fixed-address reads. Their intervening calls prevent assuming a shared cached value.

### Late updates and terminal cycle

An unsigned dependency result shifted right by 18 is assigned to the shifted-result global. Its range is 0 through 16,383. More calls, routed byte stores, and word stores follow. Another result later undergoes the same shift without an established second assignment to that global.

Before the final cycle:

- An index-like retained quantity is explicitly zero.
- A dependency result shifted left by two supplies the current 32-bit call input.
- An unsigned selector byte is read at numeric address 1.
- The low byte of that shifted input is stored at the selector plus 0x11.
- The same shifted input is retained separately for the first cycle’s intermediate store.

Each cycle contains ten indirect calls:

- The first receives the current input and the retained selector shifted left by 18.
- Four more calls follow; the fifth result is retained.
- Address 1 is read again. At the new selector plus 0x11, a byte receives the low byte of the separately retained quantity shifted right by 22.
- The sixth call receives the fifth result shifted left by two.
- Four further calls follow. The tenth result shifted left by two becomes the next cycle’s current input.

At each cycle’s end, the separately retained intermediate-store quantity becomes zero. The first cycle therefore uses the pre-cycle shifted input for that store; every subsequent cycle stores zero at its newly selected destination.

The selector reloaded midway through a cycle is retained for the next cycle’s first call. There is no exit condition. Computed targets do not establish identical dependency identities in the first and later cycles.

## Side effects

Writes affect caller-associated addresses, globals, low numeric addresses, and dependency-derived destinations. Aliasing may make apparently separate accesses overlap.

No explicit allocation, deallocation, reference counting, or ownership transfer is established. Passing an address to a dependency does not establish borrowing, retention, release, or preservation.

Completed writes are not rolled back if execution later faults or stops inside a dependency.

Atomicity, synchronization, barriers, reentrancy, concurrency safety, and interrupt safety are **documented_only**. Access repetition and order remain part of the static behavior.

## Dependencies

F-d4b785ac8a4c is the only supplied resolved opaque function ID. Dependency identities are unresolved; assigning additional IDs would invent provenance.

All represented calls are indirect. The first target depends on incoming control-related state; later targets commonly derive from fixed numeric quantities. Similar target construction does not establish identical dependencies.

The following dependency properties remain **documented_only**:

- Calling conventions and exact argument counts.
- Meaning and validity of primary and secondary result channels.
- Whether apparent 64-bit results represent one value or multiple channels.
- Register, memory, and global preservation.
- Ownership and lifetime effects.
- Error, exception, and nonreturn behavior.

No dependency is assumed pure, memory-preserving, or ownership-neutral.

## Acceptance examples

These are conditional static consequences, not executed tests. Numeric address calculations assume the stated 32-bit interpretation and successful preceding calls and accesses.

1. **Scaled caller address.** A third-argument address of 0x1000 produces early destinations including 0x2000, 0x40000, and 0x80000. Adjacent array-element addresses are not substitutes.

2. **Narrowing.** A positive ambient signed 16-bit value of 0x1234, shifted left by five and narrowed, produces 0x4680.

3. **Distinct early observations.** Address-source observations of 1, 2, and 3 produce six zero-store destinations of 0xc0, 0x40, 0x100000, 0x80000, 0x100000, and 0x80000, in order.

4. **Value scale versus destination scale.** If the dependency result used in the 128/512 relationship is 3, the retained value is 0x180, while the word destination is 0x614. A destination of 0x194—3 multiplied by 128 plus 0x14—is not the established destination for this operation.

5. **Retention across calls.** If the retained-state global’s first observation is 3 and a later dependency changes the global to 7, the delayed word store contains 0x60, not 0xe0.

6. **Reload after clearing.** If dependencies change the retained-state global after its later clear but before its second observation, subsequent retained-value byte stores use the observed value, not an assumed zero.

7. **Third global observation.** A third retained-state observation of 1 supplies delayed destination 0x02000014. Its stored word comes from the preceding pointer-derived word read.

8. **Distinct pointer observations.** Second and third pointer-like observations of 0x100 and 0x200 produce byte destinations 0x111 and 0x211. The later retained-base word read uses 0x8000 even if a dependency subsequently changes the global.

9. **Fresh fixed-address reads.** If memory at 0x44 changes between the byte stores of 8 and 5, the associated calls receive separately observed words.

10. **Low-address behavior.** Reaching the locally zero-derived group produces twelve 16-bit zero stores at address zero if accesses complete. A selector byte of 0xff routes a byte store to 0x110.

11. **Terminal transition.** A pre-cycle retained input of 0x00800000 produces first-cycle intermediate byte value 2. Later cycles store zero at independently reselected destinations. Indefinitely completing calls and accesses produce continued activity, not a return.

## Uncertainties

The following remain **documented_only**:

- Reliability of the apparent function boundary and explicit interface.
- Exact signed arithmetic and overflow semantics.
- Actual global storage widths, overlapping symbols, and alias relationships.
- Memory mapping, permissions, alignment requirements, and endianness.
- Dependency identities, calling conventions, and secondary-result validity.
- Whether accessed destinations are ordinary memory or externally observable registers.
- Relative evaluation order of independent reads within compound expressions where not separately established.
- External termination, reset, scheduling, and exception behavior.

Warnings concerning omitted unreachable regions and overlapping global storage limit whole-program interpretation. They do not establish additional reachable behavior.

## Evidence

**Established static evidence:** Explicit access widths; scaled addresses; repeated ordered stores; three early address-source observations; retained versus reloaded globals; intervening call boundaries; separate fixed and displaced address-0x44 reads; and the unconditional terminal cycle.

**Destination-scale evidence:** Word-store address expressions establish scales 4, 8, 16, 512, and 4,096 plus 0x14. The relevant multiplication by 128 supplies retained bases or stored values, including a value paired with a scale-512 destination; it is not evidence for a scale-128 word-store destination plus 0x14.

**Inferred intent:** Possible low-level control activity only. No subsystem-specific purpose is established.

**Verification status:** Static analysis only. No runtime tests have been performed. Acceptance examples state arithmetic and ordering consequences subject to the machine-model assumptions and unresolved dependency contracts.
