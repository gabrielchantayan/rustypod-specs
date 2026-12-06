<!-- Trusted provenance: F-9e0a74eaa4d2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-9e0a74eaa4d2

## Purpose

F-9e0a74eaa4d2 performs an ordered sequence of memory mutations, unresolved dependency invocations, register-derived operations, and a software interrupt. The supplied representation ends at an abnormal instruction boundary, not an ordinary return.

A domain-level purpose is **documented_only**. Repeated offsets suggest structured state manipulation, but the evidence does not establish an initializer, serializer, device operation, or other application protocol.

The contract below preserves call multiplicity, explicit arguments, retained values, and intervening memory effects. Every later event is conditional on earlier events completing and execution continuing.

## Interface

### Inputs and entry state

The sole declared argument is an unsigned 32-bit **input word**, denoted \(P\). It is used both arithmetically and as an address component.

Additional entry dependencies are:

- A 32-bit **entry payload**, denoted \(H\).
- A 32-bit **entry base**, denoted \(B\).
- A link-related value determining the first indirect target.
- Separately exposed secondary-register words.
- Memory contents and the execution environment.

The first memory effect is a four-byte write of \(H\) at \(P+0x14\). There is no preceding validation.

The source does not establish valid address ranges, alignment requirements, null handling, a calling convention sufficient to supply the implicit inputs, or ownership requirements.

### Outputs and completion

No explicit return value or ordinary return is represented. The final boundary is an abnormal bad-instruction marker. Normal completion, recoverable errors, and any omitted continuation are **documented_only**.

### Widths and arithmetic

Explicit accesses comprise unsigned byte reads, byte writes, two-byte writes, and four-byte reads and writes. A byte used as an address component is zero-extended, not loaded as a pointer.

Unsigned 32-bit arithmetic is modulo \(2^{32}\). Byte and two-byte writes retain the low eight and sixteen bits respectively. Unsigned right shifts are logical.

Some intermediate expressions are presented with signed types. For those expressions, the numerical descriptions below use the intended 32-bit machine-word interpretation; portable signed-overflow and signed-shift semantics are not established.

Byte order, access atomicity, volatility, and alignment behavior are unknown.

## Behavior

### Reading the ordered contract

Each numbered block identifies locally distinguishable dependency sites. For example, block 01’s sites a–e have opaque IDs F-D01a through F-D01e. These identify **sites**, not proven-distinct implementations.

Within a block, sites execute alphabetically. Unless a site’s explicit arguments are listed, that site has **no explicit arguments shown**; this does not establish absence of register or global inputs. Effects described after the call sequence follow its final site. Effects explicitly placed between sites retain that position.

The notation \(r_{01a}\) means the represented 32-bit result of F-D01a. For a represented 64-bit result, \(L_{01a}\) and \(U_{01a}\) mean its low and high 32-bit halves. These are document labels, not source identifiers or declarations of a calling convention.

A **selector publication from base \(X\)** means a fresh unsigned byte read at \(X+1\), followed by a byte write at that byte’s value plus \(0x11\). The payload is truncated to eight bits. Each separately specified publication includes its own fresh read.

A **record-byte copy at base \(X\)** means a four-byte read at \(X+0x74\), followed by writing its low byte at \(X+1\). No additional read is implied unless stated.

All retained quantities below are values represented as carried forward by the supplied dataflow. This does not assert that dependencies preserve physical registers, globals, or memory.

### Entry, duplicate stores, and initial forwarding

1. **01, a–e.** First write \(H\) at \(P+0x14\), four bytes. Site a receives \(P\); its target is the incoming link-related value plus `0xffe`. After sites b–e, write \(P\), then \(2P\), as distinct four-byte writes at \(B+0x34\).

2. **02, a–e.** Site a receives \((B\mathbin{\&}0x3fffffff)\gg10\), a represented secondary-register word, and \(P\ll3\). After site e, write \(r_{02e}\ll2\) twice consecutively, four bytes each, at \(2P+0x34\).

