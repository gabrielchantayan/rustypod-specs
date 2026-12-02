<!-- Trusted provenance: F-574cf615fdeb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-574cf615fdeb

## Purpose

F-574cf615fdeb specifies an ordered interaction with implicit execution state, indirect dependencies, and memory. Its observable behavior includes dependency invocations, calculated-address accesses, retained-value relationships, an intermediate global assignment, and terminal control transfer.

The supplied representation does not establish an application-level purpose. Buffer initialization, record manipulation, device control, and reset behavior are not established interpretations.

This contract distinguishes:

- **Established static evidence:** represented access widths, ordering, argument positions, and value identity.
- **Inferred intent:** possible explanations that impose no acceptance requirements.
- **documented_only:** behavior unresolved by the available evidence.

Every obligation concerning a later event is conditional on execution reaching that event. No runtime execution or runtime tests have been performed.

## Interface

### Inputs and implicit observations

No explicit parameters are represented. Three implicit entry observations affect the specified behavior:

| Entry observation | Represented width | Role |
|---|---:|---|
| Control-link state | 32 bits | Basis of the first indirect target |
| Entry byte | 8 bits | Payload of five byte writes |
| Entry word | Signed 32 bits | Basis of two destinations, associated arguments, and the three-bit payload |

This is not a complete calling convention. Dependencies may consume additional implicit state.

Dependency activity supplies ordinary 32-bit results, an explicitly unsigned 32-bit result, a 64-bit result, and auxiliary observations. The auxiliary dataflow distinguishes:

- **Shared pointer:** one represented pointer observation reused for a 256-scaled byte destination, the second halfword source, and the later pointer-directed word destination.
- **Retained auxiliary word:** a separately represented signed 32-bit observation retained for a 2048-scaled byte destination and four later paired interactions.
- **Seven other auxiliary observations:** separately represented 32-bit values each forwarded as a sole explicit argument.

The shared pointer’s two calculated integer addresses use its represented conversion to a signed 32-bit integer. Its later word destination uses the pointer itself. The representation does not introduce replacement observations at those later uses.

“Auxiliary” describes a distinct evidence channel; it does not establish a register assignment, ABI, or complete dependency signature. The retained auxiliary word is not interchangeable with the shared pointer, even if their numeric representations happen to agree.

### Outputs and layout

No ordinary return value, recoverable status, or caller-supplied output object is established.

If all direct accesses are reached, the inventory is:

| Effect | Count | Width |
|---|---:|---:|
| Byte write | 41 | 8 bits |
| Halfword read | 2 | 16 bits |
| Pointer-directed word write | 1 | 32 bits |
| Distinguished-global assignment | 1 | Destination width unresolved |

The global receives an eight-bit value. Its declared type, assignment conversion, and physical store width remain **documented_only**.

Calculated addresses identify individual access locations, not an established aggregate. No contiguous output region, allocation extent, field layout, or string encoding is established. Locations may alias.

### Arithmetic and progress preconditions

Bit numbering starts at zero at the least significant bit. Byte payloads retain eight bits.

Scaling the explicitly unsigned 32-bit result retains only the low 32 bits. Other scaling generally operates on represented signed 32-bit quantities. Native signed overflow, negative left operands, pointer-to-integer conversion, and integer-to-address conversion remain **documented_only**.

The **32-bit truncation model** used below is conditional: each scaling, multiplication, and address addition retains the low 32 bits. It supports examples and algebraic deductions, not an unconditional claim about native signed execution.

A represented right shift by 32 of a 32-bit operand remains unresolved even under that model.

Progress requires compatible execution state, executable indirect targets, returning dependencies where continuation is needed, and memory permitting each reached access at its stated width. No explicit bounds checks, null suppression, alignment repair, or fault recovery are established.

## Behavior

### Ordering and dependency boundaries

Access obligations concern ordered events, not just terminal memory contents. Aliased writes remain separate events.

Dependency activity precedes the first byte write, separates many memory milestones, and continues after the final byte write. An unused result does not make an invocation effect-free. An invocation with no represented explicit arguments may still consume implicit state and have dependency-defined effects.

The first indirect target derives from entry control-link state with displacement 4094. Subsequent targets derive from separately embedded execution-location operands with the same displacement. Matching argument shapes do not establish matching dependency identities.

The groupings below describe memory milestones and associated value relationships. They do not authorize omission, merging, or reordering of intervening dependency activity.

### Payload provenance

