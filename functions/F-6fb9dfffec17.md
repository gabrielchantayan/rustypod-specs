<!-- Trusted provenance: F-6fb9dfffec17; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6fb9dfffec17

## Purpose

F-6fb9dfffec17 performs an ordered sequence of indirect calls, computed-address stores, global observations and updates, followed by an unconditional loop containing further calls and memory accesses.

A domain-level purpose is not established. Initialization or configuration is **inferred intent** only. Labels suggesting reset or privileged operations do not establish those operations.

This contract distinguishes **established static evidence**, **inferred intent**, and **documented_only unknowns**. All behavioral guarantees are conditional on the supplied representation accurately describing executable behavior. No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Represented interface | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit reference in the displayed body. |
| Second | Opaque 32-bit value | No explicit reference in the displayed body. |
| Third | Pointer to 16-bit storage; numeric address used in 32-bit expressions | Supplies scaled call arguments, computed halfword-store destinations, and truncated stored values. |
| Fourth | Opaque 16-bit value | Supplies repeated early halfword stores. |

The third input is not established as an array or bounded output buffer. Multiplying its numeric address is not equivalent to accessing an offset within its allocation.

Absence of explicit references to the first two inputs does not establish their irrelevance to the executable interface: indirect-call conventions and incoming machine-state dependencies remain unresolved.

### Implicit inputs

Behavior also depends on incoming control-flow state, an incoming byte-sized machine-state value, indirect-call results, secondary result state, global observations, computed-address byte loads, and computed-address 32-bit word loads.

The displayed computed-address halfword accesses are **stores**, not loads. Neither a halfword pointer type nor an unresolved global layout establishes a halfword read.

### Completion, validity, and ownership

No return value or normal return path is displayed. If execution reaches the terminal loop and its operations continue completing normally, execution does not return.

Progress requires executable indirect targets and accessible memory of the required widths. Alignment requirements, low-address accessibility, and complete calling conventions are unresolved. No displayed validation rejects null inputs or invalid destinations. Indeed, a later phase explicitly derives zero-address halfword stores.

No allocation, release, ownership transfer, retention policy, or cleanup guarantee is established. An unresolved dependency may modify memory, retain an argument, fail, or not return.

### Arithmetic convention

Values and address-like expressions are predominantly represented at 32 bits; wide call results are represented at 64 bits. Byte and halfword stores retain the low eight and sixteen bits respectively.

Unsigned masks and right shifts support the bounds stated below. Signed-looking left shifts, multiplication overflow, and address conversion require target-level interpretation. Scale factors below describe represented expressions, not unbounded arithmetic or a universal promise of modular overflow.

## Behavior

### 1. Indirect-call prefix and masked branch

The prefix contains many ordered indirect calls. The first target depends on incoming control-flow state; most subsequent targets derive from represented control locations and fixed displacements. Several results are shifted left by two before use as call arguments.

Interspersed byte stores write the incoming machine-state byte to result-derived destinations, usually a result shifted left by three. Another destination uses a left shift of 23. Some following calls receive two equal result values shifted left by fourteen, a result together with its fourfold form, or literal zeros.

For the conditional region, define **branch snapshot global** as the independently labelled global whose observation supplies a later conditional call argument. Its ordering is:

- An unsigned 32-bit call result becomes available.
- The branch snapshot global is read into a retained 32-bit value.
- The incoming machine-state byte is stored at the result shifted left by three.
- The result’s low thirty bits determine whether the additional call sequence executes.

Thus the global observation precedes the byte store, even if that store aliases the global. The global is read whether or not the conditional sequence is selected.

The sequence is selected exactly when the result masked with 0x3FFFFFFF is zero. It includes a zero-argument-value call and, after intervening calls, a call consuming the retained global observation shifted left by two. It does not reread the global for that argument. Calls continue after either branch.

### 2. Input-derived halfword stores

The third input’s numeric address remains the source of this phase’s address calculations; the displayed aliases are not replaced by call results. Preliminary calls receive address forms shifted left by one and six, followed by another pair of address forms shifted left by one.

The halfword-store trace is:

| Ordered group | Destinations | Values |
|---|---|---|
| Initial two stores | Twice the input address; then the input address | Fourth input; then low sixteen bits of the input address shifted left by fifteen |
| First repeated pair | 128 times the input address; then 64 times it | Fourth input; then the preceding fifteen-bit-shift value |
| Next three pairs | 128 times the input address; then 64 times it | Fourth input; then low sixteen bits of the input address shifted left by seven |
| Final four pairs | 128 times the input address; then 64 times it | Zero; then the seven-bit-shift value |

There are eighteen halfword stores. The scale-128 destination receives four fourth-input values and then four zeros, interleaved with the scale-64 writes.

The fifteen-bit-shift value truncates to 0x0000 or 0x8000 according to the address’s low bit. The seven-bit-shift value retains information from its low nine bits. Destination validity, alignment, distinctness, and ordinary-memory mapping are not established.

### 3. Three distinct observations for global-derived clearing

Define **clearing address global** as the global used in the next scaled-address phase. Its three references must remain separate observations:

| Observation order | Consumer |
|---|---|
| First | Retained value for the later scale-1,048,576 and scale-524,288 destinations |
| Second | Retained destination equal to this observation multiplied by 32 |
| Third | Destination for the first halfword store, equal to this observation multiplied by 64 |

All three observations occur before the first clearing store. The stores then write zero in this order:

1. The third observation’s scale-64 destination.
2. The previously retained scale-32 destination.
3. The first observation’s scale-1,048,576 destination, then its scale-524,288 destination.
4. The same large-scale pair again.

No intervening call or direct store is displayed between the three observations. Nevertheless, treating them as one snapshot is not established: global access properties, asynchronous changes, and representation fidelity remain unresolved.

### 4. Repeated clears and wide-result halfword phases

Define **repeated-clear global** independently from every other global role. Five explicit zero assignments occur at distinct phase boundaries:

| Clear | Ordering boundary |
|---|---|
| First | After the six global-derived clearing stores; before a four-zero argument call and the following zero-pair call sequence |
| Second | After that sequence; before another four-zero argument call and result-dependent argument groups |
| Third | After those result-dependent calls; before a four-zero argument call initiating wide-result processing |
| Fourth | After the long wide-result halfword phase and its final scaled clearing pairs; before another four-zero argument call |
| Fifth | After the subsequent explicitly zero-based halfword-store phase; before a further four-zero argument call |

These are five observable assignments, not one persistent zero invariant. No direct read of this global role is displayed. Its storage width and overlap with other symbols remain unresolved.

Wide-result processing separates 64-bit results into low and high 32-bit portions. High portions frequently supply an address-like value shifted left by sixteen. Recurring halfword destinations include twice that value, the value itself, 256 times it, and the value plus its low twenty-four bits shifted right by fourteen. That additive component ranges from zero through 1,023.

Some scale-256 stores include a call-produced additive offset. Values include explicit zero, retained halfword values, and low sixteen bits of shifted quantities. Some expressions collapse to zero under ordinary 32-bit bit-vector interpretation; this does not establish conventional buffer initialization.

After the fourth global clear, explicitly zero-valued quantities survive through calls in the displayed data flow and produce twelve halfword stores to numeric address zero. After the fifth clear, further halfword clears use primary and secondary call-result addresses, including repeated destination pairs at an address and twice that address.

### 5. Initial state clear and byte-selected updates

Define **state global** as the independently labelled global first assigned a value derived from a known zero quantity. That first assignment therefore writes zero. It follows the secondary-result halfword phases and precedes a four-zero argument call.

After further calls, a computed 32-bit word at a result-scaled base plus twenty is cleared. A long region then interleaves calls with byte-selected stores and additional word accesses.

For an explicitly loaded unsigned selector byte, the selected byte-store destination is its numeric value plus seventeen: addresses seventeen through 272 inclusive. This is not a full-width pointer load.

Stored bytes include low bytes of words, shifted results, zeros, and truncated high-bit extractions. Calls commonly separate an update from a later clearing update. Selectors are read again, sometimes from different computed addresses, so later clearing need not affect the earlier destination.

