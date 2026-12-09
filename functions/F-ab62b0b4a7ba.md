<!-- Trusted provenance: F-ab62b0b4a7ba; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ab62b0b4a7ba

## Purpose

F-ab62b0b4a7ba performs an ordered stream of indirect calls, derives values from returned and ambient machine state, modifies memory through mixed-width accesses, and ends with an unresolved indirect transfer represented as a returning call.

No application-level purpose is established. Character-valued constants, repeated offsets, and repeated stores do not establish formatting, initialization, decoding, container management, or memory ownership.

This contract distinguishes:

- **Established static evidence:** explicit value relationships, access widths, and ordering in the supplied representation.
- **Inferred interpretation:** machine-level semantics requiring assumptions not independently verified.
- **documented_only:** unresolved behavior for which the evidence does not establish an executable contract.

All acceptance examples are conditional. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface accepts two opaque 32-bit inputs. Both are forwarded unchanged into the first two represented argument positions of the first indirect call.

Their signedness, encoding, and possible pointer interpretation are unknown. No direct validation or dereference of either explicit input is established before that call. Dependencies may interpret them as addresses or other values; that behavior is documented_only.

### Ambient and memory inputs

Execution additionally depends on:

- Incoming link state, used to derive the first indirect destination by adding 0xFFE.
- Two incoming machine-state words used in early shifts.
- Ordinary results and additional register-channel observations from indirect calls.
- Memory contents reached through derived addresses.
- An early absolute-memory input at 0x05, converted to a 32-bit value and then used as an address base.
- A 32-bit publication-base input at fixed address 0x087FBBBC.
- A late 32-bit absolute-memory input at 0xA9.
- Fresh byte reads at absolute address 0x67.
- The unresolved final transfer destination.

The access width of the input at 0x05 is not established by the supplied symbol declaration context. Its explicit conversion to 32 bits does not prove that the underlying access is a word load.

Supplying only the two explicit inputs is therefore insufficient to establish a valid invocation.

### Outputs and completion

No explicit result value is represented. Observable outcomes comprise calls, dependency effects, direct memory accesses, and the terminal transfer.

Normal return is conditional on reaching the terminal transfer and that destination returning as represented. No success flag, error code, output length, or ownership token is established.

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words, and captured 64-bit results. A captured result’s lower word comprises bits 0–31; its upper word comprises bits 32–63. This decomposition does not establish memory endianness.

Byte stores retain the low eight bits; halfword stores retain the low sixteen bits. Explicit byte-to-word conversions are zero-extending.

Address calculations predominantly use 32-bit-looking values. Examples using **32-bit machine arithmetic** assume results reduced modulo 2³² after arithmetic and left shifts. This is an interpretation for conditional reasoning, not proof of portable semantics for signed-looking overflow, negative shifts, or invalid addresses.

Offsets below are byte offsets, not verified structure members.

## Behavior

### Overall ordering and calls

The represented body contains three ordered regions:

1. A long straight-line indirect-call stream.
2. Direct memory activity, including explicit repeated stores.
3. The unresolved terminal transfer.

No explicit loop, conditional validation, recovery branch, or error exit appears in the body. Dependencies may branch, fail, or not return.

The first call receives the explicit inputs followed by two forms of the same ambient word, shifted left by 9 and 5 bits. Another incoming word contributes subsequent shifts and masked fields.

Later calls combine captured result words, shifted values, masks, explicit zeros, retained earlier results, and additional register-channel observations. Common argument relationships include a lower-result word shifted left by 8 paired with the upper-result word, repeated arguments, and fields masked before further shifting.

These transformations are width-sensitive. A shift followed by truncation and another shift cannot generally be replaced by a single widened operation. The stream includes shifts through bit 31 and extraction from captured results above bit 31.

Calls with no displayed arguments remain dependency events. Missing argument positions do not imply zero-filled machine channels. An unused ordinary result does not establish an effect-free call, especially where later expressions consume additional register-channel observations.