3. **03, a–e.** After all five calls, publish from base \(2P\) the value \((P\mathbin{\&}0x7fffffff)\gg21\). Only input bits 21–28 reach the byte destination.

4. **04, a–g.** Site a receives another represented secondary-register word. Site b supplies a represented 64-bit result. Site c receives \(L_{04b}\), \(U_{04b}\), and \((P\mathbin{\&}0x7fffffff)\gg14\). After sites d–g, publish zero from base \(2P\), using a fresh selector read.

5. **05, a–g.** Site a receives \(r_{04g}\ll2\). Sites b–e follow; site f receives two copies of \(r_{05e}\ll2\). Site g supplies a payload. Write its low sixteen bits at \(4B+0x14\).

6. **06, a–b.** Site a receives the complete \(r_{05g}\). After site b, write that complete four-byte payload at \(4r_{06b}+0x14\).

7. **07, a–e.** Site a receives \(r_{06b}\ll4\). After site e, write that same scaled value at \(4r_{07e}+0x14\), four bytes.

8. **08, a–e.** Site a receives \(4r_{07e}\). After site e, write \(4r_{08e}\) at \(16r_{08e}+0x14\).

9. **09, a–e.** Site a receives \(4r_{08e}\) and zero. After site e, write \(4r_{08e}\) at \(4r_{09e}+0x14\).

10. **10, a–e.** Site a receives \(4r_{09e}\). After site e, write \(4r_{10e}\) at \(16r_{10e}+0x14\).

11. **11, a–g.** Site a receives three copies of \(4r_{10e}\). Site b supplies a payload forwarded to site c. After sites d–g, write \(4r_{10e}\) at \(4r_{11g}+0x14\).

12. **12, a–e.** Site a receives \(4r_{11g}\). After site e, establish the retained selector-source base \(S=0x80000r_{10e}\), and publish \(r_{12e}\ll2\) from \(S\).

### Retained selectors and scaled records

13. **13, a–g.** Site a receives \(r_{12e}\ll2\); site c receives site b’s result. After site g, freshly read the selector at \(S+1\), retain its unsigned value as \(T\), and write zero at \(T+0x11\).

14. **14, a–e.** Site a receives \(r_{13g}\ll2\). After site e, write \(T\) at \(T+0x68\), then \(T\) at \(4T+0x14\), four bytes each.

15. **15, a–e.** Site a receives \(T,T,0,T\), in that order. After site e, write \(T\) at \(4r_{15e}+0x14\).

16. **16, a–e.** Site a receives \(4r_{15e}\). After site e, write \(4r_{16e}\) at \(16r_{16e}+0x14\).

17. **17, a–g.** Site a receives \(4r_{16e},4r_{16e},r_{16e}\ll5\). Site c receives site b’s result. After site g, write \(4r_{16e}\) at \(4r_{17g}+0x14\).

18. **18, a–e.** Site a receives \(4r_{17g}\). Retain site e’s unsigned result as \(Q\). Freshly read the selector at \(S+1\), publish \(Q\ll2\), and retain this selector for the next call.

19. **19, a–i.** Site a receives that selector shifted left two, \(Q\ll2\), and \(Q\ll20\). Site c receives site b’s result; site e receives site d’s result. After sites f–i, freshly read the selector at \(S+1\), retain it as \(V\), and publish \((Q\mathbin{\&}0x3fffffff)\gg20\). Only original bits 20–27 reach the byte write.

20. **20, a–e.** Site a receives \(r_{19i}\ll2\). After site e, write \(V\) at \(V+0x68\), then \(Q\ll2\) at \(4V+0x14\).

21. **21, a–e.** Site a receives four copies of \(V\). After site e, overwrite \(4V+0x14\) with \(V\gg2\), four bytes. The intervening calls separate this overwrite from block 20.

