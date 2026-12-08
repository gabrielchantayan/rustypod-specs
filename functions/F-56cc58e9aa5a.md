<!-- Trusted provenance: F-56cc58e9aa5a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-56cc58e9aa5a

## Purpose

F-56cc58e9aa5a either returns a retained 64-bit value at a routing boundary or enters a stateful operation involving record publication, ordered indirect mutation, dependency calls, and exceptional-control requests.

Publishing the record is not completion. Subsequent effects can overwrite the record, its payload, shared state, or storage used to select later addresses. Neither rollback nor eventual ordinary return is established.

“Record,” “descriptor,” “anchor,” “node,” and “link” describe access roles, not application types or ownership. Established behavior below is conditional on execution reaching the relevant operation with valid arithmetic and accessible storage. Unresolved environmental behavior is marked **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs and result

| Argument | Width | Established role |
|---|---:|---|
| 1 | 32 bits | Low half of the initial selection; supplies the selected address. |
| 2 | 32 bits | High half of the initial selection; participates in lookup addressing and signed shifting. |
| 3 | 32 bits | No established direct use of its incoming value. |
| 4 | 32-bit address | Initial record cursor. |
| 5 | 64 bits | Retained ordinary result. Its storage address participates in arithmetic and is passed to F-D07. |
| 6 | 32 bits | Its invocation storage is cleared after a returning F-D07. |
| 7 | 32 bits | No established direct use of its incoming value. |
| 8 | Signed 32 bits | Its invocation storage later receives a four-bit left-shift result. |

The initial selection combines argument 2 as the high half and argument 1 as the low half. Selection replacement does not replace argument 5.

An immediate ordinary return yields the incoming argument-5 bits. A later ordinary return reads that storage after preceding effects; preservation is not guaranteed because indirect writes can alias it and F-D07 receives its address. Assignments to argument storage do not establish caller-visible output parameters.

### Implicit state and layouts

Implicit inputs include negative, zero, and overflow indicators; companion and payload-destination addresses; a lookup displacement; arithmetic and interaction-target state; supplementary invocation storage; and three mutation bytes used before any established assignment.

Represented addresses are 32 bits. Bytes, halfwords, and words are 8, 16, and 32 bits. Unsigned byte and halfword reads zero-extend; signed halfword reads sign-extend. Plain-character signedness and byte order are unresolved.

| Access role | Partial layout, in byte offsets |
|---|---|
| Record | Words at 0, 4, and 8; cursor advances by 12. |
| Selected storage | Words at 0, 4, 8, 12, 16, and 100. |
| Indirect destination source | Address-bearing word at 80. |
| Descriptor | Call inputs at 0 and 4; payload at 8; signed traversal at 20; destination at 24. |
| Companion | Character at 13; preparation-prefix word at 40. |

These are access requirements, not complete object definitions. Every reached access requires sufficient extent, lifetime, permission, accessibility, and applicable alignment. No validation is established.

In the mutation descriptions, an unqualified memory value or publication is a 32-bit word. Character publications are 8-bit writes; halfword publications are 16-bit writes. Narrowing does not validate the arithmetic or address formation preceding a write.

## Behavior

### Routing and replacement

Routing occurs before passage-specific indirect reads.

| Indicators | Outcome |
|---|---|
| Negative equals overflow; zero clear | Return retained result. |
| Negative equals overflow; zero set | Admit current selection. |
| Negative differs from overflow | Replace selection, regardless of zero. |

Every nonreturning passage first reads a signed halfword at **twice the numerical record-cursor address**. This is not record offset 2. Its sign-extended value initially supplies the mutation basis.

Replacement reads a plain character at selection-high-half plus companion. Its widened value becomes the lookup displacement. Following preparation rejection, supplementary invocation storage supplies the selection-high-half contribution instead.

Interaction-target state changes before F-D01. If F-D01 returns, its 64-bit result replaces the selection. Two distinct unsigned-byte reads then occur at displacement plus 9: the first supplies the numerical companion address; the second, shifted unsigned right by two, supplies classification.

Replacement publishes four shared words in this order:

1. A fresh unsigned byte from payload-destination offset 2, at 0x083ffe94.
2. Lookup displacement, at 0x083ffe98.
3. Companion address, at 0x083ffe9c.
4. Destination address, at 0x083ffea0.

Routing indicators are updated between the first and second publications. Routing then repeats. Under the represented subtraction and signed-conversion interpretation, classification-byte values 0–147 request replacement, 148–151 request admission, and 152–255 request return.

A replacement-induced return precedes another doubled-cursor halfword read. Repeated replacement has no established bound.

### Admission and preparation

Admission derives an initial payload by shifting the unsigned numerical destination address right by eight. It also evaluates a signed left shift of the selection high half by 25 and reads an unsigned byte at selected address plus lookup displacement. The shift and byte read occur even when preparation is bypassed.

