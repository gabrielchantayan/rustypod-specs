<!-- Trusted provenance: F-d5acad22e7df; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d5acad22e7df

## Purpose

F-d5acad22e7df selects one of two memory-mutating paths according to whether its first argument is zero. Both paths invoke dependencies and reach exceptional operations; neither has an established ordinary return.

The nonzero path retains a halfword, publishes an execution-storage address, and uses the retained value after calls. The zero path performs interconnected memory mutations, acquires shared pointers at distinct boundaries, writes through numerical dependency results, prepares execution storage, and exposes argument storage to a dependency.

An application-level service is not established. The evidence does not establish allocation, object construction, text output, successful initialization, or recoverable errors.

All effects below are conditional on reaching them. Required preceding accesses must succeed, dependencies must return where continuation is necessary, and arithmetic must admit the represented interpretation. No rollback is established.

This document specifies selected detailed relationships, not a complete replacement oracle for every zero-path memory event. Source-visible dataflow omitted from the contract is explicitly identified under **Uncertainties**; it is not permission to omit those effects from an implementation.

## Interface

### Arguments and implicit inputs

The represented interface contains nine 32-bit argument positions.

| Position | Established use |
|---|---|
| 1 | Path selector and operand of signed right shifts on the nonzero path. |
| 2 | No direct use of its incoming value is established. |
| 3 | Numerical contribution to the first direct zero-path store destination. |
| 4 | Base of the initial nonzero-path halfword read. |
| 5 | Its storage address participates in calculations and is eventually exposed to a dependency. |
| 6 | No direct use of its incoming value is established. |
| 7 | Its represented storage is cleared after the storage-exposing call returns. |
| 8 | No direct use of its incoming value is established. |
| 9 | Its represented storage receives a derived value shifted left four bits. |

Argument storage is distinct from memory addressed by an argument’s incoming value. Clearing argument 7 is not a write through its incoming value. Caller visibility of such assignments is **documented_only**.

Implicit inputs include an incoming return link, other incoming execution values, existing execution-storage contents, and shared memory. These are not established additional public parameters.

No validated buffer layout or minimum allocation size is established. Destinations include numerical addresses obtained from narrow values, products, doubled values, dependency results, and signed displacements.

### Widths and results

Bytes are 8 bits, halfwords 16 bits, and words and numerical addresses 32 bits. Two dependency results are represented as 64 bits and consumed as lower and upper 32-bit words.

Unsigned narrow reads zero-extend. Signed narrow reads sign-extend in their represented uses. Narrow stores retain the low 8 or 16 bits of a meaningfully evaluated value.

No ordinary return value, status code, length, ownership-bearing result, or recovery token is established.

## Behavior

### Ordering and aliasing

Zero selects the zero path; every other 32-bit argument-1 pattern selects the nonzero path.

Read and write history is material:

- Repeated stores remain separate events, even when their destinations and contents match.
- Retained captures are not interchangeable with later reads.
- Shared acquisitions occur at their stated boundaries, after preceding mutations.
- A later overwrite does not erase an earlier observable write.
- Calls do not establish preservation of globals, execution storage, or referenced memory.

Calculated regions, absolute locations, argument storage, execution storage, and dependency-associated locations are not established to be disjoint. Earlier stores can therefore alter later acquired pointers, values, or destinations.

### Nonzero path

An unsigned halfword is retained from argument 4’s base plus 0x38.

Before the initial calls, a word-sized store publishes an execution-storage address. Its destination is formed using two signed right shifts of argument 1:

- The first shift is by twelve bits; its result is also assigned to execution storage.
- A word read at that result plus 0x38 supplies an eight-bit second shift count.
- The second shift result, displaced by 0x74, is the publication destination.

Extracting eight count bits does not establish masking to the range 0–31.

F-unresolved-01 is called after publication. Its target is the incoming return link with its lowest two bits cleared, plus 0x5B8 under unsigned 32-bit arithmetic. F-unresolved-02 follows and supplies a represented 64-bit result.

