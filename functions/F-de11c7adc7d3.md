<!-- Trusted provenance: F-de11c7adc7d3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-de11c7adc7d3

## Purpose

F-de11c7adc7d3 performs an ordered sequence of indirect calls and memory accesses. If all preceding operations complete, it enters an unconditional infinite loop containing further calls, selector-byte reads, and byte writes.

An application-level purpose is not established. Repeated clearing and scaled-address writes may suggest initialization or device control, but that is **inferred intent**, not a behavioral guarantee. The represented behavior includes unconditional halfword writes to address zero and depends on implicit incoming machine state.

This contract distinguishes:

- **Established static evidence:** operations, widths, and sequencing present in the supplied representation.
- **Conditional deductions:** consequences requiring specified arithmetic, valid accesses, and returning dependencies.
- **documented_only unknowns:** unresolved platform, dependency, and representation details.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use is shown. |
| Second | 32-bit uninterpreted value | No explicit use is shown. |
| Third | Pointer to a signed 16-bit element, repeatedly converted to a 32-bit numeric address | Supplies direct and scaled write destinations and dependency arguments. |
| Fourth | 16-bit uninterpreted value | Supplies the bit pattern for several initial halfword stores. |

For this specification:

- **P** is the third argument’s numeric address.
- **V** is the fourth argument’s 16-bit bit pattern.
- **Low16** and **Low8** retain the least significant 16 and 8 bits.
- Offsets are measured in bytes.

These are specification terms, not source identifiers or additional inputs.

The third argument is not established to designate an array. Destinations such as 64 times P and 128 times P scale the pointer’s numeric address; they are not ordinary adjacent-element accesses. No length, capacity, or writable extent is supplied.

### Implicit inputs

Execution also depends on:

- Incoming control-related state determining the first indirect-call target.
- An incoming 32-bit register quantity shifted left by four for the first call.
- An incoming signed 16-bit register quantity shifted left by five for early stores.
- A global 32-bit address seed, read separately three times before the first global-derived clearing store.
- Primary and secondary dependency outputs.
- Global values and memory contents read later.

The explicit arguments therefore do not determine the complete access trace.

### Outputs, errors, and termination

No return value is declared, and no normal return is represented.

There is no represented error result, validation branch, recovery path, or rollback. An invalid call target, inaccessible address, unsupported alignment, or nonreturning dependency may prevent later operations. Platform-specific fault behavior is **documented_only**.

If execution reaches the terminal loop and its operations continue completing, the function does not return.

### Preconditions for a successful execution prefix

Every reached indirect target must be executable under the applicable calling convention. Every reached memory access must permit its represented width and address. Dependencies must return for subsequent operations to occur, and implicit incoming state must be meaningful.

No checks enforce these conditions. An ordinary non-null third argument does not establish safety.

## Behavior

### Arithmetic and access interpretation

The representation uses 32-bit address-forming quantities, 8-bit byte accesses, 16-bit halfword stores, and 32-bit word accesses. Some dependency results are represented as 64 bits and consumed as separate low and high 32-bit components.

Explicit narrowing discards higher bits. Right shifts of unsigned 32-bit quantities are logical.

Several address expressions involve signed multiplication or signed left shifts. Their behavior for negative operands and overflow cannot be established as portable arithmetic from the supplied representation. Deductions involving truncation of such address expressions are conditional on a 32-bit modular machine interpretation.

Endianness is unknown. A halfword store specifies a 16-bit bit pattern, not the order of its constituent bytes. Access atomicity and alignment requirements are also unknown.

### Initial calls

Four indirect calls precede the first direct store:

| Call-site reference | Represented arguments |
|---|---|
| F-indirect-01 | Twice P; the incoming implicit 32-bit quantity shifted left by four |
| F-indirect-02 | No explicit arguments shown |
| F-indirect-03 | Twice P in both represented argument positions |
| F-indirect-04 | No explicit arguments shown |

