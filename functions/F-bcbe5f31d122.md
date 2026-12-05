<!-- Trusted provenance: F-bcbe5f31d122; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bcbe5f31d122

## Purpose

F-bcbe5f31d122 performs an ordered sequence of indirect calls, computed-address memory accesses, and global assignments, followed by an unconditional loop. The supplied static representation establishes no application-level operation and no normal completion path.

Its directly visible behavior includes:

- Repeated 16-bit writes to addresses calculated from the third argument’s numeric address.
- Separate evaluations of global storage, some retained across calls and others read afresh.
- Propagation of ordinary, split 64-bit, and secondary call-result state.
- Byte writes whose destinations depend on unsigned byte selectors or a selector-associated global.
- Computed 32-bit reads and writes, often at byte displacement 20.
- An endless call-and-byte-write loop, conditional on accesses succeeding and dependencies returning.

**Inferred intent:** Some write patterns resemble initialization or register programming. This does not establish a reset operation, device interface, protocol, or ownership model.

The contract is conditional on execution reaching each described operation. Invalid addresses, unresolved entry state, and unknown callees can prevent progress.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit body use. |
| Second | 32-bit opaque value | No explicit body use. |
| Third | Pointer addressing signed 16-bit elements | Used as an address and as a numeric operand in address calculations. |
| Fourth | 16-bit opaque value | Repeatedly stored during the opening phase. |

The third argument is not merely a conventional array base. Its numeric address is doubled, multiplied by 64 and 128, and shifted before reuse as an address or narrowed value. These are numeric address calculations, not ordinary element indexing.

The absence of explicit uses of the first two arguments does not establish that their incoming machine state is irrelevant to unknown dependencies.

### Additional entry requirements

The visible behavior also consumes:

- An entry machine word used to construct the first indirect-call target by adding 4,056.
- An entry machine word shifted left by four for that call.
- A signed entry halfword shifted left by five for opening stores.
- Global storage used as address seeds and data.
- Secondary call-result state used as pointers and integers.

The actual calling convention and required hidden entry state are **documented_only**. The four explicit inputs alone do not define a complete invocation environment.

### Outputs and arithmetic model

There is no represented return value or normal return path.

The representation distinguishes 8-bit, 16-bit, and 32-bit memory accesses, together with 64-bit results split into low and high 32-bit words. Pointer calculations repeatedly pass through 32-bit integer forms.

Conditional numerical examples use 32-bit machine-word arithmetic: products and left shifts retain the low 32 bits; narrowing stores retain the destination width. This interpretation does not establish portable signed-overflow semantics. Explicit unsigned right shifts are logical.

Endianness, alignment requirements, address permissions, and fault behavior are unknown.

For description only, global locations are called the **address-seed global**, **reset-associated global**, **scratch global**, **selector-associated global**, and **shifted-result global**. These labels assign no application meaning and do not guarantee disjoint storage.

## Behavior

### Opening calls and halfword writes

Four indirect calls precede the first explicit memory store:

- One receives twice the third argument’s numeric address and the hidden entry word shifted left by four.
- One has no explicit arguments shown.
- One receives twice the third argument’s numeric address in both shown positions.
- One has no explicit arguments shown.

The subsequent 16-bit store trace is:

| Order | Numeric destination | Stored halfword |
|---|---|---|
| 1 | Twice the third-argument address | Fourth argument |
| 2 | Third-argument address | Entry signed halfword shifted left by five, narrowed |
| 3 | 128 times the third-argument address | Fourth argument |
| 4 | 64 times the third-argument address | Same shifted entry halfword |
| 5–10 | Three pairs: 128 times, then 64 times, that address | Fourth argument, then the address shifted left by seven and narrowed |
| 11–18 | Four pairs at those same destinations | Zero, then the same narrowed address-derived value |

All eighteen writes matter independently. Aliasing or write-sensitive storage can distinguish this trace from a single final assignment per destination. No explicit validation precedes it.

### Three address-seed evaluations and six clearing stores

Before the first clearing store, the address-seed global is evaluated three times, in this order:

1. A 32-bit value is read and retained for later destinations.
2. Another evaluation supplies an address equal to that evaluation multiplied by 32.
3. A third evaluation supplies the first store’s destination, equal to that evaluation multiplied by 64.

