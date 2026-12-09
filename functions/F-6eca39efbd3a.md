<!-- Trusted provenance: F-6eca39efbd3a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6eca39efbd3a

## Purpose

F-6eca39efbd3a performs an ordered series of indirect invocations, transforms dependency results at several integer widths, mutates memory at fixed and computed addresses, and reaches a closing indirect transfer with four arguments.

The supplied static body establishes no business-level purpose. Repeated offsets, scaled addresses, and reciprocal address-like stores do not establish a string format, object layout, container, or ownership protocol.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, data dependencies, and access ordering.
- **Inferred intent:** possible interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior for which the supplied material does not establish a contract.

Ordering below refers to the represented static sequence. It does not establish hardware memory ordering, atomicity, or external observability of every operation. No runtime tests have been performed.

## Interface

### Explicit inputs

| Argument | Represented width | Established use |
|---|---:|---|
| First | 32 bits | No explicit use in the supplied body. |
| Second | 32 bits | No explicit use in the supplied body. |
| Third | Signed 32 bits | Shifted left by nine positions for an early indirect invocation. |

The lack of explicit uses of the first two arguments does not prove their irrelevance to machine-level execution. Implicit register inputs and the complete calling convention remain **documented_only**.

### Implicit inputs and preconditions

Execution depends on incoming return-link-related state, indirect targets, dependency results, secondary result channels, and memory at fixed and calculated addresses.

Uninterrupted completion requires:

- Every reached indirect target to support execution.
- Every reached memory access to be valid at its represented width.
- The execution environment to provide semantics for the represented arithmetic and shifts.
- Every dependency preceding a later operation to return control sufficiently far for that operation to be reached.

These are operational preconditions, not validations performed by this function. No explicit null check, bounds check, alignment check, allocation-success check, or recovery branch is represented.

### Outputs and ownership

No explicit return value is represented. Outputs consist of dependency interactions, memory effects, and the arguments supplied to the closing transfer.

The closing transfer receives four represented 32-bit arguments. A return appears afterward in the static body, but whether that transfer actually returns normally is **documented_only**. No success indication or particular return-register contents are established.

No allocation, release, reference counting, buffer ownership, or ownership transfer is established. Address-like results must not be treated as owned storage. Unknown dependencies may alter ownership or memory; their contracts are unavailable.

## Behavior

### Indirect invocation phase

The opening phase is a long straight-line sequence of indirect invocations interspersed with integer transformations. No explicit conditional branch or input-controlled loop is represented.

The first target is derived from incoming return-link-related state plus 0xFFE. Subsequent targets are predominantly formed from represented location-like values or references plus the same displacement. This target construction does not resolve their identities or contracts.

The invocation behavior retains the following distinctions:

- Adjacent invocations are separate events, including those with no explicit arguments.
- An unused primary result does not make an invocation dispensable.
- Literal zero arguments do not suppress an invocation.
- Results retained across intervening invocations remain associated with their original producers.
- Primary results, secondary result channels, and literal zeros are not interchangeable.
- An empty explicit argument list does not establish an absence of implicit machine-state inputs.

An early invocation receives a dependency-produced 32-bit value shifted left by eight and the third explicit input shifted left by nine.

Many later invocations consume a represented numerical 64-bit result as low and high 32-bit components. The low component is frequently shifted left by eight. The high component may be forwarded unchanged, shifted, masked, or retained for later use. This numerical decomposition establishes no physical return layout or memory byte order.

Other represented transformations include masks retaining low-order bits, logical right shifts, high-position left shifts, and extraction after 64-bit right shifts of 34, 36, or 44 positions. Some invocations receive the same transformed value in multiple argument positions. Others reuse earlier results rather than the most recent result.

The complete dependency interfaces, implicit inputs, and resolved targets remain **documented_only**. No assumption that a dependency preserves globals or reachable memory is justified.

### Widths and arithmetic

The representation distinguishes:

| Quantity or access | Width |
|---|---:|
| Byte reads and stores | 8 bits |
| Narrow stores | 16 bits |
| Ordinary values, word accesses, and represented address calculations | 32 bits |
| Composite dependency results | 64 bits |

Byte stores retain the low eight source bits. Sixteen-bit stores retain the low sixteen bits. Unsigned byte reads widen to values from 0 through 255. A 32-bit store affects four bytes even when its value is a small constant.

Explicitly unsigned right shifts are logical. Extraction from a 64-bit result occurs at that width before narrowing.

