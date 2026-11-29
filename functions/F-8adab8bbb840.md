<!-- Trusted provenance: F-8adab8bbb840; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8adab8bbb840

## Purpose

Populate an object’s embedded output context with identity, media capabilities, image specifications, firmware and storage properties, recommendation-service versions, video limits, and a rental-clock adjustment.

**Established static behavior:** the function issues an ordered sequence of dependency calls, mainly against the context at object offset `0x0C`. It has no explicit return value. Conditional sections depend on object fields, global observations, or dependency results.

**Inferred intent:** these operations construct a hierarchical device-capability document. Terms such as “dictionary,” “array,” “text,” and “numeric” describe inferred dependency roles; they do not establish serialization semantics.

**Unknown:** exact output bytes, publication, allocation, error propagation, and dependency-internal effects remain `documented_only`. No runtime tests have been performed.

## Interface

### Inputs, outputs, and preconditions

The sole explicit input is an object address represented by a 32-bit value. Accessible storage must include the embedded context, directly accessed fields through offset `0x3E7`, and any additional state required by dependencies receiving the complete object.

The caller performs no explicit null, bounds, alignment, string-length, or pointer-validity checks. Supplying an inline address to a text dependency does not establish termination or a maximum string length.

Normal completion returns no value. Observable results are dependency calls and their effects on context, object, global, or external state. A null required-service result leads to a designated non-returning dependency call.

### Direct object accesses

Offsets are relative to the input object. Widths specify source storage accesses, not output signedness.

| Offset | Access | Use |
|---|---|---|
| `0x264`–`0x266` | Three 8-bit reads | DRM minimum, maximum, format |
| `0x267` | Address | Minimum iTunes version |
| `0x27B`, `0x28F` | Addresses | Build and visible-build identifiers |
| `0x2BC` | 32-bit read | Language text argument |
| `0x2C4` | Address | Connected bus |
| `0x2D8` | 32-bit read | Maximum transfer speed |
| `0x2DC`, `0x2DE` | 16-bit reads | Family and updater-family identifiers |
| `0x2E0` | 8-bit read | Update method |
| `0x2E2` | 16-bit read | Maximum firmware blocks |
| `0x2E4` | 32-bit read | Firmware partition size |
| `0x2E8`, `0x2FC` | Addresses | FireWire version and volume format |
| `0x310`–`0x315` | Six 8-bit reads | Filesystem flags |
| `0x316`–`0x319` | Four 8-bit reads | Disk mode, backlight, hibernation, supplied CD |
| `0x31C` | 32-bit read | Gate for an incomplete numeric call |
| `0x320`, `0x324` | 32-bit reads | Hot-plug state and battery polling interval |
| `0x328` | 16-bit read | OEM identifier |
| `0x32C` | 32-bit read | Unresolved numeric property |
| `0x330` | Address | Serial number |
| `0x3D8`, `0x3DC` | 32-bit reads | Low and high GUID components |
| `0x3E0` | 8-bit read | Audio gate: exactly one |
| `0x3E1`–`0x3E5` | Five 8-bit reads | Voice memo, flashing, unresolved power, FireWire power, auto-reboot |
| `0x3E6` | Two separate 8-bit reads | Independent image gates: exactly one |
| `0x3E7` | 8-bit read | Extension gate: any nonzero value |

### Temporary storage

The image-preparation address exposes this partial layout:

| Relative offset | Established access |
|---|---|
| `0` | 32-bit word; low 16 bits consumed |
| `4` | 32-bit word; low 16 bits consumed |
| `8`–`11` | No established use |
| `12`–`27` | 16-byte region passed for identifier 1024 |
| `28` | 16-bit field passed to F-42da958557ad |

This is not a complete record definition. Preparation write extent and initialization completeness are unknown.

