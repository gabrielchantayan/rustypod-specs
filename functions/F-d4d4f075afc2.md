<!-- Trusted provenance: F-d4d4f075afc2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d4d4f075afc2

## Purpose

F-d4d4f075afc2 performs an ordered sequence of indirect calls, shared-state observations, and byte-, halfword-, and word-sized memory writes. Its represented control flow ends in an unconditional call-and-write cycle, not a normal return.

The observable behavior is a trace, rather than a final buffer value. Repeated accesses, independently captured shared-state values, and calls between accesses remain significant even when destinations or stored values coincide.

**Inferred intent:** clearing and scaled-address updates suggest control-state manipulation. No particular device, initialization protocol, or data structure is established.

This contract describes the supplied static representation. It does not establish instruction-level equivalence or a complete executable calling convention.

## Interface

### Explicit inputs

| Input | Represented width and form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit body use. |
| Second argument | 32-bit opaque value | No explicit body use. |
| Address-bearing argument | Address participating in 32-bit arithmetic; directly addressed element represented as signed 16-bit | Numeric address seed and halfword-write destination. |
| Payload argument | 16-bit opaque value | Repeated opening halfword stores. |

The address-bearing argument is not established as an array base. Doubling its numeric address is different from advancing a pointer by one halfword.

Unused explicit arguments are not proven irrelevant to unknown callees, whose machine-state inputs are unresolved.

### Additional entry state

The representation consumes an entry control-address value, another word shifted left by four for an opening call, and an additional signed halfword shifted left by five for early stores. It also uses shared storage and secondary call outputs not explained by the four explicit arguments.

A portable four-argument interface is therefore not established. These additional inputs and their calling-convention requirements are **documented_only**.

### Outputs and preconditions

No return value, success flag, error code, or completion notification is established. If execution reaches the terminal cycle and all its calls return, execution continues indefinitely.

Uninterrupted execution requires every executed target to be callable and every executed memory access to be supported. This includes scaled addresses, near-zero addresses, and explicit accesses at zero. No null, alignment, bounds, permission, or target-validity checks are represented.

## Behavior

### Widths, arithmetic, and observation rules

Byte and halfword stores retain the low eight and sixteen bits respectively. Word accesses occupy 32 bits. Some results are represented as 64-bit containers whose low and high 32-bit portions are used separately; this does not prove a scalar 64-bit return convention.

All address scaling below applies to numeric addresses, not typed-array indexing.

Unsigned extractions establish these bounds:

- Low 24 bits shifted right by fourteen: 0–1023.
- Low 24 bits shifted right by eight: 0–65535.
- Low 30 bits shifted right by twenty: 0–1023.
- An unsigned word shifted right by eighteen: 0–16383.

Signed left shifts, multiplication overflow, and address wrapping require instruction-level confirmation. Consequences stated under 32-bit bit-vector arithmetic are conditional, not assertions of portable signed arithmetic.

Distinct represented reads remain distinct observations. Equality requires additional assumptions about storage behavior, aliasing, concurrent changes, and intervening calls. No unknown callee is assumed to preserve memory or globals.

Where a compound access contains both a selector read and a value read, their exact machine-level ordering is **documented_only** unless separately established. Their separation from surrounding calls and stores remains part of the contract.

### Opening calls and halfword stores

Four indirect calls precede the first explicit store. The first consumes twice the address-bearing argument and the additional entry word shifted left by four. The next has no represented explicit arguments. The third consumes two copies of the doubled address, followed by another call without represented explicit arguments.

The opening stores then write:

- Payload at twice the address seed.
- The narrowed additional halfword shifted left by five at the original seed.
- Eight ordered pairs at 128 times and 64 times the seed.

Within each pair, the 128-times destination is written first.

| Pairs | Value at 128 times the seed | Value at 64 times the seed |
|---|---|---|
| First | Payload | Narrowed entry halfword shifted left by five |
| Second through fourth | Payload | Low sixteen bits of seed shifted left by seven |
| Fifth through eighth | Zero | Low sixteen bits of seed shifted left by seven |