Selection bit 39 requests preparation. Under strict signed-left-shift rules, the preliminary shift is defined only for high-half values 0–63; none sets bit 39. Direct preparation therefore requires a different arithmetic interpretation to have defined execution. Preparation is also represented as an exceptional continuation.

Preparation has a prefix whose effects survive rejection:

- The retained admission byte is widened and written at old-companion offset 40.
- An unsigned byte at that retained byte’s numerical value plus 7 supplies the descriptor address.
- Selected-storage offset 12 refreshes the companion.
- Selected-storage offset 16 supplies an indirect source, whose offset 80 refreshes the destination.

Descriptor-discovery addresses range from 7 through 262; descriptor values range from 0 through 255. These bounds establish neither access validity nor alignment.

A negative decision omits F-D02 and F-D03 and resumes replacement with the supplementary-storage lookup basis. Direct preparation uses the preliminary shift result as its decision; exceptional re-entry uses the retained final sign-extended halfword.

For a nonnegative decision, F-D02 receives selected-storage words at offsets 0, 4, and 8. Their mutual observation order is unspecified. F-D03 follows if F-D02 returns. Following a returning F-D03, descriptor payload, signed traversal, and destination are captured, in that order.

The companion becomes numerical address 0x083ffe58. Interaction-target state changes before F-D04 receives fresh descriptor words at offsets 0 and 4. Its result supplies the selected address. The captured traversal supplies the mutation basis, and its signed right shift by 20 supplies record arithmetic. No explicit descriptor recapture follows F-D04.

### Record publication

Publication crosses destinations in this order:

1. Payload word to the destination.
2. Selected address, arithmetic word, and companion address to record offsets 0, 4, and 8.
3. Record cursor advancement by 12 bytes.
4. Arithmetic narrowed to a character at companion offset 13.

Without accepted preparation, payload comes from the destination-address shift, arithmetic from the preliminary signed shift, and mutation basis from the routing halfword.

Below, **advanced cursor** means the incremented record cursor; **result-storage address** means the numerical address of argument-5 storage.

### Initial mutation and product chain

The initial observations are mutation-basis offset 116, mutation-basis unsigned byte at offset 5, and selected-storage offset 100, in that order. Call these the **root**, **root byte**, and **selected link**.

A halfword at companion plus root byte receives the narrowed root. Selected-link offset 84 receives itself. Root offsets 68 and 100 are captured before root offset 20 receives itself. The captured offset-100 link receives selected-link and root characters at offsets 17 and 9; root offset 13 receives the offset-68 character.

The first product is selected-link squared, followed by multiplication by the unsigned root byte. A halfword at product plus twice root receives root. Two further groups retain root and selected link but reread root offset 100:

- The first repeats both self-publications, multiplies the product by the selected-link square, repeats the link characters and root offset-20 publication, then writes root as a halfword at product plus twice selected link.
- The second repeats selected-link offset 84, the root-offset-100 read, root offset 20, another square multiplication, and both link characters.

These remain separate effects even when addresses coincide.

The shared slot at 0x08400478 has three distinct observations: a retained pointer base; a fresh pointer selecting an offset-100 arithmetic contribution; and a later pointer whose low byte supplies two character writes. Between the second and third observations, selected-link offset 4 supplies the **working base**, and current-product offset 20 supplies a product node.

The later shared-pointer byte goes to working-base offsets 29 and 9. A halfword containing working base goes to retained shared base plus product.

Successive product nodes are selected through fresh product-offset-20 reads. Their offset-84 self-publications, fresh working-base offset-100 link captures, working-base offset-20 self-publications, square multiplications, and link-offset-17/9 characters remain ordered. Between groups, working-base offsets 29 and 9 receive the preceding link, and a halfword at product plus link receives working base. The second node’s offset-84 and link-offset-17 publications repeat.

A further product-offset-20 read supplies an **unsigned node**. After another working-base pair of character writes and product-plus-link halfword, unsigned-node offset 84 receives itself. Working-base offsets 68 and 100 are captured before its offset-20 self-publication. The link receives unsigned-node and working-base characters.

A character at advanced cursor plus the offset-68 capture receives shared arithmetic contribution plus implicit arithmetic input. Adding result-storage address forms the **address-inclusive contribution**. Link offset 13 receives the offset-68 character.

A halfword at unsigned-node squared times current product, plus link, receives twice unsigned node. Subsequent operations use that doubled numerical node as a base:

- Unsigned-node offset 84 is republished.
- Doubled-node offsets 68 and 100 are read before its offset-20 self-publication.
- The new link receives unsigned-node and doubled-node characters.
- A cursor-relative character receives the address-inclusive contribution; link offset 13 receives the new offset-68 capture.
- Unsigned-node offsets 20 and 52 receive selected address and doubled node; link offset 84 receives selected address.
- A halfword at twice unsigned node plus link receives doubled node.

