<!-- Trusted provenance: F-4b7cae488f2c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4b7cae488f2c

## Purpose

F-4b7cae488f2c performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by unconditional repetition with no visible normal return.

The supplied static representation establishes access widths, numeric address relationships, captured values, and ordering constraints. It does not establish an application-level purpose. Initialization, reset handling, device control, and record processing are possible interpretations, not behavioral requirements.

Evidence levels used here:

- **Established static evidence:** behavior explicitly represented in the supplied body.
- **Inferred intent:** interpretations not required for acceptance.
- **documented_only:** unresolved matters that cannot be determined from the supplied representation.

No runtime tests have been performed.

## Interface

### Apparent inputs

The represented interface has four input positions and no declared result.

| Position | Represented form | Visible use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use. |
| Second | 32-bit uninterpreted value | No explicit use. |
| Third | Pointer to a signed 16-bit element, also interpreted as a 32-bit numeric address | Supplies addresses, scaled addresses, and stored values. |
| Fourth | 16-bit uninterpreted value | Supplies repeated initial halfword stores. |

Let **P** denote the third input’s numeric address, **V** the fourth input’s bit pattern, and **E** an additional 16-bit entry-state value.

Scaling P forms absolute numeric addresses, not ordinary element offsets from P. No read of the original halfword at P is visible before its overwrite.

### Additional inputs and state

Execution also depends on:

- An entry control-address value determining the first indirect target.
- An additional 32-bit entry-state value used after a left shift by four.
- E, used after a left shift by five.
- Global observations and other memory reads.
- Dependency results, including represented two-word results and secondary outputs.

The apparent four-input interface therefore does not determine the execution trace. The complete calling convention is **documented_only**.

### Outputs, errors, and preconditions

No ordinary return, result object, error code, or success indication is visible. Reaching the final repetition does not imply successful completion.

Uninterrupted execution requires every reached call target to be executable and every reached address to support its represented access width and applicable alignment requirements. This includes numeric address zero, numeric address one, other low addresses, and dependency-produced addresses.

No local validation, null check, error recovery, or rollback is represented. A faulting access or a dependency that does not return can prevent later operations. Such outcomes are not converted into a visible local error result.

## Behavior

### Arithmetic and observation model

Addresses and most arithmetic values are represented as 32 bits. Explicit memory operations include 8-bit reads and writes, 16-bit writes, and 32-bit reads and writes. Some dependency results are represented as 64 bits, with their lower and upper 32-bit portions consumed separately.

Address formulas below use a **32-bit bit-pattern model**: additions, multiplications, and left shifts retain the low 32 bits. This describes apparent target-width behavior; it does not establish portable signed-overflow or signed-shift semantics. Exact instruction behavior remains **documented_only**.

Halfword and byte stores retain their low 16 and low eight bits respectively. Represented unsigned right shifts insert zeros. Endianness and alignment rules are unresolved.

Distinct represented reads remain distinct observations. No equality follows merely because they access the same global or because no local assignment occurs between them. Conversely, a captured observation remains the source of its later represented use; a fresh global read must not replace it.

These are ordering requirements of the supplied representation, not a guarantee of atomicity, synchronization, or a particular hardware memory model.

### Entry calls and initial halfword stores

Four indirect calls occur before the first explicit store:

- The first receives twice P and the additional 32-bit entry value shifted left four.
- The second shows no explicit arguments.
- The third receives twice P in both shown positions.
- The fourth shows no explicit arguments.

The subsequent halfword-store trace is:

| Region | Ordered destinations | Stored values |
|---|---|---|
| Opening stores | Twice P, then P | V, then E shifted left five and narrowed |
| First pair | 128 times P, then 64 times P | V, then E shifted left five and narrowed |
| Next three pairs | 128 times P, then 64 times P | V, then P shifted left seven and narrowed |
| Final four pairs | 128 times P, then 64 times P | Zero, then P shifted left seven and narrowed |

