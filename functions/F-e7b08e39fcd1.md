<!-- Trusted provenance: F-e7b08e39fcd1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7b08e39fcd1

## Purpose

F-e7b08e39fcd1 performs an extended sequence of indirect calls and memory updates, followed by a conditionally repeating phase and an unconditional final loop. No normal return is represented.

Its established behavior is the ordering and dataflow of memory transactions, argument transformations, dependency results, and indirect-call targets. An application-level interpretation—such as construction, allocation, dispatch, or resource release—is not established.

This contract distinguishes:

- **Established:** directly represented accesses, transformations, ordering, and control flow.
- **Conditional interpretation:** numerical consequences that assume wrapping 32-bit arithmetic.
- **documented_only:** information the supplied representation does not resolve, or transaction details explicitly left unspecified here.

No runtime tests have been performed.

## Interface

### Explicit and implicit inputs

The displayed interface has four 32-bit arguments, designated **A**, **B**, **C**, and **D**, in order.

| Input | Established uses |
|---|---|
| A | Address base for a word write at offset 0x14. |
| B | Operand for the first write address, first call argument, and value written through A. |
| C | Value written through a dependency-derived base; also shifted left by two for a call. |
| D | Value written through a loaded base; also used in 25-bit left shifts. |

Their application types, external signedness, valid ranges, and relationships are unknown.

Execution additionally depends on an incoming word-valued register, incoming link-related state, incoming overflow status, secondary result registers, a shared global word, and memory at computed addresses. The four explicit arguments therefore do not establish a complete binary entry convention.

### Results and completion

There is no declared return value. Outputs are memory changes and indirect-call activity.

If execution reaches the final loop and every subsequent call returns and access succeeds, execution continues indefinitely. Dependency termination, nonlocal control transfer, and faults remain possible but unspecified.

### Widths and notation

A **word** is 32 bits; a **byte** is eight bits. Offsets are byte offsets. A paired result contains a low word and a high word.

For compact descriptions:

- “Four-scaled” means multiplication by four.
- A **selector write through base X** means a fresh byte read at X plus one, followed by a byte write at the zero-extended selector plus 0x11.
- Byte writes retain only the low eight bits of their value.
- Right shifts of the unsigned lookup and masked-field values are logical.

A selector write consequently targets an address from 0x11 through 0x110. It does not dereference the selector as another pointer.

Endianness, alignment rules, atomicity, and the address-space mapping are not established. Wrapping examples below are conditional on 32-bit machine arithmetic; the representation alone does not settle every signed-overflow expression.

## Behavior

### Entry and initial linked updates

The first action writes the incoming register word at four times B plus 0x14. An indirect call receiving B follows; its target depends on incoming link-related state. Four further calls occur, the last producing a word.

Only then is B written at A plus 0x14. Another five-call sequence begins with the preceding result shifted left by two.

A secondary result supplies a base scaled by 0x800. C is written at that base plus 0x24, then a word is read from its offset 0x74 and retained as a new base. Five calls follow, beginning with arguments D shifted left by 25 and C shifted left by two. D is then written at the retained base plus 0x24. The word subsequently read at that base plus 0x74 is passed onward.

The retained base is not reloaded after the intervening calls.

### Initial word-publication sequence

A subsequent five-call sequence produces a pair. Its low half supplies a sixteen-scaled destination at offset 0x14; its high half, shifted left by eleven, supplies the stored word. The four-scaled low half is passed into another five-call sequence and is then written at the final result’s four-scaled address plus 0x14.

A further five-call sequence exposes a secondary result. Its 0x4000-scaled destination receives its 0x1000-scaled value. A word read from the latter base plus 0x14 is doubled and retained. After five more calls, the earlier 0x4000-scaled destination is overwritten with D shifted left by 25.

Four publication-and-replacement groups follow. Each initially writes four times its result at that result’s sixteen-scaled address plus 0x14. After intervening calls, the same destination receives, respectively:

1. The retained doubled word shifted left by two.
2. That group’s result shifted left by four.
3. That group’s result shifted left by seven.
4. That group’s result shifted left by six.

The third group receives a pair and passes the high half shifted left by twelve. Calls also receive repeated seven-bit-shifted or six-bit-shifted arguments, 29-bit-shifted values, and doubled words loaded from four-scaled addresses plus 0x14.

These are intermediate publications, not merely final assignments. Calls can observe or alter their destinations between writes.

### Selector phase and fixed arithmetic