22. **22, a–e.** Site a receives \(r_{21e}\ll2\). After site e, write \(4r_{22e}\) at \(4r_{22e}+0x24\), then \(V\ll3\) at \(4r_{22e}+0x14\). Retain \(A=(r_{22e}\mathbin{\&}0x3fffffff)\gg20\).

23. **23, a–e.** Site a receives \(V\gg2\) and \(4r_{22e}\). After site e, write \(A\) at \(A+0x24\), then \(4r_{23e}\) at \(A+0x14\).

24. **24, a–e.** Site a receives \(4r_{23e}\). After site e, a represented secondary-register word \(E\) supplies both address and payload: write \(E\ll18\) at \(4E+0x14\). Retain \(E\) for subsequent arithmetic.

25. **25, a–g.** Site a receives \(4r_{23e}-V\). Site b supplies a payload; site c receives that payload and \(E\gg2\). After sites d–g, write the payload at the represented secondary-word address plus \(0x14\). That address is expressed using the same secondary-word reference as block 24; physical-register preservation is not separately established.

26. **26, a–e.** Site a receives \(r_{25g}\ll2\). After site e, write \(0x40000E\) at \(0x100000E+0x14\). Retain the payload as \(K\).

27. **27, a–g.** Site a receives \(K\); site b supplies a represented 64-bit result; site c receives \(L_{27b},U_{27b},E\gg2\). After sites d–g, write \(K\) at \(4r_{27g}+0x14\).

28. **28, a–e.** Site a receives \(4r_{27g}\). After site e, write \(4r_{28e}\) at \(16r_{28e}+0x14\).

29. **29, a–g.** Site a receives \(K\). Site b supplies a represented 64-bit result. Site c receives \(L_{29b},U_{29b},L_{29b},L_{29b}\gg2\). After sites d–g, write \(4r_{28e}\) at \(4r_{29g}+0x14\).

### Clears, interrupt, and overlapping global assignment

30. **30, a–e.** Site a receives \(4r_{29g}\). Retain site e’s result as \(N\), then publish \(N\ll2\) from \(S\).

31. **31, a–g.** Site a receives \(N\ll2\); site c receives site b’s result. After site g, publish \((N\mathbin{\&}0x3fffffff)\gg20\) from \(S\).

32. **32, a–e.** Site a receives \(r_{31g}\ll2\). After site e, publish zero from \(S\).

33. **33, a–g.** Site a receives zero; site c receives site b’s result. After site g, publish zero from \(S\) again.

34. **34, a–e.** Site a receives \(r_{33g}\ll2\). Retain \(W=r_{34e}\ll2\), issue software interrupt `0xa8`, and, only if execution resumes, publish zero from \(S\).

35. **35, a–g.** Site a receives \(W,W,W,0\); site c receives site b’s result. Retain \(D=W\gg2\). After site g, publish zero from \(D\).

36. **36, a–e.** Site a receives \(r_{35g}\ll2\). After site e, publish zero from \(D\).

37. **37, a–e.** Site a receives two copies of \(r_{36e}\ll2\). After site e, retain \(J=W\ll19\). Perform the explicit overlapping-global zero assignment, **then** freshly read the selector at \(D+1\) and clear its selected byte. The zero payload and ordering are established; the global assignment’s storage width and aliasing extent are not.

38. **38, a–e.** Site a receives \(J,0,J,J\). After site e, publish zero from \(D\).

39. **39, a–e.** Site a receives \(r_{38e}\ll2\). After site e, perform a record-byte copy at \(X=4r_{39e}\).

40. **40, a–g.** Before site a, reread four bytes at \(X+0x74\). Site a receives this **fresh** value, \(J+0x0c,J+0x0c,X\). Site c receives site b’s result. After site g, perform a record-byte copy at \(Y=4r_{40g}\), retaining the four-byte read as \(M\).

