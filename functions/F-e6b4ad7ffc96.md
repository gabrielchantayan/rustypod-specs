<!-- Trusted provenance: F-e6b4ad7ffc96; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e6b4ad7ffc96

## Purpose

F-e6b4ad7ffc96 performs a long, ordered sequence of opaque calls, calculated memory accesses, and retained-value transformations, followed by an unconditional repeating call-and-write cycle.

The supplied static representation does not establish an application-level purpose. Recurring offsets and scaled addresses suggest structured state manipulation, but do not establish allocation, initialization, serialization, protocol handling, or cleanup.

This contract is conditional on the represented control flow and operation widths being accurate. The supplied material reports unreliable instruction recovery, removed blocks, and overlapping global symbols. Those limitations prevent treating the representation as an unconditional executable-level guarantee.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First input | 32 bits | No direct use is shown. |
| Second input | 32 bits | No direct use is shown. |
| Third input | 8 bits | Stored at a calculated byte destination during the opening phase. |

The first two inputs are not proven behaviorally irrelevant. The unresolved calling convention and opaque opening calls leave their indirect observability unknown.

### Implicit inputs

Execution also depends on:

- An incoming return-link value used to derive the first call target.
- An incoming address-like register value used for repeated byte stores at offset 1.
- An incoming 32-bit register value stored early in execution.
- Two additional incoming stack values, each consumed as 32 bits.
- A secondary result register observed after a later call.
- Existing memory at calculated addresses.
- A global associated with address 0x3c, whose declaration and underlying access width are absent.
- Opaque call results, memory effects, and control-transfer behavior.

A separate 32-bit stack slot is initialized by this routine and later exposed to dependencies by address. Its incoming contents are not visibly consumed before that initialization.

### Outputs and termination

No explicit return value is represented.

The terminal construct has no visible exit. If every represented call returns normally and every access completes, execution repeats indefinitely rather than returning.

A dependency may itself fail to return, fault, or transfer control elsewhere. An invalid access may stop execution earlier. No normal-return, error-return, exception, or cancellation interface is established.

### Widths and layouts

Visible memory operations include 8-bit accesses and explicit 32-bit accesses. Selected call results are represented as 64 bits and consumed as separate low and high 32-bit portions.

Byte stores retain the low eight bits. Unsigned byte selectors are zero-extended to values from 0 through 255.

Unsigned 32-bit multiplication and left shifts retain the low 32 bits; unsigned right shifts introduce zeros. Where corresponding expressions use signed types, overflow, signed shifts, and unsigned-to-signed conversions are **documented_only** at the executable level.

The global associated with 0x3c is explicitly converted to an unsigned 32-bit value. This establishes the width of the retained converted value, not the width of the underlying global access.

Endianness, alignment requirements, pointer provenance, and conventional object layouts are not established.

## Behavior

### Ordering and observation boundaries

The represented calls, reads, and writes form an ordered trace. Calls between stores are observation boundaries: repeated stores cannot be replaced by one final-state assignment.

Every represented selector read is a fresh observation. A dependency may change selector memory between accesses. Conversely, values explicitly retained across calls remain snapshots; later uses are not fresh reads of their original locations.

No dependency is assumed to preserve globals, accessible memory, or exposed stack storage.

### Opening stores

After four opaque calls, the fourth result supplies an early 32-bit seed. The routine stores the incoming implicit 32-bit register value at four times this seed plus 0x14.

Further calls include one receiving the four-times-scaled seed. A subsequent result supplies a second base. The routine then:

- Stores the low byte of eight times the early seed at four times the second result plus 0x11.
- Stores the explicit third input at eight times the early seed plus 0x0d.

After another group of calls, it stores that same scaled-seed byte at a different destination: the second result masked to 30 bits, shifted right by 20, plus 0x11. It then overwrites the explicit-input destination with the low byte of the four-times-scaled early seed, masked to 31 bits and shifted right by three.

The third input is therefore an intermediate stored value. Calls occur between its initial store and its represented overwrite.

