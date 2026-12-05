<!-- Trusted provenance: F-627ed86a2edb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-627ed86a2edb

## Purpose

F-627ed86a2edb performs an ordered prefix of indirect calls and memory accesses, followed by a repeating tail with no represented exit.

Its application-level purpose is unknown. Initialization or device-state manipulation is **inferred intent**, suggested by repeated clearing and narrow writes; neither interpretation establishes a requirement. Global-symbol spellings do not establish reset, interrupt, or privilege semantics.

This contract distinguishes:

- **Established static evidence:** behavior represented in the supplied source.
- **Inferred intent:** interpretation without additional acceptance requirements.
- **documented_only:** unresolved behavior for which no guarantee is invented.

The supplied representation reports removed blocks and overlapping global symbols. It also exposes implicit inputs and incompletely specified call results. Consequently, the contract describes represented execution conditionally, not a proven complete machine-level interface.

## Interface

### Inputs

| Position | Represented width or kind | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption in the represented body |
| Second | Opaque 32-bit value | No explicit consumption in the represented body |
| Third | Address represented as a pointer to signed 16-bit storage | Write destination, numeric address-scaling source, and call-argument source |
| Fourth | Opaque 16-bit value | Initial halfword-store payload |

The first two inputs’ apparent nonuse does not prove their irrelevance to the actual calling convention.

Implicit inputs include incoming control state used to form the first call target, an incoming 32-bit scalar, an incoming signed 16-bit scalar, global contents, calculated-address memory contents, and primary and secondary dependency results. The explicit arguments alone do not determine the access trace.

For documentation, **P** denotes the third input’s numeric address, **V** the fourth input, and **H** the implicit signed 16-bit input. These are contract notation, not implementation identifiers.

### Outputs and termination

No ordinary return value, output object, success flag, or error code is represented.

If execution reaches the final loop and every subsequent call and access completes normally, execution does not return. A dependency that does not return, an access fault, or another nonlocal transfer can interrupt the represented progression.

### Widths, address arithmetic, and layouts

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Narrow stores retain the low 8 or 16 bits of their payload. Address calculations are represented using 32-bit scalar quantities. Some call results are represented as 64 bits, with their low and high 32-bit portions consumed separately.

Numeric address multiplication is not pointer-relative array indexing. For example, 128P means scaling the numeric address, not advancing 128 elements from P.

Recurring access relationships include byte offsets 1, 17, and 28 and word offsets 4 and 20. Some groups read words at offsets 0 and 4 and pass an address 12 bytes beyond the base to dependencies. These relationships do not establish a common object type, allocation extent, or ownership boundary.

Signed overflow, signed left shifts, address conversion, wrapping, alignment, and byte order remain **documented_only**. Statements relying on 32-bit modular arithmetic are explicitly conditional on that interpretation.

## Behavior

### Ordering and global references

The represented control flow has a fixed prefix and an unconditional repeating tail. No explicit validation, normal error branch, or data-dependent exit appears.

Repeated accesses are separate events, even when address and payload are identical. Every indirect call is a potential effect boundary. Later memory or global reads must not be replaced with earlier observations merely because the function previously wrote zero.

The following labels identify global references without asserting disjoint physical storage:

| Label | Represented role |
|---|---|
| **G-scale** | Three early 32-bit reads supplying six halfword destinations |
| **G-clear** | Five separated zero assignments |
| **G-state** | Two zero assignments and three later reads |
| **G-base** | Three reads used directly as byte-write bases |
| **G-output** | Assignment of a captured call result logically shifted right by 18 |

Except for G-scale’s represented 32-bit reads, the global storage widths are not independently specified by declarations in the supplied material. Labels do not guarantee non-aliasing.

### Initial input-derived halfword writes

Four indirect calls precede the first direct-store group. Their arguments include twice P and the implicit 32-bit input shifted left by four. The first call target also depends on incoming control state.

The halfword-write order is:

1. V at 2P, followed by the narrowed value of H shifted left by five at P.
2. V at 128P, followed by the same H-derived halfword at 64P.
3. Three pairs, each writing V at 128P and then the low 16 bits of P shifted left by seven at 64P.
4. Four pairs, each writing zero at 128P and then that P-derived halfword at 64P.

No dependency call intervenes within this group. Thus 128P receives four V writes followed by four zero writes. At 64P, the first payload is H-derived and the next seven are P-derived.

Numeric coincidence of 64P and 128P preserves this interleaved write order but constrains the final payload:

- Under 32-bit modular arithmetic, equality implies 64P is zero modulo \(2^{32}\). Therefore 128P is also zero, and its low 16 bits—the P-derived payload—are zero.
- Under ordinary nonwrapping integer arithmetic, equality requires P to be zero, again yielding a zero final payload.

Distinct numeric addresses mapping to the same physical storage would be a different aliasing case. Such a mapping is not established.

### Three G-scale observations and six clears

G-scale is read three times before the first store in this group. Let the successive observations be **S₁**, **S₂**, and **S₃**.

The six halfword zero-store destinations, in order, are:

**64S₃, 32S₂, 1,048,576S₁, 524,288S₁, 1,048,576S₁, 524,288S₁.**

The first observation is retained for the last four writes. The second supplies the second destination; the third supplies the first.

There is no intervening dependency call. Nevertheless, three reads are represented, not a single reusable snapshot.

### G-clear lifecycle and result-derived halfwords

The five direct G-clear zero assignments occur at separate boundaries:

| Assignment | Boundary |
|---|---|
| First | Immediately after the six G-scale-derived stores |
| Second | After the next four calls, before a result-reuse chain containing a left shift by eight |
| Third | After that chain, before the extended paired-word-result phase |
| Fourth | After the result-derived halfword phase and repeated upper-word-derived scaled clears |
| Fifth | After twelve halfword zero stores to numeric address zero |

These writes are not an atomic initialization. Dependencies or aliases may change the region between assignments.

The extended middle phase passes zeros, retained results, shifted results, and separate low and high result words through indirect calls. Represented argument shifts include 2, 8, 16, and 19 bits. No explicit success or address-validity check precedes reuse.

A recurring address quantity, **A**, is formed by shifting a returned high word left by 16. Across successive result groups, destinations include:

- 2A and A;
- A plus the logical right shift by 14 of A’s low 24 bits;
- 256A;
- 256A plus a later call-produced displacement.

One group writes 2A, the masked-offset destination, 2A again, and then A. Later displacement-dependent writes occur after additional calls and use those calls’ actual results.

Payloads include zero, retained halfwords, narrowed shifts, and a masked-and-shifted bit slice. Under a 32-bit fixed-width interpretation, A’s low 16 bits are zero, so narrowing A or further left shifts of A to a halfword yields zero. This arithmetic simplification does not remove any access. It does not apply indiscriminately to separately masked bit-slice payloads.

Later halfword destinations also use the low 24 address bits shifted right by eight and the upper 16 bits scaled by 4,194,304 or 8,388,608.

After G-clear’s fourth assignment, zero-valued call chains precede twelve halfword zero writes to numeric address zero. G-clear’s fifth assignment follows those twelve writes.

A primary result then supplies halfword zero writes at twice its numeric value and at the value itself. Four later secondary-result groups use the same address relationship: the first three repeat the pair, and the fourth performs it once. These result-derived addresses are not proven valid or owned.

### Entry into the byte-selector phase

After the last secondary-result halfword pair, G-state receives its first direct assignment. The assigned expression evaluates to zero from an explicitly zero captured scalar.

A long phase then interleaves indirect calls, selector reads, byte writes, and word updates.

The recurring selector relationship reads an unsigned byte from a calculated address and writes at the selector’s numeric value plus 17. For this relationship, the destination lies between numeric addresses 17 and 272 inclusive.

Selector-read addresses include scaled quantities plus one. Scales include 2, 4, 16, 32, 64, 128, 1,024, 2,048, and 8,388,608. Inputs to those calculations include call results, loaded words, and earlier selectors.

Payloads include zero, low bytes of shifted results, low bytes of loaded words, and higher slices obtained by logical right shifts. Apparent “set then clear” pairs often contain calls and fresh selector reads. Their two writes need not reach the same destination.

Word updates commonly use scaled quantities plus 20. Repeated use of this offset does not establish a shared record layout.

### First G-base observation and first G-state observation

Within the long selector phase, G-base is read for the first time. Its numeric value directly supplies a zero-byte destination at that value plus 17; this is not an 8-bit selector-derived destination.

The retained observation also supplies call arguments and shifted calculations. After further calls, twice that retained value plus one supplies a selector-read address. This use is not another G-base read.

Later, paired byte fields and a high-word-result-derived word store precede G-state’s first read. The captured G-state observation survives further calls. Its value shifted left by five is subsequently stored as a 32-bit word at four times a dependency result plus 20.

