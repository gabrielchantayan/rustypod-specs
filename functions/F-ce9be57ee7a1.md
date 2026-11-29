<!-- Trusted provenance: F-ce9be57ee7a1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce9be57ee7a1

## Purpose

F-ce9be57ee7a1 coordinates a seven-input operation involving an external context, a dependency-produced object, temporary storage, byte transfers, and publication through a caller-provided output slot.

Static evidence establishes conditional operations, access widths, dependency arguments, and local ordering. It does not establish a complete successful execution sequence. Control flow depends on unavailable global words, repeated observations of those words, and secondary machine results from F-870c4fcf7295.

“Acquisition,” “metadata,” “processing,” and “cleanup” below are inferred role descriptions. They do not establish application-level semantics, ownership transfer, resource release, or success.

This contract distinguishes established static behavior from inferred intent and unresolved behavior marked **documented_only**. No runtime tests have been performed.

## Interface

The function accepts seven positional inputs and returns an unsigned 32-bit word.

| Input | Representation | Established use |
|---|---|---|
| 1 | Unsigned 32-bit word | Retained and later introduced into working state associated with object acquisition and buffer handling. Its application-level meaning is unresolved. |
| 2 | Opaque 32-bit word | Retained and passed as argument 5 to F-126ecae58c5e. |
| 3 | Address of a writable four-byte slot | Compared with null; a publication state writes the current object address through it. |
| 4 | Unsigned 32-bit word | Retained and introduced into arithmetic working state during input capture. |
| 5 | Unsigned 32-bit word | Seeds arithmetic working state during input capture. |
| 6 | Eight-bit character value | Multiplied by −39 and narrowed to eight bits during input capture. Subsequent byte state can be written into the object. |
| 7 | Signed 32-bit value used as a context address | Retained, compared with zero, passed to dependencies, and used for accesses and address formation. |

Input 3 is not established as optional. Its null comparison does not prove that every reachable publication path has a nonnull slot. The context comparison likewise does not establish universal null-context safety.

The return value is the current 32-bit accumulator when the explicit return state executes. No success/error enumeration is established; zero is not established as success.

### Visible memory layouts

Offsets are in bytes. Addresses and stored pointer representations in this function are four bytes wide.

**Context**

| Offset | Caller operation |
|---|---|
| +8 | Four-byte integer read during descriptor-related arithmetic. |
| +16 | Address formation for a descriptor word and a processing argument. No direct caller dereference at this offset is shown. |

A dependency receiving context +16 may dereference it; its behavior is unknown.

**Dependency-produced object**

| Offset | Caller operation |
|---|---|
| +8 | Four-byte reads used in arithmetic and dependency arguments. |
| +12 | One-byte reads and writes. |
| +20 | Four-byte reads for a processing argument and a retained transfer destination base. |
| +24 | Four-byte reads used in arithmetic, including a temporary-storage request. |
| +256 | Four-byte zero write. |
| +260 | Four-byte write supplied by a global read after the +256 write. |
| +264 | Address formation for a processing argument. |
| +280 | Address formation for a processing argument. |

Address formation at +264 or +280 does not establish the size or type of the region beginning there.

A temporary descriptor comprises five consecutive four-byte words. On its construction path, its logical contents are:

1. A value read from an unavailable global word.
2. A retained working value.
3. Context address plus 16.
4. Another working value.
5. Zero.

### Preconditions and bounds

Each executed access requires an address valid for its width. Publication requires four writable bytes. Each byte transfer requires one readable source byte and one writable destination byte.

The representation establishes no complete buffer-length contract, alignment guarantee, address-overflow protection, or general bounds validation. Dependencies may impose additional preconditions. Validity on one conditional path does not imply validity on another.

## Behavior

### Dispatch observations and unmatched selection

Initialization clears extensive temporary state and reads global words that seed dispatch and arithmetic. These observations are not evidence that the globals are constants.

At each dispatch entry, the function captures retained working values, including the current metadata output word, buffer-related state, and arithmetic state. It then reads a global multiplier word and a separate global arithmetic word. Both are snapshots for that dispatch visit.

The dispatch-offset global is observed independently for two different purposes:

- **Range decision:** The first read is added to the retained dispatch state using unsigned 32-bit arithmetic. A sum greater than 41 enters the shared path directly.
- **Case selection:** Only when the first sum is within 0–41 does the function perform an additional read of the arithmetic global, interpret that observation as signed 32-bit, and arithmetically shift it right by 27. It then reads the dispatch-offset global again. The second unsigned sum, not the first, selects among explicit cases 0–41.

