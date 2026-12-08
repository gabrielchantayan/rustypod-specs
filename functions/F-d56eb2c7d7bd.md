<!-- Trusted provenance: F-d56eb2c7d7bd; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d56eb2c7d7bd

## Purpose

F-d56eb2c7d7bd performs an ordered sequence of dependency calls, calculated byte and 32-bit word accesses, stack-state publication, and retained-value transformations. The displayed path ends in unconditional repetition, not a normal return.

No application-level purpose is established. Repeated offsets and scaled addresses suggest structured state, but do not establish initialization, decoding, allocation, cleanup, or device-control semantics.

This contract describes established static relationships in the supplied representation. Its correspondence to executable behavior is conditional because that representation reports unreliable control-flow recovery and removed regions. No runtime tests have been performed.

## Interface

### Inputs and outputs

The displayed interface declares no parameters or return value. It nevertheless consumes:

- An incoming 32-bit general-purpose value.
- An incoming preserved-register payload used in an early word store.
- An incoming link-register value used to calculate the first indirect call destination.
- Values observed at stack byte offsets 224 and 416 during execution.
- Scalar dependency results, paired 32-bit result components, and a secondary-register result whose production contract is unresolved.
- Bytes and words read from calculated addresses and absolute storage.

The stack values are **not guaranteed to retain their entry contents**. Their explicit reads occur after many unresolved calls. Offset 224 is captured earlier and retained across further calls before its payload is written; offset 416 is read later, at its consuming byte-write expression.

Stack offset 96 is explicitly assigned a word before its address is passed to dependencies. No explicit read of its original contents is shown.

Outputs are memory effects and dependency interactions. No normal return or returned status is visible.

### Widths and arithmetic

Byte accesses are eight bits; word accesses and address calculations are represented as 32 bits. Byte stores retain only the low eight payload bits. Unsigned right shifts introduce zeros.

For the formulas below, multiplication, addition, and left shifting use a **conditional 32-bit machine model**, retaining the low 32 bits. This makes wrapping explicit without asserting independently verified instruction semantics. Signed intermediate expressions in the representation do not justify portable signed-overflow assumptions.

Results represented as 64 bits are described by low and high 32-bit components. This does not establish a physical 64-bit return convention.

A **selected-byte write through a base** means: read an unsigned byte at that base plus 1, then write a byte at absolute address equal to the observed byte plus 17. Its destination is therefore 17 through 272 inclusive. Each occurrence performs a fresh selector read unless retention is expressly stated.

### Preconditions and failure surface

Progress requires executable reached call targets, compatible calling conventions, and accessible memory for every reached access. Platform alignment and mapping requirements must also be satisfied.

No visible validation establishes those conditions. Zero and low addresses are not rejected. A fault or nonreturning dependency may interrupt execution after partial effects; no local recovery or rollback is shown.

## Behavior

### Sequencing guarantees

The contract preserves explicit read/write order and dependencies separating effects. It does not treat repeated stores as redundant: intervening calls may observe or modify memory.

Likewise, retained words are not replaced by later reloads, and repeated selector reads are not combined. Distinct calculated addresses may alias after wrapping. Where two operand reads occur within one expression without an explicit sequencing relationship, their relative order is not independently established.

### Entry-derived publication and the early seed

The first call destination is calculated from the incoming link-register value by adding 4,094. Further unresolved calls precede the first word store.

An early scalar result selects a destination at four times that result plus 20; the incoming preserved-register payload is stored there. Its fourfold value is then passed to a dependency.

A later scalar result produces a fourfold payload, stored at sixteen times that result plus 20. The low byte of this payload is retained for an ensuing byte store.

The incoming general-purpose value has two independent derivatives:

- Its unsigned value shifted right by four, passed to a dependency and later stored as a word.
- Its wrapped product with 1,048,576, forming an entry-derived byte-write base.

A subsequent dependency produces the **early seed**. Its wrapped fourfold value receives the shifted incoming value at offset 20 and is passed onward.

The **early retained quantity** is exactly the wrapped fourfold early seed, with its top bit cleared, then shifted right by three:

\[
\frac{(4\times\text{early seed}\bmod 2^{32})\mathbin{\&}0x7fffffff}{8}
\]

Here the division denotes an unsigned right shift. Masking occurs after the wrapped multiplication, not before it. This quantity later controls stack-offset-96 publication, record addressing, and selector-read bases.

