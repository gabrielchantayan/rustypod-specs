<!-- Trusted provenance: F-5e8dcbf625f9; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5e8dcbf625f9

## Purpose

F-5e8dcbf625f9 performs a finite, ordered sequence of external calls, address calculations, memory accesses, and global assignments, then enters an unconditional repeating call-and-write cycle.

The established behavior is low-level:

- Explicit arguments and additional entry-state values supply call arguments, addresses, and narrow-store payloads.
- Integer values and external results are repeatedly interpreted as numerical addresses.
- Stores have widths of 8, 16, or 32 bits.
- Repeated stores and separately sampled reads are part of the represented behavior, even when their addresses or values coincide.
- If execution reaches the terminal cycle and every call and access completes normally, the function does not return.

A domain-level purpose is not established. Initialization, configuration, or device-control intent is an inference only. Labels attached to storage do not establish reset, exception-handling, or hardware semantics.

This contract describes static evidence in the supplied representation. It does not establish that the represented interface and operations faithfully describe an executable invocation.

## Interface

### Explicit inputs

| Argument position | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit consumption appears in the visible body. |
| Second | 32 bits | No explicit consumption appears in the visible body. |
| Third | 32-bit address | Used directly as a writable address and numerically in scaled addresses and payload calculations. |
| Fourth | 16 bits | Supplies several opening 16-bit stores. |

Let \(P\) denote the third argument’s address bit pattern and \(H\) the fourth argument’s payload. These are contract notation, not implementation identifiers.

The third argument’s presentation as a pointer to a signed 16-bit element does not establish an array or buffer interface. Addresses such as \(64P\) and \(128P\) are numerical multiples of the address, not element offsets from \(P\).

### Additional entry-state inputs

The opening calls and stores also consume:

- A 32-bit entry-state value, shifted left by four for the first call.
- A signed 16-bit entry-state value, shifted left by five and narrowed to 16 bits for opening stores.
- An entry-state control value used to calculate the first call target.

The visible body does not initialize these values before use. Their source and calling-convention status are `documented_only`; four explicit arguments do not fully explain the represented inputs.

Later operations consume secondary call outputs, some represented separately from an ordinary primary result. Whether these are ABI-defined return components, register effects, or incomplete dataflow recovery is also `documented_only`.

### Outputs and completion

No ordinary return value or normal return path is represented.

The finite prefix can be interrupted by a fault, a dependency that does not return, or other behavior outside the visible contract. The terminal cycle has no represented exit, timeout, or iteration bound.

### Preconditions for continued execution

Following the entire represented path requires:

- Executable call targets compatible with the actual invocation convention.
- Meaningful values for the additional entry-state inputs.
- Readable and writable numerical addresses supporting each stated access width.
- Any alignment required by the execution environment.
- An address space that permits the explicit low-address accesses, including stores at address zero.

No validation, bounds check, alignment repair, or substitution of safer addresses is visible. These conditions describe requirements for continued execution, not checks performed by the function.

## Behavior

### Widths, arithmetic, and memory interpretation

Address and scalar calculations are represented principally at 32 bits. Some call results are represented as 64 bits and consumed as separate low and high 32-bit components.

For bit-pattern relationships in this contract, multiplication and left shifting retain the low 32 bits. This convention expresses the apparent machine-width calculation; it does not resolve executable semantics for expressions rendered with signed operands. Signed overflow and signed left-shift behavior remain `documented_only`.

Stores retain the destination width:

- 16-bit stores retain the low 16 bits.
- 8-bit stores retain the low 8 bits.
- Unsigned byte reads produce values from 0 through 255.

Offsets below are byte offsets. Endianness, atomicity, barriers, and hardware transaction boundaries are not established.

### Opening calls and argument-dependent stores

Four external calls precede the first explicit memory store.

The first receives \(2P\) and the additional 32-bit entry value shifted left by four. The second has no explicit arguments represented. The third receives \(2P\) in both represented argument positions. The fourth has no explicit arguments represented. The first target depends on entry control state; subsequent targets are represented through calculated control addresses.

