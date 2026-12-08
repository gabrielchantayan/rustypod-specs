<!-- Trusted provenance: F-3b1bddc4b0e8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-3b1bddc4b0e8

## Purpose

F-3b1bddc4b0e8 performs an ordered sequence of dependency calls, numerical address calculations, byte publications, and 32-bit memory updates. The represented execution ends in an unconditional loop containing further calls and writes. No normal return path is represented.

An application-level purpose is not established. Repeated scales, masks, and offsets suggest manipulation of encoded or address-indexed state, but do not establish an allocator, serializer, interpreter, linked structure, or resource-management protocol.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied source material.
- **Conditional arithmetic interpretation:** consequences of treating relevant calculations as 32-bit, truncating machine arithmetic.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** unresolved behavior that must not be replaced with assumptions.

The supplied representation includes instruction-decoding and control-flow warnings. This contract describes its represented execution conditionally; it does not establish that every displayed operation occurs in an executable.

## Interface

### Explicit inputs

Four argument slots are presented:

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the represented body. |
| Second | 32 bits | Forwarded unchanged as the middle argument of the first indirect call. |
| Third | 32 bits | No explicit use in the represented body. |
| Fourth | Unsigned 32 bits | Supplies right-shifted arguments, an early stored word, and a scaled byte-write address. |

The first indirect call receives the fourth argument logically shifted right by four, the second argument unchanged, and the same shifted fourth argument again.

The absence of explicit uses for the first and third arguments does not establish their irrelevance to the actual calling convention.

### Implicit inputs

Execution additionally depends on:

- Incoming return-link state, used to derive the first indirect target.
- An incoming register-sized value used by an early 32-bit store without a visible assignment in this routine.
- Two incoming stack-resident 32-bit values used for later byte publications.
- A stack-resident 32-bit slot explicitly assigned within this routine and subsequently exposed by address.
- Ordinary, double-width, byte-sized, and secondary-register results from dependencies.
- Existing memory at absolute low addresses and computed addresses.
- The value of a global associated with absolute address `0x3c`, converted to unsigned 32 bits. Its underlying access width is unresolved.

A four-argument invocation alone does not establish sufficient execution state.

### Outputs and completion

There is no represented returned value, success status, error status, completed object, or completion notification.

Observable outputs are dependency calls and memory effects. The terminal loop has no represented exit. Continued nontermination depends on calls returning and memory accesses succeeding.

### Widths and arithmetic

Explicit byte stores retain the low eight bits. Explicit selector-byte reads are unsigned and produce values from 0 through 255. Explicitly typed word accesses are 32 bits. The global value associated with `0x3c` is an exception: its conversion result is 32 bits, but its memory access width is not established.

Double-width results are treated as 64-bit quantities with separately used low and high 32-bit halves. This does not establish memory endianness.

Unsigned right shifts are logical. A mask of `0x3fffffff` retains 30 bits.

Where stated, arithmetic examples assume 32-bit results and address calculations truncated to their low 32 bits. Some represented calculations involve signed-looking multiplication or left shifts; exact executable overflow and signed-shift behavior remains **documented_only**.

### Preconditions

Reaching each described effect requires all preceding calls to return and all preceding accesses to succeed. Execution also requires valid call targets, compatible calling conventions, usable implicit inputs, permitted memory mappings, and appropriate alignment or supported unaligned accesses.

No visible checks establish these conditions. Numerical addresses near zero are not treated as absent or invalid by the represented routine.

## Behavior

### Ordering and dependency boundaries

Calls and explicit memory operations are interleaved. Calls with no represented explicit arguments remain observable operations; neither their effects nor their hidden inputs are known.

The phases below preserve the relative ordering of the described effects. Calls intervene where indicated and may affect memory used by later reads. A later overwrite does not erase an earlier store from the observable sequence.

Most indirect targets are calculated from embedded continuation-related values and offsets. The first target instead depends on incoming return-link state. These calculations do not establish application-level dependency identities.

### Initial publications

After the first call and additional indirect calls, the routine writes the incoming register-derived 32-bit value at offset `0x14` from four times a call result.

