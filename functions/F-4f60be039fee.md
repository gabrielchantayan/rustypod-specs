<!-- Trusted provenance: F-4f60be039fee; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4f60be039fee

## Purpose

F-4f60be039fee performs a stateful sequence of indirect calls, address-derived memory accesses, and global updates, followed by an unconditional processing cycle with no visible exit.

No domain-level purpose is established. Repeated clearing and control-byte writes suggest initialization or control sequencing, but that is **inferred intent**, not a guarantee that this is a reset routine, allocator, driver, or interpreter.

This contract describes the supplied static representation. Execution depends on unresolved calling conventions, additional incoming machine state, accessible computed addresses, and arithmetic semantics not fully established by that representation. Runtime validity and reachability remain **documented_only**.

## Interface

### Explicit arguments

| Position | Represented width and form | Visible role |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Address of a signed 16-bit quantity, also converted to a 32-bit numerical address | Supplies initial destinations and scaled address values. |
| Fourth | 16-bit opaque value | Supplies several early halfword stores. |

The initial contents at the third argument’s address are not explicitly read before being overwritten. Absence of visible uses for the first two arguments does not establish their irrelevance to the actual calling convention or unresolved callees.

The following descriptive terms are used:

- **Input address:** numerical address supplied by the third argument.
- **Input halfword:** fourth argument’s 16-bit pattern.
- **Entry word:** additional incoming 32-bit machine value.
- **Entry halfword:** additional incoming 16-bit machine value.
- **Entry control address:** incoming state used to derive the first indirect-call destination.

These terms do not identify recovered implementation variables.

### Required execution context

The four explicit arguments do not determine execution. The body also depends on incoming machine state, global storage, primary and secondary call results, and memory reached through numerical address calculations.

For global-access ordering, this contract assigns descriptive storage labels:

- **Seed storage:** supplies the early clearing destinations.
- **Region A:** receives five explicit clears.
- **Region B:** receives an initial zero-derived assignment and a later explicit clear, with separate intervening and subsequent reads.
- **Address storage R:** supplies three separately observed address values.
- **Region C:** receives a right-shifted call result.

These labels establish neither disjoint storage nor field meaning. The supplied global declaration context does not establish all widths or overlaps.

### Output, completion, and preconditions

No ordinary return value is represented. If execution reaches the final cycle and every later call and access completes normally, the operation does not return.

Each executed call target must be callable under the actual convention. Every computed memory access must satisfy the target’s permission and alignment requirements. No explicit checks establish these preconditions.

There is no represented error code, recovery path, rollback, or exception translation. A fault, interruption, or nonreturning callee can stop progress after an arbitrary completed prefix.

## Behavior

### Arithmetic and access model

The representation includes 8-bit stores and unsigned byte reads, 16-bit stores, and 32-bit reads and writes. Certain call results are represented as 64-bit containers whose low and high 32-bit portions are consumed separately.

Numerical address multiplication is not pointer-relative indexing. Twice the input address does not mean two bytes after it. A word access at a computed base plus 20 establishes that offset and width, not a complete structure layout.

Stores retain the destination width’s low bits. Unsigned right shifts operate on bit patterns. Signed left shifts, signed overflow, and integer-to-address conversion are not fully established. Arithmetic examples involving overflow are conditional on 32-bit wrapping and low-bit truncation.

An expression evaluation visible in the representation is distinguished from a physical machine load. The former can be established even when volatility, concurrency, and actual load instructions are unknown.

### Entry calls and halfword writes

Four indirect calls precede the first explicit store:

- The first receives twice the input address and the entry word shifted left by four. Its target depends on the entry control address.
- The second has no explicit arguments.
- The third receives twice the input address in both visible argument positions.
- The fourth has no explicit arguments.

These targets must not be treated as identical. A call with no explicit arguments may still consume machine state.

The following uninterrupted halfword burst begins with the input halfword at twice the input address, then the low 16 bits of the entry halfword shifted left by five at the input address.

Eight ordered pairs follow. Each pair writes first at 128 times the input address, then at 64 times that address:

| Pairs | First store’s value | Second store’s value |
|---|---|---|
| First | Input halfword | Low 16 bits of entry halfword shifted left by five |
| Next three | Input halfword | Low 16 bits of input address shifted left by seven |
| Final four | Zero | Low 16 bits of input address shifted left by seven |

All 18 stores are separate events. Aliasing or repeated values does not collapse their ordering.

### Seed observations and first three clears of Region A

Before the first seed-derived store, **three separate evaluations of seed storage** occur in this order:

1. An observation retained for the final four destinations.
2. An observation used to prepare the second destination.
3. An observation used for the first destination.

The six zero halfword stores then target:

| Store order | Supplying observation | Numerical multiplier |
|---|---|---:|
| First | Third | 64 |
| Second | Second | 32 |
| Third | First, retained | 1,048,576 |
| Fourth | First, retained | 524,288 |
| Fifth | First, retained | 1,048,576 |
| Sixth | First, retained | 524,288 |

The final four calculations do not reread seed storage. The three observations are not contractually equal. Physical machine-load count remains unresolved, but these expression evaluations and their uses are established.

**Region A clear 1** follows the six stores. Four calls follow: a four-zero call, its following call, a call with two retained zero arguments, and its following call.

**Region A clear 2** follows those four calls. Eight calls then propagate results through argument patterns including a result shifted left by eight, a result passed alongside zeros, and a result supplied twice.

**Region A clear 3** follows that eight-call sequence, before the extended split-result and halfword-processing phase.

Each clear is an ordered assignment of zero. None guarantees that Region A remains zero across calls or potentially aliasing computed writes.

### Result-derived halfword processing

The next phase repeatedly splits represented 64-bit results, forwards their low and high portions, and retains high portions for later calculations. Several address seeds are formed by shifting a retained 32-bit result left by 16.

Halfword destinations include twice a seed, the seed itself, and the seed plus a displacement obtained by masking its low 24 bits and shifting right by 14. The general displacement expression ranges from 0 through 1023 bytes. For these left-by-16 seeds under 32-bit wrapping, only multiples of four from 0 through 1020 occur.

The phase interleaves calls with stores of zero, truncated shifted seeds, previously retained halfwords, and masked higher-bit derivatives. Some sequences call with a seed, obtain an offset, then store at that offset plus 256 times the retained seed before storing at the unadjusted scaled address.

These relationships do not imply contiguous memory initialization. Under wrapping arithmetic, a left-by-16 seed has zero low 16 bits; shifting it further left and truncating to a halfword can produce zero despite a nonzero full-width seed.

Later stores use masked and shifted address derivatives, followed by two alternating pairs of zero halfword writes at widely scaled destinations.

### Fourth and fifth clears of Region A

**Region A clear 4** follows the result-derived halfword phase. Seven call pairs then use quantities explicitly initialized to zero. Those retained local quantities remain zero in the represented calculations; this does not depend on callees preserving global storage.

Twelve zero halfword stores follow. Under the literal address calculations, all twelve target numerical address zero. There is no null-address guard.

**Region A clear 5** follows those twelve stores. A call sequence then supplies a primary result used for zero halfword stores at twice that address and at the address itself.

Four further groups each make a three-zero-argument call and a following call, then use a represented secondary machine result as an address. The first three groups each write the twice-address/address pair twice; the fourth writes it once. Validity of these secondary results as addresses is unresolved.

There are exactly five visible explicit clears of Region A, at the boundaries described above.

### Region B’s initial assignment and byte/word processing

After the fourth secondary-result group, Region B receives an explicitly zero-derived assignment. A separately retained zero-derived quantity also makes the first recurring selector source numerical address 1.

A long phase alternates indirect calls with byte-selected writes and word-slot operations. A byte-selected write reads an unsigned byte from a calculated source and uses that byte’s value, plus 17, as the destination address. Such destinations range from 17 through 272 inclusive; the selector is not a full-width pointer load.

