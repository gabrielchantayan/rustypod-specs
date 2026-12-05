<!-- Trusted provenance: F-edcddafb22c4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-edcddafb22c4

## Purpose

F-edcddafb22c4 performs an ordered sequence of indirect calls, address-derived memory accesses, and global-state updates, followed by an unconditional infinite loop.

Its established behavior is a mutation-and-control trace, not a conventional computation returning a result. The supplied static representation does not establish an application-level purpose such as initialization, reset handling, decoding, or device control. Repeated clearing and low-address accesses are compatible with such purposes, but those interpretations remain inferred intent.

This contract distinguishes:

- **Established static evidence:** explicitly represented operations, access widths, dependencies, and ordering.
- **Conditional arithmetic consequences:** results under the 32-bit interpretation defined below.
- **documented_only:** properties not established by the supplied material.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Opaque 32-bit value | No explicit use in the represented body. |
| Second argument | Opaque 32-bit value | No explicit use in the represented body. |
| Third argument | Pointer to a signed 16-bit element | Used as a numeric address, including multiplied-address destinations, and directly as a halfword destination. |
| Fourth argument | Opaque 16-bit value | Repeated initial halfword payload. |

The third argument does not establish an array interface. Multiplying its numeric address by 64 or 128 is not ordinary indexing into a buffer. No length, capacity, ownership indicator, or error-output parameter is represented.

### Hidden inputs and results

Execution additionally depends on:

- An incoming control-flow value used to construct the first indirect-call target.
- An incoming word shifted left by four for the first call.
- An incoming signed halfword shifted left by five for initial stores.
- Auxiliary register results from dependencies, including address seeds not represented as conventional return values.

Some dependency results are represented as 64-bit aggregates whose low and high 32-bit components are consumed separately. This does not establish a portable aggregate-return convention.

The four explicit arguments alone are insufficient to describe all execution preconditions.

### Output and termination

There is no explicit return value. The terminal loop has no represented exit. If execution reaches it and subsequent calls and accesses continue normally, the function does not return.

Faults, nonreturning dependencies, and nonlocal control transfers may prevent that outcome. Their handling is documented_only.

### Width and arithmetic conventions

Explicit memory operations use bytes, 16-bit halfwords, and 32-bit words. Named global objects lack complete declarations; the width of a represented computation does not independently establish the storage width of every global.

Conditional numeric descriptions use 32-bit address and integer bit vectors:

- Multiplication, addition, and left shifts retain the low 32 bits.
- Byte and halfword narrowing retain the low 8 and 16 bits.
- Right shifts explicitly applied to unsigned words introduce zeros.

This is an interpretation of the represented transformations, not a claim of portable signed-overflow or pointer-conversion semantics. Actual alignment, address mapping, endianness, and machine arithmetic requirements remain documented_only.

## Behavior

### Observable ordering and state names

The following descriptive names distinguish global roles without asserting disjoint storage:

- **Address-seed global:** read before the first six global-derived clears.
- **Clear-control global:** explicitly cleared at several boundaries.
- **Shared-state global:** cleared twice and read at three later capture boundaries.
- **Direct-base global:** read three times to obtain direct byte-write bases.
- **Supervisor-state global:** assigned a shifted dependency result.

Calls are observable boundaries. A read after a call is not interchangeable with an earlier read. Conversely, a captured value used after calls remains the represented operand; substituting a fresh global read would change the trace.

Repeated accesses remain distinct even when their computed addresses or payloads coincide. No ordinary-memory, nonaliasing, or device-memory assumption permits their removal here.

### Opening calls and eighteen halfword stores

Let \(P\) denote the numeric third argument, \(V\) the fourth argument, and \(S\) the hidden signed halfword.

Four indirect calls precede the first explicit stores. The first receives \(2P\) and the hidden word shifted left by four. The third receives \(2P\) in both represented argument positions. The second and fourth have no explicit arguments in the supplied representation.

After these calls, the halfword stores are:

1. \(V\) at \(2P\).
2. The low 16 bits of \(S\) shifted left by five, at \(P\).
3. Eight successive pairs, each writing at \(128P\) before \(64P\).

Within the eight pairs:

| Pair positions | Payload at \(128P\) | Payload at \(64P\) |
|---|---|---|
| First | \(V\) | Narrowed \(S\) shifted left by five |
| Second through fourth | \(V\) | Low 16 bits of \(P\) shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of \(P\) shifted left by seven |

There are eighteen stores, not an eighteen-element contiguous output. Aliasing preserves this order and may cause later stores to overwrite earlier results.

### Three address-seed reads and six clears

The address-seed global is read **three separate times before any of the following six stores**.

Call these chronological captures \(A_1\), \(A_2\), and \(A_3\). The second capture supplies a destination calculated before the stores begin. The stores then clear halfwords in this order:

| Store | Destination |
|---|---|
| First | \(64A_3\) |
| Second | \(32A_2\) |
| Third | \(1{,}048{,}576A_1\) |
| Fourth | \(524{,}288A_1\) |
| Fifth | \(1{,}048{,}576A_1\) |
| Sixth | \(524{,}288A_1\) |

There is no intervening dependency call in this read-and-store group. Nevertheless, the representation contains three reads, not one. Their equivalence requires a stable global value and compatible read semantics. The later four stores use the first capture even if earlier stores affect overlapping storage.

The clear-control global is cleared next.

### Dependency chains and call-derived halfword mutations

Several call chains follow. Early calls receive zero-filled tuples; later arguments incorporate preceding results shifted by various amounts. Low and high components of aggregate results are passed separately. The clear-control global is cleared again at explicit boundaries, without a readback or verification operation.

The middle halfword region constructs several address seeds by shifting dependency-derived words left by 16. Its ordered mutation groups include:

- Stores at twice a seed and at the seed itself.
- Stores at a seed plus its low 24 bits shifted right by 14.
- Stores at a seed multiplied by 256.
- Stores at a dependency-supplied displacement plus that multiplied seed.
- Later writes using a masked-and-shifted seed and a narrowed dependency result.

The first such group writes zero at twice its seed, zero at the masked-offset destination, a narrowed seed shifted left by two at twice the seed, and a narrowed seed shifted left by eight at the seed.

Subsequent groups carry earlier halfword payloads forward and interleave calls before displacement-based stores. Under the stated arithmetic interpretation, seeds formed by a 16-bit left shift have zero low halfwords. Narrowing those seeds, or those seeds shifted farther left, therefore produces zero. This arithmetic does not eliminate the corresponding accesses.

One displacement-store payload masks a captured word to 30 bits, shifts right by 20, then left by 15 before halfword narrowing. Only original bit 20 survives: the stored halfword is either zero or 32,768.

A later group writes a narrowed dependency result at twice a masked-and-shifted address, followed by a carried halfword at that address. It then performs two repeated pairs at twice another seed and at that seed. Four further zero stores alternate between a captured upper-halfword value multiplied by 8,388,608 and by 4,194,304. Another clear-control clear follows.

### Zero-address and returned-address clears

A subsequent phase explicitly establishes zero arithmetic seeds and makes additional calls with zero-valued arguments. It then performs twelve halfword zero stores whose destinations all evaluate to address zero under the stated interpretation. Different destination expressions do not make these twelve accesses distinct locations.

These stores do not depend on \(P\). They establish neither null-pointer support nor validity of address zero. The clear-control global is cleared afterward.

A later returned address receives halfword zero stores at twice that address and then at the address itself.

Four auxiliary-result groups follow:

- Each of the first three performs two repeated pairs of halfword zero stores, doubled address first and unscaled address second.
- The fourth performs one such pair.

The shared-state global is then explicitly assigned zero.

### Byte-selected accesses and word layouts

The long byte-oriented region repeatedly reads an unsigned selector byte and writes a payload at the selector value plus 17. Such a destination lies between addresses 17 and 272 inclusive.

Selector-source addresses vary. They include derived bases plus one, scaled captured values plus one, and addresses dependent on earlier selectors. Payloads include zero, low bytes of shifted dependency results, low bytes of word reads, and upper-field bytes from previously captured words.

Many payload stores are separated from subsequent stores by call chains. Some later stores reread the same selector-source address; others use a different derived source. Neither a stable selector nor a matching destination may be assumed.

Interleaved 32-bit accesses include destinations of the form derived base plus 20, with bases obtained by multiplying results by 4, 8, 16, 512, or larger factors. These access formulas establish neither one coherent record type nor ownership of a record.