Another unsigned-node offset-84 publication precedes fresh doubled-node offset-68/100 captures and its offset-20 publication. Link characters repeat. A **retained arithmetic value** combines advanced cursor, the unsigned node’s high-bit indicator, the address-inclusive contribution, and twice result-storage address. Link offset 20 receives doubled node.

### Dependency boundary and controller/history mutation

The shared word at 0x08400570 supplies the **controller anchor**. Doubled-node offset 100 is then reread as the retained link. The initial routing halfword is also assigned to supplementary offset 0x060 before F-D05.

F-D05 receives selected address minus 128 bytes, the preceding doubled-node offset-68 capture, and a fresh unsigned-node offset-84 word. A separate function-associated target base is established before this call. F-D06 follows if F-D05 returns.

F-D06 returns two address-bearing 32-bit halves. The low half is the destination of two consecutive halfword writes containing that address narrowed to 16 bits. The high half is the destination of a third such write.

The advanced cursor receives its own narrowed address as a halfword. Its unsigned address shifted right by two is assigned to supplementary offsets:

0x1a8, 0x150, 0x1cc, 0x1e4, then 0x168, 0x184, 0x0d8, 0x158, 0x0a0, 0x120, 0x0f8, and 0x0b0.

Between the first four and remaining eight assignments, retained-link offset 10 receives the retained arithmetic value as a halfword. A zero word goes to shifted cursor plus 20.

A fresh retained-link offset-84 word is written at absolute 0x54. Controller offsets 52 and 116 are captured before absolute 0xc4 receives retained arithmetic. Retained-link offset 84 receives controller; controller offsets 20 and 84 receive shifted cursor and the offset-116 capture.

Controller’s offset-52 capture shifted unsigned right by four supplies a basis. Its unsigned halfword at offset 38 is widened into a word at the basis. That widened value later supplies an offset-100 address.

The incoming supplementary word at 0x2e8 shifted unsigned right by two supplies another contribution. It is published as a halfword at contribution plus retained link. Retained-link offset 68 is captured; controller offset 84 receives itself; retained-link offsets 17 and 9 receive controller and contribution characters.

The widened-halfword-derived offset-100 read precedes controller offset 9 and retained-link offset 13 publications. Controller offset 5 then supplies a fresh unsigned byte. Retained-link offset 52 receives retained arithmetic; result-storage address is added to the widened-value-derived link; retained-link offset 20 receives the captured offset-68 word.

The shared word at 0x08400718 supplies the **history anchor**. A signed left shift by one of retained-link offset 116 supplies its offset-52 publication. A halfword at twice retained link receives the result-storage-inclusive value. History offsets 9 and 84 receive that value’s character and retained link. The offset-52 publication repeats; retained-link offset 84 receives the result-storage-inclusive value.

The controller byte selects an offset-116 object. Retained-link offset 68 is reread. Following doubled-retained-link offset 84 and then offset 84 supplies a history node; the first link is separately reread to select an offset-17 character destination.

History-node offset 116 supplies a history link. Its offset-52 word is copied to controller-byte offset 52. Doubled-retained-link offset 84 receives controller byte. History-link offset 100 selects a destination whose offset 84 receives doubled retained link. History-node offset 116 is refreshed before that destination’s offset-13 character publication.

The byte-selected object supplies offsets 4 and 20 and an unsigned byte at 50. The refreshed history link supplies another offset-100 capture. Doubled-retained-link offset 1 receives the offset-4 character; the offset-20 object receives history-node and refreshed-link characters at 17 and 9. The offset-50 byte is captured before offset 13 receives the refreshed-link character.

That byte selects an offset-16 word. Before its offset 96 is followed, the refreshed history link receives itself at offset 116. The resulting offset-96 object later receives itself at offset 96.

### Expansion and constant publications

Call the preceding offset-20 object the **expansion base**. Its offset 84 is captured before a word at twice expansion base plus 116. Twice expansion base plus 84 receives that word; the offset-96 self-publication follows; expansion-base offset 68 receives the captured offset-84 word.

A character at controller byte plus that capture receives expansion base shifted left by one. The doubled-address word’s offset 20 supplies an expansion link. Expansion-base offset 17 receives itself; four-times-expansion-base offset 9 receives the doubled-address word; expansion-base offset 84 receives itself.

Twice expansion link forms the **expanded link**. The doubled-address word’s offset 9 receives expansion base. Expansion-base offset 100 and doubled-address-word offset 68 are captured in order. The doubled expansion base receives the offset-100 capture, expanded link, and offset-100 capture at offsets 68, 84, and 116.

Its offset-17 character receives expanded link, then expansion link, with an intervening byte publication at expanded-link offset 8. Expansion-base offset 17 receives the offset-100 character. Further ordered effects include doubled-base offset 68 receiving expansion base; alternating expansion-base offset-9 characters; a halfword at expanded link plus expansion base; expansion-base, doubled-base, and quadrupled-base offset-84 publications; expansion-base offset 17; and a byte at expanded-link offset 24.

