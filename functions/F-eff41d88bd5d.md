<!-- Trusted provenance: F-eff41d88bd5d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eff41d88bd5d

## Purpose

F-eff41d88bd5d performs a finite, ordered sequence of indirect calls and memory updates, followed by unconditional repetition. The supplied representation contains no normal return.

Its application-level purpose is unresolved. The established behavior involves incoming execution state, shared storage, dependency results, and computed memory destinations. Interpreting it as initialization, device control, or record processing would add unsupported semantics.

This contract distinguishes observable accesses from final memory contents. Repeated writes, intermediate values, calls with unused results, and fresh reads after calls remain significant. Every described operation is conditional on execution reaching it and earlier calls returning.

## Interface

### Explicit inputs

The represented entry interface has four argument positions:

| Position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit consumption is shown. |
| Second | 32 bits | No explicit consumption is shown. |
| Third | 32-bit address | Identifies a signed 16-bit destination and supplies a numeric operand for constructing other destinations. |
| Fourth | 16 bits | Supplies the bit pattern for opening halfword writes. |

The third argument’s destination is not explicitly read before its first direct write. Dependencies invoked earlier might read that storage; their behavior is unknown.

The first two arguments cannot be declared irrelevant to the actual machine interface. Hidden inputs and indirect-call conventions are incompletely characterized.

### Additional inputs and preconditions

Execution also depends on incoming control state, an incoming 32-bit quantity, an incoming signed 16-bit quantity, shared memory, and dependency results. The four explicit arguments therefore do not define a complete standalone calling contract.

For uninterrupted execution:

- Invoked targets must be executable under the actual calling convention.
- Dependencies must return when later behavior is expected.
- Accessed destinations must permit the represented access widths.
- Retained address-like values must remain usable until their later accesses.

These are environmental requirements, not checks performed by this function. Unguarded accesses include numeric addresses zero and one.

### Outputs and completion

No return value, status object, success path, cancellation condition, or local recovery path is represented.

If dependencies keep returning and accesses succeed, execution continues indefinitely in the terminal repetition. Fault handling, dependency exceptions, and nonreturning dependencies are **documented_only**.

### Widths and layout

Direct accesses include unsigned 8-bit reads, 8-bit writes, 16-bit writes, and 32-bit reads and writes. “Halfword” means 16 bits; “word” means 32 bits.

Offsets one, seventeen, twenty, and twenty-eight recur, but do not establish a universal object layout. Multiplying an address-like number is not necessarily array indexing.

Two later groups read adjacent words at offsets zero and four from their respective computed bases. Each group passes an address twelve bytes beyond its base to a dependency. These observations establish neither a complete record size nor allocation boundaries.

Endianness, alignment requirements, address-space attributes, and exact widths or overlaps of shared symbols remain **documented_only**.

## Behavior

### Arithmetic and narrowing

Most represented address and intermediate calculations use 32-bit operands. Byte and halfword stores retain only the low eight or sixteen bits, respectively.

Unsigned right shifts introduce zeros. Low-24-bit and low-30-bit masks apply before their associated shifts. Represented 64-bit results supply distinct low and high 32-bit portions; this decomposition does not establish an in-memory return layout.

Signed shifts, signed products, overflow, and address-to-integer conversions are not fully resolved. The contract does not substitute checked arithmetic, saturation, arbitrary precision, or universal wraparound for those unknowns. Numerical examples avoid the relevant signed-arithmetic ambiguity.

### Opening calls and halfword writes

Four indirect calls precede the first direct write:

- The first receives twice the third argument’s numeric address and the incoming 32-bit quantity shifted left four places.
- The second has no explicit arguments shown.
- The third receives twice the third argument’s numeric address in both represented argument positions.
- The fourth has no explicit arguments shown.

The first target depends on incoming control state. Subsequent opening targets derive from embedded control values. No explicit arguments does not prove a zero-argument machine interface.

After these calls, eighteen halfword writes occur without intervening calls:

1. The fourth argument is stored at twice the third argument’s address.
2. The incoming signed halfword, shifted left five places and narrowed, is stored at the original address.
3. The fourth argument is stored at 128 times the original address, followed by the shifted incoming halfword at 64 times that address.
4. Three further pairs store the fourth argument at the 128-fold destination and the narrowed seven-place left shift of the original address at the 64-fold destination.
5. Four final pairs store zero at the 128-fold destination and the same narrowed address-derived value at the 64-fold destination.

