<!-- Trusted provenance: F-13a11bfbe42b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-13a11bfbe42b

## Purpose

F-13a11bfbe42b performs an ordered sequence of indirect calls, calculated-address memory accesses, and global-state updates, then enters an unconditional repeating sequence. The supplied body contains no normal return.

**Established static evidence:** the body explicitly consumes the third and fourth displayed arguments, additional incoming execution state, dependency results, globals, and calculated-address memory. The first two displayed arguments have no explicit body-level use. Any additional dependence on them through an unresolved machine-level interface remains unknown; their presence in the interface does not establish actual behavioral dependence.

Under a 32-bit bit-vector interpretation, some later halfword stores necessarily write zero to address zero, independently of dependency results.

**Inferred intent:** repeated clearing and paired accesses may initialize or control an external environment. No particular device, protocol, application, or successful initialization outcome is established.

This contract describes static behavior visible in the supplied representation. It does not reinterpret calculated addresses as conventional buffer indexing or assume that indirect dependencies preserve global state.

## Interface

### Displayed arguments

| Position | Width and representation | Established consumption |
|---|---|---|
| First | Opaque 32-bit value | No explicit body-level use. |
| Second | Opaque 32-bit value | No explicit body-level use. |
| Third | Pointer to a 16-bit location | Direct store destination and numeric input to address calculations. |
| Fourth | Opaque 16-bit value | Value for five initial halfword stores. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit value. Address calculations below use 32-bit quantities unless stated otherwise.

P is not established as the base of an allocated buffer. Multiplying P constructs absolute calculated addresses; the representation supplies no allocation extent connecting those addresses.

The first two arguments are neither established behavioral inputs to the visible body nor proven irrelevant to the complete machine-level execution. Their possible consumption outside the displayed interface is **documented_only**.

### Additional incoming state

The body also consumes:

- An incoming 32-bit register value, shifted left by four for the first call.
- An incoming 16-bit register value, shifted left by five for initial stores.
- Incoming control state used to construct the first indirect target.
- Globals and calculated-address memory.
- Primary, secondary, and combined dependency-result channels.

Required initialization and the complete entry convention are **documented_only**.

### Outputs and arithmetic

There is no explicit returned value or visible normal completion. Observable outputs are calls, memory accesses, global assignments, and continuing loop activity.

Visible accesses include 8-bit byte stores, 16-bit halfword stores, and 32-bit word reads and writes. A combined 64-bit result representation is consumed through its low and high 32-bit portions. Narrow stores retain the low destination-width bits. Explicit unsigned right shifts are logical.

Arithmetic reductions in this contract assume 32-bit bit-vector operations: additions, multiplications, and left shifts retain their low 32 bits. Whether expressions displayed with signed types faithfully represent those machine operations is unresolved.

Every subsequent operation is conditional on preceding calls returning and preceding accesses completing. Accessibility, alignment, permitted access widths, and executable target validity are environmental preconditions. No validation, error return, rollback, fault translation, timeout, or cancellation mechanism is visible.

## Behavior

### Entry calls and initial halfword stores

Four indirect calls occur before the first explicit memory stores:

1. A call receiving 2P and the incoming 32-bit register value shifted left by four.
2. A call with no displayed arguments.
3. A call receiving 2P in both displayed positions.
4. A call with no displayed arguments.

The first target depends on incoming control state. Subsequent targets are constructed from embedded values. No callee identity or contract is established.

Let **H** be the low 16 bits of the incoming 16-bit register value shifted left by five. The initial store trace contains 18 separate halfword writes:

| Group | Ordered destination/value pairs |
|---|---|
| Direct pair | V at 2P, then H at P. |
| First scaled pair | V at 128P, then H at 64P. |
| Next three pairs | V at 128P, then the low 16 bits of 128P at 64P; repeated three times. |
| Final four pairs | Zero at 128P, then the low 16 bits of 128P at 64P; repeated four times. |

Aliasing does not collapse this trace. When destinations coincide, later writes follow earlier writes. There are no intervening calls within these 18 stores.

### Three seed reads and six clearing stores

An address-seed global is read three times before the six clearing stores. In read order:

- **S₁** is retained for the final four destinations.
- **S₂** supplies the second destination.
- **S₃** supplies the first destination.

The six ordered zero-halfword destinations are:

| Store order | Destination |
|---|---|
| 1 | 64S₃ |
| 2 | 32S₂ |
| 3 | 1,048,576S₁ |
| 4 | 524,288S₁ |
| 5 | 1,048,576S₁ |
| 6 | 524,288S₁ |

No dependency call separates these reads. Nevertheless, stable or nonvolatile storage is not established. Replacing them with one snapshot requires an additional stability assumption.

A reset-associated global is then assigned zero. There are five explicit zero assignments to this storage across the supplied body. The later reset-selector global is a distinct represented reference; exact storage overlap is unresolved.

### Reset-interleaved calls and result-derived stores

After the first reset-associated assignment, call chains pass zeros, preceding results, duplicated results, and results shifted left by eight. Two further reset-associated zero assignments occur before the main result-derived halfword-store region.

That region consumes combined result channels and constructs address-like captures by shifting high 32-bit portions left by 16. Calls also receive retained captures and further shifted forms. Later return values supply additional address components.

For any such 32-bit capture **A**:

- Its low 16 bits are zero.
- Its halfword truncation is zero.
- Shifting it left by another 16 or more yields zero.
- Shifting it left by eight need not yield a zero word, but its low halfword is zero.

The first two main address groups each perform four halfword stores. Their destinations include twice the capture, the capture itself, and the capture plus its low-24-bit portion logically shifted right by 14. A repeated store to twice the capture remains separated by another store.

The next four groups each perform two halfword stores, intervening calls, then two more halfword stores. The latter destinations include 256 times the capture and a returned value plus 256 times the capture. Values retained from earlier groups remain part of the dataflow; they are not implicitly reread.

One stored value is formed by retaining 30 bits of a shifted capture, logically shifting right by 20, shifting left by 15, and narrowing to 16 bits. Under the stated width interpretation, its only possible halfword values are zero and 32,768.

At the end of this region:

- A reduced address is formed from the final larger capture’s low 24 bits, logically shifted right by eight.
- A returned value’s low halfword is written at twice the reduced address, followed by a zero halfword at the reduced address.
- That returned halfword is written twice at twice the larger capture, each time followed by zero at the larger capture.
- Four zero-halfword writes alternate between 8,388,608 and 4,194,304 times the larger capture logically shifted right by 16.

The fourth reset-associated zero assignment follows.

### Unconditional zero-address stores

A subsequent call sequence receives arguments derived from explicitly retained zeros. Its displayed arguments reduce to zero; dependency results do not determine the following store addresses.

The next 12 halfword stores all write zero at address zero under the stated arithmetic model. This is not merely a possible outcome for particular external inputs.

Continuing beyond this region therefore requires these accesses to complete. The contract does not assume that address zero is accessible in an ordinary protected process.

The fifth reset-associated zero assignment follows these stores.

### Primary and secondary result destinations

A later call chain produces an address-like primary result. Zero halfwords are written first at twice that result, then at the result itself.

Four subsequent groups use secondary result channels:

- Each of the first three groups performs four zero-halfword stores, alternating between twice the captured address and the captured address.
- The fourth group performs one such pair.

These results are not established allocation pointers. Their validity, extent, ownership, alignment, and lifetime remain unknown.

A scratch global is then explicitly assigned zero through an expression whose retained input is known to be zero.

### Unsigned-byte-selected accesses and word state

Much of the remaining prefix alternates indirect-call groups with byte and word operations.

In the **unsigned-byte-selected family**, the function reads an unsigned byte from a calculated selector address, then writes a byte at the loaded value plus 17. These selected destinations range from 17 through 272 inclusive. The loaded byte is an absolute address component, not a demonstrated index into an allocated object.

Selector addresses include:

- Twice or four times a derived value, plus one.
- 1,024 times a derived value, plus one.
- Other larger power-of-two scalings, plus one.

Selector reads recur after calls. Repeated address expressions do not establish repeated loaded values. Stored bytes include zero, low bytes of shifted results, low bytes of loaded words, and narrowed logical-right-shift results.

Word accesses often use a scaled value plus 20, but other offsets and scaling factors occur. A shared offset does not establish a shared object type.

Some local access groups establish a word read at a derived base, another word at base plus four, and a call argument addressing base plus 12. They do not establish a complete object layout or total extent.

Other observable operations include:

- Paired byte stores at offsets 17 and one.
- A byte at a retained base plus 17 written with eight, then with five after intervening calls.
- A byte store at offset 28 from a scaled result.
- Word values retained across calls and written to later calculated destinations.

### Reset-selector reads and capture lifetimes

The reset-selector global has three distinct explicit reads.

| Read | Established use |
|---|---|
| First | Supplies a zero-byte destination at its converted value plus 17; retained for calls and a later unsigned-byte selector read at twice the capture plus one. |
| Second | Occurs after the later scratch clear and intervening calls; supplies a byte destination at its value plus 17. |
| Third | Occurs after further calls; supplies another byte destination at its value plus 17 and, after additional calls, a word-read address at 64 times the capture. |

These are direct global reads, not unsigned-byte selector loads. The global’s underlying width, signedness, and conversion details are not established. The 17–272 destination bound must not be applied to these direct-global-selected writes.

### Scratch reads and retained values

The scratch global has an earlier explicit zero assignment and a later explicit zero assignment. Three reads must remain distinct:

| Capture | Timing and use |
|---|---|
| Earlier capture | Read before the later clear; retained across calls and shifted left by five for a word-store value. |
| Post-clear capture | Read after the later clear, intervening calls, and a zero-word store; retained for byte values and call arguments. |
| Fresh address capture | Read after further calls and the word access driven by the third reset-selector capture; scaled to select a later word-store destination. |

The earlier capture, shifted left by five, is written at four times a dependency result plus 20.

The post-clear capture supplies:

- Its low byte for the second reset-selector-selected write.
- Its left shift by two and logical right shift by six as call arguments.
- Its logical right shift by 22, narrowed to a byte, for the third reset-selector-selected write.

After further calls, the function reads a word at 64 times the third reset-selector capture. Let **W** denote that loaded word. W is written at 4W plus 20. The function then takes the fresh scratch address capture. Following another call group, W is written at 33,554,432 times that fresh capture plus 20.

A remembered zero assignment cannot replace any of these global reads: dependencies or other memory effects may have changed the storage. Conversely, mutations after a capture do not retroactively change its retained uses.

### Fixed-address and calculated-offset word reads

Three distinct 32-bit reads occur at absolute address 68:

1. After a derived-base word read and a byte store of eight at that base plus 17, the first read supplies a call argument.
2. After intervening calls and the byte store of five at the same base plus 17, the second read supplies another call argument.
3. Much later, after the later scratch/reset-selector sequence, the third read supplies a word written at eight times a dependency result plus 20.

The first two reads precede the later explicit scratch clear. The third follows that clear and the three scratch captures described above. No stability across these reads is established.

After the third fixed-address read and intervening calls, a separate word read uses a calculated base plus 68. The base is formed by retaining 30 bits of a captured result and logically shifting right by 20. Its range is zero through 1,023; the calculated read address therefore ranges from 68 through 1,091.

That loaded word is written at four times a later dependency result plus 20. The calculated read remains distinct even when its address happens to equal 68. Its possible misalignment is not repaired or checked visibly.

### Supervisor-associated update and terminal repetition

A dependency result logically shifted right by 18 is assigned to a supervisor-associated global. The retained shifted value is at most 16,383, so its subsequent logical right shift by 19 is zero. This conclusion concerns the capture; it does not assume preservation of the global across calls.

Further calls and word writes precede the terminal loop.

Immediately before the loop, a returned value is shifted left by two. An unsigned selector byte is read from address one, and the low byte of the shifted result is written at selector plus 17.

Each loop iteration has this observable structure:

- Five ordered indirect calls; the first receives the current shifted-result value and the retained selector shifted left by 18.
- A fresh unsigned-byte read from address one.
- A byte write at the fresh selector plus 17.
- Five further ordered indirect calls; the first receives a preceding result shifted left by two.
- An update of the current shifted-result value from the final result, shifted left by two.

The first in-loop byte value is obtained from the retained initial shifted result by logical right shift of 22 and byte narrowing. At the end of that iteration, the retained extraction source becomes zero. All later in-loop selected writes therefore store zero if reached.

Call arguments continue to evolve from results. Zero-valued later stores do not imply zero-valued call arguments. The newly read selector is retained for the next iteration’s first call.

No loop exit or cleanup path is visible.

## Side effects

