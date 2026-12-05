<!-- Trusted provenance: F-b7beaad0e4c2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b7beaad0e4c2

## Purpose

F-b7beaad0e4c2 performs entry-state-dependent byte and 32-bit memory accesses, invokes unresolved indirect dependencies, and issues a software breakpoint with operand 8. Continued execution reaches an overflow-controlled repetition and, if that repetition falls through, an unconditional terminal loop.

No application-level purpose is established. Repeated field offsets suggest structured state, but do not establish allocation, object construction, list invariants, or ownership transfer.

This contract describes conditional execution prefixes. Every later event requires earlier accesses, calls, and breakpoint handling to permit continuation. No normal return is visible.

## Interface

### Inputs and outputs

The apparent interface declares no arguments or return value. Observable behavior nevertheless depends on:

- An unsigned 32-bit scaling input, \(U\).
- An unsigned 32-bit extraction input, \(V\).
- An address-like entry value, \(A\).
- Entry link state used to select the first indirect target.
- An entry overflow-condition value used by an intermediate repetition.

These mathematical labels describe roles, not an established calling convention. Their origins are **documented_only**.

Dependencies supply ordinary 32-bit results, paired results interpreted as low and high 32-bit words, and secondary-channel results. The paired interpretation does not establish memory byte order. No error result or completion value is visible.

### Widths and notation

Direct data accesses comprise unsigned byte reads, byte stores, and 32-bit word reads and stores. Byte stores retain the low eight bits.

All arithmetic relationships below use a conditional **low-word model**: additions, multiplications, and left shifts retain their low 32 bits; unsigned right shifts zero-fill. This model expresses bit relationships without claiming portable semantics for signed-looking expressions in the supplied representation.

A **selector write at base \(B\)** reads an unsigned byte at \(B+1\), then writes one byte at that captured byte plus 17. Its destination is therefore between addresses 17 and 272. Each selector write reads afresh unless capture reuse is explicitly stated.

All offsets are byte offsets. Word alignment, bounds, valid address ranges, and disjointness are not established.

A **five-call group** contains five ordered indirect calls. Only the first receives the displayed arguments; the other four have no displayed arguments. A group result comes from its fifth call.

A **forwarding pair** contains an argument-bearing call followed by an argument-free call. A stated pair result comes from the second call. These terms identify sequences, not dependency identities. Argument-free does not mean effect-free.

## Behavior

### Entry selectors and breakpoint

The first access reads the selector at \(A+1\), then stores the low byte of \(V\) at selector plus 17.

An argument-free five-call group produces a result. Its first target derives from entry link state plus 4,094; subsequent targets derive from embedded references.

A selector write at \(U2^{28}\) stores the low byte of \(V\) unsigned-shifted right by 22. A group receiving four times the previous result produces \(R\). The breakpoint with operand 8 follows.

If execution resumes:

1. A fresh selector at \(U2^{28}\) selects a zero write.
2. A group receives \(1024U,\ 4R,\ 64R,\ 4R\), in that order.
3. A selector write at \(1024U\) stores original bits 12–19 of \(U\).
4. A group receiving four times the preceding group result produces \(Q\).

Breakpoint trapping, resumption, and termination behavior remain **documented_only**.

### Initial construction and link-like fields

Define \(C=4Q\) and \(P=C+8\). Three ordered word stores write \(Q\ll13\) at \(C\), \(256R\) at \(C+4\), and \(256R\) at \(16Q+20\).

The following ordered stages describe subsequent calls and direct effects:

| Group’s arguments and result | Direct effect after the group |
|---|---|
| \(C\), producing \(a\) | Store \(2P\) at \(1024Q+20\). |
| \(4a\), producing \(b\) | Store \(4b\) at \(16b+20\). |
| \(C\ll2\), producing \(c\) | Replace that same field at \(16b+20\) with \(2P\). |
| \(4c\), producing \(d\) | Store \(4d\) at \(16d+20\). |
| \(4d\), producing \(e\) | Store \(4d\) at \(4d+20\). |
| \(4e\), supplying secondary result \(s\) | Store \(C\) at \(2048s+36\), then read \(2048s+116\). |

