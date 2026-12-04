<!-- Trusted provenance: F-9e42aa979dcf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9e42aa979dcf

## Purpose

F-9e42aa979dcf performs an ordered sequence of indirect calls, memory reads, and byte, halfword, word, and global writes, then enters an unconditional repeating call-and-write cycle. The supplied representation contains no normal return.

Its behavior depends on more than its four declared arguments: incoming execution state, indirect-call results, secondary output channels, global reads, and memory reached through calculated addresses all contribute.

**Inferred intent:** repeated clearing and small status-like writes suggest initialization or control-state manipulation. No device identity, reset protocol, ownership model, or successful initialization condition is established.

This is a static behavioral contract. Arithmetic conclusions that require an assumed machine interpretation are explicitly conditional. Unresolved behavior remains **documented_only**.

## Interface

### Declared arguments and result

| Argument | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body expression uses it. |
| Second | 32-bit opaque value | No explicit body expression uses it. |
| Third | Pointer to 16-bit storage | Supplies numeric address operands and shifted values, not merely a conventional pointed-to object. |
| Fourth | 16-bit opaque value | Supplies repeated early halfword stores. |

No return value is declared. If preceding calls and accesses complete, execution reaches the terminal loop rather than returning.

The lack of explicit uses of the first two arguments does not prove that indirect dependencies cannot observe their incoming machine-level representation.

### Additional execution inputs

The body also consumes:

- An incoming continuation-related value selecting the first indirect call.
- An incoming byte used in two early stores.
- Another incoming value shifted left by four for an early call argument.
- Ordinary call results, including results represented as 64 bits.
- Secondary call-output values used as addresses or integer operands.
- Global and indirectly addressed memory contents.

Their initialization, calling-convention meaning, and preservation rules are **documented_only**.

### Widths, addresses, and layout

Explicit memory operations include 8-bit, 16-bit, and 32-bit accesses. Results represented as 64 bits are separated into low and high 32-bit components.

The apparent address model is 32-bit. Numerical address scaling is not pointer-element indexing. For example, multiplying the third argument’s numeric address by 128 does not mean advancing by 128 halfwords.

Recurring access shapes include:

- Unsigned byte loads at a calculated base plus 1.
- Byte stores at a loaded selector value plus 17.
- Word accesses at calculated addresses plus 20.
- A direct byte store at a calculated base plus 28.
- Word groups with reads at offsets 0 and 4 and an address passed to a call at offset 12.

These shapes do not establish one shared structure type.

For discussion, **address-generating global**, **reset storage**, **reset-selector global**, **bookkeeping global**, and **supervisor-related global** are descriptive roles, not verified semantic names or guarantees of disjoint storage. The reset-selector read width is not independently resolved by its conversion to a 32-bit operand.

### Preconditions

Every reached indirect target and memory access must be valid in the actual environment. No visible validation establishes validity.

A valid third-argument pointer is insufficient: multiplied addresses, low numeric addresses, globals, and call-derived pointers must also support their respective accesses.

Allocation bounds, alignment policy, byte order, aliasing restrictions, and memory-mapping behavior are **documented_only**. No atomicity or synchronization guarantee is established.

## Behavior

### Call prefix and early byte writes

The prefix contains many ordered indirect calls. Selected 32-bit results are shifted left by two and passed onward. At two points, the incoming byte is stored at an address formed by shifting a call result left by three. Each store precedes a call receiving two copies of that result shifted left by fourteen.

Later prefix calls receive numeric forms of the third argument shifted left by one. Another argument incorporates the additional incoming value shifted left by four.

Calls may have externally visible effects. The intervening byte stores cannot be deferred or treated as final-state-only updates. No success check, rollback, or error interpretation appears.

### Third-argument halfword stores

An uninterrupted group performs eighteen halfword stores:

- One store of the fourth argument at twice the third argument’s copied numeric address.
- One store at the copied address itself, containing the low sixteen bits of the original third-argument address shifted left by fifteen.
- Eight alternating pairs at 128 times and 64 times another retained copy of that address.

For the first four pairs, the 128-times destination receives the fourth argument. For the final four pairs, it receives zero.

The first companion store at the 64-times destination receives the earlier fifteen-bit-shift value. The remaining seven receive the low sixteen bits of the copied address shifted left by seven.

These are separate ordered stores, even when destinations overlap or later writes overwrite earlier data.

### Three address-global reads and six clears

The address-generating 32-bit global is read **three separate times**, before the six halfword zero stores. Their order and retained dependencies are:

| Read order | Use |
|---|---|
| First | Retained for the final four stores. |
| Second | Determines the destination at 32 times this read’s value. |
| Third | Determines the initial destination at 64 times this read’s value. |

The stores occur in a different dependency order:

1. Zero at 64 times the **third** value.
2. Zero at 32 times the **second** value.
3. Two alternating pairs of zeros at 1,048,576 times and 524,288 times the **first** value.

No call intervenes in this read-and-store group. Nevertheless, the representation specifies three reads, not one cached sample. Their equality is not a contract requirement.

Reset storage is then assigned zero. Calls follow, and further explicit zero assignments occur between later call groups. Arguments include literal zeros, earlier results shifted left by eight, and duplicated results. No success result gates continuation.

### Result-driven halfword groups

The middle phase repeatedly obtains results represented as 64 bits and forwards their low and high 32-bit halves. High halves shifted left by sixteen supply several address-like bases.

Destinations include twice a derived base, the base itself, 256 times the base, and the base plus an unsigned adjustment obtained by masking the base to 24 bits and shifting right by fourteen.

Several groups first store at a call-produced offset added to the 256-times destination, then store at the unadjusted 256-times destination. That order matters if addresses alias.

Data includes zero, truncated shifted addresses, retained halfwords from preceding groups, and a masked-right-shift-derived value subsequently shifted left by fifteen. Under 32-bit bit-vector arithmetic, a base formed by a sixteen-bit left shift has zero low halfword; further left shifts preserve that property. This does **not** automatically make values involving intervening right shifts zero.

The phase ends with additional halfword updates derived from a call result and transformed address components, followed by another reset-storage zero assignment.

### Literal-zero and secondary-output clears

A later group establishes zero-valued address operands and performs twelve halfword zero stores without intervening calls. Under the apparent numeric-address interpretation, every store targets address zero. This is not a twelve-element array clear.

The body does not test for null or provide fallback behavior.

Subsequent calls produce destinations through ordinary and secondary output channels. Halfword zeros are written at those destinations and their numerically doubled forms; several pairs repeat. The last such group also assigns zero-derived data to the bookkeeping global.

### Selector-based byte updates and word bookkeeping

A recurring update reads an unsigned byte at a calculated base plus 1 and stores a byte at the loaded value plus 17. The destination is therefore in the numeric range 17 through 272. It is not the original base plus that range.

Nonzero data often comes from the low byte of a shifted call result or a 32-bit memory value. Later stores often clear a selector-derived destination, but calls and fresh selector reads intervene. They need not clear the location previously written.

The word operations use varied address transformations: four-times scaling, sixteen-times scaling, and larger shifts. They cannot be normalized into one array traversal.

Other established operations include paired direct byte writes at offsets 17 and 1, word reads feeding further addresses, and a byte write at offset 28. A later word-group operation reads offsets 0 and 4 and passes an address twelve bytes into that group to a dependency.

### Reset-selector samples

Three separate reads of the reset-selector global have distinct roles:

| Sample | Dependency |
|---|---|
| Earlier sample | Immediately selects a byte-clear destination at the sampled value plus 17. The retained value subsequently supplies duplicated call arguments, a left-shift-by-two argument, and the address component for a byte load at twice that value plus 1. That loaded byte selects another clear destination. |
| Later sample | Selects the direct destination for a byte write containing the low byte of a retained bookkeeping-global sample. |
| Following fresh sample | Selects the destination for the retained bookkeeping value shifted right by twenty-two and truncated to a byte. This same selector sample is retained across further calls and supplies the base for a word read at 64 times its value. |

The later samples are not byte-selector lookups through a base-plus-one address: they directly read the global and add seventeen for the byte-store destination.

Intervening calls prevent substituting one cached selector for these reads. Earlier zero assignments to reset storage do not prove these samples are zero or that the two storage roles are independent.

### Bookkeeping-global read timing

The bookkeeping global’s uses require distinct observations, not merely a statement that calls may modify it.

Its initial assignment is zero-derived. Much later, the **first subsequent read** occurs after a result-driven word store and before another call group. The sampled value is retained across those calls, then shifted left by five for a word store at a newly call-derived four-times-scaled destination plus twenty.

Later, the bookkeeping global is explicitly assigned zero. Several calls execute, followed by a word-zero store at another call-derived destination plus twenty. Only then is the global read again.

This **post-clear sample** is retained across subsequent calls. It supplies:

- The low byte written using the later reset-selector sample.
- A call argument shifted left by two.
- A call argument shifted right by six.
- A byte containing bits twenty-two through twenty-nine, written using the following fresh reset-selector sample.

After further calls, a word is read at 64 times that last retained reset-selector value. The loaded word is stored at four times its own numeric value plus twenty.

A **further fresh bookkeeping-global read** is then multiplied by 33,554,432. That calculated destination is retained across another call group. The previously loaded word is subsequently stored at the retained destination plus twenty.

Neither post-clear sample is guaranteed zero. The fresh destination-generating read is not interchangeable with the earlier retained data sample.

### Three fixed-address word reads

The body reads a 32-bit word at numeric address **0x44 three separate times**:

1. After reading a word through a retained base, shifting it left by ten, and writing byte 8 at that base plus seventeen, the first 0x44 read supplies an argument to a call.
2. Calls intervene. Byte 5 is written at the same retained base plus seventeen. A second 0x44 read supplies an argument to a distinct call.
3. Much later, a third 0x44 read supplies the data for a word store at eight times a call result plus twenty.

The three values need not agree.

After the third read and store, a retained transformation of that call result determines a **different word read**: the result is masked to its low thirty bits, shifted right by twenty, and added to 0x44. This computed offset ranges from 0 through 1,023 under the represented unsigned arithmetic.

Calls occur before that computed-address read. Its value is stored at a new call-derived four-times-scaled destination plus twenty. It must not be replaced by any fixed-address sample, even if the computed offset happens to be zero.

### Late state and terminal cycle

A late unsigned 32-bit call result is shifted right by eighteen and stored to the supervisor-related global, then supplied to further calls. The stored value lies between 0 and 16,383. Its subsequent unsigned right shift by nineteen is necessarily zero.

Additional selector clears read numeric address one because their retained base calculation is zero. A later call result undergoes another unsigned right shift by eighteen, without establishing a second store to the supervisor-related global.

After further word stores and calls, a pre-loop byte-selector read also targets numeric address one. Its selected destination receives the low byte of a call result shifted left by two.

The unconditional loop then:

- Passes retained shifted-result data and the previously sampled selector shifted left by eighteen to a call sequence.
- Freshly reads the selector byte at numeric address one.
- Writes at that selector plus seventeen.
- Executes further calls and acquires the next result, shifted left by two for the next iteration.

The first loop-body write contains bits twenty-two through twenty-nine of the retained pre-loop shifted value. Its data source is explicitly set to zero at the end of that iteration. From the second iteration onward, this particular write supplies zero.

Each fresh selector also feeds the following iteration’s call argument. No exit, timeout, completion notification, or normal return appears.

## Side effects

