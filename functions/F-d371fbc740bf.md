<!-- Trusted provenance: F-d371fbc740bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d371fbc740bf

## Purpose

F-d371fbc740bf performs an ordered sequence of indirect calls, global accesses, and direct memory updates, then enters an unconditional loop containing further calls and byte writes. The supplied representation shows no normal return.

Initialization or reset is **inferred intent**, supported by repeated zero writes but not established as an API meaning. No device identity, successful completion condition, or recovery protocol is established.

This contract distinguishes:

- **Established static evidence:** accesses, calculations, sequencing, and control flow explicitly represented in the supplied material.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved properties, including dependency contracts, memory validity, and some global layouts.

Every later effect is conditional on preceding calls returning and preceding accesses succeeding. Earlier effects are not rolled back if execution stops.

## Interface

### Explicit and hidden inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the supplied body. |
| Second argument | 32 bits | No explicit consumption in the supplied body. |
| Third argument | 32-bit address | Direct halfword destination; numeric operand for scaled destinations and call arguments. |
| Fourth argument | 16 bits | Repeated halfword-store value. |

The third argument is presented as addressing signed 16-bit storage, but its use does not establish an ordinary array interface. Multiplying its numeric address is not equivalent to indexing relative to that address. No length or accessible extent is supplied.

Additional effective inputs include an incoming 32-bit machine value, an incoming signed 16-bit machine value, an incoming link/control value used to derive the first call target, globals, dependency outputs, and dynamically addressed memory.

The first two arguments’ apparent non-use does not establish irrelevance to dependencies under an unknown machine calling convention.

### Outputs, ownership, and preconditions

No explicit return value, success indication, error code, or completion notification is represented. Observable outputs are direct writes, global updates, calls, and dependency effects.

No allocation, release, or ownership transfer is identified. Dependencies receiving addresses are not assumed to borrow, retain, modify, or release the associated storage.

Successful passage through a stage requires executable indirect targets and valid memory for each reached access, at its represented width and required alignment. Hidden inputs and consumed dependency outputs must be meaningful in the execution environment. The routine does not validate these conditions. Numeric address zero is explicitly accessed; a non-null third argument is insufficient for safety.

## Behavior

### Widths, arithmetic, and notation

Direct accesses are 8, 16, or 32 bits where explicitly typed. Byte and halfword stores retain the low 8 or 16 bits respectively, without saturation.

Several dependency results are represented as 64-bit quantities whose low and high 32-bit halves are consumed separately. Whether these are true 64-bit returns or ABI-specific multiple outputs is **documented_only**.

Most calculations are 32-bit. Unsigned masks and right shifts retain their bitwise meaning:

- `0x00FFFFFF` selects 24 low bits.
- Masking with `0x3FFFFFFF` and shifting right by 20 selects bits 20–29.
- An unsigned 32-bit value shifted right by 18 lies between zero and `0x3FFF`.

Signed left shifts and multiplications can exceed signed 32-bit range. Their portable overflow semantics and target address wrapping remain **documented_only**. Any modular simplification below is explicitly conditional on a 32-bit bit-vector interpretation.

For readability, globals receive semantic labels:

- **Initial-address global:** explicitly read as 32 bits in the opening global-derived stage.
- **Reset-marker global:** repeatedly assigned zero.
- **Secondary global:** assigned zero twice and read at three later points.
- **Reset-associated global:** independently observed for byte destinations and address derivation.
- **Supervisor-marker global:** assigned an extracted dependency result.

These labels neither identify hardware nor establish disjoint storage. Reported symbol overlap means writes through one designation or derived address may affect another.

### Opening calls and halfword writes

Four indirect calls precede the first direct store. The first receives twice the numeric third-argument address and the hidden 32-bit input shifted left by four. A call with no displayed arguments follows. The third receives twice the third-argument address in both displayed positions; another call with no displayed arguments follows.

Let \(P\) denote the numeric third-argument address. If these calls return, eighteen ordered halfword writes follow:

| Write positions | Destinations and values |
|---|---|
| 1–2 | At \(2P\), the fourth argument; at \(P\), the low halfword of the hidden signed 16-bit input shifted left by five. |
| 3–4 | At \(128P\), the fourth argument; at \(64P\), the same hidden-input-derived halfword. |
| 5–10 | Three pairs: fourth argument at \(128P\), then low halfword of \(P\) shifted left by seven at \(64P\). |
| 11–18 | Four pairs: zero at \(128P\), then that address-derived halfword at \(64P\). |

