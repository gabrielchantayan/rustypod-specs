<!-- Trusted provenance: F-bb89e796aea1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bb89e796aea1

## Purpose

F-bb89e796aea1 performs an ordered sequence of indirect calls, shared-memory reads and updates, and generated-address writes, followed by an unconditional repeating call-and-write cycle. The supplied static representation contains no normal return.

No application-level purpose is established. Initialization-like preparation followed by continuing execution is **inferred intent**, not required semantics. Storage labels do not establish reset, interrupt, exception, hardware, or resource-management behavior.

The contract concerns access order and captured values, not merely final memory contents. Repeated stores, separate reads of the same shared location, and updates preceding calls remain distinct effects.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---|---|
| First | Signed 32-bit integer | Supplies the initial byte destination and two equal arguments to the first indirect call. |
| Second | Opaque 32-bit quantity | No explicit use is represented. |
| Third | Pointer to 16-bit storage in an apparent 32-bit address model | Retained through opening calls, then used numerically in shifted arguments and scaled halfword destinations. |
| Fourth | Opaque 16-bit quantity | Supplies repeated halfword-store values. |

The third input is not established to designate an array. Multiplying its numerical address is not ordinary halfword-element traversal.

The second input’s lack of explicit use does not prove machine-level irrelevance. The complete calling convention and any additional state observed by dependencies remain unknown.

### Implicit inputs and outputs

Execution also depends on an incoming byte, incoming control-address state, shared storage, indirect-call results, and additional post-call register outputs used as addresses or integers.

No explicit result value is represented. Outputs consist of memory accesses, indirect calls, shared-state changes, and unknown dependency effects. If the terminal cycle is reached and its accesses and calls continue completing, execution continues indefinitely.

There is no represented error result, validation failure, rollback, retry policy, timeout, or recovery path. An inaccessible destination or a nonreturning dependency may prevent subsequent effects.

### Shared-storage designations

These neutral designations identify roles without attributing application semantics:

| Designation | Represented role |
|---|---|
| Shared A | Signed 32-bit address operand read three times before a six-store halfword-clear sequence. |
| Shared B | 32-bit value captured before the opening conditional-path byte store. |
| Shared N | Two direct 32-bit assignments and three later capture boundaries. |
| Shared R | Fresh numerical reads used for byte destinations and later address generation. |
| Shared D | 32-bit values passed to calls or copied into generated storage. |
| Shared S | Receives an unsigned dependency result logically shifted right by eighteen. |
| Shared Z | Receives repeated zero assignments. |

Shared R’s underlying read width and Shared Z’s assignment width are not independently established by declarations in the supplied material. Overlap warnings prevent assuming shared locations are disjoint from narrower or generated accesses.

### Environmental preconditions

Progress through any execution prefix requires executable indirect targets, the actual calling convention, and accessible memory for each required access width. Required addresses include transformed inputs, generated addresses, address zero, and address one.

No visible validation establishes these conditions. Alignment, memory mapping, fault handling, and any special read or write behavior remain **documented_only**.

## Behavior

### Widths, arithmetic, and layouts

Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Narrow stores retain the corresponding low bits; they do not replace an entire word.

Some dependencies provide represented 64-bit results. Their low and high 32-bit portions are consumed separately. No floating-point, aggregate, or ownership-bearing interpretation is established.

Unsigned right shifts are logical. Operations include masks retaining thirty or twenty-four low bits, as well as shifts used independently for values and addresses.

The apparent address model is 32-bit. Unsigned operations have fixed-width behavior. Signed left shifts, signed multiplication overflow, and conversions of transformed pointer values do not independently establish portable wraparound semantics. Deductions requiring discarded high bits are conditional on a 32-bit machine-bitvector interpretation; otherwise the exact instruction-level behavior is **documented_only**.

Generated layouts include scaled halfword destinations, selected low byte destinations, and word destinations twenty bytes beyond transformed bases. No complete record format, buffer capacity, terminator, or allocation layout is established.

### Opening effects and conditional path

The initial memory effect is a byte store at twice the first input’s numerical value. The stored byte comes from implicit incoming state.

The first indirect call follows that store. Its two displayed arguments are equal: the first input shifted left by twelve bits. Its target depends on incoming control-address state.

A long ordered call chain follows. Repeated dataflow passes a returned 32-bit value, shifted left by two, to a subsequent call. Other calls have no displayed arguments or have ignored results. Such calls remain observable boundaries; they are not established to be pure or interchangeable.

