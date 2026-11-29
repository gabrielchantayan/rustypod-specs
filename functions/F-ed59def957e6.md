<!-- Trusted provenance: F-ed59def957e6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ed59def957e6

## Purpose

F-ed59def957e6 dispatches a named database-control request. Observable outcomes include immediate state changes, execution-program construction, result-metadata construction, diagnostics, delegation, and cleanup.

Program construction is not execution. The supplied static representation does not establish that constructed instructions execute, produce rows, reclaim storage, or modify database files.

This contract distinguishes established caller behavior from inferred intent and unavailable dependency behavior. **documented_only** identifies behavior that cannot be resolved from the supplied representation.

## Interface

The function accepts five arguments and exposes no explicit return value:

1. A writable request-context pointer.
2. An opaque 32-bit request token supplied to resolution.
3. A 32-bit pointer-like request descriptor, supplied to resolution and later read at byte offset 4.
4. An opaque 32-bit value token.
5. A 32-bit conversion selector: zero selects F-e7c4e7dd076d; nonzero selects F-1983453691c7 with an unavailable fixed format object.

Pointers and ordinary words are represented as 32 bits. Particular operations use signed 32-bit integers, unsigned 32-bit integers, 16-bit flags, or bytes. Portability to other widths is not established.

### Required storage

Offsets below are byte offsets.

| Object | Observed layout |
|---|---|
| Request context | 0: connection pointer; 12: execution handle; 72: workspace count |
| Connection | 0: word supplied to directory validation; 4: signed database count; 8: database-array pointer; 12: flags; 28: completion/safety-state byte; 29: temporary-storage mode; 30: page-size marker; 31: default locking mode; 32: default journal mode; 33: default vacuum mode; 36: requested page size; 308: collation-chain head |
| Database record, stride 24 | 0: name pointer; 4: database handle; 9: safety byte; 20: schema pointer |
| Schema | 16: table-chain head; 89: encoding byte; 90: 16-bit flags; 92: cache-setting word |
| Table | 4: column count; 8: column-array pointer; 16: index-chain head; 20: root identifier; 36: foreign-key-chain head |
| Column record, stride 20 | 0: name; 4: default-expression pointer; 8: type pointer; 16: not-null byte; 17: primary-key byte; 19: hidden byte |
| Index | 0: name; 4: component count; 8: 4-byte column-number array; 16: table pointer; 20: root identifier; 24: uniqueness byte; 32: next index |
| Foreign key | 4: next node; 8: referenced-table name; 16: component count; 20: mapping-array pointer |

A foreign-key mapping occupies 8 bytes: local column number, then referenced-column-name pointer. Database handles contain, at offset 4, a pointer to a container whose first word is the pager pointer. Schema table-chain nodes and collation-chain nodes expose a next pointer at offset 0 and a payload pointer at offset 8; the collation payload’s first word supplies its name.

Reached pointers, indices, arrays, counts, and links must be valid for the accesses described. Null checks are selective. Several paths dereference database handles without checking them.

Outputs are storage writes, dependency calls, diagnostics, and constructed program data—not a returned status. Allocation-failure reporting and diagnostic storage are **documented_only**.

## Behavior

### Entry, authorization, and observation order

The entry connection pointer is captured before F-5e8b6662a85b. Its result is written to context offset 12, including zero; zero returns immediately.

Otherwise, workspace count becomes 2. F-9c6e06f5ecb8 resolves a signed database index and name token. A negative index returns. The selected database-record address is captured using the then-current database-array base and 24-byte stride. Index 1 additionally requires F-8cfb1bbdce2a to return zero; failure returns.

The name token is converted through F-e7c4e7dd076d. A null result returns. Value conversion follows using the selector described above.

F-0055bebe0706 receives the context, action 19, converted name, converted value, and either null for index 0 or the selected record’s then-read name. Nonzero authorization selects cleanup without ordinary completion.

Request comparisons use F-e6db2171781a; zero selects a match. Case sensitivity and other equivalence rules are unknown.

Captured pointers remain captured across calls. Other accesses reread storage: database loops use live signed counts and often live array bases; metadata loops reread counts, fields, and links. Linked traversal usually reads the next link after construction calls. No dependency is assumed to preserve globals, context pointers, arrays, or metadata. Consequently, traversal order does not imply a collection snapshot.