A later call result determines another destination: sixteen times that result plus `0x14`. The stored word is four times the same result; that stored value’s low byte is also retained.

A subsequent result becomes a retained index. Four times this index plus `0x14` receives the fourth argument shifted right by four.

Another result supplies a separate four-times-scaled base. The routine then:

- Writes the low byte of eight times the retained index at that base plus `0x11`.
- Writes the previously retained low byte at eight times the index plus `0x0d`.

After intervening calls, the low byte of eight times the index is written again, this time at `0x11` plus a separate result masked to 30 bits and shifted right by 20. The earlier destination at eight times the index plus `0x0d` is overwritten with the low byte of four times the index, masked by `0x7fffffff` and shifted right by three.

These are numerical address patterns, not established structure fields.

### Four scale-dependent stages

The fourth argument multiplied by `0x100000` supplies a byte-write base.

The retained index is then used at scales sixteen, thirty-two, sixty-four, and one hundred twenty-eight. Each stage has two ordered publications:

1. A byte receives the low byte of the scaled index, followed by a 32-bit store at the scaled index plus `0x34` of a call result shifted left by two.
2. After more calls, another byte publication occurs, followed by an overwrite of that same word destination with the high 32-bit half of a double-width result.

The low half of each double-width result, shifted left by two, is subsequently supplied to a dependency.

Seven of the eight byte publications target the fourth-argument-derived base plus one. The eighth targets absolute address `0x00000001`. This final destination must not be normalized to the earlier computed destination.

During the scale-thirty-two stage, one call receives the retained index masked to 28 bits and shifted right by 26. That argument ranges from zero through three.

### Self-publication, conditional state, and selectors

A later sixteen-times-scaled destination at offset `0x14` receives an earlier four-times-scaled value. After intervening calls, the same destination receives zero.

Another result supplies a four-times-scaled base. The base is stored at its own offset `0x24`; a separately retained result shifted left by five is stored at offset `0x14`. Corresponding stores later use a smaller base formed by masking the unscaled result to 30 bits and shifting right by 20.

A double-width result controls the only represented conditional before the terminal loop:

- If its low 30 bits are nonzero, a retained value becomes zero.
- Otherwise, that retained value remains its previous four-times-scaled value.

The retained value, logically shifted right by five, is later passed as an argument. The condition does not test the complete low word or the high word.

A selector byte is read from a calculated base plus one. Its unsigned value, plus `0x11`, selects a byte destination that receives a truncated retained value. Later publications write zero using fresh reads of the same selector location, with calls between publications.

The routine also assigns a retained 32-bit value to the stack slot whose address is exposed later.

### Addressed-record reads and extraction

A retained value masked to 11 bits and shifted left by 16 forms an address base. The explicitly represented 32-bit reads occur in this order:

1. Offset eight.
2. Offset sixteen.
3. Offset zero.

The offset-zero word multiplied by `0x400` forms another base. A byte at that base plus one selects a destination, after adding `0x11`, for the low byte of the captured offset-eight word.

After calls, the selector byte is re-read. The newly selected destination receives the low byte of the captured offset-eight word logically shifted right by 22. The record word itself is not explicitly re-read for this publication.

A later byte-sized call result shifted left by two is stored at another small computed address. A further selector read determines a separate publication of a retained derived value. The captured offset-sixteen word, logically shifted right by five, supplies subsequent scaled addresses and arguments.

No bounds, count, tag, or null validation precedes these accesses.

### Stack-derived bytes and paired word stores

Following additional byte-selected zero stores, the routine captures the unsigned byte at absolute address one. At that byte value plus `0x11`, it writes the upper five bits of one incoming stack word.

After calls, absolute address one is read again. This fresh selector determines where the low byte of the other incoming stack word is written. The two destinations need not match.

The earlier captured selector remains available for later arguments even if the absolute byte changes.

Further selector-based zero writes precede paired 32-bit publications:

- A captured selector is written to an address combining four times a call result with another computed base.
- That computed base is written at four times the captured selector plus `0x14`.

Subsequent word publications copy retained values, store four-times-scaled results at sixteen-times-scaled destinations plus `0x14`, and extract upper portions of explicitly read offset-`0x14` words.

