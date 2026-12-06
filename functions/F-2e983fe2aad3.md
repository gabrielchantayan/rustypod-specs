<!-- Trusted provenance: F-2e983fe2aad3; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2e983fe2aad3

## Purpose

F-2e983fe2aad3 performs an ordered sequence of indirect calls, 32-bit memory updates, byte-selected writes, conditional processing, and two loop regions. No application-level purpose is established.

The visible control flow has no normal return. If execution reaches the final loop, it repeats indefinitely unless a dependency or memory operation prevents further progress. The earlier loop has an unresolved overflow-based continuation condition.

This is a contract for the supplied static representation, not a validated public API. It distinguishes established operations, arithmetic conclusions conditional on 32-bit truncation, and behavior that remains **documented_only**.

## Interface

### Explicit arguments

| Position | Displayed width | Established use |
|---|---:|---|
| First | 32 bits | No direct use is visible. |
| Second | 32 bits | Selects an initial word-store address and is passed to the first dependency. |
| Third | 32 bits | No direct use is visible. |
| Fourth | 32 bits | Shifted left by 25 and stored as a word. |

The second argument is used arithmetically. Its classification as pointer, index, handle, or ordinary integer is unresolved.

### Additional execution state

Execution also depends on:

- An incoming word used by the first store.
- An incoming base for a word read at displacement 20.
- An incoming base for a byte read at displacement 1.
- Incoming control-flow state selecting the first indirect target.
- An overflow condition tested by the first loop.
- An additional register result forwarded later without an established defining assignment.
- A global word loaded only after the first loop exits.

The four explicit arguments do not fully determine execution.

### Outputs and widths

There is no displayed return value, success notification, or error result. Observable outputs are memory changes, dependency calls, and dependency effects.

Bytes are 8 bits; word accesses and most arithmetic are 32 bits. Some dependencies produce a represented 64-bit result, consumed as separate low and high 32-bit halves. Byte stores retain the low eight bits of their payload.

Throughout this contract, the **32-bit machine interpretation** means arithmetic and address formation retain their low 32 bits. Conclusions involving overflowing signed shifts or multiplication are conditional on that interpretation; they are not claims about portable language semantics.

All reached accesses and indirect targets must be valid in the execution environment for progression to continue. No enforcing checks are visible.

## Behavior

### Memory layout and ordering

The representation establishes address formulas, not object layouts:

| Access | Address construction |
|---|---|
| Scaled word slots | 20 plus 4, 16, 64, or 4096 times a selected value |
| Selector read | A selected base plus 1 |
| Byte-selected destination | 17 plus an unsigned selector byte |
| Linked-state accesses | A selected base plus 36 or 116 |
| Unsigned lookup | 20 plus a right-shifted word, without an additional fourfold scale |

A byte-selected destination lies between addresses 17 and 272 inclusive. Some word lookups can be unaligned.

Reads occur at their displayed positions, not when a related address was first calculated. Calls intervene between many reads and writes and may change memory, selectors, or globals. Retained arithmetic values must be distinguished from subsequently reloaded memory.

Different access families can alias. No bounds, null, alignment, lifetime, or access-permission checks are visible. Byte order and address-space meaning are unresolved.

### Entry and initial scaled-word processing

The first operation writes the additional incoming word at 20 plus four times the second argument. The function then reads the incoming word base at displacement 20 and doubles the result. Consequently, an aliasing read follows, and can observe, the first store.

The first dependency receives the second argument. After further calls, the argument-selected slot is overwritten with the fourth argument shifted left by 25. The calls between these stores remain observable.

Four subsequent groups use dependency-produced words to select sixteen-stride word slots. Each initially stores four times its selected word. After intervening calls:

- The first group replaces its slot with four times the doubled entry-read value.
- The second replaces its slot with sixteen times its selected word.
- The third uses the low half of a paired result and replaces its slot with that half shifted left by seven.
- The fourth replaces its slot with its selected word shifted left by six.

Associated calls consume retained shifts, repeated arguments, and freshly read words. In the paired-result group, a shifted high half is passed separately. These groups do not establish an allocated array or interchangeable dependency targets.

