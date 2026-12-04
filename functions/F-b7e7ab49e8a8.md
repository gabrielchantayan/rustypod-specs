<!-- Trusted provenance: F-b7e7ab49e8a8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b7e7ab49e8a8

## Purpose

F-b7e7ab49e8a8 performs dependency calls interleaved with memory reads, memory writes, and shared-state changes, then enters an unconditional repeating phase. No normal return is visible.

Its established output is an observable execution trace, not a returned computational result. Repeated accesses and dependency boundaries matter independently of final memory contents.

**Inferred intent:** Initialization-like activity followed by continuing processing. No particular device, protocol, or application purpose is established.

**Documentation boundary:** The supplied static representation supports the specific access sequences and data dependencies described below. The remaining setup trace is **documented_only incomplete documentation**: its operation families are summarized, but every call and computed access is not enumerated. Those summaries are not a complete ordered behavioral contract.

## Interface

### Apparent explicit inputs

| Position | Represented form | Visible use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use |
| Second | Opaque 32-bit value | No explicit body use |
| Third | Pointer to 16-bit storage | Numerical address operand for shifts, multiplication, and stores |
| Fourth | Opaque 16-bit value | Payload for early 16-bit stores |

The third input is not established as an array. There is no visible length, capacity, traversal bound, or bounds check. Multiplying its numerical address is not ordinary pointer-relative indexing.

The first two positions may still matter to the actual calling convention. Calls with no represented argument expressions may observe ambient registers or stack state.

### Effective implicit inputs

Execution also depends on an incoming return-link value, another incoming register value, dependency results, additional post-call register contents, shared storage, and computed-address memory.

Some dependency results occupy a represented 64-bit container. Their low and high 32-bit portions have separate subsequent uses.

Stable descriptive labels used here are:

| Label | Meaning |
|---|---|
| **Scale state** | Shared 32-bit scalar read during early clearing |
| **Reset state** | Shared location explicitly cleared five times |
| **Auxiliary state** | Shared location initially written, later captured, cleared again, and reread twice |
| **Shared address** | Pointer-like shared value read three times |
| **Published state** | Shared destination receiving an unsigned result shifted right by eighteen |
| **Fixed word** | 32-bit datum at numerical address 0x44 |

These labels describe access roles, not hardware semantics, ownership, or distinct nonoverlapping objects. Overlapping storage remains possible.

### Outputs, completion, and preconditions

There is no explicit return value or success status. If all preceding operations complete, execution enters a loop without a visible exit.

Each reached indirect target must support the actual calling convention. Every reached memory access must have valid mapping, permissions, width, and alignment for the target environment. No visible checks enforce these conditions.

No allocation, release, ownership transfer, or lifetime extension is established. Dependencies must not be assumed to preserve globals, preserve referenced memory, or acquire or release ownership.

### Arithmetic and layout

The representation uses 32-bit address operands, 8-bit and 16-bit narrowing, 32-bit word accesses, and some 64-bit result containers. Unsigned byte selectors range from 0 through 255.

Offsets such as 1, 4, 0x11, 0x14, 0x1c, and twelve bytes beyond a base establish individual accesses, not a complete record layout.

Signed shifts, signed multiplication overflow, integer-to-address conversion, endianness, and target wraparound require additional evidence. Numerical examples below are conditional on arithmetic being valid under the target semantics.

## Behavior

### Initial calls and early 16-bit stores

The first indirect target depends on incoming return-link state. Subsequent targets derive from code-associated values and offsets. Several early dependency results are shifted left by two and passed to later calls. These calls precede the first explicit stores.

Two later argument-bearing calls use shifted numerical forms of the third input; one also uses the implicit incoming register shifted left by four. Intervening calls remain observable.

Let **entry address** mean the numerical third input. The following early stores are established, in order:

1. Write the fourth input as 16 bits at twice entry address.
2. Write the low sixteen bits of entry address shifted left by fifteen at entry address.
3. Perform eight pairs of 16-bit stores. Each pair writes first at 128 times entry address, then at 64 times entry address:
   - The first four 128-times writes contain the fourth input.
   - The last four 128-times writes contain zero.
   - The first 64-times write contains the shift-by-fifteen value.
   - The remaining seven contain the low sixteen bits of entry address shifted left by seven.

