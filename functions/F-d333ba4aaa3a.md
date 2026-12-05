<!-- Trusted provenance: F-d333ba4aaa3a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d333ba4aaa3a

## Purpose

F-d333ba4aaa3a performs an extended, call-interleaved sequence of numerical-address calculations, memory accesses, and global updates, then enters an unconditional repeating sequence. The supplied static representation exposes no normal return path.

Its established behavior is an access-and-call trace, not a completed output object. Nothing establishes that the addresses designate ordinary allocations, device registers, or a coherent application-level structure.

**Inferred intent:** repeated clearing and call-interleaved updates suggest initialization or low-level state manipulation. Neither interpretation is an acceptance requirement.

Every operation described below is conditional on preceding calls returning and preceding accesses completing.

## Interface

### Explicit inputs

| Position | Represented width/type | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit body use. |
| Second | Opaque 32-bit value | No explicit body use. |
| Third | Pointer to a signed 16-bit quantity | Its numerical representation drives address calculations; it is also a direct 16-bit store destination. |
| Fourth | Opaque 16-bit value | Repeatedly stored during the opening phase. |

There is no explicit read of the third argument’s initial pointee.

The lack of explicit uses of the first two arguments does not establish their irrelevance to unresolved calling conventions or callee-visible execution context.

### Implicit inputs

The trace additionally depends on incoming execution context, including quantities used for the first indirect target, an opening argument shifted left four, and a signed 16-bit opening-store value shifted left five.

Further inputs include independently evaluated globals, ordinary and secondary call results, represented low/high result halves, and memory read at computed and fixed numerical addresses. The four explicit arguments therefore do not determine the trace.

### Completion, validity, and errors

No explicit result, success status, or application-level error result is exposed. If all reached operations continue normally, execution eventually repeats indefinitely.

A continuing prefix requires callable targets and accessible memory supporting each reached width. A non-null third argument is insufficient: scaled addresses need not remain within any established allocation, and a later phase explicitly attempts writes at address zero.

Alignment, mapping, permissions, valid target ranges, and consequences of invalid accesses are **documented_only**. No validation branch, recovery handler, or error translation is established.

## Behavior

### Widths, layout, and arithmetic

The following labels describe retained values, not additional arguments or named object fields:

- **P:** the third argument’s numerical 32-bit address representation.
- **V:** the fourth argument’s 16-bit value.
- **H:** the incoming signed 16-bit context quantity.
- **State**, **Reference**, **Seed**, and **Reset marker:** distinct descriptive global roles. Their physical storage may overlap other symbols.

Explicit memory operations have widths of 8, 16, or 32 bits. A narrow store retains only the destination-width bits. Unsigned byte reads produce values from 0 through 255.

A numerical destination such as 64P means multiplication of the address representation by 64, not addition of 64 bytes or indexing 64 halfwords. Offsets are numerical byte-address offsets. Offsets 1, 4, 17, 20, 28, and 68 do not establish object boundaries or field names.

Some call results occupy represented 64-bit containers whose low and high 32-bit halves are consumed separately. This does not establish a public 64-bit return convention.

Signed shifts, overflow, pointer conversion, and address truncation are not independently validated. Statements requiring low-32-bit arithmetic are conditional on that interpretation. Endianness and overlapping-store byte effects remain target-dependent.

### Opening calls and halfword stores

Four indirect calls precede the first explicit memory store:

- The first receives twice P and the incoming integer context shifted left four.
- The second has no represented explicit arguments.
- The third receives twice P in both represented argument positions.
- The fourth has no represented explicit arguments.

The subsequent 16-bit store order is:

| Group | Ordered stores |
|---|---|
| Initial pair | V at 2P; narrowed H shifted left five at P. |
| Next pair | V at 128P; the same H-derived value at 64P. |
| Three further pairs | V at 128P; low 16 bits of P shifted left seven at 64P. |
| Four final pairs | Zero at 128P; that same P-derived value at 64P. |

Repeated accesses are observable parts of the trace. Final contents alone are not an equivalent specification.

With nonoverlapping ordinary-memory destinations, the immediate final values are V at 2P, the H-derived halfword at P, zero at 128P, and the P-derived halfword at 64P. Coincident or partially overlapping destinations invalidate that independent-values description.

### Seed observations and reset-marker assignments