The full call-site inventory is not enumerated here. Callee identities, executable calling conventions, and any externally meaningful protocol remain documented_only.

### Entry into direct memory activity

The last captured 64-bit result supplies upper and lower words used in addresses. Retained call-phase values also include:

- A word formed by a left shift of 25 bits.
- A word formed by multiplication by 2²⁵.
- A selector formed by shifting a word left by 8, masking with 0x7FFF, and logically shifting right by 6.
- An earlier word shifted left by 8.

The first direct effects occur in this order:

- A word store of the retained shift-by-25 value at upper-result-word plus 0x14.
- A byte store of the upper-result word at the retained shift-by-25 base plus 9.
- A word store of the multiplication-derived value at 256 times the lower-result word plus 0x54.
- Another byte store at the same plus-9 location, this time of the retained shift-by-25 value.

The two byte writes are distinct events with an intervening word write.

A word at the multiplication-derived base plus 0x14 is then cleared. A byte at that base plus 5 is captured and later zero-extended into a word store at plus 0x34. A selector-derived word clear intervenes before that word store. The earlier cleared word is subsequently reloaded, followed by another selector-derived clear and two identical byte stores.

The reload must use current memory. Intervening stores may alias the cleared location.

### Early absolute-memory input

After those two identical byte stores, the function reads the absolute-memory input at 0x05 and captures its converted 32-bit value as an address base.

That read precedes the byte store at absolute address 0x01. The store at 0x01 contains the low byte of twice the selector.

The captured 0x05-derived base subsequently supplies:

- A byte-store address at base plus 0x15, receiving the selector’s low byte.
- A word-load address at base plus 0x54.
- A later word-store address at that same plus-0x54 location.

Between the byte store at base plus 0x15 and the word load at base plus 0x54, other derived-address writes occur. These include a byte overwrite and a word store through the freshly reloaded word described above.

The plus-0x54 word is captured before that location is replaced with the earlier reloaded word. The captured value drives later scaled addresses and state updates. Neither this captured word nor the captured 0x05-derived base is implicitly refreshed after subsequent stores.

### Further mixed-width updates

Subsequent activity uses offsets including 4, 5, 9, 0x0D, 0x11, 0x14, 0x15, 0x24, 0x34, 0x44, 0x54, 0x64, and 0x74. Loaded words and zero-extended bytes become new address bases; some bases are scaled by 2, 4, or 8.

Established effects include:

- Repeated self-valued word stores and repeated identical byte stores.
- Multiple overwrites of offset-0x14, offset-0x44, and offset-0x54 locations.
- A word store at absolute address 0x54.
- A byte store at absolute address 0x15.
- Fresh reads of byte fields at offset 5, separated by writes.
- Two represented word reads of one selector-derived plus-0x74 location within an address-and-value expression.

Those two reads are not one stable captured input. Their operand-evaluation order is not independently established.

No object layout, bounds, alignment, or disjointness follows from recurring offsets.

### Constant stores and publication

For the remaining description, the following are **contract labels**, not source identifiers:

- **Captured root:** the word obtained from the 0x05-derived base plus 0x54.
- **Adjusted value:** four times the captured root, minus 0x96.
- **Adjusted base:** four times the adjusted value.
- **Terminal source:** a later word reached through a zero-extended offset-5 byte followed by an offset-0x74 word load.
- **Terminal object:** twice the terminal source.
- **Constant base:** four times the terminal source.
- **Publication base:** the word captured from 0x087FBBBC.

These arithmetic relationships use the width caveats above.

The value 0x3A is stored as a byte at the constant base, as a halfword at eight times the terminal source, and as a word at the constant base plus 0x20.

At adjusted base plus 0x20, four word stores occur in this order: 0x20, 0x2F, a freshly loaded and zero-extended byte from adjusted base plus 4, and 0x20 again.

The publication base is then loaded from 0x087FBBBC. **That capture occurs before the word store of 0x20 at absolute address 0x60.** Publication uses the captured base across the absolute store; moving the load after that store is not justified by the evidence or by any established disjointness guarantee.