Additional represented layouts and ordering include:

- Reading a word before passing its shifted value to a dependency.
- Capturing a word, using its low byte for one store, and using its unsigned upper field after intervening calls.
- Paired direct byte stores at captured base plus 17 and captured base plus one, in that order.
- Reading words at a derived base and four bytes beyond it, then passing the address twelve bytes beyond the base to dependencies.
- A direct byte store at a derived base plus 28 before a following byte-selected clear.

### Three shared-state captures

The three later reads of the shared-state global have distinct consumers.

**First capture.** After a dependency-derived aggregate supplies a destination component, a 32-bit store writes a masked-and-shifted payload at four times that component plus 20. The function then captures the shared-state global.

Following intervening call chains, it stores that captured value shifted left by five at four times a later dependency result plus 20. This consumes the earlier snapshot, not the then-current global.

**Second capture.** Much later, the function explicitly clears the shared-state global again. A call chain follows, then a 32-bit zero store at four times a returned value plus 20. Only after that store does the second capture occur.

The captured unsigned word is reused across further calls for:

- A low-byte payload at a freshly obtained direct-base destination plus 17.
- A dependency argument shifted left by two.
- A later dependency argument shifted right by six.
- An upper-field byte payload obtained by shifting right by 22, written using another fresh direct-base capture.

The explicit clear does not prove this capture is zero: calls and the derived-address store intervene.

**Third capture.** After the direct-base-dependent word read described below, the loaded word is stored at four times its own value plus 20. The shared-state global is then freshly read and multiplied by 33,554,432.

That product is retained across another call chain. A later word store writes the previously loaded word at the retained product plus 20. This destination depends on the third snapshot, not either earlier shared-state capture.

### Three direct-base captures

The direct-base global is not merely a selector-source global. Its values directly determine destinations.

**Earlier capture.** Within the earlier byte-selected region, a fresh direct-base read is converted to a word-valued base and used for a byte zero store at base plus 17. The captured base subsequently supplies dependency arguments. After further calls, a byte is read at twice that captured base plus one and used for another selected zero store.

**Later payload capture.** After the second shared-state capture and additional calls, the direct-base global is read again. The low byte of the captured shared-state word is written at this new base plus 17.

**Subsequent upper-field capture.** Following further calls, the direct-base global is freshly read a third time. The captured shared-state word shifted right by 22 supplies a byte payload at this third base plus 17.

The third direct-base capture also survives another call chain. A 32-bit word is then read at **64 times that captured base**, without rereading the global. The loaded word supplies the word stores associated with the third shared-state capture.

The direct-base global’s storage width and overlap relationships remain unknown. Its three explicit reads and the last capture’s reuse are established.

### Fixed low-address word reads

The word at address 68 has three separately timed reads with different uses:

1. A direct byte write stores 8 at a retained base plus 17. The following indirect call receives a fresh read of the word at address 68 as its second argument.
2. After intervening calls, a direct byte write stores 5 at the same retained base plus 17. The following indirect call receives another fresh read of address 68 as its second argument.
3. Much later, another fresh read of address 68 supplies a 32-bit store at eight times a newly returned value plus 20.

The first two reads are argument inputs, not copies into derived word destinations. Intervening dependencies may change the word.

A subsequent read uses address 68 **plus a result-derived field** and copies that word to another derived destination. It is not necessarily another read of fixed address 68.

### Supervisor-state update and terminal loop

Near the end, an unsigned dependency result shifted right by 18 is assigned to the supervisor-state global. Its conditional range is 0 through 16,383. No privilege, exception, or operating-system semantics are established by that global’s role.

Further calls, word stores, and selected byte stores precede the loop. These include fresh selector reads from address one and a word store retaining a captured selector across calls.

At loop entry, a dependency result shifted left by two supplies a word payload. A selector byte is read from address one, and the payload’s low byte is stored at selector plus 17. A separate copy of the payload is retained.

Each iteration:

- Starts dependency activity using the current word argument and the preceding captured selector shifted left by 18.
- Freshly reads the selector byte at address one after the opening call chain.
- Stores the low byte of the retained payload shifted right by 22 at the newly selected destination.
- Performs further calls, refreshes the next iteration’s word argument from a result shifted left by two, and sets the retained payload to zero.

