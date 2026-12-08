<!-- Trusted provenance: F-ff0da5bef48a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ff0da5bef48a

## Purpose

F-ff0da5bef48a performs an ordered sequence of dependency calls, byte accesses, 32-bit memory updates, retained-value propagation, and bit-field transformations. The supplied static representation ends in unconditional repetition.

No application-level purpose is established. Scaled addresses and repeated offsets suggest structured state, but do not establish allocation, initialization, collection, or another particular algorithm.

This contract describes reached operations, conditional on preceding dependencies returning and preceding arithmetic and memory accesses being valid. It distinguishes established static effects from inferred intent and unresolved execution semantics.

## Interface

### Inputs and completion

The displayed interface accepts one signed 32-bit integer and declares no result. Its first displayed call argument is that input shifted left by two.

Other consumed entry state includes:

- An address-bearing register used as the initial selector-source base.
- An incoming byte used by the first store.
- A link-related value involved in the first call target.
- Incoming stack contents not initialized by the displayed flow.
- Additional register outputs from dependencies with unavailable calling conventions.

No normal return is visible. A resultless interface does not imply successful completion.

### Widths, layouts, and arithmetic

Selector reads are unsigned 8-bit accesses. Byte stores occupy one byte. Explicit word reads and stores occupy 32 bits. Several dependency results are represented as 64 bits and consumed through separate 32-bit halves. Exposed scratch storage includes a displayed 32-bit slot.

Unsigned 32-bit arithmetic is modulo \(2^{32}\), and unsigned right shifts are zero-filling. Signed multiplication and signed left shifts do not establish wrapping behavior. Negative operands, overflow, and unsigned-to-signed conversions require implementation assumptions where relevant.

Plain-character signedness is unknown. Character-valued results are not automatically unsigned bytes. Out-of-range conversion to signed plain character is not specified by the supplied material.

Alignment, endianness, atomicity, pointer conversion, and address-space validity are unspecified. Offsets including `+0x14`, `+0x24`, `+0x34`, and `+0x74` establish individual access relationships, not complete object layouts.

### Preconditions and errors

All reached call targets and accesses must be valid, including low absolute addresses and exposed stack storage. No displayed validation establishes these conditions.

No error result, diagnostic, rollback, recovery path, or exception policy is shown. Dependency failure, nonreturning calls, invalid memory accesses, and invalid calls remain unresolved.

## Behavior

### Selector-mediated accesses

A selector-mediated store first reads an unsigned byte at a selector-source base plus one, then writes one byte at the address equal to that byte plus `0x11`. Its destination therefore ranges from `0x11` through `0x110`; it is not the source base plus `0x11`.

Unless explicitly described as a retained capture, each selector evaluation is a fresh read. Calls and earlier stores can change later selections.

The first visible effect is a selector-mediated store of the incoming byte. It precedes every displayed dependency call.

### Initial calls and scaled updates

The first call receives the explicit input shifted left by two. Four further calls precede a fresh initial-base selector read and zero-byte store.

A subsequent call receives zero. Later calls produce a signed result; another selector-mediated clear precedes forwarding that result shifted left by two.

The following ordered word updates are separated by calls:

- Zero at sixteen times a returned value plus `0x14`, followed by a call receiving zero and two equal fourfold-scaled arguments.
- Forwarding of another returned value.
- A call receiving zero, an unresolved additional register output, and zero.
- Zero at four times a later result plus `0x14`.
- Four times another result at sixteen times that result plus `0x14`.
- Zero at another returned fourfold destination plus `0x14`.

The low byte of the fourfold value in the penultimate update is retained for a later byte store.

### Scaled byte stores and replacement groups

Two returned unsigned words supply distinct retained scales. One supplies a fourfold address; the other supplies eightfold and larger addresses.

The routine writes a character-derived byte from the eightfold value at the first result’s fourfold address plus `0x11`, then writes the previously retained byte at the eightfold address plus `0x0D`.

After calls, it writes another byte from that eightfold value at the first result masked to thirty bits, shifted right by twenty, plus `0x11`. It then replaces the earlier `+0x0D` byte with an extraction formed from the other result’s fourfold unsigned value, masked with `0x7FFFFFFF` and shifted right by three.

Four subsequent groups use scales sixteen, thirty-two, sixty-four, and one hundred twenty-eight. Each group:

- Writes a byte derived from its scaled value.
- Writes a returned signed result shifted left by two at the scaled address plus `0x34`.
- After calls, repeats the byte write and replaces the word with a 64-bit result’s high half.
- Separately forwards that result’s signed low half shifted left by two.

The direct byte destinations derive from explicitly zero state plus one. The final replacement explicitly writes absolute `0x01`. These are not selector-mediated stores.

### Reference-like updates and conditional selection

A later sixteenfold-scaled `+0x14` destination first receives a retained fourfold value and, after calls, zero.

Another unsigned result supplies a fourfold base. That base is written at its own `+0x24` location; an earlier signed result shifted left by five is written at its `+0x14` location. A second base, formed by masking the unsigned result to thirty bits and shifting right by twenty, later receives corresponding self-value and shifted-value stores.

These resemble link updates; that interpretation is inferred intent only.

A 64-bit result controls selection through its low thirty bits. Any nonzero tested bit selects zero; otherwise an earlier fourfold operand remains selected. A fresh selector-mediated extraction store precedes forwarding the result’s high half. A later call receives another result and the selected operand shifted unsigned right by five.

Further calls and distinct selector-mediated clears follow.

### Derived memory, character arithmetic, and low-address captures

A retained unsigned word is assigned to scratch storage. Its low eleven bits shifted left by sixteen form a derived memory base. After calls, 32-bit reads occur at offsets `+0x08`, `+0x10`, then `+0x00`, in that order.

The `+0x00` capture is interpreted as signed and multiplied by `0x400` to form a selector-source base. The `+0x08` capture supplies two selector-mediated bytes separated by calls: first its character conversion, then its unsigned right-shift-by-twenty-two conversion. The `+0x10` capture supplies later shifted and scaled operands.

A later dependency result is captured as plain character. A direct byte store targets a carried unsigned word shifted right by twenty-seven, plus three. Its stored expression shifts the character left by two before narrowing. Destinations range from `0x03` through `0x22`. A negative signed character leaves the shift unresolved; out-of-range signed-character narrowing is also implementation-dependent.

Immediately afterward, a fresh selector-mediated store writes that same five-bit address field. A call then receives three equal shifted operands. Later calls receive further scaled operands, including three equal arguments and a fourth distinct argument.

Incoming stack contents supply a separate unsigned right-shift-by-twenty-seven field and another character-converted value.

Absolute `0x01` is read at two distinct times. The first captured unsigned byte directs a store of the incoming-stack field and is retained for later arguments. A later fresh read directs the store of the other incoming-stack value. Intervening calls can make the two selectors differ.

### Retained selector capture and propagation

Before the intermediate word capture below, the routine makes two fresh selector-mediated clears using a retained derived source base, separated by calls. The second precedes a call with three displayed zero arguments.

A retained base for subsequent word stores is thirty-two times the earlier byte captured from absolute `0x01`. It ranges from zero through `0x1FE0`.

After further calls, the routine captures an unsigned selector byte from the derived source base plus one. It immediately clears the destination at that captured byte plus `0x11`. The byte is then retained across calls rather than reread.

A subsequently returned signed value supplies a fourfold index. In order, two 32-bit stores follow:

- The captured selector, zero-extended to 32 bits, at that fourfold index plus the retained base.
- The retained base at four times the captured selector plus `0x14`.

The second destination ranges from `0x14` through `0x410`.

A following call receives the captured selector as both first and third displayed arguments; its middle argument is a retained unsigned field shifted left by twenty-three. After further calls, another returned signed value supplies a new fourfold destination. The routine writes the retained selector there at `+0x14`, then forwards that destination’s fourfold base.

Changes to the selector source during these calls do not refresh the captured value used by these word stores.

### Intermediate capture before the large-base accesses

A returned signed word supplies fourfold and sixteenfold bases. The routine writes the fourfold value at the sixteenfold base plus `0x14`, then immediately reads an unsigned 32-bit word at the fourfold base plus `0x14`, without an intervening call.

These accesses may alias. For a returned value of zero, both target `0x14`; under ordinary sequential memory semantics the capture observes the preceding zero store.

The capture survives calls, including one receiving three zero arguments. A later returned value supplies a new fourfold destination. At its `+0x14` location, the routine stores the capture shifted unsigned right by twenty-two and then left by two. This selects the upper ten bits and yields zero through `0xFFC`, in steps of four.

