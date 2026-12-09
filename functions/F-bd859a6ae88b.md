<!-- Trusted provenance: F-bd859a6ae88b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bd859a6ae88b

## Purpose

F-bd859a6ae88b executes an ordered chain of indirect dependency invocations, derives address material from returned bit patterns, performs mixed-width memory updates, and invokes a final unresolved dependency with four arguments.

**Established static evidence:** the represented interface has two 32-bit inputs and no explicit return value. Observable effects include dependency invocations, memory captures, fixed-address accesses, computed writes, repeated publications, and final dispatch.

**[INFERENCE] Intent:** the offset-based accesses and self-references resemble manipulation of interconnected records or encoded state. Neither interpretation establishes an application-level purpose. Character-valued constants do not establish text output.

This contract distinguishes represented behavior from unresolved calling conventions, arithmetic semantics, memory layout, and dependency effects.

## Interface

### Explicit inputs

| Input | Represented width | Supported use |
|---|---:|---|
| First input | Signed 32-bit quantity | Forwarded unchanged to the first dependency, together with a derivative shifted left by six bits. Further shifted derivatives participate in early calls. |
| Second input | 32 opaque bits | Forwarded unchanged to the first dependency. No subsequent direct use is visible. |

Neither input is established as a pointer, length, handle, or ownership-bearing reference.

### Implicit inputs

Execution also depends on entry linkage state, indirect targets, dependency results, auxiliary result channels, existing memory, and dependency-induced state changes.

The explicit inputs alone do not determine the memory trace or final arguments. Unknown dependencies must not be assumed to preserve globals, memory, auxiliary channels, or ownership.

### Outputs and completion

There is no represented explicit result value. Outputs consist of calls and memory effects.

After the last explicit word store, F-unresolved-003 receives four represented 32-bit arguments:

1. `0x72`.
2. A late word loaded at offset `0x64` from a final lookup base.
3. A word captured earlier at offset `0x14` from the link-derived base.
4. A later word loaded at offset `0x74` from the final lookup base.

The word initially captured at fixed address `0xa9` is **not** the final fourth argument. A later capture replaces that operand.

A return is represented after dispatch. The actual transfer convention, target, and ordinary-return behavior remain **documented_only**.

### Preconditions

Completion requires executable indirect targets, compatible calling conventions, accessible storage for every reached access width, and environmental support for the represented arithmetic and addressing operations.

No local null check, bounds check, alignment repair, or low-address rejection is visible. These requirements are not locally enforced.

## Behavior

### Invocation chain and arithmetic

Before the explicit data-memory mutation phase, the function executes a long straight-line chain of indirect invocations. No local conditional branch or loop is represented.

The first invocation receives the first input, the second input, and the first input shifted left by six bits, in that order. Later invocations consume selected results, retained derivatives, zero values, and auxiliary result-channel values.

Invocations without displayed arguments remain observable calls with potentially unknown implicit inputs. Unused results do not make calls dispensable. Repeated argument patterns do not establish common targets or identical results.

Most scalar operations are represented at 32-bit width. Some results occupy represented 64-bit containers whose low and high 32-bit halves are selected separately. This does not establish a native single-value 64-bit return convention.

Transformations include logical right shifts, left shifts, scaling by powers of two, and low-field masks. Under a **conditional 32-bit wrapping bit-vector interpretation**, a left shift by eight followed by logical right shift by eight retains the original low 24 bits.

Signed left shifts, overflow, and a late signed variable right shift require environmental semantics. Portable signed-arithmetic behavior must not be substituted for unknown machine behavior.

### Address and capture roles

These names identify contract roles, not recovered object types or source identifiers.

| Role | Supported origin |
|---|---|
| Primary base | An earlier dependency result multiplied by `0x02000000`. |
| Sparse base | Another earlier result shifted left by 25 bits. |
| Compact index | A result shifted left by eight, masked with `0x7fff`, then logically shifted right by six. |
| Compact base | Twice the compact index. |
| Retained shifted value | An earlier result shifted left by eight and retained across intervening calls. |
| Replacement capture | The old word captured at a converted-global-derived address plus `0x54`, before replacement. |
| Fourfold base | Four times the replacement capture. |
| Adjusted base | The fourfold base minus `0x96`. |
| Publication base | Four times the adjusted base. |
| Later link word | A word obtained through the later byte-indexed lookup at offset `0x74`. |
| Link-derived base | Twice the later link word. |
| Publication payload | Four times the later link word. |
| Global-held base | The 32-bit value actually read from separate global storage immediately before the explicit fixed-address word store at `0x60`. |