Let the last read word be \(L\). After that read, a group receives \(P\ll25,\ C\ll2\). Only after this group does the routine store \(P\) at \(L+36\).

A fresh word read at \(L+116\) supplies the next group’s argument. That group produces paired low/high words \(x,y\).

These effects establish pointer-like numerical relationships, not valid links or ownership.

### Word-transformation stages

The routine stores \(y\ll11\) at \(16x+20\). A group receiving \(4x\) produces \(f\), after which \(4x\) is stored at \(4f+20\).

A group receiving \(4f\) supplies secondary result \(t\). The routine stores \(4096t\) at \(16384t+20\), then reads the distinct expression \(4096t+20\). Twice this read word is retained as \(W\).

A group receiving \(4096t\) produces \(g\). Afterwards, the field at \(16384t+20\) is overwritten with \(P\ll25\).

A group receiving \(4g\) produces the first stage result in this table:

| Stage result | Initialization and read before the next group | Next group’s ordered arguments | Replacement after that group |
|---|---|---|---|
| \(h\) | Store \(4h\) at \(16h+20\); read \(4h+20\), obtaining \(r_h\). | \(h\ll29,\ W\ll2,\ 2r_h\) | Store \(W\ll2\) at \(16h+20\). |
| \(k\) | Store \(4k\) at \(16k+20\); read \(4k+20\), obtaining \(r_k\). | \(k\ll4,\ k\ll29,\ 2r_k\) | Store \(k\ll4\) at \(16k+20\). |
| Paired \(m,n\) | Store \(4m\) at \(16m+20\). | \(m\ll7,\ m\ll7,\ m\ll29,\ n\ll12\) | Store \(m\ll7\) at \(16m+20\). |
| \(p\) | Store \(4p\) at \(16p+20\); read \(4p+20\), obtaining \(r_p\). | \(p\ll6,\ p\ll6,\ 2r_p\) | Store \(p\ll6\) at \(16p+20\). |

Between table stages, a group receiving four times the preceding argument-bearing group’s final result produces the next stage result. The same pattern after the last replacement produces unsigned result \(z\).

Every listed read occurs after initialization and before the next call. The read address generally differs from the initialization address; substituting the stored value is unjustified.

### Selector sequence and conditional construction

A selector write at \(P\ll25\) stores the low byte of \(4z\). A group receives \(4z\). A selector write at base \(4z\) then stores bits 20–27 of \(z\). A group receiving four times the latest result produces \(q\); retain \(T=4q\).

A selector at \(16384q+1\) is captured and its selected destination cleared. A group receives zero. A selector write at base zero stores the earlier captured selector masked to seven bits, shifted left by three, and truncated to a byte.

After a group receiving four times the latest result, address 1 is freshly read. Its captured selector, \(b\), selects a zero write.

Define constants \(E=\text{0x0882c658}\) and \(K=\text{0x441632c0}\). The next phases are:

- A group receives \(T\ll10\); a selector write at \(b2^{25}\) stores bits 12–19 of \(T\).
- A group receives four times its result; a fresh selector at the same base selects zero.
- A group receives \(1024E\); a selector write at \(1024E\) stores bits 12–19 of \(E\).
- A group receives four times its result. Four times this group’s result is the tested word.

The retained construction selection initially equals \(K\ll12\). If the tested word is nonzero, the selection becomes that word and a separate retained quantity becomes \(K\ll22\). Otherwise the separate quantity remains zero. This tests the scaled 32-bit word, not the unscaled dependency result.

After a fresh selector-selected clear at \(1024E\), two forwarding pairs occur: the first receives the tested word, and the second receives the first pair’s result. A group receives zero. A selector write at \(K\ll20\) stores the low byte of the separate conditional quantity unsigned-shifted right by 22. A group receiving four times the latest group result produces a construction candidate.

If four times this candidate is nonzero:

- Store that scaled candidate at sixteen times the candidate plus 20.
- Replace the retained construction selection with the scaled candidate.
- Execute a group whose argument is explicitly

