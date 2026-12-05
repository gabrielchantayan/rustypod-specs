<!-- Trusted provenance: F-84cdccd47ba2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-84cdccd47ba2

## Purpose

F-84cdccd47ba2 performs an extended sequence of indirect calls, 32-bit memory accesses, and byte publications through byte-selected destinations. It then enters a post-tested loop controlled by an unresolved overflow-related condition. Only if that loop exits does execution proceed to an unconditional processing loop.

No normal return is represented. Normally returning dependencies and successful memory accesses do not guarantee progress beyond the first loop: its continuation condition may remain asserted indefinitely.

No application-level purpose is established. The evidence does not support identifying this routine as an allocator, serializer, interpreter, collection operation, or device driver.

This contract distinguishes three evidence levels:

- **Established static evidence:** explicit accesses, argument expressions, data dependencies, and control-flow relationships in the supplied representation.
- **Inferred interpretation:** arithmetic evaluated as 32-bit machine-word operations, with low-order-bit retention.
- **documented_only:** unresolved calling conventions, dependency effects, memory semantics, condition provenance, and application meaning.

## Interface

### Explicit arguments

The represented interface has four 32-bit arguments and no explicit return value.

| Argument | Established direct use |
|---|---|
| First | No direct use in the represented body. |
| Second | No direct use in the represented body. |
| Third | Written to an incoming context at byte offset `0x24`; shifted left by two for the first indirect call. |
| Fourth | Shifted left by 25 for the first indirect call; written to a related context at `0x24`; used in later values and address calculations. |

The third and fourth arguments are represented as signed 32-bit quantities. Their arithmetic requires care: the machine-word interpretation below does not establish portable signed-overflow or signed-shift semantics.

The absence of direct references to the first two arguments does not establish that they are irrelevant to the executable calling convention or to dependencies.

### Additional execution inputs

The body also depends on:

- An incoming context address supplied outside the explicit argument list.
- An incoming link-related value used to derive the first call target.
- Secondary-register outputs associated with indirect calls.
- An overflow-related condition tested by the first loop.
- One global 32-bit word, read only after the first loop exits.
- Accessible memory and executable targets reached through computed values.

These are prerequisites for the represented operations, not optional arguments.

### Outputs and completion

Results consist of explicit memory mutations and dependency interactions. There is no represented success value, error value, or normal return path.

A dependency may trap, fail to return, or alter execution through mechanisms not described here. Successful completion of an individual call does not establish successful completion of the routine.

### Accessed layouts

Only the following field widths and address relationships are established:

| Storage relationship | Access |
|---|---|
| Context base plus `0x24` | 32-bit write |
| Context base plus `0x74` | 32-bit read |
| Computed word address, commonly ending in `+0x14` | 32-bit read or write |
| Computed selector base plus one | Unsigned 8-bit read |
| Zero-extended selector plus `0x11` | 8-bit write |
| Late-loop computed base plus `0x11`, then plus one | Two ordered 8-bit writes |

These accesses do not establish complete object layouts, allocation sizes, pointer types, ownership, or disjointness.

## Behavior

### Arithmetic and selector interpretation

Under the inferred 32-bit machine-word interpretation, additions, multiplications, and left shifts retain their low 32 bits. Right shifts of explicitly unsigned words insert zeros. Byte writes retain only the low eight bits.

Important consequences include:

- A left shift by 25 retains only the original low seven bits.
- A left shift by 29 retains only the original low three bits.
- Multiplication by four can produce zero from a nonzero input.
- Masking with `0x3fffffff` and shifting right by 20 yields up to ten bits; a subsequent byte store retains eight.
- Shifting an unsigned word right by 22 likewise yields up to ten bits before byte truncation.

These are conditional machine-word calculations, not guarantees about portable signed arithmetic, address wrapping, or alignment.

A **byte-selected publication** means an unsigned byte is read from the stated selector location, followed by a byte write to the selector value plus `0x11`. The destination is not relative to the selector’s storage address. Its numerical range is `0x11` through `0x110`.

Every fresh selector read matters. Intervening calls, earlier stores, or aliasing may change which destination a later access selects.

The ordering below describes explicit body operations and their placement around calls. It does not establish immediate external visibility or a particular memory model.

### Entry and context updates