Observable effects include mixed-width calculated-address accesses, fixed low-address reads, zero-address writes, global assignments, and potentially unbounded indirect calls.

No synchronization, atomicity, thread-safety, reentrancy, or idempotence guarantee is established. Repeated accesses remain distinct even when addresses and values coincide.

No identifiable allocation or release establishes an ownership contract. The body does not establish ownership transfer, borrowing duration, or release responsibility. Unknown dependencies may allocate, retain, release, or invalidate memory; none of those effects is established or excluded.

A fault, external interruption, or nonreturning dependency can truncate the trace. No compensating behavior is supplied.

## Dependencies

F-13a11bfbe42b is the only supplied opaque function ID. No opaque IDs are supplied for its indirect callees. Their identities are **documented_only**; no dependency identities are invented here.

The dependency surface includes incoming-control-derived targets, embedded-value-derived targets, and producers of primary, secondary, and combined result channels.

Unknown dependency contracts include:

- Complete argument and result conventions.
- Termination and error behavior.
- Global and memory effects.
- Result validity and lifetime.
- Ownership and release obligations.

A call with no displayed arguments is not proven parameterless at the machine interface. A combined 64-bit representation does not prove a conventional single 64-bit return rather than multiple result channels.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Displayed argument dependence.** Explicit body-level dataflow consumes the third and fourth arguments. No explicit use establishes dependence on the first or second. Complete execution equivalence when only those two arguments change remains unknown because the machine-level interface is unresolved.

2. **Initial order.** If the first four calls return and accesses complete, the first stores are V at 2P, then H at P, followed by the scaled pairs in the specified order.

3. **Aliasing.** If P is zero and zero-address halfword stores are supported, all 18 initial stores still occur in order; they are not reduced to one final write.

4. **Halfword narrowing.** An incoming 16-bit register value of 0x0801 produces H equal to 0x0020.

5. **Distinct seed reads.** If the successive reads yield 1, 2, and 3, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

6. **Selector bounds.** An unsigned selector byte of 0xA0 selects destination 0xB1. This rule supplies no bound for direct reset-selector-global destinations.

7. **Reset-selector freshness.** Conditional on converted second and third captures of 0x1000 and 0x2000, their byte destinations are 0x1011 and 0x2011. The later word read uses 0x80000 from the third capture.

8. **Scratch lifetimes.** An earlier capture of 3 supplies shifted word value 96. A post-clear capture of 0x0040007F supplies bytes 0x7F and 0x01. A fresh address capture of 3 selects destination 0x06000014.

9. **Fixed-address freshness.** If the three reads of address 68 yield different words, their respective consumers receive those distinct values. The later calculated-offset read is not replaced by any earlier read.

10. **Terminal transition.** If each relevant selector read yields 0x20, the selected destinations are 0x31. The first in-loop value depends on the retained initial extraction; subsequent in-loop values are zero.

11. **Interrupted trace.** A nonreturning dependency prevents subsequent operations from being required. No rollback occurs visibly.

## Uncertainties

The following remain **documented_only**:

- Complete entry convention and incoming-register initialization.
- Additional dependence, if any, on the first two displayed arguments.
- Machine semantics underlying displayed signed arithmetic and pointer conversions.
- Indirect callee identities, effects, and ownership contracts.
- Reset-selector width, signedness, and conversions.
- Exact global layouts and overlap.
- Volatility, synchronization, byte order, and fault behavior.
- Address validity, alignment support, object extent, and lifetime.
- Behavior outside the supplied representation, including omitted regions.
- Higher-level purpose and real-environment reachability of the loop.

These unknowns do not erase established access order, capture lifetimes, or explicit data dependencies.

## Evidence

This contract rests solely on static inspection of the supplied body. Prior prose and reviewer feedback are not independent evidence.

The displayed body explicitly uses the third and fourth arguments and contains no explicit use of the first two. Other established observations include the initial 18-store trace, three seed reads, five reset-associated zero assignments, 12 unconditional zero-address halfword stores, three reset-selector reads, three scratch captures, three fixed-address word reads at 68, the separate calculated-offset read, and the unconditional terminal loop.

Supplied warnings report removed unreachable regions and overlapping global storage. They limit completeness and layout conclusions; they do not establish replacement behavior.

No implementation access, independent machine-level validation, or runtime tests have been performed.