**The global-held base and publication base have different origins.** The publication base is computed; the global-held base is loaded. No equality between them is established.

Under the conditional bit-vector interpretation, the compact index is a multiple of four from zero through 508, and the compact base is a multiple of eight from zero through 1016. These bounds do not establish accessible storage.

### Initial mutation and replacement capture

The final paired dependency result supplies the address for the first word store: its high half plus `0x14` receives the sparse base. A byte store at sparse-base offset nine then uses the low byte of that high half. A word store through the final low half scaled by 256 plus `0x54` receives the primary base. A second byte store at sparse-base offset nine uses the low byte of the sparse base.

Both byte stores are separate events.

The function clears primary-base offset `0x14`, reads a byte at primary-base offset five, clears compact-base offset `0x14`, and stores the zero-extended byte as a word at primary-base offset `0x34`. It then rereads primary-base offset `0x14`, clears compact-base offset `0x14` again, and writes the reread’s low byte twice consecutively at compact-base offset `0x15`.

The earlier clear does not prove that the reread returns zero: intervening computed stores may alias it.

Next, global storage at `0x05` is evaluated and converted to unsigned 32 bits for addressing. **The underlying load width and conversion details are documented_only.** The conversion does not establish an eight-bit load.

Fixed address `0x01` then receives the low byte of the compact base. Subsequent computed writes use the converted global value, compact index, primary base, retained shifted value, and previously loaded word. Primary-base offset `0x11` receives the retained shifted value’s low byte and is then explicitly cleared, with another computed word store between those byte writes.

The word at the converted-global-derived base plus `0x54` is captured before that location is replaced. This old word is the replacement capture.

### Interconnected writes and link lookups

The next portion follows words at offset `0x74`, writes through loaded links, establishes self-references at offsets `0x14` and `0x24`, and scales the replacement capture by two, four, and eight.

Fixed address `0x54` receives a word containing twice the replacement capture. This is an actual fixed-address store between compact-base offset-`0x14` writes, not merely address arithmetic.

After further compact-base word writes and duplicate byte writes, fixed address `0x15` receives the low byte of the compact base. It does not receive the compact index or the replacement capture’s low byte.

The interconnected accesses include word writes at offsets `0x34`, `0x44`, and `0x54`; byte reads at offset five; byte-indexed word-link reads at offset `0x74`; self-reference writes; and byte writes at offsets nine, `0x0d`, and `0x15`. A word at offset `0x64` also supplies a computed base.

One offset-five byte read is repeated after intervening writes. Its later result must not generally be replaced with the earlier result.

The later link word determines three stores containing `0x3a`:

- An eight-bit store through four times that word.
- A 16-bit store through eight times that word.
- A 32-bit store through four times that word plus `0x20`.

These accesses do not establish independent structure fields. For example, byte offset `0x15` overlaps word offset `0x14`.

### Publication and retained global capture

Publication-base offset `0x20` receives four word stores, in order: `0x20`, `0x2f`, a zero-extended byte read from publication-base offset four, and `0x20`. The byte read occurs after the `0x2f` store and before the third word store.

The function next reads separate global storage to capture the **global-held base**, then writes the word `0x20` at fixed address `0x60`.

The capture is the value present **when this global read occurs**, not necessarily the value present at function entry. Earlier unknown dependency calls and computed stores may already have changed that storage.

Publication groups subsequently use this retained global-held base without a displayed refresh. They do not substitute the computed publication base for it.

The initial group uses eight times the replacement capture as its scaled value. Later displayed groups use eight times the adjusted base. Each group preserves this ordering:

- A word publication at the scaled value plus `0x54`, containing the publication payload.
- A byte store at global-held-base offset `0x19`, containing the publication base’s low byte.
- A byte store at publication-base offset `0x11`, containing the captured global-held base’s low byte.
- A word store at global-held-base offset `0x34`, containing the group’s scaled value.

The repeated groups show no changing counter, traversal, or refreshed global capture. Every displayed repetition remains a distinct group. Exact multiplicity is not quantified here and remains **documented_only**; this does not permit collapsing repetitions.

### Fixed-global chronology

Computed accesses occur between these rows and may reach fixed-address storage.