The following selector phase includes, in order:

- A selector write through D scaled by 0x2000000, containing the low byte of a four-scaled dependency result.
- After calls, a selector write through that four-scaled result, containing the original result’s bits 20–27.
- A zero selector write through another result scaled by 0x4000.
- After calls, a selector write through base zero, containing a previously retained selector masked to seven bits and shifted left by three.
- After further calls, another zero selector write through base zero.

Both base-zero operations read address one. Neither is guarded by a null check. Byte truncation means only the earlier selector’s low five bits contribute to the shifted byte.

A selector obtained from address one is scaled by 0x2000000 and retained as another selector-read base. Subsequent calls separate writes of extracted fields and zeroes through that base and through bases derived from fixed operands.

Under wrapping 32-bit arithmetic, the fixed arithmetic produces retained values 0x632c0000 and 0x32c00000, and a later linked base of 0x2c000000. The value eventually written at that base plus 0x24 is zero.

A condition tests a dependency result **after** shifting it left by two. A nonzero shifted result replaces a retained value and enables a derived bitfield; otherwise the prior retained value survives and the bitfield is zero. A later selector write receives the bitfield shifted right by 22: conditionally, its byte is 0xc0 or zero.

A second condition also tests a four-scaled result. Its nonzero path publishes that value at a sixteen-scaled destination, performs five calls, publishes the retained scaled value at a new four-scaled destination, and obtains a pair from another call. Its zero path skips those operations and supplies a zero pair. The subsequent pair-consuming call has a path-dependent target, not merely path-dependent arguments.

### Linked updates before the repeating phases

The routine writes the derived zero word at the fixed linked base plus 0x24 and loads another base from offset 0x74. Dependencies receive that loaded base and a separate result shifted left by 29.

After further calls, the selected retained value is written at the loaded base plus 0x24. Its offset-0x74 word is read and passed onward.

Later publications include:

- Two writes of the same retained 29-bit-shifted value to the same sixteen-scaled destination, separated by five calls.
- Four-scaled initial values at sixteen-scaled destinations.
- A 30-bit-shifted value at a 0x40-scaled destination.
- A four-scaled value written at its own address component plus 0x14.

Another result is initially published at a sixteen-scaled destination. A word is read from its four-scaled address plus 0x14. Four repeated/transformed arguments begin a five-call sequence; its final result supplies a four-scaled destination receiving the earlier four-scaled value. Only then is a second word read, at the retained first word shifted right by 22 plus 0x14.

After additional calls, the second loaded word is truncated into a selector write. Its value shifted right by 22 becomes the first iteration’s byte source in the next phase.

Some earlier indirect-call argument and target details are **documented_only** here. The descriptions above do not claim a complete event trace for every initialization call.

### Overflow-conditioned loop

This loop executes at least once. Its selector-read base remains retained throughout the phase.

Each iteration begins with three calls, the last returning a word. It reads a selector and writes the retained byte source through that selector. Five calls follow, beginning with the returned word shifted left by two. A fresh selector read then controls a zero write.

The selector retained from the iteration’s first read is passed to another dependency. Further calls obtain a word; another fresh selector read controls another zero write. A final five-call sequence begins with that word shifted left by two and obtains a result that is itself shifted left by two. The byte source is reset to zero.

Thus, repeated iterations’ first selector writes contain zero, not the original first-iteration source.

The first call’s target changes at the backedge: initial entry uses the control-location value retained by the preceding phase; repeated entry uses the different control-location value installed at this loop’s end. The loop is not an invariant sequence of dependency identities.

The displayed continuation condition is incoming overflow status, with no visible update. Literally, zero exits after one iteration and nonzero repeats indefinitely. Whether that accurately models machine-status behavior is **documented_only**.

### Transition into the final loop

On leaving the overflow loop:

1. A word is written at the last retained selector scaled by 0x1000 plus 0x14. Its value is the last overflow-loop result shifted left by two.
2. The shared global word is sampled once and saved.
3. Intervening calls receive the selector shifted left by fourteen and the saved publication value shifted left by 28.
4. A resulting word, shifted left by two, initializes both the final loop’s opening address component and its opening call argument.

The global sample survives those calls. A dependency changing the global does not change the saved sample used by the first final-loop lookup.

### Final loop: entry state and opening transactions

Four distinct carried values govern the opening:

- **Opening address component**
- **Opening word value**
- **Opening call argument**
- **Lookup carrier**