Another dependency result provides a separate index. Its fourfold base plus 17 receives the low byte of eight times the early seed. Next, eight times the early seed plus 13 receives the retained low byte of the earlier fourfold payload.

After intervening calls:

- The separate index, masked to 30 bits and shifted right by 20, selects a different base whose offset-17 byte receives the same eightfold-seed payload.
- Eight times the early seed plus 13 receives the low byte of the early retained quantity.

The fourfold index and masked-and-shifted index are distinct address calculations.

### Seed-scale progression

The operation progresses through wrapped early-seed scales of 16, 32, 64, and 128. At each scale:

1. A byte containing the low eight bits of the scaled seed is written at the entry-derived base plus 1.
2. A word containing four times a new scalar result is written at the scaled-seed base plus 52.
3. Dependency calls intervene.
4. Another byte publication occurs, followed by replacement of that offset-52 word with a represented result’s high component.
5. Four times its low component is passed onward.

For scales 16, 32, and 64, the second byte publication uses the entry-derived base plus 1. At scale 128 it instead writes absolute byte address 1.

One intervening call receives the early seed masked to 28 bits and shifted right by 26, a value from zero through three.

### Publication, clearing, and conditional retention

A new destination index receives the earlier separate index’s fourfold value at sixteen times the new index plus 20. Calls intervene before that same word destination is explicitly cleared.

Another scalar result establishes a fourfold base:

- Offset 36 receives that base itself.
- Offset 20 receives 32 times the preceding destination index.

After further calls, corresponding stores use a different base: the scalar result masked to 30 bits and shifted right by 20.

A represented 64-bit result then controls one retained argument. If its low 30 bits are nonzero, the retained fourfold base is replaced by zero; otherwise it remains unchanged. Its selected value is later shifted right by five for a call argument. The high result component is independently passed to a dependency.

A selected-byte write through 2,097,152 times the early retained quantity publishes the low byte of the masked-and-shifted base. Later calls separate repeated selected-byte zero writes through that same calculated base.

### Stack publication and record reads

The early retained quantity is stored at stack offset 96 before another dependency sequence.

Its low 11 bits, shifted left by 16, select a record base. Following further calls and a selector-based zero write, the explicit record word reads occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

No dependency call separates these three displayed reads. They are nevertheless separate accesses, not an atomic snapshot.

The offset-0 word, multiplied by 1,024, supplies a selector-read base. Selected-byte writes through it publish first the low byte of the retained offset-8 word and, after calls, the low byte of that word shifted right by 22.

The offset-16 word is shifted right by five and retained for later scaled arguments.

A separate scalar-derived value, first multiplied by 16 and then shifted left by 21, is shifted right by 27 to produce a small quantity. A byte result multiplied by four is written at that quantity plus 3. A selected-byte write through the offset-0-derived base then publishes the small quantity itself. Twice that quantity becomes another selector-read base used for subsequent zero writes.

The retained offset-16 derivative supplies repeated arguments at successive wrapped scales, including three equal arguments followed later by three equal arguments plus a fourth differently scaled argument.

### Stack payload observations and low-address state

After these calls, the operation explicitly captures the word then present at stack offset 224. It performs another selected-byte zero write and several dependencies before consuming that retained word.

It subsequently reads absolute byte address 1 and retains the observed selector. At that selector plus 17, it writes the low byte of the captured offset-224 word shifted right by 27.

After more calls, a later byte-write expression consumes the value then present at stack offset 416, truncating it to one byte. Its destination uses a fresh read of absolute byte address 1. Neither this selector nor this stack payload is guaranteed equal to an earlier observation. The relative evaluation order of these two operands is not independently established.

The retained first selector is used in later call arguments and to derive a base by multiplication by 32. A different retained scaled value, masked to 22 bits and multiplied by 32, supplies a selector-read base for repeated zero writes.

A byte observed through that latter base is retained, then used in word stores:

- At four times a dependency result plus the first-selector-derived base, the payload is the retained byte.
- At four times the retained byte plus 20, the payload is the first-selector-derived base.
- A later dependency-selected fourfold destination plus 20 receives the retained byte.

### Calculated word reads and offset propagation

A subsequent dependency result introduces an alias-sensitive store/read pair:

- First, store four times the result at sixteen times the result plus 20.
- Then, without an intervening call, read the word at four times the result plus 20 and retain it.

These addresses are not generally equal. If they alias, the read observes the preceding write subject to the actual memory model.