Two separate 32-bit local slots support image processing. Their **addresses**, not their stored contents, are passed to F-468bf4ebfe1a, F-40e007492f19, and F-4929c2fbf85b. Calling these “handle slots” does not establish ownership or their dependencies’ interpretation.

Other temporary storage comprises a 24-byte GUID buffer, six consecutive 32-bit service-output words, and four 32-bit rental-clock words.

## Behavior

### Operation conventions and ordering

Unless specified otherwise, submissions use depth 1. Dictionary opening and closure refer to F-93eb0197e022 and F-856bb1f2c596; array opening and closure refer to F-e94e76ef1d69 and F-746704146ecc.

Numeric, boolean-like, and text submissions refer respectively to F-542e1c9d795f, F-d4aa57ff44b8, and F-6e5cb536514f. These are distinct observable operations. A numeric constant is not interchangeable with a boolean-like submission.

Boolean-like “true” and “false” below mean arguments one and zero. Object-derived flag bytes are passed as read, without an explicit caller-side normalization.

The ordering below is caller sequencing, conditional on dependencies returning. It does not imply preservation across calls or a particular evaluation order among independent arguments of one call.

### Initialization and DRM

The initial context operations are F-b6609d096a05, F-aff00b01a0f2, then F-ddb70b09ad67, the last receiving zero.

`AppleDRMVersion` opens at depth 1. Numeric `Minimum`, `Maximum`, and `Format` follow at depth 2 from bytes `0x264`–`0x266`, then the dictionary closes at depth 1.

A 32-bit sample-rate global is captured afterward. Audio and video sample-rate values reuse this capture, even if audio output is omitted.

### Optional audio

Only value one at `0x3E0` enables `AudioCodecs`. Its six children appear in the following order. Each opens and closes at depth 2; ordinary child entries use depth 3.

Codec A–D and flag X designate unresolved static keys, not decoded names.

| Child | Ordered contents |
|---|---|
| Codec A | X=true; `Stereo`=true; `Multichannel`=false; numeric `MaximumSampleRate`=captured rate; `MaximumBitDepth`=16 |
| Codec B | X=true; `Stereo`=true; numeric `MaximumSampleRate`=captured rate; `MaximumDataRate`=320 |
| Codec C | X=true; `Stereo`=true; `Multichannel`=false; numeric `MaximumSampleRate`=captured rate; `MaximumBitDepth`=16 |
| Codec D | `AppleDRM`=true; numeric `MaximumSampleRate`=captured rate; unresolved nested dictionary |
| `AppleLossless` | X=true; `Stereo`=true; `Multichannel`=false; numeric `MaximumBitDepth`=32; `MaximumBitDepthUntruncated`=16; `MaximumSampleRate`=captured rate; `AppleDRM`=true |
| `Audible` | `Type1`=false; `Type2`=true; `Type3`=true; `Type4`=true; boolean-like entry using codec D’s static key=true |

Codec D’s nested dictionary opens at depth 3, receives `VariableBitRate` and `PerceptualNoiseSubsitution`, both true at depth 4, and closes at depth 3. The spelling `PerceptualNoiseSubsitution` is significant.

The enclosing `AudioCodecs` dictionary closes at depth 1.

### Identity and GUID

The next submissions are text `BuildID`, text `ConnectedBus`, numeric `MaxTransferSpeed`, and numeric `FamilyID`. F-121e27fafb62 then receives the context and one.

F-7cfd4da96bb8 receives the 24-byte temporary buffer, capacity 24, a formatting specification, and the high GUID component before the low component in argument order. The specification requests two adjacent uppercase hexadecimal conversions, each zero-padded to a minimum width of eight. Under conventional formatter semantics for these 32-bit components, the result has 16 characters followed by termination. Formatter status is not checked.

Text `FireWireGUID` uses this buffer; text `FireWireVersion` follows. The 32-bit image-format base global is then captured regardless of whether images are enabled.

### Image processing