| Payload family | Byte-write count | Required payload |
|---|---:|---|
| Entry byte | 5 | Eight-bit entry observation |
| Address byte | 1 | Low eight bits of that event’s calculated destination |
| Retained byte | 13 | Low eight bits of eight times the retained unsigned result |
| Extracted byte | 1 | Bits 19–26 of that same unsigned result |
| Three-bit payload | 21 | Highest three bits of the high byte of the entry word’s 32,768-scaled intermediate |

The retained byte is a retained value, not a later read from a prior destination. Modifying an earlier destination alone does not change subsequent retained-byte payloads.

The extracted byte uses a different portion of the retained unsigned result. Bits 27 and 28 are discarded by the final eight-bit conversion. The extracted byte cannot generally be reconstructed from the retained byte.

The three-bit payload lies in 0–7. Under the truncation model, it equals entry-word bits 14–16, with bit 14 becoming its least significant bit. All 21 writes use that same reduced value. Later retention of the reduced value does not require another reduction.

These are represented value relationships. Native mechanisms preserving these values across dependency activity remain **documented_only**.

### Entry-byte and address-byte region

The first five byte writes carry the entry byte. Each destination is eight times a separately obtained ordinary result. Each write precedes an associated interaction receiving two equal arguments, each 16,384 times that same result.

The next byte write carries the low eight bits of its own destination. Its destination is eight times a fresh ordinary result. Its associated interaction receives three arguments: two equal values each 16,384 times that result, followed by the destination.

No represented special case suppresses writes when destinations alias or calculate to zero.

### Retained-byte region and global milestone

The first retained-byte destination is 16 times the retained unsigned result. Its associated interaction receives two equal arguments, each 32,768 times that result. These calculations have unsigned 32-bit semantics.

Six further retained-byte writes precede the global assignment:

| Ordered milestone | Destination basis | Associated arguments |
|---|---|---|
| Entry-word destination | Entry word scaled by 65,536 | Equal pair, each entry word scaled by \(2^{27}\) |
| Three ordinary-result destinations | Separate results scaled by 8192 | Each has an equal pair scaled by \(2^{24}\) from its result |
| Intermediate-derived destination | Entry word’s 32,768-scaled intermediate, scaled again by 4096 | Equal pair, each intermediate scaled by \(2^{23}\) |
| First halfword boundary | Fresh ordinary result scaled by 8192 | Scaled base and observed halfword, detailed below |

Under the truncation model, the intermediate-derived destination equals the entry word scaled by \(2^{27}\). Its associated arguments are both zero because their combined scale from the entry word is \(2^{38}\). This deduction does not resolve native signed arithmetic.

After the first halfword boundary and further dependency activity, the distinguished global is assigned the retained byte. That assignment precedes an interaction with two explicit zero arguments. It is an intermediate update, not a guarantee about terminal global contents.

Six more retained-byte writes follow the global milestone. Each uses a separate ordinary result scaled by eight as its destination. The first five associated equal argument pairs use scale 16,384; the sixth uses scale four.

The extracted-byte write follows those six. Its destination is another ordinary result scaled by eight, and its associated equal argument pair uses scale four.

### Halfword observations

Each halfword read follows an associated byte write and precedes entry into the consuming dependency. No external interaction is represented between that byte write and read.

At the **first halfword boundary**, one ordinary result determines:

- A retained-byte destination at 8192 times the result.
- A halfword source at 4096 times the result plus 56 bytes.
- The consumer’s first argument, equal to 4096 times the result.

The consumer’s second explicit argument is the observed halfword.

Under the truncation model, the associated byte destination cannot overlap either source byte. The destination is divisible by 8192; the source bytes have residues 56 and 57 modulo 4096. Earlier writes and dependency effects may still affect the source.

At the **second halfword boundary**, a fresh ordinary result determines an eight-times-scaled destination for the three-bit payload. The halfword source derives from the **same shared pointer previously used for the 256-scaled destination**: 128 times its signed 32-bit integer-converted value, plus 32 bytes. The consumer receives the observed halfword as its sole explicit argument.

No fresh pointer observation replaces the shared pointer at this boundary. Dependencies may change memory at the calculated source, but that possibility does not change the represented identity supplying its address.

Both read widths are established. Consumer parameter widths, signedness, extension rules, and memory endianness remain **documented_only**.

### Three-bit region

The following table fixes the order of the 21 three-bit byte writes. “Ordinary destination” means eight times a separately obtained ordinary result. “Standard pair” means two equal arguments, each 16,384 times that result.