A later mutation of G-state does not replace this captured payload.

### Paired byte fields, fixed-address reads, and word pairs

Two groups write the same narrowed payload at offsets 17 and 1 of a calculated base, in that order. The groups use different calculated bases.

Later, a direct byte field at offset 17 is written with 8. The next call’s argument list reads the 32-bit word at numeric address **68**.

After intervening calls, the same direct byte field is written with 5. Another call’s argument list independently reads the word at 68. This second observation is not reuse of the first.

Further groups include:

- Selector-mediated writes followed by fresh selector reads.
- Word-pair reads at calculated bases, using offsets 0 and 4.
- Passing addresses 12 bytes beyond those bases to dependencies.
- A direct byte write at offset 28 from a result scaled by four, with the scaled quantity’s low byte as payload.

Some word-pair groups write the second loaded word’s low byte through a selector and, after calls and a selector reread, write its logical-right-shift-by-22 byte slice.

### Second G-state clear and remaining global observations

After one such word-pair low-byte and higher-slice sequence, G-state receives its second direct zero assignment.

A dependency chain follows. A zero word is stored at a calculated destination, and G-state is read for the second time. This captured observation supplies:

- A low-byte payload.
- A byte payload obtained by logical right shift by 22.
- Call arguments including shifts left by two and right by six.

The prior clear does not authorize substituting zero for this observation.

After intervening calls, G-base is read for the second time. This observation plus 17 is the destination for the captured G-state value’s low byte.

After more calls, G-base is read for the third time. This new observation plus 17 is the destination for the higher-slice byte from the same captured G-state value.

The third G-base observation is retained across another call chain and multiplied by 64 to address a 32-bit read. Let **L** denote the loaded word. L is then stored at four times its own numeric value plus 20.

G-state is next read for the third time. This observation is multiplied by **33,554,432**, capturing a destination base before additional calls. After those calls, L is stored at that captured base plus 20.

All three G-base reads and all three G-state reads are distinct observations. G-base’s third observation is a direct global-derived base, not an unsigned-byte selector.

### Later word propagation and G-output

Much later than the first two fixed-address reads, the word at numeric address 68 is read a third time. Its value becomes a word-store payload at eight times a newly obtained call result plus 20.

Let **W** denote that result. After intervening calls, a separate word read uses:

**68 + ((W masked to its low 30 bits) logically shifted right by 20).**

That calculated observation is stored at another result-derived word destination. It is distinct from the three fixed-address observations, even when its calculated offset is zero. Under unsigned 32-bit interpretation, the offset ranges from 0 through 1,023; alignment of the resulting address is not guaranteed.

Later, an unsigned 32-bit call result is logically shifted right by 18 and assigned to G-output. The captured shifted value ranges from 0 through 16,383. Its subsequent logical right shift by 19 is therefore zero. Dependency changes to G-output do not alter the captured scalar.

Additional selector rereads, secondary-result-derived word stores, and repeated scaled word updates precede the tail.

### Nonterminating tail

Before the loop, the selector-address index is explicitly zero. A call result shifted left by two supplies an initial captured quantity. The function reads an unsigned selector byte at numeric address 1 and writes the captured quantity’s low byte at selector plus 17.

Each iteration then:

- Performs a call chain using the current shifted result and current selector shifted left by 18.
- Rereads the selector from numeric address 1.
- Writes a byte at the newly observed selector plus 17.
- Performs another call chain producing the next shifted result.

The first iteration’s byte payload is the initial captured quantity logically shifted right by 22 and narrowed to eight bits. The retained payload source is then explicitly set to zero. Every later iteration writes zero at this particular store, while selectors and call arguments can continue changing.

No exit is represented.

## Side effects

Direct effects include ordered 8-, 16-, and 32-bit memory accesses, global assignments, calculated low-memory accesses, and repeated writes. Access order may matter for overlapping or externally observable storage.

Dependencies may have additional effects, but none are established or excluded: global mutation, I/O, allocation, release, synchronization, retention of addresses, or nonlocal control transfer.

No allocation, release, ownership transfer, reference counting, or cleanup protocol is established for this function. Receiving an address from a dependency does not prove that address allocated, accessible, writable, owned, or releasable.

Continued execution requires executable call targets and accessible storage for every reached access, including any required alignment and supported low-memory behavior. No explicit recovery, rollback, or normal error-status mapping is represented.