Computed word geometry includes offsets four and twenty, eight-byte progressions, and groups whose computed continuation address is twelve bytes beyond their start. In the latter groups, reads of the first two words are explicit; a read of the third word is not established merely by the continuation address.

### 6. Separately timed selector, state, and low-address observations

The following independent role labels do not assert disjoint storage:

- **Selector global:** a globally supplied address-like selector, distinct as a role from explicit selector-byte loads. Its storage width is unresolved; its uses do not establish an eight-bit range.
- **Low-address word:** the 32-bit word at numeric address 0x44.
- **Shifted-result global:** the later destination of an unsigned call result shifted right by eighteen.

The meaningful observations occur in this chronology.

#### First selector-global observation

During the long byte-selected region, after a call-result sequence, the selector global is observed and a zero byte is written at that observation plus seventeen.

The retained observation subsequently supplies call arguments. After intervening calls and another word-to-selected-byte update, a fresh **byte load** occurs at twice the retained observation plus one; its value selects another zero-byte destination plus seventeen. This byte load is not a reread of the selector global.

#### First state-global reread

Later, a computed word store using a wide result’s high portion completes. The state global is then read, before the following calls.

After those calls, its retained observation shifted left by five is stored as a 32-bit word at a new call-result-scaled base plus twenty. The initial zero assignment does not determine this observation: calls and computed stores have intervened.

#### First and second low-address-word reads

Later still, a computed 32-bit word is read and shifted left by ten. A byte at the associated computed base plus seventeen is assigned eight. The low-address word is then read for a call argument.

After that call and additional calls, the same base-plus-seventeen byte receives five. The low-address word is read **again** for a subsequent call argument. The second argument consumes the second observation, not the first. The byte assignments and dependencies may affect or alias the low-address word.

#### Second state-global clear and reread

After further word and selector operations, including word-group processing, the state global is explicitly cleared again.

Calls intervene before a computed 32-bit word at a result-scaled base plus twenty is cleared. **After that word store**, the state global is reread into a retained unsigned 32-bit observation. Consequently, even this observation is not guaranteed zero: the intervening calls or the immediately preceding word store may change or alias the global.

#### Second and third selector-global observations

Further calls produce a wide result. The selector global is read a second time, and the low byte of the retained state observation is written at this new selector observation plus seventeen.

Calls then consume forms of that retained state observation, including a left shift by two and an unsigned right shift by six.

After another call sequence, the selector global is read a third time. The byte written at this third observation plus seventeen is the low byte of the retained state observation shifted right by twenty-two. The destination need not equal the second observation’s destination.

#### Third state-global reread

After further calls, a 32-bit word is loaded from sixty-four times the **third selector-global observation**. That loaded word is stored at four times its own numeric value plus twenty.

Only **after this store** is the state global read again. This fresh observation, multiplied by 33,554,432, supplies a retained destination base. Following calls, the previously loaded word is stored at that base plus twenty.

This destination does not use either earlier state snapshot. Subsequent selected-byte updates use fresh byte loads at the previously loaded word plus one.

#### Third low-address-word read and separate window read

After further calls, the low-address word at 0x44 is read a third time and stored as a 32-bit value at eight times a current unsigned call result plus twenty.

A low-thirty-bit extraction from that result, shifted right by twenty, is retained separately. After intervening calls, a new 32-bit word is read at **0x44 plus that extraction** and stored at a new result-scaled base plus twenty.

The extraction ranges from zero through 1,023. Even when it is zero, this later read is a separate observation of address 0x44, not reuse of the third snapshot.

#### Shifted-result-global assignment

Later, an unsigned 32-bit call result is shifted right by eighteen and assigned to the shifted-result global. The assigned numeric value lies between zero and 16,383.

The same retained value supplies subsequent call arguments. Explicit byte loads at address one and selected zero-byte writes follow with calls between them. No direct reread of the shifted-result global is displayed.

### 7. Terminal loop

Before the loop, additional word stores propagate scaled results through computed destinations. A zero-valued base remains explicit in the displayed data flow.

A byte is read at numeric address one. Its numeric value plus seventeen selects a destination receiving the low byte of the current call result shifted left by two.