Aliasing does not remove or reorder these accesses. Equal-value writes are still separate operations.

### Scale-state reads and ordered clearing

The early shared-value clearing group distinguishes three reads of **Scale state**:

1. Capture its original value for four later large-scale destinations.
2. Read it again to form a retained destination at thirty-two times that read.
3. Read it again to form the first store destination at sixty-four times that read.

The resulting 16-bit zero stores occur in this order:

| Store | Destination |
|---|---|
| 1 | Sixty-four times the third read |
| 2 | Retained thirty-two-times destination from the second read |
| 3 | 1,048,576 times the original capture |
| 4 | 524,288 times the original capture |
| 5 | 1,048,576 times the original capture |
| 6 | 524,288 times the original capture |

No dependency call separates these three reads. Nevertheless, they are distinct represented reads, and the later stores retain their specified captures. In particular, a store that aliases Scale state does not turn the four large-scale destinations into fresh shared-state reads.

### Reset-state clearing and result propagation

Five explicit clears of **Reset state** appear in this order:

1. Immediately after the Scale-state clearing group.
2. After a four-zero-argument call, an intervening call, a two-zero-argument call, and another intervening call.
3. After further zero-bearing calls and dependency-result forwarding.
4. After the long derived-address 16-bit update region and its trailing repeated clears.
5. After another call sequence and twelve 16-bit zero stores whose destinations, under the represented zero-valued arithmetic, are numerical address zero.

No direct read of Reset state is shown. None of these clears establishes its value after subsequent dependency calls.

The intervening propagation includes forwarding both words of represented 64-bit results. High words supply shifts by sixteen and other amounts used in subsequent arguments and addresses. Replacing these results with only their low words loses established data dependencies.

### Remaining 16-bit setup

The long middle region alternates calls with 16-bit stores. Established address forms include:

- Twice a dependency-derived address.
- That address plus its low twenty-four bits shifted right by fourteen.
- That address multiplied by 256.
- A dependency-produced offset added to the 256-times address.
- A separate destination formed from masked bits shifted right by eight.

Stored values include zero, retained narrowed values, shifted addresses, and narrowed dependency results. Calls separate some stores that otherwise have related destinations.

Later groups use additional post-call register contents as addresses. Their ABI meaning is unresolved; treating them as conventional returned pointers would add an unsupported contract.

This region is **documented_only incomplete documentation** beyond the specific ordering stated above. Its summarized address forms do not authorize reordering, merging repeated accesses, or reconstructing an ordinary array layout.

### Byte-selected and word-sized setup

A recurring operation reads an unsigned byte from a computed address, then writes a byte at the selector value plus 0x11. The resulting selected destination ranges from 0x11 through 0x110.

Other writes directly use a computed base plus 1, 0x11, or 0x1c. They are not necessarily selector operations.

The setup also contains many 32-bit stores at scaled destinations plus 0x14. Scaling factors differ; these stores do not establish one common object layout.

Some regions read words at a base and base plus four, then pass base plus twelve to a dependency. This establishes those offsets only. It does not establish allocation size or ownership.

A word retained before a dependency call remains distinct from a later reload. Likewise, a selector reread after calls must not be replaced by its earlier value.

### Auxiliary-state, shared-address, and fixed-word access chronology

The following chronology preserves the known shared accesses and their uses. Numerous setup operations occur between entries; only the explicitly described local sequences are fully enumerated.

1. **Initial Auxiliary-state write.** After post-call 16-bit clears, Auxiliary state receives a represented word value derived from an explicitly zero-valued unsigned quantity. The written value is zero.

2. **Shared-address read 1.** Much later, Shared address is read and converted to a numerical address operand. A zero byte is written at that captured address plus 0x11. This is a direct shared-address-derived destination, not a destination selected by a byte read. The capture also supplies subsequent call arguments and later derived selector addressing.

3. **Auxiliary capture 1.** Later still, a 32-bit store derived from a high result word precedes a read of Auxiliary state. That read is captured before the following dependency calls. After those calls, the captured value shifted left by five is stored as a word at four times a dependency result plus 0x14. It is not reloaded for that store.

4. **Fixed-word read 1.** A word is read through a retained base and shifted left by ten. A byte value of 8 is then written directly at that base plus 0x11. A fresh 32-bit read at numerical address 0x44 supplies the second argument of a call whose first and third arguments are the shifted word.

