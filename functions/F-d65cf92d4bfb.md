<!-- Trusted provenance: F-d65cf92d4bfb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d65cf92d4bfb

## Purpose

F-d65cf92d4bfb performs an ordered prefix of indirect invocations and memory transactions, then enters an unconditional repeating sequence. The supplied static representation contains no normal return path.

Its established behavior is an access-and-invocation trace, not a conventional buffer operation, object constructor, device reset, or operating-system request. Symbolic labels and repeated clearing do not establish those interpretations.

This contract distinguishes:

- **Established static evidence:** represented accesses, value transformations, and ordering.
- **Inferred intent:** possible explanations, not acceptance requirements.
- **documented_only:** unresolved behavior for which no implementation guarantee is justified.

Every later effect is conditional on earlier accesses completing and earlier dependencies returning. No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the visible body. |
| Second | 32-bit opaque value | No explicit use in the visible body. |
| Third | Pointer-shaped value addressing 16-bit elements | Numeric address operand and direct halfword-store destination. |
| Fourth | 16-bit opaque value | Repeated opening halfword-store value. |

In this contract, **P** is the numeric address supplied by the third argument, and **V** is the fourth argument’s 16-bit bit pattern.

The first two arguments are not established as irrelevant to the actual entry convention: unresolved invocations may consume machine state not expressed as ordinary arguments.

### Additional incoming state

The represented entry also depends on:

- An incoming 32-bit register-like value, shifted left by four for the first invocation.
- An incoming signed 16-bit register-like value, shifted left by five for opening stores.
- An incoming link/control value used to form the first invocation target.
- Global and fixed-address storage.
- Memory reachable through computed numeric addresses.
- Primary and secondary dependency results.

Consequently, the four explicit arguments are not a complete standalone interface.

### Outputs and prerequisites

No scalar return value, status result, ordinary completion, or error-reporting interface is represented.

No null, bounds, range, or alignment checks precede the visible accesses. Each reached address must support its represented access width for execution to continue normally.

P is not established as the base of a conventional array. Accesses use numeric multiples such as 2P, 64P, and 128P, rather than merely offsets within an object at P. A valid two-byte object at P alone is insufficient.

## Behavior

### Widths, arithmetic, and notation

The representation uses 8-bit byte accesses, 16-bit halfword accesses, 32-bit word accesses, and 32-bit address-like operands. Some invocations produce a 64-bit carrier whose lower and upper 32-bit components are consumed separately.

Narrowing to a halfword retains the low 16 bits; narrowing to a byte retains the low eight bits. Explicit unsigned right shifts are logical.

Address scaling is finite-width arithmetic, not unbounded mathematical multiplication. Where examples use wraparound, they explicitly assume 32-bit bit-vector arithmetic. Signed overflow and signed left-shift semantics remain **documented_only**; this contract does not turn uncertain signed expressions into unconditional modular guarantees.

The following neutral storage labels identify observations without assigning operational meaning:

| Label | Role in the represented behavior |
|---|---|
| **G** | Initial 32-bit global supplying clearing destinations. |
| **R** | Distinguished global explicitly assigned zero five times. |
| **S** | Later global assigned zero twice and read at separately timed points. |
| **A** | Global supplying numeric destinations or address operands. |
| **T** | Global receiving a dependency result logically shifted right by eighteen. |

These labels do not establish separate, nonoverlapping objects. Except where an access width is explicit, the underlying declaration and storage width of symbolically referenced globals remain unresolved.

### Opening invocation boundary

Four indirect invocations precede the opening stores.

The first receives 2P and the incoming 32-bit register-like value shifted left by four. Its target depends on the incoming link/control value. The second has no explicit arguments in the representation. The third receives 2P in both represented argument positions. The fourth again has no explicit arguments.

“No explicit arguments” does not establish that an invocation consumes no machine state.

### Opening halfword transactions

After those four invocations return, eighteen halfword stores occur without an intervening invocation:

- The first pair writes V at 2P, then the narrowed incoming signed state shifted left by five at P.
- The next pair writes V at 128P, then the same narrowed incoming-state value at 64P.
- Three further pairs write V at 128P, then the low 16 bits of P shifted left by seven at 64P.
- Four final pairs write zero at 128P, then that same narrowed shifted-P value at 64P.