The shared slot at 0x08400660 supplies a retained **expansion anchor**. Quadrupled-base offset 20 and doubled-base offset 100 are captured. A fresh shared-slot observation selects the offset-52 destination for the latter capture.

Retained-anchor offset 21 receives the offset-20 character; quadrupled-base offset 13 receives expanded link; expanded-link offset 80 receives itself. Anchor offsets 52 and 68 receive quadrupled base and the offset-100 capture. Anchor offset 100 is captured before its offset-17 character publication. Quadrupled-base offset 20 is reread as the **constant-publication base**. Expansion-base offset 29 receives anchor; expanded-link offset 12 receives a byte of itself.

Expansion-base offset 68 supplies a **bridge**, copied to offset 52. Bridge offset 68 supplies the **bridge contribution**. Constant-publication-base offset 17 receives the earlier offset-20 character. Twice its offset-4 word plus 9 selects a character destination for the anchor-offset-100 capture.

Constant-publication-base offset 20 supplies the **constant node**. Bridge offset 68 receives constant-publication base. Constant-node unsigned byte at offset 1 is retained for exceptional re-entry. A fresh base-offset-20 capture precedes reciprocal node-offset-84 and base-offset-52 publications.

The constant-publication sequence includes:

- Word 0x6d at retained byte plus 84.
- Fresh constant-node offset-64 destination captures, interleaved with byte 0x3d at node offset 12 and reciprocal publications.
- Word 0x6d, then later 0x61, at successive captured destinations plus 84.
- Node-offset-17 characters from a captured destination and then the anchor link; node offset 68 receives that link between them.
- Absolute byte 0x31 receiving constant-publication base, followed by separate reads supplying node offset 21; base offset 13 receives the retained base-offset-20 capture.
- The latest destination’s offset-84 self-publication.
- Base offset 20, node offset 20, and base offset 20 receiving constant node, in that order.
- Word 0x6c at node offset 96; destination characters at node offsets 17 and 13.

Absolute byte 0x29 receives constant node. Absolute 0x35 receives a fresh 0x29 read. A halfword at anchor-link offset 32 receives constant node. Absolute word 0x64 is captured. Constant-publication-base offset 84 receives itself; its offset 9 receives a later fresh 0x29 read.

### Anchor chain and overflow comparison

The next anchors have independent identities:

| Role | Source |
|---|---|
| First | Shared word at 0x08400870 |
| Second | Shared word at 0x08400888 |
| Third | Shared word at 0x084008a8 |
| Fourth | Shared word at 0x084008d0 |
| Fifth | Address associated with F-f340659a945a |
| Sixth | Shared word at 0x08400908 |
| Seventh | Address associated with F-7789da112c5d |
| Eighth | Shared word at 0x08400968 |

For shared anchors, retaining the slot and publishing a fresh slot value are separate observations.

The first anchor is retained before absolute byte 0x2d receives the absolute-0x64 capture. Constant-publication-base offset 116 selects a destination for a fresh first-slot value at offset 68. First-anchor offset 20 receives the absolute-word capture. That capture’s unsigned offset-116 word supplies an address contribution; its sum with the capture receives bridge contribution. First-anchor offset 20 then receives the preceding destination. Bridge-contribution offset 20 is captured before first-anchor offset 116 receives the unsigned word.

The second anchor continues through that unsigned word’s offset 68. Its high bit is retained as a zero-or-one contribution. Anchor offset 20 receives the bridge-derived word, whose offset 116 supplies traversal. Traversal plus that word receives bridge contribution; anchor offset 20 receives the selected destination; bridge-contribution offset 20 is refreshed; anchor offset 116 receives traversal. A signed halfword at traversal plus anchor, added to the refreshed bridge-derived word, selects a plain character. The refreshed word’s offset 21 receives bridge contribution.

The third anchor uses the widened character plus traversal plus high-bit contribution as a signed address-bearing value. Its offset 68 receives a fresh third-slot value. The offset-20/traversal/publication pattern repeats. A second signed-halfword-selected character supplies a traversal product, whose offset 36 receives the refreshed word. Third-anchor offset 84 receives product; its offset 100 is read before product offset 52 receives anchor.

The fourth anchor publishes through twice that link plus 68. Its traversal pattern leads to a traversal-offset-68 node and a signed-halfword-selected offset-68 **witness**.

The fifth, function-associated anchor is published at that node’s offset 68. The node’s unsigned byte at offset 5 becomes an address. The fifth anchor’s traversal pattern uses that byte address. A traversal-offset-68 destination is captured; witness offset 20 receives a signed halfword from traversal plus fifth anchor; traversal offset 84 receives a fresh witness-offset-100 word.

The sixth anchor publishes through the captured destination. Its traversal pattern is followed by fresh traversal-offset-68 and signed-halfword captures, bridge-derived offset-21/20 publications, signed-halfword-value offset-20 self-publication, and distinct witness-offset-116 observations. Dependent offset-116 and offset-20 reads and writes precede refreshed anchor offset 116, traversal offset 84, traversal offset 13 receiving the earlier offset-68 value shifted left by one, and repeated traversal-offset-17 characters.