### Cache, page size, and capacity

**`default_cache_size`.** F-10ba02f1ed27 must succeed before F-4972fa49e746 registers the database.

For a query, the caller declares one column named `cache_size`. After the column-name metadata call, it captures a global template-source word. It then reads the current workspace count, adds 2, writes the count, and passes the previously captured word to F-d92e1bb371e9 to install seven entries. Database and 2000 operands are patched afterward. The template source is not reread after the workspace write; aliasing can make that distinction observable.

For a supplied value, F-b902b5c89b26 supplies a signed word, negated if negative. Update instructions are constructed before schema offset 92 is written. F-50de58a8a319 then receives the selected record’s subsequently read handle and setting. Negating −2,147,483,648 has no established portable result.

**`page_size`.** The selected handle is captured before optional conversion. A query calls F-a07c7b917f8f with the context and request label. A setter converts the value, writes connection offset 36, and calls F-6ab8cec4fac2 with the captured handle, converted word, and `0xffffffff`. Status 7 sets connection byte 30 to 1; other statuses do not explicitly change it.

**`max_page_count`.** The handle is captured before conversion; the default operand is zero. For a nonnull handle, F-0b4658e20c99 precedes pager acquisition. A positive signed operand is written at pager offset 80. F-f3192f39e4f6 and F-96dd78c4ca33 follow. F-a07c7b917f8f is called afterward, including when the handle was null.

**Unavailable cache-setting request name.** Preparation is required. A setter converts and conditionally negates the value, writes schema offset 92, and calls F-50de58a8a319. A query calls F-a07c7b917f8f with `cache_size`. The dispatch spelling is **documented_only**.

### Locking and journaling

A descriptor is treated as unqualified when its word at offset 4 has no set bits other than possibly bit 0. This field can be reread at separate decision points.

**`locking_mode`.** Missing or unrecognized values select −1; `exclusive` selects 1; `normal` selects 0.

An unqualified −1 request reads connection byte 31. Otherwise, an unqualified request calls F-36f4d8c04634 on pagers for database indices starting at 2, using live loop bounds and array reads, then writes the requested mode’s low byte to connection byte 31. The selected record’s pager is subsequently passed to the same dependency. Result construction selects `exclusive` only for result 1; every other result selects `normal`.

**`journal_mode`.** A text-table base is captured after the request comparison, before value-length calculation, and retained for the response lookup.

A supplied value’s length comes from F-1cb585febd84. F-abcb7c332db0 compares candidates at indices 2, 1, and 0, stopping at a match. Missing or unmatched values select −1. Candidate contents, comparison rules, and actual table extent are unknown.

An unqualified −1 request reads connection byte 32. Otherwise, an unqualified request traverses databases starting at index 1. Nonnull handles receive pager-byte-24 writes only for nonnegative modes. Connection byte 32 is then written. The selected pager is passed to F-5c4fede89f8c.

After result-metadata calls, the resulting unsigned word indexes the captured text table without a visible bounds check.

### Vacuum controls

**`auto_vacuum`.** The selected handle is captured before preparation and value comparisons. Preparation failure selects cleanup.

Two unavailable strings select 0 and 1. `incremental` retains the entry-initialized mode 2. Other values undergo numeric conversion; unsigned results greater than 2 become zero, including negative signed results interpreted as unsigned.

Connection byte 33 is written before F-cf5d64798e84 receives the captured handle and mode. A zero dependency result with mode 1 or 2 installs six template entries, patches database operands and mode minus one, then registers the database. A query calls F-3f6a3abf1d81 for a nonnull captured handle before scalar-response construction.

**`incremental_vacuum`.** After preparation, the operand defaults to 2,147,483,647. Only successful F-9647f90132cc parsing with a positive signed 32-bit result replaces it.

F-274b53956040 precedes construction carrying the limit, register 1, database index, result register, `0xffffffff`, and a saved instruction address. The saved instruction is patched using the current construction position. A bounded reclamation loop is inferred intent; execution semantics are **documented_only**.

### Temporary storage and safety