| Order | Access | Supported value or significance |
|---:|---|---|
| 1 | Evaluate storage at `0x05` | Converted to unsigned 32 bits for addressing; underlying load width unresolved. |
| 2 | Byte store at `0x01` | Low eight bits of the compact base. |
| 3 | Word store at `0x54` | Twice the replacement capture. |
| 4 | Byte store at `0x15` | Low eight bits of the compact base. |
| 5 | Read separate global-held-base storage | Captures the 32-bit global-held base present at this read, not the separately computed publication base. |
| 6 | Word store at `0x60` | `0x20`, after the global-held-base capture. |
| 7 | Word read at `0xa9` | Initial final-phase capture, after the repeated publication groups. |
| 8 | Byte store at `0x3a` | Low eight bits of eight times the adjusted base plus `0x30`. |
| 9 | Byte store at `0x67` | Low eight bits of the word captured at `0xa9`. |
| 10 | Byte read at `0x67`, then byte store at `0x21` | Copies storage as read at this later point. |
| 11 | Later byte read at `0x67` | Supplies publication-base offset nine. |
| 12 | Another later byte read at `0x67` | Supplies the same computed byte destination after intervening writes and a word capture. |

No explicit later fixed-address reread of `0x01`, `0x15`, `0x54`, or `0x60` is represented. Computed accesses can nevertheless reach them.

### Final captures, rereads, and dispatch

After the word capture at `0xa9`, the function captures a word at publication-payload offset `0x74`, updates `0x3a`, captures link-derived-base offset `0x14` for the final third argument, and captures publication-base offset four.

Before the explicit store at `0x67`, computed writes modify link-derived-base offset `0x0d`, publication-base offsets eight, `0x0d`, and nine, and link-derived-base offset `0x54`. The offset-eight byte receives `0x6c`; the offset-`0x54` word receives the link-derived base itself.

After `0x67` receives the low byte of the original `0xa9` capture, a word is loaded at link-derived-base offset `0x44`. A fresh read of `0x67` then supplies the byte stored at `0x21`.

The loaded word supplies a byte at publication-base offset `0x10`, a word at global-held-base offset `0x54`, and a shifted byte at link-derived-base offset one. The shift uses the signed loaded word and the publication base’s low eight bits as its count. Counts at least 32 and negative-value right-shift semantics remain unresolved.

Global-held-base offset `0x54` is overwritten with the publication base. A word captured at publication-base offset `0x40` is stored at publication-base offset `0x10`, overlapping the earlier byte destination. Other writes publish the retained offset-four capture at global-held-base offset `0x74` and the link-derived base at global-held-base offset `0x44`.

The next read of `0x67` supplies publication-base offset nine. Following another computed byte write, the original `0xa9` word is stored at publication-base offset `0x44`. A word is then captured at publication-base offset `0x54`.

Only after that capture does the third read of `0x67` supply another byte store at publication-base offset nine. These reads must remain distinct because intervening computed writes may change `0x67`.

The captured publication-offset-`0x54` word becomes another base. Subsequent writes use the earlier publication-payload-offset-`0x74` capture, restore the retained link-derived-offset-`0x14` word through link-derived-base offset `0x54`, capture publication-base offset `0x14`, and replace publication-base offset `0x44`.

A word loaded at link-derived-base offset four supplies the final lookup base. It determines the address of a 16-bit `0x65` store through twice its value, followed by the offset-`0x64` load supplying the final second argument.

Further effects include a byte write using the publication-offset-`0x14` capture, a word store of decimal 100 at offset `0x54` of the other captured base, and the final-lookup-base offset-`0x74` load supplying the fourth argument.

A late word capture at link-derived-base offset `0x64` supplies both a computed destination base and the last explicit word-store payload. That last store is addressed through twice the final second argument. Final dispatch occurs afterward.

## Side effects

### Memory semantics and layout

Explicit access widths are eight, 16, and 32 bits, except for the unresolved global evaluation at `0x05`.

Stores retain the low bits appropriate to their width. Explicit unsigned byte loads used as words are zero-extended. This rule must not be extended to `0x05` without type evidence.

No allocation extent, record schema, non-aliasing guarantee, or valid pointer range is established. Fixed low addresses are represented access locations, not null checks.

Computed writes may overlap fixed globals, other destinations, or storage supplying future operands. Captures and rereads therefore have different semantics. Repeated stores cannot generally be reduced to final-state assignments.

