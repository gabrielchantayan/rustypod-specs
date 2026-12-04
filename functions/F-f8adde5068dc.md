<!-- Trusted provenance: F-f8adde5068dc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f8adde5068dc

## Purpose

F-f8adde5068dc performs an ordered prefix of indirect calls and memory accesses, then enters a repeating interaction cycle with no represented normal exit.

Application-level purpose is unresolved. Initialization, device control, reset handling, and protocol processing are possible interpretations, not established semantics. References below to reset-associated, miscellaneous, and supervisor-associated storage distinguish shared-state roles; they do not establish hardware meanings.

This is a **conditional trace contract**: an event is required if execution reaches it. Reaching later events depends on earlier calls returning and earlier accesses completing. Repeated writes, separate reads, intermediate values, and intervening calls matter independently of final memory contents.

Evidence is classified as:

- **Established static evidence:** represented control flow, accesses, widths, argument relationships, and carried values.
- **Inferred intent:** application interpretations that impose no additional requirements.
- **documented_only:** interfaces or environmental behavior not resolved by the supplied representation.

## Interface

### Explicit inputs

| Position | Width or form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption in the represented body. |
| Second | Opaque 32-bit value | No explicit consumption in the represented body. |
| Third | Address of 16-bit storage, also used numerically as a 32-bit address | Supplies call arguments, scaled destinations, and address-derived halfwords. |
| Fourth | Opaque 16-bit value | Supplies repeated halfword writes in the argument-dependent prefix. |

The third input is not established as a conventional buffer. The function accesses multiples of its numeric address, not merely storage adjacent to it. Validity of the originally designated halfword is insufficient.

The absence of explicit uses for the first two inputs does not resolve their relevance to unknown machine-level dependency interfaces.

### Additional input state

The trace also depends on incoming control-link state, an incoming byte, an additional incoming 32-bit quantity, shared storage, and memory at computed addresses.

Indirect calls provide primary results, secondary result channels, and represented 64-bit results whose low and high 32-bit halves are consumed independently. The explicit inputs alone do not determine execution.

### Outputs and preconditions

No normal return, return value, error status, or completion notification is represented. Observable outputs consist of memory effects and dependency interactions.

Fault-free progress requires every reached indirect target to be callable and every reached access to be permitted at its actual address and width. The function represents no bounds, null, alignment, or returned-address validation.

Passing or storing an address establishes no ownership transfer, allocation, release, borrowing discipline, or lifetime extension.

## Behavior

### Arithmetic, widths, and ordering

Direct accesses include unsigned 8-bit selector reads, 8-bit stores, 16-bit stores, and 32-bit reads and writes. Stores retain only the destination width. Split results have independently consumed 32-bit halves.

All numeric addresses and offsets below are byte-based. Twice an address is not the address of the next halfword.

Arithmetic consequences are stated under a **conditional 32-bit bit-vector interpretation**: addition, multiplication, and left shifts retain the low 32 bits; explicitly unsigned right shifts insert zeros. Actual signed-overflow, signed-shift, pointer-conversion, and address-wrap behavior remains documented_only.

Separate accesses must remain distinct. A zero store followed by an overwrite is two events. Separately captured reads cannot be replaced with one cached read. Aliasing is possible and may affect later reads.

Independent reads inside a single represented expression do not always establish their relative machine-level order. Separately sequenced reads described below do establish their represented order.

### Early indirect interactions

The initial prefix repeatedly obtains dependency results and passes their fourfold values to subsequent calls, with additional calls between these interactions. The first target depends on incoming control-link state; later targets use represented address constructions. Their semantic identities are unresolved.

Two separated interactions each obtain a 32-bit result, store the incoming byte at eight times that result’s numeric value, and subsequently invoke a dependency with two equal arguments formed by shifting that result left fourteen bits.

The byte store precedes the two-argument call. Calls with no explicit arguments are not established to have no machine-level inputs.

### Argument-dependent halfword writes

Two preparatory call pairs consume address-derived arguments, including doubled forms of the third input and a sixteenfold form of the additional incoming 32-bit quantity.

Eighteen halfword stores follow without an intervening dependency call:

1. Store the fourth input at twice the third input’s numeric address.
2. At the original address, store the low sixteen bits of that address shifted left fifteen bits.
3. Perform eight ordered pairs, each writing the 128-fold destination before the 64-fold destination.

| Pair group | Value at 128-fold destination | Value at 64-fold destination |
|---|---|---|
| First pair | Fourth input | Fifteen-bit-shift-derived halfword |
| Next three pairs | Fourth input | Low sixteen bits of the address shifted left seven bits |
| Final four pairs | Zero | Same seven-bit-shift-derived halfword |