Initially, the address component and call argument are the four-scaled transition result. The opening word is the overflow-loop publication value. The lookup carrier is the saved global sample.

Each iteration first writes the opening word at the opening address component plus 0x14. It then reads a word at the lookup carrier shifted right by 22 plus 0x14.

Only after those transactions does its first five-call sequence begin, with the opening call argument. Initial entry and repeated entry use different retained control-location values for this first call. The initial target comes from the transition sequence; the repeated target comes from the final call sequence of the preceding iteration.

The following ordered groups describe the final loop’s memory transactions. “Five calls” means one call with the stated arguments followed by four displayed argument-free calls, unless otherwise stated.

### Final loop: first publication chain

The opening five calls return a pair. Define its four-scaled low half as the **first scaled pair value**.

A selector write through the inherited selector base receives the opening lookup word shifted right by 22. Seven calls follow: the pair’s high half is passed onward, a returned word is forwarded together with the first scaled pair value shifted left by 28, and subsequent calls obtain another word. A fresh selector read through the same inherited base controls a zero write.

Five calls beginning with that word shifted left by two obtain a new result. Five more calls receive that new result shifted left by two twice and obtain a **first publication result**.

The routine writes four times the first publication result at:

- first scaled pair value scaled by 0x1000, plus 0x14.

Five calls beginning with the first scaled pair value shifted left by fourteen obtain another result. At that result’s four-scaled address plus 0x14, the same publication word is written.

Five calls beginning with that four-scaled address return another pair. Its four-scaled low half becomes the **second scaled pair value**. A selector write through the first scaled pair value scaled by 0x4000 receives bits 20–27 of the first publication word.

Seven calls process the new high half, forward word and paired results, and obtain another word. A zero selector write then uses the second scaled pair value scaled by 0x10000000 as its base.

### Final loop: second and third publication chains

Five calls beginning with the last word shifted left by two obtain the **second publication result**. Its four-scaled value is retained.

A zero selector write uses four times the second scaled pair value as its base. Seven calls follow, beginning with the second scaled pair value shifted left by ten. A later call in this group also receives a carried argument shifted left by 28. That carried argument is zero initially and is updated independently at the loop backedge.

A fresh selector read through the same base controls another zero write. Five further calls occur before publication:

- The second publication result shifted left by fourteen is written at its own four-scaled value scaled by 0x1000, plus 0x14.

Seven calls follow. They include the four-scaled value shifted left by fourteen and, later, the publication word shifted left by 28 together with secondary result-register state. Their final result supplies a four-scaled destination receiving the same publication word.

Five calls beginning with that destination’s address component obtain a **third address result**. Its four-scaled value is retained. A selector write through the retained byte base receives bits 20–27 of the second publication word.

Seven calls process the second publication result shifted left by 26, forward a result with the third address value shifted left by 28, and forward a pair. A fresh selector read controls a zero write.

Five calls obtain the **third publication result**. Its four-scaled value is written at the third address value scaled by 0x1000 plus 0x14.

Five calls then receive four arguments: the third address value scaled by 0x400 twice, the unscaled third address result shifted left by fourteen, and the third publication word. Their final result supplies a four-scaled destination receiving that same publication word.

### Final loop: additional word publications and direct clears

Three further publication groups remain distinct:

1. Five calls produce a result whose sixteen-scaled destination receives its four-scaled value. Five calls receiving that four-scaled value three times obtain a new result; its four-scaled destination receives the earlier publication word.
2. Five calls produce another result whose sixteen-scaled destination receives its four-scaled value. Its value scaled by 0x40000000 is retained as the **direct-clear base**. Five calls receiving the publication word three times obtain a result whose four-scaled destination receives that word.
3. Five calls obtain a **lookup-source result**. The routine directly clears bytes at the direct-clear base plus 0x11 and then plus one.

Seven calls process the lookup-source result shifted left by two and forward an intermediate word. The same two direct byte clears repeat, in the same order.

Five calls obtain the **next argument result**. Its sixteen-scaled destination receives the preceding four-scaled destination result shifted left by 31. Its four-scaled value is saved as the next opening call argument.

A word is then read at the lookup-source result masked to 30 bits, shifted right by twenty, plus 0x14. This differs from the opening lookup’s 22-bit shift.

### Final loop: tail publications and backedge

Two calls follow that lookup. The first receives the saved next opening call argument; the second returns a **bridge result**. The bridge result is retained separately from the next argument result.

