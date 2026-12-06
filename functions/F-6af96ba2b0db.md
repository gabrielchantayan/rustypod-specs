<!-- Trusted provenance: F-6af96ba2b0db; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6af96ba2b0db

## Purpose

F-6af96ba2b0db specifies a recovered stateful operation whose visible effects are ordered dependency calls, direct memory accesses, arithmetic transformations of ambient and returned words, and a software interrupt with immediate `0xA8`.

No application-level purpose is established. In particular, the evidence does not identify an allocator, object protocol, device interface, serializer, or ownership-management operation.

The supplied representation contains one displayed execution path, ending at an invalid-instruction boundary rather than an ordinary return. This contract preserves the displayed data dependencies and event ordering. Its applicability to actual execution remains conditional on the correctness of instruction recovery, function boundaries, and recovered calling conventions.

## Interface

### Inputs and results

No explicit parameters or normal return value are established. The operation nevertheless consumes:

- An entry-time control word determining the first call target.
- An entry-time address whose byte at displacement `+1` is read.
- An entry-time byte used by the first direct store.
- An entry-time unsigned 32-bit word used to form two early selector sources.
- Results and secondary-register outputs of unresolved dependencies.
- Memory contents at subsequently derived addresses.

The recovered parameterless signature therefore does not establish a self-contained, zero-input interface.

Observable outputs comprise direct memory writes, dependency-call events and displayed arguments, the interrupt event, and any dependency effects. No success indicator, error result, or ordinary completion convention is established.

### Widths and notation

Bytes are 8 bits, halfwords 16 bits, ordinary words 32 bits, and split call results 64 bits. Splitting a 64-bit result means taking its low and high 32-bit halves, independently of memory endianness.

Mathematical labels below are contract-only names for retained values, not additional memory fields. Unless expressly stated otherwise:

- Right shifts of unsigned words are logical.
- A byte or halfword store retains only the low 8 or 16 bits.
- Scaled-address expressions describe address formation, not validated arrays or allocations.
- Word equations use the recovered 32-bit word model. Wrapping conclusions involving signed shifts or signed overflow are conditional on corresponding machine-level behavior; portable signed-language semantics are not established.

A **selector update at base \(B\), with value \(v\)** consists of a fresh unsigned byte read at \(B+1\), followed by a byte write of the low byte of \(v\) at the read byte plus `0x11`. The destination consequently lies from `0x11` through `0x110`. Each occurrence performs its own selector read unless capture and reuse are explicitly stated.

### Call identification

Each Behavior subsection has a separately numbered call sequence. For example, call 3 in subsection 2 is dependency F-02.03. The Dependencies section records every displayed call target in that order.

A call has no displayed arguments unless the Behavior section specifies them. This is a statement about the representation, not proof that the actual callee consumes no ambient register or stack inputs.

Later events are conditional on every earlier call, access, and interrupt permitting continuation. No callee is assumed to preserve globals, preserve unspecified machine state, borrow rather than retain pointers, or refrain from releasing memory.

## Behavior

### 1. Entry calls, initial selector, and retained control word

There are 23 calls in this subsection.

Call 1 uses the entry control word plus `0xFFE` as its target. Call 2 returns a word. Before call 3, the operation reads the byte at the entry address plus one, then writes the entry byte at that selector plus `0x11`. Call 3 receives the result of call 2 shifted left by two.

Calls 4–7 follow; call 7 supplies a word. Call 8 receives that word shifted left by two and the captured initial selector shifted right by one.

Call 9 supplies an unsigned word, retained here as \(C\). Call 10 receives \(C\), followed by call 11. A selector update then writes zero using the entry unsigned word shifted right by nine as its base.

Call 12 receives the secondary output associated with call 11. Call 13 supplies a word forwarded as the sole displayed argument to call 14. Calls 15–18 follow, with call 18 supplying another word. A second selector update writes zero at the same arithmetic source as the earlier clear, but rereads its selector. Call 19 receives the result of call 18 shifted left by two.

Calls 20–23 follow. Call 23 supplies a 64-bit result for the next subsection. The retained derived value \(Q=C\mathbin{\gg}9\) is used later.

### 2. Split-result forwarding and initial word stores

There are 16 calls.

Call 1 receives three transformations of the preceding 64-bit result: its low half shifted left by two, its high half, and its low half shifted left by 29.

Call 2 supplies another 64-bit result. Let \(W\) be its low half. Call 3 receives \(W\), the high half, an address represented at stack displacement `0x1E0`, and \(W\) again.

After call 4, \(W\) is stored as a word at four times that call’s recovered secondary output plus `0x14`. Call 5 receives the secondary output shifted left by four.

