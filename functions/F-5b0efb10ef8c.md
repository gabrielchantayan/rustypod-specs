<!-- Trusted provenance: F-5b0efb10ef8c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5b0efb10ef8c

## Purpose

F-5b0efb10ef8c dispatches on an input tag, invokes operation-producing dependencies, updates selected context bookkeeping, and returns a 32-bit identifier.

**Established static behavior:** Tag-dependent calls, recursive evaluation, field reads, context writes, temporary-identifier tracking, and return-value selection.

**Inferred intent:** The input resembles an expression node and the output object resembles an instruction builder. “Operand,” “marker,” “descriptor,” and “finalization” describe observed roles, not proven execution or resource-management semantics.

No runtime tests have been performed.

## Interface

### Arguments and result

| Argument | Contract |
|---|---|
| Context | Pointer to readable and, on applicable paths, writable context storage. |
| Input | Nullable pointer to a tagged, variable-layout record. |
| Requested result | Unsigned 32-bit value used as an operand or destination. |

The return is an unsigned 32-bit value. Most paths retain the requested result; specified paths replace it.

The function first reads context `+0x0c` as an output-object pointer. If zero, it returns zero without inspecting the input. Otherwise, null input selects tag `0x5c`.

### Directly accessed layouts

Pointers and ordinary words occupy four bytes in the supplied representation. Tags are bytes; input flags at `+0x02` are 16-bit values.

| Context offset | Use |
|---|---|
| `+0x00` | Handle passed to dependencies; also reread on specified paths |
| `+0x0c` | Output-object pointer |
| `+0x38`, `+0x3c` | Recorded argument count and associated base |
| `+0x50` | Identifier-resolution base |
| `+0x54` | Nesting counter |
| `+0x58`, `+0x5c` | Bookkeeping count and boundary |
| `+0x60` onward | Four-word, 16-byte bookkeeping records |
| `+0x188` | Enclosing-context pointer |

The output object’s first word and word at `+0x0c` are also read.

Input `+0x00` supplies the tag. Common child pointers occur at `+0x08` and `+0x0c`; other fields depend on the selected tag. Payload paths use pointer `+0x14` and unsigned packed length `+0x18`. Their length is the logical right shift by one; the low bit is ignored.

Except for explicit checks below, reached pointers, records, array elements, and dependency-accessed storage require valid lifetimes and sufficient readable or writable extent. There is no general bounds, alignment, null-pointer, recursion-depth, or layout validation.

## Behavior

### Entry and common completion

The output pointer is captured before input dispatch and normally reused throughout this invocation, even if a dependency changes context `+0x0c`.

Two 32-bit tracking slots begin at zero. Every normal path except the two explicit early-zero returns finishes with:

1. F-65af7db35d2d on the context and first tracking slot.
2. F-65af7db35d2d on the context and second tracking slot.
3. Return of the selected result.

Both calls occur for zero-valued slots. The second slot is consumed after the first call; dependencies receiving slot addresses can affect tracked values. “Return” in the branch descriptions below includes this common completion unless explicitly stated otherwise.

Unknown tags, including `0x49` and `0x54`, have no explicit branch action.

### Stored and resolved identifiers

| Tag | Behavior |
|---|---|
| `0x7f` | Select input word `+0x24` as the return value. |
| `0x11`, `0x6e` | If input `+0x28` is zero, call F-72d8ca91bae0 with context and input. Then read `+0x28` again and return it. |
| `0x56` | Recursively process child `+0x08` with the requested result; return the recursive result. |
| `0x95` | If signed input `+0x24` is negative, return the 32-bit sum of input `+0x28` and context `+0x50`. Otherwise call F-efaf7c9f6b38 with context, fields `+0x3c`, `+0x28`, signed `+0x24`, and requested result. The 16-bit flag mask `0x0200` is additional call-associated data. Return the dependency result. |

For `0x96`, a null input pointer at `+0x2c` causes F-2022b0f73f3b to report aggregate misuse with a location at input `+0x1c`. If reporting returns, retain the requested result. Otherwise, follow input `+0x2c`, read its array pointer at `+0x20`, and return the word at array offset `16 × input[+0x30] + 8`.

For `0x97`, follow input `+0x2c` and select a 24-byte record using its array pointer at `+0x10` and input index `+0x30`:

- If the followed object’s first byte is zero, return selected-record word `+0x10`.
- If its first and second bytes are both nonzero, call F-2ea344827b50 with operation `3`, object pointer field `+0x04`, selected-record word `+0x0c`, and requested result.
- If only its first byte is nonzero, use the `0x95` resolution behavior.