If both return, the retained halfword’s low byte is stored at an implicit incoming base plus 0x0F. A halfword store then targets the retained halfword’s unsigned numerical value plus 0x28—not argument 4’s base plus that value. Its contents are the low halfword of an execution-storage address displaced by 0x398.

Three execution-storage word assignments follow, retaining an execution-storage address multiplied by 0x4000, the zero-extended halfword capture, and the published address, in that order. The multiplication has a represented signed interpretation; unrestricted wrapping is not established.

F-unresolved-03 receives the lower result word, upper result word, and 0x74. If it returns, execution reaches an invalid-instruction boundary.

### Zero path: entry and early shared acquisitions

F-unresolved-04 precedes the first direct zero-path store. Its target is the aligned incoming return link plus 0xF38 under unsigned 32-bit arithmetic.

After it returns, a halfword store targets argument 3 plus an implicit incoming base. Its contents are the low halfword of another implicit incoming value.

The early mutation phase captures a word at one incoming base plus 0x44 and an unsigned byte at another incoming base plus 5. The byte participates in address products. Memory associated with F-2317c813765f supplies a word at displacement 0x64 and receives successive word stores at displacement 0x44. Those stores carry first the captured word and later words obtained through calculated regions. F-2317c813765f is not called.

Three shared pointer acquisitions divide this phase:

**First shared pointer.** This acquisition occurs after repeated stores through the earlier dependency-associated capture and through multiplied addresses. Before acquisition, the sequence has already performed repeated link stores at displacement 0x54 and narrow stores at calculated destinations.

A word is then read from the current multiplied region plus 0x14. Its low byte is written through the shared pointer source at displacement 0x0D. A new calculated base combines the address of argument 5’s storage with the earlier dependency-associated capture. That base receives links at 0x14 and 0x34; the retained first pointer receives a link at 0x54. A further product combines twice the new base with the current multiplied address.

The retained first pointer subsequently supplies narrow-store destinations, a word read at 0x44, and a halfword destination incorporating twice the new base and a retained numerical constant. Thus acquisition cannot be moved ahead of the preceding mutations without an additional nonaliasing guarantee.

**Second shared pointer.** This is acquired after the first-pointer phase has performed its calculated halfword store, captured the first region’s word at 0x44, installed a self-link in the new calculated region, and written bytes through the first pointer.

Immediately afterward, a halfword-access pointer is captured from F-2317c813765f-associated memory at displacement 0x64. This is a fresh read of that location, not reuse of its earlier word capture.

Subsequent byte stores precede reads of a link at the calculated region plus 0x74, its unsigned byte at plus 5, and a word at the second shared pointer plus 0x64. These values drive halfword stores, repeated self-links, and successive squared-product addresses. The retained second pointer is also used later as a stored link and as the basis of F-unresolved-05’s first operand.

**Third shared pointer.** This is acquired only after those squared-product mutations and repeated self-links. A word at its source-supplied base plus 0x64 is acquired before further derived reads and stores.

The retained third pointer supplies a halfword-store base. Its captured word participates in byte values and address calculations involving an implicit incoming value and the address of argument 5’s storage. These calculations also use a bit retained from the sign bit of a later unsigned word.

The remaining individual early-chain products and link mutations are not fully enumerated here. Their exact omitted dataflow is **documented_only**, not an equivalent-final-graph allowance.

### Zero path: call-boundary captures and result-directed stores

Before the next two calls, execution retains:

- The halfword-access pointer described above.
- A word from a separate shared source.
- A derived region used after the calls.
- An address-like value combining the retained pointer, argument-storage addresses, captured shared data, and the retained sign bit.

The shared-word acquisition occurs after a calculated word store at displacement 0x14. Another derived word read at displacement 0x64 follows it before the calls.

F-unresolved-05 receives the second shared pointer displaced backward by 0x80, a captured word, and a word read through another derived address. F-unresolved-06 follows and produces a represented 64-bit result.