Direct effects comprise ordered memory reads and writes plus global assignments. Repeated reads and overwritten stores remain part of the represented behavior; final memory contents alone do not characterize the operation.

Dependencies may independently alter globals, selector bytes, reachable storage, or resources. No global-preservation guarantee is available.

No explicit allocation, deallocation, reference counting, or ownership transfer is established for the body. Dependency ownership and retention behavior are **documented_only**.

There is no visible error-reporting or recovery channel. A non-returning call or failed access can prevent later events. Prior effects are not rolled back. Platform fault behavior, reentrancy, and thread safety remain unresolved.

## Dependencies

Only F-9e42aa979dcf has a supplied verified opaque function ID. No identity is established for an individual indirect dependency, so this contract assigns none.

Unresolved dependencies include the entry-state-selected call, computed-target calls, producers of ordinary and split-width results, and producers of secondary output values.

Their signatures, identity relationships, complete argument contracts, memory effects, ownership behavior, failure behavior, and return guarantees are **documented_only**. Similar target expressions do not establish identical callees.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Distinct address-global samples

**Given:** the three ordered reads produce 1, 2, and 3; arithmetic and accesses are valid.

**Expected:** the six halfword-zero destinations, in order, are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Using one sampled value for all six is incorrect.

### Early halfword order

**Given:** the fourth argument is 0xABCD and the input-dependent group completes.

**Expected:** four writes of 0xABCD to the 128-times destination precede four zero writes there, alternating with the companion stores. Final contents alone are insufficient evidence.

### Zero-address group

**Given:** numeric address zero supports the represented halfword accesses.

**Expected:** twelve distinct halfword-zero stores target zero, without intervening calls.

### Selector interpretation

**Given:** an unsigned selector-byte load returns 200.

**Expected:** its associated byte store targets numeric address 217, not the original selector base plus 217.

### Independent fixed-word samples

**Given:** the three reads at 0x44 return different values.

**Expected:** the first two values reach their respective calls; the third supplies the later eight-times-scaled word store. The subsequent computed-offset read observes memory anew.

### Retained bookkeeping and fresh selector values

**Given:** the post-clear bookkeeping sample is 0x12C000AB; the next two reset-selector samples are 40 and 50.

**Expected:** byte 0xAB is stored at address 57; byte 0x4B is later stored at address 67. The subsequent 64-times word read uses address 3,200, regardless of later selector-global changes.

If the further bookkeeping read returns 3, its later word-store destination is 100,663,316 under valid 32-bit arithmetic. It does not use the earlier data sample to choose that destination.

### Terminal behavior

**Given:** every call returns and all accesses remain valid.

**Expected:** selectors are reread from numeric address one; destinations may change. From the second loop iteration onward, the identified loop-body write supplies zero. No normal completion occurs.

## Uncertainties

The following remain **documented_only**:

- Completeness and authenticity of the represented function boundary and control flow.
- Indirect-target validity, calling convention, hidden inputs, and secondary-output semantics.
- Signed overflow, signed shifts, pointer conversions, and arithmetic wrapping.
- Global widths not established by explicit accesses, and global overlap relationships.
- Alignment, byte order, low-address mappings, and externally changing memory.
- Dependency preservation, allocation, release, retention, and failure behavior.
- Whether the terminal loop reflects intended operation or a representation artifact.

No successful initialization, safe null handling, sample equality, or eventual return is implied.

## Evidence

Evidence consists solely of the supplied static representation. Established observations include access widths, displayed ordering, the three address-global reads, three fixed-address reads at 0x44, distinct reset-selector samples, bookkeeping retention dependencies, truncations, split-width results, explicit zero assignments, and the unconditional terminal loop.

Warnings concerning omitted unreachable regions and overlapping global storage limit completeness and layout conclusions. They do not establish behavior for omitted regions.

Arithmetic examples are conditional where signed or pointer semantics remain unresolved. Initialization-related meaning is inferred intent only. No runtime tests have been performed.