| Write within this region | Destination | Associated boundary |
|---|---|---|
| 1 | Ordinary destination | Standard pair |
| 2 | Twice the unresolved shift result described below | Equal pair, each shift result scaled by 4096 |
| 3 | Ordinary destination | Standard pair |
| 4 | Shared pointer’s integer-converted value scaled by 256 | Equal pair, each that same converted value scaled by \(2^{19}\) |
| 5–8 | Four ordinary destinations | Standard pair after each |
| 9 | Ordinary destination | Following interaction has no represented explicit arguments |
| 10 | Ordinary destination | Standard pair |
| 11 | Retained auxiliary word scaled by 2048 | Equal pair, each retained auxiliary word scaled by \(2^{22}\) |
| 12–14 | Three ordinary destinations | Standard pair after each |
| 15 | Ordinary destination | Second halfword boundary |
| 16 | Ordinary destination | Following interaction has no represented explicit arguments |
| 17 | Ordinary destination | Combined byte-and-word boundary |
| 18–19 | Two ordinary destinations | Standard pair after each |
| 20 | Ordinary destination | Following interaction has no represented explicit arguments |
| 21 | Ordinary destination | Standard pair |

For write 2, the shift result comes from right-shifting by 32 an ordinary result already scaled by four, represented as a 32-bit quantity. The evidence does not select zero, sign filling, an unchanged operand, or the high portion of a wider product. Later obligations are conditional on progress beyond this unresolved boundary.

The shared pointer used at write 4 is reused at write 15’s halfword source and write 17’s word destination. It is not the retained auxiliary word used at write 11.

The retained auxiliary word also supplies the second argument of four later paired interactions: one between writes 11 and 12, one between 12 and 13, one between 13 and 14, and one between 14 and 15. Each first argument is four times a fresh ordinary result. Separately represented later auxiliary observations do not replace the retained auxiliary word.

### Combined byte-and-word boundary

At three-bit write 17, one ordinary result supplies:

- The byte destination, eight times the result.
- The 32-bit word value, four times the result.

The word destination is the **same shared pointer** used earlier for the 256-scaled byte address and the second halfword source. It is used directly as the word destination, without either earlier address scale. No contemporaneous replacement pointer is represented.

The byte write precedes the word write, with no external interaction between them. The following dependency receives the word value in three equal explicit argument positions.

The byte and word destinations may overlap. The word write is later, but its constituent-byte effects depend on unresolved endianness and physical access behavior.

The word value is retained for another paired interaction between three-bit writes 18 and 19. It supplies the second argument; the first is four times a fresh ordinary result.

### Other dependency relationships and termination

Other represented interactions include unchanged forwarding of 32-bit results, duplication of one result into two argument positions, repeated four-times-scaled forwarding, and one two-times-scaled forwarding.

After the unresolved shift boundary, a 64-bit result is forwarded through two 32-bit argument positions: low 32 bits first, high 32 bits second. This specifies argument order, not memory byte order.

Seven separate interactions forward separately represented auxiliary observations as their sole explicit argument. Their equality with one another, the shared pointer, or the retained auxiliary word is not established.

Dependency activity continues after the final byte write. The terminal mechanism receives selector zero and a fixed execution-location operand; invocation of its resulting target is then represented. Whether the mechanism traps, dispatches, returns an executable target, or permits that invocation remains **documented_only**. No ordinary return is established.

## Side effects

### Memory and global state

Completed writes establish events, not persistence until termination. Unknown dependencies may change earlier destinations, future read sources, the distinguished global, or unrelated memory.

The shared pointer’s identity constrains three access addresses; it does not guarantee stable contents at any of them. Native preservation requirements remain unresolved, but they do not justify substituting independent pointer observations.

Apart from the conditional non-overlap result at the first halfword boundary, no general separation among direct-access locations, global storage, and dependency-accessed storage is established.

No synchronization, memory barriers, inter-thread visibility, physical atomicity, or device-transaction semantics are established.

### Ownership and lifetime

No direct allocation, release, reference counting, or explicit ownership transfer is represented.

Address use establishes neither allocation extent nor lifetime. Passing an address establishes neither ownership transfer nor ownership preservation. Dependencies must not be assumed to preserve globals or to allocate, own, retain, or release memory in any particular way.

### Errors and partial progress

No recoverable error result, rollback, compensation, or explicit error branch is established.

Invalid targets, incompatible calling state, arithmetic uncertainty, memory faults, exceptions, and non-returning dependencies may prevent later events. No represented requirement undoes earlier completed effects.