5. **Fixed-word read 2.** Four further calls follow the first Fixed-word-using call, the last yielding a result. The function writes byte value 5 at the same retained base plus 0x11. It then reads numerical address 0x44 again for a separate call, paired with that latest result shifted left by two. The first Fixed-word capture is not reused.

6. **Second Auxiliary-state clear.** After substantial further setup, Auxiliary state is explicitly cleared again.

7. **Auxiliary capture 2.** Five calls follow that clear: one with four zero arguments, then four without explicit argument expressions. The final result selects a 32-bit zero-store destination at four times the result plus 0x14. Only after that store does the function read and retain Auxiliary state again. Thus even a store aliasing Auxiliary state could affect this capture.

8. **Shared-address read 2.** Five more calls occur after Auxiliary capture 2. Shared address is freshly read. The low eight bits of Auxiliary capture 2 are written directly at this second address plus 0x11. Following call arguments also use the retained Auxiliary capture, including a left shift by two and a right shift by six.

9. **Shared-address read 3.** After intervening calls, Shared address is read a third time. The low eight bits of Auxiliary capture 2 shifted right by twenty-two are written at this third address plus 0x11. The second address capture is not reused.

10. **Auxiliary capture 3 and a separate scaled destination.** Five calls follow that third shared-address byte write. A word is read at sixty-four times the third Shared-address capture. The word is stored at four times its own numerical value plus 0x14. Auxiliary state is then freshly read, and that new value multiplied by 0x02000000 becomes a retained destination base. Five calls intervene before the previously read word is stored at that retained base plus 0x14.

11. **Fixed-word read 3.** Later, a dependency supplies an unsigned 32-bit result. Numerical address 0x44 is read again, and that word is stored at eight times this result plus 0x14. This third read supplies a stored value, not a call argument.

12. **Distinct computed-address word read.** The same unsigned result is masked with 0x3fffffff and shifted right by twenty. After five intervening calls, a word is read at that transformed value plus 0x44 and stored at four times a later dependency result plus 0x14. This is not established as another read of numerical address 0x44: its offset depends on the transformed result.

Unknown dependency mutation prevents equating Auxiliary captures 1, 2, and 3, or Shared-address reads 1, 2, and 3. Earlier clears do not establish later captured values.

The three Fixed-word reads are also independent. Dependency calls separate them, and no preservation guarantee is supplied.

### Published state and final preparation

Later, an unsigned 32-bit dependency result is shifted right by eighteen and written to **Published state**. Its represented value is at most 0x3fff. The retained shifted value supplies subsequent call arguments; shifting it right by nineteen yields zero.

A separate later dependency result undergoes the same unsigned right shift. It is not established to equal the published value.

Before the terminal phase, the function performs further selector rereads and word stores. A selector retained from a read at numerical address 1 is forwarded into a later word store whose destination depends on additional post-call register contents.

These remaining preparation operations are **documented_only incomplete documentation**, not an exhaustive ordered trace.

### Terminal repeating phase

The terminal selector base has been explicitly set to zero and is not visibly changed. Its selector-read address, thirty-two times that base plus one, is therefore numerical address 1.

Before the loop:

- A dependency result shifted left by two becomes the **current shifted result**.
- That value is also retained separately as the **initial retained word**.
- An unsigned selector byte is read at address 1.
- The low eight bits of the current shifted result are written at selector plus 0x11.

Each iteration then preserves this order:

1. The first call receives the current shifted result and the **previously retained selector shifted left by eighteen**.
2. Four calls without explicit argument expressions follow; the last supplies a result.
3. The selector is freshly read at numerical address 1.
4. The low eight bits of the initial retained word shifted right by twenty-two are written at the fresh selector plus 0x11.
5. A result-forwarding call receives the result from step 2 shifted left by two.
6. Four more calls without explicit argument expressions follow; the last result, shifted left by two, supplies the next current shifted result.
7. The separately retained word is set to zero.

Consequently, the right-shifted byte write depends on the initial retained word only in the first iteration. Every later such write contains zero. The current shifted result can still change and continues to supply the first call.

The newly read selector becomes the retained selector for the next iteration. Calls may change address 1 before a reread, but the first call uses the previous capture.