The **expression-specific subsequence** targeting 128P therefore consists of four V stores followed by four zero stores.

That is not necessarily the complete trace at the resulting numeric address. P, 2P, 64P, and 128P may coincide, including through finite-width wraparound. At P equal to zero, all eighteen opening destinations coincide. Neither repeated writes nor aliasing may be erased by reporting only final memory contents.

### Three observations of G and six clearing stores

After the opening group, G is read **three separate times before the first clearing store**:

| Observation order | Subsequent use |
|---|---|
| First | Retained for the final four clearing destinations. |
| Second | Determines the second clearing destination, scaled by 32. |
| Third | Determines the first clearing destination, scaled by 64. |

Let these observations be G₁, G₂, and G₃ in read order. Six zero-valued halfword stores then target, in store order:

| Store | Numeric destination |
|---|---|
| First | 64G₃ |
| Second | 32G₂ |
| Third | 1,048,576G₁ |
| Fourth | 524,288G₁ |
| Fifth | 1,048,576G₁ |
| Sixth | 524,288G₁ |

There are no intervening represented dependency invocations within these reads and stores. Nevertheless, the three reads are distinct observations; replacing them with one read is not the represented access trace. Equality of their values requires an additional stability assumption.

R is then assigned zero.

### Early invocation chains and halfword transactions

Further invocation chains use zero arguments, retained results, shifted results, and both components of 64-bit carriers. R receives two additional zero assignments during these chains.

A substantial middle region derives halfword destinations from dependency results. Visible address forms include:

- Twice a computed numeric address.
- The computed address itself.
- That address plus its low 24 bits shifted right by fourteen.
- The address multiplied by 256.
- A dependency-produced offset added to that scaled address.

The extracted offset ranges from zero through 1,023. When its underlying address was formed by shifting a 32-bit result left by sixteen, a 32-bit bit-vector interpretation restricts the offset to multiples of four from zero through 1,020.

Several groups have two stores before an invocation boundary and additional stores after the dependency result returns. Their values include zero, retained halfwords, narrowed shifted address fragments, and a masked bit field.

For addresses with sixteen low zero bits, narrowing an additional left shift by eight or ten to a halfword yields zero under bit-vector arithmetic. The corresponding scaled addresses need not themselves be zero.

One stored field is formed by masking a retained 32-bit quantity, shifting it right by twenty, shifting left by fifteen, and narrowing to 16 bits. Only bit twenty of the retained quantity survives; the resulting halfword is zero or 0x8000.

The later part of this region also writes narrowed dependency results through a low-24-bit-derived address, repeatedly writes through another retained address, and clears two larger scaled destinations twice each. These stores precede the fourth zero assignment to R.

### Literal zero-address group and secondary-result stores

A subsequent invocation sequence operates on explicitly zeroed address-forming quantities. Under the literal represented data flow, the following group attempts twelve zero-valued halfword stores at numeric address zero, with no intervening invocation inside the group.

This is not a null check or a request to omit the stores. Whether address zero is writable, special, unmapped, or evidence of incomplete recovery is **documented_only**.

R receives its fifth explicit zero assignment after this group.

Further invocations return pointer-shaped primary or secondary results. The function writes zero halfwords at those numeric addresses and their doubles. Several groups repeat the doubled-address/direct-address pair. No ownership or lifetime guarantee accompanies these returned addresses.

S is then explicitly assigned zero through a zero-valued expression.

### Byte-selected transactions and word fields

The subsequent prefix repeatedly reads an unsigned byte as a numeric destination selector and writes at that selector plus seventeen. Such a destination lies from numeric address 17 through 272 inclusive. No record-size multiplication is applied to the selector.

Selector-source addresses vary: they include computed bases plus one, scaled operands plus one, retained dependency-result derivatives, and ultimately numeric address one.

Written bytes include zero, the low byte of a word load, narrowed shifted dependency results, and bits obtained by logically shifting retained words right by twenty-two. A word load followed by byte narrowing remains a word read; it is not equivalent to reading only one byte.

Many transactions alternate:

- A selected byte write using a word-derived value.
- An intervening invocation chain.
- A fresh selector read and selected zero-byte write.
- Another invocation chain before the next transaction.

