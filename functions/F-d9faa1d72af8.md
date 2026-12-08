<!-- Trusted provenance: F-d9faa1d72af8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d9faa1d72af8

## Purpose

F-d9faa1d72af8 performs an ordered sequence of dependency invocations, scalar captures, and memory updates, followed by a dependency-driven loop with no represented exit.

No application-level purpose is established. The evidence does not support assigning allocation, initialization, protocol, or device-control semantics to these effects.

This contract describes established static behavior in the supplied representation, subject to its incomplete interfaces and control-flow limitations. It does not guarantee successful execution or whole-path reachability. Unresolved properties are marked **documented_only**. No runtime tests have been performed.

## Interface

### Inputs

The represented interface accepts two 32-bit arguments:

- The first has no visible explicit consumer.
- The second is forwarded unchanged to F-U001.

Additional environmental inputs are required:

- Incoming control-transfer state determines the first dependency target.
- An incoming address-like value supplies an early selector-source base.
- A separate incoming 32-bit payload supplies the first explicit word write.
- Two stack-associated 32-bit inputs supply later byte-write payloads.
- Some dependency outputs lack complete declarations.

These environmental requirements are not established public parameters. Apparent nonuse of the first argument does not establish its irrelevance to the actual calling convention.

### Completion and errors

No normal return path or return value is represented. Reaching the terminal loop leads to continuing local execution unless a dependency, fault, or other unrepresented transfer prevents it.

There is no established local error result, validation failure, recovery path, or rollback. Earlier effects may remain visible when later execution fails.

### Widths and addressing

Explicit byte accesses are eight bits; explicit word accesses are 32 bits. Unsigned byte selectors range from zero through 255.

The recurring selector-mediated operation reads a byte at a supplied base plus `0x01`, then accesses a byte at the selector’s numeric value plus `0x11`. Its selected destination ranges from `0x11` through `0x110`; it does not read a destination pointer.

Direct byte writes are distinct and do not use this selector mechanism.

Several dependencies supply 64-bit quantities. Their low and high 32-bit portions have independent consumers. No return-register convention is established.

Three fixed-storage accesses have unresolved widths:

| Location | Established use | Unresolved property |
|---|---|---|
| `0x2a` | Replacement with zero | Store width |
| `0x3c` | Capture converted to unsigned 32 bits | Source width and interpretation |
| `0x74` | Source truncated into the byte at `0x01` | Source width |

Explicit computed-base word accesses at displacement `0x74` are 32 bits.

### Preconditions and arithmetic

Required conditions include valid dependency targets, accessible storage, and valid represented arithmetic. No bounds, alignment, permission, ownership, or provenance checks are established.

Unsigned 32-bit operations retain their low 32 bits. This does not establish wrapping for signed multiplication, signed shifts, signed address addition, or integer-to-address conversion. Represented signed left shifts require nonnegative operands and representable results.

Plain-character signedness, integer promotion, and narrowing conversions require particular care for the byte-sized dependency result described below. Endianness, alignment, and address-space interpretation remain **documented_only**.

## Behavior

### Ordering and retained state

Effects are ordered, not transactional. Intermediate writes remain part of the behavior even when later writes replace them.

A captured scalar is reused without rereading its source. A retained numeric address survives intervening calls as a value. An explicit later memory read is a fresh observation, even at an unchanged address.

Dependencies are not assumed to preserve globals, selectors, previously written memory, or exposed stack storage. Possible dependency mutations do not themselves refresh retained scalars.

Computed and fixed locations are not established to be disjoint. Aliasing may affect subsequent reads.

### Entry and early byte updates

Five dependency invocations precede the first explicit local memory write. The fifth supplies a signed result. Four times that result, plus `0x14`, selects a word destination for the incoming 32-bit payload. The fourfold-scaled result is then passed to another dependency.

A later unsigned dependency result supplies:

- A fourfold-scaled byte payload, written through the incoming selector-source base.
- A retained selector-source base formed by preserving its low 30 bits and logically shifting right by two.

That retained base supports two separate selector-mediated byte clears, with dependency activity between them. The second immediately follows the unknown-width zero store at `0x2a`.

The byte at fixed location `0x01` subsequently acts as both data and selector. Several clears reread it after calls; dependency mutations can redirect those clears.

