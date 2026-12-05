<!-- Trusted provenance: F-bfd7bdc228a5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bfd7bdc228a5

## Purpose

F-bfd7bdc228a5 performs an externally state-dependent sequence of indirect calls, memory accesses, and global updates, followed by an unconditional repeating phase.

**Established static evidence:** the supplied representation contains explicit 8-, 16-, and 32-bit accesses. Destinations depend on an explicit pointer’s numeric address, additional incoming machine state, global reads, dependency results, and values obtained through secondary result channels. Repeated accesses and reads separated by calls are significant parts of the represented behavior.

**Inferred intent:** the clearing and field-like accesses may serve initialization or control-state programming. No device, subsystem, object model, or application-level purpose is established.

This contract describes the supplied static representation. The accuracy of its recovered interface, arithmetic, and control-flow boundaries remains unresolved.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the represented body. |
| Second | 32-bit uninterpreted value | No explicit use in the represented body. |
| Third | Pointer to a signed 16-bit quantity, used through 32-bit address arithmetic | Its numeric address supplies initial destinations and arguments. |
| Fourth | 16-bit uninterpreted value | Supplies repeated initial halfword stores. |

The third input does not establish an array or allocation boundary. Multiplying its numeric address by 2, 64, or 128 produces absolute destinations, not ordinary element offsets. Its original pointed-to halfword is not explicitly read before the initial stores.

The absence of explicit uses of the first two inputs does not prove that they are irrelevant to the actual machine interface.

### Additional state

Execution also requires:

- Incoming state used to derive the first indirect-call destination.
- An incoming 32-bit quantity shifted left by four for an early argument.
- An incoming signed 16-bit quantity shifted left by five for initial stores.
- Global storage supplying address factors, data, and selectors.
- Secondary call-result state later used as addresses and arguments.

For clarity, this contract assigns descriptive roles to global storage without asserting semantic identities:

| Role | Established use |
|---|---|
| Address-factor global | Three separate early evaluations supplying six halfword-clear destinations. |
| Repeated-clear global | Explicit zero assignments at several phase boundaries. |
| Shared-data global | An early zero assignment, a later snapshot used in a shifted word store, another clear, and subsequent distinct reads. |
| Selector global | Separate later evaluations used directly as address factors; one snapshot also supplies a scaled word-read address. |
| Fixed word source | A represented 32-bit source at numeric address 68. |
| Reduced-result global | Receives an unsigned dependency result shifted right by 18. |

These roles do not establish disjoint storage. Physical widths and overlapping global views remain unresolved except where an access explicitly supplies a width.

### Output, preconditions, and errors

The nominal return type supplies no value. The visible path has no normal return: its final loop is unconditional.

Progress requires executable call destinations and valid accesses of the required width. Low addresses, including zero and one, must be accessible wherever reached. Alignment, byte order, and fault rules depend on the execution environment.

No explicit validation, bounds checking, error return, rollback, or recovery path appears. A dependency may fail to return or alter control flow; an access may fault before later behavior occurs.

## Behavior

### Widths and arithmetic

Byte, halfword, and word accesses carry 8, 16, and 32 bits respectively. Some call results are represented as 64-bit quantities split into low and high 32-bit components. These components are passed onward independently; high components also contribute to addresses.

A byte store retains only the low eight bits. A halfword store retains only the low sixteen bits. Numeric addresses and most arithmetic are represented at 32 bits.

Conditional arithmetic examples below use 32-bit modular machine arithmetic. This does not establish defined language-level behavior for signed overflow or signed left shifts.

Important width consequences include:

- A 32-bit quantity shifted left by sixteen has a zero low halfword. Further left shifts by eight or ten still leave a zero low halfword.
- Masking to thirty bits and shifting right by twenty yields at most 1,023.
- An unsigned 32-bit result shifted right by eighteen yields at most 16,383. Shifting that reduced quantity right by nineteen yields zero.

A computed zero value does not eliminate the associated store or preceding calls.

### Initial input-derived writes