\[
\left(\left((K\ll16)\bmod2^{32}\right)
\mathbin{\&}\text{0x0fffffff}\right)\gg11.
\]

The shift is performed first, reduced to 32 bits, then masked to 28 bits, then unsigned-shifted right. For the supplied \(K\), the successive values are \(\text{0x32c00000}\), \(\text{0x02c00000}\), and **\(\text{0x5800}\)**.

The group’s result selects a word destination at four times that result plus 20. Store the scaled candidate there. A following single call receives the destination base and supplies a pair.

If the scaled candidate is zero, those stores and calls are absent; the selected pair is two zero words.

Both paths pass the selected low/high words to a single call whose target depends on the path. Three argument-free calls follow; the last supplies a result.

### Second link-like phase and repetition entry

Retain the last result shifted left by 29 as \(H\).

The routine stores \(K\ll40\), zero under the low-word model, at \((K\ll20)+36\), then reads \((K\ll20)+116\), obtaining link base \(L_2\).

A forwarding pair receives \(L_2,H\). A group receives its returned word. The retained construction selection is then stored at \(L_2+36\). A fresh read at \(L_2+116\) supplies a group argument; its result is \(r\).

The following ordered field progression occurs:

- Store \(H\) at \(16r+20\); a group receives \(4r\); store \(H\) at the same field again.
- A group receiving four times the latest result produces \(s_2\). Store \(4s_2\) at \(16s_2+20\).
- A group receives \(4s_2\); afterwards store \(s_2\ll30\) at \(64s_2+20\).
- A group receiving four times the latest result produces \(v\). Store \(4v\) at \(16v+20\).
- A group receives \((4r)\ll28\); afterwards store \(4v\) at \(4v+20\).
- A group receiving four times the latest result produces \(w\). Store \(4w\) at \(16w+20\), then read \(4w+20\).

A group receives four arguments: \(4w,\ 4w,\ 4w,\ w\ll30\). Store \(4w\) at four times its result plus 20.

The earlier read word, unsigned-shifted right by 22, selects another word read at offset 20. Denote this second read by \(X\). A group receives the latest destination base, then a selector write at \(16v\) stores the low byte of \(X\).

A forwarding pair receives \(v\ll16,\ 2X\). A second forwarding pair receives its result. That second pair’s returned word is passed to another single call.

**One additional argument-free call executes outside the repetition, immediately after that argument-bearing call.** The first iteration then starts with its own three argument-free calls. Thus four consecutive argument-free calls occur between the last pre-loop argument-bearing call and the first iteration’s selector read. Subsequent iterations execute only their three opening calls.

The extracted value entering the repetition is \(X\gg22\). The one-time call cannot be omitted or merged with an iteration: its memory and implicit-state effects are unresolved.

### Overflow-controlled repetition

The repetition executes at least once. Each iteration has this observable order:

1. Three argument-free calls; retain the third result.
2. Capture a selector at \(16v+1\); write the extracted value’s low byte at its selected destination.
3. A group receives four times the retained result.
4. A fresh selector at \(16v+1\) selects zero.
5. A forwarding pair receives the earlier captured selector; a group receives its returned word.
6. Another fresh selector selects zero.
7. A group receives four times the preceding result; retain four times its final result.

Before the continuation test, both the extracted value and a separate carried working value become zero. Only the first iteration can therefore perform a nonzero extracted-value write at step 2.

The displayed continuation condition is the entry overflow value, without visible update. Literally, false permits one iteration and true prevents fallthrough. Its relationship to live processor flags is **documented_only**.

On fallthrough, the final scaled result is stored at 4096 times the iteration’s captured selector plus 20. One 32-bit global read follows.

A forwarding pair receives the captured selector shifted left by 14. A group receives the final scaled result shifted left by 28. Four times its result becomes both the first terminal opening base and opening dependency argument. The opening stored value is the repetition’s final scaled result.

### Terminal loop

The terminal loop has no visible exit. Its initial chain-working value is the single global read, its initial selector base is \(16v\), and its initial carried word is zero.