Let \(E\) denote the low 16 bits of the additional signed 16-bit entry value shifted left by five, and let \(Q\) denote the low 16 bits of \(P\) shifted left by seven.

The opening store sequence is:

1. A 16-bit store of \(H\) at \(2P\), followed by a 16-bit store of \(E\) at \(P\).
2. One pair storing \(H\) at \(128P\), then \(E\) at \(64P\).
3. Three pairs, each storing \(H\) at \(128P\), then \(Q\) at \(64P\).
4. Four pairs, each storing zero at \(128P\), then \(Q\) at \(64P\).

Thus \(128P\) receives four \(H\) stores followed by four zero stores, with a paired \(64P\) store after each. No explicit read of the 16-bit element at \(P\) precedes its store.

Coincident or overlapping destinations do not remove any store event.

### Separately sampled global-derived clearing

Immediately after the opening stores, one global integer is read **three separate times**. Its represented read width is 32 bits.

The sampling order and uses are distinct:

| Sampling event | Use |
|---|---|
| First read | Captured for the later alternating clears at scales \(2^{20}\) and \(2^{19}\). |
| Second read | Determines the destination at scale 32. |
| Third read | Determines the destination at scale 64. |

All three reads precede the resulting clearing stores. The 16-bit store at 64 times the **third** sampled value occurs first. The 16-bit store at 32 times the **second** sampled value follows.

Four further 16-bit zero stores use the **first** sampled value: scale \(2^{20}\), scale \(2^{19}\), scale \(2^{20}\), then scale \(2^{19}\).

The three samples must not be replaced by one shared value. Their equality is not established. In particular, the order of destination preparation does not imply that the scale-32 store precedes the scale-64 store.

### Repeated global clearing and call-result chains

A separate global location is then assigned zero. There are five explicit zero assignments to this location across the finite prefix, separated by calls and memory activity. Its exact storage width is not independently established by the supplied declaration context.

Between these assignments, call chains consume:

- Literal zeros.
- Earlier primary results.
- Results shifted left by various amounts.
- Low and high 32-bit components of represented 64-bit results.

The first such chain uses literal-zero arguments. Subsequent chains reuse returned scalars and their shifts, then introduce split-result processing. No result is visibly classified as success or failure before reuse. There is no represented error branch or rollback.

A zero assignment does not guarantee that the global remains zero after intervening calls or potentially aliasing stores.

### Result-derived 16-bit activity

The middle prefix repeatedly constructs a 32-bit address by shifting a call-result component left by 16. Each newly derived address has its low 16 bits clear under the bit-pattern interpretation above.

Related store groups address:

- Twice the derived address.
- The derived address itself.
- The derived address plus its low 24 bits shifted right by 14.
- The derived address multiplied by 256.
- That multiplied address plus a displacement obtained from a later call.

These are numerical relationships, not an established structure or allocation layout.

The earliest groups include a store at twice the derived address, a store at the masked-offset destination, another store at twice the address, and a store at the address itself. Later groups place calls between the masked-offset store and stores involving the scale-256 address and external displacement. Their ordering is observable; they are not one bulk clear.

Payloads include explicit zeros, narrowed shifted addresses, previously retained narrow values, and narrowed external results. Many shifted-address payloads reduce to zero because of the address’s cleared low bits. That does not establish that every payload in this phase is zero. One masked-and-shifted payload can retain bit 15, and later stores use the low 16 bits of a returned displacement.

The phase finishes with additional stores based on the final derived address and a masked portion of it. Repeated stores at twice that address alternate with clears at the address itself. Four subsequent clears alternate between scales \(2^{23}\) and \(2^{22}\) of its unsigned upper 16-bit portion. Another explicit global-zero assignment follows.

### Literal-zero and secondary-output destinations

The next section establishes local calculation values as zero, performs intervening calls, then issues twelve separate 16-bit zero stores to numerical address zero.

