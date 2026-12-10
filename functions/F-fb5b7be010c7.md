<!-- Trusted provenance: F-fb5b7be010c7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fb5b7be010c7

## Purpose

F-fb5b7be010c7 performs an ordered chain of indirect dependency invocations, then modifies fixed-address and calculated-address storage using mixed-width accesses, and finally invokes an unresolved target with four arguments.

The supplied static representation establishes call ordering, arithmetic transformations, memory-access widths, and several retained-value dependencies. It does not establish an application-level purpose. Character-like constants do not establish text output, and address-linked writes do not establish a particular data structure.

This contract distinguishes:

- **Established static evidence:** behavior directly supported by the supplied representation, conditional on its accuracy.
- **Inferred intent:** plausible interpretations that are not acceptance requirements.
- **documented_only:** behavior not resolved by the available evidence.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the represented body. |
| Second argument | 32 bits | No explicit consumption in the represented body. |
| Third argument | Unsigned 32 bits | Supplies masked and shifted operands to preparation dependencies. |

The absence of explicit uses of the first two arguments does not prove that unknown dependencies cannot observe incoming machine state. Actual dependency signatures and calling conventions remain unresolved.

The third argument is not established as a pointer, length, index, or application object.

### Implicit inputs

Execution additionally depends on entry control state, ordinary and auxiliary dependency results, fixed-address storage, memory reached through calculated addresses, and the final indirect target.

The explicit arguments therefore do not independently determine the operation’s observable effects.

### Outputs and completion

No explicit return value is represented. Observable outputs include dependency invocations, memory accesses, memory mutations, and a final indirect invocation.

The final invocation receives four represented words, in order:

1. The constant 0x72.
2. A saved 32-bit value loaded at relative offset 0x64 during the final update phase.
3. A saved 32-bit value loaded earlier at relative offset 0x14.
4. A later 32-bit value loaded at relative offset 0x74.

These are retained values. They need not equal the contents of their source locations at dispatch time, because intervening writes may overlap those locations.

A return after the final invocation is represented. Whether the actual target returns, transfers control elsewhere, or follows another convention is documented_only.

### Preconditions and ownership

Successful completion requires compatible indirect targets and accessible storage for every represented access, including low-address accesses and dereferences through loaded words.

No explicit null check, bounds check, alignment repair, validation error, or error result is represented.

No ownership transfer is established. The body identifies no explicit allocation or release operation, but unknown dependencies may allocate, release, retain, or modify memory. Their invocation establishes neither memory ownership nor preservation of global state or lifetimes.

## Behavior

### Preparation dependencies

An extensive, ordered chain of indirect invocations precedes the explicit memory-update suffix. No input-dependent branch or loop is represented as controlling this chain.

Invocation sites have zero to four represented explicit arguments. Operands include constants, the third input, ordinary results, auxiliary result state, and values retained across intervening calls.

Early transformations include:

- Selecting the low 22 bits of the third input and shifting them left by eight.
- Logically shifting the full unsigned input right by two.
- Logically shifting the full unsigned input right by three.
- Shifting a prior dependency result left by 15.

The low-22-bit transformation occurs more than once. It does not imply that higher input bits are irrelevant: the full-input right shifts retain information from those bits.

Later argument construction uses masks, shifts, retained intermediates, and extraction of low and high words from 64-bit results. Explicit masks include widths of 11, 12, 13, 16, 17, 18, 19, 20, 21, 22, and 24 bits.

Some 64-bit results are logically shifted right by 34, 36, or 44 before narrowing. These operations select upper portions of the wide result; retaining only the low 32 bits first would change their meaning.

Calls whose ordinary results appear unused remain potentially observable. Removing, combining, or reordering them would require dependency-effect information not supplied here.

A complete site-by-site preparation-call contract remains documented_only. The dependency grouping below does not imply that grouped sites share a target.

### Widths and arithmetic

Ordinary words, loaded address-like values, and address components are represented as 32 bits. Wide dependency results are represented as 64 bits. Explicit memory accesses are 8, 16, or 32 bits.

For represented unsigned operations:

- Right shifts introduce zeros.
- Masks select bits at their represented stage.
- Byte narrowing retains the low eight bits.
- Unsigned byte loads widen without sign extension.
- A 64-bit result’s high word comprises bits 32–63.

