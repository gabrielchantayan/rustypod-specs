<!-- Trusted provenance: F-eb35db1cd0ac; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eb35db1cd0ac

## Purpose

F-eb35db1cd0ac is represented as a state-mutating routine with implicit inputs, extensive dependency calls, computed memory accesses, and an unconditional repeating tail. No application-level purpose is established.

Its observable behavior includes byte stores, 32-bit word reads and stores, consumption of dependency results, exposure of stack storage to dependencies, and repeated execution without a represented normal return.

This contract distinguishes:

- **Established static evidence:** operations, widths, data dependencies, and ordering explicitly represented in the supplied material.
- **Inferred intent:** possible interpretations, such as structured records or encoded fields, which are not acceptance requirements.
- **Documented-only unknowns:** unresolved interface details, dependency behavior, memory validity, and reconstruction reliability.

The supplied representation reports invalid instruction data, removed control-flow regions, and overlapping global symbols. The contract is therefore conditional on the represented path being accurate and reachable. It does not establish the behavior of an independently inspected executable.

## Interface

### Inputs

The displayed interface declares no explicit parameters. Nevertheless, execution consumes:

- Entry control state used to form the first indirect call target.
- An entry address used for a word read at offset `0x74` and a byte store at offset `0x01`.
- An entry 32-bit word used in truncation, masking, and shifting.
- Another entry address used to obtain selector bytes at offset `0x01`.
- Incoming stack values.
- Primary, secondary, and paired dependency results.
- Memory reached through these values.

For this contract, **entry base A**, **entry base B**, and **entry word** identify the corresponding implicit inputs. These are descriptive labels, not recovered parameter names.

No complete calling convention or independently usable invocation interface is established.

### Outputs and termination

There is no established normal return value or normal completion path.

If execution reaches the repeating tail and its accesses and dependencies continue to complete, execution repeats indefinitely. Observable outputs are memory effects, dependency arguments, dependency-generated effects, and continued execution.

A fault, non-returning dependency, or external control transfer may interrupt execution. None is represented as an explicit error-return mechanism.

### Widths and layouts

| Quantity | Established treatment |
|---|---|
| Explicit byte accesses | 8 bits |
| Explicit word accesses through computed addresses | 32 bits |
| Ordinary retained unsigned values | 32 bits |
| Selected paired results | 64 bits, separated into low and high 32-bit halves |
| Selector bytes used as numeric addresses | Zero-extended before addition |
| Value captured from the global associated with address `0x3c` | Low 32 bits consumed; underlying load width unresolved |

The conversion of that global value to an unsigned 32-bit retained value does **not** establish a 32-bit memory load.

Byte stores retain only the low eight bits. Unsigned 32-bit arithmetic discards overflow above bit 31; unsigned right shifts are logical. Some address calculations and left shifts are represented with signed intermediates. Their exact machine-level overflow behavior remains documented-only; this contract does not invent a portable signed-overflow rule.

Repeated offsets do not prove a shared object layout. Addresses calculated differently may alias.

### Preconditions

Continued execution requires accessible memory at every reached access, executable call targets, compatible calling conventions, valid implicit state, and any platform-required alignment. The routine visibly validates none of these conditions.

Zero is not rejected as an address or index. In particular, low absolute addresses participate directly in the represented behavior.

## Behavior

### Entry accesses and initial selector publications

The first represented action is an indirect dependency call whose target is derived from entry control state.

After that call returns, the routine reads a 32-bit word at entry base A plus `0x74`, then stores the captured word’s low byte at entry base A plus `0x01`. A fourfold-scaled dependency result is supplied to another call.

After intervening calls, the routine reads the byte at entry base B plus `0x01`. It adds `0x11` to the zero-extended byte and stores the low byte of the entry word at the resulting numeric address. The destination is not entry base B plus that sum.

Two dependency arguments derived from the entry word are significant:

- Its low nine bits shifted left by 19.
- Its 32-bit left shift by 23, followed by logical right shift by four.

Both retain original bits 0–8 at positions 19–27. In the second expression, truncation during the left shift is essential.

Subsequent call groups are separated by three zero-byte publications using a freshly read selector at entry base B plus `0x01`. These stores are distinct events, not a single initialization effect.

### Initial word state and byte/word pairs