The arithmetic read between these two dispatch-offset reads is distinct from the arithmetic-global snapshot captured at dispatch entry. Its shifted result participates in several states, including acquisition-result arithmetic. Neither observation may be substituted for the other.

The two offset observations are not established to agree. Consequently:

- A first sum greater than 41 enters the shared path without performing the intermediate arithmetic read or the second offset read.
- A first sum within 0–41 followed by a second sum within 0–41 selects the case identified by the second sum.
- A first sum within 0–41 followed by a second sum greater than 41 matches no explicit case. It does **not** enter the shared path on that visit.

For the unmatched-selection case, execution reaches the common tail. That tail XORs the unchanged retained dispatch state with the arithmetic-global value captured at dispatch entry, copies the captured metadata output into a working scalar, and redispatches. It uses neither the first range-check sum nor the shifted intermediate arithmetic observation as the XOR operand.

Explicit case 38 also enters the shared path. Thus shared-path entry and unmatched case selection are different behaviors.

Explicit case 3 returns the current accumulator. Its selection is still preceded by the dispatch-entry observations, first range check, intermediate arithmetic read, and second offset read.

Some other cases reach the common tail after replacing its working operands. The unmatched-selection description above applies specifically when no case matches.

### Arithmetic interpretation

Unsigned 32-bit operations wrap modulo \(2^{32}\). Byte assignments retain the low eight bits. Signed 32-bit operations, character conversions, arithmetic right shifts, and logical right shifts also occur.

For the intermediate dispatch arithmetic observation, an arithmetic right shift by 27 preserves the sign. Its signed result ranges from −16 through 15. When retained in unsigned working state, a negative result has its corresponding 32-bit bit pattern.

A complete portable interpretation of signed overflow and character signedness is not established. The contract does not replace width-sensitive expressions with unbounded mathematical arithmetic.

Every visible F-870c4fcf7295 call has two arguments, with 2,147,483,647 as the second. Secondary machine results from these calls influence arithmetic and dispatch. Their meaning and calling convention remain unresolved.

### Input capture and null comparisons

An input-capture state retains the context, inputs 1 and 2, and the caller’s output-slot address. It derives initial byte state from input 6 and introduces inputs 4 and 5 into arithmetic working state.

Another state clears the internal object-address slot and separately records whether the output-slot address and context address are nonzero. These booleans influence later dispatch.

Clearing the internal object slot is not initialization of the caller’s output slot. No unconditional caller-output clearing is established.

### Object acquisition, initialization, and publication

F-126ecae58c5e receives six arguments, in order:

1. A computed 32-bit value.
2. Another computed 32-bit value.
3. The address of the internal four-byte object-address slot.
4. The retained context address.
5. Input 2.
6. Zero.

The dependency may populate or alter the exposed object slot. Its ordinary result contributes to status and branch-selection arithmetic.

That arithmetic uses the arithmetic-global snapshot from dispatch entry and the shifted value derived from the separate pre-selection arithmetic read. In particular, a term combines the earlier snapshot with the shifted observation by XOR. Fresh global multiplier reads after the acquisition call also participate. The dependency is not assumed to preserve any of these globals.

Other conditional states:

- Write zero at object +256, then read a global word and write its value at object +260.
- Write byte state at object +12.
- Publish the current object address through input 3.
- Call F-e40599e38246 with the current object address, then clear the internal object-address slot.

These local orderings are established; their complete reachable ordering is not. Publication does not establish ownership transfer. The call to F-e40599e38246 does not prove deallocation or successful cleanup.

### Metadata outputs and shared-path behavior

F-b48496d78169 receives the retained context and the address of a four-byte output word initialized to zero at function entry. Its ordinary result contributes to status arithmetic.

Dispatch entry captures the current contents of this output word. On entry to the shared path, four F-870c4fcf7295 calls occur before that captured value is compared with zero. Global observations and working-state changes occur between the calls.

The comparison uses the dispatch-entry snapshot, not a fresh read of the exposed output word. Dependency-induced modification of that storage during the four calls does not change this comparison.

For a zero snapshot, the shared path constructs the descriptor. Stores occur in the order: word 1, word 5, word 2, word 3, word 4. The four-byte context +8 read follows these stores and contributes to further arithmetic. Additional F-870c4fcf7295 calls occur before redispatch.

