<!-- Trusted provenance: F-703a0fbeae25; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-703a0fbeae25

## Purpose

F-703a0fbeae25 performs a long, ordered sequence of indirect calls and writes to numerically derived memory addresses, then enters an unconditional repeating sequence of calls, reads, and byte writes.

**Established static evidence:** the supplied representation shows no normal return, no explicit error result, and no reachable exit from its final loop. It includes 8-bit, 16-bit, and 32-bit memory accesses; several global-state updates; and addresses calculated from entry arguments, implicit machine state, dependency results, and memory contents.

**Inferred intent:** portions resemble initialization or control-state programming. The repeated clearing operations and small-field writes support that interpretation, but do not establish a device, protocol, object model, or successful initialization condition.

This contract describes the visible operations and their constraints. It does not treat the supplied representation as a verified executable specification. Unresolved calling conventions, questionable address expressions, and missing dependency contracts remain documented_only.

## Interface

### Explicit inputs

| Input | Represented width and form | Visible use |
|---|---|---|
| First argument | 32-bit uninterpreted value | No explicit use appears in the supplied body. |
| Second argument | 32-bit uninterpreted value | No explicit use appears in the supplied body. |
| Third argument | Pointer represented as addressing 16-bit signed elements | Used primarily as a numeric address value, including multiplication and shifting; also directly targeted by a 16-bit write. |
| Fourth argument | 16-bit uninterpreted value | Written repeatedly during the opening memory-write sequence. |

The third argument is not established to identify an array, buffer, or ordinary object. The visible address calculations scale the pointer’s numeric value, not an element index within a proven allocation.

### Implicit inputs

The representation also consumes entry machine state not accounted for by the four explicit arguments:

- An entry control-register value used to calculate the first indirect call target.
- An implicit 32-bit value whose left-shifted form becomes an early call argument.
- An implicit signed 16-bit value used to construct early write data.
- Additional result-register values associated with indirect calls, including values used as addresses.

Consequently, the four explicit arguments alone do not determine the visible behavior.

Other inputs include a global address seed, global pointer-like values, a global word used in later calls and copies, and memory read through calculated addresses. These inputs may change during indirect calls.

### Outputs and completion

No explicit return value is represented.

If all operations complete and indirect calls return to the shown continuation, execution reaches the terminal loop and does not return normally. A dependency that does not return, an invalid access, or an execution fault can prevent later operations. Those outcomes are not represented as handled errors.

### Required execution conditions

For the entire visible path to execute:

- Each indirect target must be callable with the actual machine-level calling convention.
- Each calculated read address must permit the represented access width.
- Each calculated write address must permit the represented access width.
- Alignment and address-space rules must permit those accesses.
- Dependency result registers used as addresses must contain usable values.

These are execution prerequisites, not checks performed by the function. No null, bounds, alignment, permission, or dependency-success check is visible.

## Behavior

### Numeric and layout rules

The representation uses 32-bit address and word calculations, 16-bit halfword stores, and 8-bit byte stores. Some dependency results are represented as 64-bit quantities, with their low and high 32-bit portions used separately.

A narrow store retains only its destination width. In particular:

- A 16-bit store does not preserve bits above bit 15.
- An 8-bit store does not preserve bits above bit 7.
- Unsigned right shifts extract upper bit ranges without sign extension.
- Masking with `0x00ffffff` retains 24 bits.
- Masking with `0x3fffffff` retains 30 bits.

Many address expressions involve signed values or signed left shifts. Their exact overflow and shift behavior cannot be established from this representation alone. Calculations that depend on overflow should be interpreted conditionally on the target’s verified machine arithmetic, not as portable signed arithmetic.

Offsets in this contract are byte offsets. Repeatedly accessed offsets include `+1`, `+4`, `+0x11`, `+0x14`, and `+0x1c`. Their recurrence does not establish a shared structure type.

### Opening call boundary

Before the first direct memory store, the function performs four indirect calls.

The first receives twice the numeric third-argument address and the implicit 32-bit entry value shifted left by four. A no-explicit-argument call follows. A further call receives twice the third-argument address in both represented argument positions, followed by another no-explicit-argument call.

These calls precede all opening writes. Their effects are unknown; they must not be modeled as inert setup operations.

### Opening halfword writes

Let **P** denote the numeric third-argument address, **V** the fourth argument’s 16-bit value, and **S** the low 16 bits of the implicit signed 16-bit entry value shifted left by five.

The opening stores occur in the following observable order, assuming the address calculations and accesses are valid:

| Position | 16-bit store |
|---|---|
| First | V at twice P |
| Second | S at P |
| Next pair | V at 128 times P, then S at 64 times P |
| Next three pairs | V at 128 times P, then the low 16 bits of P shifted left by seven at 64 times P |
| Final four pairs | Zero at 128 times P, then the same shifted-P halfword at 64 times P |

The repeated stores are part of the visible sequence. They cannot be replaced by final-state assignments when write ordering or repeated accesses are observable.

This sequence does not establish disjoint destinations. If address calculations alias, later stores overwrite earlier data while preserving the access history.

