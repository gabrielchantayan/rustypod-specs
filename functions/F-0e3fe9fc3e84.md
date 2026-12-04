<!-- Trusted provenance: F-0e3fe9fc3e84; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-0e3fe9fc3e84

## Purpose

F-0e3fe9fc3e84 performs an ordered sequence of indirect dependency calls, computed-address memory accesses, and global assignments, followed by repetition with no represented normal exit.

**Established static evidence:** the supplied representation exposes byte, halfword, and word writes; separate reads of mutable globals; address calculations using input and dependency-produced bits; and a terminal loop. It exposes no return value, success indication, or recoverable-error protocol.

**Inferred intent:** portions resemble initialization, clearing, or control-state programming. These similarities do not establish a device interface, reset operation, application-level purpose, or ordinary buffer-processing contract.

This specification describes the represented behavior, not verified execution. In particular, repeated accesses and captured values remain significant even when ordinary-memory assumptions would make them appear redundant.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit reference in the visible body. |
| Second | Opaque 32-bit value | No explicit reference in the visible body. |
| Third | Pointer to 16-bit storage, converted to 32-bit address quantities | Supplies numerical address bits for dependency arguments, computed destinations, and halfword payloads. |
| Fourth | Opaque 16-bit value | Supplies payloads in an eighteen-store halfword region. |

The third input is not established as an array. No length, capacity, terminator, or traversal of its contents is represented. Its numerical address is transformed; a valid object at that address alone does not satisfy the routine’s memory requirements.

The apparent non-use of the first two arguments does not establish independence from their incoming machine state. The complete calling convention is unresolved.

### Implicit inputs

Execution also depends on:

- Incoming control-link state used to construct the initial call destination.
- An incoming 8-bit machine-state payload used in early byte writes.
- Ordinary dependency results, including quantities represented as 64 bits.
- Additional call-produced machine state consumed as addresses or arithmetic inputs.
- Mutable globals and memory at computed addresses.

The four explicit arguments therefore do not define a complete standalone execution interface.

### Output, ownership, and preconditions

No explicit return value is represented. If the terminal loop is reached and all subsequent operations complete normally, execution continues indefinitely.

No ownership transfer, allocation obligation, or release obligation is established for an explicit argument. Dependencies may nevertheless retain references, allocate, or release storage; their contracts are unknown.

For a reached execution prefix to complete, its indirect destinations must be executable, its memory destinations must support the required access widths, and alignment and machine-state requirements must be satisfied. These requirements include transformed addresses, numerical address zero, and numerical address one.

There is no represented argument validation, null guard, bounds check, or rollback protocol.

## Behavior

### Widths, arithmetic, and state labels

Direct accesses have widths of 8, 16, or 32 bits. Addresses and most arithmetic quantities are represented using 32 bits. Wide dependency results are split into low and high 32-bit portions; both portions are consumed.

Address multiplication acts on numerical address bits, not on an element index. A multiplication by 256 is not an offset of 256 bytes. Store payloads are truncated to the destination width.

Signed shifts, signed overflow, and integer-to-pointer conversions are not given portable semantics by the supplied material. Numerical examples involving these operations are conditional on 32-bit machine-bit-vector interpretation. Unsigned masks, logical right shifts, and explicit access widths are more directly established.

The following specification labels distinguish global roles without asserting independent storage:

| Label | Role |
|---|---|
| Branch word | Captured before the branch-associated byte store. |
| Clearing word | Read three times before the initial global-derived halfword clearing. |
| Repeated-clear global | Assigned zero repeatedly throughout the body. |
| Shared global | Explicitly assigned zero twice, with significant intervening and subsequent reads. |
| Direct-selector global | Read directly to determine byte-write destinations. |
| Fixed word | Read independently for two call argument lists and a later word-store payload. |
| Late-result global | Receives a right-shifted unsigned dependency result. |

Global declarations are incomplete. Except where an access is explicitly typed, global storage widths and overlaps remain unresolved. A label denotes an access role, not a guarantee against aliasing.

### Entry and early dependency activity

The initial indirect-call destination depends on incoming control-link state. Later destinations are repeatedly constructed from code-associated values and fixed displacements.

Long call sequences consume results transformed by left shifts. Common relationships include a result shifted left by two bits, two identical arguments shifted left by fourteen bits, and a result paired with its two-bit-shifted form.

Several early byte stores use the incoming 8-bit machine-state payload. Their destinations predominantly derive from dependency results shifted left by three bits; one uses a twenty-three-bit shift. The payload is not established as zero or as a value derived from an explicit argument.

