<!-- Trusted provenance: F-9e7fb1df7d59; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9e7fb1df7d59

## Purpose

F-9e7fb1df7d59 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional loop. The supplied static representation exposes no normal return, completion result, or explicit error-reporting path.

Its established behavior includes halfword writes to numerically scaled addresses, repeated global clears, byte writes to destinations selected by byte loads, and word writes commonly using a twenty-byte displacement.

A low-level initialization or control purpose is **inferred intent**, not an established identity. Nothing supplied establishes that the accessed storage consists of ordinary objects, device registers, descriptors, or executable metadata.

This contract describes the supplied representation. Continued execution is conditional on every reached access and dependency completing.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption shown. |
| Second argument | 32 bits | No explicit consumption shown. |
| Third argument | 32-bit address of a signed 16-bit element | Direct write destination and numeric operand for address calculations. |
| Fourth argument | 16 bits | Payload for repeated opening halfword writes. |

For this contract, **P** means the numeric third-argument address and **V** means the fourth argument’s sixteen-bit pattern. These are documentation notation.

The absence of explicit uses of the first two arguments does not establish their irrelevance to an incompletely represented calling convention.

### Implicit inputs and shared state

Additional entry-state inputs include a control-address value, a 32-bit value shifted left four for the first call, and a signed 16-bit value shifted left five for early stores.

The following descriptive labels distinguish shared-storage roles without assigning domain semantics:

- **Opening global:** read three times before the first global-derived clear.
- **Phase-clear global:** repeatedly assigned zero between phases.
- **Auxiliary global:** written early, subsequently captured, cleared, and read again at distinct points.
- **Address-valued global:** independently read at several later points for destination calculations.
- **Result global:** receives an unsigned call result shifted right eighteen.

These labels do not establish independent, nonoverlapping storage. The supplied annotations warn of overlapping global symbols. Actual declarations and overlap relationships remain **documented_only**.

Execution also consumes memory contents, primary call results, paired results represented as 64 bits, and secondary machine-state results.

### Output, errors, and preconditions

No return value or normal completion path is exposed. If execution reaches the final loop and its operations continue completing, the function does not return.

Progress requires executable indirect targets and accessible destinations for all reached reads and writes. A valid pointer to one halfword at P is insufficient: addresses include numeric multiples of P, call-derived destinations, low-memory locations, and address zero.

No null, bounds, alignment, permission, or dependency-success checks are shown. Faults, invalid targets, and nonreturning dependencies may prevent further progress. No local recovery or rollback is visible.

## Behavior

### Width and arithmetic rules

Explicit memory accesses have widths of eight, sixteen, or thirty-two bits. Byte and halfword writes retain the low eight or sixteen payload bits. Unsigned byte loads produce values from zero through 255.

Paired call results expose low and high 32-bit components independently; their representation does not establish a true scalar 64-bit return convention.

Addresses are manipulated numerically. A destination of 64P is sixty-four times the numeric address, not sixty-four elements beyond P.

Where examples or arithmetic deductions require wraparound, they use a **conditional 32-bit machine-arithmetic model**, discarding overflow. Signed shifts and overflowing signed multiplications in the representation do not independently establish executable arithmetic semantics. Endianness and alignment requirements remain unknown.

Statements below preserve represented operation order. They do not establish hardware barriers or the relative machine order of multiple reads within one expression.

### Opening calls and halfword writes

Four indirect calls precede the first explicit store. The first receives twice P and the implicit 32-bit input shifted left four. The third receives twice P twice. The second and fourth expose no explicit arguments.

The opening writes occur in this order:

| Destination | Halfword payload | Repetition |
|---|---|---|
| 2P | V | Once |
| P | Implicit signed input shifted left five, truncated | Once |
| 128P, then 64P | V, then the same shifted implicit input | One pair |
| 128P, then 64P | V, then P shifted left seven and truncated | Three pairs |
| 128P, then 64P | Zero, then the same truncated shifted P | Four pairs |

All eighteen accesses are individually represented. Aliasing, device effects, faults, or external observation can distinguish repeated writes from a single final write.

### Three opening-global reads