One early read of `0x01` is instead retained. It first selects a clear at selector plus `0x11`. After calls, the same retained selector supplies a word-read address at selector plus `0x74` and a byte-write address at selector plus `0x01`. The copied payload is the word’s low byte. There is no selector refresh for that copy.

Another copy pair retains a fourfold-scaled signed base. Each copy freshly reads its word at displacement `0x74` and writes the low byte at displacement `0x01`. Calls separate the copies.

Later, fixed storage at `0x74` is truncated into the byte at `0x01`. Subsequent fresh selector reads need not observe that copied value if intervening dependencies change it.

### Replacement writes

Word destinations include displacements `0x14`, `0x24`, `0x34`, and `0x74`. These accesses do not establish object types or field meanings.

A repeated pattern uses one retained unsigned dependency result scaled by 16, 32, 64, and 128. For each scale:

- A byte marker precedes an initial word write at the scaled base plus `0x34`.
- Calls intervene.
- Another marker precedes replacement of that word with the high 32 bits of a later 64-bit result.

The initial payload is a signed dependency result shifted left by two.

The marker destination is retained and equals `0x01` in this represented prefix because its defining quantity was set to zero. The final replacement explicitly writes its marker to `0x01`. Repeated markers remain separate effects despite sharing a destination.

An earlier direct byte pair writes at a fourfold-scaled base plus `0x11` and an eightfold-scaled base plus `0x0d`. After calls, another direct write uses a masked-and-shifted destination, and the byte at the eightfold-scaled base plus `0x0d` is replaced. Its replacement payload masks an already fourfold-scaled unsigned quantity before shifting right. Moving the mask before scaling is not generally equivalent.

Another word receives a retained scaled payload and is later cleared after calls. Both writes are required effects.

### Store-before-read captures

Three captures immediately follow word stores, with no intervening dependency:

| Operation | Address or payload |
|---|---|
| Store address | Sixteen times the corresponding signed result, plus `0x14` |
| Store payload | Four times that result |
| Capture address | Four times that result, plus `0x14` |
| Capture width | Unsigned 32 bits |

When the scaling result is zero, both addresses are `0x14`. Under ordinary coherent memory, the capture obtains the zero just stored, not the previous contents.

The captures have distinct consumers:

- **Earlier capture:** Logical right shift by 22, followed by left shift by two, supplies a later word payload.
- **Primary capture:** Upper 16 bits supply dependency arguments. Logical right shift by eight, followed by multiplication by eight, supplies later address-like bases.
- **Secondary capture:** Logical right shift by eight supplies a later replacement at its original capture address, without rereading that word.

The primary capture follows propagation of the value captured from `0x3c`, but equality between those captures is not established. Address selection, aliasing, and dependency effects remain relevant. Its preceding store is later repeated using retained operands without refreshing the primary capture.

Other stores place a numeric base at its own displacement `0x14` or `0x24`; these do not establish ownership or linked structures.

### Conditional replacement and indirect accesses

A 64-bit dependency result controls one explicit conditional update. If any low-30-bit position is nonzero, a retained unsigned working value becomes zero. Otherwise it is preserved.

The high 32 bits independently become a dependency argument. A later dependency receives the retained working value logically shifted right by five. This condition does not bypass the surrounding memory effects or establish an error state.

A separate indirect sequence scales a retained byte selector by `0x200000`. At that base, the word at `0x24` is cleared before the word at `0x74` is read.

The captured word becomes another address-like base. After calls, its word at `0x24` is cleared, then its word at `0x74` is read for a dependency argument. Neither level has a represented validity or ownership check.

### Derived layout and ordered byte writes

A derived base preserves eleven low bits of a saved unsigned quantity and places them in bit positions 16 through 26. Three 32-bit reads occur in this order: displacement `0x08`, displacement `0x10`, then displacement `0x00`.

The word at `0x00` is interpreted as signed and multiplied by `0x400` to form a selector-source base. The word captured at `0x08` supplies two selector-mediated payloads: first its low byte, then the low byte after logical right shift by 22. Calls separate these writes, and each freshly reads the selector at the retained source base plus `0x01`.

A further pair contains two distinct, ordered effects:

1. A retained unsigned 32-bit quantity is logically shifted right by 27, producing a five-bit value from zero through 31. A **direct** byte write targets that value plus `0x03`, in the range `0x03` through `0x22`. Its payload comes from a byte-sized, plain-character dependency result shifted left by two after integer promotion.
2. The selector at the retained source base plus `0x01` is then freshly read. A selector-mediated byte write uses the same five-bit value as its payload.