Selector sources include numerical address 1, doubled or quadrupled retained values plus one, and much larger scaled addresses plus one. Written values include zero, low bytes of shifted call results, and low bytes of 32-bit memory reads. A selector source revisited after calls is read afresh.

Word operations frequently target a calculated base plus 20. Bases include call results multiplied by four and other scales. Values include zero, retained selectors, scaled quantities, and memory-derived words.

The representation also establishes individual aggregate-like accesses: words at a base and base plus four, and addresses passed to calls at base plus twelve. These do not establish allocation size, ownership, or a named object layout.

Later paired direct byte stores target offsets 17 and 1 from retained bases, in that order.

**Region B’s first subsequent read** occurs after a word store derived from the high portion of a call result. Its observed value is retained across further calls and later stored, shifted left by five, at a call-derived word slot. This is a retained observation, not a reread at the store.

### Address storage R and fixed-address reads

The three reads of Address storage R are distinct:

| Observation | Timing and use |
|---|---|
| First | During the extended selector-processing phase. Its value is retained, used for a zero byte store at that value plus 17, and passed through later call arguments. A later selector read uses twice this retained value plus one; that selector read is not another read of R. |
| Second | After Region B’s later explicit clear and post-call reread, described below. R is read afresh to select a direct byte destination at its observed value plus 17. |
| Third | After further calls. R is read afresh again; its observed value selects a byte store of a retained word shifted right by 22. This third observation is retained across calls and later multiplied by 64 to select a 32-bit read. |

The second and third observations need not equal the first or each other.

Separately, a retained base receives a byte value of 8 at offset 17. A 32-bit value at numerical address 68 is then observed for a call argument. After that call and four following calls, the same retained base receives byte value 5 at offset 17, and numerical address 68 is observed again for another call argument. These are separate reads across calls.

Much later, numerical address 68 is read again to supply a word store at eight times a new call result plus 20. After another call group, a separate word read occurs at 68 plus a retained displacement. That displacement is the call result’s low 30 bits shifted right by 20, ranging from 0 through 1023. The derived-address read is not replaced by any earlier observation of address 68.

### Region B’s clear, rereads, and retained destinations

After further aggregate-like processing and selector writes, Region B is explicitly cleared.

Five calls follow that clear, then a zero word store at four times a call result plus 20. **Region B is then read afresh.** The observed word is retained across subsequent calls.

After five more calls, the second R observation selects a byte store of that retained Region B word’s low byte. More calls consume shifted derivatives of the retained word. The third R observation later selects the byte store of its right-by-22 derivative. Neither use rereads Region B.

After further calls, the retained third R observation, multiplied by 64, selects a word read. That word is stored at four times its own numerical value plus 20.

**Region B is then read once more**, separately from the retained post-clear observation. This fresh value is multiplied by 33,554,432 to derive a destination base. Following calls, the previously obtained word is stored at that retained base plus 20. Region B is not reread at that store.

Thus Region B’s visible sequence is: initial zero-derived assignment; first read; later explicit clear; post-call fresh read; additional fresh read for a destination calculation. Intervening calls and writes prevent assuming any later observation remains zero.

### Final preparation and unconditional cycle

Late processing includes a global assignment to Region C from an unsigned call result shifted right by 18. The assigned value ranges from 0 through 16,383. Shifting that retained reduced value right by a further 19 yields zero. A later, separately reduced call result has the same bound.

Numerical address 1 is read for zero byte writes during this preparation, including a fresh read after intervening calls. One observed selector is retained and later stored as a word through a secondary-result-derived destination.

Additional word-slot operations precede final-cycle entry. Immediately before entry:

- A call-produced value shifted left by two supplies the initial next-call input and retained byte-source word.
- An unsigned byte is read from **numerical address 1**.
- The low byte of that shifted word is written at the observed selector plus 17.

That selector observation is retained for the first iteration.

Each iteration has two ordered groups of five calls separated by a selector refresh and byte write:

- The first group’s opening call consumes the current input word and the **previously retained selector shifted left by 18**. Four following calls precede the next selector observation.
- Only then is the byte at **numerical address 1** read afresh. The low byte of the retained byte-source word shifted right by 22 is written at this refreshed selector plus 17.
- The second group opens with the first group’s final result shifted left by two. Its final result, shifted left by two, becomes the next iteration’s input.
- The retained byte-source word becomes zero. The refreshed selector remains retained for the next iteration’s first group.

Calls in the second group may change address 1, but they do not refresh the retained selector. The next iteration consumes the preceding observation before taking another.

The first iteration’s direct byte value can be nonzero. Every later iteration’s corresponding direct byte value is zero. Destinations still depend on fresh selector observations. No exit, return, or completion notification is represented.

## Side effects

Direct effects include ordered halfword, byte, and word stores; global reads and assignments; indirect calls; and the indefinitely repeated final processing cycle.

Effects are not transactional. A stopped execution may leave all preceding writes in effect. No undo sequence appears.

No direct allocation or release primitive is identified. Passing an address establishes no ownership transfer, lifetime extension, retention permission, or release obligation. Unknown callees may allocate, release, retain addresses, modify globals, or perform other effects.

No synchronization, reentrancy, volatility, or hardware-device guarantee is established. Repeated writes remain distinct in this account without asserting their physical bus behavior.

## Dependencies

**F-UNRESOLVED-01** denotes the unresolved dependency set. It is an opaque documentation ID, not a claim that all call sites share one target.

The set includes calls consuming explicit zeros, shifted values, retained observations, memory-derived quantities, and incompletely described machine state. Results include primary words, represented paired words, and secondary machine values later used as addresses.

Individual targets, signatures, global preservation, ownership effects, failures, and termination properties are **documented_only**. No callee-preservation or memory-management guarantee is assumed.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Seed observations:** If the first, second, and third seed observations are respectively 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, assuming valid arithmetic and writable destinations.

- **Early truncation:** An entry halfword pattern of 0x0801 produces low-halfword value 0x0020 after the five-bit shift. That value is stored at the input address.

- **Address scaling:** Input address 0x1000 makes the first halfword destination 0x2000, not 0x1002. The paired scaled destinations are 0x80000 and 0x40000.

- **Aliasing:** If the input address is zero and such stores are permitted, the early destinations coincide, but all 18 ordered stores remain required.

- **Fresh Region B observation:** If a callee changes Region B after its explicit clear, the post-call read captures that changed value. Later shifted uses retain that observation; the destination-producing reread can capture another value.

- **Separate R observations:** If the second R observation is 100 and the third is 200, their byte destinations are respectively 117 and 217. The later word-source calculation uses 200 times 64, not either earlier observation.

- **Address 68:** A callee may change the word at address 68 between the first two observations. Each call argument uses its own observation.

- **Tail timing:** If the retained selector is 2 and the first call group changes address 1 to 7, the opening call consumes 2 shifted left by 18; the following byte write targets 24. The next iteration consumes retained selector 7 even if the second group changes address 1 again.

- **Partial failure:** A fault after a successful store does not imply rollback or a defined error result.

## Uncertainties

The following remain **documented_only**:

- Calling convention, additional incoming values, and secondary-result validity.
- Dependency identities and effects.
- Complete global widths, overlap, and physical load counts.
- Signed-overflow, address-conversion, alignment, and endianness rules.
- Memory permissions, including low numerical addresses.
- Hardware visibility, concurrency, and synchronization.
- Real execution reachability and domain-level purpose.

## Evidence

**Established static evidence:** explicit argument widths; ordered indirect calls and memory operations; three seed-expression evaluations with distinct uses; five Region A clears; ordered Region B assignments and reads; three R observations; separate address-68 reads; and address-1 selector retention and refresh in the unconditional tail.

**Inferred intent:** initialization or control processing is plausible but is not adopted as a requirement.

**Unknown:** machine-level fidelity, dependency contracts, ownership, valid address ranges, and runtime outcomes.

No runtime tests have been performed. This contract uses only the supplied static material; diagnostic annotations do not independently establish reachability or correctness.