### Scaled word updates

The next stages use 16, 32, 64, and 128 times the early seed. At each scale:

- A selector byte is stored.
- A 32-bit location at the scaled base plus 0x34 receives a call result shifted left by two.
- Intervening calls execute.
- Another selector byte is stored.
- The same word location receives the high 32 bits of a subsequent 64-bit result.

The selector stores normally target the incoming implicit base plus 1. At the 128-times stage, the second selector store instead targets absolute byte address 1. That distinction is observable.

Calls following the second word updates consume shifted low portions of the corresponding 64-bit results. One intervening call instead receives the early seed masked to 28 bits and shifted right by 26.

### Links, conditional retention, and selected bytes

Later word stores use bases derived from opaque results:

- A location at sixteen times a result plus 0x14 first receives four times the earlier second result, then receives zero after intervening calls.
- A newly obtained result supplies a four-times-scaled base. Its offset-0x24 word receives that base, and its offset-0x14 word receives an earlier result shifted left by five.
- Corresponding stores occur at another base formed by masking the newly obtained result to 30 bits and shifting right by 20.

A subsequent 64-bit result controls the only visible conditional assignment before the terminal loop. If any of its low 30 bits is set, a retained four-times-scaled value becomes zero. Otherwise, that value remains unchanged. A later call receives the retained value shifted right by five. The condition does not skip the remaining phases.

Several byte stores read a selector at a calculated base plus 1, then write at selector plus 0x11. Such destinations lie between 0x11 and 0x110 inclusive. An initial selected store writes a derived byte; subsequent selected stores write zero, with calls and fresh selector reads between them.

### Table-like reads and stack-derived values

The routine initializes a 32-bit stack slot with the earlier masked-and-shifted seed value. A table-like base is formed from that value’s low 11 bits shifted left by 16.

The explicit 32-bit reads at this base occur in this order:

1. Offset 8.
2. Offset 16.
3. Offset 0.

The offset-0 value, multiplied by 1024, selects a byte-selector source. The offset-8 snapshot supplies an initial stored byte and, after calls, another byte obtained by shifting that snapshot right by 22.

The offset-16 snapshot is shifted right by five and used for further scaling.

Another unsigned transformation yields a five-bit value. A byte-sized call result shifted left by two is stored directly at that five-bit value plus 3. The five-bit value is then itself stored through a freshly read selector. Later selected clears use twice that five-bit value as their selector-source base.

One incoming stack word contributes its top five bits to a selected byte store through absolute selector address 1. After intervening calls, another incoming stack word contributes its low byte through a fresh read of address 1. The second destination need not equal the first.

### Zero-collapsed bases and word snapshots

Under the represented 32-bit interpretation, one derived value has been shifted left by a total of 22 bits. Masking it to its low 22 bits produces zero. Selector accesses through the resulting base therefore read absolute byte address 1.

Further operations:

- Retain a byte selector and clear its selected destination.
- Store that retained byte as a 32-bit value at a call-result-derived index combined with another calculated base.
- Store a calculated base at four times the retained byte plus 0x14.
- Propagate retained values through additional offset-0x14 word locations.

One stage stores four times a result at sixteen times that result plus 0x14, then reads a 32-bit value at four times that result plus 0x14. The bases differ; the read is not necessarily a readback of the preceding store. Particular inputs may nevertheless make them alias.

A later store uses that retained read shifted right by 22 and then left by two. Intervening dependencies do not turn it into a fresh memory read.

### Clearing and dependency-visible state

A later phase clears the word at offset 0x24 from a base formed by multiplying a retained byte by 0x200000. It then reads the 32-bit value at offset 0x74 from that base and treats the result as another address-like base.

After calls, the routine clears offset 0x24 at this second base and reads its offset-0x74 word as an argument to another dependency.

The following phases interleave:

- Word propagation at offset 0x14.
- Selected byte stores of shifted call results, followed by stores of masked-and-shifted portions of those same retained results.
- Selected zero stores.
- Calls receiving repeated equal arguments.
- Calls receiving low and high portions of 64-bit results.
- Two calls receiving the address of the initialized stack slot.