The opening-global clearing phase uses **three separate 32-bit reads**, not one common captured value.

Let **G₁**, **G₂**, and **G₃** denote their respective observations:

1. The first read captures G₁ for the later million-scale destinations.
2. The second read captures G₂ through the destination calculation scaled by 32.
3. The third read supplies G₃ for the destination scaled by 64.

All three reads precede the first clearing store. The halfword clears then occur at:

| Order | Numeric destination |
|---:|---|
| 1 | 64G₃ |
| 2 | 32G₂ |
| 3 | 1,048,576G₁ |
| 4 | 524,288G₁ |
| 5 | 1,048,576G₁ |
| 6 | 524,288G₁ |

The final four stores reuse the first captured value. The second destination retains the calculation from the second read. Neither is recomputed from the third observation.

There is no intervening explicit dependency call among these reads, but equality still requires a stability assumption about the storage and environment. A model must not collapse the reads merely because they reference the same global.

The phase-clear global is then assigned zero. Further zero assignments occur between subsequent call and write phases.

### Call-derived halfword phases

Early call groups pass zeros, shifted primary results, and low/high paired-result components to later dependencies. No visible predicate accepts or rejects a result.

A substantial halfword phase derives addresses from high result components shifted left sixteen. Its recurring access relationships include:

- A write at twice a derived address.
- A write at that address plus its masked low twenty-four bits shifted right fourteen.
- Another write at the doubled address.
- A write directly at the derived address.
- Later writes at 256 times a derived address, sometimes with a call-produced displacement added.

Payloads include zero, truncated shifted addresses, and captured halfwords from preceding groups. Some groups place two writes before further calls and a later write after them; these are not atomic updates.

Under the conditional 32-bit model, an address formed by shifting left sixteen has sixteen low zero bits. Shifting such an address farther left and truncating to a halfword can therefore produce zero despite a nonzero full expression. A masked field subsequently shifted into bit fifteen can instead yield either zero or 32,768 after halfword truncation.

Near this phase’s end, an address is formed by masking a derived address to twenty-four bits and shifting right eight. Writes through that address are followed by repeated paired stores, scaled clears, and another phase-clear-global assignment.

A subsequent phase fixes address-forming quantities to zero. It contains twelve consecutive halfword stores whose numeric destinations and payloads are zero in the represented flow. These accesses are not guarded or omitted.

Later calls supply another destination for a halfword clear at twice the destination and then directly at it. Four additional groups consume secondary machine-state addresses: the first three each perform two successive pairs of clears; the fourth performs one pair.

Those addresses are not established allocations, owned objects, or persistent references.

### Byte-selected stores and word updates

After the secondary-result clears, the auxiliary global is assigned a zero-valued expression. The relevant captured source quantity is explicitly zero.

The following extensive phase repeatedly loads an unsigned byte and writes one byte at:

**numeric loaded value + 17**

These selected destinations range from 17 through 272 inclusive. The loaded byte is not shown as an index relative to the location from which it was loaded.

Selector-load addresses include low memory, twice or four times earlier values plus one, and larger scaled values plus one. Payloads include zero, shifted call results, and truncated words loaded elsewhere.

Interleaved word updates commonly use four times a call result plus twenty; other updates use larger scales with the same displacement. This establishes access relationships, not a validated record layout.

Selectors are freshly loaded where shown, including when the same selector-load address recurs after calls. A prior selector cannot replace a later load. A selected store can also alias later input storage.

For an expression requiring both a selector-byte read and a payload-word read, both must precede the resulting store. Their relative machine order remains **documented_only** unless separately sequenced.

### Auxiliary-global captures and fresh reads

The auxiliary-global observations have distinct consumers and lifetimes:

1. **Early write:** the global receives zero after the fourth secondary-address clearing group.
2. **Later capture:** after a word update driven by a paired result’s high component, the auxiliary global is read into a captured 32-bit working value. Dependencies then run. A later word store at four times a new call result plus twenty uses this captured value shifted left five. It does not reread the global at the store.
3. **Subsequent clear:** after further descriptor-like reads, calls, and byte writes, the auxiliary global is explicitly assigned zero again.
4. **Reload after calls and a word clear:** dependencies run after that clear; then a word destination at four times a call result plus twenty is cleared. Only afterward is the auxiliary global freshly read. This capture survives additional calls and supplies a byte payload, call arguments shifted left two and right six, and a later byte payload shifted right twenty-two.
5. **Fresh destination-forming read:** later still, after a word load through a captured address-valued-global observation and a word update using that loaded value, the auxiliary global is read again. Its observed value is multiplied by 33,554,432. That computed destination component survives intervening calls and is later used for a word store at the component plus twenty.

The third event does not force either later observation to zero. Calls and aliasing writes can change shared storage. Conversely, mutation after a capture does not replace the captured value used by its later consumers.

### Address-valued-global observations

The address-valued global is also read independently rather than treated as one persistent pointer.

An earlier observation supplies a direct byte-clear destination at the observed value plus seventeen. That captured value remains available across calls, supplies later call arguments, and is used to locate a subsequent selector-byte load at twice the capture plus one.

During the later auxiliary-global reload phase:

- After additional calls, a **fresh** address-valued-global read supplies the direct destination for a byte write at the observation plus seventeen. The payload comes from the captured auxiliary-global value, not a fresh auxiliary read.
- Dependencies then run, including calls consuming that auxiliary capture.
- Another **fresh** address-valued-global read supplies a new capture. A byte write at this capture plus seventeen uses the auxiliary capture shifted right twenty-two.
- Further calls intervene before a word is loaded at sixty-four times this last address capture. That word load reuses the capture; it does not reread the address-valued global.

Thus the two later direct byte writes can use different bases. The subsequent word-load base remains tied to the second of those observations even if dependencies change the global afterward.

The underlying width and interpretation of the address-valued global are not independently declared in the supplied material. Its values participate in represented 32-bit address arithmetic; it must not be narrowed to an unsigned byte merely because nearby operations use byte selectors.

### Descriptor-like accesses and three reads at address 68

Later groups load adjacent 32-bit words from computed storage. One loaded word drives a selector-byte address; another supplies a truncated byte payload. An address twelve bytes beyond the pair’s base is passed to a dependency. One such call also receives 100,663,296. No semantic meaning for that constant is established.

Other direct byte writes use displacements one, seventeen, and twenty-eight. In particular, one captured base receives eight and later five at displacement seventeen, with calls between those writes.

There are **three separate word reads at numeric address 68**:

| Observation | Ordering and consumer |
|---|---|
| First | After the displacement-seventeen byte is set to eight; supplies an argument to the following call. |
| Second | After intervening calls and the same byte location is set to five; supplies a different call site. |
| Third | Much later, after additional calls and selector-driven byte writes; supplies a word store at eight times a newly returned value plus twenty. |

These observations are not a single load reused across calls and stores. Unknown dependencies or aliasing stores may change address 68 between them.

A further word read uses an **extracted-field-derived address plus 68**. Its field is obtained from the call-produced value used in the third observation’s destination calculation: retain the low thirty bits, then shift right twenty. The field ranges from zero through 1,023, so this later word-read address ranges from 68 through 1,091 under the conditional model.

The loaded word is stored at four times another call result plus twenty. Even when the field is zero, this is a later independent read of address 68, not reuse of the third observation.

### Final state changes and nontermination

A later unsigned call result is shifted right eighteen and assigned to the result global. The captured shifted value ranges from zero through 16,383. Its subsequent right shift by nineteen is therefore zero. This deduction concerns the capture, not the global’s value after dependencies execute.

Further byte clears reload the selector at numeric address one. Additional word writes consume captured selector values, secondary results, zeros, and shifted call results.

Immediately before the final loop, a call result shifted left two is captured, the byte at address one is loaded, and a byte is written at the loaded value plus seventeen using the shifted result’s low eight bits.

Each loop iteration then:

- Performs a five-call group using the current shifted result and the previously captured selector in its first call.
- Freshly reloads the selector byte at address one and performs a selected byte write.
- Performs another five-call group and captures a new primary result shifted left two for the next iteration.

The first loop-body write uses the initial captured shifted result shifted right twenty-two and truncated to a byte. The retained payload is then explicitly set to zero. Every later loop-body write supplies zero in the represented local-value flow.