#### Opening and first transfer

Each iteration stores the opening value at opening base plus 20, then reads a word at \((\text{chain-working value}\gg22)+20\).

A group receiving the opening dependency argument returns a pair. Let \(B_1\) be four times its low word.

A selector write at the carried selector base stores the low byte of the new chain-read word shifted right by 22. A forwarding pair receives the returned pair’s high word. A group receives its result and \(B_1\ll28\). A fresh selector selects zero.

A group receiving four times the latest result produces an intermediate word. **Another group receives four times that intermediate word twice.** Four times this latter group’s result is transfer value \(V_1\).

Store \(V_1\) at \(4096B_1+20\). A group receiving \(B_1\ll14\) produces a destination; store \(V_1\) at four times that result plus 20. A group receiving this destination base produces a second pair.

#### Second transfer

Let \(B_2\) be four times the second pair’s low word. A selector write at \(16384B_1\) stores bits 20–27 of \(V_1\).

A forwarding pair receives the second pair’s high word. Its result is passed to a single call; the next argument-free call supplies another pair. Both words are passed onward, followed by two argument-free calls.

A selector write at \(B_2 2^{28}\) selects zero. A group receiving four times the latest result produces \(S_2\).

The selector base becomes \(4B_2\). Two fresh selector-selected clears occur there, separated by a forwarding pair receiving \(B_2\ll10\) and a group receiving its result together with the carried word shifted left by 28. Another group receives four times the latest result.

Define \(V_2=S_2\ll14\). Store \(V_2\) at \(4096(4S_2)+20\). A forwarding pair receives \((4S_2)\ll14\). A group receives \(V_2\ll28\) and a secondary-channel result. Store \(V_2\) at four times that group’s result plus 20.

#### Third transfer and self-fields

A group receiving the latest destination base produces \(S_3\). A selector write at \(4B_2\) stores bits 20–27 of \(V_2\).

A forwarding pair receives \(S_2\ll26\). Its result and \((4S_3)\ll28\) are passed to a single call. The next call supplies a pair; both words are passed onward, followed by two argument-free calls.

A fresh selector at \(4B_2\) selects zero. A group receiving four times the latest result produces a word whose four-times value is \(V_3\). Store \(V_3\) at \(4096(4S_3)+20\).

A group receives \(1024(4S_3)\) twice, \(S_3\ll14\), and \(V_3\). Store \(V_3\) at four times its result plus 20; pass that destination base to another group.

For this newly produced result, store its four-times value at sixteen times itself plus 20. A group receives that four-times value three times. Store the value at four times the group’s result plus 20; pass that destination base to another group.

Repeat this self-field pattern with the next result. Its multiplication by \(2^{30}\) becomes direct-clear base \(D\). Retain the second three-equal-argument group’s destination-producing result as \(J\).

#### Direct clears, lookup, and carried state

A group receiving \(4J\) produces unsigned lookup input \(I\). Clear byte \(D+17\), then byte \(D+1\), directly—not through selectors.

A forwarding pair receives \(4I\); a group receives its returned word. Repeat the direct clears in the same order. A group receiving four times the latest result produces \(N\). Store \(J\ll31\) at \(16N+20\); retain \(4N\) as the next opening dependency argument.

Read a word at \(((I\mathbin{\&}\text{0x3fffffff})\gg20)+20\). A forwarding pair receives \(4N\); its result becomes the next carried word.

A group receives the lookup word shifted right by 22 and then left by 28. Store zero at four times its result plus 20. A group receiving that destination base produces unsigned result \(F\).

A selector write at \(D\) stores the low byte of \(4F\). A forwarding pair receives \(4F\); a group receives its returned word and \(F\ll30\). A fresh selector at \(D+1\) is captured; its selected destination receives bits 20–27 of \(F\). A final group receives four times the latest result.

The next iteration uses:

- The final captured selector as opening base.
- Four times the carried word as opening stored value.
- \(4N\) as opening dependency argument.
- \(D\) as selector base.
- Zero as chain-working value.