A selector read after calls is not interchangeable with the preceding selector observation. Calls may change the selector storage.

Word fields are read or written at scaled numeric operands plus twenty, with scaling factors including four and sixteen and, in later cases, larger powers of two. Values include zero, retained operands, scaled addresses, shifted results, and words loaded elsewhere.

Some direct byte updates use a full computed base plus seventeen or plus one rather than a byte selector. In paired updates, the plus-seventeen store precedes the plus-one store.

### Ordered late observations of S, A, and fixed storage

The following ordering is established independently of unknown dependency semantics.

**Earlier observation of A.** During the long byte-selected region, A is observed and retained as a numeric value. Zero is written directly at that retained value plus seventeen. After intervening invocation chains and another word-to-selected-byte transaction, a byte is read at twice the **retained** A value plus one; zero is then written at that byte selector plus seventeen. This later selector access does not freshly read A.

**Retained observation of S before a chain.** Later, immediately after a word-field write derived from a two-component dependency result, S is read and retained. A dependency chain follows. A word field selected by a later result receives the retained S value shifted left by five. The represented function does not reload S for that store.

**The byte transition from eight to five.** At a retained computed base:

| Relative order | Established operation |
|---|---|
| Before the transition | Read a word at the base and form its left shift by ten. |
| First transition | Store byte value eight at base plus seventeen. |
| After eight, before the next invocation | Read a word from numeric address 0x44; pass it with the shifted value to a dependency. |
| Between transitions | Execute the represented dependency chain. |
| Second transition | Store byte value five at the same retained base plus seventeen. |
| After five, before the next invocation | Read a **new** word from numeric address 0x44; pass it with a shifted dependency result to another dependency. |

The two fixed-address reads are separate observations on opposite sides of intervening calls and the second byte assignment. Their values need not match. Eight and five are distinct state transitions, not merely a final value of five.

**Later reset and retained observation of S.** Following additional word, byte, and pointer-shaped transactions, S is assigned zero a second time. A dependency chain runs, then a word field receives zero. Only **after that word store** is S read again and retained. Another dependency chain follows before that retained observation is narrowed for a byte store.

**Fresh observations of A around that retained S value.** After the second chain just described, A is freshly observed to select the direct destination A plus seventeen for the low byte of retained S. Further invocations consume retained-S-derived arguments. A is then freshly observed again, and the low byte of retained S shifted right by twenty-two is written at this newer A value plus seventeen.

After another invocation chain, a word is read at 64 times the **second retained A observation**. That word supplies both a word-field destination operand and its stored value. S is then freshly read to form a separate destination scaled by 33,554,432; that destination is retained across another invocation chain before receiving the retained word.

Thus neither S’s explicit zero assignments nor earlier A observations may replace these later reads.

**Further fixed-address reads.** Later still, a fresh word read from numeric address 0x44 supplies a word store at a dependency-result-derived destination scaled by eight plus twenty. After an intervening invocation chain, another word is read at a separately derived offset plus 0x44 and copied into another word field. These are distinct from the two fixed reads surrounding the eight-to-five transition.

### Pointer-shaped layouts and terminal preparation

Some later transactions read words at offsets zero and four from a computed base and pass base plus twelve to dependencies. These offsets establish access layout only, not a complete object type.

T receives a 32-bit dependency result logically shifted right by eighteen. The assigned value is therefore between zero and 16,383 inclusive. This assignment alone does not establish a processor exception or operating-system call.

Additional calls, selected zero-byte writes, and word-field writes follow. Immediately before repetition, the function reads an unsigned byte at numeric address one and writes the low byte of a dependency result shifted left by two at selector plus seventeen.

### Unconditional repetition

Each iteration contains an invocation chain, a fresh unsigned-byte selector read from numeric address one, a selected byte write at selector plus seventeen, and another invocation chain producing the next shifted argument value.

The first iteration writes bits twenty-two through twenty-nine of the retained pre-loop shifted result. Before the next iteration, the value used for that byte extraction is explicitly replaced with zero. Therefore all subsequent corresponding byte writes carry zero, provided execution continues.

The selector is re-read each iteration, so destinations may change. Invocation arguments continue to depend on newly obtained results and the latest selector.

