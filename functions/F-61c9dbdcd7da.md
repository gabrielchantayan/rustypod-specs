<!-- Trusted provenance: F-61c9dbdcd7da; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-61c9dbdcd7da

## Purpose

F-61c9dbdcd7da performs an ordered sequence of indirect calls, address-derived memory accesses, global updates, and repeated clearing operations, followed by an unconditional terminal loop.

The established behavior is a sequence of effects, not a conventional computation returning a result. The supplied static representation does not establish a domain purpose such as initialization, reset handling, or buffer construction. Such interpretations are inferred intent only.

If execution reaches the terminal loop and its calls and accesses continue to complete normally, the routine does not return. Earlier faults, non-returning dependencies, and nonlocal transfers remain unresolved.

This contract distinguishes:

- **Established static evidence:** operations and ordering visible in the supplied representation.
- **Inferred intent:** interpretations that impose no behavioral requirement.
- **documented_only:** details for which the supplied evidence cannot establish an executable requirement.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit consumption in the represented body. |
| Second argument | 32-bit opaque value | No explicit consumption in the represented body. |
| Third argument | Pointer to 16-bit storage, used through 32-bit numeric address calculations | Supplies destinations and truncated address-derived values. |
| Fourth argument | 16-bit value | Supplies repeated early halfword stores. |

The apparent lack of explicit use of the first two arguments does not establish their irrelevance to the actual calling convention. Early indirect-call interfaces are incomplete.

The third argument is not established as an array base. Multiplication of its numeric address is distinct from adding an offset within an object. No length, capacity, enclosing allocation, or termination convention is supplied.

### Implicit inputs

Material implicit inputs include:

- An incoming execution-context value used to derive the first call target.
- An incoming byte-sized machine value used by an early store.
- An incoming 32-bit machine value shifted into an early call argument.
- Global values and low-memory contents.
- Primary dependency results, paired 32-bit results, and additional register outputs subsequently treated as integers or pointers.

The four explicit arguments therefore do not describe a complete standalone invocation interface.

### Outputs, ownership, and preconditions

No returned value or normal return path is represented.

No allocation, ownership transfer, retention permission, or release obligation is established. Passing a pointer-shaped value to a dependency does not prove borrowing or preservation of its storage.

Normal progress through any segment requires executable call targets, compatible calling conventions, defined implicit inputs, and memory supporting each represented access width. Addresses obtained from dependencies must still be usable when subsequently accessed. A valid third argument alone is insufficient: the body independently contains accesses to numeric address zero and other low addresses.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and address calculations, and paired results represented in 64 bits.

Stores retain only the destination width. A byte store retains eight bits; a halfword store retains sixteen. Paired results are consumed as separate low and high 32-bit portions; their representation does not establish a single semantic 64-bit quantity.

Unsigned right shifts are zero-filling. Signed shifts and multiplications do not establish portable overflow behavior. Numerical simplifications below are conditional on the displayed calculations having a 32-bit bit-vector interpretation. Replacing them with unlimited-width mathematical arithmetic is not justified.

Reads supplying a store precede that store. Where two reads occur within one displayed expression, their relative machine-level order is not independently established. Calls separating accesses remain meaningful boundaries.

### Initial dispatch and first byte store

Execution begins with a long, ordered indirect-call sequence. The first target depends on incoming execution context. Subsequent targets generally combine retained embedded code-location values with fixed displacements.

Several results are shifted left by two and passed onward. No allocation-size or array-index meaning is established.

An early result determines a byte destination by a left shift of three. The incoming implicit byte is stored there. A later call receives two equal arguments formed by shifting that same result left by fourteen.

Further dispatch precedes the third-argument write group. Calls consume shifted forms of the third argument and the implicit 32-bit input. These calls cannot be collapsed into a harmless preparation step or moved across stores.

### Third-argument-derived halfword stores

Let \(P\) be the numeric third-argument address and \(H\) the fourth argument. The early halfword effects occur in this order:

1. Store \(H\) at \(2P\).
2. Store the low sixteen bits of \(P\) shifted left by fifteen at \(P\).
3. Perform four pairs of stores at \(128P\), then \(64P\). Each first store writes \(H\). The first pair’s second store uses the shift-by-fifteen value; the other three use the low sixteen bits of \(P\) shifted left by seven.
4. Perform four more pairs at the same destinations, writing zero at \(128P\), then the shift-by-seven value at \(64P\).