There are eighteen stores in this region. The eight stores to 128 times P comprise four V writes followed by four zero writes. Repeated operations must not be collapsed.

Derived destinations may coincide or overlap. Their final contents depend on the ordered trace and actual mapping, not on an assumption that each formula denotes independent storage.

### Initial global observations and clearing

Call the initial 32-bit global **G-I**. It is read **three separate times**, before the first clear in this region:

| Observation | Retention and use |
|---|---|
| First | Retained for the four later large-scale clears. |
| Second | Captured as the address equal to 32 times this observation. |
| Third | Determines the address equal to 64 times this observation for the first clear. |

The six halfword stores then write zero in this order:

1. At 64 times the third observation.
2. At the previously captured address, 32 times the second observation.
3. At 1,048,576 times the first observation.
4. At 524,288 times the first observation.
5. At 1,048,576 times the first observation again.
6. At 524,288 times the first observation again.

Only the final four stores share the first retained observation. No intervening dependency call is represented among these reads and stores, but equal read values would still require an explicit stability assumption.

### Repeated global zero assignments and call propagation

A separate globally represented region, **G-A**, receives zero at several boundaries throughout the halfword-writing portion.

Its label does not establish reset semantics. Its physical extent and independence from overlapping storage remain unresolved.

Between these assignments, indirect calls receive all-zero argument groups, prior results, and shifted prior results. Some returned quantities are split into lower and upper 32-bit portions and forwarded separately. No local condition interprets a result as success or failure.

Dependencies remain observable operations even when their shown arguments are zero or their results are not subsequently consumed.

### Call-mediated halfword writes

The middle region interleaves dependency calls with groups of halfword stores. Address forms include:

- Twice a call-derived address.
- A call-derived address plus its low 24 bits shifted right fourteen.
- 256 times a call-derived address.
- A returned displacement added to that scaled address.
- An upper result portion shifted left sixteen.

The low-24-bit extraction contributes a **byte displacement**, not a halfword index.

Stored values include zero, captured halfwords, narrowed shifted addresses, and narrowed masked fields. Narrowing is part of the behavior even when it discards every nonzero bit.

Several bases have their low sixteen bits clear because they were formed by a left shift of sixteen. Their narrowed values can therefore be zero without making the associated writes optional.

A later clearing group contains twelve represented halfword stores whose addresses and stored values reduce to zero under the stated bit-pattern model. No null guard is visible. Whether numeric address zero is mapped, faults, or reflects an inaccurate reconstruction is **documented_only**.

Additional halfword-store groups consume secondary dependency outputs as addresses. Those outputs are not established as ordinary declared return values, and their validity is not checked locally.

### Byte destinations and visible layouts

A recurring byte operation reads an unsigned selector from a derived address and writes at the **absolute numeric address selector plus seventeen**. This destination ranges from 17 through 272 inclusive.

It is not an offset within the selector’s source object. A later selector read may observe another value and select another destination, including after intervening dependency calls.

Byte values include zero, low bytes of shifted results or word reads, and narrowed high-order fields. Where a selector read and word read appear within one store expression, their mutual evaluation order is not established; both precede the resulting store. Separately captured reads retain their represented earlier position.

Word stores repeatedly use scaled bases plus twenty. Their scaling factors differ, and no common record type is established.

Other accesses expose words at offsets zero and four, an address passed at offset twelve, bytes at offsets one and seventeen, and a separate byte at offset twenty-eight. These establish widths and offsets only—not record sizes, ownership, or field meanings.

Two groups each write a derived byte at offset seventeen before writing a byte at offset one. Elsewhere, the same derived offset-seventeen byte is set to eight and later five, with calls between those writes.

### Distinct observations of G-B

**G-B** is represented through 32-bit values. Its explicit assignments and reads must be distinguished.

**First zero assignment and retained read.** G-B is first assigned an expression that evaluates to zero. Much later, after numerous calls and stores, one read is captured. That observation survives intervening dependency calls and is subsequently shifted left five for a 32-bit store at a call-derived address equal to four times a returned value plus twenty.