The seventh, function-associated anchor publishes through the latest traversal-derived destination. Its traversal and dependent publications use the refreshed witness link rather than the earlier bridge contribution. Traversal offset 68 supplies a node; a signed halfword at traversal plus seventh anchor selects an offset-20 **primary node**. The selected node receives itself at offset 84. The eighth anchor is retained and freshly published at selected-node offset 68.

The overflow comparison uses the first widened character, its traversal operand, and the retained high-bit contribution. It compares signed-overflow predicates for the first addition and the subsequent carry addition. Disagreement requests F-D09 with immediate 0x4e6169, then F-D10 with immediate 7 if execution continues. Agreement omits those requests, not subsequent mutation. The independently evaluated signed intermediate sum still requires valid arithmetic.

A word at twice seventh anchor plus 20 is read. Eighth-anchor offset 116 receives primary. Witness offset 100 is refreshed. Primary offset 68 and a signed halfword at primary plus eighth anchor are captured. The doubled-anchor-derived word receives itself at offset 68. Eighth-anchor offset 84 receives the primary-offset-68 capture; a halfword at captured halfword plus anchor receives that capture. Anchor offset 68 supplies the **carried word**, then primary offset 84 receives itself.

### Ordered anchor spans

Each following span retains its shared slot, publishes a fresh slot observation at the preceding selected value’s offset 68, and writes carried word to retained-anchor offset 20.

Unless overridden below, the span ends with a halfword publication at captured signed halfword plus retained anchor, a fresh anchor-offset-68 carried-word capture, and primary-offset-84 self-publication. “Node capture” is a fresh primary-offset-68 read. “Halfword capture” is a fresh signed halfword at primary plus retained anchor. Listed body operations are ordered.

