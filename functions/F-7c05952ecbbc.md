<!-- Trusted provenance: F-7c05952ecbbc; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7c05952ecbbc

## Purpose

F-7c05952ecbbc dispatches an object query using a selector and a representation request. Depending on the selected branch, it publishes a scalar or address, formats text, updates object or shared state, invokes dependencies for side effects, or delegates the request.

The output is heterogeneous: one 32-bit slot carries integers, Boolean-like values, addresses, or zero. A return of 1 does not imply that this slot was written. Unsupported requests can still execute the common entry calls.

This contract describes established static behavior in the supplied listing. “Text,” “resource,” “cache,” and “conversion” are inferred roles, not verified types or dependency guarantees.

## Interface

### Arguments and result

| Item | Established representation and requirements |
|---|---|
| Object | Address in a 32-bit address model. Must support the fields, embedded storage, and indirect targets used by the selected path. |
| Representation request | 32-bit value compared with unresolved representation constants. Many selectors ignore it. |
| Selector | 32-bit integer dispatched through symbolic comparisons and fixed numeric cases. |
| Output | Address of a writable 32-bit slot on paths that write it or pass it to a dependency. No entry initialization occurs. |
| Return | 32-bit value. Local completion returns 0 or 1; delegation forwards its dependency’s result unchanged. |

No visible checks establish pointer validity, object extent, buffer capacity, or indirect-target validity. Safe execution requires those prerequisites where accessed.

### Symbolic constants and dispatch

Representation labels are **Text**, **Null**, **Value**, **Alternate**, and **Special**. Their numeric values and distinctness are unknown. Ordered tests determine precedence if constants coincide.

There are exactly six symbolic selector constants:

| Label | Equality branch |
|---|---|
| A | Dependency-derived count text |
| B | Short-circuit receiver queries and conditional lookup |
| C | Alternate-mode exposure of embedded storage |
| D | Stack-buffer generation and conversion |
| E | Gated scalar query |
| F | Delegation |

These labels do not imply numeric ordering. The visible comparison structure is:

- Test equality with A, then compare the selector against A. The lower arm contains the early-family switch.
- In the upper arm, test D, then compare against D.
- Below D, test B, then compare against B. Below B is the middle numeric switch. At or above B, test C, then compare against C to select either of two further numeric groups.
- At or above D, test E, then compare against E. Below E is the 0x6402–0x640e switch.
- At or above E, test F, then compare against F to select the remaining numeric groups.

Consequently, every fixed-selector behavior below is conditional on reaching its case through these comparisons. There are no additional symbolic G/H thresholds in the listing.

### Object layout

All offsets are bytes; listed fields are four bytes unless stated otherwise.

| Offset | Visible role |
|---|---|
| 0x000 | Indirect-call table pointer |
| 0x014 | Value captured for conditional lookup |
| 0x030 | Argument to F-58b2e0e3c630 |
| 0x038 | Embedded dependency receiver |
| 0x054, 0x094 | Formatting destinations |
| 0x0e8, 0x0f0, 0x0f4, 0x3f8, 0x424 | Count-like fields |
| 0x0f8 | Principal output buffer |
| 0x430 | Indirect-call receiver |
| 0x444–0x458 | Six consecutive status fields |
| 0x464 | Cached result |
| 0x470–0x478 | Three-word result record |
| 0x47c, 0x73c | Exposed embedded storage |
| 0x49c | Stored result |
| 0x888, 0x88c | Indirect-call receivers |
| 0x890, 0x898, 0x8a0, 0x8a8 | String-like embedded objects |
| 0x8b8 | Mutable string-like cached object |

The extent of embedded objects, buffer capacities, and complete object size remain unknown.

## Behavior

### Common entry and global-load timing

Every path begins with the following observable sequence:

1. Read a global base and the 32-bit flags word at its offset 0x24; test bit 0.
2. If clear, load the current global token and call F-b255b26284e6.
3. If that call returns nonzero:
   - Load the current shared-scratch pointer and pass it to F-5b24edfb22c0.
   - Pass the returned value and two global operands to F-804adc29bbfb. Those operands are loaded for this call, after F-5b24edfb22c0.
   - Reload the global token and pass it to F-d08d3ca17b81.
4. Call F-23e8d37d5f69 unconditionally.
5. Capture, in order, the shared-record pointer, a global byte-location pointer, and the Text constant.

The final token need not equal the initial token. The scratch pointer and operands likewise need not retain values they had before earlier dependencies. Relative evaluation order between the two operands of the same call is not established.

An internal prospective zero output starts at zero. It does not initialize the caller’s slot. Selector 0x63fa later replaces this internal value with the captured record address.

### Early selector family

The following offsets are relative to selector 0x6381.

| Offsets | Operation |
|---|---|
| 0x00, 0x0e | F-d86da6473925 scalar query |
| 0x01, 0x02 | F-50163751d581 scalar query |
| 0x03–0x09 | Respectively F-0b1c693b92ce, F-c2289a98eff7, F-bd8bda045bfe, F-48dfb8559ac7, F-0da7d1f433ba, F-3881271d9a6c, F-83f4b29c99c5 |
| 0x13 | Two-position count |
| 0x19 | F-d86da6473925 result plus 2 |
| 0x26–0x2b | String-like retrieval or formatting |
| 0x2c–0x31 | Status presentation |
| 0x3d–0x3f | Embedded-object conversion |
| 0x40–0x44, 0x46–0x48 | Queries and formatting described below |
| 0x49 | Fixed text |
| 0x4a | Count text from field 0x3f8 |
| 0x4b | Side-effecting query, then another fixed text |

Other offsets in this switch return 0 without a local output write.

**Scalar queries.** Null is tested before Value. Null writes zero and returns 1. Value calls the selected dependency with the object, publishes its 32-bit result, and returns 1. Other requests return 1 without writing. Offset 0x19 adds the integer quantity 2, not two object elements; overflow semantics are unresolved.

**Two-position count.** Offset 0x13 determines whether the request matches Value, then clears the output. A nonmatching request returns 1. Otherwise position 0, then position 1, is passed to F-c5cf4e75bd67 after masking to eight bits. Each selection is immediately followed by F-a136db07ffa8. After each query, its nonzero predicate is added to the output’s then-current 32-bit value. Thus 0–2 is guaranteed only when dependencies do not modify aliased output storage.

**String-like paths.** Offset 0x26 publishes F-44362605ab79’s result for embedded storage 0x890. The formatting cases select:

| Offset | Embedded storage | Resource group |
|---|---|---|
| 0x27 | 0x8a8 | First |
| 0x28 | 0x8a0 | First |
| 0x29 | 0x8a0 | Second |
| 0x2a | 0x898 | First |
| 0x2b | 0x898 | Second |

They obtain the embedded value through F-44362605ab79, call F-9d0ecc5f6adf, then resolve the selected resource through F-c0b020cd3882. F-1f62160dfd52 receives the currently loaded shared-scratch pointer, resolved resource, and embedded value. After that call, the scratch pointer is reloaded and passed to F-44362605ab79; its result is published. The mutated and exposed scratch objects need not be identical.

**Status presentation.** Offsets 0x2c–0x31 read fields 0x444–0x458 respectively.

- For the first five fields, −1 publishes the address of one fixed object.
- For the first field, all other values delegate.
- For the next four, zero returns resolved resource text. The first two share a resource; the other two use separate resources.
- Other values delegate.
- The sixth field always delegates, including zero and −1.

On the four zero-valued paths, F-9d0ecc5f6adf visibly receives four arguments: zero, the current Null constant, the object address at offset 0x898, and the selector-minus-0x6381 value. Its result and a resource operand are then passed to F-c0b020cd3882. These unusual arguments are not omitted merely because other appearances of F-9d0ecc5f6adf show no arguments.

Delegation loads the object’s table-offset 0x80 target and passes the object, original representation, field-specific operand, captured field value, and output address. Its return is forwarded unchanged.