**`temp_store`.** A query requests scalar construction. For a setter, the first unsigned byte is promoted and 48 subtracted. The represented signed comparison accepts any difference below 3, including negative differences for bytes below `0`. That difference is assigned to an unsigned 32-bit mode. Otherwise, an unavailable string selects 1, `memory` selects 2, and other strings select 0.

The connection pointer is reread from the context. If its byte 29 differs from the full mode word, F-28d84eedeb6a is called. Only zero permits writing the mode’s low byte to that captured connection, even if the call changes the context’s connection pointer.

**`temp_store_directory`.** The global-storage base is captured after request comparison; its directory slot is at offset 16.

A query uses a separately evaluated global-slot presence check. If nonnull, metadata is constructed; the string operand is then read through the earlier captured base. The operand need not equal the pointer tested for presence.

For a nonempty supplied value, F-995040342595 receives:

- The word read at offset 0 of the entry-captured connection.
- The converted value pointer.
- Mode 1.

The connection word is read when validation is invoked, after the nonempty-value check—not at function entry. Zero validation emits `not a writable directory` and selects cleanup. An empty value bypasses validation.

For an accepted value, byte 29 of the entry-captured connection is read. If below 2, F-28d84eedeb6a is called and its result ignored. The old directory pointer is then read through the captured global base and passed to F-94cb53877c15. After that call, the supplied value’s first byte is reread. Empty stores null; nonempty stores the value pointer and excludes it from final value cleanup. The global base is not refreshed.

**`synchronous`.** Preparation is required. A query requests scalar construction. For a setter, zero connection byte 28 emits a safety-level diagnostic but still reaches ordinary completion. Otherwise, F-5629f8ce6df1’s byte result plus one is stored at selected-record offset 9 with eight-bit truncation.

### Delegation and metadata

F-1a12413a717b is consulted before the remaining built-ins. Nonzero means handled and selects ordinary completion.

`table_info`, `index_info`, `index_list`, and `foreign_key_list` require a supplied value and successful preparation. Failed object lookup constructs no object rows.

| Request | Established construction |
|---|---|
| `table_info` | Six columns; workspace 6. F-382bffe8f3c1 precedes column traversal. Nonhidden columns contribute dense visible ordinal, name, type pointer or unavailable fixed fallback, not-null byte, default text or null, and primary-key byte. The fallback’s contents are unknown; it is not established as an empty string. |
| `index_info` | Three columns; workspace 3. Each component contributes ordinal, stored column number, and name obtained through a 20-byte table-column record. No visible negative-column special case exists. |
| `index_list` | Successful table lookup is followed by F-9b3ea8470521 replacing the local execution handle. A nonempty index chain triggers three columns, workspace 3, and entries containing ordinal, name, and Boolean uniqueness. |
| `database_list` | Preparation, three columns, workspace 3. Ascending live traversal constructs record index, name, and F-8ed31dfa66be’s result only when the separately tested handle is nonnull. Later name and handle accesses are independent reads. |
| `collation_list` | No preparation call. Two columns; workspace 2. Dense ordinals and names follow linked order. |
| `foreign_key_list` | Successful table lookup is followed by replacement of the local handle through F-9b3ea8470521. A nonempty chain triggers five columns and workspace 5: foreign-key ordinal, component ordinal, referenced table, local column name, and referenced column name or null. |

`table_info` captures its starting column pointer and advances by 20 bytes while rereading the table’s column count. Default-expression storage at offsets 28 and 32 supplies the text operand and a second operand shifted right by one.

`index_info` captures its table pointer, but rereads component counts, column-number-array pointers, and table-column-array pointers.

Foreign-key component bounds and mapping pointers are reread. Each referenced-column-name pointer is captured before that component’s construction calls. Foreign-key ordinals advance for every node, even nodes with no components.

For `index_list` and `foreign_key_list`, the shared completion path checks the replacement handle for zero only after any nonempty-chain construction calls. Empty chains reach that check without declaring columns. No explicit caller write replaces context offset 12 with this local handle; the dependency’s contract remains unknown.

**`case_sensitive_like`.** A supplied value is converted through F-5629f8ce6df1, and its low bit is passed to F-a271fd44e6f2. A missing value constructs no response here.