No index-range check is visible.

### Operand forms and input capture

For `0x3c`, `0x3d`, `0x4a`–`0x4f`, and `0x50`–`0x53`:

- Read and resolve child `+0x08` through F-79845591166a, exposing the first tracking slot.
- After that call, read and resolve child `+0x0c`, exposing the second slot.
- Call F-2ea344827b50 with the original tag, second resolved operand, first resolved operand, and requested result.

For `0x43`–`0x48`, F-3bcfcea2af23 receives the children at `+0x08` and `+0x0c`, with prepared-operand and tracking outputs. **After it returns, both child fields are read again** for F-d9864df88387. That call uses the original tag and prepared operand, with additional call-associated values comprising the prepared secondary operand, requested result, and `0x80`. Mutations made during preparation therefore affect the child arguments to emission.

Null input and tag `0x5c` call F-2ea344827b50 with operation `0x71` and operands zero, requested result, zero.

### Payload and unary forms

- **`0x7c`, `0x7d`:** Call F-46f768cd27ab or F-4f87d6c12f75, respectively, with captured output, payload pointer, shifted length, mode zero, and requested result.
- **`0x55`:** Inspect child `+0x08`. Child tag `0x7c` or `0x7d` selects its corresponding payload dependency with mode one. Otherwise obtain an identifier from F-e4b8d56f2a5d, store it in the first tracking slot, and call F-887ba2404a49 with operation `0x2f`, zero, and that identifier. Then reread child `+0x08`, resolve it through F-79845591166a using the second tracking slot, and emit operation `0x4f` through F-2ea344827b50 with resolved child, allocated identifier, requested result.
- **`0x7e`:** Subtract three from the shifted length in the represented 32-bit arithmetic. Call F-fff796fade0e with the output object’s first word, payload pointer advanced two bytes, and the derived quantity. Associate its result and sentinel `0xffffffff` with F-0b0cd8d831b7, operation `0x73`, signed derived quantity divided by two, requested result, zero. Signed division truncates toward zero.
- **`0x58`:** Call F-2ec6da92c04c with the current context handle and input. Afterward read payload pointer and packed length for F-0b0cd8d831b7, operation `0x58`, zero, requested result, zero.
- **`0x80`:** Call F-887ba2404a49 with operation `0x1a`, input word `+0x24`, and requested result. Reread packed length afterward; if its shifted value exceeds one, call F-2b905b6e3991 with captured output and `0xffffffff`.

### Normalization and bookkeeping

Tags `0x10` and `0x57` recursively process child `+0x08`, then call F-d2e6653e2302 with context and the recursive result twice.

If that dependency returns zero, emit the original tag and recursive result through F-211638bb75da, and return that result.

Otherwise:

- If recursive result differs from requested result, call F-887ba2404a49 with operation `8` through an output pointer **freshly read from context `+0x0c`**. Other operands are not explicit.
- Scan bookkeeping records with an advancing signed index while it is below the current signed context count at `+0x58`.
- On a fourth-word match with requested result, decrement and store the count. Read the formerly last record’s second, third, and fourth words, then copy its first word and those saved words into the matched record. Set `+0x5c` from the reduced count.
- Advance the index without rechecking the replacement record.

Emit the original tag and requested result through F-211638bb75da, and return the requested result.

For `0x1f`, recursively process the child; map data beginning at input `+0x14` through F-83d4d1c362b6; emit the mapped value plus `0x29` and recursive result through F-211638bb75da; then call F-607c57cec83e with that result and count one. Return the recursive result.

### Paired preparation: `0x3f`

Capture child `+0x08`, the array pointer reached through input `+0x10` then object `+0x0c`, and the array’s first word before preparation.

Call F-3bcfcea2af23 with the captured child and first array operand. Allocate two identifiers through F-e4b8d56f2a5d, in order. Emit the first prepared form through F-d9864df88387 with operation `0x48`, reusing the **captured** child and first operand, and associating the first allocated identifier and `0x80`.

After that emission, read the captured array’s fourth word. This read occurs **before** finalizing the second tracking slot. Finalize that slot, resolve the captured fourth-word operand through F-79845591166a into the same slot, and emit the second prepared form with operation `0x46`, the original captured child, that captured operand, and the second identifier.

Combine the allocated identifiers through F-2ea344827b50, operation `0x3d`, into requested result. Finalize both allocated identifiers in allocation order. Common completion still follows.

### Control-flow forms

For `0x41` and `0x42`:

- Emit `0x2f` with operands one, requested result, zero.
- Resolve child `+0x08` into the first tracking slot.
- Emit the original tag through F-211638bb75da and retain its return.
- Emit `0x29` with requested result, `0xffffffff`, zero.
- Patch the retained value through F-a2b3e96577b2 using output word `+0x0c` read after that emission.

For `0x40`, obtain a mode through F-687fc9ff063f with mode argument zero, then a descriptor through F-725887638d3e. Emit `0x2f`, resolve the child, emit `0x42`, emit `0x71`, and obtain a marker through F-7f44e0e8f855 with operation `0x5b`. Patch the `0x42` return against the current output word `+0x0c`.

If the mode equals one, emit `0x25` using the child operand, emit `0x2d` using input `+0x24`, zero, child operand, and obtain another `0x5b` marker. Patch the `0x25` and `0x2d` returns in that order.

Otherwise allocate an identifier into the second tracking slot. Call F-0b0cd8d831b7 with operation `0x55`, child operand, one, allocated identifier, with descriptor address and another value one as call-associated data. Call F-607c57cec83e for child operand and count one, then emit `0x7a` with input `+0x24`, zero, allocated identifier.

Both alternatives emit `0x29` with requested result, `0xffffffff`, zero; patch the first marker; then patch the alternative-specific retained result. Each patch target is separately read from output `+0x0c` at its call position.

### Enclosing-context operation: `0x30`

If context `+0x188` is zero, report the missing enclosing context through F-2022b0f73f3b. If it returns, return zero immediately, bypassing common completion.

If input `+0x28` equals four, emit `0x66` with zero operands. **After that call, reread context `+0x188`**, follow that newly read pointer, and read its word at `+0x18`. Call F-887ba2404a49 with operation `0x5b`, zero, that word. There is no second null check.

Otherwise call F-2ec6da92c04c, then read payload pointer, shifted length, and input `+0x28` for F-0b0cd8d831b7, operation `0x26`, `0x13`, that input word, zero.

### Indexed alternatives: `0x81`

Before obtaining an outer marker through F-bb6565faa675, capture the signed count and array pointer from the object at input `+0x10`: count at `+0x00`, array at `+0x0c`. Read child `+0x08` after the outer-marker call.

For a nonnull captured child:

- An unmapped dependency receives a stack-record address, captured child pointer, and `0x44`.
- Resolve that captured child through F-79845591166a using the first tracking slot.
- Store the resolver result at temporary-record `+0x24`, set its tag byte to `0x7f`, and set word `+0x28` to zero.
- Set a temporary wrapper’s tag to `0x44` and pointer `+0x08` to the temporary record.

The unmapped call resembles a copy operation, but copying, direction, and modified extent are **inferred, not established**.

Increment context `+0x54`. Iterate signed indices zero, two, four, and so forth below the captured count. Entries have 12-byte spacing. Without a child, select the current array operand directly. With a child, write that operand into wrapper `+0x0c` **before** obtaining each inner marker.

For each pair, obtain an inner marker through F-bb6565faa675; call F-458b2df3f5a7 with selected expression or wrapper, marker, mode eight; read and process the adjacent entry through F-c2e9c7166e37; emit `0x5b` with zero, outer marker, zero; complete the inner marker through F-2148ac0f693b.

Afterward, process input `+0x0c` through F-c2e9c7166e37 if nonnull, otherwise emit `0x71`. Complete the outer marker, then decrement context `+0x54`. An odd positive count still permits an adjacent-entry read beyond the counted elements.

### Descriptor and arguments: `0x94`, `0x98`

Capture the optional list pointer at input `+0x10` and context handle at `+0x00`. Obtain an initial count from the list, or zero when absent.

Call F-d92bc662c47a with captured handle, payload pointer, shifted length, initial count, and a configuration byte reached from that handle through pointer `+0x08`, then pointer `+0x14`, then byte `+0x59`.

With a list, reread and capture its 32-bit count, acquire a base through F-cb297b788d6f, and call F-c7c2b54bfe66 with list, base, mode one. Afterward:

- Signed count greater than one causes a 16-bit read of input flags `+0x02` and a test of bit `0x80`.
- Counts at most one skip that flag read.
- Regardless of that bit’s value, every positive signed count selects F-7865ae7332c5 to transform the descriptor.

Without a list, base and count remain zero.

Scan indices below both the signed captured count and 32. Every classification rereads the array pointer from captured list `+0x0c`, reads the entry operand at 12-byte spacing, and calls F-010c2096817e. A nonzero return sets the corresponding bit in a 32-bit mask.