No source refresh precedes that transformed store. Further groups propagate retained fourfold values through sixteenfold and later fourfold `+0x14` destinations.

### Large-base clears and `+0x74` propagation

The retained selector capture supplies a large base by unsigned multiplication by `0x200000`. The routine writes zero at that base plus `0x24`, then reads its `+0x74` word. A dependency receives that capture and a separately retained signed result shifted left by twenty-three, here called the retained shifted operand.

After calls, including forwarding an unsigned result shifted right by six, the routine clears the captured word interpreted as a base plus `0x24`. It then reads that base’s `+0x74` word and forwards it.

Later calls produce a 64-bit result. Its signed high half selects a fourfold `+0x14` destination, which receives the retained shifted operand. Its low half is forwarded independently.

The following effects precede the mapped direct invocation:

1. A later returned fourfold `+0x14` destination receives the same retained shifted operand, then its base is forwarded.
2. Another unsigned result supplies two selector-mediated bytes using the captured large-base word as selector-source base: first its left-shift-by-two conversion, then its masked unsigned right-shift-by-twenty extraction. Calls intervene; one receives two equal shifted operands and that selector-source base.
3. A newer unsigned result supplies three equal left-shift-by-two arguments and a thirty-bit-masked right-shift-by-twenty-one field. Before that call, a fresh selector-mediated clear uses the previous source base.
4. Twice that twenty-one-bit-shifted field becomes a new selector-source base, ranging from zero through `0x3FE`. Separate fresh clears follow at this base, with calls between them. One call receives zero, zero, and a signed result shifted left by two.
5. After forwarding the earlier masked word shifted right by twenty-six, another fresh clear and shifted-result forwarding occur. A returned unsigned word then supplies a selector-mediated left-shift-by-two byte.
6. The first scratch-address exposure follows: a call receives zero, zero, and the scratch-slot address. After calls and result forwarding, a fresh selector-mediated store writes the retained byte-producing word’s masked right-shift-by-twenty extraction.
7. A returned signed value supplies a fourfold value stored at its corresponding sixteenfold destination plus `0x14`. The second scratch-address exposure receives that fourfold value twice and the same scratch-slot address. After calls, a later fourfold destination plus `0x14` receives the retained fourfold value.
8. Two further pairs of word stores propagate separate retained fourfold values: each first goes to its corresponding sixteenfold `+0x14` destination, then, after calls, to a later returned fourfold `+0x14` destination. The first pair includes a call with the original unsigned result’s thirty-bit-masked right-shift-by-four extraction; the second includes three equal fourfold arguments.
9. A fresh result supplies a selector-mediated left-shift-by-two byte. The selector-source base is the earlier thirty-bit-masked word shifted right by twenty-six, ranging from zero through fifteen. After calls, another fresh selector read directs a byte containing the unsigned shifted value’s top four bits.
10. A different retained selector-source base is formed from the latest byte-producing result’s thirty-bit-masked right-shift-by-twenty-six field multiplied by `0x400000`. Two fresh clears at this base are separated by calls, including one receiving an unsigned result and that result shifted right by eight.
11. Immediately before the mapped call, another fresh selector-mediated clear uses a signed shifted result multiplied by `0x400` as its source base.

F-de87e5a99b91 then receives three equal arguments. Each is eight times the earlier zero-through-fifteen field, hence zero through 120 in steps of eight.

After the mapped call, further forwarding and calls precede another selector-mediated clear using the last source base. A subsequent 64-bit result is obtained from arguments including an unsigned result shifted right by fifteen and a signed result shifted left by twenty-five.

Its low word is stored at the mapped argument’s base plus `0x74`. Its signed high half shifted left by three supplies two equal arguments alongside two copies of the low word. After further calls, that retained low word is stored again at a returned fourfold base plus `0x74`.

### Extractions preceding the global capture

A returned unsigned word supplies two distinct extractions:

- Its low thirty bits shifted right by five, ranging through `0x01FFFFFF`.
- Its low thirty bits shifted right by six, ranging through `0x00FFFFFF`.

The first extraction is stored as a 32-bit word at sixteen times the original unsigned result plus `0x14`. The original fourfold value is forwarded. After calls, the same retained extraction is stored at a later returned fourfold destination plus `0x14`, whose base is then forwarded.