These are not writes through a validated caller buffer. Their legality and effects depend on the address space.

After another assignment to the repeatedly cleared global, a call chain obtains a primary result used as an address. A 16-bit zero store at twice that address precedes a zero store at the address itself.

Further call sequences use four secondary-output addresses. For each of the first three, the pair “clear twice the address, then clear the address” occurs twice. The fourth receives one such pair.

A second mutable global is then assigned zero. It is subsequently read and assigned zero again later. Intervening calls and unrestricted aliasing prevent propagation of the initial zero through all later reads.

### Byte-selected destinations and word fields

A long subsequent phase alternates external calls with byte and word accesses.

A recurring destination rule reads an unsigned byte from a computed selector address and writes one byte at the selector value plus 17. The destination is therefore between numerical addresses 17 and 272 inclusive. This is a byte-to-address calculation, not a pointer-width load.

Selector addresses include numerical address 1 and addresses constructed using scales such as 2, 4, 16, 64, 128, 1024, 2048, and larger powers of two. Some calculations use prior selector values; others use primary results, secondary results, or retained address-like values.

Payloads include:

- Zero.
- Low bytes of shifted external results.
- Low bytes of 32-bit memory reads.
- Bytes obtained by unsigned right shifts of retained 32-bit values.

Many payload stores are followed by zero stores after calls. Some later stores reread the same selector address; others use a different selector calculation. Neither pattern guarantees that the earlier destination is subsequently cleared.

Word accesses use computed addresses, frequently with a 20-byte offset. The visible relationships include scales of 4, 8, 16, 512, and 4096, plus other shifted bases. Stores include zero, retained values, shifted results, and values derived from the same result that determines the destination.

Additional word reads occur at offsets 0 and 4 from derived bases. A base plus 12 is passed to dependencies. These offsets do not establish object sizes, field types beyond the access widths, or valid allocation boundaries.

Other direct byte stores bypass selector lookup. These include paired stores at a base plus 17 and base plus 1, and a store at a derived base plus 28. Two explicit stores at one retained base plus 17 carry 8 and then 5, separated by calls. Both events remain part of the contract.

Where a payload load and selector load occur within one represented assignment, the evidence does not independently establish their executable evaluation order. Both precede the resulting store; no stronger ordering between those two loads is promised.

### Late global and low-address activity

The later prefix includes:

- A second zero assignment to the second mutable global.
- Separate later reads of that global after calls.
- Reads of another global used directly as a destination base.
- Word reads at numerical address 68 and at computed addresses with a 68-byte offset.
- An assignment to another global from an unsigned 32-bit call result shifted right by 18.

The right-shifted value ranges from 0 through 16,383. It is supplied in three argument positions of the following call. The global is not guaranteed to retain it after that call.

Later operations include selector reads at numerical address 1, zero-valued call arguments derived from explicitly zeroed calculation state, and word stores through secondary-output-derived destinations. Result refreshes and global reads remain separate events; no preservation by intervening dependencies is assumed.

### Terminal repeating cycle

Before the cycle, a primary result is shifted left by two to form a 32-bit value. An unsigned byte is read at numerical address 1, and the shifted value’s low byte is stored at that selector plus 17.

Two conceptually separate values are retained: a refreshed call-argument value and a byte-payload source. Initially, both contain that shifted result.

Each iteration has ten calls in two groups of five:

- The first group begins with the refreshed value and the retained selector shifted left by 18 as arguments. Four calls with no explicit arguments follow.
- The function rereads the unsigned byte at address 1 and stores the low byte of the byte-payload source shifted unsigned right by 22 at selector plus 17.
- The second group begins with the last primary result shifted left by two. Four calls with no explicit arguments follow.
- The final primary result, shifted left by two, becomes the next iteration’s refreshed value. The byte-payload source is set to zero.

There is one explicit byte store inside each iteration, between the two groups. The first iteration’s payload selects bits 22 through 29 of the initial shifted value. After the first completed iteration, that payload is zero on every subsequent iteration.