**Conversions.** Offsets 0x3d, 0x3e, and 0x3f call F-6307b8b44f68, F-9f4724dc4b0f, or F-23ba9d8235fa with temporary storage and embedded object 0x038. F-46f0b3cb316e receives the current scratch pointer and temporary. F-289ec4311c64 then receives the temporary. Only afterward is the scratch pointer reloaded for F-44362605ab79, whose result is published.

**Remaining cases.**

- Offsets 0x40/0x41 call F-103f4a2da08a for two 32-bit outputs. They select the first/second respectively and call F-36063ce8755e with that value, mode 0/1, destination 0x094, and zero. They publish address 0x094.
- Offset 0x42 publishes F-98317feefff7’s result.
- Offset 0x43 obtains a resource through F-9d0ecc5f6adf followed by F-c0b020cd3882. It loads receiver 0x888 and its table for offset 0x16c, then reloads both for offset 0x158. F-ce41e65501f5 receives destination 0x054, resource, the second result plus 1, and the first result. Address 0x054 is published.
- Offset 0x44 publishes F-5855f81e15f0’s result.
- Offset 0x46 publishes F-a2c64bafa8a6’s result for embedded object 0x038.
- Offsets 0x47/0x48 call F-d93d7d546d3b with the object, then F-05cc4e9ef0f4 with embedded object 0x038. F-dfa866bc2daa receives the object, original selector, low and high 32-bit halves of the latter 64-bit result, and the first result. Its result is published.
- Offset 0x49 writes fixed text into 0x0f8 through F-ce41e65501f5 and publishes that address.
- Offset 0x4b first calls F-58b2e0e3c630 with field 0x030 and zero, ignores its return, then writes the second fixed text and publishes 0x0f8.

### Count-like text

A, selectors 0x63cf, 0x63d1, 0x63d3, 0x63d5, and early offset 0x4a accept Text; other requests return 1 without writing.

The five field-based cases use 0x424, 0x0f0, 0x0f4, 0x0e8, and 0x3f8 respectively. All first initialize a temporary through F-5b24edfb22c0.

A field equal to 1 selects singular text. Every other 32-bit pattern selects nonsingular formatting. Both routes call F-9d0ecc5f6adf followed by F-c0b020cd3882 with the appropriate resource.

The singular route passes the resolved value to F-151ab4bfe553 with the initialized temporary. The nonsingular route constructs a second temporary through F-7afe554bcf62, obtains its value through F-44362605ab79, **rereads the count field**, and formats through F-1f62160dfd52. It then passes the second temporary to F-289ec4311c64.

A instead calls F-58b2e0e3c630 with field 0x030 and zero after temporary initialization. Its captured return selects singular versus nonsingular; the nonsingular argument is that captured return, not a repeated query.

Finally, F-44362605ab79 obtains the finished temporary value, F-ce41e65501f5 writes destination 0x0f8, and the output receives that address. F-289ec4311c64 receives the final temporary **after** this output write.

### Middle selectors

