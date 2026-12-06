<!-- Trusted provenance: F-c6a2f06b9cbe; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c6a2f06b9cbe

## Purpose

F-c6a2f06b9cbe performs an ordered sequence of indirect calls, selector-mediated byte writes, scaled-address word writes, direct field accesses, and a software interrupt. The supplied static representation does not establish an application-level purpose.

This is a **partial, source-facing execution contract**. It specifies recoverable dataflow and observable effects without assigning object types, allocation responsibilities, or meanings to numeric constants.

Two limits apply throughout:

- The representation reports invalid instruction data and ends at an invalid-instruction boundary.
- Its displayed interface does not capture all incoming state or all call-produced outputs.

Every later effect is conditional on reaching it. Earlier calls must return, accesses must complete, and the interrupt must resume along the displayed continuation.

The memory and dataflow account below covers the major visible phases, with expanded coverage of the two separate late displacement-4 reads and the final split-result stores. It is **not an exhaustive call-site ledger**. Known call-site details omitted from coverage are identified separately under Uncertainties; they are not treated as unknowable dependency behavior.

## Interface

### Entry state and completion

The displayed interface declares neither ordinary parameters nor a return value. Nevertheless, execution consumes:

- An incoming unsigned 32-bit seed.
- An incoming address-like value used to read a byte at displacement 1.
- Incoming control-flow state used to construct the first indirect target.
- Additional machine-state values produced by indirect calls outside their displayed primary results.
- Memory reachable through incoming values, retained results, selectors, and scaled address expressions.

These are conceptual input roles, not a verified calling convention.

No normal return is visible. The final static boundary does not establish whether actual execution traps, enters unrecovered instructions, or has a different function boundary.

### Widths and arithmetic

The representation explicitly distinguishes 8-bit, 16-bit, 32-bit, and 64-bit operations.

- Selector reads are 8-bit and become unsigned address components.
- Byte stores retain the low 8 bits.
- The single explicit halfword store retains the low 16 bits.
- Word accesses transfer 32 bits.
- A split 64-bit result supplies numerical low and high 32-bit halves.

Numerical splitting does not establish memory endianness.

Unsigned 32-bit arithmetic wraps modulo \(2^{32}\), and unsigned right shifts are logical. Some scaled addresses and left shifts instead have signed displayed types. Their overflow behavior cannot be established solely from this representation. Claims requiring wraparound in those expressions are conditional on the underlying machine instructions.

### Access and ownership preconditions

Each reached indirect target must be executable. Each reached read or write must be valid for its width and applicable alignment rules. No visible validation establishes these requirements.

A selector is a byte used directly as an address component. It is not a pointer fetched from a table. Zero selectors are not rejected.

A stack-relative address is passed to one dependency. Its accessible extent, contents, retention permissions, and lifetime obligations are unresolved. No allocation, ownership transfer, or release contract is established.

## Behavior

### Address conventions and ordering

For readability, a **selector-mediated write through a base** means an 8-bit read at that base plus 1, followed by an 8-bit write at the zero-extended selector plus `0x11`.

A **scaled word slot for an index** means a 32-bit location at four times that index plus `0x14`. Other scaling factors are stated explicitly.

These forms do not establish structures, arrays, or disjoint storage. They may alias direct fields, selectors, or absolute low addresses.

Repeated reads remain separate accesses. Retained values are distinguished from later rereads. An unknown call may change memory between accesses; preservation is never assumed.

### Entry calls and seed-derived updates

Before the first call, the routine reads the incoming selector and writes the low byte of the seed logically shifted right by 1 through it.

The following entry call sequence is covered in order:

| Opaque call site | Displayed arguments and relevant result |
|---|---|
| F-A01 | Seed shifted right by 23; seed shifted right by 1; the latter shifted left by 3 |
| F-A02–F-A04 | Three separate calls, each with no displayed arguments |
| F-A05 | No displayed arguments; produces a primary result |
| F-A06 | That result shifted left by 2 |
| F-A07–F-A09 | Three separate calls with no displayed arguments |
| F-A10 | No displayed arguments; produces another primary result |
| F-A11 | That result shifted left by 2; a retained selector shifted right by 1 |
| F-A12 | No displayed arguments; produces a retained unsigned entry result |
| F-A13 | The retained entry result |
| F-A14 | No displayed arguments |

Between F-A05 and F-A06, the incoming selector is read again. The low byte of the seed shifted right by 23 is written through that selector. This newly read selector is retained for F-A11; changes to its original storage do not replace the retained value.

F-A01 uses incoming control-flow state plus `0xffe`. F-A02–F-A14 use their respective embedded control-location values plus `0xffe`. These are separate call sites, not evidence of one shared implementation.

