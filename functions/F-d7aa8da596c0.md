<!-- Trusted provenance: F-d7aa8da596c0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d7aa8da596c0

## Purpose

F-d7aa8da596c0 performs an ordered sequence of indirect calls, shared-storage accesses, and byte-, halfword-, and word-sized memory mutations, followed by unconditional repetition. The supplied representation contains no normal return.

The observable contract is an execution trace rather than a transformation of a bounded input object. It depends on explicit arguments, incoming machine state, memory contents, and call-produced values. Matching eventual memory contents is insufficient where repeated accesses or intervening calls are observable.

**Inferred intent:** portions resemble initialization followed by ongoing processing. Neither that interpretation nor hardware semantics suggested by storage labels is established.

This document describes static evidence only. No runtime tests have been performed.

## Interface

### Explicit inputs

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use appears. |
| Second | 32-bit uninterpreted value | No explicit use appears. |
| Third | Pointer to a signed 16-bit element | Direct halfword destination and numeric source for scaled addresses. |
| Fourth | 16-bit uninterpreted value | Source for early halfword stores. |

Let **P** denote the numeric third argument and **V** the fourth argument.

The third argument is not established as the base of an ordinary array. Addresses such as 2P, 64P, and 128P are numerical multiples of P, not offsets measured from P.

The absence of explicit uses for the first two arguments does not establish their irrelevance under the actual calling convention or an incorrectly recovered interface.

### Additional entry requirements

Execution also consumes incoming machine values not initialized in the represented body:

- An address-like value used to determine the first call target.
- A 32-bit value shifted left by four for the first call.
- A signed 16-bit value shifted left by five for early halfword stores.

A four-argument invocation therefore does not completely specify entry state.

### Outputs, validity, and completion

There is no explicit return value. Outputs consist of memory-access events, calls, and changes to shared and derived storage.

Uninterrupted execution requires executable call destinations, a compatible calling convention, available call outputs, and valid memory accesses at every reached address. This includes low numeric addresses and address zero. These conditions are not checked.

If every dependency returns and every access succeeds, execution enters a loop without a visible exit. Faults or nonreturning dependencies can prevent later events; no recovery or cleanup path is represented.

## Behavior

### Width and arithmetic model

The representation distinguishes 8-, 16-, 32-, and 64-bit quantities:

- Byte selectors are read unsigned and therefore range from 0 through 255.
- Byte and halfword stores retain the low eight and sixteen bits, respectively.
- Word accesses carry 32-bit values.
- Some call outputs are represented as 64 bits and consumed as separate lower and upper 32-bit portions.

The 64-bit form does not prove a scalar-return ABI; it may describe multiple result registers.

Address calculations use 32-bit quantities. Unsigned operations have width-limited interpretation. Signed left shifts and multiplications do not, by themselves, establish portable overflow behavior. Statements below that simplify such expressions as bit vectors are conditional on 32-bit machine-width arithmetic. Overflowing signed cases remain `documented_only` without instruction-level evidence.

Byte order, access alignment requirements, atomicity, and the exact widths of shared symbols are not established. A cast to a 32-bit value does not alone prove the underlying shared access is 32 bits.

### Entry calls and initial halfword writes

Four calls precede the first direct store:

1. The incoming-state-dependent target receives 2P and the hidden 32-bit entry value shifted left by four.
2. A constant-derived target is called without explicit arguments.
3. Another constant-derived target receives 2P in both visible argument positions.
4. Another constant-derived target is called without explicit arguments.

These calls are observable dependencies, not assumed harmless setup.

Let **H** be the low halfword of the hidden signed 16-bit input shifted left by five, and **Q** the low halfword of P shifted left by seven. The initial halfword-write burst is ordered as follows:

- V at 2P, then H at P.
- V at 128P, then H at 64P.
- Three pairs consisting of V at 128P followed by Q at 64P.
- Four pairs consisting of zero at 128P followed by Q at 64P.

Every repeated write remains an individual event, including when destinations coincide.

### Address-seed read ordering

The subsequent shared address seed is read **three separate times before the first store in this burst**:

- First, to capture a working seed.
- Second, to construct the destination scaled by 32.
- Third, to construct the first destination scaled by 64.

The first halfword store writes zero at 64 times the third read. The second writes zero at the previously constructed destination, 32 times the second read.

Only the following four stores explicitly use the first captured seed: zero at 1,048,576 times that seed, zero at 524,288 times that seed, then the same pair again.

There is no represented call or store between the three seed reads. Nevertheless, their values are not contractually interchangeable: stability across the reads is an additional condition, potentially affected by the memory environment. Aliasing during the stores cannot change the already constructed destinations or captured working seed.

### Call progression and derived halfword writes

The next regions interleave repeated clears of a shared cell with calls carrying zeros, earlier results, shifted results, and the lower and upper words of represented multiword outputs.

Calls with no explicit arguments remain distinct events. An unused result does not make its producing call optional. No clear establishes that shared storage remains zero after a dependency executes.

Several middle regions derive an address **D** from an upper output word shifted left by sixteen. Halfword destinations include:

- 2D and D.
- D plus the low-24-bit extraction shifted right by fourteen.
- 256D.
- 256D plus a call-produced displacement.

For an arbitrary 32-bit value, the offset formed by masking to 24 bits and shifting right by fourteen ranges from 0 through 1023. For D formed by a left shift of sixteen, it is a multiple of four from 0 through 1020 under the bit-vector interpretation.

Writes include zero, retained halfwords, truncated shifted addresses, and a halfword formed from a masked extraction shifted left by fifteen. The latter need not be zero: its low halfword is either zero or 0x8000, depending on the extraction’s low bit.

By contrast, D has a zero low halfword; further left shifts retain that property under width-limited arithmetic. Such simplification affects values, not the existence or order of stores.

A later group derives a smaller address from masked bits of a preceding address, writes through both addresses and their doubles, and performs repeated zero halfword writes at larger scaled destinations.

### Zero-derived accesses and secondary outputs

Another region initializes its working quantities to zero and passes zero-derived shifts through several calls. It then performs twelve zero halfword writes whose represented destinations all reduce to numeric address zero.

There is no null check or alternative destination. Address-zero validity is an environmental requirement, not an established safety property.

Subsequent groups write zero through an explicit call-produced address and its double, and through addresses represented as secondary call outputs. The validity and lifetime of those addresses cannot be inferred from the primary return value.

### Byte-selected updates and partial layouts

A major region uses unsigned byte reads as numerical destination selectors. For selector **B**, the selected destination is B + 17, ranging from address 17 through 272.

Selector sources include scaled call outputs, previously read values, record-derived addresses, and numeric address 1. Selector values are not established as pointers or table entries.

Payloads include low bytes of shifted results, low bytes of word reads, extracted upper portions, and zero. Dependencies intervene between population and later clearing or replacement. A later selector read is fresh; it need not choose the destination previously written.

Partial layout evidence includes:

- Word fields at byte offsets 0 and 4 from certain derived bases.
- An address twelve bytes beyond such a base passed to a dependency.
- Frequent word destinations at scaled bases plus 20.
- Paired byte writes at offsets 17 and 1 from a computed base, in that order.
- A separate byte write at a computed base plus 28.
- A byte at a retained base plus 17 written first with 8 and later with 5, with calls between them.

These offsets do not establish a complete object type, allocation extent, or ownership relationship. Some address calculations scale numeric bases again rather than traverse a conventional record.

### Meaningful shared reads and their ordering

For clarity, the following labels identify storage roles only:

- **Cleared cell:** repeatedly assigned zero during earlier processing.
- **Captured-state cell:** initially assigned a zero-derived value and subsequently reread.
- **Address-like cell:** supplies later byte destinations and a captured address calculation.
- **Extraction-output cell:** receives a right-shifted result.
- **Fixed word:** the word at numeric address 68.

The labels do not imply distinct allocations or nonoverlap.

#### Captured-state cell: initial capture

After zero halfword writes through a secondary output, the captured-state cell is assigned a zero-derived value.