The publication region contains explicit repetitions of this four-access ordering:

| Position | Width and destination | Stored value |
|---|---|---|
| First | Word at scaled value plus 0x54 | Constant base |
| Second | Byte at publication base plus 0x19 | Low byte of adjusted base |
| Third | Byte at adjusted base plus 0x11 | Low byte of publication base |
| Fourth | Word at publication base plus 0x34 | Scaled value |

For the initial group, the scaled value is eight times the captured root. Later groups use eight times the adjusted value.

These groups are explicit repeated effects, not merely a final-state assignment. Their multiplicity is not enumerated in this contract; no exact-count acceptance claim is made.

### Final absolute accesses and retained reads

After publication, a word is read at absolute address 0xA9. A word is then read at constant base plus 0x74. Only after both reads does a byte store occur at absolute address 0x3A, with the byte-sized result corresponding to eight times the adjusted value plus 0x30.

The store at 0x3A precedes both of these retained word captures, in order:

- Terminal object plus 0x14.
- Adjusted base plus 4.

Consequently, the 0x3A write can affect either later capture if addresses overlap. Those captures must not be moved before the absolute byte store.

Further writes populate terminal-object and adjusted-base byte fields, including 0x6C at adjusted base plus 8, and store the terminal object into its own plus-0x54 word field.

### Distinct accesses to absolute byte 0x67

The final region does not propagate one immutable byte through all later destinations.

Initially, absolute byte 0x67 receives the low byte of the previously captured 0xA9 word. The function then loads a word at terminal object plus 0x44. After that word read, it reads byte 0x67 to populate absolute byte 0x21.

Additional derived-address writes follow, including:

- A byte write at adjusted base plus 0x10.
- Two word writes at publication base plus 0x54, with different values.
- A byte write at terminal object plus 1 based on a signed-right-shift-looking expression.
- A fresh word read at adjusted base plus 0x40 and further word writes.

Only after these effects does a **fresh read of byte 0x67** supply a byte store at adjusted base plus 9.

More dynamic writes and a word read at adjusted base plus 0x54 intervene before a **second fresh read of byte 0x67** supplies another store at adjusted base plus 9.

The initial write, the read used for 0x21, and both later reads are separate observable accesses. Dynamic writes may overlap 0x67 or 0x21; equality of all observed byte values is not guaranteed.

### Remaining activity and final transfer

The shift-looking byte write uses the low eight bits of the adjusted base as its shift count. Behavior for excessive counts and negative operands is documented_only.

Later effects include fresh word loads, additional byte and word overwrites, a halfword store of 0x65 at twice a newly loaded word, a word store of decimal 100 at a loaded base plus 0x54, and a final word store at twice another loaded value.

The final transfer receives four represented arguments:

1. The 32-bit constant 0x72.
2. A word captured near the end from a loaded base plus 0x64.
3. The word retained earlier from terminal object plus 0x14, after the absolute 0x3A write.
4. A word freshly captured near the end from the same loaded base used for the second argument, plus 0x74.

Later writes do not implicitly refresh retained argument values.

## Side effects

### Ordering and aliasing

Direct effects include absolute, scaled, and pointer-derived memory accesses, plus unknown dependency effects.

No separation is established between dynamic locations, absolute locations, fixed storage, and dependency-accessed memory. Reads after writes therefore require current memory unless the representation explicitly retains an earlier capture.

Intermediate writes, repeated writes, access widths, and capture timing matter independently of the final memory image. This is especially significant for the 0x05-derived base, publication-base capture, 0x3A store, and repeated 0x67 reads.

No atomicity, synchronization, memory barrier, or thread-safety guarantee is established.

### Ownership and lifetime

No allocation, release, or ownership transfer is established. Neither explicit input nor any address-bearing result can be assigned an ownership policy.

Unknown dependencies may modify globals, retain addresses, allocate or release memory, or invalidate previously meaningful addresses. Their effects must not be assumed away.

### Preconditions and failures

