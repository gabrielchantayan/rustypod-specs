<!-- Trusted provenance: F-281a0a2ba0bc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-281a0a2ba0bc

## Purpose

F-281a0a2ba0bc combines indirect dependency interactions with writes and observations at computed numerical addresses. Its directly represented effects are 42 byte writes, two 16-bit reads, an assignment to a shared object, and replacement of a designated signed 32-bit object.

No application-level purpose is established. These effects do not establish allocation, buffer initialization, serialization, reset, recovery, or a transaction.

This contract specifies relationships between observable events, conditional on those events being reached under a valid execution interpretation. It does not establish that a fully defined execution can traverse the entire function. In particular, one address calculation requests a right shift of 32 positions on a 32-bit operand.

**Static analysis only. No runtime tests have been performed.**

## Interface

### Inputs

No ordinary explicit parameters are represented. Inputs instead comprise ambient values, dependency results, and supplementary quantities whose delivery convention is unresolved.

| Input | Represented kind | Use |
|---|---|---|
| Payload | Eight-bit value | Content of the first six byte writes |
| Selection | Unsigned 32-bit dependency result | Repeated byte content, field conversion, and unsigned address scaling |
| Arithmetic input | Ambient signed 32-bit value | Address scaling and a retained product |
| Independent placements | Separate signed 32-bit dependency results | Numerical destinations and outgoing quantities |
| Forwarded values | Opaque 32-bit results | Subsequent communications without represented transformation |
| Wide value | Opaque 64-bit result | Two conversions to signed 32-bit outgoing values |
| Designated reference | Reference to a signed 32-bit object | Numerical address calculations and eventual object replacement |
| Retained placement | Supplementary signed 32-bit value | One destination and four later communications |
| Associated values | Seven supplementary opaque 32-bit quantities | Separate ordered communications |
| Dispatch context | Ambient or fixed execution-location information | Indirect-target formation |

Signed 32-bit values range from −2,147,483,648 through 2,147,483,647; unsigned 32-bit values range from zero through 4,294,967,295. “Opaque” establishes width, not signedness or meaning.

Separate acquisitions are separate interactions, even when their values happen to match. No dependency is established as pure, repeatable, or independent of ambient state.

The designated reference and supplementary quantities have no established ordinary-return interface. Their production, initialization, delivery, and validity remain **documented_only**.

### Outputs and preconditions

No ordinary scalar result, success indication, recoverable error result, or caller-supplied output-buffer interface is established. Outputs consist of reached memory effects and dependency interactions.

Every access independently requires live storage of sufficient extent, appropriate permissions and alignment, and compatible access rules. A computed numerical address does not establish those conditions. No local null, bounds, permission, or lifetime validation is represented.

Every indirect invocation requires a valid executable target and a compatible complete interface. Described outgoing positions are not a complete calling convention. An invocation with no represented explicit information may still consume implicit state.

These requirements apply at each event, not merely at entry. Intervening dependencies may change contents, globals, mappings, permissions, or lifetimes.

## Behavior

### Observable progression

The direct byte writes form five ordered content families:

| Family | Write occurrences | Content source |
|---|---:|---|
| Payload | 6 | Ambient payload |
| Address-derived | 1 | Character conversion of that write’s numerical destination |
| Selection | 13 | Retained selection byte |
| Field | 1 | Character conversion of a ten-bit selection field |
| Compact | 21 | Retained three-bit quantity |

Occurrence numbers below identify order within a family. They are not buffer offsets. No contiguous record, fixed-size output buffer, or destination distinctness is established.

Each byte write precedes an associated F-DEP-01 interaction, with no other dependency invocation between that write and interaction. Three of these intervals also contain another direct access:

- Selection occurrence 7 includes the first 16-bit read.
- Compact occurrence 15 includes the second 16-bit read.
- Compact occurrence 17 includes designated-object replacement.