A nonzero snapshot bypasses descriptor construction on that visit. Neither branch establishes application-level success or failure.

F-5b6d8972f588 receives the context, a computed value, zero, and the address of a separate four-byte output word initialized to zero at function entry. Immediately before the call, byte state is multiplied by 33, narrowed to eight bits, and written at object +12. Its ordinary result and output word contribute to later arithmetic.

Neither helper-output word is established as being reset before every call.

### Object probes and transfer-base capture

F-cfd9a93ecce5 and F-00a2c5647a4f each receive a globally scaled four-byte value read from object +8. Their character-sized results are transformed into branch-selection state. Their application-level meanings are unknown.

A separate state reads and scales object +24, then reads object +20. It retains the latter value as the byte-transfer destination base and retains temporary-storage-related working state as the source base.

Transfers use those captured bases. They do not reread object +20 for each byte. A later processing call, by contrast, receives a fresh object +20 observation.

### Temporary storage

A temporary-storage state scales the four-byte value at object +24 by a global word and passes the computed 32-bit quantity to F-d33f6d597e5d.

The returned word is retained as a possible buffer address. Allocation is inferred intent, not an established dependency contract.

The immediate selector is one exactly when the returned word is zero, and zero for every nonzero word. It is not a signed-positive test: 0x80000000 follows the nonzero case.

### Processing and retained multiplier

F-5f215faa3cb8 receives eleven arguments:

1. A globally scaled value read from object +8.
2. Object address plus 280.
3. A computed working value.
4. Context address plus 16.
5. Another computed working value.
6. The descriptor address.
7. A four-byte value read from object +20 for this call.
8. A further computed working value.
9. The byte read from object +12, multiplied by 73 and narrowed to eight bits.
10. The retained temporary-storage result.
11. Object address plus 264.

The object +8 read precedes the object +12 read; both precede the call. The object +20 argument is not substituted with the earlier captured transfer destination base.

Immediately after the call, the ordinary result is multiplied by the global multiplier captured at dispatch entry. That multiplier is not reread for this multiplication.

Subsequent status arithmetic performs fresh global reads, including arithmetic-global observations. These remain distinct from both the dispatch-entry arithmetic snapshot and the intermediate pre-selection shifted observation. A processing call that changes globals can therefore be followed by arithmetic combining retained and newer values.

A separate state calls F-5e3309c9d083 without explicit arguments. Immediately beforehand, it assigns the retained temporary-storage result to working state. No explicit pointer argument establishes that this dependency releases or otherwise operates on that storage.

### Byte transfers

Two states each read one source byte and then write one destination byte, using a common computed offset for that transfer.

The byte transformation preserves every eight-bit pattern:

\[
101(109b-124)-20 \equiv b \pmod{256}.
\]

Thus the destination receives the source byte unchanged after narrowing. This identity also holds when the source character is interpreted as signed.

The total transfer count, starting offset, complete offset progression, and partial-overlap behavior are unresolved. These states do not establish a bulk-copy length or general overlap guarantee.

## Side effects

Direct caller-visible effects include dependency calls, repeated global reads, context and object reads, object writes at +12, +256, and +260, destination-byte writes, and four-byte publication through input 3.

The internal object slot, helper-output words, and descriptor are temporary storage exposed by address to dependencies. No lifetime guarantee beyond the invocation is established. Dependency retention of those addresses is unknown.

Dependencies may modify globals, exposed temporary storage, or aliased memory. Earlier snapshots remain earlier observations; later reads are not assumed to match them.

No direct caller operation establishes release of input memory or temporary storage. No rollback is established. Mutations or publication can precede a later return whose meaning is unresolved. No visible diagnostic or supplementary error channel is established.

## Dependencies

| Opaque ID | Established interaction |
|---|---|
| F-870c4fcf7295 | Repeated two-argument operation; secondary machine results influence dispatch and arithmetic. |
| F-126ecae58c5e | Six-argument operation receiving computed words, an object-output address, context, input 2, and zero. |
| F-b48496d78169 | Receives context and a four-byte output-word address. |
| F-5b6d8972f588 | Receives context, a computed word, zero, and a four-byte output-word address after an object-byte write. |
| F-cfd9a93ecce5 | Receives a scaled object field and returns a character-sized branch input. |
| F-00a2c5647a4f | Receives a scaled object field and returns a byte-sized branch input. |
| F-d33f6d597e5d | Receives a computed 32-bit quantity and returns a possible storage address. |
| F-5f215faa3cb8 | Eleven-argument operation involving object regions, context, descriptor, and temporary storage. |
| F-e40599e38246 | Receives the current object address before internal-slot clearing. |
| F-5e3309c9d083 | Called without explicit arguments; effect unresolved. |