### Clearing and pointer exposure

A retained byte value multiplied by `0x200000` supplies a base. The routine writes zero at its offset `0x24`, then reads a 32-bit word at offset `0x74` and supplies it to a dependency.

After more calls, the captured word is used directly as another base. Offset `0x24` there is cleared, then offset `0x74` there is read for another dependency call.

These are distinct accesses separated by calls. They do not establish recursive cleanup, resource release, or ownership transfer.

Further double-width and ordinary results select offset-`0x14` destinations. Selector-based byte publications include shifted low bytes, masked upper portions, and zero.

Two later calls receive the address of the previously assigned 32-bit stack slot. Their other represented arguments are respectively two zeros and two equal scaled values. Neither read-only use nor nonretention of this pointer is established.

### Mapped dependency and captured global conversion

F-de87e5a99b91 is called once, with three equal derived arguments. Its purpose and effects are unknown.

A subsequent double-width result supplies a low 32-bit half that is stored at offset `0x74` from a small computed base. After intervening calls, the same captured low half is stored at offset `0x74` from a call-derived four-times-scaled base. No intervening read of the first destination is represented.

Later stages publish masked and shifted results through offset-`0x14` word stores and selector-based byte stores.

The routine then obtains the value of the global associated with absolute address `0x3c` and converts it to unsigned 32 bits. That captured conversion result is:

- Written by a 32-bit store to a computed destination at offset `0x14`.
- Supplied to a dependency.
- Written again by a 32-bit store to the same destination after further calls.

There is no second explicit evaluation of that global for the second store. The conversion establishes the width of the captured result and subsequent stores, not the underlying global access width.

### Later word transformations

Later call results repeatedly determine four-times-scaled and sixteen-times-scaled addresses. Stores at offset `0x14` are interleaved with explicit reads at other offset-`0x14` addresses. Captured words contribute logical right shifts by eight and sixteen to later stores and arguments.

A secondary result register from a late call participates in two large-scale expressions: a destination based on multiplication by `0x4000000`, plus `0x14`, and a stored value based on multiplication by `0x1000000`. Its meaning is unknown.

One retained unsigned value originates from a call result shifted left by 26. It subsequently undergoes three successive logical right shifts by seven before being passed as a late call argument.

Under 32-bit truncating arithmetic, those right shifts total 21 bits. The final argument equals the original result’s low six bits multiplied by `0x20`. Possible values range from zero through `0x7e0`, in increments of `0x20`; the argument is not necessarily zero.

Additional selector-based publications write shifted bytes, upper portions, and zero. One separate byte destination uses a derived value shifted right by seven plus `0x1c`.

### Terminal repeating behavior

Before the loop, a call result is masked to 30 bits and shifted right by 25, producing a loop-associated value from zero through 31. A call receives twice this value; a following call supplies the initially retained result.

Each loop iteration contains, in order:

- A call receiving the retained result and the loop-associated value logically shifted right by eight.
- Four further indirect calls, the last supplying a result.
- A fresh selector-byte read and a zero byte store at the selected value plus `0x11`.
- A call receiving the latest result shifted left by two.
- Four more indirect calls, the last supplying the refresh result.

For the next iteration, the retained result becomes the refresh result shifted left by two, and the loop-associated value becomes the refresh result shifted left by 26.

The first iteration’s right-shift-by-eight argument is zero because its initial value is at most 31. Later iterations need not pass zero. The selector source address remains derived from pre-loop retained state, but its byte contents are re-read each iteration.

No represented exit, return, or completion event follows.

## Side effects

Explicit effects include dependency calls, byte reads and writes, 32-bit reads and writes, and exposure of a stack-slot address. The global associated with `0x3c` contributes a captured 32-bit conversion result; its underlying access width remains unresolved.

Recurring offsets include `0x0d`, `0x11`, `0x14`, `0x24`, `0x34`, and `0x74`. They do not prove a record layout. Computed addresses may alias each other, low-address storage, or dependency-visible memory.

An unsigned selector plus `0x11` targets addresses from `0x11` through `0x110`. A zero selector selects `0x11`; it does not suppress a store.

