<!-- Trusted provenance: F-ebba7f0a837e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ebba7f0a837e

## Purpose

F-ebba7f0a837e makes an extended sequence of indirect dependency calls, transforms selected results, mutates fixed and computed storage, and ends with an unresolved four-argument indirect transfer.

**Established static evidence:** the supplied representation establishes these interactions and their represented ordering. It does not establish an application-level purpose, a recognized data structure, or a success condition.

All described effects are conditional on execution reaching them. A dependency, invalid destination, or failed memory access may prevent subsequent effects. No runtime tests have been performed.

## Interface

### Entry, effective inputs, and outputs

The represented interface has no explicit parameters and no declared return value. Effective inputs include incoming link-related execution state, dependency result channels, existing storage contents, and an unresolved terminal destination.

Observable outputs comprise dependency interactions and storage effects. No returned object, status code, or ownership transfer is established. Whether the terminal transfer returns, and whether ordinary completion follows it, remain **documented_only**.

### Widths and arithmetic

Explicit computed accesses establish the following widths:

| Operation | Width |
|---|---:|
| Byte access or explicit byte narrowing | 8 bits |
| Halfword store | 16 bits |
| Word access or retained word | 32 bits |
| Selected paired dependency result | 64 bits |

A retained value’s width does not establish the width of the storage from which a named global supplied it. Likewise, narrowing an assignment’s right-hand side does not establish a named global destination’s store width.

Numerical low-word and high-word extraction does not establish byte order or a conventional paired-result ABI. Offsets below are byte offsets.

Unsigned calculations use their represented widths. Signed shifts, multiplication, and address arithmetic do not independently establish target behavior on overflow. Examples requiring modular arithmetic explicitly assume 32-bit machine-bit-vector semantics. Dynamic signed right-shift behavior, including counts of 32 or greater, is unresolved.

### Named fixed-storage caveat

Declarations are absent for the named globals associated with addresses **1, 5, 21, 33, 58, 84, 96, 103, 169, and 0x087FBBBC**. For every one, underlying storage width, signedness, and declaration-dependent extension or truncation remain **documented_only**.

The following distinctions apply throughout this contract:

| Address | Established value-level operation; underlying access width unknown |
|---|---|
| 1 | Assignment supplied an explicitly narrowed 8-bit value |
| 5 | Evaluation converted to unsigned 32 bits |
| 21 | Assignment supplied an explicitly narrowed 8-bit value |
| 33 | Assignment supplied a fresh evaluation of the address-103 global |
| 58 | Assignment supplied a character-narrowed value multiplied by 8, then increased by 48 |
| 84 | Assignment supplied a represented 32-bit shifted expression |
| 96 | Assignment supplied numeric 32 |
| 103 | Assignment supplied the low 8 bits of a retained 32-bit value; three later evaluations occur |
| 169 | Evaluation retained in a 32-bit value |
| 0x087FBBBC | Evaluation retained in a signed 32-bit, address-like value |

In particular, address 169 is **not established to undergo a complete four-byte memory read**, address 103 is **not established to undergo byte-wide source reads**, and the stored-base evaluation is **not established to be a four-byte load**.

### Mathematical labels and layout limits

These labels describe retained values, not source identifiers, object types, or ownership:

| Label | Meaning |
|---|---|
| \(A\) | Retained dependency-result word shifted left by 25 |
| \(T\) | Another retained result multiplied by \(2^{25}\) |
| \(S\) | A later retained result shifted left by 8 |
| \(N\) | A result shifted left by 8, masked with 0x7FFF, then unsigned-shifted right by 6 |
| \(D\) | \(2N\) |
| \(E\) | Unsigned 32-bit conversion of the address-5 global evaluation |
| \(Q\) | Retained word from the early read at \(T+20\) |
| \(P\) | Retained word from the subsequent read at \(E+84\) |
| \(I,\ X\) | \(4P-150,\ 4I\) |
| \(Z\) | Result of the later byte-indexed offset-116 word lookup |
| \(Y,\ R\) | \(4Z,\ 2Z\) |
| \(B\) | Signed 32-bit value retained from the address-0x087FBBBC global |

Continued execution requires callable destinations, compatible result channels, and accessible computed storage at the explicit widths. Alignment and low-address mappings may matter. The function visibly validates none of these conditions.

Recurring offsets establish access relationships only. They do not establish allocation sizes, complete records, or valid object lifetimes.

## Behavior

### Dependency phase

Before its first explicit data-memory store, the function makes a long straight-line sequence of indirect calls. No explicit loop, conditional branch, or dependency-status check is represented.

The first destination depends on incoming link-related state plus displacement 0xFFE. Subsequent destinations generally derive from fixed code-relative locations plus that displacement. Similar argument shapes do not establish identical callees.