Traversal requires executable call targets and valid reached memory accesses for their widths, permissions, alignment, and platform rules. No visible checks enforce these conditions.

Invalid accesses, inaccessible low addresses, invalid transfers, or dependency failure may prevent completion. Exact fault behavior is documented_only. No rollback or compensation is visible; prior effects are not represented as undone.

## Dependencies

Only F-ab62b0b4a7ba has an established opaque identity. The following IDs designate documentation groups of unresolved sites, not verified callee identities:

| Opaque ID | Site group | Established role |
|---|---|---|
| F-000000000001 | First indirect call | Receives the two explicit inputs and the two shifted ambient-word arguments. |
| F-000000000002 | Remaining call stream | Consumes and produces opaque values and additional register-channel observations. |
| F-000000000003 | Terminal transfer | Receives four represented arguments beginning with 0x72. |

F-000000000002 does not imply a shared target. No target equivalence, memory preservation, ownership convention, or error protocol is established for these groups.

## Acceptance examples

These examples specify conditional static obligations, not executed tests.

### Input forwarding and truncation

Given explicit inputs 0x12345678 and 0xABCDEF01, the first call receives those exact bit patterns in its first two represented argument positions.

Under 32-bit machine arithmetic, shifting 0x01000001 left by 8 produces 0x00000100. Subsequent operations cannot recover the discarded high bits.

### Selector range

The selector transformation produces multiples of 4 from 0 through 508 inclusive. A starting word of 0x7F yields 508. Twice the selector is therefore a multiple of 8 from 0 through 1016, not an unconstrained heap address.

### Early absolute input

If the 0x05 read yields a converted base of 0x1000, the later base-relative byte store targets 0x1015 and the word capture targets 0x1054. The read at 0x05 precedes the write at 0x01. Subsequent mutation of the original 0x05 storage does not replace the already captured base.

### Publication capture

If the fixed-location read captures publication base 0x2000, subsequent publication accesses use that captured value across the absolute 0x60 store. Re-reading the fixed location afterward is not equivalent without additional guarantees.

### Late capture ordering

If the absolute byte store at 0x3A overlaps terminal object plus 0x14, the retained word must reflect memory after that byte write. Capturing the word beforehand violates the represented order.

### Fresh byte reads

Suppose the first write leaves 0x67 containing 0x11, but an intervening dynamic write changes it to 0x22 before a later read. The later dynamic byte store must use 0x22, not the initial 0x11. A further intervening change may independently affect the next read.

### Overwrites and completion

Acceptance based only on final values cannot establish the two early plus-9 byte stores or the four ordered plus-0x20 word stores.

If the terminal transfer is reached, its first argument is 0x72. A normal return remains conditional on the unresolved destination returning.

## Uncertainties

The following remain **documented_only**:

- Application-level purpose and validity of the recovered function boundary.
- Complete invocation convention and ambient-state requirements.
- Indirect target identities, argument conventions, and dependency effects.
- Underlying width and interpretation of the absolute input at 0x05.
- Endianness, alignment, memory mapping, and device-memory semantics.
- Validity, provenance, capacity, and lifetime of derived addresses.
- Signed-overflow, variable-shift, and operand-evaluation semantics not independently established.
- Whether the terminal transfer truly returns.
- Successful end-to-end behavior or application output.

The call stream and publication repetition are not fully enumerated here. That documentation limit does not make their visible events optional.

## Evidence

This contract derives exclusively from static inspection of the supplied representation, not from the prior draft’s claims or comments treated as authority.

Evidence includes the explicit input forwarding, ambient-state use, captured-result decomposition, width-sensitive arithmetic, mixed-width accesses, early 0x05 capture, publication-base load before the absolute 0x60 store, late 0xA9 and offset-0x74 reads before the 0x3A write, retained reads after that write, distinct 0x67 accesses, and the final represented transfer.

No dependency bodies, verified instruction semantics, complete global declarations, memory map, or runtime observations were supplied. **No runtime tests have been performed.**