Call 6 supplies a word. Call 7 receives that word and \(C\mathbin{\gg}24\). Calls 8–11 follow; call 11 supplies unsigned word \(V\). The operation stores \(W\) at \(4V+0x14\), then call 12 receives \(4V\).

Calls 13–16 occur before two consecutive word stores at \(Q+0x34\): first \(4V\), then \(8V\). No call separates these stores. The secondary output associated with call 16 is an input to the next subsection.

### 3. Duplicate stores and selector-field extraction

There are 22 calls.

Call 1 receives \(C\mathbin{\gg}19\), the preceding secondary output, and \(V\) shifted left by five. Calls 2–5 follow; call 5 supplies a word. Its left-shift-by-two value is stored twice, in two distinct word-write events, at \(8V+0x34\).

After calls 6–10, a selector update at base \(8V\) writes the low byte of \((V\mathbin{\&}0x1FFFFFFF)\mathbin{\gg}19\).

Call 11 receives the secondary output associated with call 10. Call 12 supplies a 64-bit result. Call 13 receives its low half, its high half, and \((V\mathbin{\&}0x1FFFFFFF)\mathbin{\gg}12\).

Calls 14–17 follow; call 17 supplies a word. A fresh selector update at base \(8V\) writes zero. Call 18 receives the result of call 17 shifted left by two.

Calls 19–22 follow. The result of call 22 supplies the first arguments of the next subsection.

### 4. Halfword store and successive scaled-reference stores

There are 36 calls.

Call 1 receives the preceding result shifted left by two in both displayed argument positions. Call 2 supplies a word. Its low halfword is stored at \(4Q+0x14\), and call 3 receives the full word.

Call 4 supplies index \(J\). The full word from call 2 is stored at \(4J+0x14\). Call 5 receives \(J\) shifted left by four. Calls 6–9 follow; call 9 supplies index \(K\). The operation stores \(J\) shifted left by four at \(4K+0x14\), then call 10 receives \(4K\).

Calls 11–14 follow; call 14 supplies index \(L\). A word store places \(4L\) at \(16L+0x14\). Call 15 receives \(4L\) and zero. Calls 16–19 follow; call 19 supplies index \(M\). The retained \(4L\) is stored at \(4M+0x14\), and call 20 receives \(4M\).

Calls 21–24 follow; call 24 supplies index \(N\). The operation stores \(4N\) at \(16N+0x14\). Call 25 receives \(4N\) three times. Call 26 supplies a word forwarded to call 27.

Calls 28–31 follow; call 31 supplies index \(O\). The retained \(4N\) is stored at \(4O+0x14\), and call 32 receives \(4O\).

Calls 33–36 follow; call 36 supplies a word. A selector update at base \(B=N\times0x80000\) writes that word shifted left by two. This base remains in use through subsection 6 and the pre-interrupt part of subsection 7.

### 5. Selector capture, paired state stores, and replacement

There are 58 calls.

Call 1 receives the preceding result shifted left by two. Call 2 supplies a word forwarded to call 3. Calls 4–7 follow; call 7 supplies a word.

The selector at \(B+1\) is read and captured as unsigned \(S_0\); zero is written at \(S_0+0x11\). Call 8 receives the result of call 7 shifted left by two. After calls 9–12, separate word stores place \(S_0\) first at \(S_0+0x68\), then at \(4S_0+0x14\).

Call 13 receives \(S_0,S_0,0,S_0\), in that order. Calls 14–17 follow; call 17 supplies index \(J\). The operation stores \(S_0\) at \(4J+0x14\), and call 18 receives \(4J\).

Calls 19–22 follow; call 22 supplies index \(K\). The operation stores \(4K\) at \(16K+0x14\). Call 23 receives \(4K,4K,K\) shifted left by five. Call 24 supplies a word forwarded to call 25.

Calls 26–29 follow; call 29 supplies index \(L\). A word store places the retained \(4K\) at \(4L+0x14\). Call 30 receives \(4L\).

Calls 31–34 follow; call 34 supplies unsigned word \(T\). A fresh selector \(S_1\) is read at \(B+1\), and the low byte of \(T\) shifted left by two is stored at \(S_1+0x11\). Call 35 receives \(4S_1\), \(T\) shifted left by two, and \(T\) shifted left by 20.

Call 36 supplies a word forwarded to call 37. Call 38 supplies another word forwarded to call 39. Calls 40–43 follow; call 43 supplies a word.