No dependency is assumed to preserve globals, retain or release memory, or obey an unprovided error convention.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes that the relevant state is reached and all executed accesses are valid.

1. **First sum outside range.** If the first unsigned dispatch sum is 42, execution enters the shared path directly. The intermediate signed-shift arithmetic read and second dispatch-offset read do not occur on that route.

2. **Second sum outside range.** If the first sum is 3 but the second is 42, the function neither returns through case 3 nor enters the shared path. No case matches. The common tail XORs the retained dispatch state with the entry arithmetic snapshot, copies the captured metadata output into working state, and redispatches.

3. **Second sum chooses the case.** If the first sum is 0 and the second is 3, the explicit return case is selected. The first sum authorizes selection; it does not identify the selected case.

4. **Separate arithmetic observations.** If the entry arithmetic snapshot is 0x00000020 and the intermediate observation is 0x80000000, the shifted intermediate value has bit pattern 0xFFFFFFF0. Acquisition arithmetic must retain the distinction between those values. An unmatched-selection tail uses 0x00000020 as its XOR operand, not 0xFFFFFFF0.

5. **Metadata snapshot.** If metadata is zero at dispatch entry but becomes nonzero during the four shared-path calls, the zero-snapshot descriptor branch is still taken. The converse modification does not make a nonzero snapshot take that branch.

6. **Processing multiplier.** If the entry multiplier is 3 and processing returns 5 after changing its global storage to 7, the immediate scaled result is 15, not 35. Later arithmetic uses its separately evidenced observations.

7. **Descriptor and initialization ordering.** Descriptor word 3 receives context +16 without a caller-side dereference there. The object +256 zero write precedes the global read supplying object +260.

8. **Temporary-storage selector.** Returned words 0, 1, and 0x80000000 produce selectors 1, 0, and 0 respectively. Their eventual control-flow destinations remain unresolved.

9. **Byte preservation.** Source bytes 0x00, 0x80, and 0xFF are written unchanged. Each source read precedes its destination write. Exact aliasing preserves that byte; no multi-byte overlap guarantee follows.

10. **Captured destination.** If object +20 changes after transfer-base capture, a later transfer uses the captured base. A processing call uses its own object +20 read.

11. **Publication, cleanup, and nulls.** Publication writes the current four-byte object address. Cleanup calls F-e40599e38246 before clearing the internal slot. Neither proves ownership transfer or release. Null comparisons alone establish no safe-return path or particular error code.

## Uncertainties

The following remain **documented_only**:

- Global values, mutability, aliasing, and synchronization.
- Complete reachable-state graph, normal execution sequence, and termination.
- Whether independent dispatch-offset or arithmetic-global observations agree.
- F-870c4fcf7295’s secondary-result semantics and ABI.
- Success/error meanings and dependency failure behavior.
- Scalar-input meanings, buffer extents, and transfer count or progression.
- Whether input 1 initially denotes an address.
- Character signedness, signed-overflow interpretation, and address-arithmetic limits.
- Object and temporary-storage ownership, lifetime, and release.
- Cleanup coverage across failure-related paths.
- Dependency retention of exposed addresses and mutation of aliased storage.
- Concrete values written to object +260 and descriptor word 1.
- Whether partial mutation before return is intentional.

These gaps prevent deriving a reliable complete replacement implementation from this contract alone.

## Evidence

Established claims derive from the supplied static representation: positional inputs, widths, offsets, address formation versus dereference, dependency argument ordering, explicit comparisons, independent global reads, local access ordering, retained snapshots, unmatched-selection fallthrough, common-tail updates, and the return operation.

The dispatch distinction follows from the separate range-check and case-selection observations, the intervening signed arithmetic shift, and the absence of a matching case for an out-of-range second sum.

Byte preservation follows from eight-bit modular arithmetic independently of global values.

Role descriptions are inferred intent only. No dependency implementations, runtime traces, or runtime test results were supplied.