Concurrency, atomicity, reentrancy, and isolation guarantees remain **documented_only**.

## Dependencies

F-627ed86a2edb is the only authoritative opaque function identity supplied.

**F-UNKNOWN-001** denotes the unresolved indirect-dependency set for documentation only. It does not assert that all calls reach one function.

| Dependency class | Established relationship | Unresolved contract |
|---|---|---|
| Entry-state-derived target | First target depends on incoming control state | Identity, signature, validity |
| Computed targets | Numerous calls use calculated targets | Target equivalence and function boundaries |
| Primary-result producers | Results become arguments, payloads, and addresses | Meaning, ranges, errors |
| Paired-word producers | Low and high 32-bit portions are consumed separately | Actual return convention and type |
| Secondary-channel producers | Additional result channels supply addresses and scalars | Complete outputs and preservation rules |

No dependency is assumed to preserve globals or manage ownership.

## Acceptance examples

These are conditional static expectations, not executed tests. Each assumes preceding operations complete and reached accesses are supported.

1. **Initial ordering:** V is written at 2P before the H-derived halfword is written at P.

2. **Numerically coincident scaled destinations:** If 64P equals 128P, the writes remain interleaved. Under either 32-bit modular address arithmetic or ordinary nonwrapping arithmetic, the final P-derived halfword is zero. For example, with modular arithmetic and P equal to 0x04000000, both scaled destinations are zero and the final halfword payload there is zero. Distinct-address physical aliasing requires an additional, unestablished memory-map assumption.

3. **Independent scale observations:** Successive G-scale observations of 1, 2, and 3 produce zero-store destinations 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288 under ordinary arithmetic.

4. **Separated global assignments:** A completed prefix contains five direct G-clear zero assignments and two direct G-state zero assignments. This does not constrain dependency-originated or alias-mediated writes.

5. **Captured state:** A second G-state observation of 0x00400123 supplies low-byte payload 0x23 and right-shift-by-22 byte payload 1, regardless of the earlier direct clear.

6. **Independent base observations:** Second and third G-base observations of 100 and 200 produce direct byte destinations 117 and 217. The retained third observation addresses the later word read at 12,800.

7. **Captured destination:** A third G-state observation of 2 gives the later word destination 67,108,884 under ordinary arithmetic.

8. **Fixed versus calculated reads:** Changes to memory at 68 between its three fixed-address observations may produce three different payloads. If W is 0x00100000, the separate calculated read uses address 69, subject to access and alignment support.

9. **Selector reread:** Selector observations of 7 and 9 produce destinations 24 and 26. Reusing the first observation changes behavior.

10. **Tail payload transition:** If the initial shifted quantity is 0x00400000, its initial low-byte write is zero and the first loop write is 1. Later loop writes at that store are zero; destinations still depend on fresh selectors.

11. **Failure:** An inaccessible reached address has no established normal error return or recovery requirement.

## Uncertainties

The following remain **documented_only**:

- Application purpose and completeness of the represented function boundary.
- Complete calling convention, implicit inputs, and secondary-result channels.
- Dependency identities, signatures, effects, and failure behavior.
- Original signed arithmetic, overflow, conversion, and wrapping rules.
- Alignment, byte order, and memory-map interpretation.
- Global widths and physical overlap beyond explicitly represented accesses.
- Whether accesses represent ordinary storage, device registers, or representation artifacts.
- Behavior omitted by removed-block warnings.
- Actual reachability of the final loop.
- Ownership, lifetimes, synchronization, and concurrency guarantees.

Numeric address equality and distinct-address physical aliasing are separate cases. The former has the conditional arithmetic consequences stated above; the latter is not established by the source.

## Evidence

The contract is grounded in the supplied static source representation. Prior prose and reviewer feedback are not independent proof.

Static evidence establishes the initial ordered halfword writes; three G-scale reads; five G-clear assignments; two G-state zero assignments and three reads; three G-base reads; separate fixed-address and calculated word reads; explicit narrow accesses; captured-result propagation; and the unconditional repeating tail.

The coincident-address conclusion follows conditionally from checked arithmetic: 64P equal to 128P forces the final P-derived halfword to zero under both specified interpretations. It does not establish a general physical-aliasing rule.

Removed-block and global-overlap warnings limit whole-function confidence. They do not establish that omitted behavior is irrelevant.

No dependency implementation inspection, runtime execution, smoke scenario, or test has been performed. Acceptance examples specify conditional observations, not reported results.