The selector at \(B+1\) is reread and retained as \(S\). Its destination receives the low byte of \((T\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 44 receives the result of call 43 shifted left by two.

After calls 45–48, the operation stores \(S\) at \(S+0x68\), then stores \(T\) shifted left by two at \(4S+0x14\). Call 49 receives \(S\) in all four positions.

Calls 50–53 follow; call 53 supplies a word. Before call 54, the word at \(4S+0x14\) is overwritten with \(S\mathbin{\gg}2\), using the captured selector rather than a new read. Call 54 receives the result of call 53 shifted left by two.

Calls 55–58 follow; call 58 supplies unsigned word \(A\).

### 6. Self-based stores, extracted-field stores, and retained scales

There are 46 calls.

Before call 1, two word stores occur in this order: \(4A\) at \(4A+0x24\), then \(S\) shifted left by three at \(4A+0x14\). Define the retained extracted field \(E=(A\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 1 receives \(S\mathbin{\gg}2\) and \(4A\).

Calls 2–5 follow; call 5 supplies index \(J\). The next stores place \(E\) at \(E+0x24\), then \(4J\) at \(E+0x14\). Call 6 receives \(4J\).

Calls 7–10 follow. Let \(Z\) denote the unsigned secondary output associated with call 10. A word store places \(Z\) shifted left by 18 at \(4Z+0x14\). Call 11 receives \(4J-S\).

Call 12 supplies word \(W\). Call 13 receives \(W\) and \(Z\mathbin{\gg}2\). Calls 14–17 follow; call 17 supplies a word. The retained \(W\) is stored at \(Z+0x14\). Call 18 receives the result of call 17 shifted left by two.

After calls 19–22, a word store places \(R=Z\times0x40000\) at \(Z\times0x100000+0x14\). Call 23 receives \(R\). Call 24 supplies a 64-bit result; call 25 receives its low half, high half, and \(Z\mathbin{\gg}2\).

Calls 26–29 follow; call 29 supplies index \(K\). The retained \(R\) is stored at \(4K+0x14\), and call 30 receives \(4K\).

Calls 31–34 follow; call 34 supplies index \(L\). A word store places \(4L\) at \(16L+0x14\). Call 35 receives the retained \(R\).

Call 36 supplies a 64-bit result. Call 37 receives its low half, high half, low half again, and its unsigned low half shifted right by two.

Calls 38–41 follow; call 41 supplies index \(M\). The operation stores \(4L\) at \(4M+0x14\), then call 42 receives \(4M\).

Calls 43–46 follow; call 46 supplies unsigned word \(T\). A selector update at the still-retained base \(B\) writes the low byte of \(T\) shifted left by two.

### 7. Clears, interrupt, and conditional continuation

There are 51 calls, with the interrupt between calls 24 and 25.

Call 1 receives \(T\) shifted left by two. Call 2 supplies a word forwarded to call 3. Calls 4–7 follow; call 7 supplies a word. A selector update at \(B\) writes the low byte of \((T\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 8 receives the result of call 7 shifted left by two.

After calls 9–12, a selector update at \(B\) writes zero. Call 13 receives zero. Call 14 supplies a word forwarded to call 15. Calls 16–19 follow; call 19 supplies a word. Another fresh selector update at \(B\) writes zero. Call 20 receives the result of call 19 shifted left by two.

Calls 21–24 follow. Let \(P\) be the result of call 24 shifted left by two. The software interrupt with immediate `0xA8` occurs next.

If execution continues, the next direct operation is a selector update at the old base \(B\), writing zero. Call 25 receives \(P,P,P,0\). Call 26 supplies a word forwarded to call 27.

Calls 28–31 follow; call 31 supplies a word. A selector update at base \(P\mathbin{\gg}2\) writes zero. Call 32 receives the result of call 31 shifted left by two.

Calls 33–36 follow; call 36 supplies a word. Another fresh selector update at \(P\mathbin{\gg}2\) writes zero. Call 37 receives that result shifted left by two in both positions.

After calls 38–41, the separately named global G-01 is assigned exactly zero, followed by another selector update at \(P\mathbin{\gg}2\), also writing zero. G-01’s access width is not established.

Define \(H=P\) shifted left by 19. Call 42 receives \(H,0,H,H\). Calls 43–46 follow; call 46 supplies a word. A further selector update at \(P\mathbin{\gg}2\) writes zero. Call 47 receives the result of call 46 shifted left by two.

Calls 48–51 follow; call 51 supplies index \(J\). At base \(4J\), a word is read from `+0x74`, and its low byte is written to `+1`. The next subsection begins with a separate reread of that word location.

### 8. Word-to-byte copies and high-byte-selected updates

There are 52 calls.

Call 1 receives a fresh word read from \(4J+0x74\), then \(H+0x0C\) twice, then \(4J\). The earlier byte-copy read is not reused for this argument.

Call 2 supplies a word forwarded to call 3. Calls 4–7 follow; call 7 supplies index \(K\). A word at \(4K+0x74\) is captured, and its low byte is written at \(4K+1\). Call 8 receives \(4K\).

After calls 9–12, the captured full word is stored at four times the secondary output associated with call 12 plus `0x14`. Call 13 receives that secondary output twice, \((H+0x0C)\) shifted left by 19, and zero.

Call 14 supplies word \(I\), forwarded to call 15. Calls 16–19 follow; call 19 supplies index \(L\). A word store clears \(4L+0x14\), and call 20 receives \(4L\).

Calls 21–24 follow; call 24 supplies index \(M\). A word store places \(4M\) at \(16M+0x14\). A separate word read at \(4M+0x14\) supplies its unsigned high byte \(D\). Define retained \(X=I\) shifted left by 19. Call 25 receives \(4M,4M,M\) shifted left by five.

Calls 26–29 follow; call 29 supplies index \(N\). The retained \(4M\) is stored at \(4N+0x14\), and call 30 receives \(4N\).

Calls 31–34 follow; call 34 supplies unsigned word \(T\). A selector update at base \(D\) writes \(T\) shifted left by two. Call 35 receives that shifted value twice, followed by \(D\) shifted left by two.

Calls 36–39 follow; call 39 supplies a word. A fresh selector update at \(D\) writes the low byte of \((T\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 40 receives the result of call 39 shifted left by two.

Calls 41–44 follow; call 44 supplies unsigned word \(U\). The low byte of \(U\) shifted left by two is written first directly at \(X+0x0F\), then through a selector update at base \(X\times0x400\).

Define \(Y=(X\mathbin{\&}0x3FFFFF)\) shifted left by eight. Calls 45–47 follow; call 47 supplies a word. A fresh selector update at \(X\times0x400\) writes the low byte of \((U\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 48 receives the result of call 47 shifted left by two.

After calls 49–52, a selector update at \(Y\times0x80000\) writes zero.

### 9. Distinct late `+4` inputs and ordered `+0x74` sampling

There are 44 calls.

Call 1 receives \(Y\) shifted left by three twice, then \(Y\), then zero. Calls 2–5 follow; call 5 supplies a word. The selector at \(Y\times0x80000+1\) is captured as unsigned \(S_0\), and zero is written at \(S_0+0x11\). Call 6 receives the result of call 5 shifted left by two.

After calls 7–10, a word at \(S_0+0x74\) is read and its low byte copied to \(S_0+1\). Define \(Z=Y\times0x100000\). Call 11 receives \(Z,Y,(Y\mathbin{\&}0x1FFF)\) shifted left by 17, and \(S_0\).

Call 12 supplies a 64-bit result. Call 13 receives its low half, high half, low half again, and \((Y\mathbin{\&}0xFFF)\) shifted left by 18.

Calls 14–17 follow; call 17 supplies index \(J\). A word at \(4J+0x74\) is read and its low byte copied to \(4J+1\). Call 18 receives \(4J\).

After calls 19–22, a selector update at \(Z\) writes zero. Call 23 receives the secondary output associated with call 22.

Call 24 supplies a word retained as address-like input \(A\). Call 25 receives \(A\). Calls 26–29 follow; call 29 supplies a word. A fresh selector update at \(Z\) writes the low byte of \(Z\mathbin{\gg}24\). Call 30 receives the result of call 29 shifted left by two.

Calls 31–34 follow. Define \(V\) as the result of call 34 shifted left by two. A word read at \(A+4\) supplies \(D\). A selector update at base \(D\) writes zero. Call 35 receives \(V\) three times.

Calls 36–39 follow; call 39 supplies a word. The operation now reads a byte at \((D\mathbin{\gg}2)+1\), retaining its zero-extended value as \(S\), then writes zero at \(S+0x11\). This second byte source is derived from the captured `+4` word, not from the preceding selector byte. Call 40 receives the result of call 39 shifted left by two.

Calls 41–44 follow; call 44 supplies a word. Three direct accesses then occur in this order:

1. Capture word \(E\) from \(V+4\).
2. Capture word \(W\) from \(S+0x74\).
3. Write the low byte of \(W\) at \(S+1\).

The two `+4` reads therefore have different bases and different later uses.

### 10. Retained `+4` fields and later indexed stores

There are 46 calls.

Call 1 receives \(W\), \(V\) shifted left by 19 twice, and the preceding result shifted left by two. Call 2 supplies a word. The captured \(E\) is logically shifted right by 22 and retained as \(D\). Call 3 receives the result of call 2 and \(W\mathbin{\gg}2\).

Calls 4–7 follow; call 7 supplies index \(J\). A word at \(4J+0x74\) is captured, and its low byte copied to \(4J+1\). Call 8 receives \(4J\).

After calls 9–12, the captured full word is stored at four times the secondary output associated with call 12 plus `0x14`. Call 13 receives that secondary output.

Call 14 supplies a word. Call 15 receives it and two copies of \((D\mathbin{\&}0x1FF)\) shifted left by 21. Calls 16–19 follow; call 19 supplies index \(K\). The operation stores \(D\) shifted left by 23 at \(4K+0x14\). Call 20 receives \(4K\).

Calls 21–24 follow; call 24 supplies unsigned word \(T\). A word store places \(4T\) at \(16T+0x14\). Retain \(M=T\mathbin{\&}0x3FFFFFFF\), \(F=M\mathbin{\gg}2\), and \(R=4T\). Call 25 receives \(M\).

Calls 26–29 follow; call 29 supplies index \(N\). The operation stores \(M\) at \(4N+0x14\), and call 30 receives \(4N\).

Calls 31–34 follow; call 34 supplies unsigned word \(U\). First, the low byte of \(8N\) is written at the earlier captured \(W+1\). Next, \(U\) shifted left by two is stored as a word at \(8N+0x34\). Call 35 receives \(U\) shifted left by two.

Call 36 supplies a word forwarded to call 37. Retain \(B=U\mathbin{\&}0x3FFFFFFF\). Calls 38–41 follow; call 41 supplies a 64-bit result. The low byte of \(8N\) is written at \(B+1\); the high half of the new result then overwrites the word at \(8N+0x34\). Call 42 receives its low half shifted left by two.

Calls 43–46 follow; call 46 supplies a word. Retain \(L=16N\). A byte write places the low byte of \(L\) at \((B\mathbin{\gg}20)+0x11\). A second byte write places the low byte of retained \(R\) at \(L+0x0D\).

### 11. Exact low-address writes and the derived `+7` store

There are 45 calls.

Call 1 receives the preceding result shifted left by two twice. Call 2 supplies unsigned word \(U\). Call 3 receives \(U,U\mathbin{\gg}3\). Calls 4–7 follow; call 7 supplies a word.

The named byte global at absolute address `0x11` receives the low byte of retained \(L=16N\). The next byte store again writes the low byte of retained \(R\) at \(L+0x0D\). Call 8 receives the result of call 7 shifted left by two.

Calls 9–12 follow; call 12 supplies unsigned word \(T\). Before further calls, the operation stores retained \(R\) as a word at \(B+0x14\), then writes the low byte of \(B\) shifted left by one at \(B+0x0D\).

Define \(A=32T\), \(C=T\) shifted left by seven, and \(G=(T\mathbin{\&}0x07FFFFFF)\mathbin{\gg}17\). Calls 13–15 follow; call 15 supplies a word \(J\). The operation stores \(C\) at \(A+0x14\), then writes the low byte of \(J\) shifted left by two at \(A+0x0D\). Call 16 receives \(J\) shifted left by two.

After calls 17–20, a byte store at \(G+7\) writes the low byte of the earlier retained masked-result field \(F\) shifted left by one. A selector update at base \(A\) then writes the low byte of \(G\). Call 21 receives \(J\) shifted left by 21 in all three positions.

Call 22 supplies unsigned word \(P\), retained through the final subsection. Call 23 receives \(P\). Calls 24–27 follow; call 27 supplies a word. A fresh selector at \(A+1\) is captured as \(S\), and zero is written at \(S+0x11\). Call 28 receives the result of call 27 shifted left by two.

After calls 29–32, define \(Q=2S\). The byte at \(A+0x0D\) receives the low byte of \(P\mathbin{\gg}3\), and the named byte global at absolute address `0x0D` receives \(S\). Call 33 receives \(Q,0x98,0x260\).

Call 34 occurs before call 35 receives its recovered unsigned secondary output shifted right by three. Calls 36–39 follow; call 39 supplies a word. Call 40 receives that word shifted left by two and itself supplies a word.

Before call 41, the operation writes the low byte of retained \(P\mathbin{\gg}3\) at \(Q+0x0D\), then writes exactly `0xC0` to absolute address `0x0D`. Call 41 receives the result of call 40 shifted left by two.

Calls 42–45 follow; call 45 supplies word \(K\). The operation stores \(K\) shifted left by two at \(Q+0x24\), then reads unsigned word \(Z\) at \(Q+0x74\). Retain \(H=K\) shifted left by five.

These `+0x0D` writes have distinct bases and values: \(L\) with retained \(R\), \(B\) with \(B\) shifted left by one, \(A\) with two successive result-derived bytes, \(Q\) with the retained \(P\mathbin{\gg}3\), and absolute zero with \(S\) followed by `0xC0`.

### 12. Final word updates, selector writes, and terminal boundary

There are 40 calls.

Call 1 receives \(Z\), \(Z\) shifted left by one, retained \(H\), and \((Z\mathbin{\&}0x7FFFFFFF)\mathbin{\gg}2\). After calls 2–5, \(H\) is stored at \(Z+0x24\). Call 6 receives a fresh word read at \(Z+0x74\).

Calls 7–10 follow; call 10 supplies a 64-bit result with low half \(L\) and unsigned high half \(U\). A word store places retained \(P\mathbin{\gg}3\) at \(4U+0x14\). Call 11 receives \(L\) shifted left by two three times, then \(U\mathbin{\gg}3\).

Call 12 supplies another 64-bit result. Call 13 receives its low half, high half, low half again, and unsigned high half shifted right by three.

Calls 14–17 follow; call 17 supplies index \(J\). The earlier \(L\) shifted left by two is stored at \(4J+0x14\), and call 18 receives \(4J\).

Calls 19–22 follow; call 22 supplies unsigned word \(T\). A selector update at base \(Z\) writes \(T\) shifted left by two.

Calls 23–25 follow; call 25 supplies a word. A fresh selector update at \(Z\) writes the low byte of \((T\mathbin{\&}0x3FFFFFFF)\mathbin{\gg}20\). Call 26 receives the result of call 25 shifted left by two.

Calls 27–30 follow; call 30 supplies a word. A selector update at base \((T\text{ shifted left by two})\times0x400\) writes zero. Call 31 receives \(T\) shifted left by five twice, \(T\) shifted left by two, and the result of call 30 shifted left by two.

Calls 32–35 follow; call 35 supplies a word. A fresh selector update at the same arithmetic base writes zero. Call 36 receives the result of call 35 shifted left by two.

Calls 37–40 follow. The representation then ends at its invalid-instruction boundary. No normal return, recovery action, or further direct access is established.

## Side effects

### Access validity, overlap, and arithmetic

No displayed checks establish address validity, alignment, bounds, non-nullness, or write permission. Reached execution requires an environment permitting the indicated accesses, including low absolute addresses and potentially unaligned word locations.

Selectors are unsigned bytes, not established pointers or handles. Reads and writes may overlap; the supplied global-storage warning prevents assuming disjoint named objects. Endianness, volatile semantics, concurrency, and memory-mapped behavior are unknown.

Under a 32-bit wrapping model, subsection 8’s \(X\) has its low 19 bits clear. Consequently \(Y=(X\mathbin{\&}0x3FFFFF)\) shifted left by eight has its low 27 bits clear. Both \(Y\times0x80000\) and \(Y\times0x100000\) are then zero. The corresponding selector sources in subsection 9 are byte address `0x1`; their values still require fresh reads. This does not establish that those accesses are safe or intended.

Duplicate stores and overwritten stores remain distinct access events. Final memory contents alone do not capture the contract.

### Ownership and errors

No allocation, release, reference-counting, or ownership-transfer rule is established. The stack address passed in subsection 2 has unknown bounds, initialization, interpretation, and permitted lifetime. No dependency is assumed to stop using it when the call returns.

There is no displayed error return, validation branch, cleanup path, rollback, or transactional guarantee. Earlier effects remain observable if a later access, dependency, interrupt, or control transfer prevents continuation.

## Dependencies

All dependency identities and true calling conventions remain unresolved. The following inventory preserves call-site distinctions and displayed target derivations without treating the calls as one interchangeable helper.

For numeric anchors in the table, a suffix such as `D895` denotes address `0x08820000 + 0xD895`. Each listed anchor normally forms its call target by adding `0xFFE`. The exceptions follow the table.

Symbols \(\Sigma01\) through \(\Sigma27\) denote distinct referenced code-symbol anchors. Their numeric resolution is **documented_only**; their symbol spelling is not part of this contract. Distinct call IDs do not prove distinct ultimate callees.

Within each row, anchors correspond consecutively to that subsection’s call IDs.

| Call IDs | Ordered target anchors |
|---|---|
| F-01.01–F-01.23 | entry control; D895; D897; D8A3; D8A5; D8A7; Σ01; Σ02; Σ03; Σ04; D8D7; D8D9; D90F; D911; D927; D929; D92B; D92D; D92F; D93B; D93D; D93F; D941 |
| F-02.01–F-02.16 | D943; D957; D959; D96F; D971; D997; D999; D9BB; D9BD; D9BF; D9C1; D9C3; D9CF; D9D1; D9D3; D9D5 |
| F-03.01–F-03.22 | D9D7; DA4F; DA51; DA53; DA55; DA57; DA63; DA65; DA67; DA69; DA6B; DA9F; DAA1; DAB7; DAB9; DABB; DABD; DABF; DACB; DACD; DACF; DAD1 |
| F-04.01–F-04.36 | DAD3; Σ05; DAE9; DAFF; DB01; DB4F; DB51; DB53; DB55; DB57; DB63; DB65; Σ06; DB69; DB6B; DBE7; DBE9; DBEB; DBED; DBEF; DBFB; DBFD; DBFF; DC01; DC03; DC67; DC69; Σ07; DC81; DC83; DC85; DC87; DC93; DC95; DC97; DC99 |
| F-05.01–F-05.58 | DC9B; DCFB; DCFD; DD13; DD15; DD17; DD19; DD1B; Σ08; DD29; DD2B; DD2D; DD2F; DDAB; DDAD; DDAF; Σ09; Σ10; DDBF; DDC1; DDC3; DDC5; DDC7; DE27; DE29; Σ11; DE41; DE43; DE45; DE47; DE53; DE55; DE57; DE59; DE5B; DEAF; DEB1; DEBB; DEBD; DED3; DED5; DED7; DED9; DEDB; Σ12; DEE9; DEEB; DEED; DEEF; DF6B; DF6D; DF6F; Σ13; Σ14; DF7F; DF81; DF83; DF85 |
| F-06.01–F-06.46 | DF87; Σ15; E001; E003; E005; E007; E013; E015; E017; E019; E01B; E047; E049; E06B; E06D; E06F; E071; E073; E07F; E081; E083; E085; E087; E0E7; E0E9; E0FF; E101; E103; E105; E107; E113; E115; E117; E119; E11B; E17B; E17D; E193; E195; E197; E199; E19B; E1A7; E1A9; E1AB; E1AD |
| F-07.01–F-07.51 | E1AF; E20F; E211; E227; E229; E22B; E22D; E22F; E23B; E23D; E23F; E241; E243; E2A3; E2A5; E2BB; E2BD; E2BF; E2C1; E2C3; E2CF; E2D1; E2D3; E2D5; E2D7; E337; E339; E34F; E351; E353; Σ16; Σ17; E363; E365; E367; E369; E36B; E73F; E741; E743; E745; E747; E7BF; E7C1; E7C3; E7C5; E7C7; E7D3; E7D5; E7D7; E7D9 |
| F-08.01–F-08.52 | E7DB; E83F; E841; E857; E859; E85B; E85D; E85F; E86B; E86D; E86F; E871; E873; E8B7; E8B9; E8CF; E8D1; E8D3; Σ18; E8D7; E8E3; E8E5; E8E7; E8E9; E8EB; E963; E965; E967; E969; E96B; E977; E979; E97B; E97D; E97F; E9F7; E9F9; E9FB; E9FD; E9FF; EA0B; EA0D; EA0F; EA11; EA13; EA93; EA95; EA97; EAA3; EAA5; EAA7; EAA9 |
| F-09.01–F-09.44 | EAAB; EB0B; EB0D; EB27; EB29; EB2B; EB37; EB39; EB3B; EB3D; EB3F; EB9F; EBA1; EBB7; EBB9; EBBB; EBBD; EBBF; EBCB; EBCD; EBCF; EBD1; EBD3; EC17; EC19; EC2F; EC31; EC33; EC35; EC37; EC43; EC45; EC47; EC49; EC4B; ECC3; ECC5; ECC7; ECC9; ECCB; ECD7; ECD9; ECDB; ECDD |
| F-10.01–F-10.46 | ECDF; ED43; ED45; ED5B; ED5D; ED5F; ED61; ED63; ED6F; ED71; ED73; ED75; ED77; EDBB; Σ19; EDD3; EDD5; EDD7; EDD9; EDDB; EDE7; EDE9; EDEB; EDED; EDEF; EE67; EE69; EE6B; EE6D; EE6F; EE7B; EE7D; EE7F; EE81; EE83; Σ20; Σ21; EEFF; EF01; EF03; EF05; EF07; EF13; EF15; EF17; EF19 |
| F-11.01–F-11.45 | EF1B; EF57; EF59; EF6F; Σ22; EF73; EF75; EF77; Σ23; EF85; EF87; EF89; EF8B; EFE3; EFE5; EFE7; EFF3; EFF5; EFF7; EFF9; EFFB; Σ24; F049; F05F; F061; F063; F065; F067; F073; F075; F077; F079; F07B; F0DB; F0DD; F0F3; F0F5; F0F7; F0F9; F0FB; Σ25; F107; F109; F10B; F10D |
| F-12.01–F-12.40 | F10F; F15F; F161; F163; F165; F167; F173; F175; F177; Σ26; Σ27; F1B7; F1B9; F1CF; F1D1; F1D3; F1D5; F1D7; F1E3; F1E5; F1E7; F1E9; F1EB; F26B; F26D; F26F; F27B; F27D; F27F; F281; F283; F2E3; F2E5; F2FF; F301; F303; F30F; F311; F313; F315 |

Nondefault target increments:

| Call IDs | Increment |
|---|---:|
| F-01.12 | `0xFD8` |
| F-02.05 | `0xF64` |
| F-03.11 | `0xFF6` |
| F-04.25; F-05.23 | `0xF8A` |
| F-05.01, F-05.35, F-05.37 | `0xFEC` |
| F-06.11 | `0xFC0` |
| F-06.23, F-06.35; F-07.01, F-07.13, F-07.25 | `0xFF6` |
| F-08.01; F-10.01 | `0xF90` |
| F-08.13; F-09.01, F-09.11, F-09.23; F-10.13, F-10.35; F-11.01; F-12.11, F-12.31 | `0xFEC` |
| F-11.21 | `0xEE8` |
| F-11.33 | `0xF60` |
| F-11.40 | `0xE08` |

F-INT-01 identifies the interrupt event selected by immediate `0xA8`, not a verified ordinary function. F-END-01 identifies the displayed terminal invalid-instruction boundary. Their service meanings and actual control-transfer behavior are unresolved.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Unsigned selector.** A selector byte of `0xFF` selects destination `0x110`, not a sign-extended address.

2. **Fresh sampling.** If two selector reads separated by calls return `3` and `9`, their destinations are `0x14` and `0x1A`. Substituting the first selector for the second is inconsistent with the displayed accesses.

3. **Store widths.** A halfword-source word of `0x89ABCDEF` contributes only `0xCDEF` to the subsection 4 halfword store. A byte store of `0x1234567F` shifted left by two writes `0xFC`.

4. **Ordered paired writes.** If subsection 6 begins with \(A=3\) and \(S=5\), its first stores write word `12` at `0x30`, then word `40` at `0x20`. These precede the later extracted-field-based pair.

5. **Distinct `+4` dependencies.** In subsection 9, if the first captured `+4` word is `0x100`, the initial clear reads its selector at `0x101`. The later transformed-source read occurs at `0x41`. Neither read substitutes for the separate word capture at \(V+4\).

6. **Captured field survives later reads.** If the second captured `+4` word is `0xFFC00000`, its retained right-shift-by-22 value is `0x3FF`. Subsection 10’s duplicated masked arguments are then `0x3FE00000`; its shifted word-store value is `0xFF800000` under 32-bit wrapping. Later memory changes do not replace that captured input.

7. **Repeated word sampling.** At the subsection 7/8 boundary, if the two reads from the same `+0x74` address return different words, the byte copy uses the first word’s low byte while F-08.01 receives the second full word.

8. **Derived `+7` byte.** If retained \(F=0x83\) and the later derived base \(G=4\), subsection 11 writes byte `0x06` at address `0x0B`.

9. **Exact named-global values.** If retained \(N=0x13\), the explicit absolute-address `0x11` store writes `0x30`, the low byte of \(16N\). The absolute-address `0x0D` writes are the captured selector \(S\), then `0xC0`; they are not the neighboring derived-address stores.

10. **Separate duplicate writes.** The two identical subsection 3 word stores remain two access events, even when no intervening observer changes memory.

11. **Interrupt continuation.** If F-INT-01 never returns, no post-interrupt event is required. Pre-interrupt effects are not rolled back.

12. **No guaranteed final state.** A dependency that prevents continuation after a nonzero write can prevent its later clear. No unconditional final-zero invariant is established.

## Uncertainties

The following are **documented_only**:

- Correctness of the recovered function boundary, complete instruction stream, and displayed straight-line control flow.
- Actual dependency identities, calling conventions, return widths, and preservation rules.
- Whether secondary outputs and retained values accurately model the original machine’s data flow.
- Numeric resolution of symbolic code anchors.
- Address width and the treatment of overflowing signed arithmetic or signed left shifts.
- Alignment requirements, endianness, volatile behavior, concurrency, and memory-map permissions.
- G-01’s width and complete identity, and the extent of overlapping global storage.
- Stack-object bounds, initialization, pointer-retention rules, and ownership consequences.
- Interrupt service meaning, register and memory effects, return convention, and continuation.
- Whether the terminal boundary represents an actual trap, incomplete recovery, or an incorrect function extent.

The repeated selector updates suggest state manipulation, but that is inferred intent only. No stronger application interpretation is established.

## Evidence

The evidence is solely the supplied static representation and its recovery warnings. It establishes the displayed access widths, value dependencies, call-site ordering, target-anchor arithmetic, argument transformations, interrupt immediate, explicit global values, and lack of a displayed normal return.

The ordered descriptions retain known direct effects independently of unresolved dependency behavior. Unknown callees can change memory or prevent continuation; that does not erase the accesses and dependencies displayed between calls.

No runtime tests, execution traces, external dependency validation, or independent implementation inspection have been performed. No snapshot hash or independently verified provenance is asserted.