No original halfword at \(P\) is explicitly read. Repeated writes remain separate represented operations, even when destinations alias or values match.

### Three initial global observations

The initial-address global is read **three times before the first global-derived store**. These are distinct observations, not one captured snapshot.

| Observation order | Use |
|---:|---|
| First | Retained for the final four destinations. |
| Second | Retained for the second destination. |
| Third | Supplies the first destination. |

Calling the observed values \(A\), \(B\), and \(C\) in read order, six zero halfword stores occur at:

\[
64C,\quad 32B,\quad 1{,}048{,}576A,\quad 524{,}288A,\quad
1{,}048{,}576A,\quad 524{,}288A.
\]

No call or direct write is represented between those three reads, but the unknown memory environment does not establish equal observations. The reset-marker global is assigned zero after the six stores.

### Call-driven halfword stages

A four-call staging group follows, then another reset-marker zero assignment. An eight-call group follows that assignment, then a third reset-marker zero assignment. Displayed arguments include zeros, prior results, shifted results, and separated result halves.

The next extended region derives six successive halfword bases from dependency-result components shifted left by 16. For a base \(B\), an important secondary destination is:

\[
B + ((B \mathbin{\&} \texttt{0x00FFFFFF}) \gg 14).
\]

The first two base stages each perform four halfword stores. The first stage writes zero at \(2B\), zero at the masked-offset destination, the low halfword of \(B\) shifted left by two at \(2B\), and the low halfword of \(B\) shifted left by eight at \(B\). The second stage has the same destination order; its masked-offset value is retained from the preceding stage, and its two doubled-base writes are zero.

The remaining four base stages each write at \(2B\) and the masked-offset destination, then make two calls before writing at \(256B\) plus a newly obtained result and at \(256B\) itself. Their masked-offset values carry forward earlier truncated shifted-base values. One adjusted-destination value is formed from bits 20–29 of a base, shifted left by 15 and truncated to 16 bits; only the field’s least significant bit survives, producing zero or `0x8000`. The other three adjusted-destination values are explicitly zero.

Under a 32-bit bit-vector interpretation, these bases have sixteen low zero bits. Their low-halfword projections, including further left shifts by eight or ten, are zero. This does not erase the represented accesses or intervening calls.

After the sixth stage, additional halfword writes use:

- A compressed base formed by masking that sixth base to 24 bits and shifting right by eight.
- The sixth base and its doubled address.
- The sixth base shifted right by 16, then multiplied by `0x800000` or `0x400000`.

The compressed doubled destination and two later doubled-base writes receive the low halfword of the most recent adjusted-address call result. Associated base writes receive truncated shifted values or zero. Four final zero writes alternate the two large scaled destinations. The reset-marker global is then assigned zero.

### Explicit zero-address and returned-address clearing

A subsequent fourteen-call sequence uses explicitly zero-valued arithmetic inputs. If it completes, twelve consecutive halfword stores write zero to destinations that all evaluate to numeric address zero. There is no validity guard. A further reset-marker zero assignment follows only if execution continues.

A later four-call sequence obtains an address and clears a halfword at twice that address, then at the address itself.

Four additional two-call groups obtain address-like machine outputs. The first three groups each clear two ordered doubled-address/base-address pairs; the fourth clears one pair. These outputs are not all represented as ordinary returns, so their ABI remains unresolved.

The secondary global is then assigned an expression established as zero. This begins the long byte-and-word update region.

### Byte-selected writes and word updates

An unsigned selector-byte load is frequently followed by a byte write at the selector value plus `0x11`. Such a destination lies between numeric addresses `0x11` and `0x110`, inclusive. It is not relative to the selector’s storage address and is not a pointer-sized value loaded from memory.

The region repeatedly alternates calls with:

- Selected byte writes of zero, shifted-result low bytes, loaded-word low bytes, and extracted fields.
- Word stores at scaled destinations plus `0x14`.
- Word loads later used as values, addresses, or call arguments.
- Direct byte writes at derived bases plus `1`, `0x11`, or `0x1C`.