### Initial byte-selection region

The first byte-selected write reads the incoming byte base at displacement 1 and stores the low byte of four times a dependency result at selector plus 17.

After calls, another selector is read one byte beyond that retained fourfold result. Its payload is the original unsigned result masked to 30 bits and shifted right by 20, then truncated to a byte.

Further processing includes:

- A zero write selected through a byte read at 1 plus 16384 times a dependency result.
- A payload formed from a captured selector’s low seven bits shifted left by three.
- Repeated selector reads and zero writes separated by calls.
- Payloads formed from words masked to 22 bits and shifted right by 12.
- Fixed numeric state used in subsequent calculations, without an established application meaning.

One selector base is an established zero, making its selector read occur at address 1. There is no null guard. Later reads of the same selector address remain fresh reads.

### Nonzero-controlled processing

Two conditions test dependency results after a left shift by two. Under the 32-bit machine interpretation, these test the truncated shifted word, not whether the original result was nonzero.

The first condition changes retained state on its nonzero path. Both paths then perform a byte-selected zero write and continue through calls, including result forwarding and a call with explicit zero. A later selected-byte payload derived from this state is zero on the zero path and `0xC0` on the nonzero path under the stated width interpretation.

The second condition controls an optional word-processing region. Its nonzero path:

- Stores the shifted result in a sixteen-stride word slot.
- Makes additional calls.
- Stores that same retained shifted result in a fourfold-scaled slot selected by a later result.
- Updates retained state and obtains a paired result.

The zero path skips those stores and calls and retains a zero paired value. A subsequent dependency receives the pair’s low and high halves. The target-selection state differs between paths; the representation does not support treating these as necessarily the same dependency.

### Linked state and preparation for the first loop

A calculated base receives a word at displacement 36, followed by a word read at displacement 116. Under the 32-bit machine interpretation, this base is `0x2C000000` and the stored word is zero.

The read word becomes another base. Calls occur before retained state is written at displacement 36 from it. A later read at displacement 116 from that retained base supplies a dependency argument.

Subsequent processing includes repeated sixteen-stride stores, a 64-stride store with a selected word shifted left by 30, and fourfold-scaled stores.

A two-stage lookup first reads an unsigned word from a fourfold-scaled slot. Calls and another store intervene before the retained word, shifted right by 22 and increased by 20, selects the second word read. The second address has no further multiplication by four.

The second lookup result supplies a selected-byte payload. Its unsigned value shifted right by 22 supplies the first loop’s initial payload.

### First loop

This loop is post-tested and therefore executes at least once if reached.

Each iteration contains calls before a selector read, captures that unsigned selector, and writes the current payload at selector plus 17. Later calls separate two additional fresh selector reads and selected-byte zero writes. A dependency receives the captured selector, not a replacement inferred from either later read.

The final dependency result is shifted left by two. The next iteration’s explicit payload is set to zero. Thus only the first iteration can use the nonzero pre-loop payload; dependency memory effects remain possible in every iteration.

Continuation depends on the displayed overflow condition. Its producer and refresh behavior are unresolved.

If the loop exits, the selector captured in its final iteration selects a word store at 20 plus 4096 times that selector. The payload is the final dependency result shifted left by two. The function loads the global seed word **after** this store.

Calls then prepare the final loop, including a new dependency result shifted left by two.

### Final loop: entry and back-edge state

The final loop is unconditional. Its entry state is materially different from its repeated-entry state:

| State role | Initial entry | Subsequent iterations |
|---|---|---|
| Opening-store base | Final pre-loop dependency result shifted left by two | Last unsigned selector captured near the preceding iteration’s end |
| Opening-store payload | Retained shifted result from the first loop | A retained late dependency result shifted left by two |
| Opening lookup seed | Loaded global word | Explicit zero |
| Argument immediately after opening lookup | Final pre-loop result shifted left by two | Four times a late word-slot-selecting result |
| Target selection for that call | Initial-entry selection state | Selection state established by the preceding iteration’s final call sequence |

The immediately post-lookup call therefore changes its represented arithmetic-derived target between initial entry and repetition. This distinction is not deferred to unknown dependency behavior.

