<!-- Trusted provenance: F-d79e1e2b32ac; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d79e1e2b32ac

## Purpose

F-d79e1e2b32ac performs an ordered sequence of dependency invocations, byte accesses, and 32-bit word accesses, then enters an unconditional repetition. Addresses and stored values depend on argument bits, unexplained incoming execution state, memory contents, and dependency results.

No application-level purpose is established. Repeated offsets suggest possible structured-state manipulation, but do not establish objects, allocation, serialization, initialization, or a memory-management protocol.

This contract describes the supplied static representation. Diagnostics report invalid instruction data, removed control-flow regions, and overlapping global symbols. Consequently, the represented path is not an unconditional guarantee about execution of the underlying program.

## Interface

### Explicit inputs

| Position | Width and represented interpretation | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use shown |
| Second | 32-bit uninterpreted value | No explicit use shown |
| Third | Unsigned 32-bit value | Two address-base derivations and initialization of a stack-resident word |
| Fourth | Signed 32-bit value | Conditional left shift by 10 bits |

The absence of explicit uses for the first two arguments does not establish their irrelevance under the unresolved actual calling convention.

### Additional execution-state inputs

The represented interface also consumes:

- Three incoming register-held values without visible initialization.
- Incoming link-related state used to form the first dependency target.
- Two stack-resident 32-bit values without visible initialization.
- A later secondary-register value without an established ordinary return-value declaration.
- Memory at computed addresses, including low numeric addresses.
- An overlapping global associated with numeric address 60, whose declaration is absent.
- Dependency results represented as bytes, 32-bit values, or 64-bit values.

These inputs must not be silently replaced with zero or treated as conventional additional parameters.

The overlapping global contributes a value converted to unsigned 32-bit form. That conversion establishes the retained value’s width, not the width of the underlying global access.

### Outputs and completion

No explicit return value or normal return is represented. If the finite prefix completes, execution enters a loop with no visible exit condition.

Observable outputs include memory accesses, dependency invocations, and effects of those dependencies. A dependency may fault, fail, not return, or transfer control elsewhere; no supplied dependency contract resolves those possibilities.

### Preconditions and errors

Continuation along the represented path requires executable call targets and supported memory accesses at every computed address. Word accesses must satisfy any applicable alignment requirements.

No explicit validation, error result, exception handling, rollback, or recovery path is shown. Invalid targets, inaccessible memory, or unsuitable entry state do not have a specified handled outcome.

## Behavior

### Arithmetic and access model

The principal scalar and address calculations are represented at 32-bit width. This contract uses modulo-$2^{32}$ arithmetic for unsigned multiplication, left-shift results, and address calculations when explaining their bit-level consequences. It does not assert portable semantics for displayed signed overflow or signed left shifts; their actual machine treatment remains **documented_only**.

Unsigned right shifts insert zeroes. Byte stores retain the low eight bits, without visible saturation or range checking. Explicit word accesses transfer 32-bit values. Endianness is not established.

A recurring selector operation reads an unsigned byte at a computed base plus 1, adds 17 to that byte, and writes one byte at the resulting address. Its destination therefore lies between numeric addresses 17 and 272, inclusive. The selector is an address selector, not a full-width pointer.

Each represented selector read is separate. Intervening dependencies may change the selector or destination memory. A retained selector and a later reread need not agree.

### Entry and early selector writes

An incoming unsigned register-held value shifted right by 22 produces a value from 0 through 1023. Before the first explicit stores, several dependencies are invoked. The first receives another incoming unsigned value shifted right by 5 and has a target derived from incoming link-related state.

The first explicit stores occur in this order:

1. A 32-bit store of the derived 0–1023 value at that value plus 36.
2. A 32-bit store of another unexplained incoming register-held value at the derived value plus 20.

No allocation or distinct-object relationship is established for these addresses.

Following more calls, a represented 64-bit result controls a conditional replacement. If its low 30 bits are nonzero, the fourth argument shifted left by 10 replaces the working value initially supplied by incoming execution state. Otherwise, the incoming working value remains in use. The upper 32 bits of the same result are independently passed to a later dependency.