The first read of `0x3E6` controls both `ImageSpecifications` and `AlbumArt`, enabled only by one. Before the first array opens, both handle slots are set to zero. The slots are reused across the two arrays without an intervening caller reset or finalization.

Each entry has this dependency-level preparation order:

- F-e19a821f5d85 receives the image temporary-storage address and preparation identifier.
- F-468bf4ebfe1a receives the **first-slot address**, a fixed unresolved descriptor address, and the entry identifier.
- F-42da958557ad receives the 16-bit field at temporary offset 28.
- F-468bf4ebfe1a receives the **second-slot address**, another fixed descriptor address, and that transformation result.
- F-40e007492f19 receives the **second-slot address**, then in a separate call the **first-slot address**.
- F-8455b1076d3e receives the two extraction-call results and the entry’s remaining arguments.

The extraction results are not established to equal the slots’ stored contents. Any slot mutation, allocation, replacement, or other interpretation is dependency-defined.

F-8455b1076d3e has 17 represented arguments: complete object; first-slot extraction result; entry identifier; three dimension-related arguments; second-slot extraction result; ten configuration arguments.

The normal dimension triple is zero, low 16 bits of the word at temporary offset 4, then low 16 bits of the word at offset 0. These masks discard the upper halves. The configuration arguments are zero, a switch, a shared unresolved static-data address, then seven trailing arguments:

| Array; identifier | Dimension triple | Switch | Seven trailing arguments |
|---|---|---:|---|
| `ImageSpecifications`; base + 12 | Offset-4 low half, 640, offset-0 low half | 1 | 0, 0, null, null, 0, 1, 0 |
| Same; 1024 | Normal | 0 | 0, 1, temporary offset-12 region, null, 0, 1, 0 |
| Same; base + 11 | Normal | 0 | 1, 1, null, `"00000000"`, 0, 1, 0 |
| `AlbumArt`; base + 14 | Normal | 0 | 0, 1, null, `"00000000"`, 131072, 1, `0xFFFFFFFF` |
| Same; base | Normal | 0 | 1, 1, null, `"00000000"`, 0, 1, 0 |
| Same; base + 13 | Normal | 0 | 0, 1, null, `"FFFFFFFF"`, 2, 1, 0 |
| Same; base + 5 | Normal | 0 | 1, 1, null, `"00000000"`, 0, 1, 0 |
| Same; base + 6 | Normal | 0 | 0, 1, null, `"00000000"`, 0, 1, 0 |

Here, null denotes a zero argument in an apparent pointer position; the receiving contract is unknown. `0xFFFFFFFF` specifies a 32-bit bit pattern without establishing signed interpretation.

Each array opens and closes at depth 1. After `AlbumArt` closes, F-4929c2fbf85b receives the **second-slot address**, followed by a separate call receiving the **first-slot address**. These are explicit finalization calls, not established releases.

`PodcastsSupported`=true follows unconditionally. A fresh read of `0x3E6` independently gates `ChapterImageSpecs`.

When enabled, that array opens at depth 1, and both handle slots are then set to zero. It contains two entries: captured base, then a chapter-format identifier. Both use normal dimensions, switch zero, and trailing arguments 0, 1, null, `"FFFFFFFF"`, 0, 1, 0.

For the second chapter entry, the chapter-format global is captured first. F-e19a821f5d85 receives a separate fresh read of that global. Later identifier-dependent preparation and submission use the capture; equality is not guaranteed.

After the chapter array closes, F-4929c2fbf85b again receives the **second-slot address**, then the **first-slot address**.

### General, power, and storage properties

The next ordered properties are:

1. Boolean-like `iTunesUSupported`=true; text `MinITunesVersion`; boolean-like `PlaylistFoldersSupported`=true; text `SerialNumber`.
2. Numeric `UpdaterFamilyID`; text `VisibleBuildID`; numeric `64Bit`=3; numeric `OEMID`; unresolved numeric property from `0x32C`.
3. Numeric `DBVersion`=3, `KeyTypeSupportVersion`=1, `RBRequestVersion`=3.
4. F-1cb585febd84; a nonzero result enables a text submission identified as `MinBuildID`, with remaining arguments unresolved.
5. Text `Language`, using the 32-bit value at `0x2BC` as its text argument.

