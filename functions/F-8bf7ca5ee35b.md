<!-- Trusted provenance: F-8bf7ca5ee35b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8bf7ca5ee35b

## Purpose

F-8bf7ca5ee35b performs an ordered sequence of indirect invocations and fixed-width value transformations, followed by mixed-width memory mutation and a final unresolved indirect transfer.

No application-level purpose is established. Constants that resemble printable characters do not establish text output. Stores of computed bases into fields at those bases do not establish a particular data structure. Allocation, formatting, parsing, and object initialization are not established requirements.

This contract distinguishes:

- **Established static evidence:** represented accesses, explicit widths, retained-value relationships, and ordering between separate operations.
- **Inferred intent:** application interpretations; none is required here.
- **documented_only:** behavior unresolved by the supplied representation and unavailable declarations, dependency contracts, or instruction semantics.

Every obligation is conditional on execution reaching the relevant operation. No runtime tests have been performed.

## Interface

### Entry and completion

The represented interface has no explicit parameters and no explicit return value. Implicit inputs include:

- Two incoming 32-bit register-carried values.
- Incoming return-link state used to derive the first indirect target.
- Primary and secondary results of indirect invocations.
- Memory reached through computed addresses.
- Named fixed-address storage.
- An unresolved final transfer target.

No returned object, status code, or success indicator is established. The final transfer receives four represented arguments. A valueless return follows it in the representation; whether that transfer actually allows continuation is **documented_only**.

### Widths and layout

Explicit byte, halfword, and word accesses operate on 8, 16, and 32 bits respectively. Combined dependency results are represented as 64-bit values; their low and high words are bits 0–31 and 32–63.

Explicit byte and halfword stores retain the low eight and sixteen bits. Explicit unsigned-byte loads converted to words produce values from 0 through 255.

A value conversion does not establish the width of an undeclared global’s storage access:

- Eight-bit narrowing before a named-global assignment does not prove a byte store.
- Assignment of a 32-bit expression does not prove a word store.
- Capture into a 32-bit retained value does not prove a word-sized source read.
- Conversion of the global associated with address 5 to unsigned 32 bits does not prove an unsigned-byte source access.

These distinctions apply to every named global lacking a declaration.

Unsigned 32-bit shifts discard shifted-out bits; logical right shifts insert zeros. Arithmetic relationships stated modulo \(2^{32}\) use a fixed-width interpretation. Signed-looking addition, multiplication, and shifts do not establish portable overflow semantics or exact instruction behavior.

Numerical high/low word extraction does not establish memory byte order. Offsets below are byte displacements, not evidence of object types, allocation sizes, or field ownership.

### Preconditions

Every reached indirect target must be callable, and every reached memory access must be supported by the environment. No visible validation establishes either condition.

Address mapping, permissions, alignment, object boundaries, and the significance of small absolute addresses are environmental matters. Normal continuation also requires preceding dependencies to return with usable results. These are preconditions, not checks performed by this function.

## Behavior

### Indirect invocation phase

The initial phase is a long, straight-line sequence of indirect invocations. Targets are derived from incoming link state or embedded continuation-related values using a displacement of 4094 bytes.

No conditional branch or loop is visible in this phase. Subject to normal returns, the represented invocation order is significant. An invocation remains potentially effectful even when its primary result is discarded.

Argument relationships include:

- Logical right shift by two of an incoming unsigned word.
- Selection of the other incoming word’s upper ten bits, placed beginning at bit 10.
- Left shifts by eight of returned values.
- Extraction of bits 20–23 after masking to 24 bits.
- Forwarding of high words from combined results and secondary register-carried results.
- Explicit zeros and retained values reused after intervening invocations.

Later arguments select low fields of 11, 13, 17, 19, 20, 21, and 24 bits, and portions of combined results above bit positions 34, 36, and 44. Some transformed quantities occupy multiple argument positions.

A left shift followed by a right shift cannot generally be cancelled: the first operation may discard information. Locally zeroed retained values remain zero through their subsequent local shifts, but calls receiving those values are not thereby removable.

The full invocation trace is not resolved here into a dependency API. Callable identities, secondary-result validity, register preservation, and external effects remain **documented_only**.

### Direct-store boundary

The following mathematical labels describe retained relationships, not recovered interface or source identifiers:

- **Packed base:** a dependency result shifted left by 25.
- **Scaled base:** another dependency result multiplied by \(2^{25}\).
- **Small index:** a result shifted left by eight, masked to 15 bits, then logically shifted right by six.
- **Shifted token:** another retained result shifted left by eight.
- **Boundary result:** the combined result of the last invocation before direct stores.

Under fixed-width arithmetic, the small index selects seven input bits and places them beginning at bit 2. Its possible values are multiples of four from 0 through 508; twice that index ranges from 0 through 1016 in multiples of eight.

At the boundary, a word at the boundary result’s high-word base plus 20 receives the packed base. Next, a byte at packed-base offset 9 receives the high word’s low byte. A word at the boundary result’s low word multiplied by 256, plus 84, then receives the scaled base. Finally, packed-base offset 9 receives the packed base’s low byte.

The packed base has 25 low zero bits, so the last byte store writes zero. This does not eliminate the earlier byte store at that address.

### Early mixed-width mutation

The early mutation region includes these ordering constraints:

- Scaled-base offset 20 is cleared before a later word capture from that location.
- An unsigned byte captured at scaled-base offset 5 is zero-extended for a word publication at scaled-base offset 52.
- The word at twice the small index plus 20 is cleared repeatedly.
- Two consecutive identical byte stores target twice the small index plus 21.
- The shifted token is narrowed into scaled-base offset 17; that byte is subsequently cleared.
- The global associated with address 5 is converted to unsigned 32 bits and used as a base.
- A word at offset 84 from that converted-global base is captured before the location is overwritten.

Let \(L\) be the retained 32-bit word captured from that converted-global base at offset 84. Later relationships include \(4L\), \(8L\), and an adjusted quantity

\[
A \equiv 4L-150 \pmod{2^{32}}.
\]

The retained base used in the late phase is

\[
B \equiv 4A \equiv 16L-600 \pmod{2^{32}}.
\]

The intervening region uses word captures through offsets 4, 100, and 116 as additional bases. It publishes computed bases into their own offset-20, offset-36, or offset-84 locations, exchanges retained quantities through offset-68 locations, and performs repeated byte publications at offsets 9, 13, and 21. Explicit unsigned-byte reads also supply nested address calculations through offset 116.

These relationships do not prove independence. For example, a byte at base plus 21 overlaps a word beginning at base plus 20. Computed locations can also coincide with named fixed-address storage.

Consequently, an earlier clear does not unconditionally determine a later load. Reads consume memory at their represented positions, not an entry-time snapshot. Internal evaluation order within a single expression containing multiple reads remains **documented_only**.

### Named fixed-address state

The following addresses identify associated storage, without establishing its access width:

| Associated address | Represented value relationship |
|---|---|
| 5 | Read and convert to unsigned 32 bits for use as a base |
| 1 | Assign an eight-bit narrowing of twice the small index |
| 21 | Assign another eight-bit narrowing of twice the small index |
| 84 | Assign the expression formed by shifting \(L\) left by one |
| 96 | Assign numerical value 32 |
| 169 | Capture into a retained 32-bit value in the late phase |
| 58 | Assign an expression using a character-width conversion of \(A\), multiplication by eight, and addition of 48 |
| 103 | Assign an eight-bit narrowing of the address-169 capture; later read freshly three times |
| 33 | Assign the result of the first fresh address-103 read |

The character conversion in the address-58 expression leaves signedness-dependent interpretation unresolved; the destination declaration is also absent.

The address-5 conversion occurs after the initial duplicate doubled-index byte stores and before the address-1 assignment. The address-84 assignment separates computed word stores at the doubled-index location. The address-21 assignment follows another duplicate byte pair.

A separate fixed-storage read captures a **publication base**, denoted \(P\). The address-96 assignment occurs after that capture and before repeated publication.

Neither global spelling nor an overlap annotation proves access size, independence, device semantics, or invalidity of a small absolute address.

### Constants and repeated publication

A later region publishes numerical value 58 through explicit byte, halfword, and word stores at three computed destinations.

A different word destination, \(B+32\), receives 32, then 47, then the zero-extended result of an unsigned-byte read at \(B+4\), then 32 again. The byte read occurs after the store of 47 and before its resulting word publication.

The repeated publication region retains \(B\), \(P\), and a scaled value obtained from an earlier memory capture. Each group publishes, in order:

- That scaled value as a word at offset 84 from a scaled computed base.
- The low byte of \(B\) at \(P+25\).
- The low byte of \(P\) at \(B+17\).
- The scaled computed base as a word at \(P+52\).