Several boundaries store the incoming byte at a dependency result shifted left by three, then call with two equal arguments formed by shifting that result left by fourteen. Another boundary uses a twenty-three-bit shift for the byte destination, followed by a call with two displayed zero arguments. Some calls receive both an unshifted result and that result shifted left by two.

One unsigned 32-bit result controls an extra opening path. The order is:

- Capture Shared B.
- Store the incoming byte at the result shifted left by three.
- Test whether the result’s low thirty bits are zero.

Thus the capture precedes any overlapping byte store. The extra path is selected for exactly `0x00000000`, `0x40000000`, `0x80000000`, and `0xc0000000`.

The extra path begins with a call receiving a displayed zero argument. After intervening calls, another call receives the captured Shared B value shifted left by two. Neither a later shared-memory change nor an overlapping store replaces that retained value.

Both paths continue. Their first continuation targets need not be identical merely because the displayed call forms resemble each other.

### Third-input halfword sequence

Let \(P\) be the third input’s numerical address and \(V\) the fourth input. Earlier calls receive arguments derived from \(P\) shifted left by one or six bits.

The direct halfword sequence has the following ordered layout:

| Destinations, in pair order | Halfword values, in pair order | Repetitions |
|---|---|---|
| \(2P\), then \(P\) | \(V\), then the low sixteen bits of \(P\) shifted left by fifteen | Once |
| \(128P\), then \(64P\) | \(V\), then the same fifteen-bit-shift-derived halfword | Once |
| \(128P\), then \(64P\) | \(V\), then the low sixteen bits of \(P\) shifted left by seven | Three times |
| \(128P\), then \(64P\) | Zero, then the same seven-bit-shift-derived halfword | Four times |

Consequently, \(128P\) receives four \(V\) writes followed by four zero writes. Companion writes at \(64P\) occur between them: one fifteen-bit-shift-derived value and seven seven-bit-shift-derived values.

No calls intervene within this direct sequence. Destinations may alias, and no range or alias check appears. All repeated stores remain part of the trace.

### Shared A: three captures before six clears

Immediately after the third-input sequence, Shared A is read three separate times before the first halfword clear. Their temporal roles are:

- **First capture:** retained as the operand for the final four destinations.
- **Second capture:** supplies the second destination, scaled by 32.
- **Third capture:** supplies the first destination, scaled by 64.

Let \(A_1\), \(A_2\), and \(A_3\) denote these first, second, and third captured 32-bit values. The six halfword-zero stores occur in this order:

| Store ordinal | Numerical destination |
|---|---|
| First | \(64A_3\) |
| Second | \(32A_2\) |
| Third | \(2^{20}A_1\) |
| Fourth | \(2^{19}A_1\) |
| Fifth | \(2^{20}A_1\) |
| Sixth | \(2^{19}A_1\) |

All three reads precede all six stores. No dependency call intervenes in this read-and-clear segment.

The final four destinations use the retained **first** value, not the most recently read value. The second destination likewise uses its pre-store capture. If a generated clear overlaps Shared A, that write does not change any of these captured operands.

Describing this segment as one shared snapshot is valid only under an explicit assumption that all three reads observe an unchanged value. Even with that assumption, a trace-sensitive contract still distinguishes three reads. Rereading Shared A between stores does not preserve the represented access ordering.

Shared Z receives zero after the six stores and before further calls.

### Subsequent generated halfword writes

Additional Shared Z clears occur at later boundaries, separated by calls and direct writes. Each establishes zero at that instant, not preservation afterward.

A lengthy generated-address phase uses paired dependency results and transformed 32-bit operands. Its effects include:

- Halfword stores at twice a generated address.
- Halfword stores at that address plus its low-twenty-four-bit portion logically shifted right by fourteen.
- Halfword stores at 256 times an operand, sometimes plus a dependency-produced offset.
- Repeated stores before the next dependency call.
- Values truncated from larger shifted quantities.

Several address operands originate from 32-bit results shifted left by sixteen. Under the bitvector interpretation, their low sixteen bits are zero, making certain further-shift-derived halfword values zero. This does not establish accessibility of their destinations.

Later explicitly zeroed operands generate repeated halfword-zero stores at address zero. Further groups store zero through dependency-produced addresses and twice those addresses, including addresses supplied through additional post-call register state.

### Shared N: assignments and retained reads

Shared N has two direct updates and three distinct capture boundaries.