The six 16-bit zero writes then target:

| Store | Destination source |
|---|---|
| 1 | Third evaluation multiplied by 64 |
| 2 | Second evaluation multiplied by 32 |
| 3 | First, retained evaluation multiplied by 1,048,576 |
| 4 | First, retained evaluation multiplied by 524,288 |
| 5 | First, retained evaluation multiplied by 1,048,576 |
| 6 | First, retained evaluation multiplied by 524,288 |

No call intervenes between these three evaluations and the first store. Nevertheless, replacing them with one read is not the established trace. Equivalence requires an additional assumption that all three evaluations return the same value and that read multiplicity is unobservable.

### Five reset-associated zero assignments

There are five direct assignments of zero to the reset-associated global. Their positions are distinct:

| Assignment | Position relative to other effects |
|---|---|
| 1 | Immediately after the six address-seed clearing stores; before a four-zero-argument call and its following call. |
| 2 | After that call pair and another pair beginning with two explicit zero arguments; before the next four-zero-argument call group. |
| 3 | After the ensuing result-propagation calls; immediately before the first split-64-bit-result phase. |
| 4 | After the extensive computed-halfword phase and its final repeated clearing stores; before the zero-valued call phase leading to twelve zero-address stores. |
| 5 | Immediately after those twelve stores; before the subsequent call group producing an ordinary result pointer. |

These assignments cannot be treated as redundant. Intervening dependencies may modify the global or overlapping storage. Even the fifth assignment does not establish a lasting zero value.

Between assignments two and three, call results are passed onward unchanged, shifted left by eight, or duplicated among argument positions with other positions explicitly zero.

After assignment three, represented 64-bit results are split into low and high words. Subsequent calls receive both halves and an additional zero or retained shifted value.

### Computed-halfword phases

The middle region repeatedly forms a 32-bit address by shifting a call-result word left by 16. It performs ordered 16-bit writes involving:

- Twice that derived address.
- The derived address itself.
- That address plus its low 24 bits logically shifted right by 14.
- 256 times that address.
- A call-produced displacement plus 256 times that address.

Stored values include explicit zero, retained earlier halfwords, narrowed shifted addresses, and a masked-and-shifted bitfield. Calls separate groups of writes; this is not an established atomic buffer operation.

Under the stated arithmetic interpretation, an address formed by shifting left by 16 has a zero low halfword. Further left shifts can still produce nonzero 32-bit addresses while yielding zero when narrowed to 16 bits. Therefore, a zero stored value does not imply a zero destination.

One bitfield halfword masks a retained word to 30 bits, shifts right by 20, then shifts left by 15 before narrowing. Only the surviving low 16 bits are stored.

Later writes use an address formed from the derived pointer’s low 24 bits shifted right by eight, then return to the original derived pointer. The low halfword of a call result is written at doubled destinations; corresponding undoubled destinations are cleared. Further repeated clearing uses the original pointer’s upper halfword multiplied by 8,388,608 and 4,194,304. Reset-associated assignment four follows.

### Zero-address stores and pointer-result groups

A call phase uses values explicitly reduced to zero. It is followed by twelve consecutive 16-bit zero stores to numeric address zero, without an intervening call.

These are attempted writes, not null checks. If address zero is inaccessible, execution may stop on the first one. No error return or rollback is specified.

Reset-associated assignment five follows the twelve stores. A subsequent call group passes the halves of a 64-bit result onward and obtains an ordinary pointer result. A zero halfword is written first at twice that pointer’s numeric address, then at the pointer itself.

Four more call-separated groups consume secondary pointer-result state:

- Each of the first three groups writes zero at the doubled pointer and then the pointer, repeating that pair once.
- The fourth group performs one such pair.

Immediately after the fourth group, the scratch global is assigned a shifted expression whose input is explicitly zero. The expression therefore evaluates to zero. This is the scratch global’s first direct assignment, not its later zero assignment.

No allocation or ownership relationship is established for these pointers.

### Byte-selected writes and computed word fields

The long following region repeatedly reads unsigned bytes and uses their values as numeric address bases. Adding 17 produces destinations from 17 through 272.

Typical effects alternate between data-derived byte writes and later zero writes, with indirect calls between them. Selector addresses include scaled words plus one; data often comes from 32-bit reads at displacement four and is narrowed to eight bits.