Calls have zero through four represented arguments. Results are ignored, retained as words, interpreted as paired words, or consumed through incompletely specified secondary channels. Some retained values survive many intervening calls.

Established transformation families include:

- Low words shifted left by 8, with high words passed unchanged.
- Three-argument combinations of low-word shifts by 8 and 14 surrounding an unchanged high word.
- Four-argument combinations repeating a transformed value.
- Explicit zeros mixed with retained results.
- Low-field masks of widths between 11 and 24 bits.
- Unsigned paired-result shifts by 34, 36, and 44, selecting high-word bits shifted right by 2, 4, and 12.

Transformation order matters. Shifting before masking need not equal masking before shifting. Width-limited left shifts followed by unsigned right shifts can permanently discard bits.

The complete per-call trace and individual dependency contracts remain **documented_only** here. These families do not authorize replacing the dependency phase with an arbitrary sequence of similarly shaped calls.

### Opening computed-memory effects

Let \(L\) and \(H\) be the low and high words of the final paired result before the memory phase. The opening effects have this represented order:

| Destination | Explicit access |
|---|---|
| \(H+20\) | Word store of \(A\) |
| \(A+9\) | Byte store of the low byte of \(H\) |
| \(256L+84\) | Word store of \(T\) |
| \(A+9\) | Byte overwrite with the low byte of \(A\) |

The first byte store remains part of the sequence despite the overwrite.

Next, \(T+20\) is cleared by a word store and an unsigned byte is read at \(T+5\). After a word clear at \(D+20\), that byte is zero-extended into a word store at \(T+52\). The word at \(T+20\) is then retained as \(Q\). Another clear at \(D+20\) precedes two consecutive byte stores of the low byte of \(Q\) at \(D+21\).

Aliasing prevents concluding that \(Q\) must be zero merely because an earlier store cleared its location.

### Address-5 evaluation and early fixed assignment

After those duplicate byte stores, the address-5 global is evaluated and converted to unsigned 32 bits as \(E\). Neither its source access width nor a range of 0–255 is established.

The following interactions occur in order:

| Interaction | Established value or explicit width |
|---|---|
| Assign address-1 global | Low 8 bits of \(D\); destination width unknown |
| Store at \(E+21\) | Byte containing the low byte of \(N\) |
| Store at \(T+17\) | Byte containing the low byte of \(S\) |
| Store at \(Q+84\) | Word \(S\) |
| Overwrite \(T+17\) | Byte zero |
| Read \(E+84\) | Word retained as \(P\) |
| Overwrite \(E+84\) | Word \(Q\) |
| Store at \(D+52\) | Word \(N\) |

The computed \(E\)-based accesses need not be low-address accesses.

### Address-derived updates

A word read at \(T+116\) supplies a base for an offset-84 word store. Its value is the dependency result that supplied \(T\), shifted left by 26 instead of multiplied by \(2^{25}\).

A nested update contains two represented word reads at \(D+116\): one supplies a destination base, the other a stored value. Their relative evaluation order is unresolved. Neither may be replaced with a cached value without additional memory-model evidence.

The surrounding effects include two word stores of \(P\) at \(P+36\), two byte stores of its low byte at offset 9 through the retained \(T+116\) base, and an intervening offset-84 word store of \(S\).

The next region orders its fixed interactions among computed writes:

1. \(D+20\) receives the dependency-derived value shifted left by 26.
2. The address-84 global is assigned the represented expression \(2P\); its store width remains unknown.
3. \(D+20\) receives word \(P\) twice.
4. \(D+21\) receives the low byte of \(4P\) twice.
5. The address-21 global is assigned the low 8 bits of \(D\); its store width remains unknown.
6. \(4P+84\) receives word \(S\).

### Scaled bases and byte-indexed lookups

A word read at \(D+116\), doubled, supplies a base used for offset-68 updates. The function also writes \(4P\) at \(D+52\), overwrites \(4P+84\) with scaled values, and performs byte writes at \(4P+21\).

An unsigned byte read at \(4P+5\) selects an offset-116 word lookup. Its result supplies a destination for an offset-68 word store, low-byte values for offset-13 stores, and further computed mutations. A word read at \(4P+100\) supplies a base for a byte store at offset 13 and a self-valued word store at offset 20.

Separately, the word read at \(4P+4\) supplies a retained base for **two distinct unsigned byte reads at offset 5**. Between those reads are computed stores, including offset-68 overwrites. The first byte result is zero-extended into a word store through the earlier lookup result. The second byte result indexes another offset-116 word lookup, yielding \(Z\).

Other effects in this region include repeated stores at \(4P+20\), \(4P+21\), and \(4P+84\), byte writes at offset 9, and offset-68 writes involving \(4P\) and \(8P\). Retaining a base or lookup result does not make the underlying storage stable.