The first group uses \(8L\) as its computed base; subsequent groups use \(8A\). The later groups repeat without a represented condition or loop.

Exact multiplicity is **documented_only** in this contract. Repetition must not be reduced to one equivalent set of final assignments: aliasing, faults, and access observers can distinguish the intermediate writes.

### Late captures, publications, and fresh reads

Let \(W\) denote the retained **working base** used after repeated publication.

The function first captures the address-169 global into a 32-bit retained value and captures a word through an earlier scaled base at offset 116. The address-58 assignment follows. It then captures a word from \(W+20\), denoted \(E\), and a word from \(B+4\).

Initial late publications place retained bytes at \(W+13\), \(B+13\), and \(B+9\); the byte at \(B+8\) receives 108. A word at \(W+84\) receives \(W\).

The address-103 interactions are distinct:

1. It receives an eight-bit narrowing of the retained address-169 value.
2. After a word capture from \(W+68\), a fresh address-103 read supplies the address-33 assignment.
3. After further memory mutation, another fresh read supplies a byte store at \(B+9\).
4. After additional mutation and a word capture from \(B+84\), a third fresh read supplies another byte store at \(B+9\).

There is no established substitution of the address-169 capture for these reads.

Between the first and second fresh reads, the function publishes the low byte of the \(W+68\) capture at \(B+16\), publishes that captured word at \(P+84\), performs the variable-shift byte publication described below, and overwrites \(P+84\) with \(B\).

It then captures a word at \(B+64\), publishes the earlier \(B+4\) capture as a word at \(P+116\), and writes the captured \(B+64\) word at \(B+16\). This replacement is a **32-bit word store**, not another byte store. A word at \(P+68\) receives \(W\).

Between the second and third fresh address-103 reads, a retained byte is stored at \(W+9\), the address-169-derived retained word is stored at \(B+68\), and a word is captured at \(B+84\). Denote that last captured base by \(R\).

Every fresh global read therefore occurs against potentially changed storage. Its source width, signedness, and read effects remain **documented_only**.

### Variable shift and final updates

The variable right shift operates on the retained \(W+68\) word and supplies a byte publication at \(W+1\). Its represented count is the low byte of \(B\):

\[
B\bmod256 \equiv 16L+168 \pmod{256}.
\]

Possible counts are exactly \(8+16k\), for \(0\leq k\leq15\): 8, 24, 40, through 248. Only 8 and 24 are below 32. Executions may realize a subset.

This constraint does not resolve signed-right-shift behavior, sign propagation, counts at least 32, or instruction-level count normalization.

After the third address-103 read, the earlier offset-116 capture supplies narrowed byte publications at \(R+13\) and \(W+17\). Between these publications, \(W+84\) is replaced with retained word \(E\), and a word is captured from \(B+20\), denoted \(T\). The low byte of \(R\) is then stored at \(B+9\), and the full word \(R\) at \(B+68\).

The final capture and mutation sequence distinguishes three bases and two separate offset-100 reads:

- A word captured from \(W+4\) supplies a new base, denoted \(H\). The halfword at twice \(H\) receives 101.
- **After that halfword store**, a word is captured from \(H+100\), denoted \(C\).
- The byte at \(R+17\) then receives the low byte of \(T\), followed by a word store of 100 at \(R+84\).
- **Only after the store of 100**, a word is captured from \(H+116\), denoted \(D\).
- A subsequent, separate word capture from \(W+100\) produces another base, denoted \(J\).

These positions matter even when computed addresses alias. In particular, \(D\) is a post-store capture relative to the store of 100; it is not captured alongside \(C\) before that store. The later capture \(J\) is neither \(C\) nor an automatically interchangeable read.

The remaining writes publish the low byte of \(H\) at \(W+9\), write retained word \(C\) at \(J+84\), and finally write retained word \(J\) at twice \(C\).

The final transfer receives, in order:

1. 114.
2. \(C\), captured from \(H+100\).
3. \(E\), captured earlier from \(W+20\).
4. \(D\), captured from \(H+116\) after the word store of 100.

The separate \(W+100\) capture supplies the destination base for the penultimate word store and the value written by the final word store. It does not directly supply a final-transfer argument.

## Side effects

Observable effects include indirect invocations, computed-address reads and writes, named-global accesses, and the final transfer.

