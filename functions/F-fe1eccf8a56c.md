<!-- Trusted provenance: F-fe1eccf8a56c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fe1eccf8a56c

## Purpose

F-fe1eccf8a56c performs an ordered sequence of indirect calls, memory reads, and memory writes, then enters an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

The application-level purpose is not established. Repeated clearing operations, paired 16-bit writes, and byte updates separated by calls suggest setup followed by continuing processing. That is **inferred intent**, not evidence of a particular device, protocol, or subsystem.

This contract describes static behavior visible in the supplied representation. It does not establish the representation’s fidelity to executable behavior. Unresolved entry state, unknown dependency conventions, overlapping global storage, and warnings about omitted regions remain material limitations.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the represented body. |
| Second argument | 32 bits | No explicit use in the represented body. |
| Third argument | 32-bit address, presented as a pointer to a signed 16-bit element | Direct store destination and numeric input to address calculations and calls. |
| Fourth argument | 16 bits | Value for repeated argument-derived halfword stores. |

The pointer presentation does not establish an array interface. Multiplication of the third argument’s numeric address is not ordinary indexing into successive 16-bit elements.

The first two arguments’ lack of explicit use does not establish ABI-level irrelevance. Additional entry-state dependencies and incomplete calling-convention information prevent that conclusion.

### Additional entry state

The opening operations require values not supplied by the four displayed arguments:

- A 32-bit entry value shifted left by four for the first call.
- A signed 16-bit entry value shifted left by five for subsequent halfword stores.
- A link-related entry value used to calculate the first indirect-call target.

Their origins, validity requirements, and calling-convention roles are **documented_only**. The explicit arguments alone are insufficient to define a complete invocation context.

### Outputs and termination

There is no represented return value or normal return statement. Observable outputs are indirect-call events, direct 8-, 16-, and 32-bit memory writes, global-state updates, and continuing terminal-cycle execution.

Later events are conditional on earlier accesses completing and earlier calls returning. A dependency may fault, fail to return, or transfer control elsewhere. No recovery or cleanup path is represented for those outcomes.

### Access preconditions

Following the represented path requires:

- Readable mappings for the byte ranges actually read, at the represented access widths.
- Writable mappings for the byte ranges actually written, at the represented access widths.
- Executable mappings for the indirect-call targets.
- Alignment and access-width support appropriate to each operation.
- Compatible additional entry state and dependency calling conventions.

Readability is not required merely because an address is written. Writability is not required merely because an address is read. Combined permissions are required only where the represented accesses demand both; executable permission does not itself establish a data-read or data-write requirement.

These are environmental requirements, not validations performed by the function. No null, bounds, alignment, or mapping check is shown. Unknown dependencies may impose additional requirements, but those requirements cannot be derived here.

## Behavior

### Arithmetic, widths, and ordering

Address and scalar calculations are predominantly 32-bit. Halfword and byte stores retain only the low 16 or low 8 bits, respectively. Some call results are represented as 64-bit quantities, with their low and high 32-bit halves used separately.

Unsigned right shifts insert zeros. Address multiplication and addition operate on numeric address values; they do not establish object types, array extents, or ownership.

For expressions involving signed integers, overflow, left shifts of negative values, and pointer conversions are not fully resolved by the representation. Statements relying on wrapping address calculations are conditional on a 32-bit machine interpretation. They are not promises about portable language semantics.

Under that bit-vector interpretation, shifting a 32-bit quantity left by 16 clears its low halfword. Further left shifts cannot restore nonzero low bits before a halfword store.

The order described below is the order of represented accesses and call boundaries. It does not establish bus transactions, barriers, cache effects, or dependency-internal ordering. Where an expression requires multiple reads without separately establishing their evaluation order, no stronger read-to-read ordering is asserted.

### Opening calls and argument-derived stores

Let **P** denote the third argument’s numeric address, **V** the fourth argument, and **H** the additional signed 16-bit entry value.

Before the first direct store, four indirect calls occur:

1. A call receiving twice P and the additional 32-bit entry value shifted left by four.
2. A call with no displayed arguments.
3. A call receiving twice P in both displayed argument positions.
4. Another call with no displayed arguments.

The following 18 halfword stores then occur, provided those calls return. Define **T** as the low 16 bits of P shifted left by seven, equivalently the low halfword of 128 × P under the stated bit-vector interpretation.

| Store order | Numeric destination | Halfword value |
|---:|---|---|
| 1 | 2 × P | V |
| 2 | P | Low 16 bits of H shifted left by five |
| 3 | 128 × P | V |
| 4 | 64 × P | Low 16 bits of H shifted left by five |
| 5–10 | Three pairs, each at 128 × P and then 64 × P | V, then T |
| 11–18 | Four pairs, each at 128 × P and then 64 × P | Zero, then T |

These are distinct writes, including repeated writes of equal values. Aliasing or memory-mapped behavior may make every event observable.

### Three global reads followed by six clearing stores

The next clearing region reads the **same 32-bit global storage location three times before its first zero store**. The values must retain distinct provenance:

| Read order | Captured value’s subsequent role |
|---:|---|
| First | Supplies the final four clearing destinations. |
| Second | Supplies the second clearing destination, scaled by 32. |
| Third | Supplies the first clearing destination, scaled by 64. |

After all three reads, six 16-bit zero stores occur:

| Store order | Numeric destination |
|---:|---|
| 1 | 64 × the third-read value |
| 2 | 32 × the second-read value |
| 3 | 1,048,576 × the first-read value |
| 4 | 524,288 × the first-read value |
| 5 | 1,048,576 × the first-read value |
| 6 | 524,288 × the first-read value |

There is no intervening indirect call between these three reads. That does **not** establish equality: concurrent modification is not excluded, and the storage’s access semantics are unknown. Treating all destinations as derived from one value requires an additional stability assumption.

The first-read value is captured for the final four destinations. A clearing store that aliases the global does not replace that captured value with a fresh read. Likewise, the second destination retains its second-read provenance after the first store.

A separate global storage location is assigned zero after these six stores. It is cleared again at later setup boundaries. Its meaning and complete storage width are not established by its label or by the absence of a declaration.

### Call-driven setup and return-derived halfword writes

The function next interleaves indirect calls with additional global clearing and halfword updates. Displayed arguments include zeros, shifted scalar results, and separately extracted halves of represented 64-bit results.

Calls with no displayed arguments cannot be treated as pure separators. Their results or additional register outputs may feed later addresses and arguments; their effects on globals and pointed-to storage are unknown.

A substantial region constructs address-like quantities from dependency results, frequently by shifting a 32-bit result half left by 16. Halfword destinations include:

- Twice a derived base.
- The derived base itself.
- The base plus its low 24 bits logically shifted right by 14.
- 256 times the base.
- That scaled address plus a dependency-provided offset.

One visible group writes twice the base, then the adjusted base, then twice the base again, and finally the base. Later groups include calls between initial base-related stores and offset-dependent stores.

Values include zero, narrowed shifts, carried halfwords, and narrowed dependency results. Several expressions necessarily narrow to zero under 32-bit bit-vector arithmetic. Not every calculated halfword is zero: one masked-and-shifted expression can retain a contribution in bit 15, and dependency-result narrowing can retain arbitrary low-halfword bits.

A later portion writes through a base extracted from a derived address’s low 24 bits, then performs repeated writes through the original base and additional scaled destinations. These address transformations do not establish contiguous records.

Another setup region explicitly fixes its address-producing quantities at zero. Following its calls, it issues **twelve separate zero halfword stores to numeric address zero**. The visible captured quantities do not become nonzero dependency-returned pointers merely because calls intervene.

Subsequently, one returned address receives a zero pair at twice the address and then the address itself. Three additional register-output-derived groups each receive two such pairs; a fourth receives one pair. These writes remain conditional on the relevant calls returning.

### Word fields and byte-selected destinations

The next large region interleaves calls with 32-bit stores and byte updates.

Word destinations commonly consist of a calculated base plus byte offset 20. The base is often four times a dependency result, but other scales include 8, 16, 512, and 4096. This recurring offset does not establish a uniform record type.

