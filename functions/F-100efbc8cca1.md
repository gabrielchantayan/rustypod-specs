<!-- Trusted provenance: F-100efbc8cca1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-100efbc8cca1

## Purpose

F-100efbc8cca1 performs an ordered sequence of indirect calls, memory reads, narrow writes, and shared-state updates, followed by unconditional repetition of a call-and-byte-write sequence.

No domain-level purpose is established. Reset, initialization, and device configuration are possible interpretations, not contractual semantics. Labels attached to storage do not establish hardware behavior.

The established boundary is:

- Four explicit arguments are represented, with additional dependencies on incoming machine state.
- Input addresses, dependency results, shared values, and memory contents participate in address calculations.
- Reads of the same location at different points are distinct observations.
- Earlier effects are not rolled back.
- If execution reaches the terminal repetition and subsequent operations complete normally, the function does not return.

This is a static behavioral contract. It does not establish that the supplied representation accurately recovers the executable’s calling convention or arithmetic model.

## Interface

### Explicit inputs

| Argument | Represented width | Established use |
|---|---|---|
| First | 32 bits | No visible direct use |
| Second | 32 bits | No visible direct use |
| Third | Pointer-shaped value addressing signed 16-bit storage; repeatedly converted to a signed 32-bit integer | Direct write destination, numeric address scaling, and call arguments |
| Fourth | 16 bits | Initial halfword stores |

The third argument is not established as a buffer, array, handle, or index. A writable two-byte object at that address is insufficient: numerous other destinations are calculated from its numeric address.

The function does not visibly read the original halfword at the third argument before overwriting it. Lack of direct use of the first two arguments does not prove irrelevance under an unverified calling convention.

### Implicit inputs

Early behavior also depends on:

- An incoming 32-bit quantity shifted left by four.
- An incoming signed 16-bit quantity shifted left by five.
- Incoming control-address state determining the first indirect target.
- Additional register-associated outputs consumed after later calls.

Their acquisition, validity, and complete calling-convention requirements are **documented_only**.

### Completion and preconditions

No explicit return value or normal return path is represented. Outputs are memory effects and calls, not a structured success result.

For execution through a particular prefix, every reached target must be callable, and every reached memory location must support the represented access width. Arithmetic, pointer conversions, alignment, permissions, and any device-specific requirements must be valid under the actual environment.

There are no visible null, bounds, capacity, overlap, or permission checks. No checked failure result, exception handler, retry, or rollback is established.

## Behavior

### Widths, arithmetic, and storage terminology

Visible operations use 8-, 16-, 32-, and represented 64-bit quantities. Narrow stores retain only the destination-width portion of the value. A four-byte source read remains four bytes even when only its low byte is stored.

Represented 64-bit results are consumed as separate low and high 32-bit halves. This establishes data dependencies, not a verified return ABI.

Unsigned right shifts are logical. Masking a 32-bit value to its low 30 bits and shifting right by 20 produces a ten-bit field. An unsigned 32-bit value shifted right by 18 has at most fourteen significant bits; shifting that result right by 19 yields zero.

Signed address conversions, left shifts, and multiplications have unresolved overflow semantics. Fixed-width reductions below are conditional on a bit-vector interpretation, not an unconditional promise of wrapping arithmetic.

The following neutral storage roles distinguish shared accesses:

- **Shared scalar:** explicitly read as 32 bits for the early six-store clearing sequence.
- **Reset cell:** receives five explicit zero assignments. Its store width is not independently established.
- **Working word:** accessed as a 32-bit quantity, with two zero assignments and three separate reads.
- **Shared selector:** separately read three times and used numerically as an address component. Its storage width and extension rule are unresolved; it is not established to be an 8-bit selector.
- **Shifted-result cell:** receives an unsigned call result shifted right by 18.

These roles do not prove independent storage. The supplied material reports overlapping shared symbols.

### Entry calls and initial halfword writes

Four indirect calls precede the first direct write. Their visible argument lists are, in order:

1. Twice the third-argument address, and the implicit 32-bit entry quantity shifted left by four.
2. No explicit arguments.
3. Twice the third-argument address in both positions.
4. No explicit arguments.

No direct memory write by this function precedes them. Dependency effects remain unknown.

Let “input address” mean the numeric third-argument address. The initial direct stores are all 16 bits:

| Order | Destination | Value |
|---|---|---|
| 1 | Twice the input address | Fourth argument |
| 2 | Input address | Narrowed implicit signed entry quantity shifted left by five |
| 3 | 128 times the input address | Fourth argument |
| 4 | 64 times the input address | Narrowed implicit signed entry quantity shifted left by five |
| 5–10 | Three pairs, each at 128 times then 64 times the input address | Fourth argument, then narrowed input address shifted left by seven |
| 11–18 | Four pairs at those same destinations | Zero, then narrowed input address shifted left by seven |

These are absolute numeric address calculations, not established object-relative offsets. Repeated stores remain distinct events even when their values match.

### Three-sample shared-scalar clearing

The next region performs **three separate 32-bit reads** of the shared scalar before the six zero stores:

1. The first sample is retained for the last four destination calculations.
2. The second sample determines the second store’s destination.
3. The third sample determines the first store’s destination.

There is no intervening indirect call between these three reads. Nevertheless, they are separate evaluations; shared-state stability is not guaranteed.

The subsequent 16-bit zero stores occur in this order:

| Store | Destination |
|---|---|
| 1 | Third sample multiplied by 64 |
| 2 | Second sample multiplied by 32 |
| 3 | First sample multiplied by 1,048,576 |
| 4 | First sample multiplied by 524,288 |
| 5 | Same destination calculation as store 3 |
| 6 | Same destination calculation as store 4 |

A single cached sample is not an equivalent access contract.

### Five reset-cell assignments

The five explicit zero assignments to the reset cell occur at distinct phase boundaries:

1. Immediately after the six shared-scalar-derived halfword stores.
2. After four further calls, including a four-zero-argument call and a two-zero-argument call.
3. After the following call sequence that propagates scalar results through shifted and zero-filled argument lists, before the extended two-part-result processing.
4. After the extended call-mediated halfword region and its final scaled-address clears.
5. After a later zero-derived region containing twelve direct halfword zero stores, before the next two-part-result call sequence.

Calls separate these assignments. Neither unchanged reset-cell contents between assignments nor zero contents at later times may be assumed.

### Call-mediated halfword processing

The extended halfword region propagates dependency results, result halves, and shifted addresses through further calls. Several bases come from a result half shifted left by sixteen.

Destination forms include twice a derived base, the base itself, and the base plus its low 24 bits shifted right by fourteen. Other stores target 256 times a base, sometimes with an additional call-result displacement.

Groups preserve previously narrowed values across calls and write combinations of zero, shifted-address fragments, and prior results. A masked ten-bit field shifted left by fifteen, then narrowed to sixteen bits, retains only the field’s lowest bit in bit fifteen under bit-vector semantics.

The region ends with additional halfword writes through an extracted address, repeated writes at a retained base and twice that base, and four zero stores alternating between two destinations scaled from the base’s unsigned upper half.

Arithmetic reductions do not remove access events. A derived value with zero low sixteen bits may still cause an observable halfword zero store.

### Zero-derived accesses and selector processing

A later region explicitly sets working quantities to zero, passes zero-derived arguments through calls, and performs twelve halfword zero writes. Under the literal address calculations, all twelve destinations are address zero.

Subsequent halfword clears use returned addresses and additional register-associated address outputs. Their validity is not established.

The long byte-and-word region combines:

- Unsigned byte reads from calculated addresses, frequently with displacement one.
- Byte writes at the read byte’s numeric value plus seventeen.
- Four-byte reads whose low byte is subsequently stored.
- Four-byte field writes at calculated addresses plus twenty.
- Calls between writes, rereads, and later clears.