**Early zero-derived assignment.** Following a dependency sequence and two halfword-zero writes through a post-call address, Shared N receives an expression derived from an explicitly zero unsigned 32-bit operand. Its represented value is zero. This precedes subsequent calls and generated word and byte stores.

**First later capture.** Immediately after a generated word store, Shared N is read and retained. Multiple dependencies execute before a later returned operand determines a word destination at four times that operand plus twenty bytes. The stored word is the retained Shared N value shifted left by five, not a fresh read.

**Explicit clear and second capture.** Later, Shared N is explicitly cleared. Calls follow, then a zero word is stored at four times a returned operand plus twenty bytes. Only after those calls and that store is Shared N read again.

The second capture cannot be replaced by zero: intervening dependencies or the generated store may have changed Shared N. After further calls, its low byte is stored at a freshly read Shared R value plus seventeen. It also supplies arguments involving a left shift by two and a logical right shift by six. A later byte store uses its logical right shift by twenty-two.

**Third capture.** After that later byte write and another call chain, a word is read from 64 times a retained Shared R value. That word is stored at four times its own numerical value plus twenty bytes. Shared N is then freshly read to form another destination base by multiplication by \(2^{25}\).

Calls intervene before the captured word is stored at that base plus twenty bytes. Neither an earlier Shared N capture nor its preceding explicit clear substitutes for this third read.

### Shared R and Shared D: fresh reads

Shared R has distinct read boundaries:

- During the long byte-selected phase, a current value supplies a byte-zero destination at that value plus seventeen. The capture also supplies later arguments and a selector-read address after calls.
- Following Shared N’s second capture, another read supplies the destination for that capture’s low byte.
- After more dependencies, another read supplies the destination for the same captured word logically shifted right by twenty-two and truncated to a byte. This last Shared R capture is retained for the later word read at 64 times its value.

These reads cannot be merged. The two byte writes derived from the same Shared N capture need not share a destination.

Shared D also has distinct reads. A direct byte destination first receives eight; Shared D is then read for the following call. After dependencies, that destination receives five, and Shared D is freshly read for the next call.

Later, another Shared D read supplies a word store at eight times a new unsigned dependency result plus twenty bytes. A subsequent word copy reads from a masked-and-shifted generated operand plus decimal 68. That generated read is separate from the direct Shared D read; address equality is conditional.

### Byte selection, word fields, and Shared S

Many byte destinations are selected by reading an unsigned byte from a generated address and adding seventeen. Their destination range is decimal 17 through 272 inclusive. The selector access is one byte, not a pointer-sized load.

Stored bytes include zero, low bytes of shifted results, low bytes of separately read words, and logically shifted portions of retained values. Selectors are often reread after calls, so a later write need not target the previous destination.

Other byte writes use direct generated destinations, including paired updates at offsets one and seventeen, and the eight-then-five updates described above.

Word stores include zero, shifted results, retained shared values, copied words, and zero-extended selector bytes. They remain full 32-bit stores even when their values originate as bytes.

Near the end, an unsigned 32-bit dependency result is logically shifted right by eighteen. Shared S receives the resulting value **before** the next indirect call, which receives three equal displayed arguments containing that value. Its range is zero through `0x3fff`.

A later result is also logically shifted right by eighteen and passed onward, but no second direct Shared S assignment is represented.

### Terminal repeating cycle

Before the terminal cycle, a retained zero index fixes the selector-read address at one. A dependency result shifted left by two supplies an initial byte write at the unsigned selector plus seventeen.

Each cycle performs a call group, freshly reads the selector byte at address one, and writes a selected byte. Another call group obtains a subsequent result and recomputes the shifted call-argument value.

The first cycle’s selected-byte value is the initial retained shifted result logically shifted right by twenty-two, truncated to eight bits. At that cycle’s end, the separately retained write-value state becomes zero. Every subsequent cycle’s corresponding byte write is therefore zero.

The call-argument value continues to be recomputed and may change. Constant dependency results are permitted; differing iteration arguments are not guaranteed. Selector reads remain fresh.

No exit condition is represented.

## Side effects

Direct effects comprise ordered shared and generated-address reads; byte, halfword, and word stores; indirect calls; shared-state updates; and indefinite continuing activity.

The Shared A segment specifically includes three pre-store reads and six ordered clears. Collapsing it into one read, or introducing reads between those stores, changes its trace.

No atomicity, reentrancy, thread safety, idempotence, or protection against concurrent mutation is established. Generated writes may overlap shared storage or each other.