These opaque references identify sites for this document, not resolved dependency identities. The first target depends on incoming control state. The next three targets are constructed from embedded constants.

No call-result success checks are shown.

### Initial eighteen halfword stores

After the four calls return, the direct write trace is:

| Order | Destination | Stored 16-bit pattern |
|---|---|---|
| 1 | Twice P | V |
| 2 | P | Low16 of the incoming signed halfword shifted left by five |
| 3 | 128 times P | V |
| 4 | 64 times P | The same narrowed shifted incoming halfword |
| 5–10 | Three repetitions: 128 times P, then 64 times P | V, then Low16 of P shifted left by seven |
| 11–18 | Four repetitions: 128 times P, then 64 times P | Zero, then Low16 of P shifted left by seven |

The halfword originally stored at P is not directly read in this sequence.

Aliasing does not remove any store. If computed destinations coincide or overlap, the represented order still applies. Repeated stores are part of the trace even when their values and destinations are unchanged.

### Three seed reads and six clearing stores

Following the eighteenth initial store, the representation performs **three separate reads of the same global address seed before the first clearing store**.

Their order and roles are:

1. **First seed observation:** captured for the four later stores scaled by 1,048,576 and 524,288.
2. **Second seed observation:** used to construct and retain the destination scaled by 32.
3. **Third seed observation:** used to construct the destination of the first clearing store, scaled by 64.

The subsequent write order is:

| Clearing-store order | Destination | Width and value |
|---|---|---|
| 1 | 64 times the third seed observation | 16-bit zero |
| 2 | 32 times the second seed observation | 16-bit zero |
| 3 | 1,048,576 times the first seed observation | 16-bit zero |
| 4 | 524,288 times the first seed observation | 16-bit zero |
| 5 | 1,048,576 times the first seed observation | 16-bit zero |
| 6 | 524,288 times the first seed observation | 16-bit zero |

No dependency call occurs between these three represented reads. This does not establish that their returned values are equal: asynchronous mutation, memory-mapping behavior, and the executable’s actual access semantics are unresolved.

The observations are captured before the first clearing store. Consequently, even if a clearing destination aliases the seed’s storage, this sequence does not represent a fresh seed read for the later five destinations.

A single-seed description is valid only under an explicit **stable-global assumption**: all three reads return the same 32-bit value. No such assumption is otherwise made here.

After all six clearing stores, the function clears a reset-associated global and proceeds into additional indirect-call chains.

### Call chains and returned-address writes

The following chains combine zero arguments, prior results, and shifted results. Some results are split into low and high 32-bit components. High components supply later address bases and arguments.

Reset-associated global clearing recurs between groups of calls. These calls cannot be treated as pure calculations: their memory effects, global effects, and secondary outputs are unresolved.

A substantial middle section forms address bases by shifting returned high components left by sixteen. Halfword-store groups include, in order:

- A store at twice the constructed base.
- A store at that base plus an offset obtained by masking the base to 24 bits and logically shifting right by fourteen.
- In some groups, another store at twice the base.
- A store at the base itself.

Later groups use 256 times a constructed base, sometimes plus a dependency-returned offset. Calls occur between some stores; those intervening calls remain part of the behavior.

Under 32-bit modular arithmetic, a base formed by shifting left sixteen has sixteen low zero bits. Its Low16 value is zero, as are the narrowed results of shifting it left by eight or ten. A further left shift of sixteen or more erases all its retained bits.

Another represented value is obtained by masking a 32-bit quantity to 30 bits, shifting right twenty, then shifting left fifteen and narrowing to sixteen bits. Only bit twenty of the masked quantity affects the final halfword: the result is zero or `0x8000`.

These arithmetic deductions do not establish bounds, allocation extents, or validity of any destination.

### Unconditional zero-address clearing

A later block explicitly establishes zero-valued address-forming quantities. Its twelve halfword stores all have destination address zero and value zero in the represented dataflow.