Address construction includes scaling by two, four, eight, 256, and 2²⁵. Under a 32-bit bit-vector model, each intermediate narrowing or left shift loses bits at that stage; repeated shifts must not automatically be replaced by an unbounded arithmetic expression.

Some operands are represented as signed. Signed overflow, signed left shifts, and integer-to-address conversion are not fully resolved. Modular arithmetic is therefore an explicit condition of relevant examples, not an unconditional interpretation of every expression.

A late right shift uses the low eight bits of a calculated address-like value as its count and a represented signed word as its operand. Negative-operand behavior and counts of 32 or greater remain documented_only. No modulo-32 reduction of the count is assumed.

### Initial memory mutation

The suffix retains several independent preparation-derived values:

- A result shifted left by 25 as one base.
- Another result multiplied by 2²⁵ as a separate base.
- A small field formed by left-shifting a result by eight, masking with 0x7fff, and logically shifting right by six.
- The high and low words of the final wide preparation result.

Under 32-bit bit-vector semantics, the small field is a multiple of four from 0 through 508. Its doubled base is a multiple of eight from 0 through 1016.

The first word store uses the final wide result’s high word plus 0x14 as its destination. A byte store at another base plus 0x09 follows. A word store through the final result’s low word scaled by 256, at relative offset 0x54, separates that byte store from a second byte store to the same offset-0x09 destination. The two byte stores have different value origins and remain distinct events.

The subsequent clear/read interval has the following established ordering:

- A 32-bit zero is stored at the separately scaled base plus 0x14.
- A byte is read from that same base plus 0x05.
- A 32-bit zero is stored through the small doubled base plus 0x14.
- The loaded byte is zero-extended and stored as a word at the original base plus 0x34.
- The word at the original base plus 0x14 is read.

**There is no intervening byte store in this interval.** Under ordinary memory, successful accesses, no external mutation, and the conditional 32-bit bit-vector address model, the word read returns zero:

- The other word clear cannot introduce nonzero bits, even if it overlaps the original cleared word.
- The word store at the original base plus 0x34 does not overlap the word at that base plus 0x14. Their starting addresses differ by 0x20, including under modular address arithmetic.
- The intervening byte read does not mutate ordinary memory.

Ordinary-memory aliasing in this interval therefore does not justify a nonzero result.

The actual word read remains a represented access. Unknown device-memory behavior, read side effects, or external mutation can prevent replacing that access with a constant outside the stated ordinary-memory conditions.

After the read, another clear through the small doubled base and two identical byte stores at that base plus 0x15 occur. Those byte stores are after, not before, the word read.

### Address-linked state changes

The next phase interleaves fixed-address accesses, calculated-address accesses, and dereferences through loaded words.

| Access width | Represented relative offsets |
|---|---|
| 8 bits | 0x01, 0x05, 0x08, 0x09, 0x0d, 0x10, 0x11, 0x15, 0x19 |
| 32 bits | 0x04, 0x10, 0x14, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, 0x74 |

These offsets do not establish one shared object layout.

A byte read from fixed address 0x05 is zero-extended and used as a base. A byte write to fixed address 0x01 follows before subsequent calculated-address writes. A word at the byte-derived base plus 0x54 is retained before being overwritten.

Words loaded at relative offset 0x74 supply further address bases. Other chains begin with an unsigned byte read at relative offset 0x05 and continue with a word read at the byte value plus 0x74. A byte value of 0xff contributes 255, not −1.

This phase includes:

- A doubled saved word written to fixed 32-bit storage at 0x54.
- A narrowed calculated value written to fixed byte storage at 0x15.
- Self-address-like word stores at relative offsets 0x14, 0x24, and 0x54.
- Publication of doubled, fourfold, and eightfold values.
- Repeated word and byte stores.
- A word load at relative offset 0x04 that supplies another base.
- Further reads and mutations through words loaded at relative offset 0x64.

No general non-aliasing guarantee exists. Repeated reads cannot be merged merely because their address expressions appear identical. Intervening overlapping writes must be considered. This general caution does not alter the zero-result conclusion for the specifically bounded initial clear/read interval under ordinary-memory conditions.

### Constant writes and retained publication base

A later phase stores 0x3a with three different widths: an 8-bit store through a fourfold derived base, a 16-bit store through an eightfold derived base, and a 32-bit store at relative offset 0x20 from the fourfold base.