The stack-address calls expose storage, not an established ownership or lifetime protocol.

F-de87e5a99b91 is invoked once on the represented straight-line path with three equal arguments. Their common value comes from a previously masked result shifted right by 26, then left by ten and right by seven. Under the unsigned widths shown, the common value is a multiple of eight from 0 through 120.

No visible return value from this dependency is directly consumed.

A subsequent 64-bit result supplies a low word stored first at one calculated base plus 0x74 and later at another call-derived base plus 0x74. Its high word shifted left by three is passed onward.

### Converted global snapshot and later propagation

The routine accesses the global associated with address 0x3c and converts its value to unsigned 32 bits. The underlying global-access width is unknown.

The converted snapshot is stored twice as a 32-bit word to the same calculated destination. Calls separate the stores. There is no represented reload of the global between them. Changes to that global during those calls therefore do not change the second store’s retained source value.

Subsequent phases perform additional offset-0x14 word propagation and retain further 32-bit memory snapshots. One such later snapshot is distinct from the converted global snapshot and controls the direct byte destination described below.

Other later effects include:

- Repeating a word store after calls.
- Replacing a word with a retained snapshot shifted right by eight.
- Passing retained upper portions to dependencies.
- Using a secondary result register to form large scaled word destinations and values.
- Selected byte stores derived from fresh call results.

The secondary result register’s calling-convention meaning remains unresolved.

### Direct byte store before loop preparation

Immediately before the terminal-loop preparation sequence, a fresh 32-bit call result is shifted left by two. Its low byte is stored directly at a destination formed by adding 0x1c to a retained value shifted right by seven.

Tracing the preceding unsigned transformations establishes that this retained value is the top byte of the later 32-bit memory snapshot described above. Consequently:

- The destination is 0x1c when that snapshot’s highest bit is clear.
- The destination is 0x1d when its highest bit is set.

This operation does not read a selector to choose its destination.

The direct store occurs before a selected byte clear. No opaque call is represented between the direct store and that clear’s selector read. Dependencies then execute, including calls receiving the one-bit destination selector and the fresh result masked to 30 bits and shifted right by six. Another selected clear follows later calls.

The direct destination lies within the possible range of selector-based destinations. The following clear may therefore overwrite it if its fresh selector chooses that address. Aliasing with selector-source memory is also not excluded.

### Terminal repetition

A later call result is masked to 30 bits and shifted right by 25, producing an initial loop value from 0 through 31.

Before loop entry, the routine performs another selected clear, calls a dependency with twice the initial loop value, and obtains the initial companion value used by the loop.

Each iteration performs ten represented opaque calls, with a selected clear between the fifth and sixth:

- The first call receives the current companion value and the current loop value shifted right by eight.
- Four more calls execute.
- A byte selector is freshly read at a retained calculated address, and zero is stored at selector plus 0x11.
- A call consumes the preceding result shifted left by two.
- Four further calls execute; the last supplies a result used to update both loop values.

The next companion value is that final result shifted left by two. The next loop value is the same result shifted left by 26.

The first iteration’s right-by-eight argument is necessarily zero. Later iterations are not restricted to the initial five-bit range. There is no visible counter, completion condition, normal exit, or cancellation check.

## Side effects

The represented body writes bytes and 32-bit words at calculated addresses, including absolute byte address 1, byte-selected low addresses, the direct destination 0x1c or 0x1d, and scaled-result-derived destinations.

It also performs explicit 32-bit reads from calculated locations and an access of unknown underlying width to the global associated with 0x3c.

Calculated locations may overlap. They may refer to ordinary memory, device state, or inaccessible addresses; the supplied material does not decide which. No atomicity, synchronization, or transactional guarantee is established.

No allocation, release, retention, ownership transfer, or borrowing discipline is established. Dependencies may affect memory or retain exposed addresses; their behavior is unknown.