The second extraction remains the selector-source base. Another returned unsigned word supplies a selector-mediated byte from its left shift by two. That shifted value is forwarded; calls follow. A fresh selector read at the retained source base then directs a byte from the same returned word masked to thirty bits and shifted unsigned right by twenty.

The latest signed result shifted left by two is forwarded, followed by additional calls. Only afterward is the global evaluated.

### Converted global capture

The overlapping global associated with `0x3C` is explicitly evaluated once and converted to unsigned 32 bits. Its underlying source-access width is unknown.

A retained low word from the preceding 64-bit propagation, shifted unsigned right by seven and multiplied by four, supplies the destination base. The converted global capture is stored at that base plus `0x14`, passed to a dependency, and stored again at the same retained destination after calls.

The second store does not explicitly reevaluate the global.

### Later snapshots and retained destinations

All accesses in this subsection are 32-bit. Labels are contract labels.

**Snapshot A:** A returned signed word supplies fourfold base A and its sixteenfold counterpart. The routine writes A at the sixteenfold `+0x14` destination, then captures snapshot A from A plus `0x14`. Following calls involving both bases and additional operands, it repeats the original wide-destination store. Snapshot A is not refreshed.

**Snapshot B:** A later result similarly supplies base B, a wide-destination store, and snapshot B from B plus `0x14`. Following calls, including one receiving B twice, snapshot B shifted unsigned right by eight replaces B’s `+0x14` word. A newer result supplies the next call argument, not this store’s destination.

**Base-self replacement:** Base C is first stored at its corresponding sixteenfold `+0x14` destination. After calls, including forwarding snapshot A shifted right by sixteen, C itself is written at C plus `0x14`.

**Repeated wide store:** Base D is written at its sixteenfold `+0x14` destination, then written there again after calls involving snapshot A shifted right by sixteen.

**Snapshot-derived destination:** Eight times snapshot A shifted unsigned right by eight forms X, at most `0x07FFFFF8`. Base E first goes to its own sixteenfold `+0x14` destination; after calls involving E, X, and snapshot A shifted right by sixteen, E goes to X plus `0x14`. Another wide-destination store and calls follow, including one receiving X twice. X itself then replaces the word at X plus `0x14`.

**Remaining propagation:** An unresolved additional register output supplies a destination scaled by `0x4000000` and contents scaled by `0x1000000`, with destination offset `0x14`. Those contents later propagate to a returned fourfold `+0x14` destination.

Further groups propagate fourfold values and snapshot A shifted right by twenty-four. A final retained sixteenfold base initially receives its associated fourfold value at `+0x14`; after calls it receives the sixteenfold base itself.

### Late bytes and terminal repetition

A retained fourfold unsigned value, masked with `0x7FFFFFFF` and shifted right by seven, supplies a selector-source base. A later unsigned result supplies two selector-mediated bytes separated by calls: its left-shift-by-two conversion and its thirty-bit-masked right-shift-by-twenty extraction.

A newer unsigned result then supplies a direct byte store at `0x1C` or `0x1D`, selected by snapshot A’s bit 31. Its contents derive from the newer result shifted left by two, not from snapshot A. A fresh selector-mediated clear follows before a call receives the zero-or-one address-selection field. Another call receives the byte-producing result’s thirty-bit-masked right-shift-by-six extraction.

Before terminal repetition, an unsigned result is masked to thirty bits and shifted right by twenty-five, yielding zero through 31. A selector-mediated clear precedes forwarding twice that field. Another call supplies the first loop operand.

Each iteration calls a dependency with the retained operand and the carried unsigned value shifted right by eight, makes further calls, performs a fresh selector-mediated clear, forwards a returned signed result shifted left by two, and obtains the next operands.

The first shifted carried argument is zero. Later carried values derive from a signed result shifted left by twenty-six. Under an additional wrapping interpretation, its low six bits can produce nonzero subsequent arguments; signed-shift validity remains unresolved.

No exit, cancellation check, error branch, or normal return is visible.

## Side effects

Explicit effects comprise dependency calls, byte stores, 32-bit reads and stores, one converted global capture, scratch initialization, and two distinct calls exposing the scratch-slot address.

Exposure does not establish access bounds, preservation, ownership transfer, retention permission, or release responsibility. No dependency is assumed to preserve globals or leave memory unchanged.