The first explicit memory access writes the third argument to the incoming context at `+0x24`. The next explicit access reads that context’s `+0x74` word, capturing a related-context address.

The first indirect call receives the fourth argument shifted left by 25 and the third argument shifted left by two. Four further calls with no explicit arguments follow.

The fourth argument is then written to the captured related context at `+0x24`. Its `+0x74` word is read and passed to another indirect call.

The related-context address is captured before the first call. A dependency changing the incoming context’s `+0x74` field does not, by that change alone, replace the captured address. Dependencies may still modify memory at either context.

### Initial word publications

Successive call groups produce values used as both address factors and stored data. The principal explicit memory relationships occur in this order:

1. A two-word result supplies a lower word and an upper word. The upper word shifted left by 11 is written at sixteen times the lower word plus `0x14`. Four times the lower word is passed onward.
2. A later result selects a slot at four times that result plus `0x14`; the previously computed four-times value is stored there.
3. A secondary-register output multiplied by `0x1000` is written at that same output multiplied by `0x4000`, plus `0x14`. A word is then read at the stored value plus `0x14` and doubled.
4. A later secondary-register output selects another `0x4000`-scaled slot, which receives the fourth argument shifted left by 25.

Four later publication groups initially write four times a result into a slot at sixteen times that result plus `0x14`. After intervening calls, those respective retained slots are overwritten with:

- Four times the earlier doubled memory word.
- The corresponding result shifted left by four.
- The corresponding result shifted left by seven.
- The corresponding result shifted left by six.

Calls within these groups receive selected shifted values and, in several cases, a freshly read word from a four-times-result slot, doubled. One four-argument call receives the seven-bit-shifted value twice, a 29-bit-shifted lower word, and an upper result word shifted left by 12.

The address formulas do not establish a uniform array or disjoint slots. Distinct formulas may identify the same storage.

### Initial byte publications

A dependency result is multiplied by four. A selector read at the fourth argument multiplied by `0x02000000`, plus one, selects the destination receiving that product’s low byte.

After calls, a selector at the four-times-result value plus one selects a destination receiving the original result masked with `0x3fffffff`, shifted right by 20, and truncated to a byte.

A later result supplies both a four-times working value and a selector address scaled by `0x4000`. That selector is captured and its selected destination is cleared.

Another working value has already been explicitly set to zero and remains zero when multiplied by `0x400`. Consequently, the next selector is read at numerical address one. Its destination receives the low byte of the previously captured selector, masked with `0x7f` and shifted left by three.

After additional calls, address one is read again and its newly selected destination is cleared. The two reads need not return the same byte.

The newly captured selector multiplied by `0x02000000` supplies another selector base. Through fresh selector reads, the routine publishes the earlier four-times working value masked with `0x3fffff` and shifted right by 12, then later clears a selected destination.

### Fixed arithmetic and conditional state

Two fixed words, `0x441632c0` and `0x0882c658`, participate in the next phase. Their semantic meaning is unknown.

Under the 32-bit interpretation:

- The first word shifted left by 12 is `0x632c0000`.
- The first word shifted left by 16 is `0x32c00000`.
- The second word multiplied by `0x400` is `0x0b196000`.
- Sixteen times `0x32c00000` is `0x2c000000`.

A selector based on `0x0b196000` selects a destination receiving a masked, right-shifted extraction of the second fixed word.

A dependency result shifted left by two is then tested:

- If nonzero, that shifted result replaces a pending word, and an auxiliary word becomes the low 32 bits of `0x632c0000` shifted left by ten.
- If zero, the pending word remains `0x632c0000`, and the auxiliary word remains zero.

A fresh selector read at the fixed selector base selects a destination to clear. Calls follow, including calls using target offsets different from the predominant offset.

A selector at `0x2c000001` then selects a destination receiving the auxiliary word shifted right by 22 and truncated to a byte. Under the stated arithmetic, that byte is `0xc0` on the nonzero branch and zero on the zero branch.

A second condition tests four times another result:

- **Nonzero:** write that product into a sixteen-times-result slot; replace the pending word with the product; make branch-local calls; write the product into a later four-times-result slot; obtain a two-word result.
- **Zero:** omit those writes and branch-local calls; retain the pending word; supply two zero words to the common continuation.