Much later, after paired byte operations and a derived word store, this cell is read and captured **before** the next calls. The captured value survives an intervening sequence of calls and is then shifted left by five for a word store at four times a later result plus 20.

The store uses that captured value, not a new shared read. It is not necessarily zero: intervening dependencies or aliasing may have changed the cell since its initial assignment.

#### Address-like cell: distinct write sites

Before the later explicit clear of the captured-state cell, the address-like cell is read at a byte-clearing site. Its value, converted to an unsigned 32-bit quantity, determines a destination at that value plus 17. Its underlying access width is not established as one byte.

After the captured-state cell’s later clear, there are two further address-like-cell reads at distinct byte-write sites:

- A fresh read determines the destination for a byte taken from a captured shared value.
- Following more calls, another read is captured and determines the destination for the captured payload shifted right by 22.

After additional calls, the **second** of these address-like values is reused to read a word at 64 times that captured value. That word then supplies a self-indexed word store at four times the word plus 20.

This last calculation does not reread the address-like cell. Its earlier write sites do.

#### Captured-state cell: clear and subsequent rereads

The later chronology is:

- Explicitly clear the captured-state cell.
- Execute five calls.
- Store a zero word at four times a call result plus 20.
- Read and capture the captured-state cell.
- Execute further calls and use this captured value for the address-like-cell-selected byte operations described above.
- Read the word at 64 times the captured address-like value and perform its derived word store.
- Read the captured-state cell again, multiply that newly read value by 33,554,432, and retain the resulting destination contribution.
- Execute more calls.
- Store the previously obtained word at the retained destination contribution plus 20.

Thus, the read following the zero word store and the read following the derived read/store sequence are separate observations. Neither may be replaced with the clear value or an earlier capture.

#### Fixed word at numeric address 68

The word at address 68 has three distinct read occasions:

1. After a derived word read and the byte write of 8 at a retained base plus 17, it is read for a call argument.
2. After that call and four further calls, the byte at the retained base plus 17 is written with 5; address 68 is then read again for another call argument.
3. Much later, address 68 is read as the source of a word store at eight times a call result plus 20.

The later sequence extracts bits 20 through 29 of that result, giving an unsigned value from 0 through 1023. Following calls, a word is read at **that extraction plus 68** and copied to another derived destination.

The extracted-address read is a separate memory event, not reuse of the fixed word. Even when its address equals 68, intervening effects remain relevant.

### Remaining word mutations and extraction

Word mutations are interspersed with the byte operations. Destinations frequently take the form four times a result plus 20, but also use scale factors including 8, 16, 512, and 4096.

Sources include zeros, earlier results, scaled addresses, captured shared values, and freshly read words. Some reads follow writes that may alias them.

Near the final region, an unsigned 32-bit call result is shifted right by eighteen and assigned to the extraction-output cell. The extracted value ranges from 0 through 16,383. A subsequent right shift by nineteen of that retained extraction is zero.

A later, independently produced result is also shifted right by eighteen. It is not established as a reread of the extraction-output cell or reuse of the earlier result.

### Terminal repetition

Before the terminal loop, the function performs further word stores and sets a selector-source multiplier to zero. It then reads the selector byte at address 1 and writes the low byte of a call result shifted left by two to the selected destination.

Each loop iteration contains:

- Five ordered calls; the first receives the current shifted result and the retained selector shifted left by eighteen.
- A fresh unsigned byte read at address 1.
- A byte store at the freshly selected address plus 17, using the retained payload shifted right by 22.
- Five more ordered calls, beginning with an argument derived from the first group’s last result shifted left by two.
- Replacement of the next shifted argument from the second group’s last result, and reset of the retained payload to zero.

The first call’s numeric target differs between initial loop entry and subsequent iterations because the locally retained target base changes. The visible destination is 0x08826E89 on initial entry and 0x08826F21 on subsequent iterations.

The first loop iteration may write a nonzero extracted payload. Later iterations write zero for that payload, while still rereading the selector. The retained selector also affects the next iteration’s first call.

There is no visible break, cancellation condition, or normal return.

