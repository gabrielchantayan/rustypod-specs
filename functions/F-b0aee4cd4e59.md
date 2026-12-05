<!-- Trusted provenance: F-b0aee4cd4e59; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b0aee4cd4e59

## Purpose

F-b0aee4cd4e59 performs an ordered sequence of indirect calls, global accesses, and computed-address memory updates, followed by an unconditional loop.

Its established behavior is a state-changing execution trace rather than an operation with a normal completion result. The represented accesses include 8-bit, 16-bit, and 32-bit loads or stores; repeated writes to the same address; and addresses derived from explicit inputs, implicit entry state, global reads, and dependency results.

If execution reaches the terminal loop, every subsequent memory access completes, and every dependency returns normally, the function never returns.

**[INFERENCE]** The repeated clearing and scaled-address accesses could serve initialization or low-level control. No particular device, subsystem, or application purpose is established.

This contract describes the supplied static representation. It does not establish that the recovered interface or arithmetic faithfully represents an executable implementation.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit consumption appears in the body. |
| Second argument | 32-bit opaque value | No explicit consumption appears in the body. |
| Third argument | Address of signed 16-bit storage, repeatedly converted to a 32-bit integer | Supplies store addresses and numerical operands for address and value derivation. |
| Fourth argument | 16-bit opaque value | Supplies repeated initial halfword stores. |

The third argument has no established allocation length or array interpretation. Multiplying its numerical address is not evidence of indexing within an owned buffer.

### Implicit inputs

The representation also consumes:

- An incoming control-related value used to derive the first indirect target.
- An incoming register-sized value shifted left by four for the first call.
- Incoming signed 16-bit state shifted left by five for early stores.
- Global values described below.
- Secondary call-result state whose complete return convention is unavailable.

Consequently, the four explicit arguments alone do not determine execution.

### Global-state terminology

The following are document-local storage roles, not recovered public symbols:

| Role | Represented use |
|---|---|
| Seed global | Three 32-bit reads supplying the initial seed-derived destinations. |
| Clear global | Repeated explicit zero assignments. |
| State global | A zero-derived assignment, later read, another zero assignment, and two further reads. |
| Selector global | Three separate reads selecting byte destinations or supplying later address calculations. |
| Address-0x44 global | Repeated 32-bit reads from numerical address 0x44. |
| Supervisor-associated global | Assignment of an unsigned call result shifted right by 18. |

These roles do not establish disjoint storage. Supplied annotations warn of overlapping global symbols. In particular, the relationship between the clear global and selector global remains unresolved.

The selector global’s storage width and original signedness are not established by its displayed uses. Its reads must not automatically be treated as unsigned byte loads.

### Outputs, preconditions, and errors

No ordinary return value, success indicator, output extent, or completion notification is established.

Progress requires callable indirect targets, valid implicit state, and accessible memory for every reached access at its represented width. Alignment requirements and permitted numerical address ranges are unknown.

No visible validation, failure-result branch, rollback, or cleanup mechanism protects these accesses. A fault or nonreturning dependency can stop progress after partial effects. Environment-specific fault handling is **documented_only**.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit, 16-bit, and 32-bit accesses. Narrow stores retain the corresponding low-order bits; they do not saturate.

Most address calculations use 32-bit operands. Unsigned right shifts zero-fill. Some represented results occupy 64 bits and are consumed as separate low and high 32-bit portions. This does not establish whether the actual dependency returns a scalar or multiple machine-level values.

A 32-bit modular interpretation is useful for conditional examples, but signed overflow, signed left shifts, pointer conversion, and actual address width remain unresolved. Widening intermediate calculations to 64 bits can change destinations and is not justified as an equivalent transformation.

Repeated loads remain separate dependencies on storage. A captured value remains distinct from a later explicit reread, regardless of whether intervening calls preserve it. The required ordering is the displayed access order; no additional hardware barrier or concurrency guarantee is established.

### Initial calls and argument-derived stores

Four indirect calls precede the first explicit memory stores. The first receives twice the numerical third-argument address and the incoming register-sized value shifted left by four. The third receives the doubled address and its earlier captured doubled value. The other two display no explicit arguments.

The subsequent halfword-store history is:

- The fourth argument at twice the third-argument address.
- The incoming signed 16-bit state shifted left by five, narrowed to 16 bits, at the third-argument address.
- The fourth argument at 128 times that address, followed by the shifted incoming state at 64 times that address.
- Three more alternating pairs: the fourth argument at the 128-times destination, then the low 16 bits of the third-argument address shifted left by seven at the 64-times destination.
- Four further alternating pairs: zero at the 128-times destination, then the same truncated shifted-address value at the 64-times destination.

Thus, the 128-times destination receives four fourth-argument writes followed by four zero writes. The 64-times destination receives one shifted-entry-state write followed by seven shifted-address writes.

Multiplicity and ordering are part of the represented trace, even when final ordinary memory contents would be unchanged by consolidation.

### Three seed-global reads and six clearing stores

The seed global is read three times before the six zero halfword stores:

1. The first read is captured for all four large-scale destinations.
2. The second read supplies the 32-times destination.
3. The third read supplies the 64-times destination.

The stores then occur in this order:

| Store | Destination |
|---|---|
| First | 64 times the third captured seed value |
| Second | 32 times the second captured seed value |
| Third | 0x100000 times the first captured seed value |
| Fourth | 0x80000 times the first captured seed value |
| Fifth | 0x100000 times the first captured seed value |
| Sixth | 0x80000 times the first captured seed value |

All six stores write zero.

No indirect call is displayed between these three reads. Nevertheless, describing them as one captured read would discard the displayed access history. Their equality requires an additional stable-storage assumption; it is not an established equivalence.

The clear global is subsequently assigned zero. Additional zero assignments occur between later call and store regions.

### Call-derived halfword updates

The next region interleaves indirect calls with halfword stores. Results are shifted, duplicated into call arguments, split into 32-bit portions, and reused as addresses.

Recurring destination relationships include:

- Twice a derived address.
- A derived address plus its low 24 bits shifted right by 14.
- The derived address itself.
- 256 times a derived address.
- A later call result added to that 256-times address.

Values include zero, narrowed shifted addresses, earlier captured halfwords, and masked fragments. One fragment is obtained by retaining 30 bits, shifting right by 20, shifting left by 15, and narrowing to 16 bits.

These are individual address relationships, not a contiguous buffer layout. Under a 32-bit modular interpretation, some successive shifts discard every remaining bit and produce numerical address zero. No presumed hardware base may replace that result.

A later explicitly zero-derived region issues twelve zero halfword stores to numerical address zero, conditional on the represented zero-valued operands retaining their values and accesses completing.

After further calls, one displayed return supplies two zero halfword stores, at twice its address and at its address. Four secondary-result address groups follow: the first three each perform four alternating zero stores at twice the supplied address and at the address itself; the fourth performs two such stores.

No allocation, extent, lifetime, or ownership guarantee accompanies these addresses.

### Long byte and word-update region

Immediately before this region, the state global receives a zero-derived 32-bit assignment. With the displayed operand equal to zero, the assigned value is zero.

The region repeatedly combines calls with:

- Unsigned byte-selector loads.
- Byte stores through selector-derived destinations.
- Word stores and loads at scaled addresses, frequently with displacement 0x14.
- Reuse of earlier captured values across intervening calls.

For an actual unsigned byte selector, adding 0x11 produces a destination from 0x11 through 0x110 inclusive. This range does not apply automatically to selector-global reads or full-word-derived destinations.

Byte values include zero, low bits of shifted results, low bytes of word loads, and low bytes of words shifted right by 22. Repeated selector loads occur after intervening calls and writes and need not agree.

Word accesses use multiple scales, including 4, 8, and 16, as well as larger powers of two. Displacements such as 0x04, 0x08, 0x0c, 0x14, 0x1c, and 0x44 establish access relationships, not a public structure definition.

Two later groups load words at a computed base and base plus four. The first word participates in deriving the selector-load address; the second supplies the written byte. Base plus twelve is passed to dependencies. No object extent or ownership follows from these offsets.

### First state-global read

During the word-update portion, the state global is read after a separate word store and before further indirect calls. Its captured value is later shifted left by five and written as a 32-bit value at four times a subsequent call result plus 0x14.

This is a fresh global read, not a reuse of the earlier zero assignment. Neither the calls nor potentially aliasing writes preceding it are known to preserve the global.

