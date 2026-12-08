<!-- Trusted provenance: F-63b427abfaf0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-63b427abfaf0

## Purpose

The available static evidence establishes a state-mutating routine that combines numerous unresolved calls with byte and 32-bit memory accesses. It does not establish an application-level purpose.

The visible behavior includes extracting bit fields, deriving addresses from numeric values, writing fields at recurring offsets, passing a stack-resident value by address, invoking F-de87e5a99b91, and entering an unconditional repeating tail. There is no visible normal return.

This is an evidence-bounded contract, not a claim that the supplied representation accurately recovers an executable implementation. The supplied material reports invalid instruction data, omitted unreachable regions, and overlapping global storage. Those limitations materially affect confidence in control flow, calling conventions, and memory interpretation.

## Interface

### Explicit inputs

The recovered interface contains four ordered inputs:

| Input | Recovered width and interpretation | Established use |
|---|---|---|
| First | 32-bit value of unspecified type | Passed to the first indirect call. |
| Second | 32-bit value of unspecified type | No explicit use appears in the visible body. |
| Third | Unsigned 32-bit value | Used in address arithmetic and bit masking; copied into stack-resident storage whose address is subsequently passed to callees. |
| Fourth | Signed 32-bit value | Conditionally shifted left by ten bits to supply a later unsigned quantity. |

The absence of an explicit use of the second input does not establish that it is irrelevant to the actual binary. Hidden register arguments and an inaccurate recovered signature remain possible.

### Additional entry state

The four explicit inputs are insufficient to determine behavior. The representation also consumes:

- An incoming link-related value used to derive the first call target.
- An incoming register-derived address and an incoming unsigned register-derived value.
- Two additional 32-bit stack-associated values with no visible initialization in this body.
- A secondary register result from an unresolved call.
- Memory values read from absolute addresses and computed addresses.
- Results and side effects of many unresolved calls.

These are environmental prerequisites, not newly inferred public parameters.

### Outputs and completion

No explicit result value is declared. The visible routine produces externally observable effects through calls and memory writes.

If execution reaches the terminal loop and every operation in that loop returns or completes, the routine does not return normally. A callee might fail, fault, terminate execution, or transfer control nonlocally; none of those behaviors is specified by the available evidence.

### Width and arithmetic model

Byte accesses have an eight-bit storage width. The recovered word accesses are 32 bits. Several call results are represented as 64-bit quantities and subsequently divided into low and high 32-bit halves; that representation does not establish a public 64-bit return convention.

Unsigned right shifts are logical. Byte stores retain the low eight bits of their supplied value.

Unsigned 32-bit arithmetic discards bits above bit 31. Many address expressions also involve recovered signed integers. Signed left shifts and signed multiplication cannot safely be treated as portable, defined arithmetic for all inputs. Examples below that depend on such expressions explicitly assume 32-bit machine bit-vector behavior.

Endianness, alignment rules, address-space mapping, and memory-access fault behavior are not established.

## Behavior

### Interpretation of recurring accesses

A recurring operation first reads an unsigned byte at a computed base plus one, then writes a byte at the address equal to that read value plus 17.

This is a two-stage access, not a byte write at the original base plus 17. The final destination lies between addresses 17 and 272 inclusive. The selector read is repeated at many sites, including repeated zero writes.

Calls between these operations may change selector memory. Consequently, two accesses using the same computed base need not write the same destination. An implementation claiming equivalent observable behavior cannot collapse them into a single final store without additional evidence about memory and callees.

Recurring 32-bit offsets are 20, 36, and 116 bytes. These offsets do not establish a structure definition, object type, or allocation size.

### Initial call sequence and derived stores

Execution begins with five indirect calls. Only the first has an explicit argument: the first input. The fifth produces a value later shifted left by two and supplied to another indirect call.

Before that shifted-value call, the routine writes the incoming unsigned register-derived value, logically shifted right by five, as a 32-bit word at the incoming address plus 20.

A later call result supplies a second numeric value. Its unsigned product by four becomes both an address base and stored data:

- The product is written at that product’s address plus 36.
- Twice the incoming address value is written at that product’s address plus 20.

The same call result is masked to its low 30 bits. Two derived quantities are then formed: a right shift by three, passed together with the product to a call, and a right shift by 20, retained for later use.

After further calls, the latter quantity is written at its own address plus 36, followed by another write of twice the incoming address value at that address plus 20. These writes are separate observable operations.

### Conditional quantity selection and first selector writes

A subsequent call supplies a recovered 64-bit result. The third input, multiplied by 2,097,152 with unsigned 32-bit arithmetic, supplies a selector base.

The low 30 bits of the 64-bit result control the only visible conditional selection before the terminal loop:

- If those bits are nonzero, the fourth input shifted left by ten replaces the previously retained product.
- Otherwise, the earlier product remains selected.

The routine then performs a selector-based byte write using the low byte of the previously derived 30-bit field shifted right by 20.

The high 32-bit half of the recovered 64-bit result is passed to a call. Following another call, that call’s result and the selected quantity logically shifted right by five are passed onward.

Later call groups are separated by two selector-based zero writes. A result from one group is shifted by four for subsequent arithmetic and by five and two for a three-argument call. Before that call, the third input is copied into stack-resident storage.

The routine derives another address from the low 11 bits of the third input, shifted left by 16. After more calls and another selector-based zero write, it reads 32-bit words at this address plus eight, plus 16, and plus zero, in that displayed order. These reads occur after intervening calls, not necessarily against entry-state memory.

### Record-derived byte updates

The word read at offset zero, multiplied by 1,024, supplies a new selector base. The low byte of the word read at offset eight is written through that selector.

After intervening calls, the word read at offset 16 is logically shifted right by five. Another selector-based write supplies the low byte of the offset-eight word shifted right by 22.

A later call supplies a byte result. That byte, shifted left by two and narrowed back to a byte, is written at a small computed address plus three. A further selector-based write supplies a five-bit quantity obtained from prior shifted arithmetic.

Subsequent calls receive repeated copies of values derived from the offset-16 word. Zero writes occur through selector bases derived from that five-bit quantity, with calls between the writes.

Under a 32-bit bit-vector interpretation, one intermediate formed by shifting a value left by four and then left by 21 retains only seven original low bits before its later right shift by 27. The resulting selector-related quantity therefore fits in five bits. This width restriction is significant; the displayed shifts do not preserve an arbitrary-width original value.

### Absolute-memory reads and word-link updates

The next phase uses the two stack-associated values whose initialization is not visible:

- One contributes its top five bits to a selector-based byte write.
- The other contributes its low byte to a later selector-based byte write.

The selector for these operations is read from absolute byte address one. The second operation reads that selector again after intervening calls; it is not established to reuse the earlier byte.

Several later selector-based zero writes precede word writes involving call results and a retained selector value:

- A word is written at a computed table-like base plus four times a call result.
- That base is written at four times the retained selector plus 20.
- Further call results select destinations at scaled addresses plus 20.
- Some writes place four times a result at 16 times that result plus 20.
- A word read at a four-times-result address plus 20 is later shifted right by 22 and then left by two before being stored at another call-selected destination.

The apparent table and link interpretations are inferred intent only. The established behavior is the numeric address calculation and ordered memory access.

### Zeroing and following offset-116 values

The routine sets a local 32-bit quantity to zero and writes it at a base derived from a retained selector multiplied by 2,097,152, plus 36. It then reads a word at the same base plus 116 and passes that value to an indirect call.

Later, it writes zero at the read value plus 36 and reads another word at that value plus 116 for an indirect-call argument.

Following further calls, a recovered 64-bit result contributes:

- A high half used to select a four-times-scaled destination plus 20.
- A low half passed to another call.

The stored value is a previously retained quantity shifted left by 23. Another destination selected by a later call receives the same retained value. These stores are separated by calls and must not be assumed interchangeable.

### Stack-address exposure and dependency invocation

Additional selector writes supply low bytes of shifted call results, masked high fields, and zeros. Two calls receive the address of the stack-resident copy of the third input:

- One receives two zero-valued explicit arguments before the address.
- Another receives two copies of a scaled call result before the address.

No explicit local readback of that stack slot is visible afterward. Its address exposure nevertheless permits callee-visible access and potentially mutation. Retention beyond the call and memory ownership are unknown.

This phase also includes repeated word stores at scaled addresses plus 20 and selector writes from low-byte and high-field extractions.

The routine then invokes F-de87e5a99b91 with three identical arguments. The argument is formed by shifting a previously derived four-bit quantity left by ten and then logically right by seven. Its established range is therefore zero through 120 in multiples of eight.

After this invocation, additional calls produce a recovered 64-bit result. Its low half is written at that argument value plus 116. The same low half is later written at four times another call result plus 116. The high half is shifted left by three and supplied twice in a four-argument call whose other two explicit arguments are the low half.

### Late field extraction and terminal loop

Further call results drive word stores at scaled addresses plus 20. A masked 30-bit value supplies right shifts by five and six; one is stored as a word, and the other becomes a selector base.

An absolute-location global contributes its low 32 bits to two writes at the same retained destination plus 20, with calls between them. The declared width of the underlying overlapping global storage is uncertain.

Later operations read words at scaled addresses plus 20, pass right-shifted portions to calls, and write derived values back to offset-20 locations. These include right shifts by eight and 16, multiplication of a shifted value by eight, and a secondary call-result register multiplied by large powers of two. No visible bounds checks protect these accesses.