After F-A14, a selector-mediated zero write uses the seed shifted right by 10 as its base. F-A15 then receives auxiliary call-produced state through a target construction using `0xfd8`. F-A16 produces a primary word, and F-A17 receives that word. Four separate no-displayed-argument calls, F-A18–F-A21, follow.

The seed-derived selector is then reread for another zero write. F-A22 receives the F-A21 result shifted left by 2. Four no-displayed-argument calls, F-A23–F-A26, follow; F-A26 supplies a 64-bit result.

F-A27 receives that result’s low half shifted left by 2, its high half, and its low half shifted left by 29. F-A28 produces another 64-bit result. Its low half becomes a retained payload. F-A29 receives the payload, the high half, a stack-relative address, and the payload again.

### First payload stores and intervening argument dependency

After F-A30, a no-displayed-argument call, the retained payload is written to the scaled word slot selected by auxiliary call-produced state.

The subsequent order is significant:

1. F-A31 receives that auxiliary index shifted left by 4. Its target construction uses `0xf64`, not the usual `0xffe`.
2. F-A32, with no displayed arguments, produces a new primary word.
3. F-A33 receives that word and the retained entry result logically shifted right by 24.
4. F-A34–F-A37 are four distinct no-displayed-argument calls.
5. The payload is written to the scaled word slot selected by F-A37’s primary result.
6. F-A38 receives four times that index.

Thus the F-A33 argument dependency and all four intervening calls precede the second payload store.

### Indexed updates and narrow stores

The retained entry result shifted right by 9 supplies a derived base. A newer unsigned index drives these ordered effects:

- At the derived base plus `0x34`, two adjacent word writes store four times the index, then eight times the index.
- At eight times the index plus `0x34`, another result shifted left by 2 is written twice consecutively.
- Through the selector at eight times the index plus 1, a byte receives the low byte of the index masked to 29 bits and shifted right by 19.
- After intervening calls, that selector location is reread for a zero write.

The duplicate word stores remain two accesses. The adjacent different-value stores expose both values, not merely the final one.

Calls in this phase receive, among other established inputs:

- The retained entry result shifted right by 19, auxiliary state, and the index shifted left by 5.
- A 64-bit result’s low and high halves, followed by the masked index shifted right by 12.

A later retained primary word supplies both the explicit halfword write at four times the earlier derived base plus `0x14` and a later full-word scaled-slot write.

Further word construction uses four-times and sixteen-times indices. Several stored values are also passed to calls; that dual use does not establish pointer validity.

### Large-scale selector and direct-address phases

A retained index multiplied by `0x80000` becomes a selector base. Through this base, the routine writes a shifted result’s low byte and later rereads the selector for a zero write.

The latter selector is retained across further calls. It is written as a word at its own address plus `0x68`, and then to its scaled word slot. A following call receives the selector twice, zero, and the selector again.

Later word construction precedes another write through the same large-scale selector base. Its associated call receives:

- The freshly read selector shifted left by 2.
- A primary result shifted left by 2.
- That primary result shifted left by 20.

After more calls, a new selector read receives the low byte of that primary result masked to 30 bits and shifted right by 20. The newly retained selector subsequently supplies:

- A word store at its address plus `0x68`.
- A scaled-slot store containing the earlier shifted result.
- A later overwrite of that same slot with the retained selector shifted right by 2.

A subsequent primary result supplies direct word writes at four times the result plus `0x24` and `0x14`. Its masked high fragment, obtained by masking to 30 bits and shifting right by 20, becomes a base in the range 0–1023 for further direct writes.

Auxiliary state then supplies an index whose scaled slot receives that index shifted left by 18. A call receives a difference between a scaled primary result and an earlier retained selector.

A later payload is stored at the auxiliary value plus `0x14` **without four-times address scaling**. Separately, an address at the retained auxiliary index times `0x100000` plus `0x14` receives the index times `0x40000`.

Additional calls propagate scaled values into word slots. Repeated selector writes carry a shifted primary result, its masked high fragment, zero, and another zero after intervening calls.

### Interrupt and word-to-byte propagation

A primary result shifted left by 2 is retained immediately before software interrupt `0xa8`.

No handler convention or resumption guarantee is established. If execution resumes along the displayed continuation:

- A selector-mediated zero write occurs.
- A call receives three copies of the shifted result and zero.
- The shifted result logically shifted right by 2 becomes a new selector base.

Under 32-bit evaluation, this shift pair preserves only the original low 30 bits.

Several further zero writes independently reread selectors. A distinct global location is assigned zero before one such selector write; its width and overlap are unresolved.

The first ensuing word-to-byte copy reads a word at a scaled base plus `0x74`, writes its low byte at that base plus 1, and **reads the word again** for a call argument. The call also receives two copies of another retained scaled value plus `0x0c`, and the scaled base.