`PowerInformation` opens at depth 1. Its depth-2 boolean-like entries are `WillFlash`, an unresolved property, and `FireWire`, using bytes `0x3E2`–`0x3E4`. It closes at depth 1.

`VoiceMemosSupported` uses byte `0x3E1`. Independently of that byte, `VoiceMemoFormats` opens at depth 2, codec C opens at depth 3, and a numeric property at depth 4 obtains its key and value from globals. Closures occur at depths 3 and 2.

Next are numeric `UpdateMethod`, `MaxFWBlocks`, `FWPartSize`; boolean-like `AutoRebootAfterFirmwareUpdate`; numeric `ReservedMB`=50; and text `VolumeFormat`.

`VolumeInformation` opens at depth 1. `HFSPLUS` opens at depth 2 and receives depth-3 flags `SupportedFormat`, `ConversionSupported`, and `CurrentFormat` from `0x310`–`0x312`, then closes at depth 2. `FAT32` opens at depth 2, receives `SelfFormatSupport`=true and those same three property names from `0x313`–`0x315`, then closes at depth 2. The parent closes at depth 1.

After `ForcedDiskMode`, a global byte pointer is captured. `BangFolder` obtains byte zero through a separate reread of the pointer global. After that submission, `CorruptDataPartition` obtains byte one through the captured pointer. Neither pointer identity nor pointed-to contents are guaranteed stable.

The remaining ordered operations are:

- Boolean-like `CanFlashBacklight`, `CanHibernate`, `CameWithCD`, `SupportsSparseArtwork`=true.
- Numeric `MaxThumbFileSize`=50; if the 32-bit field at `0x31C` is nonzero, an incomplete numeric call with an unresolved key.
- Numeric `HotPlugState`, `BatteryPollInterval`.
- Boolean-like `SortFieldsSupported`=true, `vCardWithJPEGSupported`=true.
- Numeric `MaxFileSizeInGB`=4, `MaxTracks` from a global, and an unresolved property=1.
- F-21ddbe02a58d, then an incomplete numeric `GamesPlatformID` call.
- F-21ddbe02a58d again, then an incomplete numeric `GamesPlatformVersion` call.

The preceding dependency calls do not establish the missing games-property arguments.

### Extension and required service

Any nonzero byte at `0x3E7` invokes F-d342ccdc36be with the complete object and one.

F-6da76fc58c80 supplies the required-service pointer. If null, F-a817d8d58c10 is invoked on a designated non-returning path. Subsequent caller operations are not reached. The caller contains no explicit rollback operation; rollback, destruction, publication, or other effects inside dependencies are unknown. Earlier output is not guaranteed to remain intact.

For a nonnull service, an indirect method selected through dispatch-table offset `0x98` receives the service and the address of six consecutive 32-bit words. Those words have no explicit caller initialization before the method call.

`SupportsGenius`=true then precedes numeric submissions from those six words, in order:

1. `GeniusConfigMinVersion`
2. `GeniusMetadataMinVersion`
3. `GeniusSimilaritiesMinVersion`
4. `GeniusConfigMaxVersion`
5. `GeniusMetadataMaxVersion`
6. `GeniusSimilaritiesMaxVersion`

`SupportsGeniusMixes`=true follows. Complete initialization by the method is not established.

### Video

`VideoCodecs` opens at depth 1. Its ordered children are `H.264`, `MPEG4`, and `H.264LC`, each at depth 2.

H.264 and H.264LC first open `AppleVideoDRM` at depth 3. F-6bd6edee7139 submits `MaximumEncryptionPercentage` at depth 4 using distinct unresolved static-data addresses. This dictionary closes at depth 3 before the next opening.