- **0x63ce, 0x63d0, 0x63d2:** write the same fixed text into 0x0f8 and publish its address.
- **0x63d4:** call F-c0c0b8633623, then F-19c0dbbb52a4, then perform that fixed-text operation.
- **0x63d6:** obtain and resolve a resource, then call F-8d9f1ddfe88d with destination 0x0f8, resource, and limit 0x300; publish the destination.
- **B and 0x63da:** clear output, then capture field 0x014. Attempt receiver-0x888 table queries at offsets 0x198, 0x19c, 0x190, and 0x194, stopping at the first nonzero result. Every attempt reloads the receiver field and its table. If all return zero, return 1 without a further local output write. Otherwise call F-5710a8628cba with the captured field and a fixed global operand; publish its result.
- **0x63f8:** publish zero if F-0f68fda32ac0 returns 100, otherwise one.
- **0x63f9:** test Alternate first. A match calls F-23e8d37d5f69 again, obtains F-320e2ff1af37’s result, stores it at 0x464, and publishes that field’s address. Otherwise reload Text for comparison. A Text match reloads the global byte-location pointer and follows the byte-text rule below; another mode returns 1 without writing.
- **0x63fa:** behavior is detailed separately below.
- **0x63fc:** reload Text for comparison; a mismatch returns 1 without writing. A match reloads the byte-location pointer and follows the byte-text rule.
- **0x63fd:** publish address 0x47c.
- **0x63ff:** call F-9e617bc68899 with object and zero. Call F-9d11b0902609 with object, the then-current scratch pointer, zero, and that result. Reload the scratch pointer afterward for F-44362605ab79 and publish its result.
- **0x6400:** if F-6d70e45e29c9 returns nonzero, refresh embedded object 0x8b8 through F-df2422ba76c2, F-eeb17361a033, F-46f0b3cb316e, F-289ec4311c64, and F-ccf4fcd3c34d, in that order. Then obtain its value through F-44362605ab79, pass destination 0x0f8 and that value to F-4796b29cca6e, and publish the destination.
- **C:** Alternate publishes address 0x73c; otherwise return 1 without writing.
- **D:** generate a 512-byte stack buffer through F-67e2444648ef, then apply the buffer-conversion rule.

The **byte-text rule** tests one byte: zero clears only the first byte at 0x0f8; nonzero writes the second fixed text there. Both publish address 0x0f8.

For **0x63fa**, the middle-word clear uses the shared-record pointer loaded at that branch. Next, receiver 0x88c and its table are loaded for offset 0x64; its result is stored in the last word of the record captured after common entry. Receiver and table are reloaded for offset 0x5c; that result is stored in the first word of the captured record.

Alternate then publishes the **captured** record address. Otherwise, comparison uses the **captured Text constant**. A mismatch returns 1 without writing; a match follows the byte-text rule using the **captured byte-location pointer**, while reading the byte’s value at that later time. The clear and the two result stores can therefore affect different records.

### Later selectors

| Selector | Behavior |
|---|---|
| 0x6402 | Generate stack content through F-5ead19dd7bbd and convert it. Call F-1b4d515699ed; if nonzero, append a fixed operand and that result through two ordered F-42999360227b calls. Publish 0x0f8. |
| 0x6403–0x6405 | Generate through F-18e5dd2f6899, F-8866e0a36a8f, or F-8478ef90aa4e respectively; convert and publish. |
| 0x6406 | Invoke receiver 0x430 at table offset 0xd4, then write a separate fixed text and publish 0x0f8. |
| 0x6407 | Store F-a1a61d2e50f9(object, zero) at 0x470, then zero at 0x474, then 22 at 0x478; publish 0x470. |
| 0x6408, 0x6409, 0x640b, 0x640c | Return 0 without a local output write. |
| 0x640a, 0x640d, 0x640e | Publish respectively F-d5f30f8a2bbb, F-1b4d515699ed, or F-75e44180aa7c applied to the object. |
| 0x6413 | A separate global byte gate selects address 0x0f8 without refreshing it, or zero. |
| 0x6427 | Text writes the second fixed text and publishes 0x0f8. Otherwise Special publishes field 0x49c; another mode publishes zero. |
| 0x6437 | Call F-eb288a1ea3b0 with object and output address; return 1 without a subsequent local output write. |
| 0x6443 | Delegate to F-3b3cfbffb479. |
| 0x6446, 0x6448 | Text resolves separate resources and publishes the resolved value; otherwise return 0 without writing. |
| 0x827b, 0x827c | Delegate respectively to F-63acd5195fcc or F-b8f698ce8fe1. |

The **buffer-conversion rule** calls F-39b7f876e51c with the stack buffer, destination 0x0f8, limit 0x300, and flag 1, then publishes the destination.

E publishes zero when its gate byte is zero; otherwise it publishes F-2ad72ea5283e’s result for the object. F delegates to F-5aab287484d7. These and the other direct delegation branches pass object, original representation, and output address, forwarding the return unchanged. Unmatched paths return 0.