These accesses do not establish a contiguous string or a terminator.

Another calculated word destination at relative offset 0x20 receives, successively, 0x20, 0x2f, a zero-extended byte read from the same base plus 0x04, and 0x20 again. The byte read occurs after the second word write and before the third.

The operation then **loads a 32-bit publication base from fixed address 0x087fbbbc before storing the 32-bit value 0x20 to fixed address 0x60**. The loaded base is retained.

This ordering applies independently of whether ordinary RAM would make the two fixed locations interact. Reversing the accesses, postponing the load, or reloading the base during publication is not supported.

A finite run of publication groups follows. Within each group, four stores occur in this order:

| Position | Width | Destination and value |
|---|---:|---|
| First | 32 bits | An eightfold scaled base plus 0x54 receives a retained fourfold value. |
| Second | 8 bits | The retained publication base plus 0x19 receives the low byte of another calculated base. |
| Third | 8 bits | That calculated base plus 0x11 receives the low byte of the publication base. |
| Fourth | 32 bits | The publication base plus 0x34 receives an eightfold scaled value. |

The initial group uses different origins for the first store’s destination and the fourth store’s value than subsequent groups. Subsequent groups repeat their represented destinations and retained values.

No refresh from 0x087fbbbc is represented during this run. An overlapping write to that storage does not, by itself, change the retained base.

This contract does not independently enumerate the publication-group count; exact multiplicity remains documented_only here. The run is finite, and distinct represented stores must not be collapsed when write events are observable.

### Closing updates and dispatch

The closing phase retains multiple loaded words across later mutations.

A word read from fixed address 0xa9 precedes a word read at relative offset 0x74. A byte write to fixed address 0x3a follows, using the narrowed result of an eightfold scaled value plus 0x30. Later word reads at relative offsets 0x14 and 0x04 capture values for subsequent use.

Closing effects include:

- A byte store of 0x6c at relative offset 0x08.
- Derived byte stores at offsets 0x09 and 0x0d.
- A self-address-like word store at offset 0x54.
- The low byte of the saved fixed-address word written to fixed address 0x67.
- A byte read from 0x67 copied to fixed address 0x21.
- A byte write at offset 0x10, later overlapped by a word write beginning at that same offset.
- A variable-shift result narrowed to a byte at offset 0x01.
- Successive word writes at offset 0x54 through the retained publication base.
- Saved-word stores at offsets 0x74, 0x10, and 0x44.
- Additional reads from fixed address 0x67.
- Restoration of an earlier saved word at an offset-0x54 destination.

Near the end, a word loaded at offset 0x04 supplies a base whose doubled address receives the 16-bit value 0x65. A word load at that base plus 0x64 supplies the eventual second dispatch argument. A byte mutation and a word store of 100 occur before the word load at offset 0x74 that supplies the fourth argument.

Further reads and stores precede dispatch, including a final word store through twice the saved offset-0x64 value. The second dispatch argument is not reloaded after that store.

No rollback boundary separates these effects from the final invocation.

## Side effects

The operation reads and modifies fixed and calculated storage using one-, two-, and four-byte accesses.

Possible overlap matters across unrelated-looking addresses and within a shared base. A word store beginning at offset 0x14, for example, covers offset 0x15 when the bases coincide. Overlap must be evaluated for the actual interval and store values; it does not automatically imply that a cleared word can become nonzero.

Behavioral equivalence must preserve applicable access widths, narrowing, unsigned-byte extension, retained values, and observable access order. Repeated stores remain distinct events when the memory environment observes writes.

The initial clear/read interval has a determined zero result under the stated ordinary-memory model. That value result is separate from whether eliminating the represented read is valid for device memory or externally mutable storage.

Endianness, alignment requirements, atomicity, and device-memory semantics remain documented_only.

No general preservation guarantee applies to globals, reachable memory, auxiliary result state, or allocation lifetimes across dependencies. No synchronization, transaction, rollback, exception handler, or explicit error status is represented.

Invalid targets, inaccessible memory, unsuitable alignment, or unresolved arithmetic behavior may prevent completion. The fault mechanism is unknown. Earlier calls and writes may already have taken effect.

## Dependencies

These IDs are document-local opaque labels, not resolved external identities.

