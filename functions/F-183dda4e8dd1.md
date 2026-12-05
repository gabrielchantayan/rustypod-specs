<!-- Trusted provenance: F-183dda4e8dd1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-183dda4e8dd1

## Purpose

F-183dda4e8dd1 propagates explicit inputs, dependency results, and implicit execution state through calculated word stores, word reads, byte-indexed byte stores, and repeated indirect calls.

The supplied static representation does not establish a domain-level purpose. In particular, it does not establish allocation, serialization, object initialization, device control, or memory release.

Its supported behavioral outline is:

- Transform two explicit 32-bit inputs and store both transformed and original values.
- Obtain additional values through unresolved indirect dependencies and call-exposed execution state.
- Access 32-bit words at calculated addresses, frequently using displacements 0x14, 0x24, and 0x74.
- Read unsigned bytes that select absolute byte-store destinations.
- Execute a body-first conditional repetition.
- If that repetition exits, perform an ordered store and external-word read, then additional calls.
- Enter a final body-first repetition with no represented normal exit.

The final repetition has an important first-pass distinction: an external word seeds its initial upper-bit-derived read address. Every completed pass explicitly resets that traversal state to zero after its last call. Consequently, the corresponding read in every subsequent pass addresses absolute address 0x14.

These are properties of the supplied representation. They are not runtime observations or certification of the representation’s fidelity to executable behavior.

## Interface

### Explicit inputs

The represented interface has four positional inputs and no explicit return value.

| Input position | Width | Established visible use |
|---|---:|---|
| First | 32 bits | No explicit reference in the body |
| Second | 32 bits | No explicit reference in the body |
| Third | 32 bits | Shifted dependency argument and full-width word store |
| Fourth | 32 bits | Doubling, high-bit transformations, address formation, and full-width word store |

The first two inputs cannot be declared irrelevant to all execution. The supplied representation does not establish every register or implicit input observed by indirect dependencies.

### Implicit inputs and preconditions

Execution also depends on:

- Incoming control-link state used to derive the first call target.
- An incoming base-like value used by the first explicit word store.
- Additional values exposed after calls outside their ordinary represented scalar results.
- An overflow-condition input governing the first repetition.
- An external 32-bit storage location.
- The contents of every calculated read address.
- The behavior of every unresolved dependency.

To complete any represented segment normally, its call targets and memory accesses must be usable in the execution environment. No validation of these prerequisites is visible. The representation supplies neither a valid-address domain nor a complete calling convention.

### Outputs and termination

There is no represented normal return, status code, or returned object.

If execution reaches the final repetition and all subsequent operations complete, it continues indefinitely. A dependency that does not return, an unsuccessful memory access, or another execution interruption may prevent further progress. The resulting error or termination behavior is not established.

### Widths and arithmetic interpretation

Visible memory accesses are:

- Unsigned 8-bit reads.
- 8-bit stores.
- 32-bit reads and stores.

Some dependency results are represented as 64-bit quantities split into low and high 32-bit words.

For the numerical examples in this contract, arithmetic uses a conditional 32-bit bit-vector interpretation:

- Multiplication, addition, and left shifts retain their low 32 bits.
- Right shifts of unsigned words insert zeros.
- Byte stores retain the low eight bits.
- Splitting a 64-bit result selects its low and high 32-bit words.

This interpretation makes truncation and address calculations explicit. It does not establish portable signed-arithmetic semantics or prove the target machine’s address behavior.

Byte order, alignment requirements, and the treatment of overlapping accesses are unknown.

## Behavior

### Ordering and access interpretation

Explicit calls, reads, and stores retain their represented order. A later store does not erase the observability of an earlier store, especially where calls intervene.

Values already read are retained where the representation retains them. Conversely, a fresh read following a call remains a separate access: no dependency is assumed to preserve the underlying storage.

An indexed byte store has two observable memory operations:

1. Read an unsigned byte from its calculated source address.
2. Store one byte at the absolute address equal to that byte plus 0x11.

The destination is not relative to the source address. Its possible range is 0x11 through 0x110.

No structure layout is established merely by repeated use of a displacement. Likewise, extracting upper bits and adding 0x14 does not establish a validated pointer encoding or table abstraction.