At the combined boundary, the byte write may complete before the word write faults. The following consumer need not then be entered. Partial physical effects of a faulting multibyte access remain **documented_only**.

## Dependencies

The supplied identity map resolves only **F-574cf615fdeb**, the subject of this contract. No opaque function IDs are supplied for the indirect dependencies or terminal mechanism. Their identities remain **documented_only**; similar argument relationships do not justify inventing identities or equating targets.

The described boundary relationships constrain supplied values, not complete signatures. Missing dependency contracts include executable identity, implicit inputs, result conventions, preservation rules, memory effects, ownership effects, lifetime effects, and return or exception behavior.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the relevant event is reached and permitted. Signed calculations require the truncation model or compatible native semantics.

1. **Payload provenance.** With ordinary result 3 and entry byte hexadecimal A7, an entry-byte event writes A7 at address 24. The address-byte event with result 3 instead writes hexadecimal 18 at address 24; its associated arguments are 49,152, 49,152, and 24.

2. **Unsigned retention.** Unsigned result hexadecimal 12345678 produces retained byte C0 and first retained-byte destination hexadecimal 23456780. Changing memory at that destination afterward does not alone change later retained-byte payloads.

3. **Width-sensitive scaling.** Under the truncation model, entry word 1 produces the intermediate-derived retained-byte destination hexadecimal 08000000 and two zero associated arguments.

4. **Independent extraction.** An unsigned result containing only bit 19 produces extracted byte 1. A result containing only bit 27 produces extracted byte zero.

5. **First read timing.** Under the truncation model, ordinary result 1 at the first halfword boundary gives byte destination 8192 and halfword source 4152. The write precedes the read. If the read yields hexadecimal 1234 and unsigned extension applies, the consumer receives 4096 and 4660.

6. **Three-bit persistence.** Under the truncation model, entry word hexadecimal 0001C000 gives intermediate high byte E0 and payload 7. Reached writes after the second halfword boundary still write 7, not a second reduction to zero.

7. **Shared-pointer identity.** Under the truncation model, a shared pointer with numeric address and integer-converted value 2 gives the 256-scaled byte destination 512, second halfword source 288, and later word destination 2. These are linked uses of one observation. A separately retained auxiliary word of 3 would independently give the 2048-scaled destination 6144; it does not replace the shared pointer. All accesses remain conditional on reaching them and permitting their widths and alignment.

8. **Wide argument order.** Wide result hexadecimal 1122334455667788 supplies hexadecimal 55667788 first and hexadecimal 11223344 second, each in a 32-bit argument position.

9. **Partial progress.** A failing pointer-directed word write may leave its preceding byte write completed without entry into the following consumer. Rollback is not required by the evidence.

10. **Unresolved outcomes.** Acceptance cannot demand a particular width-sized-shift result, terminal global value, trap class, handler target, or ordinary successful return without additional evidence.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete entry interface.
- Dependency identities, signatures, effects, and preservation mechanisms.
- Native signed arithmetic and width-sized-shift semantics.
- Native pointer width, conversions, mappings, permissions, alignment, and object extents.
- Endianness, atomicity, and partial multibyte-access effects.
- Distinguished-global type, physical width, conversion, and meaning.
- Equality among separately represented auxiliary observations.
- Exception handling, terminal outcomes, and whole-function progress.

The three uses of the shared pointer are **not** unresolved independent observations. Their represented identity is established; the native mechanism supporting that identity across intervening dependencies is unresolved.

Repetition may suggest generated or transformed execution. That is **inferred intent**, not permission to replace ordered interactions with bulk operations.

An annotation characterizes omitted material as unreachable. It does not independently prove original reachability or specify omitted behavior.

## Evidence

Static inspection supports the access inventory, payload provenance, scaling relationships, argument ordering, retained values, and relative memory-event order described above.

The 41 byte writes comprise five entry-byte writes, one address-byte write, thirteen retained-byte writes, one extracted-byte write, and twenty-one three-bit writes. Two halfword reads, one 32-bit pointer-directed write, and one global assignment are separate effects.

The representation explicitly reuses one auxiliary pointer for the 256-scaled byte destination, the second halfword source, and the word destination. It separately retains another auxiliary observation for the 2048-scaled destination and four paired interactions.

Prior prose, reviewer feedback, symbolic names, and annotations are not independent behavioral evidence. No dependency inspection, instruction-level validation, runtime execution, or runtime testing has been performed.
