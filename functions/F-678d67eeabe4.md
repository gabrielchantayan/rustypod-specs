<!-- Trusted provenance: F-678d67eeabe4; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-678d67eeabe4

## Purpose

F-678d67eeabe4 performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state assignments, followed by an unconditional loop.

**Established static evidence:** the visible body declares no return value and contains no exit from its terminal loop. If that loop is reached and its dependencies continue returning normally, execution does not return to the caller.

**Inferred intent:** repeated clearing and paired writes suggest initialization or control-state programming. No particular device, subsystem, register layout, or successful initialization outcome is established.

This contract describes the supplied representation’s observable behavior, not a conventional initialization API. Unknown dependency behavior and questionable address calculations remain unresolved.

## Interface

### Declared inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit reference in the visible body |
| Second | 32-bit opaque value | No explicit reference in the visible body |
| Third | Pointer to 16-bit storage, used through 32-bit numeric address calculations | Supplies addresses, scaled addresses, and shifted numeric values |
| Fourth | 16-bit value | Supplies repeated halfword stores |

The first two arguments are not proven irrelevant to the actual calling convention. Calls without explicit arguments and unresolved machine-state inputs prevent that conclusion.

The third argument is not established as an ordinary array pointer. Its numeric address is multiplied by factors including two, 64, and 128. Validity of a two-byte object at the supplied address does not establish validity of these other accesses.

### Additional inputs

Execution also depends on:

- Entry machine state used to construct the first indirect-call target.
- An incoming byte used by early byte stores.
- Another incoming machine-state value used in a shifted call argument.
- Ordinary and secondary outputs of indirect calls.
- Shared storage and computed-address memory reads.

Some call results are represented as 64-bit quantities separated into low and high 32-bit components. Secondary outputs supply addresses even where the ordinary return representation does not describe them.

### Outputs and preconditions

There is no declared status, error code, result object, or normal completion result. Outputs are the call trace, memory-access trace, shared-state changes, and continued execution.

For execution to proceed through a reached operation:

- Its indirect-call target must be executable under the actual calling convention.
- Its computed addresses must permit the specified access widths and satisfy platform alignment requirements.
- Dependency-produced addresses must meet those same conditions.
- The environment must support any reached low-address accesses, including address zero and address one.

No visible validation establishes these conditions.

## Behavior

### Widths and arithmetic

Explicit stores have widths of 8, 16, or 32 bits. Explicit memory reads are byte reads or 32-bit reads; there is no explicit halfword read.

Narrowing stores retain the low eight or 16 bits. Byte selectors are unsigned: a selector byte plus 17 denotes an address from 17 through 272 inclusive.

High components of represented 64-bit results are selected by an unsigned right shift of 32. Unsigned masks and right shifts retain their bit-selection meaning. Signed left shifts, signed multiplication, pointer-to-integer conversion, and address overflow do not establish portable arithmetic semantics. Examples requiring 32-bit truncation state that condition.

All offsets below are byte offsets. Numeric address multiplication is not ordinary pointer advancement.

### Shared-storage labels

The following labels belong to this contract, not to the implementation:

| Label | Access role |
|---|---|
| **G-A** | Shared 32-bit source read three times immediately after the argument-derived stores |
| **G-B** | Shared destination explicitly assigned zero at five separate points |
| **G-C** | Shared 32-bit value assigned zero twice and read at three separate points |
| **G-D** | Shared address-like scalar read three times |
| **G-E** | Fixed-location 32-bit source at numeric address 0x44, read three times |
| **G-F** | Shared destination receiving a call result unsigned-shifted right by 18 |

The representation does not establish that these labels designate disjoint storage. Declarations sufficient to independently establish the underlying access width of G-D and every shared assignment are absent. Their represented numeric uses are described below without inventing a layout.

### Call prefix and initial byte stores

A long ordered indirect-call prefix precedes the argument-derived halfword stores. Recurrent groups obtain a result and pass that result shifted left by two to a later call. Intervening calls remain observable even when no retained result is shown.