Its result directs three halfword stores:

| Order | Numerical destination | Contents |
|---|---|---|
| First | Lower 32-bit result word | Its low 16 bits |
| Second | Same lower-word destination | Same low 16 bits |
| Third | Upper 32-bit result word | Its low 16 bits |

These are stores through the result words themselves, not two fields of a returned object.

The retained halfword pointer then receives its own low 16 address bits. Its unsigned numerical address, logically shifted right two bits, is assigned to twelve execution-storage word locations. Four assignments precede a halfword store at the retained derived region plus 0x0A; eight follow it. That intervening store carries the low halfword of the retained address-like value.

A word-sized zero is stored at the shifted pointer address plus 0x14. An apparent absolute word store at 0x54 then receives a fresh word read from the derived region plus 0x54.

The pre-call shared-word capture supplies a base for reads at 0x34 and 0x74. Between and after these reads, an apparent absolute word store at 0xC4 receives the retained address-like value, and link stores connect the captured base, shifted pointer, and derived region.

A widening transfer uses the unsigned word read at 0x34, logically shifted right four bits, as its base. A halfword read at that base plus 0x26 is zero-extended and stored at the base as a full word.

### Zero path: later acquisitions and absolute-byte reloads

A later shared word is acquired after a derived region has received links at 0x34 and 0x14 and an unsigned byte has been captured from the earlier shared-word-derived base plus 5. The newly acquired word becomes a base for a byte store at 9 and a word link at 0x54. It is not interchangeable with the pre-call shared capture.

After further doubled-address mutations, a separate shared base is acquired. This boundary follows a byte store at a derived doubled address plus 0x18 and precedes fresh word reads from a quadrupled region plus 0x14 and a doubled region plus 0x64. Those reads feed stores at the newly acquired base plus 0x34, 0x15, and 0x44; the 0x34 location is overwritten with the quadrupled region’s address. A fresh read at the new base plus 0x64 then contributes downstream byte values and linkage.

The absolute-byte sequence includes these acquisition boundaries:

- Address 0x31 receives the low byte of a derived base. It is then read for a derived-destination byte store. Additional word, byte, link, and constant stores intervene before a second read of 0x31 supplies another derived-destination store. The second consumption is a reload, not a retained-byte use.
- Address 0x29 receives a derived address’s low byte. A read of 0x29 supplies the store at 0x35.
- A halfword store then occurs, followed by acquisition of a shared word at numerical address 0x64 and a derived self-link store.
- Only afterward is 0x29 read again for a byte store at a derived base plus 9.
- A separate linkage-word source is acquired next. Address 0x2D receives the low byte of the captured word from 0x64.

Intervening calculated stores may alias 0x31, 0x29, or their pointer sources. Later reloads must consume the then-current contents.

The captured word from 0x64 becomes a base for a read at 0x74 and participates in links through the newly acquired linkage word. Additional shared bases are acquired successively after intervening mutations, not all at entry. Locations associated with F-f340659a945a and F-7789da112c5d subsequently participate in this linkage and signed-addressing sequence without either function being called.

Reached memory also receives word constants 0x6D, 0x61, and 0x6C and byte constant 0x3D. These do not establish text output.

### Conditional exceptions and signed addressing

A conditional route compares two signed 32-bit addition-overflow predicates:

1. Overflow from adding a retained sign-extended byte to a captured word.
2. Overflow from adding a retained zero-or-one bit to the represented 32-bit result of that addition.

The bit comes from an earlier unsigned word’s sign bit. It is not recomputed from the sum.

Exactly one true predicate selects a software interrupt with immediate 0x4E6169, followed by a secure-monitor operation with immediate 7 if execution continues. Predicate agreement bypasses both. Memory mutation is represented afterward.

Later accesses use sign-extended halfwords as bases and displacements, including a halfword destination equal to three times a signed halfword. Signed bytes also become numerical bases. A signed byte widened for a halfword store preserves its sign, so −1 supplies 0xFFFF.

