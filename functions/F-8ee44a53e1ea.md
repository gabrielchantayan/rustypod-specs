<!-- Trusted provenance: F-8ee44a53e1ea; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8ee44a53e1ea

## Purpose

F-8ee44a53e1ea performs an ordered sequence of indirect calls, memory reads, narrow and word-sized writes, and global-state updates, followed by an unconditional repeating phase.

The supplied static representation does not establish an application-level purpose. Initialization or configuration of a stateful environment is **inferred intent**, not a guaranteed service. Global symbol names do not establish device reset, supervisor execution, or any other named platform operation.

The contract is access-oriented: repeated writes, fresh reads, captured values, and intervening calls matter independently of final memory contents. If execution reaches the final loop and its calls and accesses continue completing normally, the function does not return.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use is visible. |
| Second | Opaque 32-bit value | No explicit use is visible. |
| Third | Address represented as a pointer to a signed 16-bit quantity | Used as a write address and as a numeric operand in address calculations. |
| Fourth | Opaque 16-bit value | Repeatedly stored at addresses derived from the third argument. |

The third argument does not establish an array or record. Its numeric address is multiplied by factors including 2, 64, and 128; these are not ordinary offsets from the pointed-to object. One writable halfword is insufficient to establish valid execution.

The unused explicit arguments are not proven irrelevant to the underlying executable. The supplied representation leaves aspects of incoming machine state and indirect-call interfaces unresolved.

### Implicit inputs and state

Execution additionally depends on incoming control-related state, an incoming 32-bit arithmetic value, an incoming signed 16-bit value, global storage, dependency results, and additional call-associated result state.

For clarity, this contract distinguishes these global roles without assigning platform meanings:

- **Initial scaling global:** represented as a 32-bit address-generating value.
- **Repeated-clear global:** explicitly assigned zero at several phase boundaries.
- **Payload/address global:** initially assigned a zero-derived value, later captured for payloads, and still later read for address generation.
- **Direct-address global:** its value is used directly in address calculations, separately from ordinary byte-selection reads.
- **Address-68 global:** a 32-bit quantity at numeric address 68.
- **Shifted-result global:** assigned an unsigned dependency result shifted right by 18.

These descriptions do not establish independent storage. The supplied material warns that some global symbols overlap.

### Outputs, ownership, and preconditions

There is no explicit scalar return value, error result, or returning success path.

No direct allocation, release, or ownership transfer is established. Pointer passing does not prove that a dependency retains, dereferences, owns, or releases the pointer.

Uninterrupted execution requires executable indirect-call targets and permitted accesses at all actual computed addresses. Some literal accesses target address zero or other low addresses. No validation, bounds check, null check, or alignment check is visible.

Calling conventions, alignment requirements, memory mappings, and behavior after faults or nonlocal transfers remain **documented_only**.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and address quantities, and dependency results represented as paired low and high 32-bit portions.

Byte and halfword stores retain only their destination widths. An ordinary byte-selection read is zero-extended to a value between 0 and 255. Unsigned right shifts are logical.

Some address calculations use signed casts, multiplication, or left shifts that may exceed signed 32-bit range. Exact overflow and invalid-address semantics are not established. Conclusions requiring modular arithmetic are conditional on a 32-bit bit-vector interpretation; they are not portable signed-arithmetic guarantees.

Observable ordering below follows separate represented operations. Where one store expression contains both a payload read and a destination-selection read, the text does not independently establish which of those reads occurs first.

### Entry and argument-derived writes

Four indirect calls precede the first direct write:

- The first receives twice the third argument’s numeric address and the incoming 32-bit implicit value shifted left by four.
- The second has no explicit arguments.
- The third receives two copies of twice the third argument’s numeric address.
- The fourth has no explicit arguments.

Assuming those calls return normally, an uninterrupted group of eighteen halfword writes follows:

1. The fourth argument is stored at twice the third argument’s address.
2. The incoming signed 16-bit implicit value, shifted left by five and narrowed, is stored at the third argument’s address.
3. Four alternating pairs write the fourth argument at 128 times the argument address, then a halfword at 64 times that address. The first pair uses the shifted implicit value for its second write; the remaining three use the low 16 bits of the argument address shifted left by seven.
4. Four more pairs write zero at 128 times the argument address, then the same address-derived halfword at 64 times that address.