A later copy retains its word read, writes the low byte at displacement 1, and eventually stores the retained full word through an auxiliary-index scaled slot. Another scaled slot is cleared.

Further indexing reads the high byte numerically from a word at a scaled base plus `0x14`; that fragment becomes a selector base.

Later byte propagation includes a direct byte store at a retained base plus `0x0f`, followed by a mediated store through a differently scaled address. Under modulo-32-bit evaluation, the subsequent large multiplications can collapse selector bases to zero, causing selector reads at absolute address 1. This is arithmetic behavior, not a fallback branch.

### Two distinct late displacement-4 reads

The first late displacement-4 read uses a call-produced base. Its word supplies a selector base directly for a zero write. After intervening calls, the retained word shifted logically right by 2 supplies another selector base. The second selector is retained as an unsigned byte value.

A **separate later 32-bit read** occurs at a retained scaled-result base plus 4. This is not a reread of the first location by definition.

Its ordering and downstream dataflow are:

- First, read the word at the retained scaled-result base plus 4.
- Separately, read a word at the retained selector value plus `0x74`.
- Write the second word’s low byte at that selector value plus 1.
- F-B01 receives the second word, two copies of the retained scaled-result base shifted left by 19, and another primary result shifted left by 2. Its target construction uses `0xf90`.
- F-B02, with no displayed arguments, produces a word.
- The first displacement-4 word is logically shifted right by 22. It has survived both calls as retained data.
- F-B03 receives the F-B02 word and the second loaded word shifted right by 2.

Call-interleaved word-to-byte copying then retains another full word and stores it through an auxiliary-index scaled slot.

Later, the displacement-4 fragment supplies two identical call arguments: each masks the fragment to 9 bits and shifts it left by 21. A subsequent scaled-slot write stores that fragment shifted left by 23.

The fragment is at most 1023. Its unsigned left shift by 23 is a 32-bit operation and can discard its highest bit.

### Detailed final mutations

A later primary index supplies a sixteen-times-index word location containing four times that index. Its low 30 bits are retained, passed to a call, and later stored through another call-produced scaled-slot index.

Let that latter index define an eight-times-index base. The routine writes the low byte of this base at the earlier retained word’s address plus 1, then writes a newer primary result shifted left by 2 at the eight-times base plus `0x34`.

A later 64-bit result changes two distinct locations:

- The low byte of the eight-times base is written at the masked newer primary result plus 1.
- The 64-bit result’s high half replaces the word at the eight-times base plus `0x34`.

A call separately receives the low half shifted left by 2.

The corresponding sixteen-times-index base then supplies a direct byte value at the newer result’s masked high-fragment address plus `0x11`. Its displacement-`0x0d` byte receives the low byte of the earlier four-times primary value. After calls, absolute address `0x11` receives the low byte of the sixteen-times base, and the displacement-`0x0d` byte is written again.

Further mutations include:

- A direct word store at the masked newer result plus `0x14`, containing the earlier four-times primary value.
- A byte at that masked result plus `0x0d`, containing its doubled low byte.
- A word at thirty-two times another primary result plus `0x14`, containing that result shifted left by 7.
- A byte at that thirty-two-times base plus `0x0d`, containing another result shifted left by 2.
- A byte at a small masked-and-shifted base plus 7, containing a doubled retained fragment.

A primary result produced after a call receiving three copies of another result shifted left by 21 is retained for later right-shifted payloads.

The routine subsequently rereads the selector at the thirty-two-times base plus 1, clears through it, and retains the selector. After calls, it writes the retained primary result shifted right by 3 as a byte at the thirty-two-times base plus `0x0d`, then writes the selector byte to absolute address `0x0d`.

A dependency receives twice the retained selector, `0x98`, and `0x260`. Later:

- A byte at twice the selector plus `0x0d` receives the same right-shifted payload byte.
- Absolute address `0x0d` receives `0xc0`.
- A word at twice the selector plus `0x24` receives another result shifted left by 2.
- A word is read at twice the selector plus `0x74`.

That last word becomes a retained base. A call receives it, its doubled value, the newer result shifted left by 5, and the word masked to 31 bits and shifted right by 2. After four separate no-displayed-argument calls, the retained base plus `0x24` receives the shifted-left-by-5 value. A call then receives a fresh word read at that base plus `0x74`.

### Final split-result stores and calls

After four further no-displayed-argument calls, the last supplies a 64-bit result.

Its **high half selects a scaled word slot**. That slot receives the earlier retained primary result logically shifted right by 3. Its **low half shifted left by 2 is retained separately**, not substituted for the stored payload.

The covered continuation is:

1. F-C01 receives three copies of the retained shifted low half and the high half logically shifted right by 3. Its target construction uses `0xfec`.
2. F-C02, with no displayed arguments, produces the next 64-bit result.
3. F-C03 receives that result’s low half, high half, repeated low half, and high half shifted logically right by 3.
4. F-C04–F-C07 are four separate no-displayed-argument calls.
5. The retained shifted low half from the **preceding** 64-bit result is stored through F-C07’s primary-result scaled slot.
6. F-C08 receives four times that slot index.
7. F-C09–F-C12 are four separate no-displayed-argument calls.

F-C12 supplies a primary result whose shifted low byte is written through the retained-base selector. Three further no-displayed-argument calls precede a reread and write of its masked high fragment.

After another argument-bearing call and four separate no-displayed-argument calls, the routine clears through a selector based on the shifted result multiplied by `0x400`. A call receives two copies of that shifted result shifted left by 3, the shifted result itself, and another primary result shifted left by 2.

Four no-displayed-argument calls follow. The selector is reread for another zero write. An argument-bearing call and four final no-displayed-argument calls precede the invalid-instruction boundary.

## Side effects

Established side effects are explicit memory accesses, indirect calls, the global zero assignment, and interrupt `0xa8`.

There is no visible transaction or rollback. A fault, nonreturning dependency, or nonresuming interrupt can leave earlier effects completed.

Aliasing can alter later selectors and words. Unknown dependencies may modify globals, reachable memory, and auxiliary execution state. No preservation, synchronization, atomicity, allocation, or release behavior is established.

## Dependencies

F-A01–F-A38, F-B01–F-B03, and F-C01–F-C12 are opaque identifiers for the covered individual call sites. Ranges designate separate calls in increasing order, never one combined operation.

Distinct site identifiers do not prove distinct ultimate callees. Conversely, similar target constructions do not prove equal targets.

Other indirect dependencies remain unresolved and are not individually enumerated here. Displayed argument counts are not verified signatures. Primary results, split 64-bit results, and auxiliary machine-state outputs are distinguishable data sources.

F-IRQ01 denotes the unresolved handler reached through interrupt `0xa8`. Its inputs, outputs, preservation rules, and resumption behavior are unknown.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial truncation:** seed `0x202` and initial selector 5 cause a byte value `0x01` at address `0x16`, before F-A01.

2. **Retained versus reread selector:** a dependency changing selector storage from 5 to 9 affects a subsequent explicit read, but not the selector already retained for F-A11.

3. **Intermediate payload call:** before the second payload slot write, F-A33 must receive F-A32’s result and the retained entry result shifted right by 24. Omitting this call does not satisfy the covered ordering.

4. **Ordered overwrites:** index 3 produces consecutive values 12 and 24 at the derived base plus `0x34`. Equal consecutive writes elsewhere likewise remain two accesses.

5. **Width distinction:** retained word `0x12345678` contributes `0x5678` to the halfword store and the full word to its later word store.

6. **Separate late read:** if the second displacement-4 word is `0x80400000`, its right-shift-by-22 fragment is `0x201`. The two masked call arguments are each `0x00200000`; its unsigned shifted-left-by-23 slot value is `0x00800000`.

7. **Late halves remain distinct:** if the retained earlier primary result is `0x12345678` and the first final split result has high half 3 and low half `0x11`, address `0x20` receives word `0x02468acf`. The separately retained shifted low half is `0x44`, later stored through another call-produced index.

8. **Following split-result arguments:** low half 7 and high half `0x40` require F-C03 arguments 7, `0x40`, 7, and 8, in that order.

9. **Zero selector:** selector zero directs a mediated write to absolute address `0x11`; no visible rejection occurs.

10. **Interrupt termination:** if F-IRQ01 does not resume execution, no displayed post-interrupt effect is required.

## Uncertainties

The following are **documented_only unresolved behavior**:

- Application purpose, verified ABI, and complete live-in state.
- Actual indirect-target identities and signatures.
- Auxiliary-output provenance and preservation.
- Stack-relative storage extent and retention permissions.
- Global-zero width and overlapping storage identities.
- Memory map, alignment requirements, endianness, and device semantics.
- Signed overflow semantics, interrupt behavior, fault recovery, and actual termination.

Separately, **known-but-undocumented coverage exclusions** remain: the exhaustive identities, target constructions, displayed arguments, and interleaving of call sites outside the numbered sequences and explicitly counted continuations. In particular, middle-phase call summaries must not be used as a complete replacement contract for those calls. Their omission is a documentation boundary, not evidence that they are interchangeable, side-effect-free, or statically unrecoverable.

Structured-state manipulation is inferred intent only.

## Evidence

Established evidence consists solely of the supplied static representation: explicit widths, address arithmetic, access order, call arguments, retained dataflow, split results, interrupt, and truncation boundary.

Its invalid-instruction and overlapping-global warnings constrain confidence in reconstructed control flow, types, and storage identities.

No runtime tests, executable observations, dependency inspection, or independent implementation verification have been performed.