Four indirect calls precede the first explicit store. The first receives twice the third input’s numeric address and the additional incoming word shifted left by four. The third receives the doubled input address in both represented argument positions. The second and fourth have no represented explicit arguments.

Let P be the third input’s numeric address, V the fourth input’s bit pattern, and S the low sixteen bits of the incoming signed halfword shifted left by five.

The initial halfword-store trace is:

1. V at 2P, then S at P.
2. V at 128P, then S at 64P.
3. Three pairs, each writing V at 128P and the low halfword of P shifted left by seven at 64P.
4. Four pairs, each writing zero at 128P and that same retained shifted-address halfword at 64P.

All eighteen stores are separate represented events. Aliasing between destinations does not authorize collapsing them into final memory values.

### Separate address-factor evaluations

The address-factor global is evaluated **three times before the first clear in this group**. In evaluation order:

| Evaluation | Subsequent use |
|---|---|
| First | Retained for all four large-scale clears. |
| Second | Retained to form the scale-32 destination. |
| Third | Supplies the scale-64 destination. |

The six 16-bit zero stores then occur in this order:

1. Third evaluation multiplied by 64.
2. Second evaluation multiplied by 32.
3. First evaluation multiplied by 1,048,576.
4. First evaluation multiplied by 524,288.
5. First evaluation multiplied by 1,048,576.
6. First evaluation multiplied by 524,288.

No represented call separates these three evaluations. Nevertheless, equality of their results is not established. Asynchronous changes, special storage behavior, or overlapping views must not be excluded by replacing them with one snapshot.

The last four destinations do share the **first retained evaluation**. They are not fresh evaluations of the global.

### Repeated-clear boundaries and call-derived halfword writes

The repeated-clear global receives zero after the address-factor clears and at further phase boundaries. Its label supplies no contractual reset semantics.

Intervening indirect calls receive zero-filled arguments, retained results, doubled values, and shifted fields. No visible success check gates continuation.

A substantial middle phase alternates call chains with halfword stores. Recurring address relationships include:

- A call-derived base and twice that base.
- The base plus its low 24 bits shifted right by fourteen.
- The base multiplied by 256.
- That multiplied destination plus another dependency result.

The masked-field adjustment is numeric addition, not a pointer load.

Stores include zero, low halfwords of shifted bases, retained earlier values, and narrowed dependency results. Several bases are formed by shifting a high result component left by sixteen; many associated stored halfwords therefore become zero under the stated arithmetic model.

One masked-field value is further shifted left by fifteen before narrowing to a halfword. It is not generally safe to classify this value as zero merely because neighboring stores are zero.

Later, the low 24 bits of a base shifted right by eight supply another destination. Stores use that transformed address, twice that address, and then the preceding base again. Four subsequent clears use the preceding base’s upper sixteen bits, scaled alternately by 8,388,608 and 4,194,304.

These relationships establish neither contiguous storage nor ownership boundaries.

### Literal-zero and secondary-result clears

A later phase explicitly sets arithmetic state to zero, makes calls using zero-derived arguments, and then performs twelve consecutive halfword stores. Under literal machine arithmetic, every one writes zero at address zero. The repeated-clear global is then assigned zero again.

These are not guarded null operations.

A subsequent chain produces a pointer-like primary result. Two halfword clears target twice its numeric value and then the value itself.

Four later groups instead use secondary result-channel values as bases. Each of the first three groups clears the doubled base, the base, the doubled base again, and the base again. The fourth clears the doubled base and base once each.

The nominal primary result alone cannot describe these interfaces.

### Byte selectors, word fields, and retained records

The later body repeatedly reads an unsigned byte from a computed address and stores a byte at the selected value plus seventeen. For these **byte-derived** destinations, the final numeric address lies between 17 and 272.

Stored bytes include zero, low bytes of scaled call results, low bytes of memory words, and narrowed upper fields of retained words. A selector byte is often reread after intervening calls. Each such read is fresh.

Other operations directly use a global or computed base plus seventeen. Those destinations do **not** inherit the 17–272 range unless their base is independently known to be an unsigned byte.