Other dependency interactions precede, separate, and follow these milestones. They remain behaviorally significant when their results are unused. Neither 16-bit observation controls a represented local branch.

Counts describe access occurrences, not guaranteed completed effects or distinct addresses. Legal aliasing, dependency effects, and execution failure may prevent a persistent final image.

### Byte-content contract

All six payload writes supply the same represented eight-bit value.

The address-derived write uses its own numerical destination as the input to a character conversion. The same destination is communicated in the third outgoing position. The stored representation depends on the conversion policy; unconditional preservation of the lowest eight bits is not established.

The selection byte places selection bits 0–4 in byte positions 3–7 and clears byte positions 0–2. Its value is therefore a multiple of eight from zero through 248. All thirteen selection writes use this retained byte. Higher selection bits do not affect it.

The field write converts selection bits 19–28, interpreted as an unsigned ten-bit quantity from zero through 1,023. If the character conversion preserves the lowest eight bits, the stored representation reflects selection bits 19–26. Bits 27–28 nevertheless belong to the conversion input; they cannot be discarded before applying the conversion policy.

Before selection occurrence 2, the arithmetic input is multiplied by 32,768 and retained as a signed 32-bit product. Subject to valid multiplication, compact content is the unsigned three-bit quantity represented by product bits 29–31. Its range is zero through seven.

Every compact write supplies that same quantity. Its retention later in the progression does not introduce a second reduction. In particular, compact occurrences 15–21 are not independently forced to zero.

These rules specify values supplied to accesses. They do not require later dependencies or overlapping writes to preserve those values in memory.

### Numerical destinations and associated communications

The **ordinary placement relationship** uses eight times a signed placement as the numerical byte destination. The associated communication contains two equal quantities, each 16,384 times that placement.

All payload writes use this relationship. The address-derived write also uses it, with the destination added in the third outgoing position.

The selection family has several distinct relationships:

- Occurrence 1 uses 16 times the selection as destination and communicates 32,768 times the selection twice. Both scales use unsigned 32-bit arithmetic, reduced modulo 4,294,967,296.
- Occurrence 2 uses 65,536 times the arithmetic input as destination and communicates 134,217,728 times that input twice.
- Occurrences 3–5 each use their own placement: destination scale 8,192 and equal outgoing scale 16,777,216.
- Occurrence 6 uses the retained product: destination scale 4,096 and equal outgoing scale 8,388,608.
- Occurrence 7 uses destination scale 8,192 but communicates an observation base and the first observed value, as described below.
- Occurrences 8–12 use the ordinary relationship.
- Occurrence 13 uses destination scale eight and equal outgoing scale four.

The field write also uses destination scale eight and equal outgoing scale four, with its own independent placement.

Compact writes use the ordinary relationship except for these distinctions:

| Compact occurrence | Required distinction |
|---|---|
| 2 | Destination is twice an unresolved derived quantity; equal outgoing scale is 4,096 |
| 4 | Destination scale is 256 and equal outgoing scale is 524,288, applied to the reference’s signed 32-bit numerical conversion |
| 9, 16, 20 | Ordinary destination, but no represented explicit outgoing information |
| 11 | Destination scale is 2,048 and equal outgoing scale is 4,194,304, applied to retained placement |
| 15 | Ordinary destination; only the second observed value is explicitly communicated |
| 17 | Ordinary destination; object replacement precedes communication of three equal replacement values |

Compact occurrence 21 has the ordinary equal pair. Occurrence 20’s omission does not extend to occurrence 21.

For compact occurrence 2, a separate signed acquisition undergoes four-times left scaling followed by a requested right shift of 32 positions at 32-bit width. That shift count is invalid under ordinary fixed-width shift rules. Neither wider evaluation nor a processor-specific count rule is established. Even a zero acquisition does not remove the invalid-count issue. The derived value and subsequent reachability remain **documented_only**.

### Observations and shared state