## Side effects

Visible effects include dependency calls, output writes, object-buffer changes, cache updates, shared-scratch operations, and record writes. Dependencies may additionally change globals, receiver fields, tables, or aliased output storage.

Returned addresses may identify embedded storage, shared storage, fixed storage, or dependency-provided storage. No ownership transfer or caller-release obligation is established. Later operations may overwrite returned content.

Calls to F-289ec4311c64 and F-ccf4fcd3c34d establish explicit temporary-finalization operations, not general ownership guarantees. No rollback, failure normalization, or local recovery is visible.

## Dependencies

Opaque IDs identify dependencies throughout this contract. Resource-related paths ordinarily call F-9d0ecc5f6adf first, then F-c0b020cd3882 with its result and a resource operand.

Indirect dependencies are identified by receiver field and table offset. Repeated loads explicitly described above permit different receivers or targets on successive calls.

Actual calling conventions, hidden arguments, allocation behavior, failure signaling, exceptions, and ownership rules remain **documented_only**. Dependencies receiving stack storage must not retain it for later access if safe execution is required; compliance is unknown.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes dispatch reaches the named case and execution returns normally.

1. **Untouched output:** Early offset 0x00 with neither Null nor Value returns 1 without a local output write. Common entry effects still occur.
2. **Count accumulation:** With noninterfering dependencies returning zero then nonzero, offset 0x13 in Value produces one, selecting position 0 before position 1.
3. **Token mutation:** If intervening common-entry calls replace the global token, F-d08d3ca17b81 receives the replacement, not necessarily the initial query token.
4. **Split records:** If the record global changes after capture, 0x63fa clears the replacement record’s middle word but writes query results to, and in Alternate publishes, the captured record.
5. **Captured text state:** Changing the Text global or byte-location global after capture does not redirect 0x63fa’s comparison or byte address. It can affect 0x63f9 and 0x63fc, which reload them.
6. **Scratch replacement:** If a formatting or conversion dependency replaces the scratch global, the subsequent F-44362605ab79 receives the replacement pointer; identity with the earlier destination is not required.
7. **Receiver replacement:** If the first 0x63da query returns zero and replaces receiver 0x888, the second query uses the replacement and its table. A nonzero first result prevents all later queries.
8. **Status arguments:** A zero status at early offset 0x2f invokes F-9d0ecc5f6adf with zero, current Null, address 0x898, and offset 0x2f before resolving its resource.
9. **Read timing:** A nonsingular count route can format a later field value different from the value that selected that route.
10. **Record and stale buffer:** 0x6407 writes three consecutive words containing the dependency result, zero, and 22. A nonzero 0x6413 gate exposes 0x0f8 without locally refreshing its contents.

## Uncertainties

The following remain **documented_only**:

- Numeric values, equality, and relative ordering of symbolic constants.
- Machine-level signed comparison and overflow semantics, including selector subtraction, addition of 2, and addition of 1.
- Exact signatures and significance of the unusual four-argument resource-context call.
- Resource contents, format syntax, encoding, buffer capacities, and termination guarantees.
- Dependency behavior on invalid state, failure, nonlocal exit, or retained stack addresses.
- Aliasing effects, synchronization, reentrancy, pointer validity duration, and ownership.

The 512-byte source buffer and destination limit 0x300 are distinct facts; neither establishes destination capacity or safe termination.

## Evidence

The supplied listing supports the branch structure, four-byte field indexing, explicit writes, call order, captured-versus-reloaded globals, receiver reloads, indirect-table offsets, and forwarded returns described here.

The dependency mapping places the unusual four-argument call at F-9d0ecc5f6adf, not F-c0b020cd3882 as stated in the feedback. The latter receives that call’s result and a resource operand.

The listing’s type-recovery warning limits confidence in higher-level types and signatures. No independent implementation inspection, runtime execution, or runtime tests were performed. All examples are proposed observations derived from static evidence.