An actual unsigned byte selector produces a destination between addresses 17 and 272. That range does **not** apply automatically to the shared selector, whose width is unresolved.

A selector reread after calls supplies a new observation. A later zero write need not clear the destination used by an earlier nonzero write.

### Working-word samples and consumers

The working word has this explicit access sequence:

1. **First zero assignment.** This follows the final register-associated halfword-clear group and precedes the long selector-processing region.
2. **First read.** Much later, after a calculated 32-bit field write, the function samples the working word before intervening calls. The retained sample, shifted left by five, is subsequently stored as 32 bits at a new call-derived address multiplied by four plus twenty.
3. **Second zero assignment.** After further byte processing through memory-derived layouts, the function writes zero to the working word again.
4. **Second read.** Calls intervene after that assignment. The function then clears a call-derived 32-bit field and reads the working word afresh. This retained unsigned sample supplies:
   - A later low-byte write through a fresh shared-selector destination.
   - A call argument shifted left by two.
   - A later call argument shifted right by six.
   - A later high-field byte write using the sample shifted right by 22.
5. **Third read.** After the high-field write and further calls, the function reads the working word again. This fresh sample, multiplied by 33,554,432, supplies the base for a subsequent 32-bit destination with displacement twenty.

The second and third reads are not interchangeable. Neither is guaranteed zero merely because an earlier explicit assignment stored zero.

### Three shared-selector reads

The shared selector is independently sampled at three points:

| Sample | Immediate consumer | Retained consumers |
|---|---|---|
| First | Byte zero at sample plus seventeen | Later call arguments using the sample directly and shifted left by two; after more calls, a byte read at twice the sample plus one |
| Second | Low byte of the second working-word sample at sample plus seventeen | No retained use established before replacement by the third sample |
| Third | Low byte of the second working-word sample shifted right by 22, at sample plus seventeen | After further calls, a 32-bit read at 64 times this retained selector sample |

The second and third samples occur after the working word’s second assignment and fresh reload. Calls separate them.

The word read through 64 times the third selector sample supplies a value that is stored at four times itself plus twenty and passed to later calls. That value is also stored at the destination derived from the **third working-word read**. This joins two distinct shared-state dependencies; it does not justify substituting an earlier selector or working-word sample.

### Literal-address word inputs

There are three distinct 32-bit reads at literal address **0x44**, plus a later field-derived read:

1. The function reads a word through a retained base, shifts it left by ten, and writes byte value eight at that base plus seventeen. A subsequent three-argument call receives a freshly read 32-bit value from 0x44 as its second argument.
2. After intervening calls, the function writes byte value five at the retained base plus seventeen. The next two-argument call receives another fresh 32-bit read from 0x44 as its second argument.
3. Much later, a new unsigned call result determines a destination at eight times that result plus twenty. A third fresh 32-bit read from 0x44 is stored there.

The third call result also supplies an extracted field: its low 30 bits shifted right by twenty. Following further calls, the function reads 32 bits at **that field plus 0x44**, storing the value at another call-derived destination multiplied by four plus twenty.

The field ranges from zero to 1023, so this last source address ranges from 0x44 to 0x443. It may coincide with 0x44 when the field is zero, but remains a separately evaluated read. None of these observations may be cached across intervening calls.

### Remaining transitions and terminal repetition

Other established effects include ordered byte writes at base plus seventeen and then base plus one, memory-derived word reads at byte displacements zero and four, and call arguments addressing twelve bytes past a calculated word base. These access patterns do not establish a complete record type.

Near the end, an unsigned call result shifted right by eighteen is assigned to the shifted-result cell. Further calls, byte clears, and calculated word stores follow. Additional register-associated output determines one word destination; its acquisition remains unresolved.

Before terminal repetition, the function obtains a call-derived quantity shifted left by two, reads an unsigned byte at literal address one, and stores the shifted quantity’s low byte at that selector plus seventeen.