| Slot | Primary-offset-17 character and span-specific body |
|---|---|
| 0x08400a00 | Retained witness-link character. Capture node, then halfword; anchor offset 116 receives primary; publish node as halfword. |
| 0x08400a1c | Primary shifted left by one. Refresh witness offset 100; capture node, then halfword; node offset 21 receives halfword; anchor offset 13 receives anchor; publish node. |
| 0x08400a3c | Retained witness-link character. Refresh witness offset 100; capture node and halfword; node offsets 52 and 13 receive itself and carried word; primary offset 13 receives node; publish node. Node becomes witness. |
| 0x08400a5c | Retained witness-link character. Capture node and halfword; node offsets 52 and 13 receive itself and carried word; primary offset 20 supplies new witness; node offset 84 receives itself; publish node. |
| 0x08400a84 | Primary shifted left by one. Refresh witness offset 100; capture node and halfword; character at anchor plus carried word receives carried word; node offset 13 receives fresh primary-offset-100 character. Halfword destination is three times captured halfword; next carried word comes from twice captured halfword plus 68. |
| 0x08400aa4 | Retained witness-link character. Capture node and halfword; character at anchor plus carried word receives carried word; fresh primary offset 100 supplies link and node-offset-13 character; primary offset 20 refreshes witness; node offset 84 receives itself. Halfword destination and next carried capture use refreshed link, not retained anchor. |
| 0x08400acc | Primary shifted left by one. Refresh witness offset 100; capture node and halfword; witness offset 21 receives carried word; node offset 20 supplies selected value and halfword value; anchor offset 36 receives twice seventh anchor; anchor offset 116 supplies auxiliary word; anchor offset 13 receives refreshed witness-link character. |
| 0x08400af0 | Witness-link character. Capture node and halfword; witness offset 21 receives carried word; node offset 20 supplies selected value; anchor offset 36 receives auxiliary word, then offset 116 refreshes it; anchor offset 20 receives witness; primary offset 17 receives witness; selected-value offset 9 receives anchor; publish selected value. |
| 0x08400b18 | Primary shifted left by one. **Capture halfword; write carried-word character to witness offset 9; read primary offset 20 as selected value; write primary offset 17 from a fresh witness-offset-100 read; publish selected value as halfword.** |
| 0x08400b38 | Primary shifted left by one. Refresh witness offset 100; capture node and halfword; witness offset 84 receives auxiliary word; anchor offset 9 receives primary; node offset 13 receives anchor; publish node. |
| 0x08400b58 | Witness-link character. Capture node and halfword; anchor offsets 1 and 13 receive anchor and auxiliary-word characters; node offset 9 receives anchor; publish node. |
| 0x08400b78 | Primary shifted left by one. Capture halfword; its offset 68 supplies auxiliary address; anchor offset 20 supplies selected value; primary offset 17 receives fresh witness-offset-100 character; publish selected value. |
| 0x08400b98 | Primary shifted left by one. Capture auxiliary-address offset 100, node, and halfword; carried-word offset 84 receives primary; primary offset 17 receives the first initially unassigned mutation byte; node offset 68 receives anchor; halfword-value offset 68 refreshes auxiliary address; anchor offset 20 supplies selected value. Assign first mutation byte from the earlier offset-100 capture and republish primary offset 17; publish selected value. |
| 0x08400bc0 | Primary shifted left by one. A signed halfword selects an offset-68 **frame base**; anchor offset 20 supplies selected value; primary offset 17 receives fresh auxiliary-address-offset-100 character. Capture frame offset 4, then anchor offset 116 as **frame link**. Primary offset 84 receives frame-offset-4 capture. Halfword destination is twice primary plus anchor. Ordinary primary self-publication follows. |
| 0x08400be8 | Frame-offset-4 character. Capture frame offset 100, node, and halfword; frame offset 84 receives frame link; anchor offset 20 supplies new primary, whose offset 13 receives anchor; publish node. Endpoint uses new primary. |
| 0x08400c08 | **Retained frame-offset-100 capture from 0x08400be8.** Capture node and halfword; frame offset 84 receives frame link; anchor offset 20 supplies new primary, whose offset 13 receives anchor; carried-word offset 20 supplies redirected anchor; frame-link offset 84 receives frame base. Halfword destination and next carried capture use redirected anchor. |
| 0x08400c2c | Primary shifted left by one. Capture halfword; plain character at halfword plus carried word supplies selected value; anchor offset 29 receives frame link; publish widened character. |
| 0x08400c4c | Primary shifted left by one. Capture halfword and its carried-word-relative character; halfword-value offset 84 receives fresh frame-offset-100 word; widened-character numerical base offset 13 receives carried word; anchor offset 100 refreshes frame link; publish widened character. |
| 0x08400c6c | Primary shifted left by one. Capture frame offset 100, halfword, and character; frame offset 1 receives anchor; anchor offset 13 receives carried word; anchor offset 68 receives frame link; widened-character base offset 13 receives anchor; publish character. Next carried capture occurs after these writes. |
| 0x08400c90 | **Retained frame-offset-100 capture from 0x08400c6c.** Refresh frame offset 100; capture node and halfword; carried-word offset 116 supplies redirected anchor; primary offset 20 supplies new primary; node offset 13 receives redirected anchor. Halfword destination and next carried capture use redirected anchor. |
| 0x08400cb0 | **Retained frame-offset-100 capture from 0x08400c90.** Capture node and halfword; carried-word offset 21 receives retained anchor; anchor offset 68 receives carried word; node offset 116 supplies redirected anchor; publish node using redirected anchor; capture carried word there. |
| 0x08400cd4 | Primary shifted left by one. Refresh frame offset 100; capture node and halfword; halfword-value offset 20 supplies new primary; node offset 84 receives itself; word at anchor plus carried word receives frame link; anchor offset 20 receives node; anchor offset 13 receives fresh frame-link-offset-68 character; new-primary offset 13 receives node; publish node. |
| 0x08400cfc | **Retained frame-offset-100 capture from 0x08400cd4.** Refresh frame offset 100; capture node and halfword; carried-word offset 84 receives primary; primary offset 17 receives the second initially unassigned mutation byte; node offset 68 receives anchor; halfword-value offset 20 supplies new primary. Repeat the preceding span’s node self-publication, anchor-plus-carried-word word publication, anchor-offset-20/13 publications, new-primary-offset-13 publication, and halfword publication. |

The four emphasized frame-offset-100 sources are distinct retained observations. They are not the frame link captured from the 0x08400bc0 anchor’s offset 116 and later refreshed from the 0x08400c4c anchor’s offset 100. No equality between these values is established.

### Final anchor and continuation

The final slot, 0x08400d28, is retained and freshly published through the preceding selected value’s offset 68. Its offset 20 receives carried word. The second mutation byte is assigned from the frame-offset-100 capture made in the 0x08400cfc span and published at primary offset 17.

Primary offset 68 supplies a node; a signed halfword at primary plus anchor supplies the **final halfword**. Final-halfword offset 84 receives itself and anchor offset 17 receives primary; both repeat.

A dependent chain starts with final halfword times node plus 68, then follows offsets 116 and 20. The resulting object’s offset 20 is captured before receiving primary shifted left by one. Final halfword times a word at the captured address plus 20 supplies a product. Final-halfword offset 84 is republished; anchor offset 17 receives the captured address. Product offset 116 supplies the **late retained value**; another multiplication by final halfword follows.

After another self-publication, anchor offset 17 receives the third initially unassigned mutation byte. Product offset 68 and frame offset 116 are captured. Anchor offsets 100 and 9 receive late retained value and the product-offset-68 character. Product offset 17 receives a fresh product-offset-68 character.

Another final-halfword self-publication precedes assignment of the third mutation byte from late retained value and its publication at twice product plus 17. A fresh word at final halfword times product plus 68 is captured. Frame offset 20 supplies a link. Late-retained-value offset 1 receives the frame-offset-116 character; link offsets 17 and 9 receive the fresh product-derived character and twice product.