The third argument multiplied by 2,097,152 supplies an early selector-source base. A selector read at this base plus 1 directs a byte store of the initial 0–1023 value’s low byte.

Subsequent calls receive the working value shifted right by 5. Additional call sequences are separated by three zero-byte stores through freshly read selectors at the early base. These stores remain separate observable events.

### Argument-derived bases and record reads

The third argument is copied, at full 32-bit width, into a stack-resident word. That word’s address is later passed to dependencies twice.

A second address base is the third argument’s low 11 bits shifted left by 16. Under the stated 32-bit arithmetic:

- The early multiplication-based base is the low 11 bits shifted left by 21.
- The record base is the low 11 bits shifted left by 16.
- Both bases depend exclusively on those same 11 bits.
- Equal record bases necessarily imply equal early multiplication-based bases.

The full-width stack copy is not reduced to 11 bits. Dependencies receiving its address may therefore distinguish arguments that produce equal bases.

Three 32-bit words are read from the record base, in this order: offset 8, offset 16, then offset 0. The retained offset-zero word multiplied by 1024 supplies another selector-source base.

The retained offset-eight word contributes two selector-directed byte stores, separated by dependency calls: first its low byte, then the low byte of its unsigned right shift by 22. Both use fresh selectors from the new selector-source base.

An earlier dependency result undergoes a shift chain whose 32-bit result is bits 2 through 6 of that result, interpreted as a value from 0 through 31. This small value participates in three operations:

- A dependency-derived byte shifted left by 2 is truncated to eight bits and stored at the small value plus 3.
- The small value is stored through another selector from the record-derived source.
- Twice the small value becomes a subsequent selector-source base.

The offset-sixteen record word is shifted right by 5 and then subjected to left shifts. A later retained value has at least 22 low zero bits. Masking it to its low 22 bits and multiplying by 32 therefore produces zero. Several subsequent selector reads consequently use numeric address 1. Another left shift of that retained value by 23 also produces zero.

These are arithmetic consequences, not evidence of null handling or successful validation.

### Stack-derived bytes and selector propagation

One unexplained stack-resident word is captured before intervening dependency calls. Later, a byte read at numeric address 1 supplies a retained selector. The upper five bits of the captured stack word are stored as a byte at that selector plus 17.

After more calls, the selector at numeric address 1 is read again. The low byte of the other unexplained stack-resident word is stored through this new selector. The second stack value and selector are not established as snapshots taken alongside the first.

The earlier retained selector is passed to dependencies both directly and scaled. A later selector read at numeric address 1 supplies another unsigned value from 0 through 255. The routine writes zero through it and retains the selector value for subsequent word propagation.

The next ordered word stores include:

1. The retained selector at a dependency-result-indexed destination plus a base equal to 32 times the earlier selector.
2. That base at four times the retained selector plus 20.
3. After intervening calls, the retained selector at four times another dependency result plus 20.

The represented arithmetic also yields an explicit zero-valued argument from the previously described shift chain.

### Word propagation and linked address relationships

Later phases repeatedly combine dependency results with offsets 20, 36, and 116. These offsets describe address relationships, not established fields or object layouts.

Recurring operations include:

| Destination or source relationship | Established operation |
|---|---|
| Four times a dependency result plus 20 | Store a retained selector, shifted quantity, or earlier scaled result |
| Sixteen times a dependency result plus 20 | Store four times that same result |
| Four times that same result plus 20 | Read a word after the sixteen-times-result store |
| A retained base plus 36 | Store zero |
| A retained base plus 116 | Read or store a 32-bit value |

The sixteen-times-result store and four-times-result read may alias under 32-bit arithmetic. No non-aliasing restriction is shown. Their order must therefore be preserved.

A retained byte selector multiplied by 2,097,152 supplies a base at which zero is stored at offset 36, followed by a word read at offset 116. That read value becomes another base. After further dependencies, zero is stored at the new base plus 36, and the word at its offset 116 is read for a dependency argument.