That store uses the captured observation, not a reread at the store boundary.

**Second zero assignment and retained read.** Later, G-B is explicitly assigned zero again. A group of five calls follows, then a call-derived word location is cleared. Only after that clear is G-B read again and captured.

This second observation is retained across further calls and supplies:

- Its low byte to a destination obtained from a fresh destination-global read.
- Its value shifted left two in dependency arguments.
- Its unsigned value shifted right six in another dependency argument list.
- Its unsigned value shifted right twenty-two, narrowed to a byte, for another destination-global-directed write.

The preceding zero assignment does not prove this observation equals zero: calls and potentially aliased stores intervene.

**Subsequent fresh read.** After additional calls, a word is loaded using the last captured destination-global observation scaled by 64. That loaded word is stored at four times itself plus twenty. G-B is then read afresh, and 33,554,432 times this fresh observation is retained as a separate destination base.

After more calls, the previously loaded word is stored at that retained base plus twenty. Neither earlier G-B observation substitutes for this fresh read. Changes after capture do not redirect this pending store.

### Destination-global observations

Call the destination-related global **G-D**. Its declared storage width and extension behavior are unresolved, but three separate reads and their uses are explicit.

| Read | Established uses |
|---|---|
| First | Captured as an unsigned 32-bit value and used directly for a zero-byte destination at that value plus seventeen. It also supplies dependency arguments before a later selector read at twice the captured value plus one. |
| Second | Read directly in the destination expression for the low-byte write using G-B’s second captured observation. |
| Third | Read after intervening calls, captured as an unsigned 32-bit value, and used for the byte destination carrying G-B’s captured high-order field. |

The third captured G-D value survives another call group and subsequently determines the address of a **32-bit load at 64 times that value**.

These destinations use the global observations directly. They do not add an unrepresented selector-byte read through G-D. The first and third captures are not interchangeable, and the later word load does not reread G-D.

### Separate word reads at numeric address 68

The globally represented word at numeric address 68 has three distinct direct read sites:

- After the derived offset-seventeen byte is set to eight, the word is read for a dependency’s argument list.
- After intervening calls and the byte’s assignment to five, the word is read again for another dependency argument list.
- Much later, after additional calls and stores, the word is read again as the value for a 32-bit store at eight times a current returned value plus twenty.

No constant-value or capture-reuse assumption connects these observations.

After the third direct read and store, the current returned value is masked to its low thirty bits and shifted right twenty. Following further calls, a fresh word is read at **68 plus that extracted field** and written to another call-derived word destination.

The field ranges from zero through 1,023. Its address can therefore equal 68, or overlap that word at a nonzero byte displacement. This remains a fresh read, not reuse of the third direct observation. It may also be unaligned.

### Later global assignment and unconditional repetition

A further region, **G-C**, receives an unsigned 32-bit dependency result shifted right eighteen. The assigned value lies between zero and 16,383 inclusive. Dependencies and aliasing may subsequently change its storage.

Before the final repetition, other word stores propagate zero or captured scaled values. Two selector-directed zero writes separately read numeric address one. One captured selector is also propagated into a word store whose destination depends on a secondary output.

Immediately before repetition, a fresh selector is read from numeric address one and receives the low byte of a captured result shifted left two at selector plus seventeen.

Each iteration contains ten ordered indirect calls, in two groups of five, separated by another selector read from address one and a byte write:

- The first group begins with the current leading value and the most recently captured selector shifted left eighteen.
- The intervening byte write uses the freshly read selector plus seventeen.
- The second group begins with a value derived from the first group’s final result shifted left two.
- The second group’s final result, shifted left two, supplies the next iteration’s leading value.

For the first in-loop byte write, the value is the pre-loop shifted result unsigned-right-shifted twenty-two and narrowed to eight bits. Its retained source is then explicitly replaced by zero, so all later iterations write zero for this operation.

Selectors continue to be reread and can redirect consecutive writes. No exit condition or return is visible.