The routine next clears words at computed addresses, including a dependency result scaled by sixteen plus `0x14`, and a later result scaled by four plus `0x14`.

A retained unsigned value is explicitly set to zero. Its later twenty-bit scaling therefore forms a zero base, making the associated byte destination absolute address `0x01`.

For another result, the routine stores its fourfold-scaled value at its sixteenfold-scaled address plus `0x14`. A later result supplies a separate fourfold-scaled destination whose word at offset `0x14` is cleared.

Byte publications then connect retained values without establishing object semantics:

- The low byte of an eightfold-scaled retained result is stored at another result’s fourfold-scaled address plus `0x11`.
- A previously retained byte is stored at the eightfold-scaled address plus `0x0d`.
- After dependency calls, another byte derived by masking and shifting replaces the byte at that same `0x0d` destination.
- An additional byte destination is formed from a masked result shifted right by 20, then increased by `0x11`. This is not an eight-bit-selector destination.

Four publication groups use one retained result scaled by 16, 32, 64, and 128, in that order. Each group first writes the scaled base’s low byte at absolute address `0x01`, then writes a fourfold-scaled dependency result at that base plus `0x34`.

After intervening calls, the group repeats the byte publication and replaces the word with the high 32 bits of a paired result. The paired result’s low half is separately scaled by four and passed onward.

Neither the initial word store nor its replacement may be omitted: intervening dependencies may observe or modify memory.

### Candidate selection and table-derived values

Later stores publish a fourfold-scaled result into its own offset-`0x24` word and another retained value, shifted left by five, into its offset-`0x14` word. Related stores subsequently use a different base derived by masking a retained result with `0x3fffffff` and shifting right by 20.

A paired result controls the only represented conditional:

- If any of its low 30 bits is set, a retained candidate becomes zero.
- Otherwise, the previous candidate remains selected.

Bits 30 and 31 of the low half, and the entire high half, do not affect this decision. The high half is independently passed to a dependency. The selected candidate later contributes a logical right shift by five to another call.

A retained unsigned value is written into stack storage. Its low 11 bits, shifted left by 16, form a table-like base. After further calls, the routine captures three 32-bit words in this order:

1. Base plus `0x08`.
2. Base plus `0x10`.
3. Base plus `0x00`.

The first capture supplies byte publications, including its low byte and a later right-shift-by-22 fragment. The second supplies logical-right-shift-by-five transformations. The third, scaled by `0x400`, supplies a selector-source base.

These are ordered captures, not a simultaneous table snapshot. Later uses of a captured word do not imply another read of its original location.

Further low-address byte publications use a bounded value obtained by shifting a retained 32-bit value right by 27. One destination is that bounded value plus three; other uses include selector publications and doubled selector-source bases.

### Captured selectors and early store-before-read dependency

The byte at absolute address `0x01` is read and retained for some operations, but explicitly re-read for others.

One retained selector selects a byte destination for the high five bits of an incoming stack word. After calls, a fresh read at `0x01` selects the destination for another incoming stack value’s low byte. A later call still receives the earlier captured selector and its scaled forms.

Another selector capture is used first for a zero-byte publication, then for word stores and dependency arguments after additional calls.

A subsequent word sequence has a specific store-before-read dependency:

- A dependency result’s fourfold-scaled value is stored at its sixteenfold-scaled address plus `0x14`.
- Only afterward is the 32-bit word at its fourfold-scaled address plus `0x14` captured.
- Calls intervene before the captured word, logically shifted right by 22 and then left by two, is stored at a later dependency-derived destination plus `0x14`.

The captured word is not generally equal to the just-stored value. It depends on memory at the read address after the preceding store. If the addresses overlap, the preceding store can affect the capture.

### Ordered offset-`0x24` clears and offset-`0x74` reads

This sequence uses a previously retained selector value, not a newly obtained dependency result, to form a base scaled by `0x200000`.

The routine first clears the 32-bit word at that base plus `0x24`, then captures the 32-bit word at the same base plus `0x74`. That captured word is passed to a dependency along with another retained transformed value.

Several calls follow, including a call using a fresh result logically shifted right by six.

The earlier captured offset-`0x74` word then becomes an address base:

- The routine clears the word at the **captured base** plus `0x24`.
- It freshly reads the word at the **captured base** plus `0x74`.
- That fresh word is supplied to a dependency.

This is a two-stage memory dependency, not two reads from the original scaled base. Intervening dependencies need not preserve either location. They may affect the later fresh read, but the represented routine does not re-read the first offset-`0x74` location to recover its captured base.

Subsequent calls produce paired and ordinary results used to store a retained shifted value at further fourfold-scaled destinations plus `0x14`.

### Later selector publications and stack exposure

The routine repeatedly publishes a result’s fourfold-scaled low byte, later publishes a masked right-shifted fragment, and then clears a selector-chosen byte. Selector sources include the captured base above and bases derived from masked results.

A separately unresolved dependency is explicitly invoked with two zero arguments and a fourfold-scaled result.

The address of the earlier stack storage is passed to dependencies twice: once with two zero arguments, and later with two equal scaled arguments. The routine does not establish whether the callees read, modify, retain, or asynchronously use that address.

Additional word-propagation groups store a retained scaled value at a sixteenfold-scaled destination plus `0x14`, then, after calls, publish it to another fourfold-scaled destination plus `0x14`. Equal argument groups are visible, but do not establish dependency semantics.

F-de87e5a99b91 is explicitly invoked with three equal arguments derived from retained masked and shifted state. Its immediate return is not visibly consumed. Further calls and memory effects follow.

A later paired result supplies a low half that is stored first at a retained base plus `0x74`, then, after calls, at another result’s fourfold-scaled address plus `0x74`. Its high half is independently scaled by eight for dependency arguments.

### Global capture and later independent word captures

The routine consumes the low 32 bits of a global value associated with absolute address `0x3c`. The global declaration is unavailable, so its underlying load width is unresolved.

The captured 32-bit value is stored at a retained computed destination plus `0x14`, passed to a dependency, and stored again at the same destination after intervening calls. There is no represented second evaluation of the global for that repeated store.

Two later store-before-read sequences must remain distinct:

**First later capture.** A fresh result’s fourfold-scaled value is stored at its sixteenfold-scaled address plus `0x14`. The routine then captures the word at its fourfold-scaled address plus `0x14`, before subsequent dependency calls. After those calls, it reasserts the original store at the retained sixteenfold-scaled destination. The captured word remains separately available for later right-shift-by-16 arguments, right-shift-by-eight followed by eightfold scaling, and further high-byte extraction.

**Second later capture.** A different fresh result supplies another fourfold-scaled value. Again, that value is stored at the corresponding sixteenfold-scaled address plus `0x14`, and only then is the word at the fourfold-scaled address plus `0x14` captured. Following calls, the routine stores this second capture logically shifted right by eight at the retained fourfold-scaled destination plus `0x14`.

The second capture does not replace the first capture’s later uses. Neither capture is refreshed merely because dependencies execute. Both captures may reflect their preceding stores if the relevant addresses overlap.

Further propagation includes repeated offset-`0x14` stores separated by calls, values derived from a secondary dependency result, and byte publications using retained high-word fragments. No common record type or ownership operation follows from these patterns.

### Repeating tail

Before entering the tail, a result is masked with `0x3fffffff` and logically shifted right by 25, producing a value from 0 through 31. Its double is passed to a dependency.

Each iteration then:

- Calls a dependency with a carried first argument and the carried state logically shifted right by eight.
- Executes further calls.
- Freshly reads a selector and stores zero at its numeric value plus `0x11`.
- Passes a fourfold-scaled result to another dependency and executes further calls.
- Derives the next carried first argument by fourfold scaling a fresh result, and the next carried state by shifting that result left by 26.

The first iteration’s right-shift-by-eight argument is necessarily zero. Later iterations need not have that argument zero.

The selector-source address is retained across iterations; its byte is re-read. Dependencies may therefore change the selected destination without changing the retained source address. There is no represented loop exit.

## Side effects

Represented call, read, and write order is part of the contract. Captures must not be replaced by later re-reads; fresh reads must not be replaced by retained earlier values.

For addressing specifically based on an eight-bit selector plus `0x11`, destinations range from `0x11` through `0x110`. This bound does not apply to every computed byte destination.

No atomicity, barriers, cross-thread ordering, or synchronization guarantees are established.