Three early byte stores use the incoming byte-valued machine state:

- The first uses a call result shifted left by 23 as its address, then precedes a call with two explicit zero arguments.
- The next two each use a call result shifted left by three as their address. Each precedes a call receiving two equal arguments formed by shifting that result left by 14.

Before the halfword block, calls also receive the third argument’s address shifted left by one and, at one site, another incoming machine-state value shifted left by four. These calls cannot be omitted on the assumption that they merely prepare local calculations.

### Argument-derived halfword stores

Let **A** denote the third argument’s numeric address and **H** the fourth argument’s 16-bit value.

The block begins with a halfword store of H at 2A, followed by a halfword store at A containing the low 16 bits of A shifted left by 15.

Eight alternating pairs follow, with the first store of each pair at 128A and the second at 64A:

| Pairs | Value at 128A | Value at 64A |
|---|---|---|
| First | H | Low 16 bits of A shifted left by 15 |
| Second through fourth | H | Low 16 bits of A shifted left by seven |
| Fifth through eighth | Zero | Low 16 bits of A shifted left by seven |

These are repeated observable stores, not merely final assignments. No halfword is read from A to obtain these values.

### Three-read clearing block and initial G-B assignments

After the argument-derived stores, G-A is read **three separate times before the first clearing store**, with no intervening call or store shown:

1. The first captured value supplies the later addresses scaled by 1,048,576 and 524,288.
2. The second captured value supplies the address scaled by 32.
3. The third captured value supplies the first clearing destination, scaled by 64.

The halfword-zero store order is: third capture scaled by 64; second capture scaled by 32; first capture scaled by 1,048,576; first capture scaled by 524,288; then those last two destinations again in the same order.

There is no single-snapshot guarantee. Distinct reads must remain distinct even without an intervening explicit call.

G-B is then assigned zero for the first time. Four calls follow: a call with four zeros, a call without explicit arguments, a call with two zeros, and another call without explicit arguments. G-B is assigned zero a second time.

A further call sequence begins with four zeros, passes a result shifted left by eight together with that unshifted result and zeros, and subsequently forwards returned values through four-argument calls. After that sequence, G-B is assigned zero a third time, before the extended call-result-derived halfword region.

### Call-result-derived programming and further clearing

The middle region repeatedly separates paired result components, forwards those components to dependencies, and forms numeric addresses from components shifted left by 16.

Halfword destinations include twice a derived address, the address itself, and the address plus an offset selected by masking its low 24 bits and shifting right by 14. That offset is at most 1,023; formation of a particular address may restrict it further.

Later groups store at addresses scaled by 256 and at those scaled addresses plus a later call result. Stored values include zeros, narrowed shifts, and values retained from preceding groups. Calls between stores remain observable.

After further paired stores and alternating clears at addresses scaled by 8,388,608 and 4,194,304, G-B is assigned zero a fourth time.

A call sequence with visibly zero-valued numeric inputs then leads to twelve halfword-zero stores whose computed addresses are all zero under the represented arithmetic. These repeated stores must not be redirected to an invented buffer. G-B is assigned zero a fifth time.

Subsequent calls produce ordinary or secondary address outputs. Stores clear twice a returned address and the returned address itself. Several secondary-output groups repeat that pair.

After the final such group’s two halfword-zero stores, G-C receives its first explicit zero assignment. The represented expression assigned there evaluates to zero. This occurs before the large byte-mediated region.

### Byte-mediated and word-oriented region

The later region repeatedly loads an unsigned byte from a computed address and uses that byte plus 17 as a byte-store destination. It does not load a full pointer at those selector sites.

Other effects include:

- Reading a 32-bit value at a computed base plus four and storing its low byte through a byte-selected destination.
- Writing words at computed addresses plus 20.
- Writing bytes at offsets one and 17 from computed bases.
- Retaining word values across calls for later shifted stores or call arguments.
- Re-reading selectors after calls before clearing or changing the selected destination.