The common continuation’s next call target also depends on which branch executed. Equal continuation arguments therefore do not establish equal call behavior.

### Later context and word updates

A subsequent result shifted left by 29 is retained. The routine writes zero, under the 32-bit interpretation, to `0x2c000000 + 0x24`, then reads the word at that base plus `0x74`.

After intervening calls, the pending word is written to the captured related context at `+0x24`. That context’s `+0x74` field is then read for another call.

Further explicit word activity includes:

- Two writes of the same retained 29-bit-shifted value to the same sixteen-times-result slot, separated by calls.
- Four-times-result values written into sixteen-times-result slots.
- A result shifted left by 30 written at sixty-four times that result plus `0x14`.
- A four-times-result value written at its own value plus `0x14`.
- A word read from a four-times-result slot.
- A later word read at the first read word shifted right by 22, plus `0x14`.

The final read word’s low byte is published through a selector associated with a retained sixteen-times-result base. Its unsigned right-shift-by-22 value becomes the first loop’s initial publication value.

The repeated identical stores remain separate represented operations. Intervening calls and potentially observable storage prevent assuming redundancy.

### Overflow-controlled first loop

This loop is post-tested: its body executes once before its first continuation decision, provided execution reaches it.

Each iteration:

- Makes calls and obtains a result.
- Reads and captures a selector at the retained base plus one.
- Publishes the current byte value through that selector.
- Makes further calls and rereads the selector location to clear the newly selected destination.
- Passes the earlier captured selector to a dependency.
- Makes further calls and performs another fresh selector read and selected-destination clear.
- Obtains another result and shifts it left by two.
- Sets a working word and the next iteration’s publication value to zero.

Thus only the first iteration can publish the initially prepared nonzero value; later iterations publish zero through their first selected write.

Continuation depends on the unresolved overflow-related condition. No iteration bound or eventual exit is established.

If the loop exits, the selector captured near the beginning of its final iteration—not necessarily either later selector read—selects a word slot at selector times `0x1000`, plus `0x14`. The final shifted result is stored there. The global word is then read before the subsequent calls.

### Unconditional processing loop

After the first loop exits, additional calls prepare the second loop. This loop has no represented exit.

Each iteration begins by writing a pending word at a retained destination plus `0x14`, then reading a word at the traversal value shifted right by 22, plus `0x14`.

Its recurring phases include:

- Obtaining two-word results, scaling lower words by four, and passing upper words to calls.
- Publishing high-bit extractions through fresh selectors and clearing selected destinations after calls.
- Writing result-derived links through `0x1000`-scaled and four-times-result word slots.
- Replacing traversal state with shifted dependency results rather than simply following a chain rooted in the initial global value.
- Clearing selector-selected bytes at several distinct computed bases, including repeated reads from one retained base.
- Writing further links and self-derived four-times values into sixteen-times-result slots.

Later, a result multiplied by `0x40000000` supplies a direct byte-field base. Zero is written first at that base plus `0x11`, then at that base plus one. After calls, the same ordered pair is repeated. These are direct field writes, not selector-derived writes.

The tail then writes a retained result shifted left by 31 into a sixteen-times-result slot. This value is not established as always zero. A word is read through a different result masked with `0x3fffffff`, shifted right by 20, and offset by `0x14`.

After calls, another result-selected word slot is explicitly cleared. A subsequent result supplies a low-byte publication of its four-times value, followed—after more calls and a fresh selector read—by its masked high-bit extraction.

At the iteration boundary:

- The traversal value is explicitly zero.
- A shifted dependency result becomes the next pending word.
- The most recently captured selector supplies the next retained destination.
- A separately prepared four-times result remains a call argument for the next iteration.

Consequently, subsequent iteration-entry traversal reads use numerical address `0x14` under the stated arithmetic. The first iteration instead uses the global-derived traversal value.

## Side effects

The representation explicitly contains ordered 32-bit and 8-bit stores, with reads and calls interleaved as described. It does not establish when those stores become externally visible, their atomicity, or the storage’s observation semantics.

Repeated stores must not be assumed redundant merely because their addresses and values match. An intervening dependency may inspect or modify storage; the storage itself may make separate writes observable.

Aliasing can affect later behavior. A selected-byte write may overlap another selector, a word field, or another accessed location. No alias restrictions are established.