Aliasing does not remove accesses or alter this ordering.

### Seed-derived clearing and shared control

Shared seed storage supplies six halfword clearing destinations. The first pair clears the 64-fold destination before the 32-fold destination. Two subsequent pairs each clear the 1,048,576-fold destination before the 524,288-fold destination.

The early destinations use separate represented seed reads; the later four writes use a retained seed value. A synchronized snapshot is not established if shared storage can change asynchronously.

A shared control location is then cleared before call groups and cleared again between groups. Calls include four-position all-zero argument sets, forwarding of earlier results, and shifted result values.

A clear establishes the shared location’s value at that write only. Dependencies may subsequently modify it or overlapping storage.

### Result-directed halfword updates

Six successive groups obtain new address-like bases from high 32-bit portions of dependency results shifted left sixteen places. Calls consume those results, shifted forms, and retained earlier values before the associated writes.

The first two groups include repeated writes at twice the current base, a distinct destination displaced from the base by its low 24 bits shifted right fourteen places, and a write at the base. A narrowed value retained from one group supplies a later group’s store.

The later four groups each include:

- A halfword write at twice the current base.
- A write at the low-24-bit-displaced destination.
- Intervening dependency calls yielding another destination contribution.
- A write at that contribution plus 256 times the current base.
- A separate write at 256 times the base.

Store values differ between groups. The phase is not equivalent to a bulk clear, even where narrowing makes individual values zero.

One halfword value selects the low thirty bits, shifts right twenty places, then shifts left fifteen places before narrowing. Only original bit twenty survives, becoming halfword bit fifteen. The stored value is therefore either zero or 32,768.

The phase ends with further stores through a low-24-bit-derived destination, repeated result-derived halfword pairs, and two clearing pairs derived from the upper half of a retained base. Each final clearing pair visits the 8,388,608-fold destination before the 4,194,304-fold destination. The shared control location is then cleared again.

### Literal-zero and dependency-directed clearing

A later region explicitly establishes zero-valued retained quantities and passes zero-derived arguments through several calls.

Its represented value flow then produces twelve consecutive halfword zero writes at numeric address zero, without calls between them. There is no null check or alternate destination.

After another shared-control clear, a primary dependency result selects two destinations. Zero is written first at twice its numeric value, then at the value itself.

Four subsequent groups obtain destinations through secondary result channels. The first three groups each perform two clearing pairs; the fourth performs one pair. Every pair clears twice the destination before clearing the destination itself. These channels are not established as ordinary pointer returns.

An auxiliary shared location is explicitly assigned zero afterward. Intervening calls prevent later reads from being replaced by an assumed zero.

### Selector-based byte updates

A long middle phase alternates calls with byte and word operations. A recurring operation reads an unsigned selector byte and writes at numeric address seventeen plus that byte. For an explicitly byte-loaded selector, the destination lies between seventeen and 272 inclusive.

Selector sources include:

- Numeric address one.
- Scaled dependency results plus one.
- Twice or four times an earlier selector, plus one.
- Addresses constructed from retained words and large scale factors.
- Shared selector state.

Values written include zero, narrowed shifted dependency results, low bytes of word reads, and narrowed higher-bit extracts.

A source address retained across calls does not retain its selector byte. Where a byte is explicitly reread, that new byte determines the new destination. Dependencies or overlapping writes may change it.

Some selected stores require both a selector read and a word read for the stored value. Both precede the store, but the representation does not establish a universal ordering between independent reads within one expression.

### Word propagation and direct byte stores

Word stores repeatedly target offset twenty from differently scaled bases. Stored values include zero, earlier selectors, scaled dependency results, retained address-like values, shared values, and words read elsewhere.

Scale factors matter: a destination based on a fourfold value is not interchangeable with one based on a sixteenfold or larger value.

Significant ordering and retention properties include:

- A word store precedes a later call that consumes related memory.
- A memory-derived word can remain retained across multiple calls.
- Auxiliary shared storage is reread after its earlier clear and intervening calls.
- A word at numeric address 68 is read repeatedly; another read uses address 68 plus a computed displacement.