After calls receiving three zeros and further dependencies, the retained read supplies a word payload formed by shifting it right by 22 and then left by two. This payload is stored at a new dependency-selected fourfold destination plus 20. It is not derived from a fresh read.

Further calls publish a new fourfold result at its sixteenfold destination plus 20, and later publish that retained fourfold value at another fourfold destination plus 20.

A retained byte then selects a base by multiplication by 2,097,152. The operation clears its offset-36 word and subsequently reads its offset-116 word. The loaded word becomes another retained base. Calls intervene before that base’s offset-36 word is cleared; its offset-116 word is then read as an argument to a dependency.

Additional paired-result and scalar-result processing publishes a retained left-shifted value at fourfold destinations plus 20. Selected-byte writes through the loaded base publish low-byte and masked high-part derivatives, with intervening calls.

### Stack-address escape and the mapped dependency

Later selected-byte operations publish scaled scalar values, masked derivatives, and zeros through additional calculated bases.

The address of stack offset 96 is passed first with two zero arguments, and later with two equal scaled arguments. The representation establishes address escape, not a borrowing-only or preservation guarantee.

More scalar results drive paired publications: a value is stored at its sixteenfold destination plus 20, then retained for a later store at another fourfold destination plus 20.

A masked scalar result yields a four-bit quantity. After scaling and shifting, F-de87e5a99b91 is called with three equal arguments, each eight times that quantity. The possible arguments are 0 through 120 in increments of eight.

Subsequent paired-result processing stores the low component at this same small derived base plus 116. Eight times the high component is passed onward with repeated arguments. The retained low component is later stored at four times another dependency result plus 116.

Further masked derivatives supply offset-20 word publications and selector-read bases.

### Global capture and distinct late word captures

The operation reads global storage at absolute address 60 and consumes a 32-bit value from it. The full storage access width is unresolved. The consumed word is stored at four times a retained paired-result low component shifted right by seven, plus 20. Calls intervene before that same destination receives the same retained word again; no second global read is shown.

The late processing then retains two distinct calculated words.

**First late capture.** For a new scalar result, four times that result is stored at sixteen times the result plus 20. Immediately afterward, the word at four times the result plus 20 is captured as the **first late word**, before the first late helper sequence.

That helper sequence receives the sixteenfold base, fourfold base, a wrapped left-shift-by-26 derivative, and the repeated fourfold base. After further calls, the original sixteenfold destination again receives the original fourfold payload.

**Second late capture.** A later scalar result independently supplies another store/read pair: store its fourfold value at its sixteenfold destination plus 20, then capture the word at its fourfold destination plus 20. This is the **second late word**.

After another helper sequence and further calls, the second late word shifted right by eight is stored back to its original read address. Changes made by dependencies to that address do not replace the retained payload.

### Consumers of the first late word

The first late word remains distinct from the second and supplies:

- Its unsigned shift right by 16 as an argument to several later calls.
- Eight times its unsigned shift right by eight as a calculated base.
- Subsequent derivatives equivalent to its original value shifted right by 24, 23, and 31.

Interleaved scalar-result publications continue at sixteenfold and fourfold destinations plus 20. Some destinations receive repeated stores after calls.

The base equal to eight times the first late word shifted right by eight first receives, at offset 20, a retained fourfold dependency result. Later, after additional calls and another scalar publication, that same base’s offset-20 word receives the base itself.

The original first late word shifted right by 24 is retained and later stored at a dependency-selected fourfold destination plus 20. Its shift right by 23 is passed to another dependency. Its shift right by 31 eventually selects absolute byte address 28 or 29 for a scaled byte payload.

### Secondary-register publication and terminal state

After another unresolved call sequence, a secondary-register result constructs both a large destination and payload:

- Destination: the wrapped result multiplied by 67,108,864, plus 20.
- Payload: the wrapped result multiplied by 16,777,216.

The payload is passed to a dependency and later stored at another dependency-selected fourfold destination plus 20. Its producer and preservation rules remain unresolved; these explicit consumers do not establish them.

Further word publications and dependencies precede a selector-read base formed from a retained fourfold result, with its top bit cleared and then shifted right by seven. Selected-byte writes through this base publish a scaled scalar result, its masked-and-shifted derivative, and repeated zeros.

A later scalar result supplies a fourfold value used for another selector-read base after multiplication by 1,024. Before repetition, a fresh scalar result masked to 30 bits and shifted right by 25 produces an initial loop quantity from zero through 31.