No explicit allocation or release primitive is established. Unknown dependencies may allocate, release, retain references, mutate globals or reachable memory, fail, or not return. Their absence cannot be assumed.

Direct stores establish neither ownership acquisition nor ownership transfer. Computed destinations are not proven to designate allocated objects.

No transaction, rollback, locking, local error status, or represented recovery path is visible. If execution stops at a fault or non-returning dependency, completed effects are not promised to be undone.

Idempotence, reentrancy, thread safety, and access atomicity are not established. Equal final memory contents do not prove equivalent behavior.

## Dependencies

F-8bf7ca5ee35b is the only supplied opaque function identity. No opaque IDs are available for the indirect dependencies; no identities or equivalences are invented.

Their interfaces, result validity, register preservation, memory effects, ownership rules, failures, and return behavior remain **documented_only**.

The initial target depends on incoming link state. The final target has a separately unavailable contract. Invocation order does not imply that any dependency preserves globals.

## Acceptance examples

These examples are conditional static obligations, not executed tests.

### Boundary overwrite and index bounds

If the boundary high word has low byte 171, the first byte publication at packed-base offset 9 writes 171. The later publication writes zero. Both accesses remain significant.

When the seven selected index bits are all zero, the small index is zero; when all are set, it is 508. The doubled values are zero and 1016.

### Explicit versus undeclared access width

If the explicit unsigned-byte read at scaled-base offset 5 yields 255, its word publication contains 255, not a sign-extended all-ones word.

By contrast, the eight-bit conversion for the address-1 assignment does not require a one-byte destination access. Assigning 32 at address 96 likewise does not independently require a word store.

### Fresh global reads

Suppose the retained address-169 value has low byte 171. Its address-103 assignment supplies that narrowed value.

If permitted storage behavior subsequently yields 18, 52, and 86 on the three fresh reads, the address-33 assignment is supplied by 18, subject to destination conversion. The two designated byte stores at \(B+9\) receive 52 and 86. Replacing all three reads with 171 violates the represented access sequence.

### Converted base and shift count

If the address-5 conversion yields \(0x12345678\), its subsequent offset-84 access uses \(0x123456cc\) under a 32-bit address interpretation, not \(0x78+84\).

For \(L=38\), \(B=8\) and the shift count is 8. For \(L=39\), the count is 24; for \(L=40\), it is 40. The last case does not justify silently normalizing 40 to 8.

### Store-before-capture aliasing

Assume ordinary memory, supported accesses, and no external mutation. If \(H+116\) equals \(R+84\), the capture \(D\) observes the preceding word store of 100. The final transfer’s fourth argument is therefore 100.

A capture moved before that store could observe another value and would not satisfy this ordering obligation.

### Distinct offset-100 captures

Suppose the capture at \(H+100\) yields 7 and the later capture at \(W+100\) yields 9, with supported, non-conflicting accesses. The penultimate word store writes 7 at \(9+84\); the final word store writes 9 at twice 7.

The final transfer’s second argument remains 7. Using the later value 9 for that argument conflates separate captures.

### Interruption

If a reached access is unsupported, no error status or rollback is specified. Previously completed effects are not promised to be reversed.

## Uncertainties

The following remain **documented_only**:

- Application purpose and data-structure interpretation.
- Dependency identities, complete interfaces, and full invocation trace.
- Named-global declarations, access widths, signedness, and conversion details.
- Exact repeated-publication multiplicity in this contract.
- Memory mapping, overlap, object boundaries, ownership, and device semantics.
- Byte order, alignment, atomicity, signed overflow, and instruction fidelity.
- Internal evaluation order within expressions containing multiple reads.
- Variable-right-shift semantics and final-transfer return behavior.

The late ordering between the halfword store, the two \(H\)-based captures, the intervening store of 100, and the separate \(W+100\) capture is established, not an unresolved choice.

## Evidence

The supplied static representation supports this contract. Prior prose, feedback, comments, and overlap annotations are not independent authority.

Explicit access forms establish byte, halfword, and word distinctions. Undeclared globals establish value relationships without independently establishing storage widths.

Separate late accesses establish three fresh address-103 reads. The final region separately establishes the \(H+100\) capture before the store of 100, the \(H+116\) capture after that store, and the later \(W+100\) capture with different downstream uses.

The retained-base and shift-count constraints follow from fixed-width scaling, subtraction, and low-byte selection.

No implementation access, instruction inspection, execution, runtime tests, or external validation has been performed.