The first iteration’s initial call target derives from the pre-loop target state; subsequent iterations use the loop-carried target state. Their equivalence is not established.

There is no visible exit condition, counter, delay, sleep, or bounded iteration count.

## Side effects

Established side effects include ordered 8-bit, 16-bit, and 32-bit stores; shared-state reads and writes; computed-address reads; and indirect calls with retained or freshly obtained operands.

Repeated equal-value stores remain separate observable accesses. Aliasing and access-sensitive mappings can make their order significant.

No rollback, transaction boundary, diagnostic, recoverable error path, or successful normal return is shown. If execution stops at a dependency or memory access, preceding effects are not visibly undone.

No atomicity, synchronization, memory-barrier, thread-safety, interrupt-safety, or reentrancy guarantee is established.

## Dependencies

The supplied identity map establishes only **F-b7e7ab49e8a8**. No opaque function IDs are supplied for its indirect targets. Those targets remain **documented_only unresolved dependencies**; no identities or equivalences are invented.

Established interactions include calls with zero through four explicit argument expressions, 32-bit results, split 64-bit results, and additional post-call register values used by later accesses.

Dependency semantics remain unknown: accepted inputs, register preservation, shared-memory mutation, blocking, exceptions, nonreturning behavior, and ownership effects.

Visible argument dependencies remain established despite those unknown semantics. In particular, the terminal selector shift and result-forwarding shift are not unresolved merely because their callees are unresolved.

## Acceptance examples

These are conditional static examples, not executed tests.

- **Early repeated stores:** If execution reaches writable early destinations, an access trace preserves four fourth-input writes followed by four zero writes at the 128-times destination, interleaved with eight writes at the 64-times destination. One final clear is insufficient.

- **Narrowing:** For valid target arithmetic, an even entry address produces zero when shifted left by fifteen and narrowed to sixteen bits; an odd address produces 0x8000. This does not establish that an odd 16-bit destination is aligned.

- **Scale-state captures:** If the three Scale-state reads differ, the first clear uses sixty-four times the third read, the second uses thirty-two times the second read, and the remaining four use the original capture.

- **Auxiliary mutation:** If Auxiliary capture 2 is 0x00400001, the second Shared-address destination receives byte 1, and the third receives byte 1 from the right-shifted capture. A different Auxiliary capture 3 independently controls the later 0x02000000-scaled destination.

- **Fixed-word changes:** If the first and second reads at address 0x44 differ, their calls receive different second arguments. A later computed offset of 1 makes the computed-address read occur at 0x45, not 0x44; validity of that word access remains conditional.

- **Selector boundaries:** Selector zero selects 0x11; selector 0xff selects 0x110. Sign extension does not preserve this behavior.

- **Terminal ordering:** If the retained selector is 2 and dependencies change address 1 to 7, the first call still receives 0x00080000 as its second argument. The subsequent byte write uses destination 0x18.

- **Terminal transition:** If the initial retained word is 0x00c00000, the pre-loop byte is zero and the first loop’s right-shifted byte is 3. Later right-shifted bytes are zero, even if new current shifted results are nonzero.

- **Interrupted progress:** A nonreturning dependency prevents later operations. A fault has no established recovery path. Neither implies successful normal completion.

## Uncertainties

The following remain **documented_only**:

- Actual ABI and meanings of implicit and post-call register values.
- Indirect dependency identities and semantics.
- Exact storage extents, overlap, and shared-address load width.
- Valid input ranges, mappings, alignment, endianness, and fault behavior.
- Target arithmetic where signed overflow or address conversion matters.
- Ownership, lifetime, concurrency, and memory ordering.
- Whether unusual low-address accesses faithfully represent executable behavior.
- The unenumerated portions of the setup trace.

No earlier clear or superficially similar access resolves these uncertainties.

## Evidence

Evidence consists solely of the supplied static representation. Embedded names, comments, prior prose, and feedback are not independent proof.

Established observations include access widths, repeated-store order, separate shared captures, three distinct reads at numerical address 0x44, the additional computed-address read, result splitting, and the unconditional terminal back edge.

Initialization followed by continuing processing is inferred intent only.

No implementation inspection beyond the supplied representation, runtime execution, or runtime tests have been performed.