41. **41, a–e.** Site a receives \(Y\). After site e, write retained \(M\) at \(4E_2+0x14\), where \(E_2\) is the separately exposed secondary-register word for this stage.

42. **42, a–g.** Site a receives \(E_2,E_2,(J+0x0c)\ll19,0\). Site c receives site b’s result. After site g, write four-byte zero at \(4r_{42g}+0x14\).

### Read-derived selectors and large-shift collapse

43. **43, a–e.** Site a receives \(4r_{42g}\). After site e, write \(F=4r_{43e}\) at \(16r_{43e}+0x14\). Then read four bytes at \(F+0x14\), retaining its top byte as \(G\). Retain \(Z=r_{42b}\ll19\).

44. **44, a–e.** Site a receives \(F,F,r_{43e}\ll5\). After site e, write \(F\) at \(4r_{44e}+0x14\).

45. **45, a–e.** Site a receives \(4r_{44e}\). Retain site e’s result as \(O\), then publish \(O\ll2\) from \(G\).

46. **46, a–e.** Site a receives \(O\ll2,O\ll2,G\ll2\). After site e, publish \((O\mathbin{\&}0x3fffffff)\gg20\) from \(G\).

47. **47, a–e.** Site a receives \(r_{46e}\ll2\). Retain site e’s result as \(R\). Write the low byte of \(R\ll2\) at \(Z+0x0f\), then publish that same byte from \(0x400Z\). Retain \(I=(Z\mathbin{\&}0x3fffff)\ll8\).

48. **48, a–c.** After the three calls, publish \((R\mathbin{\&}0x3fffffff)\gg20\) from \(0x400Z\).

49. **49, a–e.** Site a receives \(r_{48c}\ll2\). After site e, publish zero from \(0x80000I\).

50. **50, a–e.** Site a receives \(I\ll3,I\ll3,I,0\). After site e, freshly read the selector at \(0x80000I+1\), retain it as \(C\), and clear \(C+0x11\).

51. **51, a–e.** Site a receives \(r_{50e}\ll2\). After site e, perform a record-byte copy at \(C\).

52. **52, a–g.** Site a receives \(0x100000I,I,(I\mathbin{\&}0x1fff)\ll17,C\). Site b supplies a represented 64-bit result. Site c receives \(L_{52b},U_{52b},L_{52b},(I\mathbin{\&}0xfff)\ll18\). After sites d–g, perform a record-byte copy at \(4r_{52g}\).

53. **53, a–e.** Site a receives \(4r_{52g}\). After site e, publish zero from \(0x100000I\).

54. **54, a–g.** Site a receives a separately exposed secondary-register word \(E_3\); site c receives site b’s result. After site g, publish \((0x100000I)\gg24\) from base \(0x100000I\).

55. **55, a–e.** Site a receives \(r_{54g}\ll2\). After site e, retain \(K_2=r_{55e}\ll2\). Read four bytes at \(r_{54b}+4\), retain the word as \(V_2\), and publish zero from \(V_2\).

56. **56, a–e.** Site a receives three copies of \(K_2\). After site e, freshly read the byte at \((V_2\gg2)+1\), retain it as \(T_2\), and clear \(T_2+0x11\).

57. **57, a–e.** Site a receives \(r_{56e}\ll2\). After site e, first read four bytes at \(K_2+4\), retaining \(M_2\). Then read four bytes at \(T_2+0x74\), retaining \(N_2\), and write its low byte at \(T_2+1\).

58. **58, a–g.** Site a receives \(N_2,K_2\ll19,K_2\ll19,r_{57e}\ll2\). Site c receives site b’s result and \(N_2\gg2\). Retain \(Q_2=M_2\gg22\). After site g, perform a record-byte copy at \(4r_{58g}\), retaining the four-byte read as \(P_2\).

59. **59, a–e.** Site a receives \(4r_{58g}\). After site e, write \(P_2\) at \(4E_4+0x14\), using this stage’s separately exposed secondary-register word.