Some represented signed left shifts and multiplications can exceed the signed 32-bit range. Their complete machine-level behavior is not established by the static text. Modulo-2³² arithmetic is therefore a **conditional interpretation** for those expressions, not an unconditional rule. Saturation, checked overflow, and arbitrary-precision evaluation are also unsupported.

Under a 32-bit truncating interpretation, a left shift by eight followed by a left shift by twenty-three moves the original value by **thirty-one positions**, not thirty-two. Only its original least-significant bit can survive, at bit 31. This transformation is not unconditionally zero and must not be evaluated as a 64-bit intermediate transformation.

A closing signed right shift has a count derived from the emission base’s low byte. The count can exceed 31. Count masking, out-of-range behavior, and treatment of negative signed operands remain **documented_only**.

### Transition into direct mutation

Retained dependency results provide several address-like quantities:

- A result shifted left by twenty-five.
- A separate result multiplied by 2²⁵.
- A retained result already shifted left by eight.
- A small quantity obtained by masking a left-shift-by-eight result with 0x7FFF and then shifting right by six.

The mask bounds the small quantity above by 511. Under the conditional 32-bit truncating interpretation, its actual possible values are multiples of four from 0 through 508. Its doubled value is consequently a multiple of eight from 0 through 1016.

That doubled value is used directly as a memory base. No allocation-base addition is represented.

The last represented 64-bit dependency result contributes both components to the initial mutations. The initial access-order constraints are:

- A 32-bit store at the high component plus 0x14 precedes a byte store at the twenty-five-bit-shift-derived base plus 9.
- A 32-bit store at the low component multiplied by 256 plus 0x54 follows that byte store.
- A second byte store revisits the shift-derived base plus 9 with a different source: the low byte of the retained shift-derived value.
- A 32-bit zero store at the multiplication-derived base plus 0x14 precedes an unsigned byte read at that base plus 5.
- A 32-bit zero store at the small doubled base plus 0x14 intervenes before the widened byte is stored as 32 bits at the multiplication-derived base plus 0x34.

The first word store contains the retained twenty-five-bit-shift-derived value. The scaled-low-component destination receives the multiplication-derived base.

A subsequent 32-bit read revisits the multiplication-derived base plus 0x14. It is not unconditionally a read of zero: intervening destinations may alias that location, and the memory environment is unresolved.

### Mixed-width and derived-address mutation

The direct mutation phase uses offsets including 1, 4, 5, 8, 9, 0x0D, 0x10, 0x11, 0x14, 0x15, 0x19, 0x20, 0x24, 0x34, 0x40, 0x44, 0x54, 0x64, and 0x74.

These offsets identify access locations, not independent recovered fields:

| Access class | Established examples |
|---|---|
| Unsigned byte reads | Offsets 5 and 4 |
| Byte stores | Offsets 1, 8, 9, 0x0D, 0x10, 0x11, 0x15, 0x19 |
| 32-bit reads | Offsets 4, 0x14, 0x40, 0x44, 0x54, 0x64, 0x74 |
| 32-bit stores | Offsets 0x10, 0x14, 0x20, 0x24, 0x34, 0x44, 0x54, 0x74 |

A byte store at offset 0x15 overlaps the four-byte region beginning at offset 0x14. A byte at offset 0x10 is later replaced by a 32-bit store beginning there. Different access widths must not be modeled as disjoint fields.

Some loaded 32-bit values become bases for later accesses. An unsigned byte also becomes an address base for a 32-bit read at offset 0x74. Byte-valued data therefore cannot automatically be classified as a flag or character.

The body includes repeated identical writes, stores of a base into memory reached from that base, and narrowed address-like stores. Such accesses cannot be collapsed solely because a disjoint ordinary-RAM interpretation would produce the same final contents.

### Early fixed-address interactions

After the initial mutations and duplicated byte stores at the small doubled base plus 0x15, the function reads one byte at fixed address 0x05 and widens it.

The captured byte becomes a base for a byte store at offset 0x15 and later 32-bit accesses at offset 0x54. The byte write to fixed address 0x01 occurs **after** the 0x05 read and **before** that captured-base-plus-0x15 store.

Later, a 32-bit write to fixed address 0x54 is interleaved with repeated word stores at the small doubled base plus 0x14. A byte write to fixed address 0x15 follows further stores. These fixed writes remain distinct even when a computed destination may reach the same address.

### Constant emission and global-base capture

One region writes 0x3A using three width/destination combinations: a byte at a scaled address, sixteen bits at another scaled address, and thirty-two bits at an offset destination.