Every reached call is a dependency boundary with unresolved effects. Calls must not be treated as pure, merged because their argument patterns resemble one another, or assumed to preserve globals.

### Masked conditional region

The relevant order is:

1. Obtain the unsigned 32-bit controlling dependency result.
2. Read and retain the branch word.
3. Write the incoming byte payload to the result-derived destination, using the controlling result shifted left by three bits.
4. Test whether the controlling result’s low thirty bits are zero.

The branch-word read is therefore **before the byte store**, not merely before the decision. The store may alias the branch word. The taken branch later supplies the retained pre-store word, shifted left by two bits, to a dependency after intervening calls. Neither an aliased store nor dependency mutation changes which captured value supplies that argument.

The condition ignores the controlling result’s high two bits. A taken branch performs an additional call chain; both alternatives continue into the common body. Neither alternative directly returns or reports failure.

### Third-input halfword region

Let **P** denote the retained 32-bit address bits of the third argument and **V** the fourth argument’s 16-bit value. Before the stores, dependency arguments include address-bit combinations corresponding to twice P and sixty-four times P, then twice P supplied twice.

The uninterrupted eighteen-store region has this order:

| Portion | Ordered 16-bit writes |
|---|---|
| Opening | V at 2P; then the low 16 bits of P shifted left by fifteen at P. |
| First pair | V at 128P; then that fifteen-bit-shift-derived payload at 64P. |
| Next three pairs | V at 128P; then the low 16 bits of P shifted left by seven at 64P. |
| Final four pairs | Zero at 128P; then the same seven-bit-shift-derived payload at 64P. |

No pointed-to input data is read in this region. Under bit-vector interpretation, the fifteen-bit-shift-derived halfword is zero for even P and 0x8000 for odd P.

The eighteen writes remain separate events even if destinations alias or repeated payloads agree.

### Three-read clearing sequence

Immediately after that region, the clearing word is read **three separate times before the first clearing store**:

- The first observation is retained for the later large-scale destinations.
- The second observation supplies the destination scaled by 32.
- The third observation supplies the destination scaled by 64.

The first store writes a 16-bit zero at 64 times the third observation. The second writes a 16-bit zero at 32 times the second observation. Two subsequent pairs write zero at 1,048,576 times the first observation and then 524,288 times that same first observation.

Thus this region contains three reads followed by six halfword stores. It is not one captured global value supplying every destination. No dependency call separates the three reads, but equality of their observations is not established for storage whose reads may be externally observable or changing.

The repeated-clear global is then assigned zero. Further zero assignments to that role occur later, separated by calls and other accesses.

### Intermediate halfword programming and zero-address writes

Subsequent regions combine dependency calls with halfword writes. Destinations include:

- Twice a dependency-derived address.
- An address plus an extraction of its low twenty-four bits, shifted right by fourteen.
- An address multiplied by 256, with or without an added dependency result.
- Scaled and shifted forms of high 32-bit portions of wide dependency results.

Payloads include zero, truncated shifted addresses, dependency results, and values retained from earlier regions. Repeated stores to one destination may have different payloads. These relationships establish neither contiguous records nor conventional object bounds.

One later region explicitly sets arithmetic state to zero before intervening calls. Twelve halfword stores subsequently have represented destinations and payloads that all reduce to zero. They are twelve separate 16-bit zero writes to numerical address zero, not conditional clearing guarded against null.

Further halfword clearing uses returned pointers and additional call-produced machine state. Its addresses must not be equated with the earlier zero-address sequence merely because its payloads are also zero.

### Shared-global lifetime and fresh observations

The shared global is distinct as an access role from the repeatedly cleared global.

Its **first zero assignment** occurs after a call-produced halfword-clearing region and before the selector-heavy region. The assigned expression reduces to zero from explicitly zero arithmetic state.

Much later, a word store based on the high half of a wide dependency result occurs, and the shared global is then freshly read. That observation is captured **before subsequent calls**. After those calls, its value shifted left by five supplies a 32-bit store at a dependency-derived base plus 0x14. The payload is the captured observation, not a fresh read and not the earlier assigned zero.

The **second zero assignment** follows later record-related byte programming. Dependency calls then occur, followed by a computed 32-bit zero store. Only after that store is the shared global read again. This fresh unsigned 32-bit observation supplies:

- A low-byte payload for a direct-global-selected byte write.
- A dependency argument shifted left by two.
- A later dependency argument shifted right by six.
- A later selected byte payload obtained by shifting right by twenty-two, then truncating to eight bits.

Dependencies occur between the assignment and this observation, and between uses of the captured value. Substituting the assigned zero is not justified.

A still later **fresh read** of the shared global occurs after a computed word read and a word store. This newest observation, multiplied by 33,554,432, supplies a retained destination base. After intervening calls, a 32-bit payload is written at that retained base plus 0x14.

These observations have separate lifetimes. They cannot be collapsed into one global snapshot.

### Computed-byte selectors and direct-global selectors

A common selector pattern reads an unsigned byte from a computed address, then writes an 8-bit payload at the byte’s numerical value plus 0x11. Such destinations range from 0x11 through 0x110 inclusive.

Payloads include truncated scaled dependency results, low bytes of 32-bit reads, zero, and shifted portions of retained unsigned words. A later selector read may observe a different value after calls or aliased writes; equal source-address expressions do not guarantee equal destinations.

The direct-selector global has three separately represented observations that must be distinguished from computed-byte selectors:

| Observation | Timing and retained use |
|---|---|
| Earlier selector-heavy observation | Read after a dependency result and before a zero byte write at the observed value plus 0x11. Its converted value is retained for later dependency arguments and subsequent computed selector-address arithmetic. |
| Observation after the second shared-global clearing sequence | Freshly read after intervening calls, the later shared-global capture, and another wide dependency result. It selects the destination for the captured shared value’s low-byte write. |
| Subsequent reread | Occurs after further dependency calls. It selects the destination for the captured shared value shifted right by twenty-two, and its address bits are retained across further calls. |

The third observation later supplies the address of a **32-bit read at sixty-four times that retained selector value**. The resulting word is stored at four times its own numerical value plus 0x14. The still later shared-global observation described above then supplies another destination for that retained word payload.

The direct-selector global’s declaration width is not supplied. Its reads therefore do not independently establish the 0–255 range applicable to explicitly byte-loaded selectors. The read selecting the low-byte payload and the subsequent reread selecting the shifted payload must not be merged.

### Word fields, retained bases, and fixed-word observations

The body contains numerous 32-bit stores at computed bases plus 0x14, word reads at base-relative offsets including 0x04, and byte writes at offsets including 0x01, 0x11, and 0x1c.

Record-like regions read words at a computed base and four bytes later. The first word influences further selector addresses; the second supplies byte payloads and shifted arguments. An address twelve bytes beyond the base is passed to dependencies. These accesses establish relative layout requirements, not a complete record definition, object size, ownership model, or array stride.

At one retained base, a byte write at offset 0x11 stores 8. After dependency calls, a separate write at the same offset stores 5.

The fixed word is observed independently at three meaningful points:

- After the write of 8, a fresh fixed-word read supplies the middle argument of a call whose first and third arguments are the same retained scaled-word value.
- After intervening calls and the write of 5, another fresh fixed-word read supplies an argument alongside a dependency result shifted left by two.
- Much later, after additional calls and memory effects, a third fresh fixed-word read supplies a 32-bit store at eight times a newly obtained unsigned dependency result plus 0x14.

These are not one retained fixed-word observation. In particular, the second call need not receive the same word as the first.

Following the third fixed-word use, the dependency result’s low thirty bits are extracted and shifted right by twenty. After more calls, a separate **computed-address 32-bit read** occurs at that extraction plus 0x44. Its value supplies another word store at a new dependency-derived base plus 0x14. This is distinct from reading the fixed word, even if addresses happen to coincide.

### Late state and terminal repetition

A late unsigned 32-bit dependency result is shifted right by eighteen and assigned to the late-result global. The assigned value is at most 0x3fff. Subsequent calls may mutate that global; no preserved final value is established.

Before the terminal loop, additional computed word programming occurs. The routine then obtains a result shifted left by two, reads an unsigned selector byte from numerical address one, and writes the shifted result’s low byte at the selector plus 0x11. The shifted result is retained.

Each loop pass includes calls, a fresh selector-byte read from address one, a selected byte write, further calls, and acquisition of another two-bit-left-shifted result.

The first pass’s selected payload is the initially retained shifted result, logically shifted right by twenty-two and truncated to eight bits. At the end of the pass, that payload state is explicitly set to zero. The identified selected write therefore stores zero on later passes, although new dependency-derived results continue to supply call arguments.

