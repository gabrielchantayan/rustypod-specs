<!-- Trusted provenance: F-6a0c57f9ddd8; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6a0c57f9ddd8

## Purpose

F-6a0c57f9ddd8 performs dependency calls, computed memory accesses, value propagation, and explicit clears, then enters a loop with no represented exit.

No application-level purpose is established. Repeated offsets and scaling operations do not establish an allocator, object format, serialization protocol, or device interface.

This contract distinguishes:

- **Established static evidence:** operations and value relationships explicitly represented in the supplied material.
- **Inferred intent:** interpretations that are not behavioral guarantees.
- **documented_only:** unresolved behavior that must not be filled in by assumption.

All established behavior is conditional on the supplied representation accurately describing execution. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Width | Established use |
|---|---:|---|
| First input | 32 bits | Passed to the entry dependency and later stored as a complete 32-bit value. |
| Second input | 32 bits | No explicit consumption appears in the represented body. |
| Third input | 8 bits | Written to a computed byte destination that is explicitly overwritten later. |

The inputs’ application-level meanings are unknown. Absence of explicit use of the second input does not resolve hidden calling-convention effects.

### Implicit inputs

Execution also consumes:

- Incoming machine state used to select the entry dependency.
- An incoming register-derived address basis.
- Incoming 32-bit stack words at represented offsets 0xe0 and 0x1a0.
- A secondary result-register value with unresolved origin.
- Existing memory at computed addresses and low absolute addresses.
- A global associated with address 0x3c.
- Dependency results and memory changes made by dependencies.

Stack offsets describe the supplied frame representation, not a verified external ABI.

### Outputs and execution requirements

No normal return, return value, completion status, or explicit error interface is represented. If dependencies return and accesses complete, execution reaches the terminal loop.

Progress requires callable targets and accessible memory at every address used. The body establishes no bounds, null, alignment, or permission checks. Faults, dependency failures, and nonreturning dependencies have no represented recovery path. Earlier writes are not rolled back.

### Widths and arithmetic

Explicit byte accesses use eight bits. Selector bytes are unsigned and zero-extended. Explicit word reads and stores described here use 32 bits.

The global associated with 0x3c is different: conversion establishes a **consumed 32-bit value**, but its declaration is unavailable. Its underlying storage and access widths are documented_only.

Several dependency results are represented as 64 bits, with their low and high 32-bit halves consumed separately. Right shifts of unsigned quantities are logical. Byte stores retain the low eight bits.

Signed-looking intermediates and left shifts do not establish portable overflow semantics. Consequences requiring truncation of arithmetic intermediates are conditional on 32-bit modular arithmetic. Address wrapping, alignment requirements, and byte order remain unresolved.

## Behavior

### Initial propagation and overlapping byte destinations

The entry dependency receives the first input. Further calls precede the first explicit store.

An early 32-bit result establishes a fourfold address basis. The routine stores the first input at that basis plus 0x14 as a 32-bit word.

A later result establishes another fourfold basis. The next explicit byte stores occur in this order:

1. At the later fourfold basis plus 0x11, store the low byte of eight times the early result.
2. At eight times the early result plus 0x0d, store the third input.

After intervening dependency calls, two further byte stores occur in this order:

1. At the later result masked to 30 bits, logically shifted right by 20, then increased by 0x11, store the low byte of eight times the early result.
2. At the original third-input destination, store the low byte of the early fourfold value masked to 31 bits and logically shifted right by three.

The last operation is an explicit overwrite of the original computed third-input destination. It is **not necessarily the next explicit write to that address**: the preceding masked-result destination can coincide with it.

For example, an early result of 2 and later result of 0x00c00000 make both destinations 0x1d. The explicit byte sequence at 0x1d is then the third input, 0x10, and 1. No dependency call occurs between the last two stores.

Intervening dependencies may also observe or modify the third-input byte before these stores. Consequently, neither its lack of observability nor its uninterrupted persistence until the extraction-derived overwrite is established.

### Scaled fields and absolute address 1

Four successive stages use 16-, 32-, 64-, and 128-fold scalings of the early result.

Each stage initially writes the scaled value’s low byte at the incoming register-derived basis plus one, then writes a 32-bit dependency result shifted left by two at the scaled value plus 0x34.

After more calls, the stage writes a byte again, followed by a replacement word at the same scaled-value-plus-0x34 destination. This replacement word is the high 32-bit half of a 64-bit result. The low half shifted left by two is passed onward.