The call-argument value continues to be refreshed from external results. Those results may repeat or remain constant; argument variation is not guaranteed.

## Side effects

The direct effects are ordered external invocations, global reads and assignments, and 8-, 16-, and 32-bit memory accesses at calculated and literal addresses.

Aliasing is unrestricted. Narrow stores may overlap words, globals, selector storage, or other derived destinations. No non-aliasing, independent-object, or final-content guarantee is established.

No explicit allocation, release, reference-count operation, or ownership transfer is identified in the visible body. Dependencies may nevertheless allocate, release, retain addresses, or mutate shared storage. Address-like arguments do not establish borrowing, ownership transfer, or continued validity.

No explicit error result, diagnostic, recovery handler, cleanup path, or transactional restoration is represented. If an access faults or a call does not return, later events are not promised and earlier effects are not visibly undone.

## Dependencies

F-5e8dcbf625f9 is the only supplied opaque function identity. No additional external target has an established opaque function ID. External dependency identity is therefore `documented_only`; the visible calls are not established as recursive invocations of F-5e8dcbf625f9.

Established call characteristics include calculated targets, varying represented argument counts, primary scalar results, split 64-bit results, and separately represented secondary outputs.

A similar target-calculation pattern does not by itself prove shared dependency identity. No dependency is assumed to preserve globals, memory, address validity, ownership, or previously written contents.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Opening order.** If the opening calls and accesses complete normally, the first explicit store writes \(H\) at \(2P\); the store at \(P\) follows. Final contents alone are insufficient evidence of this behavior.

2. **Repeated stores.** If all opening stores complete, \(128P\) receives four \(H\) stores followed by four zero stores, each followed by its paired \(64P\) store. Aliasing does not eliminate events.

3. **Distinct global samples.** If the three ordered global reads yield 1, 2, and 3, the following 16-bit clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. Replacing the three reads with one sample would violate this case.

4. **Rejected address zero.** If execution reaches a literal-zero-address store and the environment rejects it, no normal completion or recovery is promised. Another destination must not be substituted.

5. **Byte selection.** A selector value of 240 directs the corresponding byte store to address 257. It does not trigger a pointer load from address 240.

6. **Selector mutation.** If a dependency changes a subsequently reread selector from 3 to 9, the later store targets address 26 rather than address 20. Clearing the earlier destination is not guaranteed.

7. **Late global assignment.** An all-ones unsigned result shifted right by 18 assigns 16,383. Persistence across the following call is not guaranteed.

8. **Constant terminal results.** If terminal dependencies always return the same relevant primary value, refreshed call arguments may remain constant. The cycle still has no normal exit. After its first completed iteration, the retained in-cycle byte payload is zero, independently of those repeated results.

## Uncertainties

The following remain `documented_only`:

- Domain purpose and valid invocation context.
- Completeness of the represented interface and control flow.
- Meaning of additional entry-state values and secondary outputs.
- External identities, contracts, and non-returning behavior.
- Exact widths of globals lacking sufficient declaration evidence.
- Signed arithmetic execution semantics.
- Endianness, alignment, atomicity, barriers, and address-space mapping.
- Ownership, lifetime, object boundaries, and permissible aliasing.
- Intentionality of low-address accesses.
- Behavior of regions reported as removed.
- Whether repeated stores become independently observable hardware transactions.

## Evidence

Established claims derive from static inspection of the supplied representation: explicit argument use, access widths, separate global sampling, ordered stores, result-dependent addresses, global assignments, and the unconditional terminal cycle.

Embedded comments, descriptive labels, prior prose, and feedback were not treated as authoritative intent. Reported omitted regions and overlapping storage limit conclusions; they do not establish the omitted behavior.

No runtime tests, memory traces, dependency inspection, executable validation, or ABI validation have been performed. Inferred purpose remains separate from established operations, and acceptance examples are conditional expectations only.
