<!-- Trusted provenance: F-a2d5e30cae66; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a2d5e30cae66

## Purpose

F-a2d5e30cae66 performs an ordered sequence of dependency invocations, byte accesses, 32-bit word accesses, and state publications, followed by an unconditional loop.

Its application-level purpose is **documented_only**. The supplied representation does not establish that the routine allocates memory, initializes a device, serializes data, or maintains any particular data structure. Repeated offsets and scaled addresses suggest structured state, but do not establish field meanings.

This contract describes the supplied static representation conditionally: execution must reach each described operation, and preceding dependencies and accesses must complete normally. Warnings about invalid instruction data, omitted unreachable regions, and overlapping global symbols limit correspondence with an executable program.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Position | Displayed width and interpretation | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use in the displayed body |
| Second | 32-bit uninterpreted value | No explicit use in the displayed body |
| Third | Unsigned 32-bit value | Address derivation and initialization of a stack slot later exposed to dependencies |
| Fourth | Signed 32-bit value | Conditional replacement of an auxiliary value after a left shift of ten bits |

The lack of explicit uses for the first two inputs does not prove that they are irrelevant to the actual calling convention or unresolved dependency behavior.

### Additional consumed state

The displayed body also depends on:

- An incoming 32-bit address-like value, called the **entry base** below.
- An incoming signed 32-bit value, called the **entry payload**, used after a left shift of one bit.
- An incoming unsigned 32-bit auxiliary value.
- An incoming control-flow value used to derive the first indirect call target.
- Two additional 32-bit stack-resident values.
- A secondary output from an unresolved dependency, used independently of its primary result.

Initialization and delivery of this additional state are **documented_only**. The displayed four-argument signature is not sufficient to establish a standalone invocation interface.

### Outputs and termination

There is no displayed result value and no visible normal return.

If execution reaches the terminal loop and all subsequent calls and accesses continue normally, the routine continues indefinitely. Unknown dependencies may instead fail, never return, or transfer control elsewhere.

Outputs are memory mutations, dependency invocations, and dependency-produced effects. No explicit success indicator, error code, or recovery result is shown.

### Width and arithmetic conventions

Explicit memory operations distinguish 8-bit bytes and 32-bit words. Some dependency results are treated as 64-bit values with separately consumed low and high 32-bit halves.

Selector-byte loads are unsigned, ranging from 0 to 255. Byte stores retain the low eight bits of the supplied value. Unsigned right shifts are logical.

The conversion of the overlapping global associated with address 0x3C establishes an unsigned 32-bit captured value, **not** the width of the underlying global access. Its declaration and access width are absent.

Address calculations use displayed 32-bit operands, not unbounded integers. Unsigned arithmetic has 32-bit truncation. Conclusions involving signed overflow or signed left shifts remain conditional on an appropriate machine-bitvector interpretation; the representation alone does not establish their executable semantics.

## Behavior

### Entry mutations and initial calls

The first explicit memory effects are ordered:

1. A 32-bit store of the entry base at entry base plus 0x24.
2. A 32-bit store of the entry payload shifted left by one bit at entry base plus 0x14.

Both precede the first displayed dependency invocation.

The routine derives a **reduced base** by logically shifting the entry base right by 22 bits. Its range is 0 through 1023.

An unresolved dependency sequence follows. The first invocation visibly receives the incoming auxiliary value shifted right by five bits. A later invocation receives a dependency result shifted left by two bits. Calls without displayed arguments do not establish argument-free machine interfaces.

After that sequence, the routine stores the reduced base at reduced base plus 0x24, then the shifted entry payload at reduced base plus 0x14. These are low-address accesses derived from the reduced base, not accesses relative to the original entry base.

### Conditional auxiliary selection and selector stores

A subsequent dependency produces a value treated as 64 bits. The routine tests its low 30 bits:

- A nonzero test selects the fourth explicit argument shifted left by ten bits as the auxiliary value.
- A zero test retains the incoming auxiliary value.

Neither outcome bypasses the following selector-based store.

The third argument multiplied by 0x200000 supplies a selector-read basis. The unsigned byte at that basis plus one selects a destination by adding 0x11. The routine stores the low byte of the reduced base there.

Later visible arguments include the high 32 bits of the 64-bit result, another dependency result paired with the selected auxiliary value shifted right by five bits, and another result shifted left by two bits.

Subsequent stores through this selector-read basis write zero. Each displayed selector expression performs a separate byte read. Intervening dependencies may change the selector, so neither the destination nor its contents may be assumed stable.

### Third-argument-derived word reads

The routine copies the third argument into a 32-bit stack slot. Later invocations receive that slot’s address.

A separate word-read base is the third argument’s low 11 bits shifted left by 16 bits. The displayed reads from this base occur in this order:

- A 32-bit word at offset 0x08.
- A 32-bit word at offset 0x10.
- A 32-bit word at offset zero.

The word at offset zero, multiplied by 1024, supplies another selector-read basis.

The word from offset 0x08 supplies two byte-store values at different points: its low byte, then the low byte of its logical right shift by 22 bits. Dependencies intervene, and the selector is reread.

An earlier dependency result supplies a five-bit extraction. Under truncating 32-bit shift semantics, this is bits 2 through 6 of that result. It participates in a direct byte-store address plus three, a selector-mediated byte value, and a doubled selector-read basis. The direct store writes a dependency-produced byte shifted left by two bits, truncated to eight bits.

The word from offset 0x10 is logically shifted right by five bits and then subjected to further left shifts. Derived values become repeated call arguments and later address components. No bounds checks are shown.

### Early stack capture and later absolute-byte selectors

The first additional stack-resident value is **captured before** the dependency sequence leading to the first absolute-address-0x01 selector read.

The ordering matters:

- The 32-bit stack-resident value is saved.
- A zero byte is written through the then-current five-bit-derived selector basis.
- A four-argument dependency invocation and further dependencies intervene.
- The unsigned selector byte at absolute address 0x01 is read.
- The saved value, interpreted as unsigned and shifted right by 27 bits, supplies the byte written at selector plus 0x11.

That stored value ranges from 0 through 31. It is derived from the earlier capture, not a fresh evaluation of the stack-resident source at the store. A dependency’s modification of the original stack storage does not, by itself, change this saved-value use in the displayed trace.

Further dependencies intervene before the second store. That store separately reads the selector at absolute address 0x01 and uses the low byte of the **other** additional stack-resident value, evaluated at this later point. No matching early capture of that second source is shown.

The first selector observation is also retained. A later dependency visibly receives it in unshifted, doubled, repeated-unshifted, and quadrupled forms. That use is independent of the second selector read.

### Scaled word stores and clearing

The next region mixes dependency calls with 32-bit stores whose address forms include:

- A dependency result multiplied by four, plus 0x14.
- A dependency result multiplied by sixteen, plus 0x14.
- A derived base plus a dependency-result index multiplied by four.

Stored values include captured selectors, scaled bases, earlier results, and extracted fields. A shared offset does not establish a shared record type: the bases and scale factors differ.

A later clearing sequence uses a retained byte selector multiplied by 0x200000 as its base:

- Zero is stored as a 32-bit word at offset 0x24.
- A 32-bit word is read at offset 0x74.
- Dependencies intervene.
- Zero is stored at offset 0x24 from the loaded word interpreted as an address.
- A word at offset 0x74 from that loaded address supplies a later call argument.

These clears are distinct effects at different points. No rollback is shown if an intervening call or access fails.

Another dependency result is treated as 64 bits. Its high half selects a scaled word-store destination, while its low half becomes a later call argument.

### Byte updates and stack-address exposure

Subsequent regions alternate scaled word stores, dependency calls, and selector-based byte writes. Byte values include:

- A result shifted left by two bits, truncated to eight bits.
- A result masked to 30 bits, shifted right by 20 bits, and truncated to eight bits.
- Zero.

The initialized stack slot’s address is passed to dependencies more than once. One visible invocation receives two zero-valued arguments followed by that address; another receives two equal scaled values followed by the address.

The representation does not establish whether those dependencies read or modify the slot, access adjacent storage, or retain the address. The slot must not be assumed still to contain the third argument merely because that was its explicit initialization.

### F-de87e5a99b91 and subsequent publication

Following another selector-mediated zero byte store, F-de87e5a99b91 is invoked with three equal visible 32-bit arguments.

Each argument is an earlier four-bit extraction multiplied by eight. Its possible values are 0, 8, 16, through 120. No direct use of a return value is shown for this invocation.

Later calls produce another 64-bit value. Its low half is stored as a 32-bit word at offset 0x74 from a retained derived base. After intervening dependencies, that same low-half value is stored at offset 0x74 from a different base derived from another result.

The high half, shifted left by three bits, is passed twice to an intervening invocation alongside two copies of the low half.

### Converted-global capture and repeated stores

The routine evaluates an overlapping global associated with absolute address 0x3C and converts its value to unsigned 32 bits.

The established event is a **32-bit value capture**. The supplied material does not establish a 32-bit memory load at 0x3C, the global’s declared type, its storage extent, or the underlying access width.

The captured value is then:

- Stored by an explicit 32-bit write at a destination derived from a previously retained low-half result shifted right by seven bits, multiplied by four, plus 0x14.
- Passed to a dependency.
- Stored again by an explicit 32-bit write to the same computed destination after further dependencies.

No second evaluation of the overlapping global is shown between these stores. A change to that global between the two writes therefore does not trigger a refreshed source value in the displayed trace.

### Remaining pre-loop updates

The remaining region includes repeated word writes at scaled destinations plus 0x14, explicit word reads whose shifted values are reused later, selector-mediated byte stores, and zero byte stores.

Several stores reuse captured values and retained destinations after dependencies. These must remain distinct observable events rather than being collapsed into final-memory-state equivalence.

One word store uses a secondary dependency output: under the displayed arithmetic, that output multiplied by 0x4000000 plus 0x14 selects the destination, and the output multiplied by 0x1000000 supplies the stored value.

A later direct byte store uses a retained derived address plus 0x1C. Its value is the low byte of a newly returned result shifted left by two bits. Selector-mediated zero stores follow.

### Terminal loop

Immediately before the loop, a dependency result is masked to 30 bits and shifted right by 25 bits, yielding a state value from 0 through 31. A call receives twice that value; another supplies the initial result carried into the loop.

Each iteration performs unresolved calls, a selector-mediated zero byte store, further calls, and updates of the carried result and shift-derived state.

The first iteration’s right-shifted state argument is zero because its initial state is at most 31 and is shifted right by eight bits.

For later iterations, the state is formed by shifting a newly returned result left by 26 bits. Under truncating 32-bit semantics, the next iteration’s logical right shift by eight yields that result’s low six bits shifted left by 18 bits.

There is no displayed exit. Each iteration rereads its selector byte; the destination may change even though the retained selector-read basis is unchanged.

## Side effects

Established explicit effects include:

- Ordered 8-bit and 32-bit memory writes.
- Explicit byte and word reads at computed and absolute addresses.
- Evaluation of the overlapping global associated with 0x3C, with an established unsigned 32-bit captured result but an unknown underlying access width.
- An early capture of one additional stack-resident source and later evaluation of another.
- Exposure of an initialized stack slot’s address.
- Dependency invocations and conditional indefinite continuation.

An unsigned selector plus 0x11 selects addresses from 0x11 through 0x110 inclusive. Selector zero is not treated as an error or null sentinel.

