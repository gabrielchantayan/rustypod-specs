<!-- Trusted provenance: F-ee2a2fde8d9f; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ee2a2fde8d9f

## Purpose

F-ee2a2fde8d9f performs an ordered sequence of dependency calls, integer transformations, byte accesses, and word accesses, followed by unconditional repetition. The represented path does not return normally.

No application-level purpose is established. Repeated scaling, masks, selector bytes, and fixed-offset accesses suggest encoded state manipulation, but do not establish an object format, device protocol, allocator, or ownership model.

This contract distinguishes:

- **Established static evidence:** behavior explicitly represented in the supplied material.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior that must not be supplied by assumption.

The supplied representation reports invalid instruction data, removed unreachable regions, and overlapping global storage. Requirements below are conditional on the represented path being reached and its operations completing; they do not establish complete machine-level reachability.

## Interface

### Explicit inputs

The represented interface has three 32-bit arguments and no explicit result.

| Input | Established use |
|---|---|
| First argument | No explicit consumption appears in the represented body. |
| Second argument | No explicit consumption appears in the represented body. |
| Third argument, unsigned | Supplies address calculations and is copied into a stack-resident 32-bit slot whose address is later exposed to dependencies. |

The first two arguments cannot be declared irrelevant to the complete invocation: the earliest calls have incompletely established interfaces and may consume incoming machine state.

The third argument supplies two distinct bases:

- Its product with 2²¹, for selector-byte reads at offset 1.
- Its low 11 bits shifted left 16 places, for word reads at offsets 8, 16, and 0, in that order.

Under 32-bit wrapping arithmetic, both bases depend only on the argument’s low 11 bits, but place those bits differently.

### Additional inputs and preconditions

Execution also consumes incoming machine-state words, a return-link-related value selecting the first call target, two pre-existing stack words, and an additional dependency-result word outside the ordinary displayed single-result interface.

The two pre-existing stack words are distinct from the stack slot populated with the third argument:

- The first is captured before a later group of dependency calls. Its unsigned top five bits eventually supply a byte store.
- The second supplies its low byte at a later store, after additional dependency calls.

An invocation therefore requires more than three argument values. All reached call targets must be callable, and all calculated accesses must satisfy the execution environment’s address-validity, permission, and alignment requirements. The representation supplies no validation for these prerequisites.

### Widths and results

Explicit byte accesses are eight bits. Explicit word accesses are 32 bits. Several dependency results are represented as 64 bits and separated into low and high 32-bit halves.

Unsigned right shifts introduce zeros. Byte stores retain the low eight bits. Selector-byte loads are zero-extended, producing values from 0 through 255.

The global associated with absolute address 0x3C has no supplied declaration. Its value is explicitly converted to an unsigned 32-bit value and retained. **That conversion establishes the retained value’s width, not the underlying memory-read width.**

Signed-looking products and left shifts occur in address calculations. Portable signed-overflow and signed-left-shift behavior is not established. Numerical examples assume 32-bit bit-vector arithmetic where relevant. Byte order, alignment, and the complete ABI remain **documented_only**.

No normal return value, completion status, or error result is established.

## Behavior

### Early dependency calls and scaled stores

The initial indirect target is selected from incoming return-link-related state. Further calls use calculated targets. Calls whose results are not explicitly consumed remain observable operations; they are not established as pure, redundant, or removable.

Early operations interleave calls with:

- Byte stores at offset 1 from an incoming address base.
- Word stores at offset 0x34 from an incoming scaling value and its multiples by 2, 4, and 8.

Some word stores use a dependency result shifted left two places. Others use the high half of a represented 64-bit result, while its low half shifted left two places becomes a subsequent argument. Repeated stores at a given scale remain separate events.

At the last such scale, one byte store targets absolute address 1 instead of the earlier incoming-base-relative destination.

A later dependency result determines a word destination at sixteen times that result plus 0x14. An incoming word is stored there. After intervening calls, zero is stored at the same calculated address. The first store must not be eliminated merely because the later store overwrites it.

### Scaled state and conditional selection

A 32-bit dependency result is multiplied by four. At that scaled base, the routine stores:

- The scaled value at offset 0x24.
- An earlier dependency-derived value shifted left five places at offset 0x14.

The original result is also masked to 30 bits and shifted right 20 places. This produces a separate base from 0 through 1023. After further calls, analogous stores occur at offsets 0x24 and 0x14 from that smaller base.

These bases are not established as interchangeable representations of one object.

A later represented 64-bit result controls a conditional selection. If its low 30 bits are nonzero, the previously selected value is replaced by the top six bits of an incoming unsigned word shifted left ten places. Otherwise, the prior selection is retained.

The high 32-bit half is passed to a dependency independently. Neither a nonzero high half nor bits 30–31 of the low half alone satisfy the condition.

### Selector-based writes and third-argument-derived state

A recurring access pattern reads a byte at offset 1 from a base, then stores a byte at the loaded unsigned value plus 0x11. The destination is therefore between 0x11 and 0x110 inclusive. The selector is not a word-sized pointer.