Both late shifts use the original frame base: argument-8 storage receives its four-bit left shift; separate invocation storage receives its eight-bit left shift. The second shift does not consume the first result.

Supplementary offsets 0x0e4, 0x060, 0x0a8, and 0x1b8 are cleared. Subsequent assignments occur in this order:

| Offset | Value |
|---|---|
| 0x020 | Advanced cursor |
| 0x024 | Four-bit shift |
| 0x04c | Eight-bit shift |
| 0x050, 0x068, 0x08c, 0x0b8, 0x0cc, 0x0f4, 0x11c | Advanced cursor, in listed order |
| 0x128 | Late retained value |
| 0x13c | Eight-bit shift |
| 0x140, 0x16c | Advanced cursor |
| 0x17c | Late retained value |
| 0x188 | Eight-bit shift |
| 0x1ac, 0x1c8, 0x1d0, 0x1e8 | Advanced cursor, in listed order |

F-D07 receives result-storage address and two zeroes. If it returns, argument-6 storage is cleared; supplementary offset 0x19c receives 0x08400e1c; offsets 0x100, 0x120, and 0x140 are cleared.

F-cdec09f5d432 receives a fresh shared word from 0x08401290 and three zeroes. F-D11 follows with immediate zero and operand 0x08401154.

Whether F-D11 permits the represented F-D08 call is **documented_only**. If F-D08 executes and returns, preparation resumes using advanced cursor, retained constant-node-offset-1 byte, and final sign-extended halfword as decision. Routing, preliminary admission shifting, and admission-byte reading do not repeat.

### Arithmetic requirements

Universal signed wrapping is not established. Arithmetic validity precedes narrowing.

The initial selected-link square is signed and occurs before multiplication by the unsigned root byte. A zero byte does not repair an overflowing square. Later products mix signed and unsigned operations; unsigned participation does not retroactively validate an earlier signed subexpression.

| Isolated signed 32-bit operation | Strictly defined operand range |
|---|---:|
| Square | −46,340 through 46,340 |
| Multiplication by two | −1,073,741,824 through 1,073,741,823 |
| Left shift by one | 0 through 1,073,741,823 |
| Left shift by four | 0 through 134,217,727 |
| Left shift by eight | 0 through 8,388,607 |
| Left shift by 25 | 0 through 63 |

These ranges do not validate surrounding additions, conversions, products, or accesses. Unsigned word arithmetic is 32-bit unless a 64-bit operand participates. Negative signed right shifts, out-of-range unsigned-to-signed conversions, pointer conversions, and plain-character widening require environmental interpretation.

## Side effects

Established effects include indirect, absolute, shared-anchor, invocation-storage, and function-associated memory accesses; interaction-target changes; dependency calls; and exceptional-control requests.

Repeated reads remain separate observations. Repeated writes remain separate effects. Aliasing can change later values and addresses; an earlier capture cannot replace a specified reread.

No allocation, release, ownership acquisition, transfer, or lifetime extension is established. Dependencies are not assumed to preserve globals or exposed invocation storage, return normally, or retain addresses safely.

No structured error result, rollback, cleanup protocol, or guaranteed terminating outcome is established. Invalid arithmetic, inaccessible storage, nonreturning calls, or exceptional transfer can prevent later effects without undoing earlier ones.

Represented ordering establishes neither atomicity nor synchronization, concurrency safety, persistence, reentrancy, or exact physical access counts.

## Dependencies

| Opaque ID | Established interface or role |
|---|---|
| F-D01 | No explicit arguments; returns replacement 64-bit selection. |
| F-D02 | Receives three selected-storage words; no result consumed. |
| F-D03 | No explicit arguments; follows returning F-D02. |
| F-D04 | Receives two fresh descriptor words; returns selected address. |
| F-D05 | Receives selected address minus 128 and two words. |
| F-D06 | No explicit arguments; returns two address-bearing 32-bit halves. |
| F-D07 | Receives result-storage address and two zeroes. |
| F-D08 | No explicit arguments; represented continuation through F-D11’s result. |
| F-D09 | Software-interrupt request with immediate 0x4e6169. |
| F-D10 | Secure-monitor request with immediate 7. |
| F-D11 | Undefined-instruction interaction with immediate zero and operand 0x08401154. |
| F-D12 | Function-associated address participating in F-D06 target construction. |
| F-cdec09f5d432 | Receives fresh shared word and three zeroes. |
| F-f340659a945a | Associated address used as data and writable base, including offsets 20 and 116. |
| F-7789da112c5d | Associated address used as data and writable base, including offsets 20 and 116. |

Opaque identities do not prove distinct implementations. Function association does not establish write permission. Memory-valued arguments within a call have no established mutual observation order. F-D06 and F-D07 use different represented target constructions.

## Acceptance examples

These are conditional static criteria, not executed tests. Valid preceding execution is assumed unless invalidity is the subject.