Five calls begin with the loaded lookup word shifted right by 22 and then left by 28. Their final result supplies a four-scaled destination that receives an explicit zero word.

Five calls beginning with that destination’s address component obtain a **tail result**. A selector write through the direct-clear base receives the tail result shifted left by two.

Seven calls process that shifted value, forward an intermediate word together with the tail result shifted left by thirty, and obtain another word. A fresh selector read through the direct-clear base is retained as the **last selector**. Its destination receives bits 20–27 of the tail result.

Five final calls begin with the last returned word shifted left by two. The loop then repeats with these independent transitions:

| Carried state | Next iteration |
|---|---|
| Opening address component | Last selector, zero-extended |
| Opening word value | Bridge result shifted left by two |
| Opening call argument | Next argument result shifted left by two |
| Lookup carrier | Zero |
| Inherited selector-read base | Direct-clear base |
| Argument used in the earlier seven-call group | Bridge result |
| Opening indirect target | Backedge-selected control-location target |

Consequently, every subsequent opening lookup reads address 0x14, after the opening store. It does not reread the shared global. Aliasing may make the opening store affect that lookup.

## Side effects

All reached writes occur in the represented order. Calls between publications, replacement writes, selector reads, and clears are observable boundaries. No rollback, transaction, synchronization, or atomic-publication guarantee is established.

Fresh selector reads cannot be replaced by retained selectors or inferred zeroes. Dependencies may mutate memory, and selector-directed writes need not target the selector-read location.

No ownership transfer, allocation, retention, or release semantics are established. Unknown dependencies are not assumed to preserve globals, status, memory, or resource ownership.

No validation, error status, bounds check, or recovery path is visible. Progress requires valid reached accesses and indirect targets. Fault behavior is unknown; preceding effects are not visibly undone.

## Dependencies

The supplied identity map establishes only F-e7b08e39fcd1. Other function identities are **documented_only**. This contract therefore identifies indirect calls by their ordered roles rather than inventing dependency function IDs.

Displayed calls have zero through four explicit arguments and may expose word results, paired results, or secondary result-register values. These observations do not establish complete binary signatures.

Branch-dependent and loop-backedge-dependent targets must remain distinct. Similar argument lists or call counts do not establish identical callees.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry ordering:** the incoming-register write precedes all calls; the B write through A follows the initial five calls.

2. **Shifted condition:** under wrapping arithmetic, 0x40000000 shifted left by two is zero. The corresponding condition takes its zero path.

3. **Selector addressing:** a selector of 0xff targets byte address 0x110. A field selecting bits 20–29 contributes only bits 20–27 to that byte.

4. **Global mutation:** if a transition dependency changes the global after sampling, the first final-loop lookup still uses the saved sample shifted right by 22 plus 0x14.

5. **Later lookup:** subsequent final-loop opening lookups use address 0x14. A dependency changing the global does not alter this address.

6. **Separate carried values:** if the last selector is 0x35, bridge result is three, and next argument result is five, the next opening store targets 0x49 and stores twelve; the following call receives twenty.

7. **Aliasing and intermediate publications:** a dependency between two publications may observe the first value. Replacing both writes with only the last is not equivalent.

8. **Backedge targets:** repeating either loop must use its backedge-selected opening target, not assume its initial-entry target remains invariant.

9. **Overflow boundary:** under the literal status interpretation, zero permits one overflow-loop iteration; nonzero prevents the final phase from being reached.

## Uncertainties

The following remain **documented_only**:

- Application purpose, semantic types, object layouts, and ownership.
- Complete entry convention and implicit-state provenance.
- Signed-overflow semantics and executable address arithmetic.
- Dependency identities, complete signatures, and side effects.
- Actual interpretation of incoming overflow status.
- Validity of low-address accesses.
- Global initialization and concurrent mutation.
- Alignment, endianness, atomicity, and fault handling.
- Initialization-call details explicitly not exhaustively enumerated above.
- Whether the represented unconditional loop captures the original executable’s complete control flow.

## Evidence

This contract uses static inspection of the supplied representation only. The prior draft and review comments are not independent evidence.

The representation establishes access widths, argument transformations, offsets, intermediate stores, saved global dataflow, result-half handling, conditional paths, loop-carried state, and changing backedge targets.

Warnings about removed unreachable material and overlapping global symbols limit confidence in completeness and symbol boundaries. They do not establish alternative behavior.

No dependency implementations, independent calling-convention evidence, memory map, executable observations, or runtime validation were supplied.
