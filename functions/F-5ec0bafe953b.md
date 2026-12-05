<!-- Trusted provenance: F-5ec0bafe953b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5ec0bafe953b

## Purpose

F-5ec0bafe953b performs an ordered sequence of indirect calls, calculated-address memory transactions, and shared-state mutations. Its represented control flow ends in unconditional repetition. No normal return is represented.

The established behavior is an access-and-call sequence, not a bounded-buffer operation. Numeric addresses participate in multiplication, masking, and shifts. Repeated writes and fresh reads remain distinct events even when ordinary, stable memory would make them appear redundant.

**Inferred intent:** Some clearing and narrow-write sequences resemble initialization or low-level control. No device, protocol, object model, or successful initialization outcome is established.

This contract describes the supplied static representation. Executable reachability, recovered-interface completeness, and validity of the calculated accesses remain unresolved.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit opaque value | No explicit body use. |
| Second argument | 32-bit opaque value | No explicit body use. |
| Third argument | Pointer to a signed 16-bit quantity | Numeric address operand and direct destination of a 16-bit store. |
| Fourth argument | 16-bit opaque value | Value for repeated initial halfword stores. |

The third argument supplies no length or capacity. Address multiplication is not array-relative indexing. No initial read of its pointed-to quantity is represented.

The first two arguments are unused in explicit expressions; incomplete calling-convention evidence prevents a stronger claim about their irrelevance.

### Additional entry context and result channels

Effective inputs also include:

- A 32-bit entry quantity shifted left by four for the first call.
- A signed 16-bit entry quantity shifted left by five for initial stores.
- Link-related entry context used to form the first indirect target.
- Primary and secondary call-result channels.
- Results represented as 64-bit quantities, subsequently separated into low and high 32-bit components.

These channels cannot be replaced with an ordinary, single-result interface without further evidence.

### Outputs, termination, and preconditions

No return value, success status, or output descriptor is represented. Outputs are dependency interactions, memory transactions, and shared-state changes.

If execution reaches the tail and every subsequent access and call completes, execution continues indefinitely. There is no visible fault handler or termination check.

Progress requires executable indirect targets and appropriately readable or writable destinations for every reached transaction, including any target-specific alignment requirements. A non-null third argument is insufficient: later transactions explicitly target numeric address zero.

## Behavior

### Widths, arithmetic, and storage roles

Byte, halfword, and word accesses are respectively 8, 16, and 32 bits. Narrow stores retain the corresponding low bits. Right shifts of unsigned quantities are logical. Some address selectors are masked to 24 or 30 bits before shifting.

Address expressions predominantly use represented 32-bit quantities. Signed multiplication and signed left shifts lack sufficient range guarantees. Uniform modulo-\(2^{32}\) behavior for all expressions is therefore **documented_only**, not an established portable rule. Arithmetic examples below are conditional on valid target interpretation.

The following labels describe storage roles, not disjoint objects:

- **Address slot:** shared 32-bit storage supplying the initial shared-derived destinations.
- **Reset-clear location:** shared storage repeatedly assigned zero.
- **Reset-related view:** shared storage later read for byte destinations and a scaled word lookup.
- **Scratch word:** shared storage cleared, captured, cleared again, and independently reloaded.
- **Reduced-result location:** shared storage receiving an unsigned result shifted right by 18.
- **Fixed word:** the 32-bit quantity accessed at numeric address 68.

Overlap between shared views is unresolved. In particular, resetting one view does not establish the value of every related view. The reset-related view’s original width and extension behavior are not established merely by conversion to a 32-bit quantity.

### Entry calls and argument-derived stores

Four indirect calls precede the first explicit store. The first receives twice the third argument’s numeric address and the additional entry quantity shifted left by four. The third receives twice that address in both represented argument positions. The second and fourth have no explicit arguments.

Let \(P\) denote the third argument’s numeric address, \(V\) the fourth argument, and \(H\) the signed 16-bit entry quantity. Eighteen halfword stores then occur without intervening calls:

| Order | Numeric destination | Stored halfword |
|---|---:|---|
| 1 | \(2P\) | \(V\) |
| 2 | \(P\) | Low 16 bits of \(H\) shifted left by five |
| 3 | \(128P\) | \(V\) |
| 4 | \(64P\) | Low 16 bits of \(H\) shifted left by five |
| 5–10 | \(128P\), then \(64P\), three pairs | \(V\), then low 16 bits of \(128P\) |
| 11–18 | \(128P\), then \(64P\), four pairs | Zero, then low 16 bits of \(128P\) |