### Selector-global access history

Three direct reads of the selector global are visible.

**First read, during the long update region:** its value is converted to unsigned 32-bit form and captured. A zero byte is written at that value plus 0x11. The captured value is subsequently forwarded to dependencies and used to derive another selector-load address. This direct global read is distinct from that later byte load.

**Second read, much later:** after the state global’s second assignment and subsequent capture described below, the selector global is read directly for a byte destination at its current value plus 0x11. The stored byte is the low eight bits of the captured state-global value.

**Third read, after intervening calls:** a new selector-global value is captured. A byte containing the low eight bits of the captured state-global value shifted right by 22 is written at this new value plus 0x11.

After additional calls, this third captured selector value also supplies a 32-bit load address: 64 times that captured value. The loaded word is then stored at four times its own numerical value plus 0x14.

The third selector capture is reused for that scaled load; the earlier selector captures are not substitutes for it. No preservation contract establishes equality among the three direct global reads.

### Address-0x44 global access history

The accesses to numerical address 0x44 must remain distinct from later computed-address accesses.

First, after loading a word from a derived base and shifting it left by ten, the function writes byte value 8 at that base plus 0x11. It then reads a 32-bit value from numerical address 0x44 to supply a dependency argument.

After intervening calls, it writes byte value 5 at the same captured base plus 0x11. It then reads numerical address 0x44 again for another dependency argument. The second read may differ from the first.

Much later, a third 32-bit read from numerical address 0x44 supplies a word store at eight times a captured unsigned call result plus 0x14.

A derived value is then obtained from that captured result by retaining its low 30 bits and shifting right by 20. After further calls, a separate 32-bit load occurs at that derived value plus 0x44. Its result supplies a store at four times a newer call result plus 0x14.

Under the displayed unsigned interpretation, the derived value ranges from 0 through 1023, so this computed load ranges from address 0x44 through 0x443. It coincides with numerical address 0x44 only when the derived value is zero. Even then, it remains a later, separate read.

### Second state-global assignment and remaining reads

After the later paired-word and byte-update groups, the state global is assigned zero again.

Five indirect calls follow. A zero word is then stored at four times the latest result plus 0x14, followed by a fresh read of the state global. This second captured state-global value is retained across further calls and supplies both:

- The low-byte write using the second direct selector-global read.
- The shifted-right-by-22 byte write using the third direct selector-global read.

It also contributes shifted call arguments. Its value is not established as zero merely because the earlier assignment wrote zero.

Later, after the word load using the third selector capture and its ensuing word store, the state global is read a third time. This new value is multiplied by 0x2000000 to derive a destination base before another group of calls. After those calls, the previously loaded word is stored at that captured base plus 0x14.

This final read cannot be replaced by either earlier state-global capture.

### Supervisor-associated update and terminal loop

An unsigned 32-bit call result shifted right by 18 is assigned to the supervisor-associated global. The resulting value lies between 0 and 16,383. Its label does not establish an exception or processor-mode transition.

Before the terminal loop, the function captures a call result shifted left by two, reads an unsigned byte from numerical address one, and writes the captured result’s low byte at the selector plus 0x11.

Each loop iteration contains:

- Five ordered indirect calls.
- A fresh unsigned byte read from numerical address one.
- A byte write at that selector plus 0x11.
- Five further indirect calls.

The first loop write uses the low eight bits of the pre-loop captured word shifted right by 22. At the end of that iteration, the word supplying this write value is set to zero. Subsequent loop writes therefore write zero.

The next iteration’s first call operand is separately refreshed from the latest result shifted left by two. Its other operand depends on the most recently captured selector. Calls and selector rereads continue indefinitely; zero byte values do not make the loop inert.

## Side effects

Direct effects are the represented stores and global assignments. Dependencies may additionally change memory, globals, control state, or resource ownership.

No visible operation establishes allocation, release, ownership transfer, synchronization, state restoration, or transactional behavior.

Computed destinations may alias one another, globals, later load sources, or dependency-visible storage. Earlier writes can therefore affect later reads. Unknown dependency effects provide an additional reason not to substitute earlier captures for explicit rereads.