The terminal loop repeatedly:

- Calls a dependency with retained state and the loop quantity shifted right by eight.
- Executes further calls.
- Freshly reads the terminal selector and writes zero at its selected destination plus 17.
- Passes four times another scalar result onward.
- Executes further calls and replaces retained state with a new result multiplied by four, while replacing the loop quantity with that result shifted left by 26.

The first right-shift-by-eight argument is necessarily zero. Later iterations may supply nonzero values. No exit condition or normal return is visible.

## Side effects

Direct effects include byte stores, 32-bit word stores, stack-offset-96 publication, and disclosure of that stack address to dependencies.

No allocation, release, ownership transfer, or lifetime extension is established. Dependency-returned words are not established to denote owned memory. Passing a stack address does not prove that a dependency neither retains it nor modifies other accessible storage.

Unknown callees may alter globals and memory between explicit operations. The contract therefore does not guarantee preservation of stack payloads, selectors, records, or global state across calls.

No status code, diagnostic, rollback, or local error recovery is shown. Atomicity, synchronization, cross-thread visibility, reentrancy, and thread safety are unresolved.

## Dependencies

**F-de87e5a99b91**

- One explicitly identified direct dependency on the displayed path.
- Receives three equal arguments derived from a four-bit quantity.
- No scalar return value is explicitly consumed at that call.
- Side effects, ownership behavior, and return guarantees are unavailable.

**Unresolved dependencies — documented_only**

Most calls use calculated destinations. One additional fixed-target dependency has no supplied opaque ID.

Observed roles include producing scalar or paired results, consuming scaled arguments, receiving retained values, and receiving a stack address. These observations do not establish purity, register preservation, memory ownership, or equivalence between separate calls.

## Acceptance examples

These are conditional static criteria, not executed tests. Relevant calls must return and accesses must be permitted.

1. **Early retained derivation.** An early seed of 0x60000008 has wrapped fourfold value 0x80000020. Clearing its top bit and shifting right by three produces 4. Stack offset 96 receives 4, and the record base is 262,144.

2. **Selector rereading.** Selector observations of 2 and 9 produce destinations 19 and 26. An intervening call permits the observations to differ.

3. **Stack observation timing.** If offset 224 contains 0xF8000000 when captured, its later payload is 31. A subsequent change to that slot does not replace the retained value. Offset 416 instead supplies the value present at its later read.

4. **Store/read aliasing.** For a scalar result of zero, the sixteenfold and fourfold destinations plus 20 coincide. The immediate read follows the store and observes the written zero under ordinary accessible-memory semantics. For a result of one, the store is at 36 and the read at 24.

5. **Retained calculated payload.** A word captured by the earlier calculated read as 0xFFC00000 supplies 0x00000FFC after shifting right by 22 and then left by two, regardless of subsequent changes to its source address.

6. **Distinct late captures.** First and second late words of 0x12345678 and 0xABCDEF01 respectively yield an argument of 0x1234 from the first and a write-back payload of 0x00ABCDEF from the second. Their consumers must not be interchanged.

7. **Secondary-register effect.** A secondary result of 3 produces destination 0x0C000014 and payload 0x03000000 under the conditional 32-bit model.

8. **Conditional mask and termination.** A paired result whose low word is 0x40000000 does not trigger the low-30-bit nonzero branch. If execution reaches the terminal repetition and all operations continue completing, no normal return follows.

## Uncertainties

The following remain **documented_only**:

- Executable control flow outside or inconsistent with the recovered representation.
- Public ABI, entry requirements, and instruction semantics for signed intermediates.
- Dependency identities, preservation rules, side effects, and return behavior.
- Production of the secondary-register result.
- Physical meaning of represented paired results.
- Endianness, alignment, mapped-memory behavior, and synchronization.
- Full access width of global storage consumed at address 60.
- Retention and ownership rules for escaped addresses.
- Application meanings of offsets, masks, scales, and low-address accesses.

## Evidence

Established static evidence includes explicit access widths, calculated store/read pairs, retained-value consumers, call-separated publications, stack-read timing, the exact early retained derivation, secondary-register-driven stores, one mapped direct dependency, and unconditional terminal repetition.

The supplied representation also reports invalid instruction data, removed control-flow regions, and overlapping global descriptions. These limit executable-level conclusions without negating the displayed access relationships.

Structured-state intent is inference only. No implementation access, instruction-level validation, runtime execution, or tests have been performed. No provenance hash is asserted.