60. **60, a–g.** Site a receives \(E_4\). Site c receives site b’s result and two copies of \((Q_2\mathbin{\&}0x1ff)\ll21\). After site g, write \(Q_2\ll23\) at \(4r_{60g}+0x14\).

The large-shift relationships are material: \(Z\) has nineteen low zero bits; \(I\) can contain bits only at positions 27–29. Consequently, \(0x80000I\) and \(0x100000I\) are zero under unsigned 32-bit arithmetic. The corresponding selector-source reads in blocks 49, 50, 53, and 54 therefore occur at absolute address `1`. This does not authorize caching their contents across calls or intervening writes.

### Final-stage retained bases and global writes

61. **61, a–e.** Site a receives \(4r_{60g}\). After site e, retain \(A_2=4r_{61e}\), write it at \(16r_{61e}+0x14\), and retain \(B_2=r_{61e}\mathbin{\&}0x3fffffff\) and \(D_2=B_2\gg2\).

62. **62, a–e.** Site a receives \(B_2\). After site e, write \(B_2\) at \(4r_{62e}+0x14\). Retain this destination-producing index \(r_{62e}\).

63. **63, a–e.** Site a receives \(4r_{62e}\). After site e, retain \(X_2=8r_{62e}\). Write its low byte at **\(N_2+1\)**, then write \(r_{63e}\ll2\), four bytes, at \(X_2+0x34\).

64. **64, a–g.** Site a receives \(r_{63e}\ll2\); site c receives site b’s result. Site g supplies a represented 64-bit result. Retain \(C_2=r_{63e}\mathbin{\&}0x3fffffff\). After site g, write the low byte of \(X_2\) at **\(C_2+1\)**, then write \(U_{64g}\), four bytes, at \(X_2+0x34\). Thus the two offset-`0x34` stores share a base, but their preceding byte writes do not.

65. **65, a–e.** Site a receives \(L_{64g}\ll2\). After site e, retain \(Y_2=16r_{62e}\). Write its low byte at \((C_2\gg20)+0x11\), then write the low byte of \(A_2\) at \(Y_2+0x0d\). The first destination here is computed directly, without a selector read.

66. **66, a–g.** Site a receives two copies of \(r_{65e}\ll2\). Site c receives \(r_{66b}\) and \(r_{66b}\gg3\). After site g, write the low byte of **\(Y_2\)** to absolute address **`0x11`**, then again write the low byte of \(A_2\) at \(Y_2+0x0d\).

67. **67, a–e.** Site a receives \(r_{66g}\ll2\). After site e, write \(A_2\), four bytes, at \(C_2+0x14\), then the low byte of \(C_2\ll1\) at \(C_2+0x0d\). Retain \(Z_2=32r_{67e}\), \(J_2=r_{67e}\ll7\), and \(G_2=(r_{67e}\mathbin{\&}0x7ffffff)\gg17\).

68. **68, a–c.** After the three calls, write \(J_2\), four bytes, at \(Z_2+0x14\), then the low byte of \(r_{68c}\ll2\) at \(Z_2+0x0d\).

69. **69, a–e.** Site a receives \(r_{68c}\ll2\). After site e, write the low byte of \(D_2\ll1\) at \(G_2+7\), then publish \(G_2\) from \(Z_2\).

70. **70, a–g.** Site a receives three copies of \(r_{68c}\ll21\). Site c receives site b’s result. Retain \(R_2=r_{70b}\). After site g, freshly read the selector at \(Z_2+1\), retain it as \(S_2\), and clear \(S_2+0x11\).

71. **71, a–e.** Site a receives \(r_{70g}\ll2\). After site e, retain the byte \(F_2\) comprising the low eight bits of \(R_2\gg3\). Write \(F_2\) at \(Z_2+0x0d\), then write the retained, freshly read selector **\(S_2\)** to absolute byte address **`0x0d`**.