### Constants, stored base, and repeated groups

Using \(Z\), numeric 58 is stored in this order: a byte at \(4Z\), a halfword at \(8Z\), and a word at \(4Z+32\).

The word at \(X+32\) receives four successive values: 32, 47, the zero-extended byte read at \(X+4\) at that point, and 32 again.

Only afterward is the address-0x087FBBBC global evaluated into signed 32-bit \(B\). This establishes a retained value width, not a source load width. The address-96 global is then assigned numeric 32, with declaration-dependent destination conversion.

The first repeated-region group consists of four ordered explicit stores:

- Word \(Y\) at \(8P+84\).
- Low byte of \(X\) at \(B+25\).
- Low byte of \(B\) at \(X+17\).
- Word \(8P\) at \(B+52\).

Subsequent groups preserve that ordering but use \(8I+84\) for the first destination and \(8I\) for the final value. The intervening byte stores remain present in every group.

The representation explicitly repeats these groups; it does not establish a dynamic loop, retry policy, or idempotence guarantee. Exact cardinality is **documented_only** in this contract, not permission to coalesce repetitions.

### Terminal retained evaluations

After the repeated region, the address-169 global is evaluated into a retained 32-bit value, followed by an explicit word read at \(Y+116\).

Next, the address-58 global is assigned an expression formed by converting \(I\) to a byte-sized character value, multiplying that converted value by 8, and adding 48. Character signedness and destination declaration are absent. The expression’s low eight bits correspond to \(8I+48\), but a byte-wide store or final truncation to those bits is **not established**.

That assignment precedes the explicit retained word reads at \(R+20\) and \(X+4\).

Subsequent explicit stores place the low byte of \(X\) at \(R+13\), byte 108 at \(X+8\), the low byte of \(B\) at \(X+13\) and then \(X+9\), and word \(R\) at \(R+84\).

### Address-103 evaluations and address-33 assignment

The address-103 global is assigned the low 8 bits of the retained address-169 value. The assignment does not establish an 8-bit destination store.

A word read at \(R+68\) supplies retained value \(V\). A **fresh evaluation** of the address-103 global then supplies the assignment to the address-33 global. Neither global’s access width or declaration-dependent conversion is established. In particular, this is not necessarily a byte-to-byte copy.

Before the second address-103 evaluation, the function stores the low byte of \(V\) at \(X+16\), word \(V\) at \(B+84\), and a byte at \(R+1\) derived from signed right-shifting \(V\). The shift count is the low byte of \(X\). Word \(X\) then overwrites \(B+84\).

An explicit word read at \(X+64\) precedes stores of the earlier retained \(X+4\) word at \(B+116\), the newly read word at \(X+16\), and word \(R\) at \(B+68\).

The **second distinct evaluation** of the address-103 global supplies an explicitly byte-sized store at \(X+9\). Thus the destination conversion is 8 bits; the source access width remains unknown.

The function then stores the low byte of \(X\) at \(R+9\), stores the retained 32-bit address-169 value as a word at \(X+68\), and reads the word at \(X+84\), retaining base \(W\).

The **third distinct evaluation** of the address-103 global supplies another byte store at \(X+9\). Intervening aliasing writes can make the three evaluated values differ. None may be replaced by the initially assigned value.

### Remaining mutations and terminal transfer

After the third evaluation and its byte store, the low byte of the retained \(Y+116\) word is stored at \(W+13\). The earlier retained \(R+20\) word replaces \(R+84\).

A word read at \(X+20\) precedes a byte store of the retained \(Y+116\) value at \(R+17\), followed by the low byte of \(W\) at \(X+9\) and word \(W\) at \(X+68\).

Let \(K\) be the word subsequently read at \(R+4\). Halfword 101 is stored at \(2K\), then the word at \(K+100\) is retained as \(M\). Before the later word read at \(K+116\), the function stores the low byte of the retained \(X+20\) word at \(W+17\), then word 100 at \(W+84\). Let \(U\) be the \(K+116\) result.

The final ordering is explicit:

| Order | Interaction |
|---:|---|
| 1 | Read word \(R+100\), retaining destination base \(J\) |
| 2 | Store the low byte of \(K\) at \(R+9\) |
| 3 | Store word \(M\) at \(J+84\) |
| 4 | Store word \(J\) at \(2M\) |
| 5 | Perform terminal indirect transfer |

The terminal destination receives, in order, **114, \(M\), the earlier retained word from \(R+20\), and \(U\)**.

## Side effects

Dependencies may mutate storage before the explicit memory phase. They are not assumed to preserve globals, retained address validity, or allocation lifetimes.