Using the third argument’s product with 2²¹ as the selector base, the routine first stores the low byte of the bounded value described above. Later operations repeatedly reread that selector and store zero through the newly selected destination. Dependency calls intervene.

The third argument is copied into its stack slot before later address-taking calls.

From the low-11-bit-derived region, word reads occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

The offset-0 word, multiplied by 1024, forms another selector base. The captured offset-8 word supplies its low byte and, later, the low byte after a logical right shift of 22. The offset-16 word is shifted right five places and subsequently rescaled.

A separate shift-derived value supplies both a direct byte destination at offset 3 and later selector-related calculations. The direct store uses a character-represented dependency result shifted left two places and narrowed to a byte. Character signedness and intermediate promotion semantics remain unresolved.

### Ordered consumption of the two incoming stack words

The first incoming stack word is captured before the dependency calls that precede its eventual byte store. Between that capture and those calls, a selector-based zero-byte store also occurs.

After those calls, the routine reads the byte at absolute address 1 and retains its zero-extended value. It then stores the first captured stack word’s unsigned value shifted right 27 at the retained selector plus 0x11.

Consequences:

- The stored value is from 0 through 31.
- Changes to the first stack word after its capture do not replace the represented retained value.
- The destination selector is obtained after the intervening calls, not when the stack word was captured.

Five more represented dependency calls occur before the second stack-word store. That store uses a **fresh read** of the byte at absolute address 1 to select its destination and writes the second stack word’s low byte.

The earlier captured selector remains retained. Immediately following this second store, a dependency receives four displayed arguments derived from that earlier selector: the selector, twice it, the selector again, and four times it. A subsequent calculation derives a base equal to 32 times that earlier selector.

Thus three values must remain distinct: the first captured stack word, the earlier captured absolute-address selector, and the fresh selector used for the second stack word. The fresh read does not replace the retained selector.

The representation does not establish an independent ordering between evaluation of the fresh selector and evaluation of the second stack word within their shared store expression. Both contribute to that store after the intervening calls.

### Repeated clearing and word propagation

The middle section repeatedly clears selector-chosen byte destinations and propagates words through dependency-derived addresses.

Established relationships include:

- Storing four times a dependency result at sixteen times that result plus 0x14.
- Copying a retained scaled value to four times a later result plus 0x14.
- Reading words from calculated offset-0x14 locations and forwarding shifted projections.
- Storing a captured selector at four times a dependency result plus a separately calculated base.
- Storing that calculated base at four times the captured selector plus 0x14.

These relationships do not establish allocation, list linkage, reference counting, or ownership.

A later sequence uses a selector-derived base scaled by 2²¹. It first clears the word at offset 0x24, then reads the word at offset 0x74. After intervening calls, it clears offset 0x24 from the newly read base, then reads that base’s offset-0x74 word for a dependency argument.

Each clear precedes its associated read. Neither clear is evidence of deallocation.

### Stack exposure and the identified dependency

Later calls receive the address of the stack slot containing the third argument. One receives two zero-valued words before the address; another receives two matching scaled words before it.

No evidence establishes that these calls only read four bytes, preserve the slot, avoid retaining its address, or preserve other stack or global storage.

F-de87e5a99b91 receives three identical unsigned 32-bit values. Their derivation begins with a low-30-bit mask followed by a right shift of 26, yielding a value from 0 through 15. Shifting that value left ten places and then logically right seven produces eight times the bounded value: 0 through 120, in multiples of eight.

No explicit result from this call is consumed. Its effects remain unknown.

Later, another represented 64-bit result is split. Its low half is stored at a derived offset-0x74 destination and retained for a subsequent offset-0x74 store. Its high half shifted left three places supplies matching dependency arguments.

### Absolute global conversion and later projections

Later execution evaluates the global associated with absolute address 0x3C, converts its value to unsigned 32 bits, and retains the converted value.

That retained word is:

- Stored at a calculated offset-0x14 destination.
- Passed as a dependency argument.
- Stored again at the same retained destination after intervening calls.

The second store does not explicitly reevaluate the global. A dependency changing the global between stores therefore does not, by itself, change the represented second store’s data. The stores are explicitly 32-bit; the global evaluation’s access width remains **documented_only**.

Subsequent operations continue with scaled destinations, repeated stores, captured word reads, and shifted projections. These include low-30-bit masks followed by shifts of 5, 6, 20, 21, 25, or 26; a low-31-bit mask followed by a shift of 7; and right shifts of retained words by 8 or 16.

A right shift does not imply an additional byte mask. In particular, a word shifted right eight places and multiplied by eight uses the entire remaining 24-bit quantity.

An additional dependency-produced machine-state word supplies products by 2²⁴ and 2²⁶ for later data and address calculations. Its complete result convention is unresolved.

Near the end, a dependency-derived byte is stored directly at a calculated address with offset 0x1C. That store precedes another selector-based zero-byte store.

### Terminal repetition

Immediately before the loop, a dependency result is masked to 30 bits and shifted right 25 places, producing 0 through 31. Twice that value is passed to a dependency. A following dependency supplies the initial carried call value.

Each iteration performs calls, a fresh selector-read-based zero-byte store, further calls, and replacement of the carried values. The selector address used by this repeating store remains derived from a retained pre-loop value.