Three represented Seed evaluations occur before the first seed-derived store. The first is retained for later large-scale destinations; the second supplies a destination multiplied by 32; the third supplies a destination multiplied by 64.

Calling these observations **S₁**, **S₂**, and **S₃**, the six ordered 16-bit zero stores target:

| Order | Destination |
|---|---|
| 1 | 64S₃ |
| 2 | 32S₂ |
| 3 | 1,048,576S₁ |
| 4 | 524,288S₁ |
| 5 | 1,048,576S₁ |
| 6 | 524,288S₁ |

None of these stores causes a fresh represented Seed evaluation for the remaining destinations.

There are five explicit zero assignments to the Reset marker:

1. After these six stores.
2. After the next four indirect calls.
3. After eight further indirect calls, before the large derived-address sequence.
4. After that sequence’s concluding halfword stores, before the zero-derived call phase.
5. After the twelve address-zero stores described below.

Only two additional clears occur between the first clear and the large derived-address sequence. Calls may make other writes; this count covers only explicit assignments by F-d333ba4aaa3a. The global declaration width is unresolved.

### Call-driven derived-address updates

The next substantial phase forwards call results, shifted values, and separately consumed low/high result halves through further indirect calls.

Several stages construct a numerical base from a high 32-bit result half shifted left sixteen. Calls interleave with 16-bit stores at destinations including:

- Twice the base.
- The base itself.
- The base plus its low 24 bits shifted right fourteen.
- 256 times the base.
- A call-produced offset added to 256 times the base.

Under low-32-bit arithmetic, such a base has sixteen low zero bits. Narrowing it, or further left-shifted versions, to sixteen bits yields zero. This observation does not make every store in the phase zero: one masked-and-shifted halfword can be either zero or 32,768, and later halfwords consume a call result’s low sixteen bits.

Near the phase’s end, the low 24 bits of a retained base, shifted right eight, supply another address. Stores through it precede repeated stores through the earlier base and through large-scale destinations derived from that base’s upper bits. The fourth Reset-marker clear follows these stores.

### Zero-derived phase and result-addressed clearing

The next phase explicitly zeroes the retained operands used in its shifted and masked call arguments. Those arguments are consequently zero-derived.

After its calls, twelve explicit 16-bit stores have both destination zero and value zero. No visible null-address check bypasses them. If the environment rejects the first access, later effects need not occur. The fifth Reset-marker clear follows only if the group completes.

Subsequent calls provide additional destinations:

- An ordinary address-like result receives zero at twice its numerical address, then zero at the address itself.
- Each of three secondary-result destinations receives two repetitions of that alternating pair.
- A fourth secondary-result destination receives one pair.

The secondary channels’ convention and relationship to ordinary results are unresolved.

State is then explicitly assigned zero for the first time.

### Selector-based byte updates and word accesses

The following extended phase repeatedly reads an unsigned selector byte and writes a byte at the selector’s numerical value plus 17. These selected destinations range from 17 through 272 inclusive.

Common transfers combine a 32-bit read at a computed address plus four, a selector read at another scaled address plus one, and a selected byte store containing the source word’s low eight bits. Other selected values include zero, shifted results, or selected upper bits of retained words.

Every represented selector evaluation remains distinct. Intervening calls or overlapping writes can change the next observation. Where a source-word read and selector read occur in one assignment expression, both precede the dependent store, but their relative physical ordering is not established.

Repeated 32-bit stores use computed destinations plus 20, with scaling factors including four, eight, sixteen, and larger powers of two. Their values include selectors, zeros, shifted results, and computed addresses.

Other updates include paired byte stores at a base plus 17 and then that base plus one, and a byte store at a computed base plus 28.

### Reference and State chronology

The following observations are independent evaluations. They must not be consolidated merely because they concern the same global.

#### First Reference observation

During the selector-processing phase, Reference is evaluated as a numerical value, **R₁**. A zero byte is stored at R₁ + 17.

R₁ remains captured across subsequent calls. It supplies repeated call arguments, an argument shifted left two, and a later selector-source address of 2R₁ + 1. That selector is freshly read before its own selected zero-byte store.

R₁ is not established as an unsigned byte. Its direct destination R₁ + 17 has no 17–272 range guarantee.

#### First State snapshot