A separate arithmetic-derived destination, called the **emission base** here, receives four successive 32-bit stores at offset 0x20:

| Store occurrence | Value |
|---|---|
| First | 0x20 |
| Second | 0x2F |
| Third | Zero-extended byte read from emission base plus 4 |
| Fourth | 0x20 |

The byte read occurs after the second store and before the third. Aliasing or the memory environment can affect its value.

After this sequence, the function reads a 32-bit global base from fixed address 0x087FBBBC. That capture precedes the fixed 32-bit write of 0x20 to address 0x60.

The following repeated region uses the captured base, not a later reload. Its stores include:

- Byte stores at captured global base plus 0x19.
- Byte stores at emission base plus 0x11.
- Scaled 32-bit stores involving offsets 0x34 and 0x54.

The region is statically repeated, not an input-controlled loop. Its initial scaled store differs from the subsequent repeated scaled stores. Repetition must not be treated as permission to omit accesses or assume nonaliasing.

### Closing fixed-read ordering

For the closing region:

- **Doubled-link base** means a retained dynamic value formed by doubling a loaded 32-bit value.
- **Scaled-link base** means the retained fourfold scaling of that same loaded value.
- **Emission base** retains the meaning given above.

These are descriptive address roles, not object or ownership claims.

At the end of the repeated region, the represented access order is exactly:

| Order | Access |
|---:|---|
| 1 | Read 32 bits at fixed address 0xA9. |
| 2 | Read 32 bits at retained scaled-link base plus 0x74. |
| 3 | Write one arithmetic-derived byte at fixed address 0x3A. |
| 4 | Read 32 bits at doubled-link base plus 0x14. |
| 5 | Read 32 bits at emission base plus 4. |

This passage contains **three dynamic reads**, not four. The scaled-link-plus-0x74 read lies between the fixed 0xA9 read and the fixed 0x3A write. The other two dynamic reads follow the fixed write and observe memory at their respective access times.

The fixed byte write derives from retained arithmetic, not from the newly read 0xA9 value. The captured 0xA9 value instead contributes to later stores.

### Three separate reads at 0x67

After several closing dynamic stores, the low byte of the captured 0xA9 value is written to fixed address 0x67. Three subsequent reads from 0x67 are distinct events:

| Read | Ordering and consumer |
|---|---|
| First | Follows a 32-bit read at doubled-link base plus 0x44; supplies the byte written to fixed address 0x21. |
| Second | Follows intervening dynamic stores, a 32-bit read at emission base plus 0x40, and further dynamic stores; supplies a byte store at emission base plus 9. |
| Third | Follows a byte store at doubled-link base plus 9, a 32-bit store at emission base plus 0x44, and a 32-bit read at emission base plus 0x54; supplies another byte store at emission base plus 9. |

Intervening dynamic stores can alias 0x67, including through a wider overlapping write. None of the reads is unconditionally replaceable with the originally stored byte, another read’s result, or the low byte of the captured 0xA9 value.

### Remaining closing effects and transfer

Closing mutations also include:

- A byte store of 0x6C at emission base plus 8.
- An address-derived byte store using the unresolved signed right shift.
- A 32-bit read at emission base plus 0x40 whose captured value is later stored at emission base plus 0x10.
- Replacement of earlier byte stores by wider stores.
- A 16-bit store of 0x65 at twice a dynamically loaded 32-bit value.
- A 32-bit store of decimal 100 at a dynamic base plus 0x54.
- A final 32-bit store at twice another loaded value.

The terminal transfer receives these arguments, in order:

1. Constant 0x72.
2. A late 32-bit value loaded at offset 0x64.
3. The retained value from the closing doubled-link-base-plus-0x14 read.
4. A late 32-bit value loaded at offset 0x74.

The fourth argument does **not** come from the scaled-link-plus-0x74 read adjacent to the fixed 0xA9 read. That earlier captured value contributes to closing byte stores.

The final word store uses twice the second terminal argument as its destination and another late-loaded value as its contents. No completion status is established.

## Side effects

Effects include all reached indirect invocations and direct memory accesses.

Dependencies are not established to preserve globals, reachable memory, ownership, or termination behavior. A fixed-address read after the dependency phase therefore observes access-time state, not necessarily entry-state memory.

Direct mutation is nontransactional. No rollback, restoration, cleanup path, or explicit error return is represented. A fault or nonreturning dependency may prevent later operations while leaving earlier completed effects intact.