Thus only the first in-loop payload may be nonzero. Subsequent payloads are zero, but their destinations remain freshly selected. No exit or completion indication is represented.

## Side effects

The function explicitly reads and writes global state and address-derived storage. Dependencies may have additional effects that are not specified.

There is no represented transaction or rollback. A failed access or nonreturning call may leave all earlier mutations in place.

No allocation or release operation is resolved. Returned addresses are not established allocations. No ownership transfer, borrowing guarantee, retention rule, or release responsibility is established for the function or its dependencies.

No argument validation, bounds check, error return, or recovery branch is represented. Continued execution requires valid executable call targets and valid memory operations of every reached width. An ordinary writable buffer at the third argument is insufficient for multiplied-address accesses.

Thread safety, reentrancy, atomicity, and isolation are not established. Potential overlap includes globals, computed destinations, selector storage, and dependency-accessed memory.

## Dependencies

No internal call has a resolved dependency identity in the supplied map.

**F-unknown-01** denotes the unresolved indirect-dependency set solely for this contract. It is not a claim that all call sites invoke the same function.

Observed roles include:

- Consuming zero tuples, shifted words, captured selectors, fixed constants, and derived addresses.
- Producing word-sized data and address seeds.
- Producing low/high word pairs represented together.
- Supplying auxiliary register results used later.

No dependency is assumed to preserve globals, memory, ownership, or normal control flow. Similar call patterns do not establish identical callees. Represented captured-value reuse is distinguished from an unsupported assumption of callee purity.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Initial trace.** If opening calls return and destinations are valid, acceptance requires all eighteen initial halfword stores in order. Final contents alone are insufficient. With \(P=4\), the initial destinations are 8 and 4, followed by pairs at 512 and 256.

2. **Signed-halfword narrowing.** With hidden halfword negative one, the shifted initial halfword payload is 65,504 under the stated interpretation, not a saturated value.

3. **Distinct address-seed reads.** If the three chronological captures are 1, 2, and 3, the six destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Replacing all captures with the first value is unacceptable.

4. **First shared-state snapshot.** If its first capture is 3 and dependencies later change the global to 9, the specified later word payload is 96. A fresh-read payload of 288 would change the behavior.

5. **Shared-state and direct-base independence.** If the second shared-state capture is hexadecimal 00C000A5, its low-byte payload is 165 and its right-shift-by-22 byte is 3. If the corresponding later direct-base reads yield 100 and 200, the destinations are 117 and 217. The subsequent base-dependent word read is at 12,800, using the third direct-base capture.

6. **Third shared-state destination retention.** If that capture is 5, the retained destination is 167,772,180. Later changes to the global do not replace this destination.

7. **Separate fixed-word observations.** If the three fixed-address reads observe 11, 22, and 33, the calls after byte writes 8 and 5 receive second arguments 11 and 22 respectively. The later derived-address word store receives 33.

8. **Fresh selectors and nontermination.** A selector of 255 selects address 272. If later calls change the selector, the next explicit read selects the changed destination. In the terminal loop, the first retained upper-field payload is followed by zero payloads with fresh selectors; no successful return is expected.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention, hidden entry requirements, and auxiliary-result preservation rules.
- Identity, memory effects, ownership behavior, errors, and termination of indirect dependencies.
- Validity of zero and low addresses, permissions, alignment, endianness, and device-memory semantics.
- Complete global widths, overlap relationships, and object layouts.
- Fault handling, asynchronous mutation rules, and behavior outside the represented control flow.
- Application-level purpose and the behavior of regions reported as omitted.

These unknowns do not erase established capture boundaries, access widths, or operand dependencies.

## Evidence

This contract is based exclusively on the supplied static representation. The prior draft and feedback identify issues for review but do not independently establish behavior.

Static support includes the eighteen initial stores; three address-seed reads before six clears; three shared-state captures; three direct-base reads and retained-base reuse; separately timed fixed-address argument reads and store input; explicit access widths; indirect-result dependencies; global updates; and the unconditional terminal loop.

The supplied material also reports omitted unreachable regions and overlapping global symbols. Those reports limit completeness and layout confidence; they do not establish effects for omitted regions.

No implementation access, dependency inspection, runtime execution, or runtime tests have been performed. Numeric examples are conditional arithmetic consequences, not observed outputs.