72. **72, a–h.** Site a immediately follows that absolute-address write and receives **\(2S_2,0x98,0x260\)**. Site c receives a separately exposed secondary-register word \(E_5\gg3\). Sites d–g follow; site h receives \(r_{72g}\ll2\) and supplies another result. Then write \(F_2\) at \(2S_2+0x0d\), followed by **`0xc0` at absolute byte address `0x0d`**.

73. **73, a–e.** Site a follows the `0xc0` write and receives \(r_{72h}\ll2\). After site e, write \(r_{73e}\ll2\), four bytes, at \(2S_2+0x24\). Then read four bytes at \(2S_2+0x74\), retaining \(V_3\). Retain \(K_3=r_{73e}\ll5\).

74. **74, a–e.** Site a receives \(V_3,V_3\ll1,K_3,(V_3\mathbin{\&}0x7fffffff)\gg2\). After site e, write \(K_3\), four bytes, at \(V_3+0x24\).

75. **75, a–e.** Immediately before site a, read four bytes at \(V_3+0x74\); site a receives that value. Site e supplies a represented 64-bit result. Then write the complete 32-bit value \(R_2\gg3\) at \(4U_{75e}+0x14\), not merely the retained byte \(F_2\).

76. **76, a–g.** Site a receives three copies of \(L_{75e}\ll2\), followed by \(U_{75e}\gg3\). Site b supplies another represented 64-bit result. Site c receives \(L_{76b},U_{76b},L_{76b},U_{76b}\gg3\). After sites d–g, write \(L_{75e}\ll2\) at \(4r_{76g}+0x14\).

77. **77, a–e.** Site a receives \(4r_{76g}\). Retain \(O_3=r_{77e}\) and \(Q_3=O_3\ll2\). After site e, publish \(Q_3\) from \(V_3\).

78. **78, a–c.** After the three calls, publish \((O_3\mathbin{\&}0x3fffffff)\gg20\) from \(V_3\), using a fresh selector.

79. **79, a–e.** Site a receives \(r_{78c}\ll2\). After site e, publish zero from \(0x400Q_3\).

80. **80, a–e.** Site a receives \(Q_3\ll3,Q_3\ll3,Q_3,r_{79e}\ll2\). After site e, publish zero from \(0x400Q_3\) again, with another fresh selector read.

81. **81, a–e.** Site a receives \(r_{80e}\ll2\). After the remaining four calls, execution reaches the represented abnormal instruction boundary. No ordinary return is established.

## Side effects

The operation directly reads and writes addresses derived from the input, entry state, dependency results, retained memory words, byte selectors, and fixed low addresses.

A selector publication targets an address from `0x11` through `0x110`, inclusive. These are byte-derived addresses; they must not be silently replaced with pointer-field accesses.

Calls may inspect intermediate memory, change later selector reads, alter globals, invalidate addresses, or perform additional effects. Duplicate writes and fresh reads remain distinct events even when their values happen to match.

No allocation, release, ownership transfer, borrowing guarantee, or lifetime convention is established. Passing a word to a dependency does not establish how associated memory is treated.

There is no visible rollback. An access failure, nonreturning dependency, interrupt, or abnormal boundary can leave all earlier effects in place. The software interrupt’s external effects are unresolved.

## Dependencies

F-D01a through F-D81e, with each block’s stated final site letter, are opaque **call-site identities** used only in this contract. They do not assert separate implementations, common targets, or resolved signatures.

Their explicit argument order and represented result uses are established by the ordered account. Their other inputs, side effects, error behavior, memory ownership, and state-preservation guarantees are **documented_only**.

Several indirect targets use differing fixed displacements or embedded target constructions. Exact dependency resolution is unknown; similar call patterns are not evidence that sites may be merged, omitted, or reordered.