The replacement byte destination is the incoming basis plus one for the first three stages. At the 128-fold stage it is **absolute address 1**. Equality of these two address forms is not established.

One intervening argument extracts bits 26–27 of the early result, giving a value from zero through three.

### Link-like propagation and conditional selection

A subsequent result determines a word destination at sixteen times that result plus 0x14. The earlier later-result-derived fourfold value is stored there. After dependency calls, zero is explicitly stored at the same destination.

Another result supplies a new fourfold basis. The routine stores:

1. That basis at its own +0x24 location.
2. The preceding result shifted left by five at the basis’s +0x14 location.

After calls, the same two store forms recur using a basis obtained by masking the new result to 30 bits and shifting right by 20.

The sole represented conditional examines the low 30 bits of a 64-bit dependency result. If any are nonzero, a retained fourfold quantity is replaced with a shifted intermediate previously set to zero. Otherwise, the quantity remains unchanged.

The selected quantity later supplies a logical-right-shift-by-five argument. The 64-bit result’s high half is passed separately. Neither that high half nor bits 30–31 of the low half affect the condition.

### Selector-mediated writes

Many later byte stores first read an unsigned selector byte at a computed basis plus one, then write at absolute address equal to that selector plus 0x11. These destinations range from 0x11 through 0x110.

Repeated occurrences reread their selector unless a capture is explicitly described. Dependency calls can change the destination selected by a later occurrence. Repeated zero writes remain distinct memory accesses.

This pattern does not describe every byte store. Direct destinations, including the initial stores and the low-address stores below, remain separate cases.

### Ordered record captures and first additional direct store

The earlier extraction, masked to 11 bits and shifted left by 16, establishes a record basis. Three 32-bit reads occur in order:

1. Record basis +8.
2. Record basis +16.
3. Record basis +0.

The first capture supplies a low-byte selector-mediated store and, after calls, another such store using the capture shifted right by 22.

The second capture is logically shifted right by five before further scaling. The third capture multiplied by 0x400 establishes the selector-source basis for these record-derived stores.

A later dependency supplies a byte. The routine writes that byte shifted left by two, truncated to eight bits, **directly** at an address from 0x03 through 0x22. The destination is three plus a retained unsigned quantity shifted right by 27. No selector read chooses this destination.

Under 32-bit modular arithmetic, the five-bit destination offset extracts bits 2–6 of an earlier dependency result used in the intervening scaling.

Immediately after the direct write, the routine rereads the record-derived selector source and performs a selector-mediated store of that same five-bit quantity. The direct store can therefore affect this selector read if the addresses alias. Later selector-mediated clears use a source at twice the five-bit quantity plus one.

### Stack captures and independent absolute-address reads

The incoming word at stack offset 0xe0 is captured before another selector-mediated zero store and a sequence of dependency calls.

After those calls, the routine reads and retains the unsigned byte at absolute address 1. At this retained selector plus 0x11, it stores the captured stack word logically shifted right by 27. The written byte is from zero through 31.

Another call sequence follows. The routine independently rereads absolute address 1, then writes the low byte of the word at stack offset 0x1a0 to this fresh selector plus 0x11.

The second stack word is consumed at the later store, not captured alongside the first. Relative order of the two operand reads within that later store expression is not established; no intervening dependency call is represented.

The first selector remains retained. A subsequent dependency receives, in order:

- The first selector.
- Twice the first selector.
- The first selector again.
- Four times the first selector.

The respective ranges are 0–255, 0–510, 0–255, and 0–1020.

Two later bases are distinct:

- An earlier stack-independent scaled quantity, masked to 22 bits and multiplied by 0x20, supplies a selector source at basis plus one.
- Thirty-two times the first captured selector supplies a separate basis, from zero through 0x1fe0.

The former source is reread for repeated selector-mediated clears. A byte later captured from it is retained, cleared at its selected destination, and used in word stores involving the latter basis. It is not established as equal to either absolute-address-1 capture.

### Further propagation and ordered clears and reads

Result-derived word stores propagate retained values through +0x14 locations.

One stage stores a fourfold result at the corresponding sixteenfold-result basis plus 0x14, then reads the word at the fourfold-result basis plus 0x14. After calls, this capture shifted right by 22 and left by two supplies another word store.

Later, the previously captured selector byte multiplied by 0x200000 supplies a basis. The following order is established:

1. Clear the 32-bit word at that basis plus 0x24.
2. Read the word at that basis plus 0x74, retaining it as an address.
3. Pass the retained address and another scaled quantity to a dependency.
4. Execute intervening calls, including a call consuming a result shifted right by six.
5. Clear the word at the retained address plus 0x24.
6. Read the word at the retained address plus 0x74 and pass that fresh value to a dependency.