Near the tail, the routine:

- Performs further selector writes from low bytes and masked high fields.
- Writes a byte at a right-shift-derived base plus 28.
- Performs more selector-based zero writes.
- Masks a call result to 30 bits and logically shifts it right by 25.

That final quantity lies between zero and 31. Twice it is passed to a call. After another call, execution enters a loop with no visible exit.

On the first iteration, a call receives a preceding call result and the five-bit quantity shifted right by eight. The second argument is necessarily zero.

Each iteration includes additional calls, two selector-based zero writes, and a call receiving a result shifted left by two. At the iteration’s end, another result supplies both a new shifted first argument and a value shifted left by 26.

On later iterations, under 32-bit bit-vector arithmetic, the second argument is the latter value logically shifted right by eight. It is a multiple of 262,144 derived from the low six bits of the preceding result. It is not necessarily zero.

## Side effects

Established direct effects include byte and 32-bit memory reads and writes, repeated accesses to low numeric addresses, stack-address exposure, and calls whose results affect subsequent addresses and data.

No direct allocation or release operation is identifiable. This does not establish absence of allocation, release, global mutation, I/O, synchronization, or termination inside dependencies.

No ownership transfer is established for any numeric value treated as an address. In particular, the stack-resident copy does not become callee-owned merely because its address is passed.

There are no visible locks, atomic accesses, validation branches, rollback operations, or explicit error reports. A failure after earlier stores may leave partial changes. Reentrancy and thread safety are unknown.

## Dependencies

- **F-de87e5a99b91:** Directly identified dependency, called once on the visible path with three equal arguments in the range described above. Its purpose, result convention, memory effects, and failure behavior are unknown.
- **Unresolved indirect dependencies:** Numerous call sites derive targets from entry state or embedded address-like values. Their signatures and identities are not established. Empty displayed argument lists do not prove that no machine-register inputs are consumed.
- **Additional unresolved fixed-target dependency:** A call receives two explicit zeros and a shifted call result. No opaque identity is supplied for it.

No equivalence between visually similar call sequences is established. No dependency may be assumed to preserve global storage or to acquire or release memory.

## Acceptance examples

These examples are conditional static obligations, not executed tests.

1. **Selector indirection:** If a selector read yields 200, the associated byte write targets address 217. A later selector read yielding seven redirects the later write to address 24.

2. **Unsigned product wraparound:** If the early unsigned call result is 1,073,741,824, its product by four is zero in 32-bit arithmetic. The corresponding product-relative stores target addresses 36 and 20. Successful access is not guaranteed.

3. **Conditional selection:** A recovered wide result with low 30 bits zero preserves the earlier product. A result with any of those bits set selects the fourth input shifted left by ten. Upper result bits alone do not select the replacement.

4. **Third-input masking:** Two third-input values differing only above bit ten produce the same masked record base. They need not produce the same earlier selector base or identical total behavior.

5. **Byte truncation:** If a shifted value supplied to a byte store has low eight bits equal to 252, the stored byte is 252 regardless of discarded higher bits.

6. **Dependency argument range:** If the four-bit quantity used before F-de87e5a99b91 is 15, all three arguments are 120.

7. **First loop argument:** Every possible five-bit pre-loop quantity produces zero when shifted right by eight for the first iteration’s second argument.

8. **Persistent loop:** With accessible memory and returning callees throughout the terminal loop, repeated calls and writes continue indefinitely; normal completion is not an acceptance condition.

9. **Intervening mutation:** If a dependency changes a selector byte between repeated zero writes, preserving both reads and their resulting destinations is required. Replacing them with one write is not supported.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and valid caller protocol.
- Accuracy of recovered control flow and the apparent infinite loop.
- Actual calling convention, hidden arguments, and multi-register results.
- Initialization and validity of incoming register-derived and stack-associated state.
- Signed overflow, signed shifting, and pointer-conversion behavior.
- Alignment, endianness, memory permissions, and low-address mappings.
- Dependency ownership, mutation, errors, and nonlocal control flow.
- Whether recurring offsets describe objects, tables, device storage, or recovery artifacts.
- Whether seemingly redundant writes are intentional, externally significant, or artifacts.

No input-only success domain can be established. Execution also requires suitable ambient state, valid call targets, and accessible computed memory.

## Evidence

The supplied static representation is the sole evidence. It supports the listed explicit widths, calculations, access ordering, call arguments, conditional selection, and unconditional terminal loop within the limits stated above.

Descriptions such as “record,” “table-like,” “link,” and “field” are organizational interpretations, not recovered type guarantees.

The reported invalid instruction data, removed unreachable regions, and overlapping globals prevent treating the representation as a complete authoritative execution model. No runtime tests have been performed.