No exit condition, iteration bound, or normal return is visible.

## Side effects

Observable effects comprise represented reads, repeated writes, global assignments, and ordered indirect invocations. Reducing this behavior to final memory contents loses required distinctions.

No general preservation guarantee applies to globals, argument-reachable storage, or returned addresses across calls. Retaining an observed value and freshly reading its source later are different behaviors.

No explicit allocation, release, locking, rollback, or ownership transfer is identifiable in the direct operations. Dependencies may perform any of these; their behavior is unknown.

No transactional or recovery protocol is represented. An invalid access or nonreturning dependency can prevent all later effects. Hardware atomicity, volatility, concurrent observation, and memory-mapped-device behavior are not established.

## Dependencies

Only F-d65cf92d4bfb has a supplied verified identity.

For documentation:

- **F-000000000001** identifies the unresolved initial indirect invocation.
- **F-000000000002** identifies the remaining unresolved invocation sites collectively.

The second ID is a grouping handle, not evidence that those sites share one implementation.

Unknown properties include exact calling conventions, implicit inputs, result conventions, memory effects, global mutation, errors, nonreturn behavior, ownership, allocation, and release. Some sites visibly consume both 32-bit components of a 64-bit result carrier; those components must not be collapsed.

Neither dependency handle implies purity, preservation, or valid returned storage.

## Acceptance examples

These are conditional static consequences, not runtime observations.

1. **Expression-specific opening trace.** If the opening invocations and accesses complete, stores whose destination expression is 128P carry V four times, then zero four times. This is the complete numeric-address trace only if other opening destinations do not coincide with it.

2. **Opening aliasing.** At P equal to zero, all eighteen opening stores target numeric address zero. Reporting only the eight stores associated with 128P would omit ten reached stores.

3. **Distinct G observations.** If G’s three reads yield 1, 2, and 3 in read order, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. This assumes those observations and valid accesses, not an established mechanism for changing G.

4. **Signed-state narrowing.** With incoming signed state −1 and bit-vector shift interpretation, the opening shifted-state halfword is 0xFFE0.

5. **Selector boundary.** A selector value of 255 produces destination 272, not an inferred array-record address.

6. **Retained versus fresh S.** If a dependency changes S after its retained observation, the subsequent retained-S word store still uses the earlier value. A later explicit S read instead observes storage at that later point.

7. **A changes between observations.** If the two late A observations differ, the two retained-S-derived byte writes may target different addresses. Reusing the first A observation for both is not acceptable.

8. **Eight-to-five fixed reads.** If address 0x44 supplies different words before and after the intervening chain, the corresponding invocations receive their respective observations. Reusing the first fixed word is not acceptable.

9. **Literal zero-address group.** If reached in a permissive address space, the identified group attempts twelve zero halfword stores at address zero.

10. **Terminal transition.** If bits twenty-two through twenty-nine of the retained terminal value equal 0xA5, the first loop byte write carries 0xA5; later corresponding writes carry zero. Each uses a fresh selector.

11. **No ordinary completion.** If all dependencies return and all accesses continue completing, execution remains in the terminal repetition.

## Uncertainties

The following remain **documented_only**:

- Intended high-level operation and actual entry convention.
- Indirect target identities and semantics.
- Exact storage widths of globals without explicit declarations.
- Overlap among symbolic global locations.
- Address mapping, alignment, byte order, and special-memory behavior.
- Signed-overflow and signed-shift semantics.
- Lifetime and ownership of dependency-derived storage.
- Concurrency and external-mutation rules.
- Completeness of recovered control flow and function boundaries.

An initialization or reset interpretation is **inferred intent only**. It is not an acceptance requirement.

## Evidence

This contract rests exclusively on the supplied static representation. Established evidence includes access widths, three ordered initial-global observations, opening-store multiplicity and aliasing, retained versus fresh late-global reads, separate fixed-address reads surrounding the eight-to-five transition, two-component result usage, and unconditional terminal repetition.

The supplied material reports removed unreachable regions and overlapping global symbols. Those reports limit confidence in complete control-flow recovery and independent global-object identities.

No implementation inspection beyond the supplied material, dependency inspection, runtime execution, or runtime tests has been performed.