### Opening input propagation

The opening dependency receives the third input shifted left by two bits. Its target is derived from incoming control-link state.

After further calls, the first explicit word store writes twice the fourth input at the incoming base-like value plus 0x14.

Subsequent call groups produce values used in these ordered relationships:

- Store four times a dependency result at sixteen times that result plus 0x14.
- After additional calls, store the retained four-times value at that value plus 0x14.
- Obtain call-exposed state and multiply it by 0x800.
- Store the original third input at that derived base plus 0x24.
- Read a word at that base plus 0x74 before the next call group.
- After those calls, use the retained fetched word as the base for storing the original fourth input at displacement 0x24.
- Read that retained base plus 0x74 and supply the fetched word to another dependency.

Calls between the first 0x74 read and the later store do not cause the first read to be repeated. They can nevertheless change memory that subsequent accesses observe.

### Scaled word preparation

Further preparation alternates dependency groups with calculated word stores and reads.

One 64-bit result is split so that:

- Its low word selects a store address through multiplication by sixteen and addition of 0x14.
- Its high word, shifted left by eleven, supplies the stored word.
- Four times the low word is retained separately and passed onward.

A later dependency result selects a word-store address through multiplication by four; that store receives the retained low-word-derived value.

Another call-exposed value produces two distinct scaled bases:

- A sixteen-thousand-three-hundred-eighty-four-times base receives the four-thousand-ninety-six-times value at displacement 0x14.
- A word is then read at the four-thousand-ninety-six-times base plus 0x14 and doubled.

After intervening calls, the first store location is overwritten with the fourth input shifted left by twenty-five. Both stores remain independently observable.

Additional preparation repeatedly stores four-times values at sixteen-times addresses plus 0x14, then later overwrites selected locations with other retained transforms. Visible transformations include shifts by four, six, seven, twenty-nine, and thirty bits. Some calls receive several transforms of one result; another receives transformed low and high words of a 64-bit result.

Zero values, discarded high bits, negative signed interpretations, and boundary-crossing calculated addresses are not visibly rejected.

### Byte-indexed preparation

The first byte-indexed store in this phase:

- Reads its index at one byte beyond the fourth input multiplied by 0x2000000.
- Stores the low byte of four times a dependency result through that index.

After calls, a different source byte—at one byte beyond that four-times result—selects another destination. Its stored value is the low byte of the original result masked to thirty bits and shifted right by twenty. Thus, under the stated arithmetic model, the byte contains original bits 20 through 27.

Further operations include:

- An indexed zero store whose index is read at a dependency-derived, sixteen-thousand-three-hundred-eighty-four-times address plus one.
- A store of the low byte of an earlier unsigned byte masked to seven bits and shifted left by three.
- Indexed stores of values masked to twenty-two bits and shifted right by twelve.
- Indexed zero stores separated by dependency calls.

A retained arithmetic quantity is explicitly zero before multiplication by 0x400. Its later use as a byte-source base therefore causes reads of absolute address 1 under the example arithmetic model. Those reads are distinct, and intervening calls may change their results.

The representation also uses fixed control-location-derived constants in later packed arithmetic. Their domain meaning is not established.

### Conditional preparation

Two explicit decisions test values after multiplication by four, rather than testing their original dependency results.

For the first decision:

- The zero case leaves a packed quantity zero and retains the earlier alternative state.
- The nonzero case derives the packed quantity from previously retained arithmetic and replaces another retained quantity with the tested, already-scaled result.

An indexed zero store follows this decision. Additional calls occur before an indexed store of the low byte of the packed quantity shifted right by twenty-two.

For the second decision:

- The zero case skips an additional sequence and supplies a zero 64-bit value to the following call.
- The nonzero case performs word stores and calls, changes retained state, and obtains a 64-bit value for the following call.

The following call’s target also depends on the path. The branches cannot be treated solely as alternative argument calculations.

### Propagation toward the first repetition

The routine next stores a retained calculated word at displacement 0x24 from a calculated base, reads that base plus 0x74, and makes calls. It then stores another retained word at displacement 0x24 from the fetched base and reads that second base plus 0x74 for a dependency argument.