Consequently, later opening stores target addresses 20–275, and later opening chain reads use address 20. The global is not reread.

## Side effects

Visible effects include byte and word mutations, ordered reads, indirect calls, one pre-terminal global read, the breakpoint, and potentially unbounded execution.

No visible bounds checks, null checks, allocation-failure checks, rollback, or error-return branches exist. A noncontinuing access, call, or breakpoint leaves an already executed prefix; no rollback is shown.

Computed locations may alias each other or the global. Calls may alter later selectors and fields. No dependency may be assumed to preserve globals, memory, or implicit state.

Allocation, release, and ownership acquisition or transfer are not established. Callee exceptions, failures, mutation, release, and nontermination remain **documented_only**. Atomicity, synchronization, concurrency, and device-memory semantics are likewise unresolved.

## Dependencies

F-b7beaad0e4c2 is the only resolved opaque function ID supplied. No opaque IDs are available for its indirect dependencies; none are invented.

Visible interactions include entry-link-derived and embedded-reference-derived targets, differing target adjustments, zero through four displayed arguments, ordinary and paired results, secondary result channels, and a path-dependent target.

These relationships do not establish dependency identity, complete argument lists, ownership, clobbers, global preservation, or termination guarantees.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Initial selector:** selector 42 and input low byte 205 require a byte store of 205 at address 59 before the first call.
2. **Fresh selectors:** selector values 3 and 9 across intervening calls select addresses 20 and 26; a later clear need not target an earlier write.
3. **Construction ordering:** with \(C=16\) and \(P=24\), the post-link-read group receives \(24\ll25,\ 64\) before the store at \(L+36\).
4. **Scaled condition:** candidate \(2^{30}\) scales to zero. Its conditional stores and calls are skipped, and its selected pair remains two zero words.
5. **Shift-mask order:** when the conditional construction branch executes, supplied \(K\) requires argument \(\text{0x5800}\), not \(\text{0x65800}\).
6. **One-time call:** after the second forwarded word is passed onward, one argument-free call precedes loop entry. The first iteration adds three more before capturing its selector; later iterations add only three.
7. **Duplicated terminal arguments:** intermediate word 7 requires the next group to receive 28 twice. That group’s result determines \(V_1\).
8. **Chain reset:** initial global value \(2^{22}\) selects address 21 for the first terminal chain read. Later iterations select address 20, conditional on accesses continuing.
9. **Opening transition:** final selector 9 and carried word 7 require the next opening store to write 28 at address 29.
10. **Distinct late store:** \(J=3,\ N=5\) require storing \(2^{31}\) at address 100; the next opening dependency argument is 20.
11. **Termination:** a nonresuming breakpoint permits no later events. Reaching the terminal loop with every operation continuing implies indefinite repetition, not normal return.

## Uncertainties

The following remain **documented_only**:

- Calling convention and origins of implicit entry state.
- Reconstructed type, control-flow, and secondary-channel fidelity.
- Arithmetic semantics beyond the conditional low-word model.
- Whether the displayed overflow condition represents live flags.
- Dependency identities, complete effects, and ownership behavior.
- Address validity, alignment, byte order, and low-address memory meaning.
- Breakpoint handling, concurrency, and application intent.

Construction and link terminology expresses inferred structural resemblance only.

The shift-before-mask argument relationship, the one-time pre-loop call, fresh-read ordering, terminal state transitions, and absence of a visible normal return are established static relationships, not inferred dependency semantics.

## Evidence

The supplied static representation supports the described access widths, direct-effect order, explicit arguments, result relationships, breakpoint operand, conditional branches, overflow-controlled repetition, and unconditional terminal repetition.

In particular, the conditional argument uses an already 32-bit left-shifted quantity before masking and unsigned right shifting. The repetition entry contains an argument-free call outside the loop, distinct from the three calls inside its opening.

Annotations report omitted unreachable material and overlapping global symbols. They limit completeness and symbol-independence claims without independently establishing runtime behavior.

No dependency implementations, caller context, external type definitions, machine-level validation, or runtime traces were supplied. No runtime tests have been performed.