Every iteration begins by storing its carried payload at its carried base plus 20. **Only afterward** does it read a word at 20 plus the opening seed shifted right by 22.

At every back edge, the unsigned lookup state is explicitly reset to zero. Consequently, only the first iteration uses the loaded global word for this opening lookup. Every later iteration performs that read at address 20, after its opening store. If the carried selector is zero, that store also addresses 20 and precedes the read.

The next opening-store base is the captured selector itself, without another fourfold or 4096-fold scale. It therefore lies between zero and 255. The dependency result retained for the next opening-store payload survives later calls in the displayed data flow.

### Final loop: byte processing and large-stride stores

After the opening lookup, calls obtain a paired result. Its low half shifted left by two becomes a retained scale value. A selected-byte write uses the opening lookup result shifted right by 22; further calls consume the paired high half and shifted retained values. A later fresh selector read drives a zero write.

The loop then stores a later dependency result shifted left by two at a word address selected by 4096 times the retained scale value plus 20. After calls, the same payload is stored in a fourfold-scaled slot selected by a different result.

A second paired result supplies another low-half-derived scale. A byte selector is read at 1 plus 16384 times the earlier scale, and its selected destination receives bits extracted from the retained word payload. The second pair’s high half is passed separately; another paired result is subsequently forwarded as low and high halves.

Selector bases change during the iteration. Selected-byte clears use, at different points, a base derived by multiplying the second scale by `0x10000000` and another derived by multiplying it by four. Repeated reads from these bases occur after calls and cannot be replaced with assumed prior contents.

Two later large-stride update groups each write a retained payload to:

- A word slot at 20 plus 4096 times a retained shifted result.
- After calls, a fourfold-scaled slot selected by a newer result.

One group’s payload is a retained dependency result shifted left by 14; the later group uses another result shifted left by two. Their selector-derived payload writes and zero writes remain interleaved with calls. An unresolved additional register result is forwarded during this processing.

### Final loop: sixteen-stride updates, direct clears, and tail lookup

After the last of those large-stride groups, two distinct word-update groups each:

- Select a sixteen-stride slot using a fresh dependency result and store four times that result.
- Pass the fourfold value as three repeated arguments.
- After intervening calls, store that retained fourfold value in a fourfold-scaled slot selected by another result.

In the second group, its sixteen-stride selector also supplies a direct-clear base by multiplication by `0x40000000`. The result selecting its later fourfold-scaled store is retained separately for a subsequent payload.

A later dependency produces an unsigned word that is retained for a tail lookup. The function then directly clears the byte at the direct-clear base plus 17, followed by the byte at base plus 1. After calls, it repeats those two clears in the same order. These are direct writes, not selector-driven writes.

After more calls, a **third sixteen-stride word store** uses a newly returned word to select its address. Its payload is the retained result from the second group’s fourfold-slot selection shifted left by 31. Address selector and payload source are distinct results. Under 32-bit truncation, only the payload source’s least significant bit survives that shift.

This sixteen-stride store precedes the tail word lookup. That lookup reads at:

20 plus the earlier retained unsigned word masked to 30 bits and shifted right by 20.

Calls then receive the new sixteen-stride selector’s fourfold value and a shifted form of the lookup result. One result from this call sequence is retained for the **next iteration’s opening-store payload**.

After further calls, a newly returned word selects a fourfold-scaled slot that receives an **explicit zero word**. This zero store is distinct from all byte clears and earlier nonzero word updates. It occurs after the tail lookup and its associated calls, and before the closing selected-byte payload writes.

The closing region writes a returned word shifted left by two through a fresh selector at the direct-clear base plus 1. After further calls, that selector address is read again. This last captured unsigned byte becomes the **next opening-store base**, while its selected destination receives an extracted payload from the retained returned word.

Following the closing calls, the function explicitly resets the lookup state to zero and prepares the next opening-store payload. There is no exit test, return, or cleanup epilogue.

## Side effects

Established direct effects include word stores, byte writes, direct byte clears, memory reads interleaved with calls, and one global word load after first-loop exit. Final-loop repetition can make these effects unbounded.