No read of the originally designated halfword is represented in this group.

### Shared-source clearing snapshots

The next group reads one shared 32-bit source three times before any clearing store:

- First read: supplies the final four destinations.
- Second read: supplies the second destination.
- Third read: supplies the first destination.

No dependency call intervenes in this read/store group. Six halfword-zero stores follow:

| Store order | Numeric destination |
|---|---|
| First | Third snapshot multiplied by 64 |
| Second | Second snapshot multiplied by 32 |
| Third | First snapshot multiplied by \(2^{20}\) |
| Fourth | First snapshot multiplied by \(2^{19}\) |
| Fifth | First snapshot multiplied by \(2^{20}\) |
| Sixth | First snapshot multiplied by \(2^{19}\) |

The last four stores retain the first snapshot even if an earlier store aliases the shared source. Equality of the three snapshots is not established.

### Five reset-associated clearing boundaries

Five explicit zero assignments to reset-associated shared storage occur at distinct boundaries:

| Clear | Position and following events |
|---|---|
| First | After the six shared-source halfword clears. Followed by four calls: four explicit zero arguments, no explicit arguments, two explicit zero arguments, and no explicit arguments. |
| Second | After those four calls. Followed by eight calls, initially with four zero arguments and subsequently with transformed returned values. |
| Third | After those eight calls. Precedes the extended split-result and dependency-derived halfword phase. |
| Fourth | After that phase’s tail of doubled/base and scaled halfword writes. Precedes fourteen calls whose explicit arguments reduce to zero. |
| Fifth | After those fourteen calls and twelve zero-address halfword stores. Precedes a split-result interaction leading to another result-directed clearing destination. |

These are distinct shared-state changes, not one persistent reset condition. Intervening dependencies may modify the storage. Shared-symbol extent and overlap remain unresolved.

### Dependency-derived halfword destinations

The middle prefix constructs destinations from primary dependency results and high halves of split results. Destination families include:

- Twice an address-like quantity and that quantity itself.
- An address-like quantity plus an extracted displacement.
- A 256-fold destination.
- A 256-fold destination plus a separately returned displacement.

**The extracted displacement has an established numeric alignment invariant under the conditional arithmetic interpretation.** At every represented use of the low-24-bit/right-fourteen extraction, the address-like quantity has first been formed by shifting a 32-bit value left sixteen bits. Consequently:

- The quantity’s low sixteen bits are zero.
- Its low twenty-four bits contain only eight potentially nonzero bits, in positions sixteen through twenty-three.
- Shifting those low twenty-four bits right fourteen yields four times an unsigned eight-bit value.
- The extracted displacement therefore belongs to \(\{0,4,8,\ldots,1020\}\).
- Adding it to the quantity produces a numerically four-byte-aligned destination.

Thus an extracted displacement of 1, 2, 3, or 1,023 is not possible at these sites. This numeric property does **not** establish mapped storage, permissions, pointer validity, or satisfaction of environment-specific access requirements.

The **separately returned displacement is different**. It comes from an indirect dependency and is added to the 256-fold destination. No corresponding range or alignment restriction is established. In particular, the extracted displacement’s four-byte alignment must not be applied to that returned displacement.

The store groups differ: some repeat doubled-address stores; some zero a destination before overwriting it; some carry an earlier halfword into an extracted-offset store. For returned-displacement groups, calls precede displacement acquisition, and the displaced destination is written before the unoffset 256-fold destination.

Many stored halfwords reduce to zero because their source quantities have zero low sixteen bits. This does not make the entire phase zero-valued. Masking a quantity to thirty bits, shifting right twenty bits, and then left fifteen bits can produce halfword 0x8000 when bit twenty was set.

The tail includes further doubled/base writes and four alternating scaled zero stores before the fourth reset-associated clear.

### Zero-address and result-directed clearing

After the fourth reset-associated clear and its fourteen following calls, twelve distinct halfword-zero stores have numeric destination zero under the represented data flow.

These are access attempts, not null checks. An invalid address zero can prevent further progress.

Following the fifth reset-associated clear:

- One primary-result destination receives a doubled-address/base-address zero-store pair.
- Three later secondary-result destinations each receive that pair twice.
- A fourth secondary-result destination receives the pair once.

Every pair writes the doubled destination first. The secondary-result interface and storage ownership are unresolved.

### Selector-directed byte writes

A recurring operation reads an unsigned byte as a numeric selector and writes to **seventeen plus the selector value**. The destination is not seventeen bytes beyond the selector’s source address.

Selector-directed destinations range from numeric address 17 through 272. Stored data include low bytes of results, scaled results, full-width word reads, zero, and unsigned-right-shifted values.