Each child then opens a dictionary using a key read from a shared global location, and performs:

- An unresolved boolean-like flag=true at depth 4.
- A sample-rate numeric submission using the early capture at depth 5.
- Numeric `MaximumBitRate`=256 at depth 5.
- An unresolved-static-key dictionary at depth 4 containing two depth-5 flags: true, then false.
- Explicit closures at depths 4 and 3.

The sample-rate key is `MaximumSampleRate` for H.264 and H.264LC. MPEG4 reads its key from the same global location used by the voice-memo numeric key. MPEG4’s false flag is `Multichannel`; the other codecs read that key from a shared global location. Repeated key-global reads need not produce equal values.

Each child next submits these depth-3 properties in table order:

| Property | H.264 | MPEG4 | H.264LC |
|---|---|---|---|
| `Profile`, text | Unresolved static address | Absent | Same static address |
| `Level` | 30 | Absent | 30 |
| `Profile_Level_ID` | Absent | 3 | Absent |
| `MaximumAverageBitRate` | Separate fresh global read | Captured value | Captured value |
| `MaximumPeakBitRate` | 0 | 0 | 0 |
| `MaximumBufferSize` | Absent | 0 | Absent |
| `MaximumResolution` | Global read | 307200 | 307200 |
| `MinimumWidth`, `MinimumHeight` | 32, 32 | 16, 16 | 32, 32 |
| `MaximumWidth`, `MaximumHeight` | 720, 576 | 720, 576 | 640, 480 |
| `MaximumPixelsPerSecond` | Global read | Absent | Absent |

Immediately after H.264’s `Level`, the average-bit-rate global is captured for the later codecs. H.264 receives a separate subsequent read.

Each child closes at depth 2. `VideoCodecs` closes at depth 1 before rental-clock preparation.

### Rental clock and completion

Four 32-bit temporary words are initialized to zero. F-08fb88178805 receives the first pair’s addresses; F-59067e4d309c then receives the second pair’s addresses.

Numeric `RentalClockBias` combines the first dependency’s second output, plus a global multiplier times its first output times 128, minus 60 times the sum of:

- The signed low 16 bits of the second dependency’s first output.
- The signed low 8 bits of its second output.

The represented arithmetic is 32-bit. No widening, range validation, or saturation is established; overflow behavior remains `documented_only`.

Finally, F-856bb1f2c596 receives depth 0, followed by F-a568faae6143 on the context.

## Side effects

- Construction calls occur incrementally. No explicit caller transaction or rollback mechanism is visible; dependency-internal effects are unknown.
- Object fields are read at their use sites, not collectively snapshotted.
- Captures, fresh global reads, and later dereferences through captured pointers remain distinct observations.
- Dependencies may modify object state, globals, output storage, or external state. Preservation is not assumed.
- Image dependencies receive mutable slot addresses. Their update, extraction, and finalization semantics are not independently established.
- Temporary buffers and slots have call-local lifetimes. Safe retention requires a dependency-provided copying or lifetime contract.
- No explicit service release appears; ownership acquisition or transfer is unknown.
- Except for explicit gates and the service null check, dependency failure statuses are not explicitly checked.

## Dependencies