The first iteration’s bounded value shifted right eight places is zero. Later iterations instead use a dependency result shifted left 26 places. The initial bound must not be applied to those later values.

No exit condition or iteration limit appears. If calls return and accesses succeed, repetition continues indefinitely.

## Side effects

Direct writes include:

- Bytes at selector-chosen low addresses.
- A byte at absolute address 1.
- Words at calculated offsets 0x14, 0x24, 0x34, and 0x74.
- Direct byte destinations using offsets 3 and 0x1C.
- The stack-resident copy of the third argument.

Direct reads include selector bytes, explicit words, the two incoming stack words, and evaluation of the global associated with 0x3C. Only the converted retained value—not that global’s underlying access width—is established as 32-bit.

No disjointness is established. Aliasing may make stores affect later reads. Repeated reads can observe changed state; retained values are not implicit rereads. Dependencies may modify globals or memory between direct accesses.

No direct allocation, release, ownership transfer, locking, rollback, or error-reporting mechanism is established. Faults, dependency failure, nonlocal exits, and external interruption have **documented_only** semantics.

## Dependencies

F-de87e5a99b91 is the only dependency with a supplied opaque identity. Its visible call and argument constraints are specified above; effects, ownership rules, and failure behavior are unknown.

Other calls have unresolved identities. The following opaque documentation handles distinguish categories, not proven individual functions:

| Handle | Scope |
|---|---|
| F-000000000001 | Initial target selected from incoming return-link-related state. |
| F-000000000002 | Repeated calculated indirect targets with incompletely established interfaces. |
| F-000000000003 | Other specially calculated or directly designated unresolved targets. |

Calls within a category are not asserted to share identity, ABI, or behavior.

No dependency is assumed to preserve globals, preserve memory, return normally, avoid pointer retention, or own or release memory. A call displaying no arguments does not establish a zero-argument ABI.

## Acceptance examples

These are conditional static criteria, not runtime observations.

1. **Argument-derived bases.** Under 32-bit wrapping arithmetic, third arguments 1 and 0x801 both produce 0x10000 for the low-11-bit-derived region and 0x200000 for the product-derived selector base. This does not establish equivalent complete invocations.

2. **Conditional boundary.** A wide result with low word 0x40000000 does not trigger replacement; low word 1 does. A nonzero high word alone does not trigger replacement.

3. **Unsigned selector.** A selector byte of 0xFF selects destination 0x110, without sign extension.

4. **Captured first stack word.** If the first stack word is 0xF8000000 when captured, its later byte data is 31. If a dependency subsequently changes that stack location to zero and absolute address 1 contains 2 when captured as selector, the represented store still writes 31 to 0x13.

5. **Fresh versus retained selector.** Continuing the preceding conditions, suppose the subsequent calls change absolute address 1 to 9 and the second stack word supplies low byte 0xAB. The second store writes 0xAB to 0x1A. The following four-argument call still receives 2, 4, 2, and 8; the later selector-derived base is 64, not 288.

6. **Converted global reuse.** If evaluation of the global at 0x3C converts to 0x12345678, both specified word stores use that value despite an intervening change to the global. This criterion does not require a four-byte read of the global.

7. **Preserved overwritten store.** The early incoming-word store and its later zero replacement both occur, with dependency calls between them.

8. **Identified dependency.** A bounded input of 15 to the final scaling for F-de87e5a99b91 produces three arguments of 120.

9. **Unmasked remainder.** A retained word of 0x00123400 shifted right eight places and multiplied by eight yields 0x91A0, not 0x1A0.

10. **Termination.** With returning dependencies and successful accesses, execution enters the terminal loop. Its first right-shift-by-eight argument is zero; normal return is not an accepted outcome.

## Uncertainties

The following remain **documented_only**:

- Complete reachability and machine-level control flow.
- Full ABI, hidden incoming state, and unresolved dependency identities.
- Whether wide results are scalar returns or multiword machine state.
- The declaration and underlying access width of the global at 0x3C.
- Address validity, alignment, byte order, and storage meaning.
- Signed-overflow, signed-shift, and character-promotion semantics.
- Ordering between operand evaluations within shared expressions where not separately represented.
- Dependency preservation, errors, pointer retention, and ownership.
- Concurrency, interrupts, and memory-ordering requirements.
- Whether unconditional repetition is intentional.

Encoded-state manipulation is inferred intent only. It resolves none of these unknowns.

## Evidence

This contract uses only the supplied static representation and opaque dependency mapping. No tools, implementation access, runtime execution, or tests were used.

Strong evidence covers explicit access widths, conversions, retained-value reuse, separately represented read/write ordering, arithmetic bounds, dependency arguments, conditional selection, and unconditional repetition.

The missing global declaration prevents a proven access-width claim at 0x3C. The explicit stack-word capture, intervening calls, retained selector, fresh selector read, and later selector-derived arguments establish distinct data lifetimes that cannot be collapsed.

Invalid-instruction, unreachable-region, and overlapping-storage warnings limit conclusions about the complete executable behavior. Acceptance examples describe conditional consequences of represented operations, not observed execution.