### Seed-derived clearing and global-state operations

After the opening stores, the function reads a 32-bit global address seed and captures it for a clearing sequence.

It writes 16-bit zero values at addresses derived by multiplying the captured seed by, in order:

1. 64;
2. 32;
3. `0x100000`;
4. `0x80000`;
5. `0x100000` again;
6. `0x80000` again.

A reset-associated global is then assigned zero. Additional zero assignments to that global appear at later phase boundaries. The global’s name does not establish reset semantics, and its exact storage width is not recoverable with confidence from the supplied declaration context.

Between these assignments, indirect calls receive combinations of zero, previous results, and shifted results. Some use the two 32-bit portions of a represented 64-bit result. No visible check classifies a result as success or failure.

### Result-derived halfword programming

The next substantial region obtains address components through chains of indirect calls.

Its visible access families include:

- Halfword writes at twice a result-derived address.
- Halfword writes at an address plus an offset formed from its low 24 bits shifted right by 14.
- Halfword writes directly at a result-derived address.
- Halfword writes at 256 times a result-derived address.
- Halfword writes at that scaled address plus a further dependency-derived displacement.

Values written include zero, truncated shifted addresses, earlier captured halfwords, and a bit-field-derived halfword.

These accesses are not established to describe ordinary indexed storage. The numeric address itself supplies both destination information and, in several cases, write data.

Several addresses in this region are formed by shifting a 32-bit result left by 16. Under a verified 32-bit truncating-shift interpretation, such an address has its low 16 bits clear; further left shifts can therefore collapse to zero. The apparent large expressions must not be assumed to produce large, nonzero addresses.

One halfword value is formed by retaining 30 bits of a word, shifting right by 20, shifting left by 15, and narrowing to 16 bits. Only one extracted bit survives that narrowing: the result is either zero or `0x8000`. It is not a multi-bit field preserved in a halfword.

The region ends with further paired halfword clearing operations and another reset-associated global clear.

### Zero-derived addresses and auxiliary result registers

A later region explicitly establishes zero-valued operands, makes several indirect calls, and then uses address calculations derived from those zero values.

Under the visible dataflow, these calculations produce halfword stores at numeric address zero. The representation does not show a guard that skips those stores.

Subsequent call groups provide values through ordinary represented results or auxiliary result registers. The function writes zero halfwords at both twice those values and the values themselves. Some pairs repeat twice.

A separate global is assigned a zero-valued expression. Later uses of that global must remain distinct reads where calls intervene: its initial assignment does not prove that dependencies leave it unchanged.

### Byte-addressed state manipulation

A long subsequent region repeatedly combines indirect calls with byte reads and byte writes.

A common pattern reads an unsigned byte from a calculated address, zero-extends it, adds `0x11`, and writes one byte at the resulting address. In that pattern, the destination is between `0x11` and `0x110`, inclusive. The byte supplies an absolute numeric base; the representation does not show adding it to a larger table base.

Byte values written include:

- Zero.
- The low byte of a shifted dependency result.
- The low byte of a 32-bit memory read.
- An upper extracted portion of a previously captured word.

Calls frequently separate an initial byte write from a later clear or replacement. The intervening calls may observe the earlier value or modify the address-selection memory.

A selector byte is sometimes read again after those calls. That second read is observable and need not return the first value. Consequently, a later zero write may target a different address from the preceding nonzero write.

Address-source calculations vary, including doubling, quadrupling, large power-of-two scaling, advancing a numeric position by eight, and using either half of a represented 64-bit result. A single uniform array traversal is not established.

### Word fields, later global reads, and narrow fields

The later body also writes 32-bit words at calculated addresses with offset `+0x14`. Values include zero, scaled result values, captured addresses, shifted global values, and words read elsewhere.

Some read/write groups require this order:

- Store a derived word to a calculated field.
- Read a word through another calculated address.
- Make intervening indirect calls.
- Use the captured word to select or populate later fields.

These captured values are not equivalent to re-reading the source after the calls.

Other visible operations include:

- Writing bytes at both `+0x11` and `+1` of a derived base.
- Writing byte value 8 and later byte value 5 at the same directly calculated `+0x11` field, with calls between them.
- Reading a 32-bit first word from a derived base and later passing an address 12 bytes beyond that base.
- Copying a global word or another calculated word into a `+0x14` field.
- Reading a global pointer-like value and writing at that numeric value plus `0x11`.
- Assigning a supervisor-associated global a dependency result logically shifted right by 18.

The supervisor-associated assignment produces a value in the range 0 through `0x3fff`, assuming the represented source result is an unsigned 32-bit word. A later right shift of that captured value by 19 is therefore zero.

These field operations establish access widths and offsets, not field meanings or object ownership.

### Terminal repeating behavior

Before the final loop, a position-like quantity is explicitly zeroed. An unsigned selector byte is read at numeric address 1, and a byte derived from a dependency result shifted left by two is written at the selector plus `0x11`.

The function then enters an unconditional loop. Each pass includes two groups of five indirect calls, a fresh selector-byte read, and a byte write at the newly read selector plus `0x11`.