Later, following a computed 32-bit store derived from selected result bits, State is read into a retained 32-bit snapshot, **A**.

Calls then execute before A shifted left five supplies a 32-bit store at four times a later call result plus 20. This store consumes the captured A, not a fresh State evaluation.

The earlier explicit State clear does not prove A is zero: substantial activity, including calls, precedes this read.

#### Second clear and second State snapshot

Much later, after further selector transfers, State is explicitly assigned zero a second time. The next relevant order is:

1. Five indirect calls execute.
2. A zero 32-bit word is stored at four times the last result plus 20.
3. State is freshly read into a retained unsigned 32-bit snapshot, **B**.
4. Further calls execute before B’s byte and argument uses.

Thus B is not the value captured immediately at the clear. Both intervening calls and the zero-word store can affect the later observation.

#### Second and third Reference observations

After B has been captured and further calls have executed, Reference is evaluated again as **R₂**. B’s low byte is stored at R₂ + 17.

Subsequent calls consume B shifted left two and B shifted right six. These uses retain B even if a callee changes State.

After those calls, Reference is freshly evaluated a third time as **R₃**. A byte containing B shifted right twenty-two, narrowed to eight bits, is stored at R₃ + 17.

R₃ is retained across five further calls. A 32-bit word is then read at 64R₃; call this captured word **W**. W is stored at 4W + 20.

R₂ and R₃ cannot be replaced with R₁, or with each other. Calls and potentially overlapping writes intervene.

#### Independent State destination snapshot

After the W store, State is independently evaluated again. That fresh value, **C**, supplies a destination base multiplied by 33,554,432.

Five calls intervene before W is stored at that captured base plus 20. The destination depends on C observed before those calls, whereas the stored value remains W from the earlier read at 64R₃.

Neither B nor zero may replace C. Conversely, a later State change does not retroactively change this retained destination calculation.

### Distinct reads at numerical address 68

Three fixed-address 32-bit reads and a later derived-address read have separate roles.

Earlier in the trace, a retained numerical base **L** supplies a 32-bit source read whose value is shifted left ten and captured for a call. The observable order around two fixed-address reads is:

| Order | Operation |
|---|---|
| 1 | Read the word at L and retain its shifted value. |
| 2 | Store byte eight at L + 17. |
| 3 | Freshly read the 32-bit word at numerical address 68 for a call argument; the call also receives the retained shifted value twice. |
| 4 | Complete that call and four further calls. |
| 5 | Store byte five at the same retained destination L + 17. |
| 6 | Freshly read the 32-bit word at numerical address 68 for another call argument. |

The second address-68 argument does not reuse the first observation. Calls and the byte update separate them, and preservation of address 68 is not established.

Later, after the Reference/State chronology above and further calls and byte updates, an unsigned 32-bit result **Q** determines another operation: a third fresh word read at numerical address 68 supplies a 32-bit store at 8Q + 20.

A retained offset is then formed from Q masked to its low thirty bits and shifted right twenty. After five intervening calls, a fresh word read at that offset plus 68 supplies a word store at four times a later result plus 20.

This last read is a distinct derived-address operation. The offset ranges from zero through 1,023, so its numerical source address ranges from 68 through 1,091. Even when the offset is zero, the read is not the earlier fixed-address snapshot.

### Final global update and terminal loop

A later unsigned 32-bit call result shifted right eighteen is assigned to a third global state location. The assigned expression ranges from zero through 16,383; the global destination’s declaration width is unresolved. Shifting that retained bounded value right nineteen yields zero.

Further calls, selector updates, and computed word stores precede the terminal loop.

Immediately before the loop, a retained index is zero. A selector byte is read from numerical address one. The low byte of a retained call result shifted left two is stored at that selector plus 17.

Each iteration has two groups of five calls, separated by a fresh selector read from address one and its dependent byte store:

- The first group’s first call receives the retained shifted result and the most recently observed selector shifted left eighteen.
- The midpoint byte store uses the freshly read selector plus 17. Its value is a separately retained unsigned word shifted right twenty-two and narrowed to eight bits.
- The second group’s first call receives the first group’s final result shifted left two.
- The second group’s final result shifted left two becomes the next iteration’s retained call argument.
- The separately retained source for the midpoint byte store becomes zero.