Early in this region, a word is cleared at four times a returned value plus `0x14`. Subsequent selected-byte copy/clear sequences use selectors addressed through multiples including two, four, `0x400`, and `0x800`. Several source-word locations advance through derived values increased by eight. These patterns do not establish a single contiguous record layout.

Calls frequently separate a selected write from its later clear. The selector is reloaded at the represented later point; the clear need not target the earlier destination.

Where a compound assignment contains both a source-word load and selector-byte load, their internal read order is not established. Both precede the resulting store. Explicitly separate observations and statements retain their represented order.

### Ordered global observations and capture boundaries

The following sequence specifies the known global observations in the middle and late regions. Captured values remain the routine’s retained operands; they do not imply that dependency calls preserve their source storage.

**First reset-associated observation.** After numerous selected-byte copy/clear sequences, the reset-associated global is read and converted to a 32-bit unsigned value. Zero is written at that value plus `0x11`, without a separate selector-byte load. The captured value subsequently supplies call arguments across intervening calls and the address for a selector load at twice the captured value plus one. That selector determines another zero byte destination.

**First secondary observation.** Later, a word derived from a masked 10-bit dependency-result field shifted left by five is stored at four times another result component plus `0x14`. The secondary global is then read. Its observed value is retained across seven calls before being shifted left by five and stored as a 32-bit word at four times a subsequently returned value plus `0x14`. Its earlier zero assignment does not establish that this read returns zero.

**First two observations at numeric address `0x44`.** Still later, a retained word-address base is dereferenced and the loaded word is shifted left by ten. A byte value of eight is written at that retained base plus `0x11`. The word at numeric address `0x44` is then read for a call’s second displayed argument.

After that call and four further calls, five is written at the same retained base plus `0x11`. Numeric address `0x44` is read again for a different call’s second displayed argument. This is a new word observation, not reuse of the earlier one. Further calls and updates follow.

**Second secondary zero assignment and observation.** After additional word-copy and selected-byte sequences, the secondary global is explicitly assigned zero again. Five calls follow, then a direct zero word store at four times a returned value plus `0x14`. Only after that store is the secondary global read again. Neither the intervening calls nor the direct store are assumed unable to alter it.

That second observed value is retained across five more calls. The reset-associated global is then read afresh to supply the direct byte destination at its value plus `0x11`; the byte written is the retained secondary value’s low byte. The same secondary capture also contributes shifted call arguments.

**Third reset-associated observation and retained word-load base.** After further calls, the reset-associated global is read again and converted to 32 bits. A byte derived from the second secondary capture shifted right by 22 is written at this newly observed value plus `0x11`.

The new reset-associated capture is retained across five calls. A 32-bit word is then loaded at 64 times that capture. The loaded word is stored at four times its own numeric value plus `0x14`.

**Third secondary observation.** After that direct word store, the secondary global is read afresh. Its value, multiplied by `0x2000000`, becomes a retained destination base. Five calls intervene before the previously loaded word is stored at that base plus `0x14`. This observation must not be merged with either earlier secondary read.

**Third observation at numeric address `0x44`.** Following further selected-byte updates, the word at numeric address `0x44` is read again, now as the source of a word store at eight times a new dependency result plus `0x14`. This is separate from both earlier call-argument observations.

A subsequent word store reads a source at `0x44` plus a retained 10-bit field derived from that dependency result. That derived-address load is another observation; it is not necessarily a read at numeric `0x44`.

### Supervisor-marker update and final staging

A later unsigned dependency result is shifted right by 18 and assigned to the supervisor-marker global. The assigned value lies in zero through `0x3FFF`. It supplies subsequent call arguments, including an unsigned right shift by 19, which is zero.

Another result is later shifted right by 18 without a second explicit assignment to that global. A previously loaded selector value is stored as a word through an address-like machine output. Further call-separated word stores write zeros or scaled dependency results at derived destinations plus `0x14`.

No processor privilege transition or reset operation is established by the global labels.

### Terminal loop

Before loop entry, a dependency result is shifted left by two. An unsigned selector byte is read at numeric address one, and the shifted result’s low byte is written at the selector plus `0x11`.

Each iteration contains two five-call groups. The first begins with a retained shifted result and the current selector shifted left by 18. After that group, address one is read again, and a byte is written at the freshly selected destination. The second group begins with its predecessor’s result shifted left by two. Its final result, shifted left by two, becomes the next iteration’s carried argument.

