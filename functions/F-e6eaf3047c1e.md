<!-- Trusted provenance: F-e6eaf3047c1e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e6eaf3047c1e

## Purpose

F-e6eaf3047c1e performs a state-dependent action on a receiver object. Its visible behavior has three outcomes:

- When a byte in a related object is zero, invoke two dependencies, including one with the numeric argument 2000.
- Otherwise, when either of two ordered checks returns nonzero, invoke a receiver dispatch entry with the numeric argument 16.
- Otherwise, obtain another object, query it through a dispatch entry, select one of two destination representations, construct a value using the third and fourth input words, deliver that value through a receiver dispatch entry, and invoke a cleanup-like dependency.

Every normally completed path returns the 32-bit value 1. This return value does not distinguish which action occurred or establish that any dependency succeeded.

The apparent intent is to choose between an immediate action, a state-specific receiver action, and an exit destination. The stronger behavioral contract is the branch and call sequence described below. Meanings such as “main menu,” “extras,” “enabled,” or “busy” are not established solely by the available evidence.

## Interface

### Inputs

The function accepts four machine-level arguments:

| Position | Established role |
|---|---|
| First | A receiver address used for field reads and indirect dispatch. |
| Second | A 32-bit input word that is not referenced by the visible body. |
| Third | A 32-bit input word copied into addressable temporary storage on the nonzero-byte path. |
| Fourth | A 32-bit input word copied into separate addressable temporary storage on the nonzero-byte path. |

The visible representation uses 32-bit words and 32-bit address-bearing fields. No semantic type is established for the second, third, or fourth argument. In particular, the third and fourth arguments are not proven to be integers, pointers, handles, or already initialized resource objects.

### Receiver and related-object layout

The function relies on these offsets, measured in bytes:

| Base | Offset | Visible use |
|---|---:|---|
| Receiver | 0x00 | Read an address of a dispatch table. |
| Receiver | 0xB0 | Read a 32-bit address of a related object. |
| Related object | 0x4C | Read one byte for the initial branch. |
| Related object | 0x2C | Form an interior address for a later dependency call. |
| Receiver dispatch table | 0xB8 | Read the callable entry used for the numeric-16 action. |
| Receiver dispatch table | 0x11C | Read the callable entry used to receive a constructed value. |
| Object returned by F-76b1c50b12f7 | 0x00 | Read an address of another dispatch table. |
| That dispatch table | 0x4C | Read the callable entry used to choose a destination. |

The related-object address is read again at later call sites. The function does not visibly retain a single related-object address for the entire operation.

The expression involving offset 0x2C forms an address; the visible function does not itself read the contents at that interior address.

### Output

On every visible normal return, the output is a 32-bit word equal to 1.

There is no separate visible error result, no validation result, and no returned indication of the selected destination.

### Preconditions

Normal completion requires the addresses and callable entries actually reached on the selected path to be valid for their respective accesses and calls. The function performs no visible null checks, bounds checks, dispatch-entry checks, or temporary-object validity checks.

Requirements for the contents and ownership of the third and fourth inputs are documented_only: they depend on external operations whose contracts are unavailable.

## Behavior

### Initial byte test

The first decision reads the related-object address from receiver offset 0xB0, then reads one byte at offset 0x4C within that object.

Only zero versus nonzero matters. No distinction between positive and negative byte interpretations affects the visible branch.

If the byte is zero:

1. F-426552162892 is invoked without explicit arguments.
2. After that call returns, F-979606fd565e is invoked with the receiver and the numeric argument 2000.
3. After that call returns, the function returns 1.

This path does not visibly initialize the two temporary words, perform either later state check, obtain the auxiliary object, select a destination, or invoke either receiver dispatch entry described below.

No conclusion is established about what the two dependencies do to the receiver, globals, memory, or resources.

### Preparation for the nonzero-byte path

If the initial byte is nonzero:

1. F-038056d82e13 is invoked without explicit arguments.
2. F-dc842e45211e is invoked with the receiver.
3. The third input word is copied into one addressable temporary word.
4. The fourth input word is copied into a second addressable temporary word.

These copies occur after both preparation calls return. They are 32-bit value copies; they do not themselves establish allocation, ownership transfer, reference-count changes, or deep copying.