Word accesses commonly use a computed base plus twenty. Neighboring reads use offsets four and, in some later operations, 68. Repeated relationships involving an eight-byte advance do not establish an array, validated traversal, or fixed record count.

Some pointer-like snapshots are retained across calls while their addressed storage is read again later. Retaining an address does not retain its contents. In particular, later word reads through previously retained addresses remain fresh memory reads.

Direct byte-store pairs write the same byte first at base plus seventeen and then at base plus one. Another direct byte store uses a computed base plus twenty-eight.

### Significant global-read boundaries

The following distinctions between snapshots and fresh evaluations are established.

#### Shared-data global: early snapshot

The shared-data global is initially assigned zero after the secondary-result clears. Much later, following a word store derived from a high result component, it is read and retained **before an indirect-call chain**.

After that chain, the retained value shifted left by five supplies a 32-bit store at four times a new result plus twenty. There is no fresh read of this global at that store. The earlier explicit zero does not prove that the captured value is zero: dependencies have executed between the clear and capture.

#### Selector global: first capture

Earlier in the byte-update phase, a fresh evaluation of the selector global supplies a direct byte-clear destination at its value plus seventeen.

That captured value is subsequently passed, including in shifted form, through intervening calls. A later unsigned byte read uses twice the retained value plus one. Its result selects another byte-clear destination at the byte value plus seventeen.

This later byte read is fresh memory access, but its address uses the retained global snapshot rather than a fresh evaluation of the global.

#### Shared-data global: later clear and two distinct reads

After further record-related operations, the shared-data global is assigned zero again. The subsequent boundaries are:

- Five indirect calls execute, followed by a word clear at four times the resulting value plus twenty.
- The shared-data global is then freshly read and retained.
- Further calls execute before a byte store uses this retained snapshot’s low byte. A later byte store uses the same snapshot shifted right by twenty-two.
- Still later, after additional calls and a word read described below, the shared-data global is read **again**. This distinct evaluation is multiplied by 33,554,432 to capture a destination base before another call chain.
- After that chain, a word is stored at the captured destination base plus twenty.

The second fresh evaluation must not be replaced by the earlier retained snapshot or by the preceding clear.

#### Selector global: later fresh evaluations and scaled read

The low-byte store from the retained shared-data snapshot uses a **fresh** selector-global evaluation plus seventeen as its destination.

After another call chain, a further **distinct** selector-global evaluation is retained. Its value plus seventeen supplies the destination for the shared-data snapshot’s upper-field byte.

Following more calls, this retained selector value multiplied by 64 supplies a 32-bit read address. If that read produces X, a word store places X at 4X plus twenty.

The selector global is not reevaluated for that scaled word read. Its contents may have changed, but the address uses the retained snapshot.

#### Fixed word source: separate reads

At a retained computed base, a byte value 8 is written at offset seventeen. The following call obtains an argument from a fresh 32-bit read of numeric address 68.

After intervening calls, a byte value 5 is written at the same retained base plus seventeen. Its following call obtains an argument from **another** read of address 68. The first read is not reused.

Much later, another fresh read of address 68 supplies a word store at eight times a dependency result plus twenty.

A subsequent operation reads a word at address 68 plus a retained offset formed by masking a result to thirty bits and shifting right by twenty. That offset ranges from zero through 1,023. This is another read, not reuse of the fixed source’s earlier value.

### Reduced result and final repeating phase

Near the end, an unsigned dependency result shifted right by eighteen is assigned to the reduced-result global. The directly assigned value is at most 16,383. Subsequent calls need not preserve it.

Further operations include fresh byte reads from address one, zero byte writes selected by those reads, and word stores using retained selector values or zero-derived values.

Immediately before the final loop, a selector-address factor is zero. A dependency result scaled by four is retained, a byte is read from address one, and the scaled result’s low byte is stored at the selected value plus seventeen.

Each loop iteration then:

- Executes an ordered chain of five indirect calls.
- Freshly reads a byte from address one.
- Stores a byte at that selected value plus seventeen.
- Executes another ordered chain of five indirect calls and obtains a newly scaled result.