| Opaque ID | Role | Established boundary |
|---|---|---|
| F-0001 | Initial indirect dependency | Target depends on entry control state; no explicit arguments represented. |
| F-0002 | Remaining preparation sites | Ordered unresolved invocations with zero to four represented arguments and ordinary or auxiliary results. |
| F-0003 | Final indirect dependency | Receives 0x72 and three retained state-derived words after the memory mutations. |

F-0002 groups multiple sites without asserting a common implementation.

Actual signatures, calling conventions, hidden inputs, ownership effects, global effects, memory effects, and failure behavior remain documented_only. Ordinary return values do not account for all represented auxiliary-result dependencies.

## Acceptance examples

These are conditional static examples, not executed tests.

### Masking does not discard all high-input influence

For a third input of 0xffffffff:

- Low-22-bit selection followed by a left shift of eight yields 0x3fffff00.
- Unsigned right shift by two yields 0x3fffffff.
- Unsigned right shift by three yields 0x1fffffff.

Accept these distinct operands. Reject a claim that only the low 22 input bits can matter.

### Restricted small base

Under 32-bit bit-vector arithmetic, a relevant result whose low seven bits are 127 produces a small field of 508 and a doubled base of 1016.

Reject an interpretation allowing every integer from 0 through 511 as the small field: only multiples of four occur.

### Initial clear/read result in ordinary memory

Assume successful accesses, ordinary byte-addressed memory, 32-bit bit-vector addresses, and no external mutation.

Accept zero for the word read at the original base plus 0x14 after the clear/read interval. This remains true if the intervening small-base zero store overlaps that word: writing zero cannot introduce nonzero bits. The byte-derived word store at the original base plus 0x34 is disjoint.

Reject a nonzero result attributed solely to an intervening byte store; no such store occurs in this interval.

### Represented read with nonordinary memory

Suppose the cleared location is device-backed, or external mutation is permitted.

Do not use the ordinary-memory zero proof to remove the represented word read. Its returned value and access effects require the environment’s contract and remain documented_only here.

### Fixed-storage access order and retention

Suppose fixed-address accesses are observable.

Accept the 32-bit read from 0x087fbbbc before the word store of 0x20 to 0x60, followed by publication through the captured base. Reject reversal or substitution of a later load.

If a later publication write changes storage at 0x087fbbbc, accept continued use of the captured base rather than automatic retargeting.

### Repeated and mixed-width writes

For destinations recording write events, accept separate publication stores in represented order, including the initial group’s different value and destination origins. Reject reduction to final-state assignments.

For valid, disjoint constant-write destinations, accept separate 8-, 16-, and 32-bit writes of 0x3a. Reject interpreting them as established contiguous text.

### Failure without rollback

If a preparation dependency does not return, the explicit memory suffix need not execute. If the final dependency fails, earlier memory effects have already occurred. Neither case establishes rollback or an error return.

## Uncertainties

The following remain documented_only:

- Application purpose and semantic argument names.
- Complete dependency identities, signatures, and preparation-site contracts.
- Exact publication multiplicity as an independently enumerated contract.
- Accuracy of entry and exit conventions.
- Signed arithmetic, address conversion, and large-count shift semantics.
- Endianness, alignment, atomicity, and fault handling.
- Validity and meaning of low-address storage.
- Complete alias relationships and object boundaries.
- External mutation and device-memory behavior.
- Dependency allocation, retention, release, and preservation effects.
- Whether the final dependency returns.

The initial clear/read result is not unresolved under the explicitly stated ordinary-memory model: it is zero. What remains unresolved is whether the actual environment satisfies that model and whether the access itself has observable effects.

Structured-state and character-output interpretations are inferred intent only.

## Evidence

The supplied static representation is the sole behavioral evidence. Prior prose, reviewer feedback, and embedded comments are not independent evidence.

The initial clear/read conclusion follows from the represented access interval: a word clear, a byte read, another word clear, a disjoint same-base word store at offset 0x34, and the word read at offset 0x14. The later byte stores occur after that read.

The representation also supports the three-word entry interface, unsigned input transformations, ordered indirect invocations, 32- and 64-bit results, auxiliary-result dependencies, mixed-width memory mutations, retained publication base, and final four-argument invocation.

No implementation execution, dependency inspection, runtime observation, or test execution supports additional claims.