After each classification, reread descriptor byte `+0x03`. If nonzero and no nonzero auxiliary value has been obtained, **reread the list’s array pointer and entry operand** for F-4290fdeada83. Do not reuse the classifier’s operand.

After scanning, reread descriptor byte `+0x03`. If nonzero, use the auxiliary value or, if zero, read current context `+0x00` and its word `+0x2c`. Associate this value and sentinel `0xfffffffc` with operation `0x0c` through F-0b0cd8d831b7.

Associate descriptor and sentinel `0xfffffffb` with operation `0x15`, mask, base, requested result. Call F-d2aa1dc1574b with the count’s low eight bits. For nonzero count, compare current context `+0x38` and count as signed values; if the former is smaller, write base to `+0x3c`, then count to `+0x38`. Finally call F-607c57cec83e with base and full count.

## Side effects

Observable effects include dependency calls, recursive calls, context writes, and dependency-visible temporary records. No rollback is established.

A dependency may change input, context, output, globals, or storage previously passed by address. Captured values remain captured; explicitly subsequent reads must observe subsequent storage contents. No global-preservation guarantee is assumed.

Identifier acquisition and finalization do not establish memory allocation, ownership transfer, or release. Temporary stack-record addresses are passed to dependencies; whether those dependencies retain them is unknown.

## Dependencies

All mapped dependencies are identified above solely by opaque IDs. Their implementations are unavailable. Their observed roles are:

- Operand preparation and resolution: F-79845591166a, F-3bcfcea2af23, F-d9864df88387.
- Emission and patching: F-887ba2404a49, F-0b0cd8d831b7, F-2ea344827b50, F-211638bb75da, F-7f44e0e8f855, F-a2b3e96577b2.
- Identifier and marker bookkeeping: F-e4b8d56f2a5d, F-65af7db35d2d, F-607c57cec83e, F-bb6565faa675, F-2148ac0f693b.
- Remaining mapped dependencies perform the branch-specific processing described above.

One additional dependency has no supplied opaque ID. Its established interface at this call site is stack-record address, captured child pointer, `0x44`; its copying role remains inferred.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Disabled output:** A zero output pointer yields zero without input inspection or finalization.
2. **Null input:** Requested result 17 produces operation `0x71` with zero, 17, zero, followed by both tracking finalizations, then returns 17.
3. **Full-width value:** Tag `0x7f` preserves stored value `0xf0000001`.
4. **Prepared-form mutation:** For `0x44`, changed child fields during preparation feed emission. For `0x3f`, changed child or first-entry fields do not replace the captured arguments.
5. **Temporary wrapper:** With a child under `0x81`, dependencies observe the resolver result at temporary `+0x24`, zero at `+0x28`, tags `0x7f` and `0x44`, and the current array operand at wrapper `+0x0c`.
6. **Flag-read boundary:** Stable descriptor-list count one skips the flag read; count two performs it. Both select transformation.
7. **Scan mutation:** If classification replaces the list’s array pointer, auxiliary acquisition uses the replacement array.
8. **Count boundaries:** Count 33 classifies only indices 0–31 but retains full count 33 for range bookkeeping. Count 256 passes zero to the eight-bit count dependency.
9. **Enclosing-pointer mutation:** If operation `0x66` replaces context `+0x188`, the following `+0x18` operand comes from the replacement object.
10. **Swap removal:** A matching last record moved into a matched slot is not rechecked at that index.

## Uncertainties

- **documented_only — ABI:** Additional call-associated values have incomplete recovered parameter positions and types.
- **documented_only — arithmetic and addresses:** Values and address calculations are represented at 32-bit width. No safe-address, overflow-trapping, or malformed-index guarantee is established. Tag `0x7e` does not clamp lengths below three.
- **documented_only — unmapped call:** Copying and memory-modification extent are unresolved.
- **documented_only — errors:** Reporting may return or transfer control elsewhere; only normal-return continuations are specified.
- **documented_only — lifetime and concurrency:** Ownership, retained pointers, synchronization, reentrancy, and global preservation are unknown.
- **Inferred intent:** Numeric operation codes do not establish execution semantics.

## Evidence

The supplied static representation supports the tag dispatch, field widths and offsets, capture-versus-reread distinctions, call ordering, direct writes, recursion, and return selection described here. A type-recovery warning limits confidence in reconstructed pointer types and complete dependency signatures.

No dependency implementations, authoritative layouts, runtime traces, or executed tests were supplied. Unresolved behavior is retained explicitly rather than replaced with assumed copying, preservation, ownership, or validation guarantees.