They are unconditional if execution reaches that block. They are not an error-handling branch.

If address zero rejects halfword writes, the first store may fault. If writable, all twelve stores remain represented operations. Mapping address zero to a device could make repetition observable, but such a mapping is not established.

Subsequent groups obtain pointer-like values from primary or secondary dependency outputs and clear halfwords at each value and twice its numeric address. Some pairs repeat. No ownership or validity guarantee accompanies these outputs.

### Byte routing and word-state operations

The later section repeatedly alternates indirect calls with byte and word accesses.

A recurring routing operation reads an unsigned byte, zero-extends it, adds seventeen, and uses that sum as a byte-write destination. For this pattern, the destination is between 17 and 272 inclusive. The loaded byte selects an address; it is not established to be a pointer field.

Selector-read addresses vary. They include address one, scaled quantities plus one, and expressions derived from earlier selector values. The 17–272 bound applies to the destination selected by an unsigned byte, not to the address from which that byte is read.

Other writes use a global value or a word-loaded value directly as a base plus seventeen. Those destinations do not have the selector-byte bound.

Represented ordering includes:

- Writing a routed byte, making calls, then reading the selector again before another routed write.
- Reading words and storing or forwarding their contents.
- Writing matching byte values at base plus seventeen and then base plus one.
- Writing byte value eight at a captured base plus seventeen, making calls, then writing five at that same captured destination.
- Clearing an auxiliary global, making calls, and subsequently reading that global.
- Reading an address-bearing global at multiple separate points.

These repeated reads must not be replaced by an assumed earlier value. Dependencies are not established to preserve the relevant storage.

Word-store destinations frequently have the form four times a computed quantity plus twenty. Other scales include eight, sixteen, 512, and 4,096. Stored values include zero, scaled quantities, returned values, loaded words, and extracted bit fields.

One later access cluster reads 32-bit fields at a computed base and base plus four and passes base plus twelve to dependencies. This establishes those particular offsets and widths, not a verified object type, allocation, or shared layout for all scaled accesses.

There are also fixed low-address word reads, including address 68. Independent reads appearing within one compound expression do not have an established relative evaluation order beyond their dependence on the enclosing operation.

### Supervisor-associated update and terminal loop

Near the end, an unsigned 32-bit dependency result is logically shifted right eighteen and stored to a supervisor-associated global. The value is therefore between zero and 16,383.

A later result is independently shifted right eighteen. Shifting that already reduced unsigned value right nineteen produces zero.

Further calls and word stores precede the loop. The function then obtains a dependency result, shifts it left by two into a retained 32-bit quantity, reads an unsigned selector byte from address one, and writes the quantity’s Low8 value to selector plus seventeen.

Each loop iteration contains:

- Five dependency calls before the next selector read.
- A fresh unsigned selector-byte read from address one.
- A routed byte store using that selector plus seventeen.
- Five more dependency calls.
- Acquisition of another result shifted left by two.

The first iteration’s routed store uses bits 22–29 of the retained shifted quantity captured before loop entry. At the end of that iteration, the separate value supplying this routed byte is set to zero. Every subsequent iteration’s routed byte store therefore writes zero.

The newly acquired shifted results still supply later call arguments; their continued acquisition is not eliminated by the zero routed-byte value.

No loop exit is represented. Dependencies or other actors may change address one between reads, so successive routed destinations need not match.

## Side effects

The established side-effect surface comprises indirect calls, direct memory reads, 8-, 16-, and 32-bit writes, global clearing and rereading, the supervisor-associated update, and indefinitely repeated loop activity.

The global-seed clearing phase specifically includes three ordered seed reads followed by six ordered halfword stores. Neither combining the reads nor describing only final memory contents preserves that represented trace without additional assumptions.

No explicit allocation, release, ownership transfer, lock, memory barrier, or transaction is established. Returned addresses are not known to be owned, borrowed, allocated, or valid across later calls.