Thus the 128-times destination receives four payload writes and four zero writes. Coincidence or overlap of destinations does not collapse the trace.

### Three shared-seed observations and clearing

The shared address-seed storage is read **three times before the first clearing store**:

| Observation order | Retained use |
|---|---|
| First read | Supplies all four large-scale clearing destinations |
| Second read | Supplies the 32-times destination |
| Third read | Supplies the 64-times destination |

The six halfword zero stores occur in this order:

1. At 64 times the **third** observation.
2. At 32 times the **second** observation.
3. At 1,048,576 times the **first** observation.
4. At 524,288 times the first observation.
5. Again at 1,048,576 times the first observation.
6. Again at 524,288 times the first observation.

No call separates these three reads, but their equality is not established. Equating them requires stable ordinary storage and exclusion of relevant external changes or read-sensitive behavior.

A reset-clearing shared location is then cleared. Additional clears separate later call groups. Its label does not establish a reset operation or its relationship to other shared storage.

### Call-result propagation and derived halfword destinations

Subsequent calls propagate word results, shifted results, zeros, and separate low/high result portions. Observed argument shapes include a result together with its left-shift-by-eight form, repeated results separated by zero arguments, and high portions shifted by two, sixteen, or nineteen bits.

Results are not tested for success. No represented recovery branch follows a failure-like value.

A recurring halfword phase derives address seeds from high result portions shifted left by sixteen. Its access shapes include:

- Twice a seed and the seed itself.
- A seed plus its low-24-bit extraction shifted right by fourteen.
- 256 times a seed.
- That scaled address plus an offset obtained through intervening calls.

The first such group writes zero at the doubled seed, zero at the masked-displacement destination, a narrowed left-shift-by-two value at the doubled seed, and then a narrowed left-shift-by-eight value at the seed.

Later groups preserve earlier halfwords for displacement writes. Several obtain a call-produced offset before writing the offset destination and then the scaled base. One stored halfword comes from a ten-bit extraction shifted left by fifteen: after narrowing, only the lowest extracted bit can contribute.

Under 32-bit bit-vector arithmetic, a seed formed by shifting left sixteen has zero low sixteen bits. Narrowing that seed or its further left shifts to a halfword therefore produces zero. The stores themselves remain observable.

A later group also derives a smaller address from the low 24 bits shifted right by eight. It writes at twice that smaller address and at the address itself, then performs repeated writes at the larger seed and twice that seed. Four subsequent halfword clears alternate between 8,388,608 and 4,194,304 times an unsigned high-half extraction.

### Explicit zero destinations and secondary outputs

A following phase explicitly establishes zero intermediates. Its shifted and extracted forms remain zero. Twelve distinct halfword zero stores consequently target address zero before the next reset-clearing write.

A later returned address receives zero at twice the address and then at the address itself.

Four further call groups expose secondary address-bearing outputs. Each of the first three groups performs two repeated pairs of zero halfword stores, doubled address first and original address second. The fourth performs one pair.

The provenance and validity of these secondary outputs depend on an unresolved calling convention; they are not established as ordinary scalar returns.

### Byte-selector and word-field phase

Another shared word is explicitly cleared before a long byte/word phase. It is called the **cleared shared word** below to distinguish its observations from the address seed and reset-associated storage. These descriptive roles do not establish non-aliasing.

Recurring operations include:

- Reading an unsigned selector byte and using its zero-extended value as a numeric base.
- Writing a byte at offset 17 from that base.
- Reading a word at offset 4 from a computed base and using its low byte for a selector-directed write.
- Writing a word at offset 20 from scaled numeric results.

A directly used selector therefore selects an offset-17 destination from 17 through 272. It is not a full-width pointer load.

Selectors are sometimes captured across calls and sometimes reread afterward. In particular, many later zero writes obtain a fresh selector rather than reusing the selector of an earlier nonzero write.

Scaling by four, sixteen, 128, 1024, and other factors does not establish a common record layout. Additional access shapes include separate offset-17 and offset-1 byte stores, reads of the first two words of computed blocks, passing an address twelve bytes into a block to a call, and an offset-28 byte write.

### Captured shared values during the long phase