Changing the first +0x74 source during calls does not redirect the second clear or read: they use the retained address. The second +0x74 access is a separate read after the second clear. Equality of the read values and preservation of either memory region are not established.

Additional propagation writes a retained scaled quantity to +0x14 destinations selected first by a 64-bit result’s high half and later by another dependency result.

### Stack-address calls and split results

The word at represented stack offset 0x60 is explicitly initialized with the earlier extraction. Its address is later passed to unresolved dependencies:

- Once with two zero arguments.
- Once with two equal scaled arguments.

The supplied material establishes no permitted access extent, preservation requirement, ownership transfer, or right to retain that stack address.

F-de87e5a99b91 receives three equal arguments. Each is obtained from a 30-bit-masked result shifted right by 26, left by ten, and right by seven. The value is a multiple of eight from zero through 120.

Other dependencies consume both halves of 64-bit results. One low half is stored at a computed +0x74 destination and later at a separate dependency-result-derived +0x74 destination. The corresponding high half shifted left by three supplies separate arguments.

### Global conversion and two later word captures

A global associated with address 0x3c is converted to a retained 32-bit value. That capture is written twice to the same computed 32-bit destination, with calls between the writes.

The destination basis is four times an earlier retained value logically shifted right by seven. The second write reuses the global capture; it does not reread the global.

Two distinct word captures follow after additional calls.

**First later capture:** a dependency result supplies fourfold and sixteenfold bases. The routine stores the fourfold value at the sixteenfold basis plus 0x14, then reads the word at the fourfold basis plus 0x14. Calls follow, after which the original sixteenfold-basis store is explicitly repeated.

**Second later capture:** a subsequent result supplies new fourfold and sixteenfold bases. The routine again stores the fourfold value at the sixteenfold basis plus 0x14, then reads the word at the fourfold basis plus 0x14. After calls, this second capture shifted right by eight is written back to its captured fourfold-basis-plus-0x14 location.

Neither capture is established as equal to the global conversion or to the other capture. Each read follows its associated store, so aliasing can affect the captured value.

The first later capture independently supplies:

- Arguments obtained by logical right shift by 16.
- A basis equal to eight times the capture logically shifted right by eight.
- Later arguments containing that basis twice.
- Quantities obtained through shifts by 23 and 24.
- The final direct byte destination described below.

These uses retain the capture rather than rereading its source.

### Remaining propagation and final direct store

Further stages propagate fourfold quantities, self-bases, and extraction-derived values through word destinations ending in +0x14.

An unresolved secondary result-register value supplies a word equal to that value multiplied by 0x1000000. Its destination is the original secondary value multiplied by 0x4000000, plus 0x14. The stored product is subsequently propagated to another result-derived +0x14 destination.

After additional calls and selector-mediated writes, another dependency result supplies a fourfold value whose low byte is written **directly to 0x1c or 0x1d**.

The destination is 0x1c plus the top bit of the first later capture. A selector-mediated clear follows without an intervening represented call. Its selector is read after the direct write; aliasing can therefore affect the selected destination.

Repeated shifts by 8, 16, and 24 do not establish a serialization format.

### Terminal loop

Before the loop, a result is masked to 30 bits and shifted right by 25, producing zero through 31. One dependency receives twice this value. Another supplies the initial first loop argument.

Each iteration:

- Calls a dependency with the retained first argument and a retained quantity logically shifted right by eight.
- Executes further dependencies.
- Rereads a selector and writes zero at selector plus 0x11.
- Executes further dependencies producing a new 32-bit result.

The new result shifted left by two becomes the next first argument. The result shifted left by 26 becomes the quantity subsequently shifted right by eight.

Under 32-bit modular arithmetic, this latter argument depends only on the result’s low six bits and is a multiple of 0x40000. On initial entry, it is zero.

The selector-source basis remains fixed in the represented loop, but its byte is reread each iteration. No exit is represented.

## Side effects

Direct effects include byte and 32-bit reads and writes, stack-word initialization, and consumption of the converted global value whose underlying access width is unknown.

Ordering is significant. Earlier stores can affect later reads through aliasing, including reads without intervening calls. Dependencies can observe or change memory between explicit accesses. Retained captures remain distinct from subsequent source contents.

No allocation, release, reference-count change, ownership transfer, rollback, synchronization, atomicity, thread-safety, or reentrancy guarantee is established. Unknown dependencies must not be assumed to preserve globals, stack-address contents, or other shared memory.