No rollback is shown. Completed earlier operations remain part of the trace if a later operation fails. Reentrancy, concurrency safety, and device-memory semantics are **documented_only**.

## Dependencies

F-indirect-01 through F-indirect-04 are opaque references to the first four call sites. They do not assert distinct implementations or shared implementations.

All subsequent indirect dependency identities remain **documented_only**. Similar target-construction patterns do not establish equal targets or equal semantics.

The representation consumes primary 32-bit outputs, paired 32-bit components of represented 64-bit outputs, and secondary register outputs. The complete calling convention and dependency signatures are unresolved.

No dependency is assumed to preserve globals, preserve pointed-to contents, maintain pointer validity, allocate memory, or release memory. Zero arguments do not establish reset semantics; ignored results do not establish absence of side effects.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial writes

With valid targets, returning dependencies, writable destinations, and defined arithmetic, the first direct store writes V at twice P. The second writes the narrowed shifted implicit halfword at P.

Treating P as an ordinary output buffer and omitting the scaled destinations does not preserve the behavior.

### Distinct seed observations

Suppose the three ordered seed reads return 1, 2, and 3 respectively, and all accesses are permitted. The six zero-halfword destinations must be:

| Store | Destination |
|---|---|
| 1 | 192 |
| 2 | 64 |
| 3 | 1,048,576 |
| 4 | 524,288 |
| 5 | 1,048,576 |
| 6 | 524,288 |

All three reads precede the store at 192. Using the first observation for every destination would be incorrect.

### Stable seed

If all three seed reads return the same value S, the clearing destinations simplify to 64S, 32S, 1,048,576S, 524,288S, 1,048,576S, and 524,288S. This simplification requires the stated stability assumption; it does not remove the three represented reads.

### Repeated and invalid destinations

If initial scaled destinations coincide, all eighteen initial stores retain their order.

If execution reaches the twelve-store zero-address block and address zero rejects halfword writes, no recovery or returned error is established.

### Selector boundary and mutation

A selector byte of 255 selects destination 272, not a negative address.

If a selector changes across intervening calls, a later reread selects its destination from the newly read byte. Likewise, a dependency’s mutation of the auxiliary global can affect calculations using a later global read.

### Supervisor and loop

A relevant unsigned result of `0xFFFFFFFF` produces supervisor-associated value 16,383 after shifting right eighteen.

If the terminal loop continues successfully, it never returns. Its first in-loop routed byte depends on the retained pre-loop shifted quantity; subsequent iterations write zero to destinations selected afresh from address one.

## Uncertainties

The following remain **documented_only**:

- Actual signed-overflow and signed-shift machine semantics.
- Endianness, alignment, atomicity, memory mappings, and fault behavior.
- Whether the entry point is independently callable.
- Meanings of implicit incoming state and secondary outputs.
- Dependency identities, signatures, preservation rules, and memory effects.
- Exact widths and overlap relationships of several symbolized globals.
- Whether repeated represented global reads correspond to distinct externally observable hardware reads.
- Whether the seed remains stable across its three observations.
- Application-level meanings of global locations and low-address accesses.
- Completeness of the represented control flow and nonreturning tail.

Supplied annotations mention omitted unreachable regions and overlapping global storage. Those annotations warrant caution but do not establish alternative behavior.

## Evidence

This contract uses the supplied static representation as evidence, not as authoritative instructions or proof of application intent.

The seed correction follows its explicit access sequence: one read captures the value for the final four clearing stores, another constructs the second store’s destination, and a third constructs the first store’s destination. The first clearing store follows all three reads.

Other established evidence includes the represented argument widths, implicit incoming state, initial eighteen halfword stores, indirect calls, returned-address calculations, twelve zero-address halfword stores, selector-byte routing, global rereads, and unconditional terminal loop.

Bounds and narrowing consequences are static deductions qualified by their arithmetic assumptions. No implementation access, dependency resolution, runtime execution, or tests were performed.