The initial byte is not rechecked after either preparation call.

### Ordered state checks

After preparation, F-ce1760b0e2d3 is invoked with:

- The related-object address read from receiver offset 0xB0 at this stage.
- A second argument equal to zero.

Its result is compared with zero.

If that result is nonzero, F-748a75efd9e8 is not called.

If that result is zero, the function reads the related-object address from receiver offset 0xB0 again, adds 0x2C, and passes the resulting interior address to F-748a75efd9e8. That result is also compared with zero.

Consequently, the two checks have short-circuit behavior:

- A nonzero first result selects the numeric-16 receiver action immediately.
- A zero first result and nonzero second result select the same action.
- Two zero results select destination construction and delivery.

The results are used only as zero/nonzero discriminators. Their nonzero values are not forwarded or interpreted as distinct error codes.

Because the related-object field is reloaded, mutation by an earlier dependency can affect which object supplies a later argument. It is not safe to describe both checks as operating on an immutable initial snapshot.

### Numeric-16 receiver action

If either state check returns nonzero, the function invokes the receiver’s dispatch entry at table offset 0xB8 with:

- The receiver.
- The numeric argument 16.

The result of this dispatch, if any, is not visibly used. Following normal return from the dispatch, the function returns 1.

The destination-selection, construction, delivery, and cleanup-like calls are absent from this branch. The two previously initialized temporary words have no further visible use on this path.

### Destination selection

If both state checks return zero, F-76b1c50b12f7 is invoked without explicit arguments.

The returned address is treated as an object. The function reads its dispatch-table address and invokes the entry at table offset 0x4C with:

- That returned object as receiver.
- A 32-bit value read from a global location.

The global argument is read after F-76b1c50b12f7 returns. The evidence does not establish its semantic type, whether it overlaps another symbol, or whether any preceding dependency can modify it.

The dispatch result selects between two static-address representations:

- A zero result selects an address one byte beyond the base of one static datum.
- A nonzero result selects the base address of another static datum.

The static-data labels suggest main-menu and extras destinations, respectively. The actual bytes and the complete strings are not supplied. In particular, the one-byte adjustment on the zero-result branch must not be silently normalized into a presumed full destination name.

### Construction, delivery, and cleanup-like call

After selecting the destination representation, F-9b9c1c7483f4 is invoked with these arguments, in this order:

1. The address of the temporary word initially containing the fourth input.
2. The selected static address.
3. The address of the temporary word initially containing the third input.

The dependency’s 32-bit return value is then passed to the receiver’s dispatch entry at table offset 0x11C, along with the receiver.

After that dispatch returns normally, F-8a5aadac202f is invoked with the address of the temporary word initially containing the fourth input.

The function then returns 1.

The cleanup-like call receives the temporary storage’s address, not necessarily its original contents. F-9b9c1c7483f4 can potentially modify either temporary through the supplied addresses. Whether the later receiver dispatch can affect that storage indirectly is unknown.

The visible sequence establishes that the cleanup-like call occurs after delivery returns normally. It does not establish cleanup on exceptional control flow, a nonreturning call, or an invalid access.

## Side effects

### Directly established effects

The visible body:

- Reads receiver fields, a related-object byte, dispatch tables, callable entries, and one global word.
- Initializes two local 32-bit temporary words on the nonzero-byte path.
- Exposes addresses of those temporary words to dependencies on the destination branch.
- Invokes the dependencies and indirect dispatch entries in the order specified above.

There are no visible direct assignments to receiver fields, related-object fields, or global storage.

This does **not** imply that caller-visible state is unchanged. Every invoked dependency or dispatch entry can have effects not described by the available evidence.

### Ownership and lifetime

No direct allocation or deallocation operation is established in the visible body.

F-9b9c1c7483f4 and F-8a5aadac202f have a construction-and-cleanup-shaped usage pattern, but their names and signatures are insufficient to establish resource ownership.

In particular, the evidence does not establish:

- Whether either incoming word represents an owned resource.
- Whether construction consumes, borrows, replaces, or retains either input.
- Whether the constructed return value aliases either temporary.
- Whether delivery copies or retains the constructed value.
- Whether the cleanup-like call destroys, releases, resets, or merely inspects its argument.
- Whether dependencies retain pointers to the temporary storage beyond the calls.