Selectors are read again at later operations. Reusing a prior selector across calls can change the destination. Where a single compound store requires both a selector read and a data-word read, their relative evaluation order is not established by the expression alone.

Calculations involving increments of eight and scaling by 1,024 do not establish a validated record array.

Computed 32-bit writes frequently target four times or sixteen times a numeric word, plus 20. Other scales also occur. These are byte-address formulas, not proven structure layouts.

Further visible effects include:

- Byte writes at displacement 17 followed by displacement one from the same computed base.
- Writes of eight and later five to one displacement-17 byte.
- A byte write at displacement 28 from a computed base.
- Reads of adjacent words at displacements zero and four, with an address displaced by 12 passed to a dependency.
- Repeated selectors reread after calls, even when their address expressions remain unchanged.

### Scratch-global history: retained data versus fresh addressing

The scratch global’s full direct history must preserve these stages:

1. **Initial zero-valued assignment:** Immediately after the fourth secondary-pointer group, as described above.
2. **First later read:** Much later, after a computed word-field write, the global is read before another call group. That value is retained across calls and ultimately shifted left by five for a 32-bit store at four times a later call result plus 20. Changes to the global during those calls do not replace the retained value.
3. **Second zero assignment:** After further byte-write and call phases, the global is directly assigned zero again.
4. **Read after calls and a store:** Five calls follow that assignment; a zero word is then written at four times the resulting word plus 20. Only afterward is the scratch global read. This read is retained for later low-byte and shifted-byte writes, and for shifted call arguments.
5. **Fresh destination read:** After additional calls and a later computed word store, the global is read afresh and multiplied by 33,554,432. That computed base is retained across another call group, then used for a 32-bit destination at displacement 20.

The last stage does not use the value retained in stage four. Unknown dependencies and possible aliasing prevent inferring zero at any later read merely from an earlier zero assignment.

### Selector-associated global rereads

The selector-associated global has three meaningful evaluations:

- During the long byte-write region, its value is converted to an unsigned word and used for a zero byte write at that value plus 17. The retained value also influences subsequent call arguments and selector-address calculations.
- In the later scratch-global region, it is evaluated again to select the destination for the low byte of the retained scratch value.
- After intervening calls, it is evaluated a third time. That value is retained, selects the destination for a byte derived from the retained scratch value shifted right by 22, and survives further calls for a 32-bit read at 64 times the retained selector-global value.

The word obtained from that final read is written to four times itself plus 20 and reused later.

The selector-associated global’s access width and signedness are not supplied clearly enough to constrain every such destination to 17–272. That range applies to selectors explicitly read as unsigned bytes.

### Repeated reads of numeric address 68

The word at numeric address 68 is not one cached constant:

- After a displacement-17 byte is assigned eight, a fresh word read at address 68 supplies a call argument.
- Five calls intervene before that byte is assigned five. Another fresh read at address 68 supplies an argument to the following call group.
- Much later, another direct read at address 68 supplies a 32-bit store at eight times a call-result word plus 20.
- Following more calls, a computed read uses a retained index plus 68; its result is written at four times a later call result plus 20. The index is formed by masking a word to 30 bits and shifting right by 20, giving 0–1,023 under unsigned 32-bit arithmetic.

The computed read can therefore alias address 68 when its index is zero. Neither that possibility nor repeated direct reads permits caching across calls.

### Final state updates and terminal loop

A later call result is logically shifted right by 18 and assigned to the shifted-result global. Under the 32-bit unsigned interpretation, the assigned value is 0–16,383. No service or operating-system meaning is established.

Further calls, selector-byte writes, and computed word writes precede the terminal loop. A second call-result shift by 18 is also consumed locally; it is not another visible assignment to that global.

Immediately before loop entry, a selector byte is read at numeric address one. The selected address plus 17 receives the low byte of a call-derived word shifted left by two.

Each loop iteration contains:

- Five indirect calls, the first receiving the current argument word and the retained selector shifted left by 18.
- A fresh selector-byte read at address one.
- A byte write at the freshly selected address plus 17.
- Five further indirect calls, the first receiving the preceding result shifted left by two.
- Formation of the next argument word from the final result shifted left by two.