Each repetition contains two five-call groups, with one byte reread and write between them. The first group receives the current shifted quantity and the retained selector shifted left by eighteen. The byte reread again uses literal address one. Its destination receives the retained initial shifted quantity shifted right by 22 and narrowed to eight bits.

The second group produces the next shifted call-derived quantity. The retained quantity supplying the high-field byte write is then set to zero. Consequently, the first in-loop byte write may be nonzero; every later in-loop byte write is zero if execution continues as represented. There is no exit condition.

## Side effects

Direct writes have widths of 8, 16, and 32 bits where established. Targets include input-derived, shared-state-derived, dependency-derived, memory-derived, and literal low addresses.

Accesses may alias. Distinct shared roles do not imply disjoint storage, and calculated writes may affect later reads.

No allocation, release, ownership transfer, or lifetime guarantee is established. Dependencies receiving pointer-shaped values may mutate, retain, or release associated storage; later reuse does not prove preservation.

Atomicity, volatile semantics, synchronization, concurrency safety, reentrancy, and device ordering are **documented_only**. The access ordering described here must remain distinguishable wherever the execution environment observes it.

## Dependencies

F-100efbc8cca1 is the only supplied opaque function ID. No independently identified opaque IDs are available for its indirect dependencies; their identities remain **documented_only**.

The dependency surface includes zero through four explicit arguments, unused results, scalar results, represented two-part results, and additional register-associated outputs.

No dependency is established to preserve globals, preserve memory ownership, terminate normally, avoid reentry, or obey a verified ABI. Similar target calculations do not establish identical callees.

## Acceptance examples

These are conditional static examples, not executed tests.

### Three early samples

Assume valid arithmetic and accessible destinations. If the shared scalar’s three reads yield one, two, and three, respectively, the six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Replacing all three reads with one fails this access contract.

### Initial write order

Assume initial calls return and scaled destinations are valid. The first direct halfword store targets twice the input address; the second targets the input address. All eighteen initial stores remain represented even when values match.

### Working word changes after clearing

Assume a dependency changes the working word after its second zero assignment. The second sample observes that later value. If it changes again before the third read, the later destination calculation uses the third sample, not the retained second sample.

### Shared selector changes

Assume the three shared-selector samples are three, nine, and twelve. Their immediate byte destinations are 20, 26, and 29. The later retained-selector word read uses address 768, subject to valid arithmetic and access.

### Independent 0x44 observations

Assume the three literal-address reads yield distinct words. The two calls receive their respective observations, and the later calculated store receives the third. The field-derived read remains fresh even if its field is zero.

### Full-width source and narrowing

If an accessible 32-bit source has low byte 171, a corresponding byte destination receives 171. Accessibility of only the source’s first byte is insufficient.

### Terminal high-field write

If the retained initial shifted quantity is hexadecimal 00400000, the first in-loop high-field byte write stores one. Later iterations store zero. Selector destinations may still change on each reread.

### Invalid access

If a calculated address is inaccessible, no checked rejection or recovery is established. Actual fault behavior is **documented_only**.

## Uncertainties

Unresolved behavior includes domain intent; complete implicit inputs; dependency identities and ABI; signed overflow and address conversion; alignment and endianness; shared-symbol overlap; reset-cell and shared-selector storage widths; ownership; and exceptional control transfer.

Low-address accesses are established expressions, not established safe operations. Reset or initialization intent is an inference, not an acceptance requirement.

The supplied representation reports omitted unreachable regions. It does not establish behavior for those regions or independently prove faithful executable recovery.

## Evidence

Established static evidence consists of represented widths, explicit read/write ordering, three early shared-scalar samples, five reset-cell assignments, two working-word zero assignments and three reads, three shared-selector reads, three literal 0x44 word reads, the distinct field-derived word read, indirect-call dependencies, and unconditional terminal repetition.

Interpretations of semantic purpose are inferred intent only. Missing ABI, ownership, memory-model, and dependency contracts remain **documented_only**.

Only the supplied static material was examined. No implementation was accessed independently, and no runtime tests have been performed.