A represented 64-bit result is split into halves. Its upper 32 bits select a word-store destination scaled by four and offset by 20; its lower 32 bits are passed to another dependency. Neither half is established as status or error information.

Subsequent phases alternate selector-directed byte writes and scaled word stores. Some byte values are derived from results shifted left by 2. Others use a low-30-bit mask followed by a right shift of 20 and byte truncation. These are distinct transformations, not interchangeable byte extractions.

### Stack exposure and the identified dependency

At two visible call sites, dependencies receive the address of the stack-resident word initialized from the third argument:

- The first invocation supplies zero for its first two represented arguments.
- The second supplies two equal scaled values for those positions.

The address refers to the same stack storage. The evidence supplies no non-mutation, non-retention, or ownership guarantee. In particular, the second invocation is not guaranteed to observe the original argument value.

F-de87e5a99b91 is invoked once on the finite prefix with three equal arguments. The shared argument is eight times a retained four-bit quantity, so its possible values are 0, 8, 16, through 120.

A later represented 64-bit result supplies a low word stored at this shared argument plus 116. Its high word, shifted left by 3, participates in another dependency invocation. The retained low word is subsequently stored again at four times a later dependency result plus 116.

### Global-derived value and later transformations

Further phases propagate masked and shifted result portions through word destinations at offset 20 and byte destinations selected by fresh selector reads.

The routine obtains a global-derived value associated with numeric address 60 and converts it to an unsigned 32-bit retained value. The global’s declaration is absent; its underlying read width is unknown.

That retained 32-bit value is stored twice to the same retained destination, with dependency calls between the stores. The destination is derived from the earlier retained low word shifted right by 7, multiplied by four, then offset by 20. The second store uses the retained global-derived value; no second global read is represented.

Other later operations include:

- Word reads after stores at potentially aliasing scaled addresses.
- Logical right shifts by 8 and 16, with resulting portions supplied to dependencies.
- Repeated word stores restoring retained values after intervening calls.
- Word stores derived from an unexplained secondary-register value, scaled by large powers of two.
- A direct byte store at a derived base plus 28, immediately followed by a selector-directed zero-byte store.

No global preservation assumption is required to explain retained values. Conversely, explicit later reads must not be replaced with earlier snapshots.

### Final repetition

Immediately before the loop, a dependency result is masked to its low 30 bits and shifted right by 25, yielding a value from 0 through 31. A dependency receives twice that quantity; a following call supplies the initial primary loop value.

Each iteration:

- Invokes dependencies using the current primary value and the current secondary value shifted right by 8.
- Obtains another result and writes zero through a freshly read selector.
- Performs another dependency sequence, including an argument formed by shifting a result left by 2.
- Uses the final result to update the primary value by a left shift of 2 and the secondary value by a left shift of 26.

The selector-source address used for the loop’s zero-byte write remains based on a retained pre-loop value. Its selector byte is nevertheless reread each iteration.

The secondary right-shifted argument is necessarily zero in the first iteration because its initial value is at most 31. Subsequent secondary values come from a different shift transformation and need not produce zero.

The represented target calculation for the opening call differs between initial entry and the back edge. Repetition must not be interpreted as proof that every corresponding call uses the same target on every iteration.

No exit, iteration bound, completion flag, or normal return is visible.

## Side effects

Explicit effects include byte writes, 32-bit word writes, memory reads, and dependency invocations in the represented order.

No region is identified as exclusively caller-owned or routine-owned. Low numeric addresses may denote ordinary memory, special mappings, or invalid locations; their meaning is unknown.

The contract provides no basis for assuming:

- Dependencies preserve selectors, globals, or memory.
- Repeated stores are redundant.
- A sequence of accesses is atomic.
- Failures roll back earlier writes.
- Stack addresses cannot escape.
- Dependencies allocate, release, or transfer ownership.

Retained scalar values remain distinct from later memory observations. This distinction is required even when accesses use the same numeric address.

## Dependencies

### F-de87e5a99b91