The interrupt environment and abnormal-instruction handling are additional unresolved execution dependencies, not ordinary function contracts.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry ordering.** If the initial write and dependencies complete, the four-byte write at \(P+0x14\) precedes F-D01a. The writes of \(P\) and \(2P\) at \(B+0x34\) occur in that order after F-D01e and before F-D02a.

2. **Duplicate writes.** Both block-02 writes must be observable as separate four-byte events when the destination exposes individual writes. Matching final contents alone is insufficient.

3. **Fresh selectors.** If block 03 reads selector `0x20` and block 04 reads `0x30`, their destinations are `0x31` and `0x41`. The later clear cannot use the earlier cached selector.

4. **Width distinction.** For \(r_{05g}=0x12345678\), block 05 writes the two-byte value `0x5678`; block 06 writes the four-byte value `0x12345678`. This example does not establish byte order.

5. **Input extraction.** For \(P=0x20000000\), block 03’s shifted value is `0x100`, so its byte payload is zero, provided execution reaches that publication.

6. **Interrupt termination.** If interrupt `0xa8` does not resume, the post-interrupt publication and blocks 35–81 need not occur. Earlier effects remain committed.

7. **Global-zero ordering.** If the overlapping-global zero assignment aliases the subsequent selector source, block 37 must read the selector after that assignment. Reading before it can change the selected destination.

8. **Record reread.** If the block-39 record-byte copy changes what a later read at \(X+0x74\) observes, F-D40a receives the later value, not the earlier read.

9. **Final shared destination, distinct byte bases.** In blocks 63–64, both four-byte stores target \(X_2+0x34\). Their payloads are respectively \(r_{63e}\ll2\) and \(U_{64g}\). The preceding byte writes target \(N_2+1\) and \(C_2+1\), which need not coincide.

10. **Known absolute payloads.** Block 66 writes the low byte of \(16r_{62e}\) at `0x11`. Block 71 writes \(S_2\) at `0x0d`, after the computed-destination write and before F-D72a. Block 72 writes `0xc0` at `0x0d`, after its computed-destination write and before F-D73a.

11. **Unsigned collapse.** Under the displayed unsigned widths, \(0x80000I=0\). Blocks 49 and 50 therefore read their selectors at address `1`, separately. Unbounded-integer arithmetic would not reproduce this address behavior.

12. **Full-word late publication.** If \(R_2\gg3=0x12345678\), the computed byte stores use `0x78`, while block 75 publishes the complete `0x12345678`.

## Uncertainties

The following remain **documented_only**:

- Domain purpose, caller-facing API, and valid entry-state combinations.
- Accuracy of the represented function boundary and completeness of control flow.
- Actual dependency targets, signatures, implicit inputs, and failure conventions.
- Physical interpretation of secondary-register references across calls.
- Architecture, byte order, alignment, and signed-looking overflow semantics.
- Address validity, volatility, aliasing, concurrency, and access atomicity.
- Storage width and full aliasing extent of the overlapping-global zero assignment.
- Interrupt privilege requirements, handler effects, and resumability.
- Actual terminal-instruction behavior and any normal completion convention.

These unknowns do not erase established payloads or ordering. In particular, the absolute byte writes, the overlapping-global zero payload, fresh selector reads, split-result forwarding, and final retained-base relationships remain part of the static contract.

## Evidence

**Established static evidence:** one declared unsigned 32-bit input; implicit entry-state dependencies; the ordered call sites and explicit arguments above; byte, two-byte, and four-byte accesses; retained and reread values; represented 64-bit result splitting; duplicate stores; low-address effects; interrupt `0xa8`; and an abnormal terminal boundary.

**Inferred intent:** recurring offsets and scaled publications suggest structured state manipulation. No more specific purpose is justified.

**Unknowns:** runtime validity, dependency semantics, ownership, complete machine behavior, and the unresolved items listed above.

No runtime tests have been performed. Acceptance examples express conditional consequences of static evidence, not observed executions.