The visible body reads one global word and contains no explicit write to that global. Dependencies are not assumed to preserve it or any other global state.

No explicit allocation, release, ownership transfer, reference-count update, or cleanup operation is established. Address-like arguments do not establish that a dependency acquires or releases memory.

No null, bounds, alignment, or argument-validation checks are represented. No recoverable error result is provided. Safe execution requires every reached access and call target to be valid under the actual environment. Low numerical addresses, including one and `0x14`, must not be silently reinterpreted as conventional object-relative accesses.

## Dependencies

The supplied map assigns only F-84cdccd47ba2. No opaque IDs are supplied for individual indirect callees; their identities remain **documented_only unresolved**.

The represented call interfaces include:

- Zero through four explicit 32-bit arguments.
- Single-word results.
- Two-word results represented together.
- Secondary-register outputs used independently of ordinary return expressions.
- Targets derived from incoming execution state or site-dependent values and offsets.

Two-word results are not proven to represent numerical 64-bit quantities rather than paired register outputs.

Calls without explicit arguments are not proven pure. No dependency is assumed to preserve globals, memory, processor conditions, or ownership. Those contracts require evidence not supplied here.

## Acceptance examples

These are conditional examples, not executed tests.

1. **Entry ordering.** With accessible context storage, the third-argument store precedes the related-context read and first call. The fourth-argument store follows that call and four additional calls.

2. **Scaled-zero conditions.** Under 32-bit arithmetic, a result of `0x40000000` multiplied by four becomes zero. Either condition testing that scaled value takes its zero branch despite the original result being nonzero.

3. **Byte truncation.** If a masked extraction produces `0x3ff`, the destination receives one byte, `0xff`; no adjacent byte is written by that publication.

4. **Selector changes.** If successive selector reads return 7 and 9, an earlier publication targets `0x18` and a later clear targets `0x1a`. Clearing the earlier destination is not guaranteed.

5. **Conditional omission.** On the second condition’s zero branch, its two word writes and branch-local calls are absent. The continuation receives two zero words but uses the zero-branch call target.

6. **First-loop exit.** If the overflow-related condition is clear at the first decision, one complete iteration has occurred before the exit word store and global read.

7. **First-loop persistence.** If that condition remains asserted, the first loop may continue indefinitely even when every dependency returns and every memory access completes. The global read and unconditional loop need never be reached.

8. **No normal return.** No normal return is represented. If the first loop exits and all subsequent calls and accesses complete normally, execution remains in the unconditional loop rather than returning success.

9. **Distinct repeated stores.** A dependency inspecting a slot between identical stores may distinguish both operations. Their presence does not establish immediate external visibility.

10. **Late-loop traversal.** After one complete unconditional-loop iteration, the next entry traversal read uses `0x14` under 32-bit arithmetic, because the traversal value was reset to zero.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid caller scenarios.
- Complete calling convention and incoming execution-state requirements.
- Indirect-callee identities and contracts.
- Overflow-condition provenance, stability, and first-loop termination.
- Exact signed arithmetic and address-overflow semantics.
- Alignment, endianness, atomicity, memory ordering, and external visibility.
- Whether low addresses identify accessible memory, special storage, or invalid locations.
- Object bounds, ownership, alias restrictions, and concurrency requirements.
- Dependency effects on globals, memory, conditions, and execution.
- Completeness implications of annotations concerning an unreachable region and overlapping global symbols.
- Whether unusual fixed arithmetic represents intended executable behavior or limitations of the supplied representation.

These gaps prevent stronger safety, termination, or application-function claims.

## Evidence

Evidence consists solely of the supplied static representation and the mapping identifying F-84cdccd47ba2. Embedded comments, the prior draft, and reviewer feedback are not independent proof of behavior.

Static evidence supports the explicit access widths, entry ordering, indirect calls, conditional regions, post-tested overflow-controlled loop, conditional global read, and final unconditional loop.

The distinction between possible indefinite execution in the first loop and unconditional repetition after its exit follows from the represented control flow. The distinction between ordered represented stores and unknown external visibility follows from the absence of an established memory model or storage contract.

Arithmetic simplifications are conditional on the stated 32-bit machine-word interpretation. No implementation access, dependency inspection, runtime execution, smoke run, or tests have been performed.