No synchronization or atomicity protocol is established. Static ordering must not be promoted into a hardware ordering guarantee. Conversely, repeated accesses must not be erased merely by reasoning about final ordinary-RAM contents.

## Dependencies

Only F-6eca39efbd3a has a resolved opaque identity in the supplied dependency information.

| Opaque reference | Role | Resolution |
|---|---|---|
| F-unresolved-entry | Initial indirect invocation derived from incoming execution state | documented_only |
| F-unresolved-sequence | Subsequent ordered indirect invocation roles | documented_only |
| F-unresolved-terminal | Closing four-argument transfer | documented_only |

These references identify unresolved roles, not confirmed distinct functions. The sequence reference does not imply a shared implementation, calling convention, result contract, or memory effect.

Dependency identities, implicit inputs, primary and secondary result definitions, ownership effects, and termination contracts remain unavailable. No recursive dependency on F-6eca39efbd3a is established.

## Acceptance examples

These are conditional static examples, not executed tests.

### Explicit input contribution

If the third input is 1 and execution reaches its consuming invocation, its left-shift-by-nine contribution is 512. For zero, the contribution is zero and the invocation still occurs. Inputs requiring unresolved signed-shift behavior remain **documented_only**.

### Cumulative shift width

Under 32-bit truncating semantics, an original value of 1 shifted left by eight and then twenty-three yields 0x80000000. An original value of 2 yields zero. Treating the transformation as unconditionally zero fails this conditional requirement.

### Numerical composite extraction

For the numerical 64-bit result 0x1122334455667788, the low component is 0x55667788 and the high component is 0x11223344. A truncating 32-bit left shift of the low component by eight yields 0x66778800. No physical byte layout follows from this example.

### Small direct base

Under the same truncating interpretation, an original retained value of 0x7F produces 508 after the specified shift, mask, and right shift. Doubling gives 1016. An offset-0x14 access targets address 1036 directly, not an unspecified allocation base plus 1036.

### Closing access trace

If all five accesses in the closing fixed-read passage are reached, an acceptable trace contains, in order: the 32-bit 0xA9 read, the scaled-link-plus-0x74 word read, the 0x3A byte write, the doubled-link-plus-0x14 word read, and the emission-plus-4 word read.

Moving the scaled-link read after the 0x3A write fails this ordering requirement. No additional dynamic read is implied by this passage.

### Changing fixed byte

If the first 0x67 read observes 0xAB and an intervening dynamic store changes that address to 0x34 before the second read, the fixed 0x21 write uses 0xAB while the second read’s dynamic destination receives 0x34. The third read is evaluated independently.

### Captured global base

If the read at 0x087FBBBC yields a particular base, subsequent repeated stores use that captured value even if an intervening store changes the global location.

### Overlap and interruption

A byte store at a base plus 0x15 changes one byte within a word region beginning at base plus 0x14. A later word’s numerical value depends on byte order and intervening effects.

If an early store completes and a later access faults, neither rollback nor a successful terminal transfer is required.

## Uncertainties

The following remain **documented_only**:

- Higher-level purpose and intended consumers.
- Complete calling convention and implicit register inputs.
- Dependency identities, effects, ownership behavior, and termination.
- Completeness of represented machine-level control flow.
- Byte order, alignment requirements, and valid mappings.
- Signed overflow, narrowing, and machine shift semantics.
- Behavior of the potentially out-of-range signed right shift.
- Alias relationships, device-memory behavior, and concurrent interference.
- Exact external observability of repeated accesses.
- Whether the terminal transfer returns.

Repeated offsets suggest record-like state, and reciprocal narrowed-address stores suggest relationship maintenance. These are inferred interpretations only; they do not establish an object model or justify removing apparent redundancy.

## Evidence

This contract uses the supplied static body as evidence of represented operations. Prior prose, comments, and reviewer assertions are not independent behavioral authority.

The body supports the stated input widths, indirect invocation structure, width-sensitive transformations, mixed-width stores, fixed-address interactions, and closing argument dependencies.

In particular, the closing passage establishes five ordered accesses containing exactly three dynamic reads: fixed 0xA9 word read; scaled-link-plus-0x74 word read; fixed 0x3A byte write; doubled-link-plus-0x14 word read; emission-plus-4 word read. Separate later accesses establish three distinct byte reads at 0x67.

The cumulative-shift example follows mathematically under the explicitly conditional 32-bit truncating interpretation.

No dependency bodies, validated platform semantics, recovered ownership contract, or runtime observations were supplied. No runtime tests have been performed.