### Integrity checks

`integrity_check` and `quick_check` require preparation, declare one `integrity_check` column, and initially set workspace to 6. The error limit defaults to 100; converted values below 1 also select 100. The request name’s first byte is captured before preparation.

Each database reached through ascending live-count traversal receives F-f9f8cdbaee8c, initial limit-related construction, and root traversal. Each table contributes its root identifier; each linked index contributes another.

Only a nonzero collected root count permits workspace expansion to at least root count plus 4, integrity-operation construction, passage of the database index’s low eight bits to F-d2aa1dc1574b, database-qualified diagnostic construction, and additional checking.

Additional checking also requires the captured name byte not to be lowercase `q`. A table must have a nonnull index chain before table/index checks are constructed. Missing-index-entry diagnostics are constructed while traversing that chain. Later entry-count diagnostic templates are installed only for indexes whose 32-bit offset-20 field is nonzero.

Thus, no collected roots means no integrity operation, qualified diagnostics, or additional cross-checks. Uppercase `Q`, if accepted by request comparison, does not take the lowercase shortcut.

After database traversal, a four-entry template is installed and patched using the negative error limit. Runtime success and limit semantics are **documented_only**.

### Encoding and header values

**`encoding`, setter.** The first database’s 16-bit schema flags permit the attempt when bit 0 is clear or bit 2 is set. Otherwise, it is ignored.

A captured table is traversed in 8-byte entries until the first word is zero. At each nonterminal entry, the represented F-e6db2171781a call exposes only the supplied value pointer; its other comparison operand is unavailable. A reliable name-to-code mapping cannot be specified.

A zero comparison result selects the current entry’s code low byte. Code zero becomes 3 when an external byte is zero, otherwise 2. The context’s connection, its database array, and the first schema are reread before writing schema byte 89.

The current entry’s first word is reread after the write. Nonzero selects shared completion; zero emits an unsupported-encoding diagnostic. Exhausting the table also emits that diagnostic. Mutation or aliasing can therefore produce both a write and a diagnostic.

**`encoding`, query.** Preparation precedes one-column construction. Entries are searched until the sentinel, comparing code bytes against encoding reached through freshly read context/connection/schema pointers. A match patches the string operand. No match leaves it unpatched; runtime meaning is unknown.

**`schema_version`, `user_version`, `freelist_count`.** Database registration occurs first. The converted request name’s first byte selects slot 0 for `s`/`S`, slot 1 for `f`/`F`, and slot 5 otherwise. The `f`/`F` path transforms the database operand to negative index minus one and forces a read despite a supplied value.

Reads install two template entries and one column named by the converted request. Writes install three entries and patch database operands, the converted 32-bit value, and the selected slot.

Unrecognized requests perform no additional request-specific construction.

### Completion and cleanup

Ordinary completion emits a terminal instruction. If the entry-captured connection’s byte 28 is nonzero, the caller captures connection flags, the selected record’s current handle and safety byte, and that handle’s pager-pointer container.

F-0b4658e20c99 is called before dereferencing the saved container. Pager updates then occur in this order:

1. Byte 11 becomes true if captured safety is 1 or the tested pager byte 15 is nonzero.
2. Byte 12 becomes true only if safety is 3 and its separately tested byte 15 is zero.
3. Byte 13 becomes 3 for captured flag `0x10000`, otherwise 2.
4. True byte 11 causes byte 17 to be cleared.

F-96dd78c4ca33 follows.

Cleanup-only exits skip terminal construction and synchronization. Cleanup calls F-94cb53877c15 first for the name, then for the remaining value pointer. No rollback is visible.

## Side effects

Immediate effects include context writes, connection defaults, schema cache and encoding writes, pager updates, global directory replacement, diagnostics, and program construction.

Directory installation establishes a caller-side transfer: the converted pointer is stored globally and omitted from final value cleanup. It does not establish the full ownership contract. Dependencies may retain, copy, consume, release, or mutate supplied storage; none is assumed.

Captured pointers can become stale across dependency calls. Comprehensive bounds checking, cycle detection, and safe concurrent mutation are not established. Calls associated with pager entry and exit do not prove broader synchronization guarantees.

## Dependencies