These are distinct store events, including repeated stores with identical values.

Under the stated bit-vector interpretation, the shift-by-fifteen halfword is zero for even \(P\) and `0x8000` for odd \(P\). The shift-by-seven halfword depends on the low nine bits of \(P\). Neither value requires reading through \(P\).

### Initial global-derived clearing

The following independent labels identify global roles without asserting domain meaning or disjoint storage:

- **Clearing-address global:** read to derive an early halfword-clear group.
- **Phase-clear global:** repeatedly assigned zero at phase boundaries.
- **Clear-state global:** explicitly cleared and later sampled at distinct points.
- **Reset-associated selector global:** directly supplies later destination calculations.
- **Shifted-result global:** receives a bounded unsigned shifted result.

The clearing-address global is not represented by one shared read. An initial 32-bit capture supplies the destinations scaled by 1,048,576 and 524,288. Subsequent global reads supply a retained destination scaled by 32 and the first store’s destination scaled by 64.

The store order is: zero at the scale-64 destination, zero at the retained scale-32 destination, then alternating zeros at the initial capture’s scale-1,048,576 and scale-524,288 destinations, twice each. No intervening call appears in that store group. Possible aliasing or externally observable storage still prevents treating distinct reads and writes as interchangeable.

The phase-clear global is then assigned zero. Further phase clears are interleaved with indirect dispatch. Its label does not establish a hardware reset operation, and a written zero cannot be presumed to survive an unknown call.

### Dependency-derived halfword regions

A substantial middle region constructs numeric addresses from high 32-bit portions of paired dependency results shifted left by sixteen.

Recurring destinations include:

- Twice such an address.
- The address itself.
- The address plus its low 24 bits, shifted right by fourteen.
- The address multiplied by 256.
- That scaled address plus a later dependency result.

The first such group writes at twice the address, at the masked-offset destination, again at twice the address, and then at the address itself. Subsequent groups preserve repeated stores and dependencies on values retained from earlier groups. Several extended groups perform initial stores, dispatch again, then store at the dependency-offset scaled destination before storing at the scaled base.

Values include zero, truncated shifted addresses, a masked-and-shifted retained result, and later a truncated dependency result. The additive dependency result must not be discarded from a destination calculation.

For a 32-bit address produced solely by shifting left sixteen, the low halfword is zero. Further left shifts also have a zero low halfword. This does not imply that every value in these groups is zero: a right shift followed by a left shift can move retained higher bits into the stored halfword.

The region ends with additional halfword stores using a masked, shifted address; repeated pairs at a retained address and twice that address; and two alternating pairs at addresses scaled from its upper portion. Repetition remains observable even when truncation makes values equal.

### Zero-address stores and returned pointers

After further dispatch with explicitly zeroed retained quantities, the body performs twelve consecutive 16-bit zero stores at numeric address zero, with no intervening call in that group.

These stores are not a null check or safe no-op. Faulting, writable low memory, and special mappings are environment-dependent.

After another phase clear and dispatch, two zero halfwords are stored using a returned pointer and twice its numeric address. Additional call-separated groups use secondary register outputs as pointers. Three of these groups repeat a two-store pair; the final group performs one pair. No represented pointer-validity check precedes these accesses.

The clear-state global is then explicitly assigned zero.

### Byte selectors, word fields, and local layouts

A long later region interleaves dispatch with byte and word effects.

A recurring byte operation reads an unsigned selector byte and writes at numeric address equal to that byte plus `0x11`. This destination ranges from `0x11` through `0x110`. The byte is a numeric selector, not a pointer loaded from its source.

Selector sources include computed addresses plus one, often after scaling another value. Stored values include zero, low bytes of dependency results or word reads, and truncated unsigned right-shifted values. Repeated selector reads separated by calls must remain separate observations.

The restricted range applies only to explicitly byte-loaded selectors. It does not establish a range for direct global-derived destinations or other byte stores.