**First observation.** At selection occurrence 7, the byte write precedes one 16-bit read. The observation base is 4,096 times that occurrence’s placement; the read begins 56 bytes beyond the base. The associated interaction receives the base first and observed value second.

Under faithful, defined, nonwrapping numerical byte addressing, the write cannot overlap either observed byte. The write destination is twice the base. Overlap would require a base of 56 or 57, neither of which is divisible by 4,096.

**Shared assignment.** Between selection occurrences 7 and 8, after the first observation’s interaction and further dependency activity, a shared object receives the retained selection byte. An interaction carrying two explicit zeros follows, without another dependency invocation between assignment and communication.

The assignment input may be nonzero. The shared object’s width, assignment conversion, and stored representation are unresolved. The outgoing zeros do not establish that the object was cleared.

**Second observation.** At compact occurrence 15, the byte write precedes one 16-bit read beginning 32 bytes beyond 128 times the designated reference’s signed 32-bit numerical conversion. Only the observed value is explicitly communicated.

Under defined, nonwrapping numerical byte addressing, this write may coincide with the first observed byte, but not the second: the write destination is divisible by eight, whereas the second observed byte’s address is not. With legal overlap and no intervening interference, the observation incorporates the newly written byte.

Each observation is a single 16-bit access, not two separately ordered byte reads. Byte order, signed interpretation, and outgoing extension remain **documented_only**.

**Designated-object replacement.** At compact occurrence 17, four times that occurrence’s placement is retained as a signed replacement value before the byte write. The byte write precedes replacement of the designated signed 32-bit object, with no dependency invocation between those accesses. Three outgoing positions then carry the retained replacement value.

The old object contents are not directly read. Legal overlap may let replacement overwrite the preceding byte. A later communication uses the retained replacement value rather than rereading the object. Numerical conversion of the reference does not itself read the referenced contents.

### Information retained across dependencies

The following relationships remain observable across intervening interactions:

- Opaque 32-bit forwarding without represented transformation occurs between payload occurrences 1–2 and 2–3, selection occurrences 10–11, and compact occurrences 8–9.
- Between compact occurrences 1–2, three separate communications each receive four times a separate signed acquisition. Each communication’s opaque 32-bit result is subsequently forwarded unchanged.
- Between compact occurrences 2–3, one communication receives a signed 32-bit conversion of the complete wide value first, then a signed 32-bit conversion of its unsigned upper 32 bits.
- Between selection occurrence 13 and the field write, a separate signed acquisition is communicated at scale two.
- Between compact occurrences 17–18, a separate opaque 32-bit acquisition is communicated twice in one interaction.

Retained placement is captured between compact occurrences 4–5. Each interval 11–12, 12–13, 13–14, and 14–15 contains a communication whose first position is four times a separate signed acquisition and whose second position is retained placement.

The seven associated values are communicated separately and in order within compact intervals 4–5, 5–6, 6–7, 7–8, 10–11, 18–19, and 19–20. In interval 18–19, the sixth associated value precedes another communication containing four times a separate signed acquisition first and retained replacement second.

Additional interactions include acquisitions, four-times-scaled communications, and invocations without represented explicit information. These relationships do not imply that dependencies preserve globals or memory.

### Arithmetic and conversion boundaries

Signed intermediate arithmetic is represented at 32 bits. Mathematical scales in this contract describe relationships where the underlying operations are valid; they do not authorize wider intermediates or signed wrapping.

The retained multiplication is representable for arithmetic inputs from −65,536 through 65,535. Later left scaling imposes independent restrictions.

Under an interpretation requiring nonnegative operands and signed-representable results for signed left scaling, the following ranges suffice:

| Relationship | Sufficient range |
|---|---:|
| Ordinary destination and equal pair | Placement 0–131,071 |
| Selection occurrence 2 | Arithmetic input 0–15 |
| Selection occurrences 3–5 | Placement 0–127 |
| Selection occurrence 6 | Retained product 0–255 |
| Selection occurrence 7, including observation address | Placement 0–262,143 |
| Selection occurrence 13 and field write | Placement 0–268,435,455 |
| Compact occurrence 4 | Converted reference 0–4,095 |
| Compact occurrence 11 | Retained placement 0–511 |
| Four-times left-scaled acquisition | Acquisition 0–536,870,911 |
| Twice left-scaled acquisition | Acquisition 0–1,073,741,823 |

These are analytical conditions, not enforced acceptance thresholds. Exceeding them does not imply a local rejection path. They also do not establish accessible storage.

An occurrence omitting the ordinary outgoing pair does not inherit that pair’s arithmetic restriction. The second observation separately requires valid signed multiplication by 128 and addition of 32, as well as valid storage.

The retained product is a multiple of 32,768. Only zero also lies in the strict sufficient range for selection occurrence 6. Consequently, under the stated signed-scaling interpretation, valid traversal through that relationship requires zero compact content. This conditional traversal restriction does not replace the local three-bit content rule or resolve the full-width shift.

Multiplication, signed left scaling, unsigned modular arithmetic, and narrowing conversions are distinct. Conversion of the complete 64-bit value to signed 32 bits is not unconditionally equivalent to selecting its low half. Its unsigned upper half may also exceed the signed 32-bit range. Out-of-range conversion behavior remains **documented_only**.

### Completion and errors

After compact occurrence 21 and further dependency activity, F-DEP-02 receives zero and fixed execution-location context. Its apparent callable result supplies the target for F-DEP-03.

A terminal annotation and descriptive operation label do not independently establish a runtime trap or nonreturning behavior. If F-DEP-02 does not return, ordinary continuation cannot reach F-DEP-03. The apparent result interface, terminal effects, and subsequent reachability remain unresolved.

No local retry, rollback, compensation, recoverable error translation, or validation-failure path is established. Invalid arithmetic, inaccessible storage, incompatible interfaces, or dependency failure may prevent continuation. Undefined behavior does not guarantee preservation of preceding apparent effects.

## Side effects

Reached direct accesses and dependency interactions are the established effects. No atomic transaction, synchronization protocol, or stable final memory image is established.

No direct allocation, deallocation, ownership transfer, or lifetime extension is represented. Communicating a reference, numerical address, or opaque value does not establish permission to retain or release storage.

Dependency preservation and ownership obligations remain unresolved. Dependencies must not be assumed to preserve shared state, contents, mappings, permissions, or lifetimes.

Aliasing may let later effects supersede earlier writes. Object byte layout, permitted overlap, volatility, atomicity, and interthread ordering remain **documented_only**. The access ordering described above is not a concurrency guarantee.

## Dependencies

| Opaque function ID | Role |
|---|---|
| F-DEP-01 | Unresolved nonterminal indirect acquisitions and communications |
| F-DEP-02 | Terminal special operation receiving zero and fixed execution-location context |
| F-DEP-03 | Conditional invocation through F-DEP-02’s apparent result |

F-DEP-01 groups interactions; it does not assert one implementation or a uniform signature. Equal outgoing layouts do not establish equal targets or effects.

The first indirect target depends on ambient execution-location information. Later nonterminal targets use occurrence-specific fixed context. Target formation includes an additive displacement of 4,094 address units. Valid target arithmetic, unit interpretation, executable permissions, and target identities are not established.

Complete interfaces, implicit inputs, preservation guarantees, failure behavior, and ownership obligations remain **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes arrival at the event, valid accesses and interfaces, and justified arithmetic and conversions. Examples at or after compact occurrence 2 additionally require an independently resolved interpretation of the full-width shift.

- **Payload and ordinary placement:** Payload 165 with placement three requires a write of 165 at numerical destination 24 before communication of 49,152 twice.

- **Address-derived conversion:** Placement 35 requires destination and conversion input 280, followed by outgoing quantities 573,440, 573,440, and 280. A stored representation of 24 additionally requires lowest-eight-bit preservation.