Established: one explicit finite-prefix invocation with three equal arguments, each a multiple of eight from 0 through 120.

Unknown: parameter meanings, result convention, memory and global effects, ownership behavior, error signaling, and termination.

### Dependencies without supplied opaque identities

Most invocations use computed targets. One additional explicit target lacks a supplied opaque dependency mapping. Their identities remain **documented_only**; no identity or semantic classification is invented here.

These invocations receive transformed scalars, portions of represented 64-bit results, and addresses into stack storage. Their results affect later arguments and memory destinations. Their order and possible side effects preclude treating them as pure arithmetic helpers or no-ops.

## Acceptance examples

These are conditional static-review examples, not runtime observations.

1. **Conditional replacement.** An early result whose low word is `0x40000000` has zero low 30 bits, so it does not trigger replacement of the incoming working value. A low word of `0x00000001` does. Changing only the upper word does not change this condition, although that upper word is separately passed onward.

2. **Equal bases, distinguishable stack contents.** Third-argument values 0 and 2048 both produce record base zero and early selector-source base zero. The latter follows because 2048 multiplied by 2,097,152 equals $2^{32}$ and wraps to zero. Their stack-resident copies remain 0 and 2048 until potentially changed. Dependencies receiving the stack address may distinguish them. Equal bases do not establish equivalent overall behavior.

3. **Selector reread.** If a selector is 7 before one write and an intervening dependency changes it to 9, the respective destinations are 24 and 26. Reusing destination 24 for the second write would change the represented behavior.

4. **Byte truncation.** A byte-store value of `0x100` writes zero. No saturation or range error is represented.

5. **Collapsed selector base.** A retained value with the established 22 low zero bits becomes zero when masked to those bits. Multiplication by 32 leaves zero, so the associated selector read uses address 1.

6. **Repeated global-derived store.** Suppose conversion of the overlapping global yields `0x12345678`. Both represented stores write that retained 32-bit value. If an intervening dependency changes the destination, the second store restores it. If the dependency instead changes only the global, the second store still uses the retained value. This example does not assume any particular width for the original global read.

7. **Stack mutation.** If the first dependency receiving the stack-word address changes its contents, the second such dependency may observe the changed contents. Preservation is not an acceptance condition.

8. **Continued execution.** If all accesses and dependencies continue to complete, the final loop continues indefinitely. Returning normally after one iteration is unsupported. Its first secondary right-shifted argument is zero; later ones are not universally constrained to zero.

## Uncertainties

The following remain **documented_only**:

- Accuracy of recovered control flow given invalid instruction data and removed regions.
- Actual calling convention and complete entry-state requirements.
- Exact machine treatment of signed overflow and signed shifts.
- Endianness, alignment, and access-fault behavior.
- Meaning and validity of low numeric addresses.
- The overlapping global’s declaration, underlying read width, and access properties.
- Unmapped dependency identities and all unavailable dependency contracts.
- Initialization and lifetime of unexplained stack inputs.
- Mutation or escape of exposed stack storage.
- Concurrency, interrupts, atomicity, and memory-ordering requirements.
- Error signaling, recoverability, and non-returning dependency behavior.
- Whether the represented infinite repetition reflects intended executable behavior.

Possible structured-state manipulation is inferred intent only, not an acceptance requirement.

## Evidence

This contract relies solely on the supplied static representation and opaque dependency mapping. No tools, implementation inspection beyond that supplied material, or runtime tests have been used.

Established static evidence includes represented access widths where explicit, arithmetic relationships, ordered stores and reads, dependency arguments, result splitting, stack-address exposure, the low-30-bit condition, and unconditional final repetition.

The two argument-derived bases have been evaluated at 32-bit width: both depend only on the third argument’s low 11 bits. The overlapping global’s unsigned conversion has been distinguished from its unresolved underlying access width.

Diagnostics concerning invalid instruction data, removed control-flow regions, and overlapping symbols limit claims about the executable. Acceptance examples apply conditionally to the represented path and stated arithmetic model; they do not report observed execution.