Stores may alias selector sources, low-address state, word state, or each other. Read-after-write relationships apply to the intermediate capture and both later snapshots. Calls between repeated stores prevent treating them as one final assignment.

No allocation, release, transaction, rollback, synchronization, reentrancy, or thread-safety guarantee is established.

## Dependencies

**F-de87e5a99b91:** One mapped invocation receives three equal displayed arguments, zero through 120 in steps of eight. No result is explicitly captured there. Its full interface, effects, ownership behavior, errors, and termination are unknown.

Other calls have no supplied opaque identity mapping and remain unidentified. Similar target calculations do not establish identical dependencies. Calls without displayed arguments are not proven to have argument-free interfaces. Represented 64-bit returns may be scalars or combined outputs.

## Acceptance examples

These are conditional static expectations, not executed tests. They assume valid accesses, returning dependencies, ordinary sequential memory, and defined arithmetic. Character examples use representable values.

1. **Selector addressing:** Selector `0x20` directs a byte store to `0x31`, not to the selector-source base plus `0x11`.

2. **Entry order:** Input 3 supplies first displayed argument 12. The incoming-byte store occurs first.

3. **Retained selector:** Earlier absolute-byte capture 2 gives retained base `0x40`. Selector capture 3 is cleared at `0x14`. Returned index 5 then gives word stores of 3 at `0x54` and `0x40` at `0x20`. A later result 7 gives a word store of 3 at `0x30`, despite intervening changes to the selector source.

4. **Intermediate retention:** Original result `0x20` gives a store of `0x80` at `0x214`, then a capture from `0x94`. Capture `0x80400000` produces `0x804`. A later result `0x40` directs that value to `0x114`.

5. **Intermediate alias:** Original result zero stores zero at `0x14` and immediately captures from `0x14`; the capture is zero under the stated memory assumptions.

6. **Pre-global extractions:** Original unsigned word `0x400` gives retained extraction `0x20`, initially stored at `0x4014`, and selector-source base `0x10`. A later result `0x40` directs the retained extraction to `0x114`. Byte-producing result 3 supplies selector-mediated byte values 12 and zero, with fresh reads and intervening calls, before global evaluation.

7. **Scratch exposure order:** The zero/zero/scratch-address call precedes the equal-fourfold/equal-fourfold/scratch-address call. Memory changed through the first exposure is not assumed restored before the second.

8. **Snapshot retention:** Snapshot B `0x12345678` produces replacement `0x00123456`. Snapshot A `0x00012345` gives X `0x918`; its two X-relative stores target `0x92C` and contain E, then `0x918`.

9. **Late direct store:** Snapshot A `0x80000000` and newer result 3 give a direct byte store of 12 at `0x1D`, then a selector-mediated clear, then a call receiving 1.

10. **Global reuse:** Converted capture `0xAABBCCDD` supplies both global-derived stores despite an intervening global change. No global source-load width follows from this example.

11. **Loop transition:** The first shifted carried argument is zero. Under wrapping shifts, later producing result 1 gives carried value `0x04000000` and subsequent argument `0x00040000`.

## Uncertainties

The following remain **documented_only**:

- Entry completeness, calling conventions, and represented control-flow accuracy.
- The global’s declaration and source-access width.
- Memory validity, alignment, endianness, atomicity, and pointer conversion.
- Signed overflow, signed shifts, unsigned-to-signed conversions, character signedness, and narrowing.
- Dependency preservation, memory access, ownership, retention, failures, and termination.
- Origins of incoming stack contents and additional register outputs.
- Whether represented 64-bit results combine multiple outputs.
- Whether unconditional repetition reflects intended executable behavior.

These unknowns do not replace the explicit store relationships, retained captures, fresh selector reads, scratch exposures, or ordering before global evaluation.

## Evidence

This contract is based solely on the supplied static representation and opaque dependency mapping. **No runtime tests have been performed.**

Established static evidence includes access widths, scaled destinations, retained selector propagation, the intermediate read immediately after its preceding store, two separate scratch-address exposures, ordered extraction stores before global evaluation, retained global reuse, later snapshots, direct low-address byte stores, and unconditional terminal repetition.

Structured-state and link interpretations are inferred intent only. Warnings about invalid instruction data, removed control-flow regions, and overlapping global symbols limit confidence without establishing substitute behavior. Application purpose, complete layouts, dependency semantics, ownership, and machine-level completion remain unverified.