Word effects repeatedly use offset `0x14` from numeric bases scaled by 4, 8, 16, 512, and larger powers of two. This common offset does not prove one object type. Some stores are followed by word reads used as call arguments; the reads must observe memory at their represented points, including possible aliasing with preceding stores.

Visible local layouts include:

- Consecutive 32-bit words at offsets zero and four, with a pointer twelve bytes beyond the start passed onward.
- Word reads at offset four while a retained position advances by eight.
- Byte stores at offsets `0x11` and `0x01` from one computed base, in that order.
- A byte store at offset `0x1C` from another computed base.
- A byte field at offset `0x11` written with 8 and later with 5, with dispatch between them.

These observations do not establish allocation sizes, complete schemas, or persistent storage validity.

### Clear-state global snapshots

The clear-state global has three meaningful later read points. They are not replaceable by its earlier written zero or one shared capture.

**First capture:** after substantial dispatch and a computed word store, the global is captured before further calls. That captured value is retained across dispatch and subsequently stored, shifted left by five, in a dependency-derived word field at offset `0x14`. This use consumes the capture, not a fresh global read.

**Second capture:** much later, the global is explicitly cleared again. Dispatch follows; then a zero word is stored at a dependency-derived scale-4 base plus `0x14`. Only after that store is the global read again. Consequently, both intervening callees and aliasing with the computed store can matter.

This second capture is retained across further dispatch. Its low byte supplies a later global-selected byte store; shifted forms also supply call arguments, including a left shift by two and unsigned right shift by six. Its unsigned right shift by twenty-two supplies another byte value.

**Third read:** after more calls, a word is read using the retained reset-associated selector capture described below. That word is stored at four times its own numeric value plus `0x14`. The clear-state global is then read afresh to derive an address scaled by 33,554,432. That destination is retained across subsequent calls; the earlier word is later stored there plus `0x14`.

The third read must not reuse either preceding clear-state capture. The retained destination must not be recomputed from a later global value.

### Reset-associated selector observations

The reset-associated selector global is observed at three distinct points:

1. In an earlier byte-clearing phase, it directly supplies the numeric destination selector for a zero store at selector plus `0x11`.
2. Following the second clear-state capture and more dispatch, it is read again to select the destination receiving that capture’s low byte.
3. After additional calls, it is sampled again. This final sample selects the destination receiving the second clear-state capture shifted right by twenty-two, then remains retained across further dispatch.

The final retained sample subsequently derives a word-read address by multiplication by 64. The word read occurs after those calls, but its address uses the earlier sample, not a new selector-global read.

These are direct global observations, not the recurring unsigned-byte loads. Their precise source storage width and extension behavior remain **documented_only** where the supplied global declarations are incomplete.

### Distinct word reads involving address `0x44`

Four later word-read events must remain distinguishable:

- After writing 8 to the computed byte field, a word at numeric address `0x44` is read as a call argument.
- After intervening dispatch and writing 5 to that field, the word at `0x44` is read again for another call.
- Much later, a fresh word from `0x44` is copied into a dependency-derived destination scaled by eight, plus `0x14`.
- After further dispatch, another word is copied from a computed address: `0x44` plus a retained dependency result masked to thirty bits and shifted right by twenty. Its destination is a new scale-4 base plus `0x14`.

The first two reads are call inputs following different byte-field writes. The latter two are word-copy sources. Even if the computed source numerically equals `0x44`, it remains a later read event, not permission to reuse a prior value.

### Bounded global update and terminal preparation

The shifted-result global receives an unsigned 32-bit dependency result shifted right by eighteen. The assigned value lies between zero and 16,383 inclusive.

Further dispatch, selector reads, byte clears, and word stores precede the loop. A separate later dependency result is also shifted right by eighteen and consumed without establishing a second assignment to that global. Right-shifting either bounded value by nineteen produces zero.

Before loop entry, the routine reads an unsigned byte at numeric address 1 and stores the low byte of a left-shifted dependency result at selector plus `0x11`.

### Terminal loop

The loop has no represented exit.

Its first indirect call has a first-iteration dispatch distinction. On entry, the target uses a retained embedded code-location base initialized before the loop, plus a fixed displacement. During the iteration, that retained base is replaced with a different embedded code-location value. Later iterations use this replacement base for their first call target. The transition is established even if dependency results remain constant.