- **Selection layout:** Selection 35 requires repeated selection content 24. Its first selection write targets 560 and communicates 1,146,880 twice.

- **Unsigned reduction:** Selection 268,435,457 requires first-selection destination 16 and outgoing quantity 32,768 twice after unsigned 32-bit reduction.

- **Field-conversion boundary:** Setting all selection bits 19–28 produces conversion input 1,023. Stored representation 255 is conversion-policy-dependent. Setting only bit 27 produces conversion input 256, not zero; stored zero likewise depends on that policy.

- **Compact retention:** A representable retained product with unsigned value 1,610,612,736 gives local compact content three at all twenty-one compact writes. This is not a defined whole-traversal example under the strict signed-scaling interpretation.

- **Wide conversion:** Wide value 123 requires outgoing converted values 123 followed by zero. This example does not settle out-of-range conversions.

- **First observation:** Placement one requires byte destination 8,192, observation start 4,152, and communicated base 4,096. The write does not overlap the observation.

- **Second-observation overlap:** Converted reference 64 and compact-occurrence-15 placement 1,028 make the byte write coincide with the first observed byte at 8,224. Legal overlap without interference requires the observation to incorporate that byte; no particular 16-bit numerical result is required without byte-order evidence.

- **Retained placement:** Retained placement nine requires compact-occurrence-11 destination 18,432 and outgoing quantity 37,748,736 twice. Each of the four continuity communications carries nine second.

- **Replacement ordering:** Replacement placement five requires the byte write at destination 40 before the designated object receives 20. Three associated outgoing values are 20. A subsequent change to the object does not change the later retained-replacement communication.

- **Shared assignment:** Selection 35 supplies assignment input 24 before communication of two zeros. This is not evidence of clearing the shared object.

- **Outgoing omission:** Compact occurrence 20 has no represented explicit outgoing information; occurrence 21 has the ordinary equal pair.

Numerical coincidence alone does not establish legal aliasing. None of these examples establishes successful end-to-end completion.

## Uncertainties

The following remain **documented_only**:

- Application purpose, success criteria, and ordinary completion.
- Supplementary-input production, initialization, delivery, and validity.
- Dependency identities, complete interfaces, implicit inputs, effects, and failures.
- Dependency preservation, ownership, retention, and release obligations.
- Reference width, provenance, numerical conversion, and address interpretation.
- Governing signed-arithmetic rules and full-width-shift interpretation.
- Out-of-range character and signed 32-bit conversions.
- Observation byte order, signedness, and outgoing extension.
- Shared-object width, assignment conversion, and stored representation.
- Storage validity, compatible access, permitted overlap, and concurrency properties.
- Dependency-induced changes to contents, permissions, mappings, or lifetimes.
- Existence of a fully defined end-to-end execution.
- F-DEP-02’s terminal effects and F-DEP-03’s reachability.

**Inferred intent:** Repeated placement-to-communication relationships may coordinate external state. They do not establish a particular protocol, reset service, ownership policy, or recovery mechanism.

## Evidence

**Established static evidence:** The supplied representation supports the access inventory, ordered content families, numerical placement relationships, outgoing-position relationships, retained-value dependencies, observation widths and offsets, shared-assignment input, and byte-write-before-object-replacement ordering.

**Conditional deductions:** Width analysis supports the selection-byte layout, ten-bit field range, compact three-bit range, and unsigned modular relationships. Signed bounds and the zero-content traversal restriction depend on the explicitly stated arithmetic interpretation. Nonoverlap and overlap deductions additionally require faithful, defined, nonwrapping numerical byte addressing and compatible storage rules.

**Evidence limits:** Prior prose, feedback, comments, descriptive labels, and terminal annotations are not independent behavioral authority. Dependency implementations and a validated execution interpretation are unavailable. No actual trap, successful completion, recovery, or persistent final state has been observed.

**Static analysis only. No runtime tests have been performed.**