The shift of \(H\) precedes storage truncation. Negative signed-left-shift behavior remains unresolved.

Every repeated store is a distinct transaction. Aliasing or side-effectful storage can distinguish them.

### Initial shared captures and reset staging

The address slot is read three times before the following six stores. Let \(A\), \(B\), and \(C\) be the successive captures. The ordered halfword zero-store destinations are:

\[
64C,\quad32B,\quad2^{20}A,\quad2^{19}A,\quad2^{20}A,\quad2^{19}A.
\]

No call intervenes among these reads and stores, but the representation does not establish one stable snapshot. External mutation or storage semantics may distinguish the captures.

The reset-clear location receives five explicit zero assignments in the visible prefix:

1. After these six stores.
2. After the next four calls.
3. After the following eight calls.
4. After the result-derived halfword region and its additional scaled clears.
5. After twelve consecutive zero-address stores.

Initial staging calls receive zeros. Later calls reuse selected results unchanged, duplicated, or shifted, including a left shift by eight. No visible success check precedes reuse.

Calls and calculated writes intervene between shared assignments and later reads. Earlier zero assignments cannot substitute for fresh reads.

### Result-derived halfword region

This region constructs numeric addresses from dependency results, repeatedly using a high 32-bit component shifted left by 16.

For a working address \(W\), recurring destinations include:

\[
2W,\qquad W+((W\mathbin{\&}0xFFFFFF)\gg14),\qquad256W,
\]

and a dependency-produced offset added to \(256W\).

The earliest group stores, in order:

1. Zero at \(2W\).
2. Zero at the mask-derived destination.
3. Low 16 bits of \(4W\) at \(2W\).
4. Low 16 bits of \(W\) shifted left by eight at \(W\).

The next group stores zero at the doubled destination, the preceding captured halfword at the mask-derived destination, zero again at the doubled destination, and a newly truncated shifted address at the direct destination.

Later groups carry halfword captures between groups. Offset-plus-scaled-address stores occur after calls producing their offsets. One stored value results from masking to 30 bits, shifting right by 20, shifting left by 15, and retaining 16 bits. Other offset stores explicitly contain zero. Direct scaled-address stores retain shifted address bits; one group uses a shift by ten rather than eight.

Additional transactions derive a smaller address from the low 24 bits of a working address shifted right by eight, write through that address and its double, and perform further direct and heavily scaled clears.

These destinations are not established fields in a common allocation. Their validity, aliasing, and interpretation remain unresolved.

### Zero-address and secondary-result transactions

A staging region explicitly sets its address-producing quantities to zero. After intervening calls, twelve consecutive halfword zero stores target numeric address zero. No guard skips these stores.

After another reset-clear assignment, a primary result supplies two halfword-clear destinations: doubled address first, direct address second.

Three subsequent secondary-result groups each perform two such ordered pairs. A fourth secondary-result group performs one pair. These secondary outputs are required data channels.

The scratch word is then assigned a known-zero expression.

### Byte-selected updates and word transfers

A long subsequent region reads unsigned lookup bytes and uses their **values**, rather than their lookup addresses, as destination bases. Adding 17 produces byte-store destinations from 17 through 272 inclusive.

Lookup addresses commonly use a scaled selector plus one. Selectors include captured bytes, words, and dependency results; the scales differ between sites.

Stored byte values include:

- Low bytes of shifted dependency results.
- Low bytes of independently read words.
- Zero.
- Portions of captured unsigned words logically shifted right by 22.

A lookup repeated after calls is a fresh read. A later clear can therefore target a different destination.

Word stores use scaled destinations plus 20 and contain zero, byte-derived captures, shifted results, or words read elsewhere. Some word reads use masked-and-shifted selectors plus 20. Recurring offsets do not establish a record schema.

### Scratch-word lifecycle

The scratch word has four distinct access stages:

1. **Initial clear.** The known-zero assignment follows the final secondary-result halfword pair. Calls and a result-derived word clear begin the next region.

2. **First later capture.** Immediately after a result-derived word store, the scratch word is read. Seven calls intervene before that capture, shifted left by five, is stored as a word at another result-derived destination plus 20. This uses the capture, not a post-call reload.