No original halfword contents at the third argument are explicitly read before replacement. Repeated stores remain observable even when addresses or values coincide.

### Initial global clearing and setup

The initial scaling global has three represented observations before the first clearing store: one value is retained for later large-scale addresses, another forms the address multiplied by 32, and another supplies the address multiplied by 64. No dependency call separates these observations, but the representation does not justify collapsing them under asynchronous mutation.

Six zero halfword writes then occur in order:

- At 64 times the value used for that calculation.
- At the previously formed 32-times address.
- At 1,048,576 times the retained first value.
- At 524,288 times that retained value.
- Again at the 1,048,576-times address.
- Again at the 524,288-times address.

The repeated-clear global is then assigned zero. Further zero assignments to that global separate later setup phases.

Indirect calls consume zeros, shifted results, and low/high portions of represented 64-bit results. Returned status is not checked. Results and additional call-associated state are used directly as arithmetic operands and addresses.

### Halfword configuration phases

The middle halfword phases use dependency-derived bases and preserve repeated stores. Their address forms include twice a base, the base itself, 256 times a base, a dependency-produced displacement added to that scaled address, and the base plus an unsigned extraction of bits 14 through 23.

Payloads include zero, narrowed shifted bases, halfwords retained from earlier groups, and a bit-selected quantity shifted into bit 15 before narrowing.

Several bases are formed by shifting a 32-bit result portion left by 16. Under a 32-bit bit-vector interpretation, their low 16 bits are zero. Narrowing those bases, or their left-shifted forms, can therefore produce zero without establishing any domain-specific meaning.

Later groups also derive addresses from a masked, right-shifted base and from its upper 16 bits. These transformations do not identify structure members.

A subsequent zero-derived group performs twelve halfword stores whose literal addresses and payloads are all zero. Later calls produce a primary base and additional call-associated bases used for further zero stores at the base and twice the base. No checks intervene.

The payload/address global receives a zero-derived assignment after these groups. This assignment is not a guarantee that its later observations return zero.

### Byte-selection traffic and word state

An extensive phase alternates indirect-call sequences with byte writes. A recurring operation reads one byte from a computed address, zero-extends that byte, adds 17, and writes a byte at the resulting numeric address. This exact destination form lies between 17 and 272 inclusive.

Selection-source addresses include scaled dependency results, retained arithmetic values, and previously selected byte values scaled by two or four. Source addresses are sometimes reread after calls; the later value and destination may differ.

Payloads include zero, low bytes of shifted results, low bytes of word reads, and bytes obtained by logically shifting saved unsigned words right by 22.

Word writes include destinations of the forms four times a result plus 20, sixteen times a result plus 20, and more heavily scaled addresses. Some store a scaled base into a result-derived destination; others store a retained byte-selection value or a captured global-derived payload.

Separate byte-write groups write at a derived base plus 17 and then at that base plus 1. These are direct offsets, not byte-selected destinations.

### Direct-address global observations

Three distinct observations of the direct-address global must remain separate:

1. **Earlier byte phase.** Its value is captured and used directly as the base for a zero byte store at that value plus 17. That same captured numeric value is subsequently passed to dependencies, including in shifted form. After calls, a separate byte read at twice the captured value plus 1 selects another zero-store destination. That byte read is not another global observation.
2. **Later payload phase.** After the later payload/address-global capture described below and a call sequence, the direct-address global is read again. Its current value plus 17 selects the destination receiving the low byte of that saved payload/address-global value. This is not a load of a selection byte followed by addition of 17.
3. **Retained later observation.** After further calls, the direct-address global is freshly read and saved. Its saved value plus 17 receives the low byte of the saved payload/address value shifted right by 22. Following another call sequence, that same saved direct-address value, multiplied by 64, supplies the address of a direct 32-bit read.

The third observation is reused for both the byte-store destination and the later word-read address. Replacing it with either earlier observation, or rereading the global instead of using the saved value, changes the represented behavior.