Repeated stores and calls cannot be removed solely because they appear redundant in a final-memory-state model. Whether storage is ordinary memory, device-backed, or otherwise access-sensitive is unresolved.

## Dependencies

| Opaque ID | Boundary |
|---|---|
| F-unknown-01 | Initial indirect invocation whose target depends on incoming control-related state. |
| F-unknown-02 | Collective reference to all other unresolved indirect invocation sites. |

These IDs are document-local. F-unknown-02 does not assert that its sites share a target or contract.

Target identity, calling convention, complete result-register definitions, global preservation, ownership effects, failure behavior, reentrancy, and termination are **documented_only**. No dependency is assumed to preserve a global or to acquire, retain, or release memory.

The caller visibly consumes results without an established failure-result check.

## Acceptance examples

These are conditional static criteria, not executed tests. Arithmetic examples assume the stated 32-bit interpretation and successful accesses and calls.

1. **Initial multiplicity:** With valid derived destinations, the 128-times third-argument destination receives four fourth-argument halfword writes, then four zero halfword writes, interleaved with the specified 64-times writes.

2. **Narrowing:** Incoming 16-bit state 0x0801 shifted left by five yields a stored halfword of 0x0020, not a saturated value.

3. **Independent seed reads:** If the three ordered seed reads yield 1, 2, and 3, the six zero-store destinations are 192, 64, 0x100000, 0x80000, 0x100000, and 0x80000. Using one seed for all six does not match.

4. **Unsigned byte selection:** A byte-selector load of 0xff selects numerical destination 0x110. Interpreting it as signed −1 changes behavior.

5. **First state-global capture:** If the first explicit state-global read yields 3, its later shifted word store writes 96, even though the earlier assignment wrote zero.

6. **Later state-global capture:** If the read following the second zero assignment yields 0x00c000ab, the two later direct-selector writes carry 0xab and 3, respectively. They need not target the same address.

7. **Selector captures:** If the second and third selector-global reads yield 0x20 and 0x30, those byte destinations are 0x31 and 0x41. The subsequent scaled word load uses 0xc00, derived from the third capture.

8. **Final state-global reread:** If the final state-global read yields 2, its captured destination is 0x4000014. Reusing the preceding state capture would be incorrect unless independently equivalent.

9. **Address-0x44 rereads:** If intervening dependencies change the word at 0x44, the arguments following byte writes 8 and 5 must use their respective fresh reads.

10. **Computed 0x44 displacement:** If the later captured result is 0x00400000, the derived value is 4 and the subsequent computed load uses address 0x48, not 0x44.

11. **Loop transition:** A pre-loop captured word of 0x00c00000 produces first-loop byte value 3. Later loop byte values are zero, with calls and selector rereads continuing.

12. **Termination and faults:** Successful execution after loop entry has no normal return. An inaccessible destination has no established graceful error result or rollback.

## Uncertainties

- **documented_only — Interface:** Explicit parameters omit consumed entry and secondary-result state.
- **documented_only — Arithmetic:** Machine-level overflow, signed shifts, pointer conversion, and address width require confirmation.
- **documented_only — Layout:** Endianness, alignment, storage extents, selector-global width, and memory-region purposes are unavailable.
- **documented_only — Global identity:** Overlap annotations prevent assuming that separately described roles are disjoint.
- **documented_only — Access observability:** The representation displays separate accesses but does not establish volatility, atomicity, barriers, or external mutation rules.
- **documented_only — Dependencies:** Preservation, ownership, faults, result conventions, and termination remain unresolved.
- **documented_only — Control flow:** Annotations report removed unreachable regions; their correctness and contents are unavailable.
- **documented_only — Executability:** Zero and small-address accesses may be meaningful in the actual environment or may reflect representation limitations.
- **[INFERENCE] — Intent:** Initialization or low-level control is plausible, not established.

## Evidence

Evidence consists solely of the supplied static representation and annotations, treated as untrusted observations.

Established static observations include distinct seed-global reads; the complete represented state-global assignment/read history; three direct selector-global reads; three reads from numerical address 0x44 followed by a separate computed-address load; narrow-store ordering; result-derived accesses; and an unconditional terminal loop.

No implementation access, dependency inspection, runtime execution, smoke run, or runtime tests have been performed. Acceptance examples express conditional consequences of the representation, not observed execution results.