Two direct byte-store pairs visit offset seventeen before offset one of their respective retained bases. These are not selector-based destinations.

Another retained base receives literal eight at offset seventeen, then literal five at the same offset after intervening calls. Eight is an observable intermediate state.

A separate direct byte store visits offset twenty-eight from a fourfold dependency result and writes the low byte of that scaled result. It occurs before a nearby selector-based zero store.

### First adjacent-word group

The first adjacent-word group uses a computed base derived by multiplying a previously retained scaled result by 2,048.

The word at offset zero is read and retained. Its numeric value, multiplied by 1,024 and increased by one, identifies a selector-byte source. The initial selected store writes the low byte of the word at offset four to seventeen plus that selector.

The only explicit consumption of the offset-four word in this group is its narrowing into this initial byte store. The representation does not explicitly forward that word, or a value extracted from it, to a dependency. Nor does it later shift that word right twenty-two places.

After the initial store, a dependency receives the address twelve bytes beyond the computed base in three represented argument positions, together with the constant 100,663,296. Subsequent calls occur before the selector byte is freshly read from the source constructed using the retained offset-zero word. The newly selected destination receives zero.

The retained offset-zero word fixes this selector-source address across those calls; the selector byte itself is not fixed. The offset-zero word is not explicitly reloaded for this later store.

Dependencies might inspect the group’s storage, including its offset-four word. Passing the address at offset twelve neither proves such reads nor excludes them. Such dependency-induced consumption remains **documented_only**.

### Second adjacent-word group

The second group uses a separately computed base, again formed by multiplying a retained fourfold result by 2,048.

The words at offsets zero and four are both read and retained before the initial selected store. As in the first group, the offset-zero word constructs a selector source at 1,024 times its numeric value plus one. The initial store writes the low byte of the offset-four word.

Unlike the first group, this group explicitly uses the retained offset-four word beyond that initial store:

- A dependency receives the word shifted left two places, alongside zero arguments and the address twelve bytes beyond the base.
- Other calls forward dependency results and a shifted form of the initially read selector.
- After those calls, the selector source is freshly read.
- The selected store writes the low byte of the retained offset-four word logically shifted right twenty-two places.

The later store therefore extracts original bits twenty-two through twenty-nine. It does not reload the offset-four word. A dependency’s modification of that storage does not, by itself, replace the retained word used for this extract.

The first group’s later selected value is zero; the second group’s is this retained higher-bit extract. The groups are not interchangeable record-processing operations.

### Later shared-state changes

Near the end of the finite prefix, auxiliary shared storage is cleared again. Calls occur before its subsequent read, so the read uses actual storage contents rather than a guaranteed zero.

Shared selector state is read at separate times. Later selection may differ from earlier selection.

A 32-bit unsigned dependency result is shifted right eighteen places and assigned to another shared location. The retained reduced value is at most 16,383; shifting that retained value right nineteen places necessarily gives zero. A separately obtained later result undergoes the same reduction and supplies another necessarily zero shifted argument.

These deductions concern retained values, not preservation of shared storage across calls.

### Terminal repetition

Immediately before repetition, a dependency result is scaled by four. The unsigned selector at address one is read, and the low byte of the scaled value is written at seventeen plus that selector.

The scaled value is retained both as a dependency argument and as the first iteration’s extraction value.

Each iteration contains ten indirect calls, with one selector-based store between the first five and last five:

- The opening call receives the current scaled result and the previously retained selector shifted left eighteen places.
- The selector byte at address one is freshly read.
- The store writes the low byte of the retained extraction value shifted right twenty-two places.
- Later calls obtain a new result, scaled by four for the next iteration’s argument.
- The next iteration’s extraction value is established as zero.

Thus, the first iteration’s selected byte may be nonzero; every subsequent iteration writes zero. Calls continue, selector destinations remain freshly determined, and the argument value continues to refresh. No exit condition is represented.

## Side effects

Direct effects comprise ordered byte, halfword, and word accesses; shared-state updates; and indirect calls throughout the finite prefix and indefinitely in the tail.

No explicit allocation, release, ownership transfer, logging, or error-reporting operation is identifiable. Dependencies are not thereby constrained to preserve memory, avoid allocation, or return normally.