No allocation, release, or ownership-transfer contract is identifiable. Whether a dependency allocates, retains, mutates, or releases memory remains **documented_only**. Retaining an address numerically does not establish ownership or continuing validity.

Completed effects have no represented rollback.

## Dependencies

F-bb89e796aea1 is the only supplied opaque function ID. No resolved opaque IDs are available for the indirect targets. They remain unresolved dependencies; they are not identified as self-recursion.

Dependency outputs include scalar 32-bit results, paired 64-bit results, ignored results, and additional post-call register outputs. Displayed arguments include zeros, captured shared values, transformed addresses, and shifted integers.

Target identity, global preservation, memory effects, ownership, failure behavior, and return behavior are **documented_only** for each unresolved dependency. Similar target construction does not establish identity or equivalence.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Opening order.** With accessible memory and a returning target, the initial byte store precedes the first indirect call. Moving it after the call fails.

2. **Conditional capture.** If Shared B is twelve when captured, an overlapping subsequent byte write does not alter the retained value. On the extra path, its non-overflowing shifted argument is forty-eight.

3. **Predicate boundary.** Result `0x80000000` selects the extra path; `0x80000001` does not. Testing full-word equality with zero fails.

4. **Repeated halfword effects.** For distinct accessible scaled destinations and nonzero \(V\), \(128P\) receives four \(V\) writes and four later zero writes, interleaved with companion stores. Keeping only the final contents fails.

5. **Distinct Shared A observations.** If its three ordered reads yield two, three, and four, the zero-store destinations are 256, 96, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. This assumes non-overflowing arithmetic and accessible destinations. Using the third value for all six destinations fails.

6. **Shared A overlap.** If the first clear overlaps Shared A, all three reads have already completed. The second destination still uses the second captured value, and the final four use the first. Recomputing from the modified shared word fails.

7. **Stable Shared A.** If all three reads observe two, destinations are 128, 64, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. Equal values do not eliminate the three-read ordering requirement.

8. **Shared N retention.** If its first later capture is three and a dependency changes the shared word to seven, the later shifted-value word store receives ninety-six, not 224, under non-overflowing arithmetic.

9. **Clear followed by mutation.** If Shared N becomes `0x00400002` before its second capture, that capture supplies low byte two and later shifted byte one. Separately read Shared R values determine their destinations.

10. **Fresh address capture.** If Shared N’s third read yields two, the later destination is \(2 \times 2^{25}+20\), subject to the address model.

11. **Shared D freshness.** Different words observed after the eight and five byte updates supply their respective following calls.

12. **Unsigned shift.** Result `0xffffffff` produces `0x3fff`; Shared S receives it before the call with three equal arguments.

13. **Selector range.** Selector byte `0xfe` selects decimal destination 271.

14. **Terminal transition.** Initial shifted value `0x00400000` produces first-cycle byte one, then zero in subsequent cycles. Constant subsequent call arguments remain permissible.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete calling convention.
- Indirect target identities and dependency semantics.
- Endianness, alignment, mapping, and access failures.
- Instruction-level arithmetic where signed operations or transformed pointers are insufficiently specified.
- Shared-storage overlap and incompletely established widths.
- External mutation or read behavior determining whether Shared A’s three observations agree.
- Dependency preservation of globals and retained-address validity.
- Behavior absent from the supplied representation.

Shared A read order and capture reuse are established; equality of its three captured values is not. There is no dependency call between those reads, but that alone does not establish environmental stability.

Warnings concerning omitted regions and overlapping storage limit confidence in whole-program reconstruction. They do not authorize invented behavior or removal of represented accesses.

## Evidence

**Established static evidence:** represented input widths; opening store-before-call order; Shared B capture before the conditional store; the low-thirty-bit predicate; repeated third-input halfword stores; three Shared A reads before any clear, with first-capture reuse for the final four destinations; distinct Shared N, Shared R, and Shared D boundaries; both Shared N assignments; the unsigned Shared S update before its following call; generated memory accesses; and the unconditional terminal cycle.

**Inferred intent:** initialization-like preparation followed by continuing execution. This interpretation adds no acceptance requirement.

**Unknown:** dependency behavior, ownership, complete environmental requirements, and machine details not established by the supplied representation.

This contract uses only the supplied static representation as evidence, not comments or prior conclusions as authority. No tools, external implementation access, instruction-level inspection, runtime execution, or runtime tests have been used.