The selector is reread on every pass. No stable selector, stable selected destination, delay, completion condition, or normal return is represented.

## Side effects

Direct effects include indirect calls, global reads and assignments, computed byte and word reads, and 8-, 16-, and 32-bit writes. Separate reads remain distinct observations; captured values remain associated with their original observations across dependency boundaries.

Aliasing can connect input-derived destinations, global storage, selector bytes, and apparent record fields. The contract does not assume these regions are disjoint.

Atomicity, reentrancy, thread safety, idempotence, and rollback are not established. If a dependency does not return or an access faults, earlier effects remain part of the execution prefix. Recovery and nonlocal-exit behavior are unknown.

No explicit allocation or release operation is identifiable in the visible body. This does not constrain dependency-mediated ownership effects.

## Dependencies

The supplied dependency map provides only the opaque identity F-0e3fe9fc3e84. It provides no opaque identities or contracts for the indirect callees. Their identities remain **documented_only** rather than receiving invented function IDs.

Dependency interfaces include calls with zero through four shown arguments, 32-bit and represented 64-bit results, and additional call-produced state. Distinct call sites do not prove distinct functions.

No dependency is assumed to preserve globals, pointed-to storage, selector bytes, ownership, or execution continuity. A call may mutate a global between its explicit zero assignment and a later fresh read. Such mutation must not, conversely, replace values already captured for later use.

## Acceptance examples

These are conditional static criteria, not executed tests. They require the indicated prefix to be reached and all relevant accesses and calls to complete.

| Condition | Required relationship |
|---|---|
| The branch-controlling result is 0, 0x40000000, 0x80000000, or 0xc0000000 | The low-thirty-bit-zero branch is taken. |
| The branch-associated byte store aliases the branch word | The taken branch still uses the word captured before that store, across intervening calls. |
| The three clearing-word reads observe 1, 2, and 3, respectively | The first two zero-store destinations are 192 and 64; the later repeated pair uses 0x100000 and 0x80000. |
| P is 0x1000 and V is 0x1234 | The eighteen-store region starts with 0x1234 at 0x2000, then zero at 0x1000; its repeated scaled destinations are 0x80000 and 0x40000. |
| P is odd | The fifteen-bit-shift-derived halfword is 0x8000 under bit-vector interpretation. |
| A dependency changes the shared global after either explicit zero assignment | A later fresh read may observe the changed value; the earlier assigned zero is not substituted. |
| The earlier shared-global capture observes 3 | Its later five-bit-shifted word-store payload is 96, even if intervening calls change the global. |
| A computed selector-byte read yields 0xff | Its associated byte write targets 0x110. |
| The two later direct-selector observations differ | The low-byte and shifted-byte writes use their respective observations; the subsequent word-read address uses the retained later observation multiplied by 64. |
| The first two fixed-word reads observe different words | Their respective call argument lists receive those distinct observations. |
| The late unsigned result is 0xffffffff | The late-result global receives 0x3fff. |
| The explicit zero-address region completes | Twelve separate halfword zero writes to address zero occur. |
| The terminal loop continues normally | No normal return occurs; after the first pass, the identified selected payload write stores zero. |

Final memory contents alone cannot establish acceptance where read timing, repeated writes, or dependency boundaries are observable.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and actual reachability.
- Complete calling convention and implicit entry-state requirements.
- Indirect dependency identities, effects, termination, and ownership contracts.
- Accuracy of represented control flow and additional call-produced state.
- Signed-overflow, shift, pointer-conversion, alignment, and endianness semantics.
- Global declaration widths, storage overlap, and aliasing.
- Whether computed addresses designate ordinary memory, special storage, or invalid locations.
- Complete layouts and object boundaries.
- Fault handling, asynchronous interruption, and nonlocal exits.
- Whether the represented terminal loop is reachable in the execution environment.

Annotations about omitted regions or overlapping globals do not independently establish that omitted behavior is irrelevant or that global roles occupy separate storage.

## Evidence

This contract is based solely on static inspection of the supplied representation, independently of the prior draft’s conclusions.

Established evidence includes the branch-word capture before the alias-capable byte store; the three ordered clearing-word reads; the eighteen input-derived halfword stores; the shared global’s two zero assignments and distinct later observations; three direct-selector-global observations with captured-value reuse; three fixed-word observations distinct from the computed displacement-0x44 read; and the terminal loop’s payload-state transition.

Initialization or control-programming intent remains inference. No dependency inspection, runtime tests, memory trace, or execution validation has been performed.