Three early byte stores have no established initial value. One is followed by a defined-byte store to the same represented destination; another precedes replacement of the destination base; the third precedes a defined-byte store using a different expression. None may be removed or assigned an invented value.

### Late captured-word derivation

A retained layout seed is acquired earlier by reading a signed halfword from a calculated address, using that signed value as a base displaced by 0x44, and retaining the resulting word. Subsequent accesses through the seed include offsets 4, 0x14, 0x64, and 0x74. It is later shifted for exposed execution-storage contents.

Near the end of mutation, a newly acquired shared base participates in the following relationships:

- A word factor is read from the active region plus 0x44; a signed halfword multiplier is then read from the active region plus the newly acquired base.
- The multiplier-addressed region receives two self-link stores at 0x54. Byte stores at the new shared base plus 0x11 occur between and after them.
- A nested word-read chain starts at the multiplier times the retained factor, displaced by 0x44. Its result supplies the base of a read at 0x74, whose result supplies the base of a read at 0x14.
- From the resulting node, a word at 0x14 is retained. That same field is then overwritten with the active region shifted left one bit.
- A fresh word read at the retained successor plus 0x14, multiplied by the signed halfword, forms a product address. This read occurs after the doubled-value store; aliasing may make that store affect it.
- After another self-link and byte mutation, the word at the product address plus 0x74 is captured for later execution-storage copies.
- The product is multiplied by the signed halfword again before further reads and stores.

After that capture, further self-links, the third unresolved-byte store, fresh reads, and narrow stores occur before exposure. The later defined-byte store corresponding to that unresolved history targets twice the multiplied product plus 0x11; it is not established to share the earlier destination.

The captured word is therefore neither an unconstrained input nor simply a field of the layout seed. Its producer depends on signed addressing, nested reads, preceding mutations, and acquisition timing.

### Execution-storage exposure and termination

Before F-unresolved-07, the represented preparation includes:

| Content | Assignments |
|---|---:|
| Retained halfword pointer, unshifted | Fourteen |
| Its unsigned address shifted right two bits | Twelve, earlier |
| Zero | Four |
| Layout seed shifted left four bits | Argument 9 and one other word |
| Layout seed shifted left eight bits | One retained location and three copies |
| Late captured word described above | One retained location and two copies |

These count assignments, not guaranteed distinct physical locations or preserved final contents.

F-unresolved-07 receives the address of argument 5’s storage and two zeros. Its target was retained earlier. No contiguous public buffer layout or pointer-retention permission is established.

If it returns, argument 7’s storage is cleared first. A word receives 0x08400E1C, then four additional word clears occur. These include locations previously assigned shifted- and unshifted-pointer copies.

F-cdec09f5d432 then receives a freshly acquired shared operand and three zeros. The independent width of that final shared acquisition is unresolved.

The terminal exceptional operation has immediate zero and auxiliary operand 0x08401154. The representation attributes a result to it and depicts F-unresolved-08 as an invocation through that result. Neither continuation nor callability is established.

## Side effects

Effects include memory reads; byte, halfword, and word stores; execution-storage assignments; address publication; argument-storage exposure; calls; and exceptional operations.

No allocation, release, ownership transfer, lifetime extension, retention right, transaction, synchronization, or cleanup protocol is established. Unknown callees are not assumed to preserve globals or to own or release memory.

An interruption can leave any completed prefix of effects.

## Dependencies

| Opaque identity | Established role |
|---|---|
| F-2317c813765f | Associated memory read and modified; no direct call. |
| F-f340659a945a | Associated locations used in linkage and signed addressing; no direct call. |
| F-7789da112c5d | Associated locations used in linkage and signed addressing; no direct call. |
| F-cdec09f5d432 | Late call with a fresh shared operand and three zeros. |
| F-unresolved-01 | Initial nonzero-path return-link-derived call. |
| F-unresolved-02 | Nonzero-path 64-bit result producer. |
| F-unresolved-03 | Consumer of both result words and 0x74. |
| F-unresolved-04 | Initial zero-path return-link-derived call. |
| F-unresolved-05 | Intermediate call with three represented operands. |
| F-unresolved-06 | Zero-path 64-bit result producer. |
| F-unresolved-07 | Argument-storage-exposing call. |
| F-unresolved-08 | Invocation through the terminal operation’s attributed result. |