No allocation, release, ownership transfer, locking, atomicity, or memory-barrier semantics are established. Dependencies may have such effects; their absence from the explicit operations is not a preservation guarantee.

The routine shows no validation, transaction boundary, or recovery path for invalid addresses or dependency failures.

## Dependencies

### F-de87e5a99b91

Caller-side evidence establishes one pre-loop invocation with three equal visible 32-bit arguments, ranging from 0 through 120 in steps of eight. No direct return-value consumption is shown.

Its purpose, termination, errors, global effects, and ownership behavior are **documented_only**.

### Unresolved dependencies

Other dependency identities are **documented_only**. Computed call targets must not be merged solely because their invocation patterns look similar.

Results are consumed as 32-bit values, 64-bit pairs, and an independent secondary output. Displayed argument lists are not complete calling-convention evidence.

No unresolved dependency is assumed to preserve globals, selector bytes, pointed-to storage, stack-resident sources, or ownership; nor is it assumed to return normally.

## Acceptance examples

These examples are conditional static checks, not executed tests.

1. **Entry order.** With entry base 0x1000 and payload 7, the first explicit stores place 0x1000 at 0x1024, then 14 at 0x1014, before any dependency invocation.

2. **Reduced base.** Entry base 0x00400000 yields reduced base one. The later corresponding stores target 0x25 and 0x15, not offsets from 0x00400000.

3. **Conditional selection.** A tested result with only low-half bit 30 set does not replace the auxiliary value. Low-half bit zero set does replace it. High-half bits alone do not affect this test.

4. **Selector reread.** Selector values 2 and later 9 produce destinations 0x13 and 0x1A. Reusing the earlier selector after a displayed reread would not preserve the trace.

5. **Early stack snapshot.** If the first additional stack source is 0xF8000000 when captured, the later first absolute-selector store uses byte 31. If an intervening dependency changes that source storage to zero, the displayed store still uses the saved value. The second stack source is evaluated later for the second store; it is not covered by this snapshot.

6. **Converted-global snapshot.** If evaluation and conversion of the overlapping global associated with 0x3C yield 0x12345678, both ensuing 32-bit snapshot stores use 0x12345678 despite an intervening global change. This example does not require or establish a 32-bit source access at 0x3C.

7. **Byte truncation.** A byte-store value obtained from 0x7F shifted left by two stores 0xFC, not the wider 0x1FC.

8. **Terminal behavior.** If all subsequent operations complete normally indefinitely, reaching the loop produces no normal return. Its first right-shifted state argument is zero.

## Uncertainties

The following remain **documented_only**:

- Application purpose and completeness of the displayed interface.
- Initialization of additional incoming state.
- Signed overflow and signed-shift machine semantics.
- Address validity, alignment requirements, permissions, and low-address mappings.
- The declaration, storage extent, and access width of the overlapping global associated with 0x3C.
- Unresolved dependency identities, errors, nonlocal transfers, ownership effects, and mutations.
- Lifetime obligations created by stack-address exposure.
- Correspondence between all displayed operations and reachable executable instructions.

Successful continuation requires valid reached targets and accesses. The routine shows no checks enforcing those prerequisites.

## Evidence

**Established static evidence:** The supplied representation shows explicit byte and word operations, masks, shifts, result splitting, ordered stores, an early stack-source capture before intervening dependencies, later evaluation of the other stack source, stack-address exposure, conversion of an overlapping global to unsigned 32 bits, repeated use of that converted capture, and an unconditional terminal loop.

**Inferred intent:** Repeated offsets and scaled addresses suggest structured or encoded state. No application-level interpretation is established.

**Evidence limitations:** Invalid-instruction, omitted-region, and overlapping-global warnings are present. Dependency implementations and independent calling-convention evidence are absent. A converted value’s width does not establish its source access width.

**Verification status:** Static examination of the supplied material only. No runtime tests, executable traces, or observed acceptance results are available.