Ownership of input storage, computed destinations, adjacent-word storage, and dependency-returned storage is unresolved. Dependency-induced invalidation, release, or replacement remains **documented_only**.

Atomicity, synchronization, reentrancy, interrupt interaction, and device-register semantics are also **documented_only**. Repeated equal writes cannot be discarded by assuming ordinary RAM.

## Dependencies

**F-unresolved-01** denotes the unidentified indirect dependency set. It is an opaque documentation ID, not a claim that all targets implement one function.

Established interactions include varying represented argument counts; arguments containing zeros, addresses, memory contents, and shifted retained values; primary and secondary result channels; and represented two-part results.

Target identities, actual calling conventions, hidden inputs, global preservation, memory access, ownership effects, exceptions, and termination remain **documented_only**. An unused explicit result does not make a call removable.

## Acceptance examples

These are conditional static examples, not executed tests. Calls must return and required accesses must succeed unless an example states otherwise.

1. **Opening order and widths.** With third-argument address two, fourth-argument value 4,660, and incoming signed halfword three, the first four direct stores are halfwords: 4,660 at address four; 96 at address two; 4,660 at address 256; and 96 at address 128. The later address-derived halfword is 256.

2. **Repeated accesses.** The opening group still performs eighteen halfword writes. Keeping only final destination values does not preserve its access trace.

3. **Narrowed field.** Setting original bit twenty in the low-thirty-bit field operation produces halfword 32,768. Other selected bits do not survive the final narrowing.

4. **Low-address failure.** If address zero is inaccessible when the twelve consecutive halfword clears are reached, the first access may fault. No graceful failure result is represented.

5. **Fresh selector.** If a selector changes from three to nine before an explicit reread, the later selected destination is address 26, not address twenty.

6. **First adjacent-word group.** Suppose its offset-zero word is two, its offset-four word is 4,194,475, and the selector at address 2,049 is three. The initial selected store writes 171 at address twenty. If intervening calls change that selector to nine, the later selected store writes zero at address 26. This group contains no explicit later store of the offset-four word’s twenty-two-place extract and no explicit forwarding of that word to a dependency. Dependency reads of its storage remain possible.

7. **Second adjacent-word group.** With the same word and selector values, the initial selected store again writes 171 at address twenty. If the fresh selector is nine, the later selected store writes one at address 26, using the retained word shifted right twenty-two places. This group also supplies its retained offset-four word shifted left two places as a dependency argument.

8. **Intermediate state.** Between the literal-eight and literal-five stores, an observer may observe eight at the retained base plus seventeen.

9. **Shared mutation.** If a dependency changes auxiliary storage after a clear but before its next explicit read, subsequent behavior uses the value actually read.

10. **Tail transition.** For scaled entry value 4,194,304, the pre-loop selected store writes zero; the first iteration writes one; subsequent iterations write zero. Fresh selector reads still determine their destinations.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and accuracy of the represented function boundary.
- Dependency identities, hidden inputs, memory effects, and ownership contracts.
- Signed-overflow, shift, and address-conversion semantics.
- Memory permissions, alignment, endianness, and address-space behavior.
- Shared-symbol widths, overlap, and asynchronous modification.
- Hardware meaning of computed and fixed low addresses.
- Fidelity of literal-zero value flows to executable machine state.
- Effects of omitted or reportedly unreachable regions.
- Actual reachability of terminal repetition.
- Application purpose and concurrency guarantees.

Possible dependency reads of the first adjacent-word group’s offset-four storage remain unresolved. Absence of explicit forwarding is not evidence of dependency noninterference.

## Evidence

This contract rests solely on static examination of the supplied representation of F-eff41d88bd5d. Embedded comments, the prior draft, and feedback are not independent proof.

Established evidence includes access widths, explicit value dependencies, relative ordering, repeated stores, shared-state rereads, and unconditional terminal repetition.

The distinction between the adjacent-word groups follows their explicit consumption patterns: the first offset-four word supplies only its initial narrowed store; the second is retained for dependency arguments and a later higher-bit store.

Application-level interpretations are inferred intent, not requirements. Unknown platform and dependency behavior is not filled in by assumption.

No implementation access, dependency-body inspection, machine execution, or runtime tests have been performed.