No atomicity, synchronization, barriers, or concurrent-mutation protection is established. Endianness affects overlapping mixed-width results.

### Ownership and errors

No explicit allocation, release, ownership transfer, or reference-count operation is identified. Unknown dependencies may perform such operations; their behavior is not constrained here.

There is no visible status result, diagnostic, retry, rollback, or cleanup branch. A failing access or nonreturning dependency may leave earlier effects in place. Transactional behavior is unsupported.

## Dependencies

| Opaque ID | Role | Known contract |
|---|---|---|
| F-unresolved-001 | First indirect target, derived from entry linkage state | Receives both explicit inputs and the shifted first input; other effects unknown. |
| F-unresolved-002 | Collective documentation label for intervening targets | Ordered invocations with partially represented arguments and result channels. |
| F-unresolved-003 | Final unresolved target | Receives four represented 32-bit arguments beginning with `0x72`. |

F-unresolved-002 does not imply that intervening calls share a target. Individual identities, prototypes, memory effects, ownership behavior, and preservation guarantees remain **documented_only**.

## Acceptance examples

These are conditional static-review examples, not executed tests.

### Input forwarding

For first input one, the first dependency receives one, the unchanged second input, and 64. This does not determine subsequent memory effects.

### Compact-base truncation

Under wrapping bit-vector semantics, a compact-index-producing result whose low seven bits are all set yields compact index 508 and compact base 1016, or `0x3f8`.

The explicit byte stores at `0x01` and `0x15` each contribute `0xf8` when reached. Aliases may subsequently change those locations.

### Fixed word scaling

If the replacement capture is three and execution reaches the relevant store, fixed address `0x54` receives the word six. This is not a store through address six.

### Global-held-base capture and distinct bases

Suppose global-held-base storage contains one value at entry but contains `0x2000` when the represented global read occurs. The capture is `0x2000`, regardless of the entry value.

If the separately computed publication base is `0x3008`, the subsequent `0x60` word store still contains `0x20`. Publication groups use `0x2000` for global-held-base destinations and `0x3008` for publication-base destinations. In particular, their corresponding byte destinations are `0x2019` and `0x3019`, with payloads `0x08` and `0x00`.

This example assumes accessible storage and defined arithmetic. Substituting the entry value or publication base for the captured `0x2000` is unacceptable.

### Distinct `0x67` reads

Suppose the original `0xa9` capture has low byte `0x44`. The explicit store at `0x67` contributes `0x44`.

Without intervening relevant mutation, the read supplying `0x21` also contributes `0x44`. If computed writes change `0x67` to `0xab` before the second read, its computed store uses `0xab`. A change to `0xcd` before the third read requires that store to use `0xcd`.

Replacing all three reads with the original byte is unacceptable under those conditions.

### Final dispatch and interruption

If all preceding operations complete, dispatch follows the last word store and uses the specified late captures. The original `0xa9` capture must not replace the final fourth argument.

If an earlier dependency does not return, later calls and stores need not occur. No local recovery path is represented.

## Uncertainties

The following remain **documented_only**:

- Application purpose and object interpretation.
- Dependency identities, calling conventions, effects, ownership, and preservation.
- Production and persistence of auxiliary result channels.
- Accuracy of paired-result and no-displayed-argument interfaces.
- Underlying load width and conversion details at `0x05`.
- Signed overflow, signed shifts, and variable-shift behavior.
- Address wrapping, endianness, alignment, and low-address accessibility.
- Object boundaries, lifetimes, aliases, and memory-observer model.
- Exact repeated-publication multiplicity, not quantified here.
- Final transfer convention and ordinary-return behavior.

The value of the global-held base is also unknown until its read. Its independence from the computed publication base and its capture before the fixed store at `0x60` are established, not unresolved.

## Evidence

This contract uses only the supplied static representation and opaque identity mapping. Prior prose, feedback, and source comments are not independent proof.

Static support for the global distinction consists of separate origins: multiplication produces the publication base, while a later global read supplies the global-held base before the `0x60` store. Nothing establishes equality or preservation of the global’s entry value.

Other established observations include represented widths, ordered invocations, explicit access widths, constants, address relationships, capture timing, distinct rereads, and final-argument provenance.

Arithmetic bounds and numeric examples are conditional deductions under their stated assumptions. Record-like intent is explicitly inferred.

No tools, implementation access, dependency inspection, runtime execution, or runtime tests have been used.