Each loop iteration then:

- Executes calls using the current scaled result and the previously observed selector shifted left by eighteen.
- Reads a fresh selector byte at address one.
- Writes a byte at that fresh selector plus seventeen.
- Executes further calls, including a call consuming a result shifted left by two.
- Replaces the current scaled result and clears the separately carried control value.

The first iteration’s selected write uses the low byte of the initial scaled result shifted right by twenty-two. Subsequent corresponding writes use zero because the carried value is explicitly cleared. Selectors remain freshly observed, so destinations may change indefinitely.

There is no displayed exit condition.

## Side effects

Direct stores have widths of one, two, and four bytes. Computed loads explicitly include bytes and 32-bit words. Global storage widths are not uniformly resolved.

Calls, global observations, and direct accesses are interleaved. There is no atomic transaction, rollback, synchronization, reentrancy guarantee, or failure recovery contract. Repeated stores cannot be collapsed merely because their values match; device mapping and aliasing are unknown.

Global role labels distinguish observations and consumers, not physical allocations. Unknown calls and computed stores may affect any subsequently observed location.

## Dependencies

Only F-6fb9dfffec17 has a supplied opaque function identity. Additional dependency IDs are **documented_only unresolved**; none are invented here.

Indirect dependencies supply scalar results, represented 64-bit results, secondary result state, and potentially nonlocal side effects. They receive zeros, scaled values, address-like values, and grouped arguments. A call displaying no arguments does not establish a true zero-argument interface.

No dependency is assumed to preserve globals, memory, ownership, or control flow.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Branch mask:** Results 0x00000000, 0x40000000, 0x80000000, and 0xC0000000 select the conditional sequence. Result 0x80000001 does not.
- **Branch-store alias:** If the result-derived byte destination aliases the branch snapshot global, the conditional argument still uses the observation taken before that store.
- **Distinct clearing observations:** If the clearing address global yields one, two, and three in observation order, zero stores target addresses 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, assuming valid accesses.
- **Halfword width:** A fourth input of 0xABCD produces 16-bit stores of 0xABCD at the specified input-bearing positions, not 32-bit stores.
- **Repeated writes:** Four input-bearing scale-128 stores followed by four zero stores remain distinct, interleaved with scale-64 writes.
- **Selector changes:** Explicit selector bytes 0x20 and 0x40 select addresses 0x31 and 0x51. Global selector observations are not restricted to this byte range.
- **Cleared state changes:** If the computed word clear before the second state reread aliases the state global, that reread consumes the value after the store.
- **Low-address changes:** Different observations of address 0x44 supply different call arguments or stored data; earlier observations must not be substituted.
- **Terminal continuation:** With normally completing operations, no finite iteration count yields normal return. Corresponding selected writes after the first iteration contain zero.
- **Invalid access:** Inaccessible computed memory has no specified error result, cleanup, or recovery mechanism.

## Uncertainties

- **documented_only — Representation fidelity:** Removed regions and overlapping global symbols are reported; executable reachability and instruction-level interpretation are unverified.
- **documented_only — Arithmetic and ABI:** Signed overflow, address conversion, complete arguments, secondary results, and preservation rules need target evidence.
- **documented_only — Global layout:** Role labels do not establish disjointness, exact widths, volatility, or atomicity.
- **documented_only — Memory:** Mapping, endianness, alignment enforcement, concurrency, and low-address accessibility are unresolved.
- **documented_only — Errors and resources:** Fault delivery, dependency failure, nonlocal transfer, retained references, and release obligations are unknown.
- **Inferred intent:** Initialization or configuration is plausible but not guaranteed.

## Evidence

This contract derives from static inspection of the supplied representation, independently of prior wording and reviewer conclusions.

Established evidence includes explicit access widths, the low-thirty-bit condition, eighteen input-derived halfword stores, three separately represented clearing-global observations, five repeated-clear assignments, separately timed state and selector observations, distinct low-address-word reads, wide-result splitting, and unconditional terminal repetition.

Dependency implementations, runtime traces, executable validation, and target-level memory and ABI evidence were unavailable. No runtime tests have been performed.