The cleared shared word has an independently meaningful observation during this phase:

- A call-result-directed offset-20 word store occurs first.
- The cleared shared word is then read and captured.
- Calls intervene.
- The captured value shifted left by five is stored at another call-result-directed offset-20 destination.

The earlier clear does not establish that the captured value is zero. Nor may the eventual store obtain a fresh shared value: its represented source is the retained observation.

A separate **reset-associated value** is read during the repeated selector-update region. This first observation supplies an offset-17 byte destination, where zero is written. Its captured value also participates in later calls and in the address of a subsequent selector read at twice that value plus one. That selector read is not another read of the reset-associated storage.

These observations must remain distinguishable from the later reads of the same reset-associated value described below. The represented read width of that storage is not independently resolved beyond its conversion to a word-sized value.

### Separate fixed-low-address word reads

The word at numeric address 68 has three separate direct observations:

| Relative point | Use of that observation |
|---|---|
| After writing byte value eight at offset 17 from a retained computed base | Supplies an argument to a call that also consumes a shifted word read from the base |
| After intervening calls and writing byte value five at the same offset-17 location | Supplies an argument to a later call |
| Much later, after further calls | Supplies the value of a word store at eight times a call result plus 20 |

The second direct observation cannot be replaced by the first, and the third cannot be replaced by either earlier observation.

After the third direct observation and more calls, a **separate computed-offset word read** occurs. Its address is 68 plus a ten-bit extraction from a retained call result. Its value is stored at four times another call result plus 20.

That computed read may numerically coincide with address 68 when the extraction is zero, but it remains a later access, not reuse of the third observation.

### Later clear, shared snapshots, and destination retention

The cleared shared word is explicitly cleared again after further block-oriented byte updates.

The ensuing sequence preserves these distinct observations and retained uses:

1. After a call chain, a word zero is stored at four times a call result plus 20.
2. The cleared shared word is then read once. This snapshot is retained across further calls.
3. The reset-associated value is read again. Its current value supplies an offset-17 destination receiving the low byte of the retained shared-word snapshot.
4. Further calls consume forms of that snapshot, including its left shift by two and unsigned right shift by six.
5. The reset-associated value is reread. This new observation supplies another offset-17 destination, receiving the narrowed snapshot shifted right by twenty-two.
6. After additional calls, the **new reset-associated observation**, retained from the preceding step, supplies the address of a word read at 64 times that observation.
7. The resulting word is stored at four times its own value plus 20.
8. The cleared shared word is read again. This second post-clear observation is multiplied by 33,554,432 to form a destination base.
9. Calls intervene before the previously obtained word is stored at that captured base plus 20.

The two post-clear shared-word observations cannot be merged. The first supplies byte values and call arguments; the second supplies a later destination. Neither is established to equal zero.

The three reset-associated observations are likewise separate: the earlier zero-byte destination, the later low-byte-snapshot destination, and the subsequent shifted-snapshot destination whose base is also retained for the 64-times word read.

### Late word updates and terminal transition

Further calls and writes propagate scaled numeric results into offset-20 word locations. One unsigned result shifted right by eighteen is stored in another shared word; its value at that write is 0–16383. Calls afterward may alter the storage.

A separately obtained result is also shifted right by eighteen but does not replace that earlier shared-state write. A retained selector byte is stored as a word through a secondary-output-derived destination. Other later word stores write zero or link scaled results into computed destinations. No transactional boundary or rollback is visible.

Immediately before the terminal cycle, a fresh result is shifted left by two. Its low byte is written at offset 17 from a selector read at address one. The selector address is one because its address seed has explicitly been set to zero.

Each cycle then:

- Calls using the current shifted result and the retained selector shifted left by eighteen.
- Performs further indirect calls and obtains a result.
- Rereads the selector at address one.
- Writes a byte at the newly selected base plus 17.
- Performs another call chain, beginning with the latest result shifted left by two.
- Captures a fresh result shifted left by two for the next cycle.

The first in-cycle byte write uses bits 22–29 of the shifted value retained at cycle entry. At the end of that iteration, its retained source is explicitly set to zero. Every subsequent in-cycle write therefore stores zero, while continuing to reread the selector.