No explicit allocation, release, or ownership transfer is established. A zero store does not prove deallocation, and passing stack storage does not establish safe retention. Dependency effects and ownership rules remain unknown.

No visible validation, rollback, transaction boundary, or error reporting handles invalid accesses, failed dependencies, or arithmetic problems. Earlier effects may remain observable if execution stops.

## Dependencies

| Opaque ID | Established interaction | Unknown behavior |
|---|---|---|
| F-de87e5a99b91 | Explicit call with three equal represented arguments | Purpose, effects, ownership, termination |
| F-000000000001 | Entry indirect call with target derived from implicit control state | Identity, calling convention, result semantics |
| F-000000000002 | Collective label for other unresolved computed calls | Individual identities, implicit inputs, secondary and paired result conventions, effects |
| F-000000000003 | Separately unresolved explicit call with two zeros and a scaled result | Identity, effects, result convention |

The unresolved IDs are contract-local evidence labels. In particular, F-000000000002 does not assert that its call sites share one implementation.

No dependency is assumed to preserve globals or reachable memory, own or release memory, or return normally. Empty displayed argument lists do not establish an absence of implicit inputs.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes the relevant path is reached and required calls and accesses complete.

1. **Entry truncation:** A word capture of `0x123456ab` at entry base A plus `0x74` produces byte `0xab` at entry base A plus `0x01`.

2. **Numeric selector:** Selector `0xfe` designates destination `0x10f`, not entry base B plus `0x10f`.

3. **Shift width:** Entry word `0x000003ff` produces masked-shift argument `0x0ff80000`. Entry word `0x00000200` produces zero for the 32-bit-left-shift-by-23 followed by logical-right-shift-by-four transformation.

4. **Conditional selection:** Paired-result low half `0x40000000` leaves the candidate unchanged; low half `0x00000001` selects zero. Changing only the high half does not change this decision.

5. **Paired halves:** Low half `3` and high half `0xaabbccdd` produce replacement word `0xaabbccdd` and separate fourfold-scaled low-half argument `12`.

6. **Captured global value:** If conversion of the global value associated with `0x3c` yields low 32 bits `0x11223344`, both associated word stores use `0x11223344`, even if a dependency changes the global between them. This example imposes no underlying global-load width.

7. **Store-before-read aliasing:** If a fresh result is zero, its fourfold- and sixteenfold-scaled offset-`0x14` addresses coincide. In a sequence with no intervening call, the zero store therefore determines the subsequent word capture. The read cannot be moved before the store.

8. **Retained later capture:** If the second later word capture is `0x12345678`, its delayed right-shift-by-eight store writes `0x00123456`. A dependency’s intervening modification of the original read location does not change that retained value.

9. **Captured-base versus fresh read:** If the first scaled-base offset-`0x74` capture is `0x2000`, the later clear targets `0x2024`. If intervening calls change the word at `0x2074` to `0x89abcdef`, the later dependency receives that fresh word. Changing the original scaled-base offset-`0x74` word does not redirect the captured base.

10. **Selector freshness and tail:** A retained selector `0x20` continues to designate `0x31`; a fresh selector read of `0x30` designates `0x41`. The tail performs fresh selector reads, begins with a zero right-shift-by-eight argument, and does not normally return after one iteration.

## Uncertainties

The following remain **documented_only**:

- Executable fidelity given the reported instruction and control-flow problems.
- Complete entry convention and provenance of implicit inputs.
- Signed-intermediate overflow and exact address arithmetic.
- Secondary-register and paired-result conventions.
- The global’s declaration and load width at the location associated with `0x3c`.
- Dependency identities, global effects, ownership, failure behavior, and nonlocal transfers.
- Memory mappings, alignment, object boundaries, aliasing, endianness, and concurrency.
- Whether omitted executable regions contain a return path.

Structured records and encoded fields are inferred intent only.

## Evidence

This contract uses only the supplied static representation and opaque dependency mapping. Established claims follow from represented access widths, conversions, masks, shifts, ordered stores and captures, dependency arguments, paired-result extraction, the conditional, and the unconditional tail.

Diagnostics constrain confidence in reconstruction; they do not establish application semantics.

No runtime tests, executable inspection, dependency inspection, or external provenance verification have been performed.