No allocation, release, ownership transfer, resource acquisition, rollback, or error translation is established. Passing a value to a dependency does not establish that it is a pointer or that the recipient retains or releases anything.

A failing access or nonreturning dependency can prevent subsequent operations. Platform fault behavior and dependency failure behavior are **documented_only**. Earlier writes are not visibly undone.

## Dependencies

**F-000000000001** denotes the unresolved indirect-dependency family for documentation purposes. It does not assert a single target or shared implementation.

Displayed interactions include:

- Calls with no displayed arguments.
- Calls with one to four displayed 32-bit arguments.
- Ignored results, word results, and paired results.
- Forwarded results, explicit zero arguments, repeated arguments, and extracted halves.
- Arithmetic-derived target selection that changes across branches and loop transitions.

Each call occurrence retains its ordering and target-selection distinction. In particular, the first final-loop post-lookup call and its repeated-entry counterpart have different represented target-selection state.

Dependency signatures, calling conventions, identities, global preservation, memory effects, ownership contracts, and failure behavior are **documented_only**. No preservation or release policy is assumed.

## Acceptance examples

These are conditional static trace criteria, not runtime test results.

1. **Entry aliasing.** If the first store and following incoming-base read address the same word, the read follows the store and can observe its payload.

2. **Fourth-argument width.** Under 32-bit truncation, fourth arguments 1 and 128 yield later argument-selected payloads `0x02000000` and zero respectively.

3. **Unsigned selection.** A selector byte of `0xFF` selects address 272, not address 16. A payload of `0x104` stores byte `0x04`.

4. **Shifted condition.** A tested result of `0x40000000` takes the zero path after a 32-bit left shift by two.

5. **Optional region.** Its zero path skips both conditional word stores and supplies zero paired halves. Its nonzero path performs those stores before obtaining the pair; subsequent target identity need not match the zero path.

6. **First-loop repetition.** A second iteration starts with zero explicit payload. If this loop never exits, neither the global load nor the final loop occurs.

7. **Opening lookup transition.** If the global seed is `0x00400000`, the first final-loop opening lookup addresses 21. Every later opening lookup addresses 20, regardless of later changes to that global.

8. **Opening-store alias.** If the last captured selector is zero, the next opening store writes at address 20 before the opening lookup reads address 20.

9. **Back-edge payload.** If the retained late result is 3, the next opening-store payload is 12. Its address uses the last captured unsigned selector directly, not four times that selector.

10. **High-bit payload store.** For the third sixteen-stride update, retained payload sources 2 and 3 yield zero and `0x80000000` respectively under 32-bit truncation. The address still uses the independently returned selector.

11. **Tail ordering.** The third sixteen-stride store precedes the tail lookup; the explicit fourfold-slot zero store follows that lookup and its intervening calls, but precedes the closing byte writes.

12. **Selector freshness and nontermination.** A dependency change to the direct-clear base’s selector byte affects a later selector read. If all accesses succeed and dependencies return, the final loop continues rather than returning.

## Uncertainties

The following remain **documented_only**:

- Runtime intent and validity or reachability of the represented instruction stream.
- Full calling convention and hidden incoming-state requirements.
- Individual dependency contracts and identities.
- Producer and lifetime of the first loop’s overflow condition.
- Origin of the additional forwarded register result.
- Alignment, endianness, permissions, concurrency, and address-space mapping.
- Global-storage layout and overlapping storage.
- Dependency resource ownership, termination, and fault behavior.
- Implications of the warning about an omitted unreachable region.

Table construction, linked-object maintenance, and record clearing are possible interpretations, not established purpose. These unknowns do not obscure the explicit final-loop state resets, carried values, target-selection transition, or word stores described above.

## Evidence

Established evidence is limited to the supplied static representation: access widths, address expressions, displayed call ordering, retained result use, branches, explicit state assignments, and loop structure.

Constant reductions and overflowing arithmetic examples are conditional on the stated 32-bit machine interpretation. Application intent is not established.

No runtime tests, dependency execution, memory observations, or external implementation inspection have been performed.