The current call-argument value continues changing; it is distinct from the payload that becomes zero. The selector is reloaded every iteration, so destinations may change.

No loop exit, delay guarantee, iteration bound, or normal completion transition is visible.

## Side effects

Observable effects comprise indirect calls, ordered memory accesses of three widths, and global assignments. Repeated writes and separate reads are part of the contract; final-memory equality alone is insufficient for equivalence.

No explicit allocation, release, resource close, reference-count operation, or ownership transfer is identifiable. Dependencies may perform such operations. Their absence cannot be assumed.

The input address and call-derived destinations are not established as exclusively borrowed, owned, or lifetime-stable. No transactional boundary or rollback is shown.

Concurrency guarantees, interrupt exclusion, barriers, and reentrancy remain **documented_only**. Captures preserve represented values across calls; they do not establish shared-memory preservation.

## Dependencies

**F-000000000001** is a documentation-local opaque reference to the unresolved indirect-dependency set. It does not identify a single shared target.

Its call sites expose no explicit result, primary 32-bit results, paired result components, or secondary machine-state results consumed as addresses and integers.

Displayed argument counts do not establish complete callable interfaces. Similar call sites do not establish identical targets.

No dependency contract establishes global preservation, ownership, release behavior, result lifetime, failure reporting, or termination. A dependency may alter any storage whose preservation is not otherwise established.

## Acceptance examples

These are conditional static criteria, not executed tests.

### Distinct opening observations

If the three opening-global reads observe one, two, and three respectively, the halfword-clear destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288, in that order.

Using three for every destination is incorrect. Equal observations require an additional stability assumption.

### Opening multiplicity and truncation

With valid returning dependencies, 128P receives four V writes and then four zero writes, each followed by its corresponding 64P write.

If P is 0x02000002 under the conditional arithmetic model, the applicable truncated P-shifted-left-seven payload is 0x0100.

### Auxiliary capture versus reload

If the auxiliary capture used for the left-five word payload observes seven, a dependency’s later change of that global to nine does not change that payload from 224.

A later explicit reload observes the then-current storage. It is not constrained to seven or to an earlier explicit zero.

### Independently changing address bases

If the two later address-valued-global reads observe 100 and 200, their direct byte destinations are 117 and 217. After intervening calls, the subsequent word load uses address 12,800 from the second capture, unless execution has already failed.

### Separate low-memory observations

If the three designated reads at address 68 observe ten, twenty, and thirty, the first two call sites receive ten and twenty respectively; the later word store receives thirty.

If the subsequent extracted field is zero, its independent load can observe a fourth value.

### Byte selection, faults, and loop transition

A selector value of 250 selects numeric address 267, not an offset within the selector’s source object.

A reached halfword access to zero is attempted. A fault there does not authorize silently skipping it.

If the final loop remains executable, its first body payload comes from the initial retained value; subsequent body payloads are zero. Destinations can still vary.

## Uncertainties

The following remain **documented_only**:

- Instruction-level signed arithmetic, overflow, endianness, and alignment.
- Complete entry and dependency calling conventions.
- Actual indirect targets and their contracts.
- Exact global declarations, storage overlap, and memory mapping.
- Ownership, validity, and lifetime of derived addresses.
- Relative machine order of reads within a single expression.
- Whether paired results are scalar values or separate result components.
- Executable reachability and effects of omitted regions.
- Any initialization, hardware, or supervisory interpretation.

Nontermination is conditional on reaching the final loop and continuing to complete its operations.

## Evidence

Established static evidence is limited to the supplied representation’s explicit accesses, widths, arithmetic relationships, call sequencing, captures, fresh reads, global assignments, and unconditional final loop.

The three opening-global reads, distinct auxiliary and address-valued-global observations, and three designated word reads at address 68 are separately represented state dependencies. Their equality is not established.

Annotations about omitted regions and overlapping globals indicate representation limitations, not independently verified executable behavior.

No implementation inspection beyond the supplied material, instruction-level validation, or runtime tests has been performed. Acceptance examples are review conditions, not observed outcomes.