On the first pass, the loop’s write value is the initial shifted word logically shifted right by 22 and then narrowed to eight bits. This selects bits 22 through 29 of that shifted word. It is not necessarily zero.

At the end of the first pass, the captured word supplying this extraction is explicitly set to zero. Every subsequent pass therefore writes zero at its freshly selected destination, provided execution follows the shown dataflow.

Another call argument is refreshed each pass from a newly obtained result shifted left by two. The loop therefore continues to consume dependency results even after its directly stored byte value becomes zero.

No exit condition, finite iteration limit, normal return, or explicit loop error path is visible.

## Side effects

The function can directly modify:

- Memory derived from the third argument’s numeric address.
- Memory derived from a captured global seed.
- Memory derived from dependency results and auxiliary result registers.
- Low numeric addresses selected by unsigned bytes.
- Calculated byte fields and 32-bit fields.
- Reset-associated, auxiliary, and supervisor-associated globals.

Dependencies may add further effects. No evidence establishes that they preserve globals, retain no pointers, release memory, or leave previously accessed memory unchanged.

No explicit allocation, deallocation, or ownership transfer is visible in the function’s own operations. Passing an address to an unresolved dependency does not establish borrowing, retention, consumption, or release.

There is no visible rollback. If execution stops partway through, preceding writes and dependency effects have already occurred. Atomicity, thread safety, interrupt safety, reentrancy, and idempotence are not established.

## Dependencies

The supplied dependency mapping identifies only F-703a0fbeae25. It supplies no opaque function IDs for the indirect callees.

**documented_only:** dependency identities, signatures, semantics, failure behavior, ownership rules, and preservation guarantees remain unresolved. No additional function IDs are invented here.

The visible call sites consume results in several ways:

- As a 32-bit scalar.
- As separately used low and high 32-bit result portions.
- As an address.
- As an auxiliary result-register value not covered by the represented return type.

Repeatedly shaped call expressions do not prove that the same dependency is invoked. Conversely, differing apparent call signatures do not prove different dependencies. A complete executable dependency contract requires resolved targets and calling conventions.

## Acceptance examples

These are conditional static acceptance examples, not test results.

1. **Opening order.** Given valid opening addresses and returning initial dependencies, the first direct stores must place V at twice P before placing S at P. An implementation that reverses them violates the visible order, even if the addresses are disjoint.

2. **Repeated writes remain observable.** With write-observable destinations, the four final opening zero writes at 128 times P must not collapse into one. Each is followed by its corresponding halfword write at 64 times P.

3. **Halfword truncation.** If P is `0x400` and its shifted value is evaluated without ambiguity, P shifted left by seven is `0x20000`; the stored halfword is zero.

4. **Single surviving field bit.** If the bit retained by the masked, shifted halfword construction is set, the resulting halfword is `0x8000`. Other extracted bits do not survive the final 16-bit narrowing.

5. **Selector interpretation.** If a selector read returns `0xff`, the associated byte destination is `0x110`, not a full-width pointer read from the selector location.

6. **Changed selector across a call.** If an intervening dependency changes the selector byte, a subsequent re-read must select the new destination. Reusing the earlier selector would change visible behavior.

7. **Global mutation across calls.** If a dependency changes the auxiliary global after its zero assignment, later explicit reads must observe the changed value. Propagating the original zero across those calls is not justified.

8. **Terminal continuation.** If all loop calls return and all accesses succeed, the function continues looping. After its first pass, the directly loop-controlled byte writes are zero, but selector reads and indirect calls continue.

9. **Invalid derived address.** If a derived address is inaccessible, no checked failure result or rollback is specified. The function is not established to return cleanly or undo earlier effects.

## Uncertainties

The following remain documented_only:

- Accuracy of the recovered function boundary and four-argument interface.
- Actual machine calling convention and implicit entry requirements.
- Indirect target identities and auxiliary-register result contracts.
- Signed overflow, signed-shift behavior, address wrapping, endianness, and alignment rules.
- Widths and overlap of named global storage.
- Whether accessed locations are ordinary memory, mapped control registers, or something else.
- Validity and meaning of literal zero-address and low-address accesses.
- Semantic significance of repeated writes and small field constants.
- Whether omitted regions affect the accuracy of the supplied control-flow representation.
- Whether dependencies return, fail, fault, modify globals, retain addresses, or release resources.

Initialization intent is an inference, not an established acceptance condition. No claim of successful reset, configuration, device operation, or resource lifecycle completion follows from the visible stores.

## Evidence

This contract is based solely on static inspection of the supplied function representation.

Established observations include the displayed argument widths, indirect call boundaries, explicit access widths, numeric address constructions, repeated stores, intervening global reads, and unconditional final loop.

The supplied material also reports omitted unreachable regions and overlapping global symbols. Those annotations are unverified source data; they do not establish correctness of the displayed control flow or storage model.

No implementation access, dependency inspection, runtime execution, memory trace, or tests have been performed. Acceptance examples describe conditional consequences of the visible representation, not observed outcomes.