A fresh selector may choose a different destination from an earlier selector at the same address. A temporary byte store followed by calls and a clearing store does not guarantee that the original destination is cleared.

The first G-D read occurs within this region, after an indirect-call group and before a byte-zero store at the captured numeric value plus 17. That captured value is retained across calls and supplied to a subsequent four-argument call in three positions. A later call receives it shifted left by two. After further calls, a byte is read at twice the captured value plus one, and the selected byte-store destination is cleared. That byte read is not another G-D read.

### Early retained G-C value

Later, after paired byte stores at offsets 17 and one, a word store uses the high component of a call result to select a destination of the form four times that component plus 20.

**After that word store and before the next call, G-C is read.** Its captured value survives the subsequent call sequence. A later word store, at four times a newly returned value plus 20, receives that capture shifted left by five.

Intervening dependency changes to G-C do not replace this retained value. Conversely, its earlier zero assignment does not prove that this read obtains zero.

### Two fixed-location reads around byte values eight and five

Further calls and word stores lead to a word read from a previously computed base. That word is shifted left by ten. The byte at the base plus 17 is then set to eight.

The **first G-E read** supplies the second argument of the following three-argument call; the other two arguments use the shifted word. After four additional calls, the byte at the same base plus 17 is set to five.

The **second G-E read** supplies the second argument of the next call, whose first argument is a call result shifted left by two. The two fixed-location reads are separate observations across calls and the byte transition. Neither value is established as a cached constant.

Further word-oriented and byte-mediated groups follow, including paired word reads at a computed base and base plus four, and later re-reads of selectors after calls.

### Second G-C assignment and remaining G-D/G-C reads

After a byte store derived from a retained word shifted right by 22, followed by another call group, G-C is explicitly assigned zero a second time.

Five calls follow, then a computed-address word is cleared. **After that word store and before the next call, G-C is read again.** This second capture is retained across the following calls.

The **second G-D read** occurs later, when a byte store writes the low byte of that retained G-C capture at the newly read G-D value plus 17. Subsequent calls receive values including the G-C capture shifted left by two and unsigned-shifted right by six.

After those calls, the **third G-D read** supplies a fresh address-like value. A byte store at that value plus 17 receives the low byte of the retained G-C capture unsigned-shifted right by 22. The second G-D capture must not be substituted for the third.

After another call group, a word is read at 64 times the third G-D capture. That loaded word is stored at four times its own numeric value plus 20.

**G-C is then read a third time**, after that word store and before the next call. This fresh value is multiplied by 33,554,432 to form a retained address base. Calls follow, then a word store at that retained base plus 20 receives the previously loaded word. This address calculation must not use either earlier G-C capture.

### Third fixed-location read and distinct offset-0x44 read

Later byte-mediated stores and calls lead to a new unsigned call result.

The **third G-E read** supplies a word store at eight times that result plus 20. A separate retained value is formed from the result masked to 30 bits and unsigned-shifted right by 20; its range is zero through 1,023.

After another call group, a **computed-address word read at that retained value plus 0x44** supplies a word store at four times a new call result plus 20.

This is not a fourth fixed-location G-E read. Its address equals 0x44 only when the retained offset is zero. Even then, it is a later independent read.

### Final shared assignment and terminal loop

A later unsigned call result is shifted right by 18 and assigned to G-F, yielding zero through 16,383. The assignment precedes a call receiving that value three times. Later calls use further shifts of the retained value, not a demonstrated re-read of G-F.

Additional byte and word stores precede the terminal loop. Some byte selectors already read address one because their numeric index has been set to zero.

Immediately before the loop, another index remains visibly zero. A call result shifted left by two supplies a byte store selected by a fresh byte read from address one.

Each loop iteration contains ten indirect calls. Between the first five and the last five, it freshly reads the byte at address one and stores at that byte’s numeric value plus 17. The first loop store uses the low byte of the pre-loop shifted result unsigned-shifted right by 22. The retained store-value source is then set to zero, so subsequent loop stores write zero.