## Side effects

The function directly accesses shared and calculated storage at byte, halfword, and word widths.

- **Ordering:** repeated writes, fresh reads, and intervening calls must remain distinct.
- **Aliasing:** destinations may overlap shared cells, selector sources, record fields, or one another.
- **Ownership:** no allocation, release, retention, or ownership-transfer guarantee is established.
- **Dependencies:** unknown callees may modify shared storage, invalidate addresses, retain arguments, release memory, fault, or never return.
- **Errors:** no checked failure result, rollback, or cleanup is visible.
- **Concurrency:** no synchronization guarantee is established.
- **Final state:** no ordinary terminating postcondition exists.

## Dependencies

Only the opaque identity **F-d7aa8da596c0** is supplied. Separate opaque dependency identities are unavailable; their identities and contracts remain `documented_only`.

This does **not** mean all numeric targets are unresolved:

- The first target depends on incoming machine state plus 0xFD8.
- Subsequent target expressions use locally assigned constants and constant offsets. Their numeric destinations are statically derivable.
- For example, the second, third, and fourth visible destinations are 0x0881A4D9, 0x0881A4B5, and 0x0881A58D.

A known numeric destination does not establish executable validity, an opaque function identity, calling convention, or behavior. Similar call shapes do not prove identical dependencies. No dependency is assumed to preserve globals or provide memory ownership guarantees.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial stores.** With P = 2, V = 0xABCD, hidden signed halfword input 1, returning calls, and valid destinations, the initial stores are 0xABCD at address 4 and 0x0020 at address 2. The repeated destination pair is 256 and 128; Q is 0x0100.

2. **Separate seed reads.** If the three seed reads yield 1, 2, and 3 in order, the first zero destinations are 192 and 64. The remaining four destinations are 1,048,576; 524,288; 1,048,576; and 524,288. A single-read substitution is not equivalent.

3. **Changed selector.** A selector of 7 selects address 24. If the later read returns 9, its clearing write targets address 26, not address 24.

4. **Captured value versus reread.** If the initial captured-state read yields 3 and dependencies subsequently change that cell to 4, the later left-by-five word source remains 96, assuming defined arithmetic. A separately reached shared reread observes its own current value.

5. **Post-clear observations.** If dependencies change the captured-state cell after its clear, the later capture need not be zero. If it changes again before the read following the derived read/store sequence, that second read supplies the scaled destination independently.

6. **Independent address-68 reads.** If address 68 contains 11 for the first call and 12 for the second, the respective arguments use 11 and 12. A later extracted-address read is not required to return either value.

7. **Extraction and repetition.** An unsigned right-by-eighteen extraction of 0xFFFFFFFF is 16,383; shifting that extraction right by nineteen yields zero. A terminal retained payload of 0x00C00000 produces byte 3 in the first iteration and zero after its reset.

8. **Invalid or nonreturning execution.** P = 0 causes attempted initial stores at address zero without rejection. A fault or nonreturning dependency prevents any obligation to perform later events.

## Uncertainties

The following remain `documented_only`:

- Actual calling convention, signature accuracy, hidden-state requirements, and secondary-result conventions.
- Dependency identities and behavior despite statically derivable later numeric targets.
- Instruction-level signed-overflow and shift semantics.
- Memory mapping, alignment, byte order, atomicity, and address-zero behavior.
- Shared-symbol widths and overlap relationships.
- Object bounds, lifetimes, ownership, and externally induced termination.
- Whether the represented boundary and omitted paths fully describe executable behavior.

These unknowns do not authorize removing explicit accesses or substituting safer addresses.

## Evidence

The supplied static representation is the sole evidence. The prior draft, reviewer statements, symbol names, and analysis comments are not independent behavioral proof.

Established evidence includes represented widths, hidden entry-state uses, ordered reads and writes, constant-derived later call targets, captured versus fresh shared observations, explicit extractions, and unconditional terminal repetition.

Initialization and ongoing-processing interpretations are inferred intent only. No runtime tests, traces, dependency implementations, or instruction-level verification have been performed.