## Side effects

Established effects are the represented calls and memory accesses, including repeated stores, fresh global reads, low-address accesses, and the final continuing call/write sequence.

No local ownership transfer, allocation, release, rollback, locking, reentrancy guarantee, or thread-safety guarantee is established.

Dependency contracts are unknown. Calls must not be assumed pure, globally preserving, memory-preserving, or responsible for releasing passed addresses. Captured-value behavior does not imply that the underlying global storage remains unchanged.

Memory-mapped device behavior is an inferred possibility, not an established interpretation.

## Dependencies

Only F-4b7cae488f2c has a verified identity in the supplied dependency map. The following are document-local opaque references, not verified distinct targets:

| Reference | Represented role |
|---|---|
| F-U01 | First target derived from entry control state. |
| F-U02 | Later targets formed from embedded control-address values and displacements. |
| F-U03 | Calls producing represented lower and upper result portions. |
| F-U04 | Calls associated with secondary outputs subsequently consumed. |

These categories can overlap or contain multiple actual targets. Similar displacements do not establish target identity.

Argument meanings, result conventions, ownership, global mutation, failure modes, and termination for every category are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial ordering and narrowing.** With returning dependencies and accessible destinations, V is written to twice P before P is overwritten. If E is 0x0800, its shift-left-five halfword stores write zero. All repeated initial stores remain present.

2. **Three initial global observations.** If G-I’s reads yield one, two, and three respectively, the clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. One shared snapshot would produce a different trace.

3. **First G-B capture.** If its first retained read yields three and later calls change G-B to nine, the eventual shift-left-five word store writes 96, not 288.

4. **Second G-B capture versus fresh read.** If the second retained observation is 0x00800003, its two described byte values are three and two. If the subsequent fresh G-B read is five, its separate word-store destination is 167,772,180 under 32-bit arithmetic.

5. **G-D retention.** If its third observation is four and later calls change G-D to nine, the subsequent scaled word load still uses numeric address 256, not 576. Its associated byte destination is twenty-one.

6. **Address-68 observations.** If the first two direct reads yield different words, their respective dependency argument lists receive those different observations. If the later extracted address field is zero, the derived word read revisits address 68 rather than reusing an earlier captured word.

7. **Selector rereading.** Selectors three and nine direct writes to addresses twenty and twenty-six. A selector of 255 directs a write to address 272.

8. **Aliasing and faults.** Coincident destinations follow the ordered access trace. A reached zero-address fault does not require validation, skipping, rollback, or ordinary completion.

9. **G-C and repetition.** A relevant result of 0xffffffff assigns 0x3fff to G-C. If the final region remains executable, it does not return; only the first in-loop byte write can use the captured nonzero source.

## Uncertainties

The following remain **documented_only**:

- Complete callable boundary, entry-state requirements, and calling convention.
- Actual indirect target identities and dependency contracts.
- Whether represented paired outputs are one 64-bit result or separate register outputs.
- Exact signed arithmetic, endianness, alignment, atomicity, and memory-model behavior.
- Physical layouts and overlap relationships of globally represented storage, especially G-A and G-D.
- Validity of low-address accesses and dependency-produced addresses.
- Allocation extents, ownership, and application-level field meanings.
- Accuracy and completeness of the recovered control flow.

These uncertainties do not erase explicit read multiplicity, access widths, ordering, or capture relationships.

## Evidence

This contract uses the supplied static body. No dependency bodies, machine instructions, runtime traces, or external documentation were available.

The represented accesses support the three initial G-I observations, three G-B captures with different uses, three G-D observations, separate reads at numeric address 68, and final unconditional repetition. Arithmetic ranges are deductions from represented widths under the stated bit-pattern model.

The supplied material reports omitted unreachable regions and overlapping global symbols. Those reports limit confidence in reconstruction and storage declarations; they do not independently establish runtime behavior.

No runtime tests have been performed. No snapshot hash or externally verified provenance is asserted.