For the first in-loop byte write, the initially retained shifted word is logically shifted right by 22 and narrowed to a byte. The retained write-data word is then set to zero, so all later in-loop writes store zero. The selector is nevertheless reread every iteration.

There is no exit condition. If accesses succeed and calls return, execution continues indefinitely.

## Side effects

The direct side-effect surface comprises indirect calls, byte reads and writes, halfword writes, word reads and writes, and global assignments.

There is no visible atomicity, synchronization, rollback, diagnostic, error result, or recovery path. Earlier effects are not undone by later failure.

No identifiable allocation or release contract is supplied. Pointer passage establishes neither ownership transfer nor safe borrowing. Unknown dependencies may retain pointers, modify globals or memory, release resources, or fail to return. No preservation guarantee is assumed.

Repeated stores and repeated global evaluations remain separate obligations even when a particular environment would make their values equal.

## Dependencies

F-bcbe5f31d122 is the only supplied resolved opaque function ID. No opaque IDs are available for its indirect dependencies; their identities are **documented_only**.

At the caller boundary, established properties include computed call targets, varying explicit argument counts, ignored results, 32-bit results, split 64-bit results, and secondary result state consumed as pointers or integers.

Actual signatures, calling conventions, global preservation, memory effects, ownership, exceptions, nonlocal control transfer, and termination remain unknown. Similar target-construction patterns do not establish dependency identity.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Opening widths.** With third-argument address 4,096, fourth argument 46,660, and entry halfword one, the first two stores write 46,660 at 8,192 and 32 at 4,096. Later paired destinations are 524,288 and 262,144. The address-derived halfword is zero after narrowing.

2. **Distinct address-seed reads.** If the three evaluations yield one, two, and three respectively, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Deriving all six from the first evaluation is unacceptable.

3. **Five reset-associated assignments.** If a dependency changes that global between direct assignments, each subsequent assignment still writes zero at its specified phase boundary. No permanent-zero conclusion follows.

4. **Retained scratch data.** If the first later scratch read yields three and intervening calls change the global to nine, the corresponding shifted word store uses 96, not 288.

5. **Fresh scratch destination.** If the later retained scratch value is seven but the final fresh read yields two, the destination formed from that fresh read is 67,108,884, including displacement 20.

6. **Fresh selector-global evaluation.** If the two late selector-global evaluations yield seven and nine, their byte-write destinations are 24 and 26. The later 32-bit read uses address 576, derived from retained nine.

7. **Address-68 mutation.** If the word at address 68 changes between the call groups surrounding byte assignments eight and five, the second argument read consumes the changed word, not the first read’s value.

8. **Selector-byte range.** Explicit byte selectors zero and 255 produce numeric destinations 17 and 272. A selector reread after calls may choose a different destination.

9. **Zero-address failure.** If address zero is inaccessible, reaching the twelve-store phase does not promise continuation, an error return, or rollback.

10. **Loop transition.** If the first retained loop-write word is 16,777,216, the first in-loop write stores four. Later iterations store zero, each using a fresh selector read.

11. **Shifted-result boundary.** A 32-bit unsigned result of 4,294,967,295 becomes 16,383 after the right shift by 18.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the represented entry boundary.
- Hidden entry-state requirements and actual calling convention.
- Indirect dependency identities and contracts.
- Global access widths where not explicit, including selector-associated global representation.
- Overlap among globals and computed destinations.
- Address validity, alignment, endianness, and fault handling.
- Overflow behavior beyond the stated arithmetic interpretation.
- Whether accesses reach ordinary memory, special storage, or hardware.
- Reliability and significance of omitted regions marked unreachable.
- Actual execution, timing, faults, and external effects.

No explicit checks are visible in the described body. This does not establish the absence of checks inside dependencies.

## Evidence

This contract uses only the supplied static representation. Prior prose and reviewer feedback are not independent behavioral evidence.

Established evidence includes explicit access widths, separate global evaluations, retained-versus-fresh data dependencies, all five reset-associated assignments, both scratch-global assignments and subsequent reads, repeated address-68 reads, indirect-call boundaries, and the unconditional terminal back edge.

Initialization or device-programming intent is inference only. Unresolved calling conventions, dependency behavior, global representation, and address validity remain explicit unknowns.

No runtime tests have been performed. No execution trace or independent implementation evidence was available.