Selector sources include primary and secondary results, high halves of split results, scaled quantities, and carried address-like values advanced by eight bytes.

Calls frequently separate a data write from a later selector reread and zero or transformed-data write. The same selector-source address need not produce the same destination twice.

Where an operation requires both a selector read and a word-data read, both precede the byte store. Their relative read order is not uniformly established.

### Word fields and direct byte fields

Repeated word stores use a twenty-byte displacement from differently scaled quantities. Values include zero, selector values, carried addresses, transformed results, shared snapshots, and other word reads.

Some groups read words at a computed base and four bytes beyond it, then pass the address twelve bytes beyond that base to a dependency. This establishes widths and offsets, not a complete record layout, semantic field names, or ownership.

Direct byte writes, distinct from selector-directed writes, include:

- Paired stores at offsets seventeen and one, in that order.
- An address-derived low-byte store at offset twenty-eight.
- A store of eight at offset seventeen of a carried base, followed by five calls, then a store of five at the same carried-base offset.

### Miscellaneous shared-state captures

Miscellaneous shared storage is first explicitly assigned zero after the result-directed halfword clears and before the major selector/word phase.

Later, before its second explicit clear, it is read once. This snapshot is carried across seven indirect calls and shifted left five bits for a word store at four times a dependency result plus twenty. That store uses the earlier snapshot, not a fresh shared-state read.

Much later, after another selector/word group, the miscellaneous storage is explicitly cleared again. Two independent subsequent reads have different roles:

1. Five calls execute, followed by a dependency-directed word-zero store.
2. The first post-clear miscellaneous snapshot is captured. It supplies its low byte, its value shifted left two bits, and its unsigned values shifted right six and twenty-two bits.
3. Further calls, fresh reset-related address reads, direct byte writes, and a reset-derived word operation occur.
4. A second post-clear miscellaneous snapshot is captured and multiplied by \(2^{25}\) to form a word-store base.
5. Five calls intervene before the carried reset-derived word is stored at that captured base plus twenty.

Neither post-clear snapshot is established to equal zero. Neither may replace the other or the pre-clear snapshot: intervening dependencies may change shared storage.

### Separate reset-related address reads

A reset-related address-valued shared location is read three times at separated points:

- The first snapshot supplies a direct byte destination at offset seventeen, receiving zero.
- After the later miscellaneous clear and first miscellaneous reread, the second snapshot supplies the direct destination for that miscellaneous snapshot’s low byte.
- After nine intervening calls, the third snapshot supplies the direct destination for the same miscellaneous snapshot shifted right twenty-two bits.

The third reset-related snapshot is then carried across five calls. A word is read at 64 times that captured value. The obtained word is stored at four times its own value plus twenty, and later at the destination formed from the second post-clear miscellaneous snapshot.

The three reset-related reads are independent.

### Independent word reads at numeric address 68

Three separate 32-bit reads use numeric address 68:

1. After the direct byte store of eight, a read supplies an argument to the next call alongside a carried transformed word.
2. After five calls and the direct byte store of five, a fresh read supplies another call argument.
3. Much later, after the miscellaneous/reset sequence and further selector interactions, a fresh read supplies a word store at eight times a dependency result plus twenty.

A fourth, distinct word read uses address 68 plus an offset obtained by masking a dependency result to thirty bits and shifting right twenty bits. **This offset ranges from 0 through 1,023 without the multiple-of-four restriction.** It is not the low-24-bit/right-fourteen extraction described earlier. The access remains separate even when its offset is zero.

### Supervisor-associated output and terminal cycle

A dependency-produced unsigned 32-bit value is shifted right eighteen bits and assigned to supervisor-associated shared storage. The immediately following call receives that reduced working value three times, without rereading the shared location.

The reduced value is at most 16,383; shifting it unsigned right nineteen bits therefore yields zero. Another late result undergoes the same reduction without an established corresponding shared-state assignment.

Before the terminal loop, a selector is read from numeric address one. The low byte of a fourfold dependency result is stored at seventeen plus that selector.

The loop carries an argument, a selector, and a byte-data carrier. Initially, the argument and byte-data carrier equal that fourfold result. Each iteration has two ordered groups of five calls:

- The first group begins with the carried argument and the carried selector shifted left eighteen bits.
- Between groups, address one is reread, and the low byte of the byte-data carrier shifted unsigned right twenty-two bits is stored at seventeen plus the new selector.
- The second group begins with a fourfold result from the first group.
- Its final result supplies the next fourfold argument; the byte-data carrier becomes zero.

The first loop-body byte store can be nonzero. Later stores at that site request zero, with destinations determined by fresh selectors.