The first loop store uses bits 22 through 29 of the initially retained scaled result. At the end of that iteration, the separate snapshot supplying this stored field is explicitly set to zero. All subsequent loop stores therefore write zero, although fresh scaled results continue to supply call arguments.

The next iteration’s first call uses the selector captured for the preceding byte store. It does not pre-read the next selector.

No visible exit, delay guarantee, termination counter, or error check exists.

## Side effects

Observable behavior includes indirect calls, explicit global assignments, and memory accesses in represented order. Repeated writes are significant even when their addresses and values coincide.

Calls may alter globals, selector storage, pointed-to words, or other shared memory. A retained snapshot survives as a represented value; it does not establish that its source storage remains unchanged.

No allocation, release, or ownership-transfer operation is independently identified. Passing an address to an unknown dependency establishes neither borrowing nor retention, allocation, or release.

Earlier effects are not rolled back if a later access or call fails. Idempotence, reentrancy, thread safety, and safe repeated invocation are not established.

## Dependencies

F-bfd7bdc228a5 is the only supplied mapped opaque function ID. No outgoing dependency has an independently established opaque identity or contract.

Outgoing interfaces include calls with zero through four represented arguments, scalar results, pointer-like results, represented 64-bit results, and secondary result-channel values.

Dependency identity and equivalence between call sites are **documented_only**. Similar address arithmetic does not prove that calls reach the same dependency.

No dependency is established as pure, normally returning, nonblocking, infallible, global-preserving, or memory-preserving.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial trace

Given returning early dependencies, valid destinations, P = 256, and V = 0x1234:

- The first halfword store writes 0x1234 at 512.
- The next writes S at 256.
- The scaled destinations are 32,768 and 16,384.
- The retained shifted-address halfword is 0x8000.
- Each of the final four pairs writes zero at 32,768 and then 0x8000 at 16,384.

Matching only final memory is insufficient.

### Three address-factor evaluations

If the three ordered evaluations return 1, 2, and 3, the six zero-store destinations are:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using one value for all six destinations would violate the represented read boundaries.

### Snapshot across calls

If the early shared-data snapshot is 3 and dependencies subsequently change its source global to 9, the later shifted word store uses 96, not 288, under the stated arithmetic model.

Conversely, the distinct shared-data evaluation used for the later destination calculation must observe the value available at that later read.

### Retained selector and fresh data

If the later retained selector snapshot is 2, the subsequent scaled word read targets address 128 even if dependencies change the selector global to 7.

If the word at address 128 is then 11, the associated word store writes 11 at address 64.

### Separate fixed-source reads

If the three direct reads of address 68 return different words, the calls following byte writes 8 and 5 receive their respective newly read words. The later word store receives the third word. No equality is required.

### Final loop

If address one repeatedly supplies 4, the pre-loop and loop byte stores target address 21. The pre-loop store uses the scaled result’s low byte; the first loop store uses its specified upper field; subsequent loop stores write zero.

No normal return is expected if accesses succeed and all dependencies return.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the nominal interface and additional incoming state.
- Dependency identities, calling conventions, and secondary-result semantics.
- Whether represented 64-bit results are scalar or paired machine results.
- Global access widths where not explicit, overlap, and storage semantics.
- Byte order, alignment, faults, and asynchronous mutation.
- Language-level semantics of signed shifts and overflowing arithmetic.
- Ordering between independent operand reads within a single expression.
- Executability of unusual address scaling and low-address accesses.
- Dependency effects on control flow, ownership, and shared memory.
- Actual reachability of the final loop.

No subsystem-level success condition is established.

## Evidence

The contract relies on explicit operations in the supplied static representation: nominal input widths, access widths, ordered stores and calls, three separate early address-factor evaluations, retained global snapshots, later fresh global reads, separate fixed-source reads, narrowing arithmetic, and an unconditional final loop.

Comments, labels, prior prose, and feedback do not independently establish behavior or intent. No separate implementation or dependency inspection, runtime execution, or runtime tests have been performed.