No exit condition, timeout, backoff, or normal return is represented.

## Side effects

Explicit effects include ordered indirect calls, memory reads, repeated stores of three widths, and shared-state updates. Unknown callees may introduce additional effects or prevent later operations from being reached.

No allocation, release, ownership transfer, or restoration obligation is established. Passing an address does not establish whether a dependency retains, modifies, owns, or releases its storage.

Reentrancy, thread safety, interrupt safety, and idempotence are not established. No synchronization is visible. Aliasing may connect shared storage, fixed addresses, selectors, and computed destinations; later reads must therefore not be replaced by earlier snapshots without additional evidence.

There is no represented handling for inaccessible memory, invalid call targets, exceptions, or nonreturning dependencies. Their runtime outcomes are **documented_only**.

## Dependencies

F-d4d4f075afc2 is the only supplied opaque function identity. Its indirect dependencies have no supplied opaque IDs or contracts; their identities remain **documented_only**. No additional IDs are invented.

Observed dependency interactions include calls with no represented explicit arguments, calls with up to four word-sized arguments, word-sized outputs, low/high result portions, and secondary address-bearing outputs.

An empty represented argument list does not prove absence of machine-state inputs. Similar target-construction shapes do not establish identical callees. No dependency is assumed to preserve globals, preserve passed storage, release memory, or return normally.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Opening order:** assuming returning initial calls and valid destinations, payload is stored at twice the input address before the shifted entry halfword is stored at the original address. Reversing them is not equivalent.

2. **Repeated writes:** with nonoverlapping opening destinations, the 128-times destination receives four payload writes followed by four zero writes. A single final zero store does not preserve the trace.

3. **Independent seed observations:** if the three seed reads yield one, two, and three, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order. This example requires those accesses to be supported.

4. **Unsigned selector:** a selector of 255 selects destination 272 for an offset-17 write, not destination 16.

5. **Retained shared snapshot:** if the earlier long-phase shared-word observation is three and a later call changes that storage to nine, the specified snapshot-derived word store still receives 96 under nonoverflowing arithmetic.

6. **Separate post-clear observations:** a first post-clear shared observation of one and a second of two supply different roles: byte/call data from one, and a captured destination base of 67,108,864 from two. Neither may be replaced with the earlier explicit zero.

7. **Reset-associated reread:** if the two later reset-associated observations are 100 and 200, their byte destinations are 117 and 217. The later retained observation also selects the word read at 12,800, even if subsequent calls change the shared storage again.

8. **Fixed-word changes:** if calls change the word at address 68 between its three direct observations, the two call arguments and later word-store value use their respective observations. The subsequent computed-offset read remains separate.

9. **Terminal behavior:** a cycle-entry shifted value of hexadecimal 00C00000 produces three at the first in-cycle byte write. Later iterations write zero through freshly observed selectors. If all calls return and accesses succeed, cycling does not terminate.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention, extra entry inputs, and secondary outputs.
- Indirect dependency identities and contracts.
- Instruction-level signed shifts, overflow, and address wrapping.
- Endianness, alignment requirements, and fault behavior.
- Exact widths of incompletely typed shared storage and all alias relationships.
- Whether accesses target ordinary memory, devices, or another facility.
- Validity of scaled, near-zero, and zero addresses.
- Dependency allocation, retention, release, and global-preservation behavior.
- Completeness of recovered control flow and any higher-level protocol.

These unknowns do not erase established read sites, retained-value uses, call boundaries, or repeated stores.

## Evidence

Evidence consists solely of the supplied static representation of F-d4d4f075afc2. Established observations include access widths, three ordered shared-seed reads, independent shared-state snapshots, separate fixed-address reads, call-separated selector updates, and the unconditional terminal cycle.

Recovery annotations report removed unreachable regions and overlapping global storage. They limit completeness and alias conclusions; they do not establish intended behavior.

No implementation inspection beyond the supplied representation, instruction verification, dependency inspection, runtime execution, or runtime tests has been performed. No snapshot hash is asserted.