3. **Second clear and reload.** After later record-like accesses and byte updates, the scratch word is set to zero again. Five calls follow, then a zero word store at four times a call result plus 20. Only after this store is the scratch word reloaded. Dependency effects or aliasing of the preceding store can affect the reload.

4. **Independent destination capture.** After further calls and the reset-related transfers below, the scratch word is independently read. Its value multiplied by \(2^{25}\), plus 20, determines a destination captured before five more calls. A later word store uses this captured destination.

No capture may be replaced with an earlier zero or previous capture without an additional stability assumption.

### Reset-related reads and capture lifetimes

Three fresh reset-related reads occur at different points:

- **First capture:** Selects a zero byte store at the captured value plus 17 and subsequently supplies call arguments. After intervening calls and another record-like update, twice this capture plus one selects a fresh lookup-byte read. That lookup is not another shared-view read.
- **Second capture:** Occurs after the second scratch clear, five calls, a result-derived word clear, the scratch reload, and another five calls. Its value plus 17 receives the low byte of the scratch capture.
- **Third capture:** Occurs nine calls later. Its value plus 17 receives the low byte of the same scratch capture logically shifted right by 22.

Five calls after the third capture, a word is read at 64 times that capture. The shared view is not reloaded to form this lookup.

Call the obtained word \(Q\). It is stored at \(4Q+20\). The independent scratch reload then supplies the destination described above. After five calls, the same captured \(Q\) is stored at that destination.

The three reset-related captures need not agree.

### Fixed-word reads and indexed transfer timing

The word at numeric address 68 is independently read for three uses:

1. As a call argument after a direct byte store of 8.
2. As a later call argument after a direct byte store of 5 to the same calculated byte address.
3. Much later, as the value stored at eight times a captured unsigned dependency result plus 20.

These are separate reads, not uses of one cached value.

For the third use and the following indexed transfer, let \(R\) denote the captured unsigned 32-bit dependency result. The established order is:

- Read the fixed word at address 68 and store it at \(8R+20\).
- Form and retain selector \(S=(R\mathbin{\&}0x3FFFFFFF)\gg20\).
- Perform five indirect calls.
- Freshly read the word at numeric address \(68+S\).
- Immediately store that word at \(4L+20\), where \(L\) is the latest of those five call results.

**No indirect call intervenes between the indexed source read and its destination store.** The five calls occur before that fresh source read. They may mutate its source memory; moving the read before them is not equivalent.

The selector ranges from 0 through 1023, so indexed source addresses range from 68 through 1091. This is a byte displacement, not a word-index displacement; alignment is not guaranteed. Selector zero makes this read address coincide with the fixed-word address, but does not make the read cached or earlier.

If source and destination overlap, the source word is read before its value is written. The absence of an intervening call does not establish atomicity or exclude external mutation.

Other accesses include ordered byte stores at offsets 17 and 1 from a common calculated base, word reads at a base and base plus four, and dependency arguments pointing twelve bytes beyond such bases. No ownership or complete layout follows from these offsets.

### Reduced result and unconditional tail

An unsigned 32-bit result shifted right by 18 is written to the reduced-result location. At that write event its value lies between 0 and 16,383. Shifting that captured reduced value right by 19 yields zero.

A separate later result receives the same reduction for call arguments without another explicit write to this shared location.

Additional word transfers precede the tail. A selector is set to zero, a dependency result is shifted left by two, and a byte is freshly read at address one. The low byte of the shifted result is stored at that lookup byte’s value plus 17.

Each tail iteration performs:

- Five indirect calls.
- A fresh byte read at address one and a byte store at the selected value plus 17.
- Five further indirect calls.

The first iteration stores the low byte of the captured pre-tail shifted result logically shifted right by 22. At the iteration’s end, the supplying capture becomes zero; later iterations store zero at this site.

The second call group produces a result shifted left by two for the next iteration’s first call group. The freshly selected byte also influences the next iteration’s arguments. Zero-valued stores do not terminate repetition.

## Side effects

The body performs 8-, 16-, and 32-bit memory accesses, shared-state clears and reloads, and extensive indirect calls.

Ordering described here is representation-level ordering. Atomicity, hardware visibility, synchronization, barriers, interrupt exclusion, and memory-mapped-device semantics are not established.