The first loop-body byte value is bits 22–29 of the shifted result captured before loop entry. At the end of that iteration, the retained source for this byte value becomes zero. All later loop-body byte writes therefore store zero, while their destinations continue to depend on fresh reads at address one.

No exit condition or normal return is represented.

## Side effects

Direct effects include byte, halfword, and word accesses; five early reset-marker zero assignments; two secondary-global zero assignments; distinct global reloads; and one result-derived supervisor-marker assignment.

Indirect effects are unbounded by the supplied evidence. Dependencies may alter globals, selectors, addressed storage, ownership state, or control flow.

Access failure or dependency nontermination can stop progress at any stage. No graceful failure return, exception translation, skip, retry, or rollback is represented.

Atomicity, reentrancy, thread safety, interrupt safety, and hardware memory-ordering guarantees are **documented_only**. Repeated equal stores may be observable in an unknown memory environment.

## Dependencies

Only F-d371fbc740bf has a supplied resolved opaque function identity.

| Opaque dependency reference | Covered occurrences |
|---|---|
| D-01 | Four opening indirect calls. |
| D-02 | Staging, halfword clearing, and middle/late update calls. |
| D-03 | Terminal-loop calls. |

These references group unresolved occurrences; they do not assert three distinct runtime functions. Repeated target shapes do not establish common identity.

Target contracts, calling conventions, additional machine outputs, termination, memory effects, and ownership effects remain **documented_only**. No dependency is assumed to preserve globals or memory.

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Opening values.** With third-argument address `0x100`, fourth argument `0xBEEF`, and hidden signed input three, the first two stores write `0xBEEF` at `0x200` and `0x0060` at `0x100`. The address-derived paired value is `0x8000`, written at `0x4000`.

2. **Different opening global observations.** If the three initial-address reads return one, two, and three respectively, the six destinations are `0xC0`, `0x40`, `0x100000`, `0x80000`, `0x100000`, and `0x80000`. A single-snapshot implementation would not satisfy this trace.

3. **Secondary capture survives source changes.** If the first secondary read observes three, and a later call changes its source storage to seven, the retained shifted word value is still `0x60`, provided execution reaches that store.

4. **Zero assignment does not determine reload.** If calls after the second secondary zero assignment change that storage to five, and the subsequent direct word store does not alter it, the following read observes five. Its low byte and shifted derivatives govern the ensuing operations.

5. **Reset-associated capture and reload differ.** If the second and third reset-associated observations return two and seven, their direct byte destinations are `0x13` and `0x18`. The later retained-base word load uses address `0x1C0`, even if a subsequent call changes the global.

6. **Three independent `0x44` reads.** If its first two word observations return `0x11` and `0x22`, the two call sites receive those respective values. If the later observation returns `0x33`, that value supplies the later word store.

7. **Selector reload.** A selector of `0xFF` produces destination `0x110`. If an intervening call changes a selector from two to seven before its reload, the later destination is `0x18`, not `0x13`.

8. **Failure and continued looping.** An unwritable zero address may fault at a reached zero-address store. If execution instead reaches a second terminal iteration, its selected byte write stores zero, using a fresh selector.

## Uncertainties

The following remain **documented_only**:

- Authentic function boundaries and completeness of represented control flow.
- Exact dependency identities, ABI, and hidden inputs or outputs.
- Signed-overflow behavior, address wrapping, endianness, and alignment requirements.
- Global access widths where not explicitly typed, overlap, and memory-map validity.
- Instruction-level read order within compound expressions.
- Dependency ownership and lifetime effects.
- Hardware meanings of globals and whether real execution reaches the terminal loop.

Reports of removed unreachable regions and overlapping symbols limit completeness and layout confidence. They do not establish omitted behavior or justify merging distinct reads.

## Evidence

This contract is based solely on the supplied static representation. Established evidence includes explicit access widths, ordered stores, three initial global observations, middle and late capture/reload boundaries, three separate word observations at numeric `0x44`, indirect calls, result-half extraction, masks, shifts, and the unconditional terminal loop.

The prior draft and feedback are not independent behavioral authority. Initialization and hardware interpretations remain inferred, not requirements. No tools, runtime execution, dependency resolution, or tests have been performed.