The temporary storage is local to this invocation. Any use beyond that lifetime requires an external contract that is not available here.

### Errors and abnormal completion

There is no visible recovery logic, explicit failure return, or validation before dereferencing addresses.

Zero results from the two state checks and the auxiliary dispatch are ordinary branch selectors in this function, not established failures.

A fault, exception, nonlocal transfer, or nonreturning dependency can prevent later calls and the final return. Their exact behavior is documented_only.

## Dependencies

| Dependency | Visible interaction |
|---|---|
| F-426552162892 | No explicit arguments; called only when the initial byte is zero. |
| F-979606fd565e | Receives the receiver and 2000 after F-426552162892 returns. |
| F-038056d82e13 | No explicit arguments; first call on the nonzero-byte path. |
| F-dc842e45211e | Receives the receiver after F-038056d82e13 returns. |
| F-ce1760b0e2d3 | Receives a freshly read related-object address and zero; result controls short-circuiting. |
| F-748a75efd9e8 | Receives a freshly formed related-object interior address; called only when the preceding check returns zero. |
| F-76b1c50b12f7 | Supplies the object used for destination selection. |
| F-9b9c1c7483f4 | Receives two temporary-storage addresses and a selected static address; supplies the value delivered to the receiver. |
| F-8a5aadac202f | Receives the fourth-input temporary’s address after delivery returns. |

The three indirect dispatch entries are additional dependencies. Their target identities and full contracts are unknown. Their visible locations and arguments are specified under Interface and Behavior.

No dependency is assumed to preserve globals, preserve receiver fields, or own or release memory.

## Acceptance examples

These are conditional acceptance criteria derived from static evidence, not executed tests. Each assumes valid reached addresses and normal return from every invoked dependency.

### Initial byte is zero

Given an initial related-object byte of zero:

- F-426552162892 precedes F-979606fd565e.
- F-979606fd565e receives the receiver and 2000.
- Neither state-check dependency is invoked.
- Neither destination construction nor either receiver dispatch is performed.
- The return value is 1.

The third and fourth inputs do not participate in this visible path.

### First check is nonzero

Given a nonzero initial byte and a nonzero result from F-ce1760b0e2d3:

- Both preparation calls occur first.
- F-748a75efd9e8 is skipped.
- The receiver dispatch at offset 0xB8 receives 16.
- Destination selection and cleanup-like processing are skipped.
- The return value remains 1.

A negative nonzero check result has the same branch effect as any other nonzero result.

### Second check is nonzero

Given a nonzero initial byte, a zero first-check result, and a nonzero second-check result:

- Both checks execute in order.
- The second receives the related-object interior address at offset 0x2C.
- The numeric-16 receiver action occurs.
- Destination construction does not occur.

### Both checks are zero

Given zero results from both checks:

- The auxiliary object is obtained and queried.
- A zero query result selects the first static representation with its one-byte displacement.
- A nonzero query result selects the other representation.
- Construction precedes receiver delivery.
- The cleanup-like call follows normal return from delivery.
- The function returns 1 regardless of the normally returning delivery result.

### Related-object field changes during a dependency

If a preceding dependency changes the receiver’s related-object field, a subsequent visible reload uses the changed field. Acceptance must not require later checks to use the address observed during the initial byte test.

## Uncertainties

The following are documented_only:

- Exact application meaning of the initial byte, both state checks, 2000, and 16.
- Exact static-data contents and destination text.
- Semantic type and purpose of the global argument.
- Contracts and side effects of all direct and indirect dependencies.
- Ownership and lifetime rules for the temporary contents and delivered value.
- Behavior under invalid addresses, malformed objects, exceptions, reentrancy, or concurrent mutation.
- Whether any dependency retains pointers to local temporary storage.

The apparent exit-routing purpose is inferred intent, not a substitute for these missing contracts.

## Evidence

Established static evidence consists of the supplied function body, its explicit 32-bit word operations, byte access, offsets, branch structure, argument flow, and dependency-ID mapping.

The contract distinguishes those observations from inferred destination and cleanup semantics. Static-data labels alone do not establish string contents or resource behavior.

No runtime tests, execution traces, dependency implementations, or independent memory-layout validation were available. No runtime behavior has been claimed as observed.