No dependency invocation separates these writes. The direct write precedes the fresh selector read. If the direct destination aliases the selector-source byte, it can therefore change the following selected destination.

The dependency result is byte-sized, but its shift is not established as an eight-bit shift. A negative promoted character would make the represented signed left shift invalid. For a nonnegative character value, the multiplication by four is representable in 32 bits; narrowing the result back to plain-character storage remains subject to the unresolved character-conversion semantics. Unconditional modulo-byte behavior is not asserted.

The five-bit quantity originates in earlier signed shifts. Its extraction establishes a width bound, not that every value in that bound is reachable through a fully defined execution.

### Stack-input byte writes and selector lifetimes

The first unresolved stack-associated 32-bit input is read into retained scalar state before several intervening calls. Later:

- The byte at fixed location `0x01` is freshly read and retained as a selector.
- The saved stack input is interpreted as unsigned 32 bits and logically shifted right by 27.
- That five-bit payload is written at the retained selector plus `0x11`.

After further dependency calls, the second stack-associated 32-bit input supplies its low byte to another write. This write uses a **new read of `0x01`**, not the first retained selector.

The first retained selector remains independently live. A subsequent dependency receives, in order, that selector, twice it, that selector again, and four times it. Later, the same selector multiplied by 32 supplies a retained base. Since the selector is an unsigned byte, these scaled values are representable without overflow.

A different selector is subsequently captured from a derived source and retained across calls. It supplies several word updates:

- A dependency-selected fourfold-scaled address plus the base derived from the first retained selector.
- Four times the later selector plus `0x14`.
- Another dependency-selected fourfold-scaled address plus `0x14`.

These later captures do not refresh or replace the first stack-write selector’s earlier uses.

### Stack exposure and mapped dependency

A saved unsigned 32-bit value is written into stack-associated storage whose address is later exposed to dependencies twice. No local restoration precedes the second exposure; the first recipient may have changed the contents.

Address exposure does not establish ownership transfer, permission to retain the address, or validity beyond its lifetime.

F-de87e5a99b91 is visibly invoked once before the loop. Its three visible arguments are equal unsigned 32-bit values, each between zero and 120 inclusive in increments of eight. No return value is explicitly consumed.

### Later propagation

A low-32-bit dependency payload is written at a derived base plus `0x74`, then, after calls, to another fourfold-scaled base plus `0x74`. The associated high 32 bits separately contribute to dependency arguments.

Further writes propagate masked, logically shifted results into word destinations at `0x14`. Related byte replacements freshly read their selectors while retaining their payload-producing dependency results.

Fixed storage at `0x3c` is captured once into 32 bits and written to a computed word destination twice, with calls between writes. The second write does not reread `0x3c`.

An incompletely recovered signed dependency output supplies a payload multiplied by `0x1000000` and a destination component multiplied by `0x4000000`, with displacement `0x14`. Both multiplications require representable signed results. The payload is later propagated to another word destination.

Near loop entry, a direct byte write targets `0x1c` or `0x1d` according to the primary capture’s top bit. Its payload comes from a fourfold-scaled unsigned dependency result. This is not selector-mediated.

### Terminal loop

Preparation extracts five bits from an unsigned dependency result. One dependency receives twice that quantity; another supplies the initial carried 32-bit value.

Each represented iteration contains ten dependency invocations:

- The first receives the carried value and an unsigned second argument, initially zero.
- Between the fifth and sixth calls, a selector-mediated byte clear occurs.
- The sixth receives the fifth call’s signed result shifted left by two.
- The tenth call’s signed result determines the next carried value and second argument.

The clear uses a retained selector-source address but freshly reads its selector each iteration.

Defined signed shifting by 26 requires the tenth result to lie between zero and 31. In that domain, the next carried value is four times the result, and the next second argument is the result times `0x40000`, at most `0x7c0000`.

Under an additional wrapping-32-bit interpretation, the second argument instead depends on the low six bits and can reach `0xfc0000`. That conditional extension does not establish behavior outside the represented signed operations’ defined domain.

## Side effects

Established local effects include dependency invocations, byte and word accesses, unresolved-width fixed-storage accesses, and exposure of a stack-associated address.