Word values include zero, captured unsigned bytes, shifted results, scaled addresses, and values read from other word locations. Some word reads occur after earlier stores and before subsequent calls; they cannot generally be replaced with earlier values without an aliasing and dependency contract.

A frequent byte operation uses two-level addressing:

- An unsigned byte is read from a calculated selector location.
- Its numeric value becomes an address base.
- A byte is written at that base plus 17.

Such a selector restricts the resulting destination to numeric addresses **17 through 272 inclusive**. It is not a full-width pointer load.

Many updates write the low byte of a word read elsewhere, make calls, then perform a zero or shifted-value write using another selector read. The second selector is not guaranteed to equal the first, even when its read location is unchanged.

Other byte stores use calculated full-width bases directly. Distinct sequences include:

- Writing offset 17 before offset 1 from the same calculated base.
- Writing 8 at offset 17, making calls, then writing 5 at that same offset.
- Writing the low byte of a scaled result at byte offset 28, followed by a selector-directed zero store.

These intermediate values and ordering are part of the represented behavior.

Record-like accesses later read words at offsets 0 and 4 from a calculated base. An address 12 bytes beyond that base is passed to dependencies. Those offsets establish accesses, not a complete object layout or a lifetime guarantee.

### Global rereads and low-address data

A global storage location is explicitly cleared, calls occur, and the location is later read again. The later read is not established to return zero. Calls, overlapping stores, or concurrent modification may change it.

Other visible behavior includes:

- Reading a word at numeric address 68.
- Reading words at an extracted offset plus 68.
- Copying those values into calculated word fields.
- Reading global address-like storage at multiple points for byte writes and further addressing.
- Storing a dependency result logically shifted right by 18 into another global location.
- Using unsigned-byte selectors read from numeric address 1 near the end.

The shifted-result global update is not used as a completion indicator in the represented body. Under a 32-bit unsigned interpretation, its stored result lies between 0 and 16,383.

A value already shifted right by 18 is subsequently shifted right by 19 for some call arguments. Those arguments are zero under the same 32-bit interpretation. This arithmetic fact does not imply that the calls are effect-free.

### Terminal cycle

Before entering the terminal cycle, a 32-bit call result is shifted left by two. An unsigned selector is read from numeric address 1, and the shifted result’s low byte is written at the selector’s numeric value plus 17.

Each complete cycle then contains:

1. Five indirect calls. The first receives the current shifted result and the previously captured selector shifted left by 18.
2. A fresh unsigned-byte read from numeric address 1.
3. A byte write at the new selector plus 17.
4. Five further indirect calls. The first receives the preceding fifth call’s result shifted left by two.
5. Formation of the next cycle’s first argument from the tenth call’s result shifted left by two.

The first cycle’s byte value is bits 22–29 of the shifted result captured before cycle entry. The extraction source is explicitly set to zero at the end of that cycle. Every later cycle therefore writes zero at its selected destination.

The selector remains freshly read on every cycle, so a constant written value does not imply a constant destination. The new selector also supplies the selector-derived argument in the following cycle.

There is no represented exit condition, iteration limit, status check, or error branch.

## Side effects

### Memory and state

Direct writes affect argument-derived, global-derived, dependency-derived, and low numeric addresses. Widths include 8, 16, and 32 bits.

Aliasing is not excluded. A write may affect a later selector, global value, word read, dependency-visible state, or executable storage if the environment maps it that way.

Repeated reads and writes remain distinct events. In particular, the three pre-clearing global reads cannot be replaced by a single capture without an additional stability contract. Final memory contents alone are insufficient to characterize the function.

No rollback, transactional boundary, or restoration of prior contents is shown.

### Ownership and lifetime

No direct allocation, release, ownership transfer, or lifetime extension is established.

Passing an address to an unknown dependency does not establish that the dependency retains, owns, preserves, or releases it. Subsequent use of that address does not prove that its storage remains valid.

### Errors and concurrency

No status return, explicit error report, validation failure, or recovery behavior is represented.