The source does not independently establish the direct-address global’s underlying storage width merely from its conversion into a 32-bit address quantity.

### Payload/address global observations

The meaningful reads of the payload/address global occur at different points:

- **First capture:** after a word store carrying an extracted-and-shifted dependency value, the global is captured before another dependency sequence. The saved value supplies a subsequent word-store payload shifted left by five. The destination is four times a later result plus 20. Calls between capture and store do not turn this into a fresh global read.
- **Later capture after explicit clearing:** much later, the global is explicitly assigned zero. Calls follow, then a zero word store at four times a result plus 20, and only then a new capture of the global occurs. This capture supplies byte payloads and dependency arguments: its low byte, its low byte after logical right shift by 22, a left shift by two, and a logical right shift by six.
- **Fresh address-generating read:** after the retained direct-address observation has supplied the word read at its value multiplied by 64, that word is stored at four times its own numeric value plus 20. The payload/address global is then freshly read and multiplied by 33,554,432. After another call sequence, that computed quantity plus 20 is used as a word-store destination, with the previously read word as payload.

These are separate observations. Neither the initial zero-derived assignment nor the later explicit zero assignment proves the final address-generating read is zero. Intervening calls and potentially aliasing writes are not known to preserve the global.

### Address-68 observations and computed reads

A retained word-addressed base is directly read, and its value shifted left by ten becomes a dependency argument. A byte at that base plus 17 is then assigned 8.

The address-68 global is read as an argument to the next dependency call. After that call and four further calls, the byte at the retained base plus 17 is assigned 5. The address-68 global is read again for another dependency call, followed by further calls. The two argument reads are distinct observations separated by dependency execution.

Much later, a third read of the address-68 global supplies a word-store payload. Its destination is eight times a fresh unsigned dependency result plus 20.

That unsigned result also supplies an extraction: mask to its low 30 bits, then logically shift right by 20. After another call sequence, a direct word read at the extracted value plus 68 supplies a different word-store payload.

The third global read and this computed-address read are separate accesses. The extracted quantity ranges from 0 through 1,023, so the latter address ranges from 68 through 1,091. If the extraction is zero, both may address 68, but intervening calls still prevent assuming equal values.

### Address formation without dereference

Later regions directly read words at a derived word-addressed base and at that base plus four bytes. A byte selected through a scaled form of the first word receives the low byte of the second word.

The function also forms an address twelve bytes beyond a word-addressed base and passes that address to dependencies. In one sequence it is passed repeatedly as an argument; in another it is passed alongside zero and a shifted payload.

There is no established direct word read at that plus-twelve address. Forming and passing it does not establish a third or fourth word field, an array extent, or dependency access through it. Such dependency access remains **documented_only**.

### Late state and final repetition

A late unsigned dependency result is logically shifted right by 18 and assigned to the shifted-result global. The assigned value ranges from 0 through 16,383. Related arguments shifted right by a further 19 are consequently zero.

Additional byte and word writes follow, including fresh selection reads at numeric address 1 and stores using additional call-associated address state.

Before the final loop, a dependency result shifted left by two is saved. A byte read at address 1 selects a destination at the byte value plus 17, which receives the low byte of the shifted result.

Each loop iteration then has two stages:

- Five indirect calls precede a fresh byte read at address 1. The first call receives the current shifted result and the previously retained selection byte shifted left by 18. The fresh selection determines a byte-store destination at its value plus 17. On the first iteration, the payload is the low byte of the saved pre-loop value shifted right by 22.
- Five more indirect calls follow. The first receives four times the preceding stage’s final result. The final result of this second chain, shifted left by two, becomes the next iteration’s input.

At iteration end, the saved payload source is set to zero. From the second iteration onward, the direct loop-store payload is zero. The calls and fresh address-1 reads continue; the loop is not idle and has no visible exit.

## Side effects

Direct effects include ordered halfword, byte, and word writes; repeated global clearing; payload/address-global assignments; and the shifted-result-global assignment.

Earlier effects are not rolled back if a later call or access fails. No transaction, recovery path, synchronization, or memory barrier is established.