The first call consumes a retained shifted result and the previous selector shifted left by eighteen. Further calls precede a fresh selector-byte read from address 1. The selected destination receives the low byte of an unsigned retained value shifted right by twenty-two.

Additional calls produce a result shifted left by two for the next iteration. The value supplying the right-shifted byte store is explicitly set to zero before repetition.

Thus:

- The first in-loop shifted byte store may be nonzero.
- From the second iteration onward, that particular store writes zero if execution continues normally.
- Its destination can vary because the selector is reread after calls.
- The next-iteration call input is recomputed from dependency results and **may** change; successive values need not differ.

## Side effects

Established effects include ordered indirect calls; byte, halfword, and word reads and writes; global clearing and sampling; low-address accesses; repeated stores; and potentially unbounded terminal activity.

No rollback, validation result, cleanup path, exception handler, or synchronization operation is represented.

Reentrancy and thread safety are not established. Derived destinations can alias globals, selector storage, or dependency-accessed memory. Numeric snapshots can remain retained while the memory they designate changes or becomes invalid.

## Dependencies

The supplied dependency mapping provides only F-61c9dbdcd7da. No opaque function IDs are supplied for the indirect targets; this contract does not invent identities or domain names.

Their unresolved interfaces include 32-bit results, paired 32-bit results, secondary register outputs, and arguments containing zeros, shifted integers, retained snapshots, and pointer-shaped values.

Similar target-construction patterns do not prove identical callees or effects. Purity, global preservation, memory ownership, release behavior, failure modes, and termination remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Halfword truncation:** if the early group is reached with even \(P\), its shift-by-fifteen halfword value is zero under the stated arithmetic interpretation.
- **Repeated stores:** observable storage at \(128P\) receives four stores of \(H\), then four zero stores. One final zero store is insufficient.
- **Byte selector:** a selector byte of `0xFF` selects numeric destination `0x110`.
- **Clear-state capture:** if its first capture is 3 and a later callee changes the global to 7, the retained shift-by-five store uses 96, not 224.
- **Post-clear observation:** if dispatch changes the clear-state global after its later clear, the second capture observes the value present after the computed zero-word store, not an assumed zero.
- **Retained selector:** if the final selector capture is 2 and a callee later changes the global to 9, the subsequent word-read address remains 128, subject to valid memory and the represented arithmetic.
- **Repeated low-memory reads:** changes to the word at `0x44` between the calls following byte values 8 and 5 can produce different arguments. The later copies read their sources anew.
- **Zero-address rejection:** if address-zero halfword stores fault, normal continuation is not guaranteed; no recovery behavior is established.
- **Bounded assignment:** an unsigned result of `0xFFFFFFFF` produces `0x3FFF` after the shift by eighteen.
- **Constant loop results:** constant-returning dependencies are compatible with unchanged successive data inputs. The first-call target still undergoes its entry-to-later-iteration transition.
- **Terminal continuation:** normally completing calls and accesses yield no normal return; the first shifted loop store may be nonzero, while subsequent stores at that logical point use zero.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, intended environment, and completeness of the represented boundary.
- Actual calling convention and implicit register inputs or outputs.
- Dependency identities, effects, and termination.
- Endianness, alignment, memory-mapped access semantics, and fault handling.
- Signed arithmetic behavior where overflow or signed shifts matter.
- Incompletely declared global widths, overlap, and extension rules.
- Address validity, allocation extent, lifetime, and ownership.
- Interrupts, concurrent mutation, exceptions, and nonlocal transfers.
- Whether unusual low-memory effects faithfully represent target execution.

Reset-like intent is plausible but unproven. Successful initialization, preservation of unrelated memory, and eventual completion are unsupported.

## Evidence

This contract derives exclusively from the supplied static representation, independently checked for access widths, retained-value uses, call-separated observations, store repetition, and terminal dispatch behavior. No runtime tests, independent binary inspection, or implementation execution have been performed.

The supplied material reports removed unreachable regions and overlapping global symbols. Those reports limit reconstruction confidence; they do not establish missing behavior or justify treating unknown dependencies as harmless.

Established requirements describe the represented effects. Inferred intent and **documented_only** details are not substituted for unresolved evidence.