No allocation, release, reference counting, or ownership transfer is established. Unknown dependencies may modify globals, retain pointers, or manage resources. Clearing memory does not itself prove release.

No explicit error reporting, rollback, recovery, or failure cleanup is represented. A failed access or nonreturning dependency prevents later effects without a visible reversal of earlier effects.

## Dependencies

| Dependency | Established relationship |
|---|---|
| F-de87e5a99b91 | One represented direct call with three equal derived arguments. |
| Unresolved indirect dependencies | Numerous calls with zero through four represented explicit arguments; results include ordinary words, double-width values, bytes, and secondary-register state. |
| Unresolved fixed-target dependency | One represented call with two zero arguments followed by a shifted result as its third argument. |

Only the mapped dependency has an established opaque function ID. The unresolved descriptions do not assign additional identities.

No dependency is assumed pure, terminating, memory-preserving, ownership-preserving, or responsible for release.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume the relevant path is reached and accesses succeed.

1. **Entry extraction.** A fourth argument of `0x12345678` produces `0x01234567` as both the first and third arguments of the first call. The middle argument preserves the second input’s 32-bit pattern.

2. **Scale truncation.** Under 32-bit truncating arithmetic, fourth arguments `0x00000001` and `0x00001001` both produce `0x00100000` when multiplied by `0x100000`. Their right-shift-by-four values differ.

3. **Byte truncation.** A byte publication of `0x00000180` stores `0x80`, without saturation or an accompanying word store.

4. **Selector reread.** A selector of seven selects `0x18`. If an intervening dependency changes it to nine before the next explicit read, that publication selects `0x1a`.

5. **Zero selector.** A selector of zero still causes the represented store, at `0x11`.

6. **Partial-result condition.** A low result word of `0x40000000` takes the low-30-bits-zero case. `0x40000001` takes the other case, independently of the high word.

7. **Captured conversion reuse.** If the global-associated evaluation at `0x3c`, after unsigned 32-bit conversion, yields `0x89abcdef`, both subsequent 32-bit stores publish that captured value. An intervening change to the global does not introduce a represented re-evaluation. This example imposes no underlying global access width.

8. **Cumulative right shift.** Under 32-bit truncation, an original result of one becomes `0x04000000` after the left shift by 26 and `0x20` after the three right shifts by seven. An original result of `0x3f` yields `0x7e0`; `0x40` yields zero.

9. **Loop progression.** The first loop’s right-shift-by-eight argument is zero. A refresh result of one produces `0x04000000` as the next loop-associated value and `0x00040000` as its right-shift-by-eight argument.

10. **Interrupted execution.** A dependency that does not return prevents subsequent represented writes. No visible mechanism rolls back preceding writes.

## Uncertainties

The following remain **documented_only**:

- Executable control flow despite decoding warnings and removed-region notices.
- Actual calling convention, instruction mode, and dependency signatures.
- Meaning and validity of incoming register and stack state.
- Exact executable semantics of signed-looking overflow and shifts.
- Endianness, alignment requirements, and unaligned-access behavior.
- The declaration, representation, and access width of the global associated with `0x3c`.
- Whether low addresses are ordinary memory, hardware mappings, aliases, or inaccessible locations.
- Whether repeated offsets correspond to actual structures.
- Dependency mutations, resource behavior, and retention of the exposed stack pointer.
- Application-level intent and error semantics.
- Whether the terminal loop reflects intended executable behavior.

Encoded-state manipulation remains inferred intent only.

## Evidence

The evidence consists solely of the supplied static representation and the dependency mapping for F-de87e5a99b91.

Explicit access types establish the described byte and word operations, except for the undeclared global access at `0x3c`. Its unsigned 32-bit conversion and reuse are established; its underlying access width is not.

The represented shift sequence establishes three logical right shifts by seven after a left shift by 26. Their total right shift is 21, supporting the conditional low-six-bits-times-`0x20` result.

Instruction-decoding warnings, removed unreachable regions, and overlapping-global warnings limit confidence in reconstructed execution and layout. They do not establish an alternative interpretation.

No implementation access, execution, runtime tests, memory observations, or dependency-contract verification has been performed.