| Condition | Required consequence |
|---|---|
| Entry indicators request return. | Incoming argument-5 bits return before passage-specific indirect reads or calls. |
| Replacement’s two byte reads yield 200, then 4. | Companion becomes numerical address 200; classification requests replacement. |
| Classification byte is 147, 148, 151, or 152. | Under the stated conversion interpretation: replacement, admission, admission, return. |
| Preparation is bypassed. | Preliminary shifting and admission-byte reading still occur. |
| High half is 64 under strict shift rules. | Preliminary shift is invalid despite a clear preparation bit. |
| Preparation decision is negative. | Prefix effects survive; F-D02 and F-D03 are omitted. |
| F-D03 changes descriptor payload before returning. | Later payload capture observes the change absent intervening interference. |
| Payload destination equals record start. | Selected-address publication subsequently overwrites payload. |
| Selected-link square operand is 46,341; root byte is zero. | Initial signed square remains invalid under strict rules. |
| Shared slot changes between retention and fresh publication. | Anchor-relative accesses use the retained anchor; selected-node offset 68 receives the fresh value. |
| F-D06 returns equal halves. | All three halfword-write occurrences remain represented. |
| In the 0x08400b18 span, witness offset 9 aliases a byte of primary offset 20. | The carried-word character write precedes selected-value capture. The capture observes the word after that write, absent intervening interference. |
| In the 0x08400c08 span, retained frame-offset-100 character is 0x12 and frame-link character is 0x34. | Initial primary-offset-17 publication is 0x12, not 0x34. |
| The 0x08400c6c capture has character 0x21, but frame offset 100 later changes. | The initial 0x08400c90 publication uses 0x21; its subsequent fresh capture supplies the 0x08400cb0 publication. |
| The 0x08400cd4 capture has character 0x56, while frame link differs. | Initial 0x08400cfc publication uses 0x56 before the separate mutation-byte write. |
| A 0x08400c6c write changes anchor offset 68. | The following carried-word capture occurs after that write. |
| Overflow predicates agree. | F-D09 and F-D10 are omitted; later mutation still proceeds if valid. |
| Original frame base is 8,388,608. | Its isolated four-bit shift is representable; its eight-bit shift is invalid under strict rules. |
| F-D08 executes and returns. | Preparation resumes without repeating routing or preliminary admission observations. |

None establishes safe execution of the entire stateful path.

## Uncertainties

The following remain **documented_only**:

- Initialization and calling-convention interpretation of implicit and supplementary storage.
- Defined-execution status of the three mutation-byte uses preceding established assignments.
- Plain-character signedness, byte order, negative signed right shift, and out-of-range conversions.
- An arithmetic interpretation permitting directly requested preparation.
- Application meaning, allocation boundaries, object topology, and nonaliasing.
- Address provenance, alignment, accessibility, permissions, lifetime, and target validity.
- Dependency interference, ownership effects, retention, releases, and nonreturn.
- Mutual observation order of memory-valued call arguments.
- Exceptional delivery, handler effects, callable-target production, and continuation reachability.
- Caller visibility of invocation-storage assignments.
- Concurrency, persistence, and reentrancy.

The retained frame-offset-100 observations and frame link have established, distinct sources. Their equality is not an environmental assumption. Likewise, the witness-offset-9 write preceding the 0x08400b18 selected-value read is established ordering, not an unresolved aliasing question.

## Evidence

**Established static evidence:** The supplied representation separates selection from retained result, routes before passage-specific reads, retains preparation-prefix effects on rejection, captures descriptor fields after F-D03, and continues mutation after record publication. It exposes result storage to F-D07 and contains three mutation-byte uses before established assignments.

The anchor spans establish four specific retained-character dependencies: 0x08400c08 consumes the frame-offset-100 capture made in 0x08400be8; 0x08400c90 consumes the capture from 0x08400c6c; 0x08400cb0 consumes the capture from 0x08400c90; and 0x08400cfc consumes the capture from 0x08400cd4. Separate operations establish and refresh the frame link.

The 0x08400b18 body establishes signed-halfword capture, witness-offset-9 write, primary-offset-20 read, fresh witness-offset-100-derived primary-offset-17 write, and halfword publication in that order.

**Conditional deductions:** Byte-derived bounds and isolated arithmetic ranges follow from represented widths. Classification intervals depend on the stated conversion interpretation. Strict signed-left-shift rules exclude directly requested preparation. With arithmetic signed right shift, prepared record arithmetic lies between −2048 and 2047.

**Inferred intent:** Access-role terminology organizes behavior only. No application protocol, text construction, transaction boundary, ownership scheme, or successful-completion meaning is established.

**Evidence limits:** Prior prose, reviewer assertions, comments, and diagnostic annotations are not independent behavioral evidence. Dependency implementations and environmental conventions are unavailable. Numerical addresses do not establish usable storage, and represented continuation does not establish runtime reachability.

No runtime tests have been performed.