The loop’s call arguments continue evolving from new results. Its selector read remains fresh. No exit or iteration bound is visible.

## Side effects

The visible body performs byte and 32-bit memory reads; byte, halfword, and word stores; explicit shared-state accesses; and unresolved indirect calls. No explicit halfword read is present.

Repeated accesses and ordering are observable requirements. Computed addresses may overlap each other, shared storage, selector locations, or dependency-managed storage. Final memory contents alone do not characterize the behavior.

No transaction, rollback, locking, memory fence, or physical atomicity guarantee is established.

The visible body establishes no allocation, release, retention, or ownership-transfer contract for the third argument. Unknown callees may mutate storage, retain or release memory, fail, or never return.

There is no visible validation failure, error return, or cleanup path. Invalid accesses, invalid call targets, interruption, or dependency behavior may prevent later effects; the precise failure mechanism is documented_only.

## Dependencies

F-678d67eeabe4 is the only function with a supplied opaque function ID. No outbound dependency has a resolved opaque ID; identities must not be invented.

Outbound calls differ in explicit argument count, result representation, and secondary outputs. Similar target-construction patterns do not establish identical callees.

No dependency is established as preserving globals, preserving memory, owning or releasing storage, or returning normally. The operation is therefore not a deterministic transformation of its four declared arguments alone.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Independent clearing captures

Assume the three G-A reads yield one, two, and three, respectively, and arithmetic and destinations are valid.

The halfword-zero destinations must be, in order: 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Replacing all three reads with the first value is unacceptable.

### Argument-derived trace

Assume the fourth argument is 0xABCD. The first halfword store at twice the third argument’s address must contain 0xABCD, before the store at the supplied address and the eight alternating pairs.

If the supplied address is even and the stated narrowing arithmetic applies, its left shift by 15 has zero low 16 bits. The store still occurs.

### Retained versus fresh G-C values

Assume the early G-C read obtains three and a dependency subsequently changes G-C to nine. Under valid shift arithmetic, the later word store using that capture shifted left by five must receive 96.

The later G-C read used for address scaling is independent and may obtain nine or another intervening value.

### Independent G-D observations

Assume the second and third G-D reads obtain different valid addresses. The low-byte store uses the second address plus 17; the later right-shifted-byte store uses the third address plus 17. Reusing the second address violates the read boundary.

### Fixed and computed reads

Assume the three G-E reads obtain 11, 22, and 33. The two call sites must receive 11 and 22, respectively, and the later fixed-source word store must receive 33.

If the subsequently retained offset is four, the separate word source is address 0x48, not address 0x44.

### Selector and terminal behavior

A selector byte of 0xE0 chooses address 0xF1, not a signed-byte-derived address or a loaded pointer.

Assume 32-bit truncating shifts and a pre-loop result of 0x00400000. The pre-loop byte store writes zero; the first loop byte store writes four; later loop byte stores write zero. Destinations follow each fresh address-one read.

If the terminal loop is reached and dependencies keep returning, returning success after any fixed number of iterations is unacceptable.

## Uncertainties

The following remain documented_only:

- Actual dependency identities, signatures, calling conventions, and secondary-output contracts.
- Completeness of the declared entry interface.
- Signed-overflow, signed-shift, conversion, and address-wrap semantics.
- Endianness, alignment, memory permissions, and whether accesses denote ordinary memory or externally observable registers.
- Exact declarations and overlap relationships of shared storage, including G-D’s underlying load width.
- Ownership, dependency mutation, failure, interruption, concurrency, and reentrancy behavior.
- Accuracy of the represented function boundary and reachable control flow.

Annotations concerning omitted unreachable material and overlapping symbols are not independent proof of reachability or layout.

## Evidence

Established behavior above comes from static inspection of the supplied representation: declared input forms, explicit access widths, separate shared reads, retained values, store/call ordering, arithmetic expressions, and the unconditional terminal loop.

Initialization or control programming remains inferred intent only. No runtime tests, memory traces, call traces, or independent executable inspection have been performed.