Further call groups and word stores prepare an upper-bit-derived read:

- A calculated word is fetched and retained across calls.
- Its unsigned value shifted right by twenty-two, plus 0x14, selects a later 32-bit read.
- The newly fetched word supplies a byte-store value and dependency arguments.
- That word shifted right by twenty-two becomes the first repetition’s initial carried byte-value state.

Repeated stores to the same calculated location remain separate stores where calls intervene.

### First repetition

The first repetition is body-first and executes at least once if reached.

Each pass includes, in order:

- Dependency calls.
- A fresh byte-index read from a retained source, followed by an indexed store of the carried value’s low byte.
- Further calls.
- Another read of the source and an indexed zero store.
- Calls that consume, among other values, the byte retained from the first index read.
- Another freshly indexed zero store after further calls.
- A final call group producing a word that is shifted left by two.
- Explicit resets of two retained arithmetic quantities to zero.

The first pass can store the upper-bit-derived value prepared before entry. Later passes use zero for that carried value.

Continuation depends on an overflow-condition input whose production and evolution are not explained by ordinary scalar assignments in the supplied representation. The number of passes is therefore unresolved.

### Transition to the final repetition

If the first repetition exits, the next observable memory operations are specifically:

1. Store the final four-times-scaled dependency result as a 32-bit word at 0x1000 times the retained unsigned byte index, plus 0x14.
2. Read the external 32-bit word into retained traversal state.
3. Begin the subsequent indirect-call sequences.

No indirect call is represented between that store and the external-word read.

This order is material. If the store overlaps the external word, the read follows the store. Calls after the read may modify the external location or overlapping storage, but the already-read traversal seed is not thereby reloaded.

Additional calls prepare a scaled base and argument before final-loop entry.

### Final repetition and traversal reset

Each pass starts with a calculated 32-bit store at the carried store base plus 0x14. It then reads a word at:

**0x14 plus the unsigned retained traversal word shifted right by twenty-two.**

On the first pass, the retained traversal word is the external value captured before the intervening call sequences. Under the 32-bit interpretation, its corresponding read address ranges from 0x14 through 0x413.

After this entry read, the body performs dependency calls, processes split 64-bit results, and writes an indexed byte derived from the fetched word’s upper bits. Additional calls precede a fresh indexed zero store.

The rest of the body contains further scaled word stores and byte-indexed stores. It includes:

- Word stores using scales such as four, sixteen, 0x1000, and 0x4000.
- Byte values formed by masking to thirty bits and shifting right by twenty.
- Calls receiving high words, low words, or both words of 64-bit results.
- Multiple freshly indexed zero stores after intervening calls.
- Two pairs of direct byte clears at one calculated base: each pair stores zero at displacement 0x11 before storing zero at displacement 1.
- Another upper-bit-derived word read using a masked thirty-bit value shifted right by twenty, plus 0x14.
- An explicit zero word store at a dependency-derived address.
- Later indexed byte stores based on a newly obtained dependency result.

Near the end, a fresh unsigned byte is retained and used as an indexed-store destination selector. More calls follow.

**After the last call of every completed pass, the traversal word is explicitly reset to zero.** A separate retained word-store value is then prepared, and execution starts the next pass.

Consequently:

- The external word seeds only the first pass’s entry traversal read.
- Every subsequent pass’s corresponding read addresses absolute address 0x14.
- The reset controls the address, not the contents read there.
- The preceding entry word store can affect that read if it aliases address 0x14.
- Changing the external word after its initial capture does not itself change later entry traversal addresses.

Other carried state is not uniformly reset. In particular, the final retained unsigned byte becomes the next pass’s entry store base. Thus, for subsequent passes, that entry word-store address lies between 0x14 and 0x113 under the stated model. Other byte-source bases and scaled state can also change between passes.

The final repetition has no represented exit, completion notification, or cleanup sequence.

## Side effects

All explicit stores are one or four bytes wide. They can affect calculated word locations, absolute low-address indexed byte locations, and direct byte locations at displacements 1 and 0x11.