No explicit allocation or release primitive is identifiable. Dependencies may allocate, release, retain, or mutate memory. Neither address construction nor writing through an address establishes ownership or ownership transfer.

No validation, error status, rollback, cleanup, or exception-handling path is visible. A fault or nonreturning dependency can leave a completed prefix of mutations.

## Dependencies

F-5ec0bafe953b is the only supplied opaque function identity. No opaque IDs or contracts are supplied for its indirect callees. Their identities are **documented_only**; this contract does not invent identities or equate similar-looking call targets.

The first target depends on entry context. Later targets use represented code-location arithmetic.

Dependencies must not be assumed to preserve shared storage, pointed-to memory, ownership, or other result channels. Normal return is not guaranteed. No standard runtime, device, or memory-management API is established.

## Acceptance examples

These are conditional static obligations, not runtime observations. Each assumes the relevant accesses complete and the arithmetic has the stated target interpretation.

### Initial writes and distinct shared captures

For \(H=3\), the second and fourth initial stores contain halfword value 96. For \(V=0xA55A\), four writes of that value to \(128P\) precede four zero writes there.

If the three address-slot reads yield 1, 2, and 3, the six halfword-clear destinations are:

\[
192,\ 64,\ 1{,}048{,}576,\ 524{,}288,\ 1{,}048{,}576,\ 524{,}288.
\]

Using one shared capture for all destinations changes behavior.

### Scratch and reset capture lifetimes

If the first later scratch capture is 3 and calls subsequently change shared scratch storage to 9, its shifted word store still contains 96.

If the second scratch clear is followed by mutation to 7 before the specified reload, the later low-byte update uses 7.

An independent destination-producing scratch capture of 2 selects address 67,108,884. Subsequent scratch mutation does not redirect that store.

A third reset-related capture of 3 selects the later scaled word lookup at address 192, even if calls subsequently change the shared view.

### Fresh fixed-word and indexed reads

Different values obtained by the three fixed-word reads remain associated with their respective uses.

For \(R=0x00400000\), selector \(S\) is 4. The third fixed-word use reads address 68 and stores at address 33,554,452. Five indirect calls then precede a fresh word read at address 72.

If those calls change the word at address 72 from 11 to 29, and the latest call result is 10, the indexed transfer reads 29 and immediately stores it at address 60. No dependency call occurs between that source read and store. Reading 11 before the five calls would violate the represented timing.

For selector zero, the indexed transfer freshly reads address 68 after the five calls; it does not reuse the preceding fixed-word capture.

### Lookup selection, reduction, and repetition

A lookup byte of 200 selects byte destination 217. A later fresh lookup yielding 7 selects destination 24, even at the same lookup address.

An unsigned result of 0xFFFFFFFF reduces to 0x3FFF after logical right shift by 18.

A pre-tail shifted capture of 0x00C00000 produces first-tail byte value 3. Later tail iterations store zero while calls continue under normal-completion assumptions.

## Uncertainties

The following remain **documented_only**:

- Recovered-interface completeness and executable reachability.
- Signed overflow, signed shifts, and address-conversion semantics.
- Target byte order, address width, alignment rules, and memory map.
- Exact widths and overlap of incompletely typed shared views.
- Whether accesses involve ordinary memory, externally mutable storage, or devices.
- Indirect dependency identities, contracts, ownership effects, and result-channel conventions.
- Validity of zero-address and potentially unaligned accesses.
- Fault behavior and external termination mechanisms.
- Functional interpretation beyond the established transactions.

These uncertainties do not remove established ordering obligations, particularly the five calls before the fresh indexed word read and the immediate following store.

## Evidence

**Established static evidence:** The supplied representation supports the input forms, distinct address-slot reads, ordered narrow and word transactions, scratch lifecycle, reset-related captures, independent fixed-word reads, indirect result propagation, and unconditional tail described above.

For the indexed word transfer, static ordering places the third fixed-word read and store before selector capture, five indirect calls before the fresh indexed source read, and no call between that read and its destination store.

**Evidence limitations:** Supplied annotations report removed unreachable regions, overlapping shared symbols, and restarted analysis processing. These limit confidence in executable interpretation; they do not establish additional behavior.

**Inferred intent:** Initialization or low-level control is plausible but unverified.

**Verification status:** Static analysis only. No tools, implementation access, execution, or runtime tests were used. Acceptance examples are conditional consequences of the supplied representation, not observed results.