Opaque IDs identify caller-observed roles, not complete callee contracts:

- Resolution and conversion: F-9c6e06f5ecb8, F-e7c4e7dd076d, F-1983453691c7, F-e6db2171781a, F-abcb7c332db0, F-1cb585febd84, F-b902b5c89b26, F-9647f90132cc, F-5629f8ce6df1.
- Preparation, authorization, diagnostics, cleanup: F-8cfb1bbdce2a, F-10ba02f1ed27, F-0055bebe0706, F-2022b0f73f3b, F-94cb53877c15.
- Handles and construction: F-5e8b6662a85b, F-9b3ea8470521, F-6f2595a8254b, F-b3011fb31d40, F-4972fa49e746, F-d92e1bb371e9, F-887ba2404a49, F-2ea344827b50, F-211638bb75da, F-0b0cd8d831b7, F-846ab024c9ec, F-a2b3e96577b2, F-7388938c415f, F-2b905b6e3991, F-2f5fbad4fdef, F-d2aa1dc1574b.
- Database and pager operations: F-50de58a8a319, F-6ab8cec4fac2, F-0b4658e20c99, F-96dd78c4ca33, F-f3192f39e4f6, F-36f4d8c04634, F-5c4fede89f8c, F-cf5d64798e84, F-3f6a3abf1d81, F-274b53956040, F-a07c7b917f8f.
- Lookup, validation, delegation, and checking: F-4e77314e8c36, F-cf5dd1ff88c3, F-382bffe8f3c1, F-8ed31dfa66be, F-28d84eedeb6a, F-995040342595, F-1a12413a717b, F-a271fd44e6f2, F-f9f8cdbaee8c, F-1c9f09828fb2, F-60262630b470.

## Acceptance examples

These are conditional static criteria, not executed tests.

- Initial handle creation returning zero writes zero at context offset 12 and prevents resolution.
- Authorization rejection causes name-then-value cleanup without ordinary completion.
- If a `default_cache_size` workspace write aliases and changes the global template-source slot, F-d92e1bb371e9 still receives the word captured before that write.
- Page-size conversion changing the selected record’s handle does not change the handle supplied to F-6ab8cec4fac2.
- Failed, zero, or negative incremental-vacuum parsing selects 2,147,483,647; this does not establish runtime reclamation behavior.
- With stable metadata, hiding the middle of three table columns yields visible ordinals 0 and 1. A null type selects the fixed fallback address; no particular fallback text is required.
- Nonempty directory validation receives the current offset-0 word from the entry-captured connection, even if an earlier call changed that word. Empty input skips validation.
- A nonempty `index_list` chain with replacement handle zero still causes construction calls before the shared zero check.
- Zero collected integrity roots prevent the integrity operation and additional diagnostics. With nonzero roots, an index whose offset-20 word is zero receives no entry-count diagnostic template.
- Encoding comparison returning zero can cause a write followed by a diagnostic when the post-write sentinel reread is zero.
- A journal response index outside 0–2 is not visibly rejected; valid response-table access remains a precondition.
- An accepted nonempty directory pointer is stored through the captured global base and omitted from final value cleanup.

## Uncertainties

**Established static evidence:** explicit widths, offsets, branch gates, captures, rereads, call ordering, storage writes, construction operands, and cleanup calls.

**Inferred intent:** database-control compilation, deferred result production, pager policy, integrity verification, and bounded incremental reclamation.

**documented_only:** unavailable fixed strings and fallback contents; template contents and instruction semantics; journal-table extent; the encoding setter’s missing comparison operand; scalar-response contents; conversion overflow; allocation failures; ownership beyond explicit caller actions; dependency mutation; concurrency; and actual execution results.

Some represented calls have inconsistent apparent argument counts or use an additional word from a wider represented return. Their actual ABI is unresolved. Signed overflow, overflowing address arithmetic, invalid indices, malformed pointers, and cyclic structures have no established safe behavior.

## Evidence

This contract is grounded in explicit operations and control-flow relationships in the supplied static representation. Prior prose, comments, feedback, and conventional meanings of request names are not independent evidence.

No runtime tests have been performed. Acceptance examples describe conditional caller behavior, not observed execution.