The external word is explicitly read once after the first repetition, not once per final-loop pass. Other calculated accesses or dependencies may still overlap or modify its storage.

No bounds checks, alignment checks, synchronization, memory barriers, atomicity guarantees, rollback, or thread-safety guarantees are established.

Ownership is **documented_only**. Dependency results are not established allocations. Passing values to later dependencies is not established ownership transfer or release. No unknown dependency is assumed to preserve memory, globals, condition state, or ownership.

## Dependencies

The supplied opaque-function map identifies only F-183dda4e8dd1. It does not resolve separate opaque IDs for the indirect dependencies. Their identities remain **documented_only**; inventing IDs or assigning API meanings would exceed the evidence.

The dependency surface includes:

- An initial target derived from incoming control-link state.
- Numerous targets derived from fixed control-location values and displacements.
- A path-dependent target after conditional preparation.
- Represented calls with zero through four explicit arguments.
- Represented 32-bit and 64-bit results.
- Additional call-exposed state used independently of ordinary results.

These calls are not established recursive calls to F-183dda4e8dd1. No-argument calls may still consume implicit inputs. Their preservation, failure, termination, and memory-management behavior are unknown.

## Acceptance examples

These are conditional static examples, not executed tests. Numerical examples use the stated bit-vector interpretation.

1. **Opening propagation.** With third input 3 and fourth input 5, the opening transformed argument is 12. If preceding calls complete, the first explicit word store writes 10. Later original-input stores write 3 and 5.

2. **Truncated branch condition.** A tested result of 0x40000000 becomes zero after multiplication by four. It selects the zero case despite being nonzero before scaling.

3. **Absolute byte destination.** An index byte of 0xFF selects absolute address 0x110, not an address relative to the index source.

4. **Byte truncation.** Masking 0x3FF00000 to thirty bits and shifting right by twenty produces 0x3FF; the byte store writes 0xFF.

5. **Fresh index.** If an index source yields 2, then a dependency changes it to 7, successive freshly indexed stores target 0x13 and 0x18 respectively.

6. **Split result.** A relevant 64-bit result with low word 2 and high word 3 selects address 0x34 for the sixteen-times-scaled store and supplies stored value 0x1800.

7. **External capture ordering.** If the post-first-loop word store overlaps the external word, the subsequent external read observes storage after that store. An indirect dependency called afterward cannot retroactively change the captured seed.

8. **First versus later traversal.** With captured external value 0x00800000, the first final-loop traversal read addresses 0x16. After a completed pass resets traversal state, the next corresponding read addresses 0x14, regardless of later changes to the external word.

9. **Reset is not a zero read.** If address 0x14 contains 0xA5A5A5A5 when a subsequent traversal read occurs, that value is fetched. Resetting traversal state does not require a fetched value of zero.

10. **Direct clear order.** Each direct clearing pair writes base plus 0x11 before base plus 1. Calls separate the two pairs.

11. **Continued execution.** Completing the final body starts another pass. It does not return to the caller.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and complete implicit input set.
- Accuracy of represented call boundaries, targets, and signatures.
- Dependency identities, side effects, preservation rules, and ownership behavior.
- Provenance and evolution of the first repetition’s overflow condition.
- Valid address regions, alignment requirements, byte order, and I/O status.
- Aliasing among external storage, calculated accesses, and low-address accesses.
- Actual handling of invalid targets, invalid addresses, arithmetic overflow, and interruption.
- Whether the conditional bit-vector interpretation matches every represented signed operation.
- Whether unusual constants and low-address accesses reflect intended executable behavior.

Packed-state propagation is a possible inferred intent, not an established encoding format or object model.

## Evidence

The evidence is the supplied static body and its one-entry opaque-function map. The prior draft and reviewer feedback are not independent behavioral evidence.

The body directly supports the access widths, explicit call/access ordering, scaled branch conditions, body-first repetitions, post-first-loop store-before-external-read ordering, and final traversal reset after the last call.

Annotations report omitted unreachable material and overlapping global symbols. Those annotations identify representation limitations; they do not establish additional runtime behavior.

No dependency bodies, architecture contract, caller specification, memory map, or execution traces were supplied. No runtime tests have been performed.