Material ordering includes:

- Selector read before selected write.
- Source-word read before byte copy.
- Store before each alias-sensitive capture.
- Marker before associated word update.
- Direct derived-layout byte write before the following selector read.
- First stack-input write before calls and the second fresh-selector write.
- Indirect word clear before corresponding word read.
- Fresh selector observation on every loop iteration.

No local allocation, release, synchronization, file operation, or network operation is established. Dependencies may perform such operations. Atomicity, rollback, isolation, and thread safety are not established.

## Dependencies

| Opaque ID | Established relationship |
|---|---|
| F-U001 | Initial unresolved invocation; incoming state determines target; receives the second explicit argument |
| F-U002 | Documentation-local family of remaining computed-target invocations; not necessarily one function |
| F-U003 | Separate unresolved fixed-target invocation receiving two zeros and a signed result shifted left by two |
| F-de87e5a99b91 | One visible call with three equal unsigned arguments, zero through 120 in increments of eight |

Hidden inputs, target equivalences, mutation rights, ownership, result conventions, and failure behavior remain **documented_only**. A call without visible explicit arguments is not established to have no inputs.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes valid accesses, arithmetic, and execution of the relevant prefix. Local examples do not establish whole-path reachability.

1. **Forwarding:** Second argument `0x12345678` reaches F-U001 with that 32-bit pattern.

2. **Selector boundary:** Selectors `0xfe` and `0xff` select `0x10f` and `0x110`.

3. **Repeated copies:** Word observations `0x11223344` and `0xaabbccdd` produce byte payloads `0x44` and `0xdd`, subject to applicable character conversion.

4. **Immediate aliasing:** A zero scaling result makes a store and following capture both access `0x14`. Coherent ordinary memory yields captured zero.

5. **Secondary retention:** Scaling result one gives store address `0x24` and capture address `0x18`. Captured `0x89abcdef` later supplies replacement `0x0089abcd` at `0x18`, without rereading it.

6. **Derived direct write:** Five-bit value three selects direct destination `0x06`. A nonnegative character result five supplies shifted payload 20. If the following fresh selector is nine, the next write places payload three at `0x1a`.

7. **Stack selectors diverge:** Saved first stack input `0xa8000000` supplies payload 21. A fresh selector two places it at `0x13`. If calls change `0x01` to seven, second input `0x123456ab` supplies byte `0xab` at `0x18`. The retained first selector still supplies arguments 2, 4, 2, 8 and later base 64.

8. **Conditional replacement:** Any nonzero low-30-bit portion clears the working value; all-zero low 30 bits preserve it independently of the high half.

9. **Mapped call:** Extraction value fifteen produces three arguments of 120 to F-de87e5a99b91, without establishing its effects.

10. **Primary top bit:** Captures `0x7fffffff` and `0x80000000` select direct destinations `0x1c` and `0x1d`.

11. **Loop arithmetic:** Final signed result three yields next carried value 12 and second argument `0x000c0000`. Result 67 requires an additional wrapping interpretation; its represented shift by 26 is not defined signed arithmetic.

## Uncertainties

The following remain **documented_only**:

- Executable fidelity, removed control-flow regions, and incomplete instruction recovery.
- Actual calling convention, hidden entry state, and incomplete dependency outputs.
- Dependency identities, target equivalences, memory effects, and errors.
- Signed overflow, shifts, unsigned-to-signed conversions, plain-character signedness, and narrowing behavior.
- Whole-path feasibility of locally bounded extracted values.
- Fixed-storage widths, overlap, endianness, alignment, and integer-to-address mapping.
- Stack-input initialization and provenance.
- Ownership, retention, and lifetime of exposed storage.
- Concurrency, atomicity, application purpose, and success criteria.

## Evidence

**Established static evidence:** The supplied representation supports the explicit forwarding, typed access widths, ordered writes and captures, selector lifetimes, both stack-input-driven byte writes, derived-layout direct-write/selector-write pair, conditional update, indirect accesses, stack exposure, mapped call, and terminal loop described above.

**Limitations:** The representation reports invalid instruction data, removed control-flow regions, and overlapping global storage. Environmental inputs and some dependency outputs are incompletely declared.

**Inferred intent:** Compact-state manipulation is plausible but contributes no additional contractual requirements.

**Runtime evidence:** None. No runtime tests or executable observations have been performed.