## Dependencies

### F-de87e5a99b91

Receives three equal arguments, each a multiple of eight from zero through 120. No return value is explicitly consumed from this invocation.

Its memory effects, ownership behavior, errors, and termination are documented_only.

### Unresolved dependencies

Other dependency identities remain documented_only; no additional opaque IDs are assigned.

Calls have zero through four explicit arguments. Results are consumed at byte, 32-bit, and 64-bit widths. Represented signatures do not establish the actual ABI.

Normal return, error signaling, memory preservation, allocation, release, and ownership behavior remain unknown.

## Acceptance examples

These examples are conditional static consequences, not observed executions. They require execution to reach the relevant operations and arithmetic and memory accesses to be valid.

1. **Potential intervening overwrite.** With early result 2, later result 0x00c00000, and third input 0xa5, the original third-input destination and the subsequent masked-result destination are both 0x1d. Explicit stores there occur as 0xa5, then 0x10, then 1. Dependencies intervene before 0x10, but not between 0x10 and 1.

2. **Nonaliasing alternative.** With early result 2 and later result zero, the original third-input destination is 0x1d and the subsequent masked-result destination is 0x11. The extraction-derived store still writes 1 at 0x1d. Dependency effects remain unconstrained.

3. **Byte truncation.** An eightfold value of 0x100 supplies byte zero.

4. **Masked condition.** A low result half of 0x40000000 retains the selected quantity; a low half of 1 replaces it with zero, regardless of the high half.

5. **Unsigned selector.** Selector 0xff chooses destination 0x110.

6. **First additional direct store.** A five-bit offset of 5 and dependency-supplied byte 0x43 produce byte 0x0c directly at 0x08. No selector read chooses that destination.

7. **Independent absolute selectors.** With first stack capture 0xf8000000, first selector 4, second selector 9, and later stack word 0x123456a5, the stores write 0x1f at 0x15 and 0xa5 at 0x1a. The subsequent four-argument call receives 4, 8, 4, and 16.

8. **Capture timing.** Changing stack offset 0xe0 after capture does not change its retained extraction. Changing offset 0x1a0 before consumption can change the later byte.

9. **Retained address.** If the first ordered +0x74 read captures 0x2000, changes to that read’s source do not redirect the later clear at 0x2024 or read at 0x2074.

10. **Distinct later captures.** If the global conversion gives 0x12345678, the first later capture gives 0x89abcdef, and the second gives 0x10203040, both global-derived writes use 0x12345678. The second capture’s shifted write uses 0x00102030; the first capture’s right-shift-by-16 arguments use 0x89ab.

11. **Final direct destination.** First later capture 0x80000000 selects 0x1d; 0x7fffffff selects 0x1c. A supplying result of 0x43 produces byte 0x0c.

12. **Identified dependency.** An extracted four-bit value of 3 makes F-de87e5a99b91 receive 24 three times.

13. **Loop arithmetic.** Under 32-bit modular arithmetic, result 1 supplies next arguments 4 and 0x40000; result 0x40 supplies 0x100 and zero.

## Uncertainties

The following remain documented_only:

- Accuracy of represented operations, operands, and control flow.
- Actual ABI, hidden inputs, frame interpretation, and secondary result-register origin.
- Overflow semantics, address wrapping, alignment, byte order, volatility, and actual alias relationships.
- Storage and access width of the global associated with 0x3c.
- Validity and meaning of low absolute addresses.
- Unresolved dependency identities, effects, ownership, errors, and termination.
- Whether original execution genuinely contains the represented terminal loop.
- Application-level meaning of recurring offsets and scaled values.

Encoded-reference processing is possible inferred intent, not an established purpose.

## Evidence

The contract follows the supplied operation ordering, access widths, and retained-value relationships. The prior draft and feedback are not independent evidence.

In particular, the initial byte-store sequence establishes two separately computed destinations before the extraction-derived overwrite. Substitution of early result 2 and later result 0x00c00000 makes both relevant destinations 0x1d, establishing the explicit intervening aliasing write.

Other established distinctions include direct versus selector-mediated destinations, retained versus fresh selector reads, ordered +0x24 clears and +0x74 reads, and the global conversion versus two later independent word captures.

Supplied recovery annotations report invalid instruction data, removed unreachable regions, and overlapping global symbols. These annotations identify uncertainty; they do not establish intended behavior.

No runtime execution, tests, external inspection, or implementation verification has been performed.