The visible body provides no validation, bounds checking, null checking, status checking, rollback, or error reporting. Following the represented path requires each call target and memory access to be valid when used. Earlier effects may remain observable if execution stops later.

## Dependencies

**F-de87e5a99b91** is the only mapped opaque dependency. It receives three equal derived arguments once before the terminal loop. Its memory effects, ownership effects, error behavior, and termination behavior are unknown.

Other calls have unresolved identities. Their targets are derived from incoming return-link state, location-relative calculations, or fixed targets. Visible argument lists do not establish complete signatures or prove that different call sites invoke different functions.

These calls must not be assumed pure, memory-safe, normally returning, or globally state-preserving. Complete target mapping and result conventions are **documented_only**.

## Acceptance examples

These are conditional static criteria, not executed tests. They assume the relevant represented operations complete and the stated snapshots and results are obtained.

1. **Intermediate explicit input.**  
   With early seed 3 and third input 0xab, the input-byte destination is 0x25. The later represented overwrite stores 1 there. Intervening calls may observe or modify the intermediate byte.

2. **Byte truncation.**  
   With early seed 0x20, eight times the seed is 0x100. A byte store of that scaled value writes zero.

3. **Conditional retained argument.**  
   With retained scaled value 0x80, a tested 64-bit result whose low 30 bits are clear leaves the later right-by-five argument equal to 4. Setting any tested bit makes that argument zero.

4. **Fresh selection.**  
   A selector value of 5 chooses destination 0x16. If a dependency changes the selector to 9, the next fresh read chooses 0x1a.

5. **Converted global snapshot.**  
   If conversion of the global associated with 0x3c yields 0x12345678, both subsequent snapshot-sourced word stores use 0x12345678, even if the global changes between them. This criterion makes no claim about the original access width.

6. **Direct destination boundary.**  
   If the later controlling memory snapshot is 0x7fffffff, the direct pre-loop byte destination is 0x1c. If it is 0x80000000, the destination is 0x1d. A fresh call result of 0x43 produces stored byte 0x0c in either case.

7. **Direct-store ordering and overwrite.**  
   If that direct store targets 0x1c and the immediately following selector read returns 0x0b, the selected clear subsequently writes zero to 0x1c. The direct store still occurred first.

8. **Loop boundary.**  
   Every initial loop value produces zero when shifted right by eight. If an iteration’s final result is 1, the next loop value is 0x04000000, whose right-by-eight value is 0x00040000.

9. **No required completion.**  
   If all operations continue normally, the terminal cycle repeats indefinitely. Acceptance must not require eventual return.

## Uncertainties

The following remain **documented_only**:

- Actual instruction behavior where recovery was unreliable, including removed control-flow blocks.
- Complete implicit interface and calling convention.
- Signed arithmetic, shifts, and conversion semantics not resolved by unsigned expressions.
- The declaration, underlying access width, and interpretation of the global associated with 0x3c.
- Alignment, endianness, memory mappings, and aliasing constraints.
- Dependency identities, complete signatures, memory effects, ownership, and termination.
- Meaning of the secondary result register.
- Lifetime consequences of exposing stack storage.
- Application-level purpose.

Structured state manipulation is inferred intent, not an established domain contract.

## Evidence

The supplied static representation establishes the visible input widths, explicit byte and word operations, ordered call boundaries, selected 64-bit result handling, conditional retained-value assignment, mapped dependency invocation, and unconditional terminal repetition.

It explicitly supports an unsigned 32-bit conversion of the global associated with 0x3c, followed by two stores of the converted snapshot without a reload. It does not supply the declaration needed to establish that global’s underlying access width.

It also explicitly supports the separate direct byte store before the selected clear and subsequent preparation calls. The destination restriction to 0x1c or 0x1d follows from tracing the controlling snapshot’s unsigned shifts to its highest bit.

Arithmetic bounds and zero-collapse conclusions are static deductions under the stated widths. Recovery warnings limit confidence in the executable correspondence; they do not establish alternative behavior. No dependency bodies, runtime traces, or test results were available. No runtime tests have been performed.