The first midpoint value can be nonzero. Subsequent midpoint values are zero in the visible body. The next iteration’s first call uses the preceding midpoint selector; it does not reread address one before that call. There is no exit condition.

## Side effects

Observable effects comprise indirect calls, width-specific memory accesses, explicit global assignments, and indefinite repetition if execution continues.

Repeated stores and separate global evaluations are not interchangeable with final-state summaries. Calls may alter any relevant global or memory location unless an unavailable dependency contract says otherwise.

No transaction, rollback, synchronization, atomicity, or idempotence guarantee is established. An interruption can leave partial effects.

No available dependency contract establishes allocation, release, or ownership transfer. Passing an address does not establish borrowing, retention, copying, or permission to release it. Ownership is **documented_only**.

## Dependencies

F-d333ba4aaa3a is the only supplied opaque function identity. No additional dependency IDs or contracts are available.

Unresolved indirect dependencies include the context-derived opening target, later numerically constructed targets, ordinary-result producers, represented multiword-result producers, and secondary-result producers.

No dependency is assumed to return, preserve globals, validate addresses, or own or release memory. Similar argument shapes do not establish identical callee identities.

## Acceptance examples

These are conditional consequences of static evidence, not executed tests.

1. **Opening repetitions:** With returning calls and valid destinations, all opening halfword writes occur in the stated order. Matching only final contents is insufficient.

2. **Independent Seed observations:** If S₁ = 1, S₂ = 2, and S₃ = 3, with valid arithmetic and destinations, the six stores target 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Reset placement:** The fourth explicit Reset-marker clear follows the large derived-address stores; it cannot be moved ahead of them.

4. **State retention:** If A is 3 and an intervening callee changes State to 9, the A-dependent word store uses 96, assuming defined arithmetic, not 288.

5. **Post-clear observation:** If a call changes State after its second clear, B may capture that changed value. If the intervening zero-word store overlaps State, that store may also affect B.

6. **Separate References:** If R₂ = 100, R₃ = 200, and B = 4,194,311, the corresponding bytes are seven at address 117 and one at address 217. The subsequent reference-derived word read uses address 12,800, subject to valid accesses.

7. **Independent destination snapshot:** If C = 2, the retained destination for the later W store is 67,108,884 under representable arithmetic. A subsequent callee change to State does not recompute it.

8. **Fresh address-68 values:** If address 68 yields different words at its three fixed-address evaluations, the two argument uses and later word store consume their respective observations. Snapshot reuse would not match.

9. **Derived read alias:** If Q’s masked-and-shifted offset is zero, the derived source is also address 68, but its later read remains independent.

10. **Zero-address failure:** If address zero rejects halfword writes, reaching the twelve-store group does not imply continuation, a returned error, or execution of the fifth Reset-marker clear.

11. **Selector boundary:** Selector 255 directs a selected store to address 272. Reference-derived destinations have no corresponding bound.

12. **Loop transition:** With returning calls and completing accesses, the loop does not return. Its first midpoint byte may be nonzero; subsequent midpoint bytes are zero, with freshly selected destinations.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention, incoming context, and secondary-result semantics.
- Indirect callee identities, effects, termination, and ownership behavior.
- Target-specific signed arithmetic, pointer conversion, and truncation.
- Exact global declaration widths and overlapping-storage relationships.
- Physical load realization of represented global evaluations.
- Endianness, alignment, atomicity, and physical access ordering beyond established dependencies.
- Whether addresses denote ordinary memory, mapped devices, or invalid regions.
- Application-level meaning and fidelity of omitted control-flow regions.

No universally safe explicit-input range is established.

## Evidence

**Established static evidence:** the supplied representation supports the explicit interface, opening store sequence, three Seed evaluations, five placed Reset-marker clears, call-driven address updates, twelve address-zero stores, selector transfers, distinct Reference evaluations, retained State snapshots, separate fixed-address-68 reads, subsequent derived-address read, and unconditional terminal loop.

**Inferred intent:** initialization or low-level state manipulation is plausible but unconfirmed.

**Evidence limitations:** annotations concerning removed unreachable regions and overlapping symbols are source-facing claims, not independently validated execution facts. Represented types and call signatures likewise do not establish the target ABI.

No runtime tests, target execution, call tracing, or memory inspection have been performed.