Explicit computed byte, halfword, and word accesses retain their widths. Named fixed-storage interactions retain their evaluation order and established value conversions, but their underlying access widths remain unresolved.

Overwrites do not erase earlier represented accesses. Aliasing may affect subsequent reads, including fresh global evaluations. Unknown global widths also leave the extent of possible overlap unresolved.

No atomicity, rollback, synchronization, memory barriers, or distinction between ordinary memory and mapped devices is established. Which represented accesses survive as externally observable machine transactions remains unresolved.

No allocation or release is directly identified. Passing or storing an address-like word establishes neither ownership transfer nor a lifetime guarantee. No visible null, bounds, alignment, or dependency-status checks provide a recovery path. Failure may leave earlier effects intact.

## Dependencies

| Opaque dependency ID | Established role |
|---|---|
| F-unknown-entry | First indirect target, dependent on incoming execution state |
| F-unknown-sequence | Collection of subsequent indirect call sites |
| F-unknown-terminal | Unresolved destination receiving the terminal four arguments |

These are role labels, not recovered identities. The collection label does not identify all intermediate destinations as one function.

Individual ABI details, secondary-result validity, storage effects, allocation or release behavior, and normal return remain **documented_only**.

## Acceptance examples

These are conditional static examples, not executed tests.

### Explicit widths versus retained widths

An explicit unsigned byte read yielding 0xFE, subsequently zero-extended into a word, supplies 254.

By contrast, retaining the address-169 global evaluation in 32 bits does not prove a four-byte source read. If its missing declaration instead specifies a narrower signed object, declaration-dependent extension may affect the retained value. No particular extension is required without that declaration.

### Address-5 interpretation

If the missing declaration establishes an unsigned-byte value of 7 at address 5, then \(E=7\). The designated \(E+21\) byte store targets 28, and the later \(E+84\) word read targets 91.

Without that premise, \(E\) is not limited to 255.

### Fixed assignments do not determine store width

If the low byte of \(D\) is 0xFE, the address-1 assignment is supplied that 8-bit value. A byte-sized destination and a wider destination can produce different storage footprints. The contract requires the represented narrowing and assignment order, not an invented one-byte store.

### Three address-103 evaluations

Suppose the three evaluations supply numeric 0x12, 0x134, and 0x256. The address-33 assignment receives the first value subject to its missing declaration. The two designated byte stores at \(X+9\) receive 0x34 and then 0x56.

This does not establish byte-wide source reads. Nor does it guarantee address 33 stores exactly one byte.

### Address-58 expression

For \(I=30\), the character conversion yields 30 under either ordinary signed or unsigned 8-bit character interpretation. The assignment expression is therefore 288.

If the missing destination declaration specifies an unsigned 8-bit object, it stores 32. If it specifies a compatible wider integer object, it can retain 288. The supplied evidence does not choose between those outcomes. The assignment still precedes the retained \(R+20\) and \(X+4\) reads.

### Final ordering under aliasing

If \(J+84=R+9\), accesses are supported, and the \(2M\) store does not overlap that location, the low-byte store of \(K\) occurs before the word store of \(M\). Reversing them can change final storage.

Only after both, and the word store at \(2M\), does terminal dispatch receive its four retained arguments.

## Uncertainties

The following remain **documented_only**:

- Application purpose and intended consumers.
- Authentic entry ABI, secondary-result channels, and completion behavior.
- Complete per-call trace, dependency identities, and dependency effects.
- Declarations, source and destination access widths, signedness, and conversion details for every named global listed above.
- Character signedness affecting the address-58 expression.
- Exact repeated-group cardinality specified independently here.
- Byte order, alignment support, address mappings, and lifetimes.
- Signed-overflow and dynamic-shift behavior.
- Relative evaluation order of the nested two-read update.
- Compiler visibility, concurrency, fault handling, and external observability.
- Ownership, allocation, and release behavior.

Interpreting numeric constants as text or recurring offsets as a particular record format is **inferred intent**, not an acceptance requirement.

## Evidence

Established claims derive from explicit computed-access widths, represented value conversions, dependency-result relationships, retained evaluations, ordered assignments, overwrites, and terminal arguments.

For named globals, addresses identify associated storage interactions but do not supply missing declarations. A 32-bit recipient at address 169 or 0x087FBBBC establishes retained width only. Byte destinations fed by address-103 evaluations establish destination narrowing only. Byte-narrowed assignment values at addresses 1, 21, or 103 do not establish destination store widths.

The address-58 expression narrows before multiplication and addition; it does not establish final byte truncation. The address-33 assignment directly consumes a fresh global evaluation, with both declarations unresolved.

No runtime execution, memory trace, dependency inspection, or test result supports this document. No snapshot hash or independent provenance claim is asserted.