| Opaque ID | Boundary role |
|---|---|
| F-b6609d096a05, F-aff00b01a0f2, F-ddb70b09ad67 | Initial context operations |
| F-93eb0197e022, F-856bb1f2c596 | Inferred dictionary opening and closure |
| F-e94e76ef1d69, F-746704146ecc | Inferred array opening and closure |
| F-542e1c9d795f | Numeric submission |
| F-d4aa57ff44b8 | Boolean-like submission |
| F-6e5cb536514f | Text submission |
| F-6bd6edee7139 | Submission receiving static-data address |
| F-121e27fafb62 | Unresolved context operation |
| F-7cfd4da96bb8 | GUID formatting |
| F-e19a821f5d85 | Image temporary preparation |
| F-468bf4ebfe1a | Receives handle-slot address, descriptor, and value |
| F-42da958557ad | Transforms 16-bit image field |
| F-40e007492f19 | Returns extraction result from handle-slot-address argument |
| F-8455b1076d3e | Image submission |
| F-4929c2fbf85b | Receives handle-slot address for inferred finalization |
| F-1cb585febd84 | Conditional minimum-build query |
| F-21ddbe02a58d | Operations preceding games properties |
| F-d342ccdc36be | Optional object extension |
| F-6da76fc58c80 | Required-service lookup |
| F-a817d8d58c10 | Designated non-returning missing-service path |
| F-08fb88178805, F-59067e4d309c | Rental-clock inputs |
| F-a568faae6143 | Final context operation |

No opaque ID is supplied for the indirect service method.

## Acceptance examples

These are conditional static cases, not executed tests.

- **Gates:** stable audio and image bytes equal to two omit their sections; extension byte two enables the extension.
- **Independent images:** an image-gate transition from one to zero permits the first two arrays without chapters; zero to one permits chapters alone.
- **Slot arguments:** every image preparation passes the first-slot address to the first F-468bf4ebfe1a call and the second-slot address to the second. Extraction receives second-slot address before first-slot address. Finalization uses that same address order, not stored handle values.
- **Temporary layout:** identifier 1024 receives the region at offset 12. The transformation input comes from offset 28. A dimension word `0x12345678` contributes `0x5678`.
- **Chapter observations:** capture 7 followed by fresh read 9 makes F-e19a821f5d85 receive 9, while subsequent identifier arguments use 7.
- **Bit-rate observations:** capture 100 followed by H.264 read 200 yields 200 for H.264 and 100 for both later codecs.
- **Pointer observations:** distinct captured and reread pointers make `BangFolder` use byte zero through the reread pointer, and `CorruptDataPartition` later use byte one through the capture.
- **Closures:** HFSPLUS closes before FAT32 opens. Each video child closes its nested dictionaries at depths 4 and 3 before limits; the video parent closes before clock preparation.
- **GUID:** conventional formatting of high `0x01234567` and low `0x89ABCDEF` yields `0123456789ABCDEF`.
- **Voice memo:** support byte zero does not suppress `VoiceMemoFormats`.
- **Missing service:** null invokes F-a817d8d58c10; subsequent caller-side Genius, video, clock, and completion operations are not reached. Earlier-state preservation and dependency-internal rollback remain unknown.
- **Signed adjustment:** low subfields `0xFFFF` and `0xFF` both sign-extend to negative one, contributing positive 120 to the clock expression before overflow considerations.

## Uncertainties

The following remain `documented_only`:

- Serialization, escaping, depth interpretation, boolean normalization, and numeric signedness.
- Missing arguments for `MinBuildID`, the gated unnamed numeric property, and both games-platform properties.
- Unresolved keys, static text, global values, encryption-value representation, and units.
- Complete image-storage layout, initialization, write extent, and identifier validity.
- Handle-slot interpretation, mutation, ownership, allocation, retention, and release.
- Whether the service method initializes all six output words.
- Overflow behavior of 32-bit image-base additions and rental-clock arithmetic.
- Dependency failure behavior, global preservation, and effects of the non-returning path, including rollback.
- Multi-byte storage endianness and concurrency guarantees.

## Evidence

The supplied static representation establishes the represented access widths, temporary offsets, literal arguments, explicit gates, slot-address arguments, dependency-call sequencing, and closure depths.

The capability-document purpose and writer roles are inferred from names and operation patterns. Dependency implementations and independent interface contracts are unavailable. Distinct reads are not collapsed into stability assumptions; explicit finalization calls are not treated as proof of release.

No runtime tests have been performed.