Identities distinguish roles, not necessarily concrete targets. Complete calling conventions, implicit inputs, preservation, ownership effects, and return behavior are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. Preceding events must complete and required arithmetic and accesses must be meaningful.

| Condition | Required observation |
|---|---|
| Argument 1 is −1. | The nonzero path is selected. |
| The retained halfword is 0x12AB and a callee changes its source. | The later capture-dependent byte remains 0xAB; its halfword destination is 0x12D3. |
| F-unresolved-04 does not return. | The first direct zero-path halfword store is not reached. |
| F-unresolved-06 returns lower word 0x12345678 and upper word 0x23456789. | Two halfword stores of 0x5678 target 0x12345678, then one of 0x6789 targets 0x23456789. |
| Both result words are equal. | All three store events remain required. |
| A preceding calculated store changes a shared pointer source. | Its later acquisition uses the changed source; entry-time caching is not equivalent. |
| An intervening store changes 0x31 between its two later reads. | The second derived-destination store uses the reloaded byte. |
| An intervening mutation changes 0x29 before its later derived-destination use. | That use consumes the later read, not the byte originally written there. |
| The widening transfer reads 0xFFFF. | A full-word store writes 0x0000FFFF. |
| Overflow operands are 1, 0x7FFFFFFF, and retained bit zero. | Predicate disagreement selects the exceptional route. |
| Overflow operands are −1, 0x80000000, and retained bit one. | Both predicates are true under the represented calculation; the route is bypassed. |
| The late retained successor aliases the node whose 0x14 field is doubled. | The subsequent successor-field read occurs after that overwrite. |
| F-unresolved-07 examines exposed storage. | The five post-call clears have not yet occurred. |
| F-unresolved-07 changes the final shared source and returns. | The later fresh acquisition can reflect that change. |

## Uncertainties

The following remain **documented_only**:

- Valid entry states, application purpose, execution extent, and ordinary return.
- Physical layout, aliasing, alignment, byte order, mappings, permissions, and lifetimes.
- Origins of implicit inputs and caller visibility of argument-storage assignments.
- Initial values and concrete consequences of the three unresolved-byte histories.
- Dependency preservation, ownership, retention, release, and nonreturning behavior.
- Negative signed-right-shift semantics and excessive shift counts.
- Signed arithmetic overflow, address products, numerical pointer conversions, and signed left shifts where their evaluation is not established.
- Exceptional-handler behavior, privilege requirements, and continuation.
- Independent width of the final shared acquisition.

**Document coverage limits:** individual early squared-product recurrences, many intermediate link updates, and the complete sequence of later shared-base acquisitions and signed-addressing mutations are source-visible but not exhaustively specified here. Their exact address/value dataflow and event order remain **documented_only in this contract**, rather than unknown in the supplied representation. The acquisition boundaries, reloads, late capture derivation, and acceptance examples above do not authorize replacing omitted mutation sequences with an equivalent final state.

**Inferred intent:** repeated linkage and distributed storage preparation may indicate state construction. This establishes no object format or application service.

## Evidence

Established static evidence consists of the supplied representation’s branch condition, access widths, signed and unsigned roles, address relationships, acquisition timing, repeated stores, call boundaries, storage preparation, and exceptional predicates.

Comments, names, prior prose, and reviewer feedback are not independent behavioral evidence. The representation does not prove that every depicted access or continuation is executable.

No runtime tests, execution traces, dependency execution, or live-memory inspection have been performed. Successful execution and unresolved behavior are not claimed.