No lock, atomic-update protocol, or synchronization mechanism is established. Concurrent changes are not excluded, including between adjacent reads with no intervening call. The representation also does not establish indivisibility of individual memory accesses.

## Dependencies

The supplied identity map provides an opaque function ID only for **F-fe1eccf8a56c**. It provides no separate opaque IDs for the indirect callees.

Those dependency identities remain **documented_only**; no callee names or substitute identities are invented. Their visible roles include entry-state-dependent dispatch, scalar and two-word result production, additional register outputs, and calls receiving calculated addresses.

Similar target-calculation patterns do not establish shared callee identity. Displayed argument lists do not establish complete prototypes or register conventions.

No dependency is assumed to preserve globals, preserve pointed-to storage, return successfully, or follow an ownership convention.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening order.** If the first four calls return and the relevant destinations permit halfword writes, the first store writes V at twice P. The next writes the narrowed shifted entry halfword at P.

2. **Repeated writes.** With distinct opening destinations, 128 × P receives four copies of V followed by four zero halfwords. Retaining only its final zero store loses represented behavior.

3. **Changing global reads.** Suppose the three reads in the clearing region return 1, 2, and 3, respectively, and all resulting destinations permit halfword writes. Without arithmetic overflow, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

4. **Stable global reads.** If an additional environmental guarantee makes all three reads return the same value, the destinations simplify to that value scaled by 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288. The representation still contains three reads before the first store.

5. **Access-specific permissions.** A selector location that is only read may be read-only. Its selected destination may be write-only if no represented read accesses that destination. Neither arrangement is rejected merely for lacking combined read/write permission; all other actual accesses and dependency requirements still apply.

6. **Zero third argument.** If numeric address zero permits the required writes and the opening calls return, all opening destinations coincide at zero. The ordered stores occur there; there is no represented null rejection.

7. **Narrowing.** Under 32-bit bit-vector arithmetic, a value shifted left by 16 has a zero low halfword. Storing that halfword writes zero regardless of the upper bits.

8. **Unsigned selector.** A selector of 255 directs the associated byte store to numeric address 272, not an address derived by sign extension.

9. **Mutation across calls.** If a dependency changes a global after an explicit zero assignment, a subsequent read uses the then-read value rather than the earlier assigned zero.

10. **Terminal repetition.** If execution reaches the terminal cycle and every call returns, each complete cycle contains ten indirect calls and one byte write. From the second cycle onward, that write is zero, with a newly read selector each cycle.

11. **Nonreturning dependency.** If a dependency does not return, subsequent accesses and terminal-cycle entry are not guaranteed. No cleanup is established.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and global-state meanings.
- Fidelity and completeness of the supplied control-flow representation.
- Dependency identities, prototypes, register conventions, and internal behavior.
- Origins and validity requirements of additional entry-state inputs.
- Global storage widths not established by explicit access types.
- Aliasing among globals, calculated destinations, selectors, and dependency-visible storage.
- Stability of repeated reads, including the three pre-clearing global reads.
- Signed overflow, signed shifts, and pointer-conversion semantics.
- Endianness, alignment tolerance, access atomicity, and memory-mapped behavior.
- Dependency ownership, mutation, failure, and nonreturn behavior.
- Whether the terminal cycle reflects intended execution.

These unknowns do not justify assuming stronger permissions, stable globals, harmless calls, or valid lifetimes.

## Evidence

The evidence is the supplied static representation. Prior prose and reviewer feedback are not independent behavioral evidence.

Directly supported observations include the argument widths, additional entry-state dependencies, ordered opening stores, three reads of the same global before six clearing stores, distinct read-to-destination provenance, access-width-specific reads and writes, indirect-call sequences, global rereads, unsigned-byte addressing, and unconditional terminal repetition.

Supplied warnings report omitted unreachable regions, overlapping global symbols, and an analysis restart. These limit confidence in completeness; they do not establish additional executable behavior.

Setup and ongoing-processing interpretations are inferred intent only. No runtime tests, execution traces, dependency implementations, or independent implementation inspection have been performed.