No loop exit is represented. Infinite successful execution is not guaranteed.

## Side effects

Direct effects include byte, halfword, and word accesses; five reset-associated clears; two miscellaneous clears; and the supervisor-associated assignment.

Dependencies may inspect or alter memory between direct events. No global preservation, atomicity, barrier, concurrency discipline, rollback, or transaction boundary is established.

Earlier writes may remain visible when a later access faults or a call fails to return. No error-return or recovery protocol is represented.

Numeric alignment of the extracted-offset destinations does not change these permissions, ownership, or failure limitations.

## Dependencies

The supplied identity mapping establishes only **F-f8adde5068dc**. No opaque IDs are supplied for its indirect dependencies; their identities are **documented_only** rather than assigned invented IDs.

Dependencies consume transformed arguments, supply primary and secondary results, and separate observable memory operations. Similar target constructions do not establish identical callees.

No dependency is assumed to return normally, preserve globals, or borrow, retain, release, allocate, or own passed storage. Calls without explicit arguments retain unresolved machine-level interfaces.

## Acceptance examples

These examples are conditional static consequences, not runtime observations.

1. **Clearing snapshots.** If the three shared-source reads yield 1, 2, and 3 in read order, the six halfword-zero destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

2. **Aliasing after capture.** If the first clearing store changes the shared source, the remaining stores still use their already captured snapshots.

3. **Store multiplicity.** Reaching the argument-dependent group entails eighteen stores even when destinations alias or values coincide.

4. **Address-derived halfword.** An odd third-input address gives 0x8000 for the fifteen-bit-shift-derived halfword; an even address gives zero. Neither case establishes address validity.

5. **Extracted-offset boundary.** A precursor value of 0x000000FF gives shifted quantity 0x00FF0000, extracted displacement 1,020, and destination 0x00FF03FC. The destination is divisible by four.

6. **Zero extracted offset.** A shifted quantity of 0x01000000 has zero low twenty-four bits, so the extracted displacement is zero and the offset destination equals the quantity. Its store remains a distinct event.

7. **Returned displacement remains unrestricted.** If a separately returned displacement is one, adding it to a 256-fold base produces a numerically unaligned destination. The extracted-offset invariant does not exclude this case; access success remains environmental.

8. **Nonzero middle halfword.** Bit twenty set in the masked right-twenty/left-fifteen transformation produces halfword 0x8000.

9. **Selector interpretation.** Selector 0x20 chooses numeric destination 0x31 regardless of the selector-source address.

10. **Miscellaneous snapshots.** A pre-clear snapshot of 3 supplies word data 96 after the specified calls even if shared storage changes to 9. If later post-clear snapshots are 0x00400001 and 2, the first supplies low-byte and right-twenty-two byte data 0x01; the second supplies destination 0x04000014.

11. **Independent rereads.** Different reset-related snapshots select their respective destinations. Different words obtained by the three address-68 reads supply their respective call arguments or store data; one cached value is insufficient.

12. **Failure and loop transition.** An unwritable address zero may fault on a reached halfword store. If execution instead reaches the loop with byte-data carrier 0x00C00000, its first loop-body byte store requests 0x03; later iterations request zero using fresh selectors.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid invocation context.
- Dependency identities, signatures, result channels, and memory effects.
- Shared-symbol widths, extents, and overlap.
- Endianness, memory mapping, access permissions, and fault behavior.
- Environment-specific alignment requirements and pointer validity.
- Signed arithmetic, pointer conversions, and address-wrap semantics.
- Relative order of independent reads within some expressions.
- Ownership and lifetime requirements.
- Effects of omitted unreachable regions and representation boundaries.

Under the conditional bit-vector interpretation, the extracted displacement’s range, four-byte spacing, and resulting numeric destination alignment are established—not unresolved. The separately returned displacement and the distinct thirty-bit/right-twenty extraction do not inherit those restrictions.

## Evidence

This contract derives from static examination of the supplied representation, not from the prior document or reviewer assertions.

The represented data flow establishes that every low-24-bit/right-fourteen extraction consumes a quantity previously shifted left sixteen bits. Its low sixteen zero bits establish the displacement set from 0 through 1,020 in steps of four and the resulting numeric four-byte alignment. Dependency-returned displacements lack that construction.

The representation also establishes the ordered snapshots, clearing boundaries, carried values, independent shared-state and address-68 reads, access widths, dependency boundaries, and terminal cycle described above.

Warnings concerning omitted unreachable regions and overlapping shared symbols limit completeness and layout confidence; they do not establish additional behavior.

No dependency implementations were inspected. No runtime execution or tests have been performed.