Dependencies may modify globals or pointed-to memory, perform external I/O, allocate, retain, or release storage. None of these behaviors is established or excluded by this function alone.

Aliasing can make a write affect a later global or selection read. Consequently, final-memory equivalence does not establish behavioral equivalence.

## Dependencies

Only F-8ee44a53e1ea has a supplied opaque function ID. No independent opaque IDs are supplied for its indirect dependencies; their identities remain **documented_only** rather than being invented.

The visible call interfaces include zero through four explicit arguments, opaque 32-bit quantities, numeric addresses, shifted values, zeros, paired result portions, and additional call-associated state with no defined explicit return interface.

The first target depends on incoming control-related state. Subsequent targets use embedded target calculations. Similar calculations do not establish identical dependencies.

Calls without explicit arguments remain observable. Continued execution is conditional on normal return. No dependency is assumed to preserve globals, preserve supplied storage, or confer ownership.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Initial writes

With third-argument address 256, fourth argument 46, incoming signed halfword 3, and four normally returning entry calls, the first stores are halfword 46 at address 512 and halfword 96 at address 256.

The alternating pairs then use addresses 32,768 and 16,384. The first second-position payload is 96; subsequent address-derived payloads are 32,768. Keeping only final writes loses required observations.

### Byte selection versus direct addressing

An ordinary selection byte of 255 produces destination 272, not a sign-extended address.

By contrast, if a direct-address-global observation supplies numeric value 4,096, its offset-17 destination is 4,113. That observation is not subject to the ordinary selection-byte range.

### Captured global payloads

If the first payload/address-global capture is 3 and a dependency subsequently changes the global to 9, the associated later word payload is 96, assuming valid arithmetic. It uses saved 3 shifted left by five, not a fresh read of 9.

A later capture after explicit clearing may observe another value. It must not reuse 3 or substitute zero merely because clearing occurred earlier.

### Fresh global-derived address

If the final address-generating observation of the payload/address global is 1, the later destination is 33,554,452. Replacing it with address 20 on the basis of an earlier zero assignment is incorrect.

### Retained direct-address observation

If the third direct-address observation supplies 4, the associated byte destination is 21 and the later word-read address is 256. A dependency changing the global after that capture does not change those saved-value calculations.

### Separate address-68 reads

If the two argument reads at address 68 observe 10 and 20, and the later payload read observes 30, each value serves its respective use.

If the later extraction is 2, the subsequent computed word read occurs at address 70, not address 68. Its payload is not established as 30.

### Passed address is not a direct read

For a valid word-addressed base at numeric address 1,024, the plus-twelve argument is 1,036. This establishes pointer formation and passing, not a direct word read at 1,036. Dependency access there remains unknown.

### Loop transition

If the saved pre-loop payload source is hexadecimal 00400000, the first loop-store payload is 1. Later loop-store payloads are zero, while calls and fresh reads at address 1 continue.

## Uncertainties

The following remain **documented_only**:

- Application purpose, platform services, and hardware meaning.
- Completeness of recovered control flow and indirect-call interfaces.
- Signed-overflow, address wrapping, alignment, and fault semantics.
- Endianness, atomicity, concurrency, and device-access ordering.
- Widths and overlap of incompletely typed global storage.
- Dependency identities, side effects, termination, and pointer access.
- Ownership, lifetime, and bounds of computed memory regions.
- Validity of literal low-address accesses.
- Behavior after exceptions, invalid targets, or nonlocal transfers.

Annotations about removed unreachable regions and overlapping symbols limit executable-level confidence. They do not establish additional branches, validation, or recovery behavior.

## Evidence

**Established static evidence:** represented argument and access widths; explicit arithmetic, masks, shifts, and narrowing; separately ordered calls and memory operations; distinct global captures and fresh reads; plus-twelve address formation and passing without a corresponding direct dereference; and the unconditional final loop.

**Inferred intent:** initialization or configuration of a stateful environment.

**Unknown:** concrete dependency behavior, runtime mappings, unresolved global layouts, and executable semantics beyond the supplied representation.

No runtime tests have been performed. All acceptance examples are conditional consequences of static evidence.
