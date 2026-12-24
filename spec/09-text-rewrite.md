# 9. Rewriting descriptive text in place

This specification defines how a **writer** (a reader that modifies descriptive text in an
existing SACD disc image) rewrites descriptive text in place without moving sectors, growing
the image, or altering audio. It is an optional extension: a reader MAY implement it, and a
reader that does MUST follow this specification. Conventions are in
[00-conventions.md](00-conventions.md); sector formats and master TOC copies are in
[01-disc-image-layout.md](01-disc-image-layout.md); master text and character sets are in
[02-master-toc-and-text.md](02-master-toc-and-text.md); area text and track text are in
[03-area-toc.md](03-area-toc.md).

Where the Scarletbook format leaves a choice that cannot be confirmed from public documents
or from this repository alone, this specification chooses the conservative rule: refuse the
rewrite rather than guess, overwrite unrecognised data, or silently lose text.

## 9.1 Scope and request model

1. This specification covers rewriting the descriptive text stored in the first text channel
   of the three text containers:
   - **master disc text** (`SACDText`, specification 2, 2.5.4): 16 items;
   - **area text** (specification 3, 3.6): 4 items per area slot;
   - **track text** (`SACDTTxt`, specification 3, 3.8): 14 item types per track per area slot.
2. Fixed text fields (album and disc catalogue numbers, ISRCs), locales, genre entries, dates,
   album set fields, timecodes, LSNs, flags, `SACD_Man`, `SACD_IGL`, `SACD_ACC`, `SACDTRL1`,
   `SACDTRL2`, text channels after the first, and all audio sectors MUST NOT be modified.
3. A **rewrite request** is a finite list of **edits**; an empty list is valid, passes 9.4 and
   writes no sector. Each edit names:
   - its **target**: a container and item — either `(disc, item index 0..15)`,
     `(area, slot, item index 0..3)`, or `(track, slot, track number, item type)`;
   - its **new value**: a sequence of Unicode scalar values (specification 0, 0.7). An empty
     sequence requests removing that item.
4. A request MUST NOT name the same target twice. A writer MUST refuse a request with a
   duplicate target, an unknown item index or item type, an area slot not yielding an area,
   or a track number outside `1` to `track count` (error `text-target-invalid`).
5. A writer SHOULD separate **planning** (checking every rule of 9.2 to 9.8 and reporting
   what would change, the limits, any refusal code, the sectors that would be written
   (9.9 item 2) and the text channel counts, without modifying the image) from **applying**
   the rewrite. Applying MUST NOT modify any byte
   unless every check passes.
6. The two-byte-order and arithmetic rules of specification 0, 0.2 apply throughout: multi-byte
   integers are unsigned big-endian, and byte-position arithmetic MUST use at least 64 bits
   without overflow.

## 9.2 Sector formats and error detection codes

The stored sector format of the image is determined by specification 1, 1.4 (or chosen by the
caller, 1.4 item 5), with stored sector size `P` and data offset `D`.

| Format | `P` | `D` | Rewriting permitted | Handling of non-data bytes |
|---|---|---|---|---|
| plain | 2048 | 0 | yes | none exist |
| raw-2054 | 2054 | 6 | yes | bytes `[0, 6)` of each stored sector MUST be left unchanged |
| raw-2064 | 2064 | 12 | **no** | refuse with `sector-format-unsupported` |

1. **raw-2064 refusal.** In a raw-2064 stored sector, 4 bytes follow the 2048-byte user data
   (specification 1, 1.2). Leaving those 4 bytes unchanged after modifying user data would
   produce stale error detection codes. Because this specification has not verified the
   algorithm, byte order, and scope of the 4-byte code on real raw-2064 SACD disc images, a
   writer MUST refuse to rewrite any raw-2064 image with error `sector-format-unsupported`.
2. *Informative note (raw-2064).* The 2064-byte layout matches the Data Frame of ECMA-267
   (*120 mm DVD - Read-Only Disk*, section 13.1, also ISO/IEC 16448): 4-byte Identification
   Data (ID), 2-byte ID Error Detection (IED), 6 reserved bytes (copyright management
   information in SACD), 2048 bytes of main data, and a 4-byte Error Detection Code (EDC)
   over the preceding 2060 bytes using generator polynomial
   `G(x) = x^32 + x^31 + x^4 + 1`. Until commercial raw-2064 SACD images are checked against
   ECMA-267, that polynomial is informative only and MUST NOT be assumed normatively.
3. **raw-2054.** Under ECMA-267 section 13.1, the 2-byte IED protects only the preceding
   4-byte ID field and does not cover the 2048-byte user data. A writer MAY therefore rewrite
   user data bytes `[6, 2054)` of a raw-2054 stored sector while leaving bytes `[0, 6)`
   byte-for-byte unchanged. (See [PROVENANCE.md](../PROVENANCE.md#open-points) for the
   assumption that commercial raw-2054 images carry no user-data checksum in bytes `[0, 6)`.)

## 9.3 Field locations and redundant copies

Every logical sector referenced below is mapped to stored-sector bytes
`[k x P + D, k x P + D + 2048)` as in specification 1, 1.3. A writer MUST update every copy
of a modified sector identically.

### 9.3.1 Master disc text (`SACDText`)

The master TOC occupies 10 consecutive logical sectors at each of three positions
(specification 1, 1.5.1):

| Copy | Master TOC LSNs | Text sector (`SACDText`) LSN |
|---|---|---|
| copy 1 | 510 to 519 | 511 |
| copy 2 | 520 to 529 | 521 |
| copy 3 | 530 to 539 | 531 |

Within each copy's `SACDText` sector (2048 bytes):

| Byte range in sector | Size | Type | Role during rewrite |
|---|---|---|---|
| `[0, 8)` | 8 | `chars[8]` | signature `SACDText`; MUST remain unchanged |
| `[8, 16)` | 8 | `bytes[8]` | reserved; MUST remain unchanged |
| `[16, 48)` | 32 | `16 x u16` | item offset table, relative to byte 0 of this sector; updated |
| `[48, 2048)` | 2000 | `bytes[2000]` | string storage region (limit **2000 bytes**); repacked |

The 16 item indices correspond to the table in specification 2, 2.5.4 (0 = album title,
1 = album artist, 2 = album publisher, 3 = album copyright, 4 to 7 = their phonetic forms,
8 = disc title, 9 = disc artist, 10 = disc publisher, 11 = disc copyright, 12 to 15 = their
phonetic forms).

### 9.3.2 Area text

For a used area slot (specification 3, 3.1) with TOC size `T` sectors (`1 <= T <= 128`),
TOC-1 LSN `A`, and TOC-2 LSN `B`:

| Copy | Area TOC LSNs | Area text sector LSN |
|---|---|---|
| TOC-1 | `A` to `A + T - 1` | `A` (sector 0 of TOC-1) |
| TOC-2 (when `B != 0`) | `B` to `B + T - 1` | `B` (sector 0 of TOC-2) |

Within each copy's sector 0 (2048 bytes):

| Byte range in sector 0 | Size | Type | Role during rewrite |
|---|---|---|---|
| `[0, 144)` | 144 | header | MUST remain unchanged |
| `[144, 152)` | 8 | `4 x u16` | area text offset table, relative to byte 0 of sector 0; updated |
| `[152, 2048)` | 1896 | `bytes[1896]` | string storage region (limit **1896 bytes**); repacked |

The 4 item indices are:

| Index | Offset of its `u16` | Item |
|---|---|---|
| 0 | 144 | area description |
| 1 | 146 | area copyright |
| 2 | 148 | area description, phonetic |
| 3 | 150 | area copyright, phonetic |

### 9.3.3 Track text (`SACDTTxt`)

Within a used area slot's TOC, let `p` be the byte offset recorded for the **first**
`SACDTTxt` structure found by the sub-structure walk of specification 3, 3.7.0. That
structure occupies one logical sector (2048 bytes) starting at sector offset `p / 2048`:

| Copy | `SACDTTxt` LSN |
|---|---|
| TOC-1 | `A + p / 2048` |
| TOC-2 (when `B != 0`) | `B + p / 2048` |

Within each copy's `SACDTTxt` sector (2048 bytes):

| Byte range in sector | Size | Type | Role during rewrite |
|---|---|---|---|
| `[0, 8)` | 8 | `chars[8]` | signature `SACDTTxt`; MUST remain unchanged |
| `[8, 8 + 2 x track count)` | `2 x track count` | `u16[]` | active track text offsets, relative to byte 0 of this sector; updated |
| `[8 + 2 x track count, 520)` | `512 - 2 x track count` | reserved | unused offset table entries (`[8 + 2 x track count, 518)`) and alignment gap (`[518, 520)`); MUST remain unchanged |
| `[520, 2048)` | 1528 | `bytes[1528]` | track text list storage region (limit **1528 bytes**); repacked |

The 14 recognised item type codes are those of specification 3, 3.8 (`0x01` to `0x07` and
`0x81` to `0x87`). Any other item type already present in an existing track text list is
preserved verbatim (9.5.3).

## 9.4 Pre-flight checks and differing copies

Before writing any byte, a writer MUST verify all of the following in order and refuse on the
first failure (no bytes written). Items 1 to 8 concern the image and the targets, item 9 the
characters, item 10 the sizes:

1. **Readable image.** Read the image using specifications 1 to 3, **without** the optional
   recovery of 1.5.3 and 3.2.1: a writer that is also a recovering reader reads here, and
   verifies in 9.9 item 5, as a reader that does not recover. If the image is rejected
   (`not-scarletbook`, `master-toc-truncated`, `master-toc-version-unsupported`,
   `no-audio-areas`), refuse with the same error code. An image that only a recovering reader
   accepts (for example one whose master TOC at LSN 510 is unusable) is therefore refused with
   the error of that reader, and an area that only 3.2.1 would read (its TOC-1 has an invalid
   signature) is a skipped area, so an edit that names its slot is refused with
   `text-target-invalid` (item 3).
2. **Sector format.** Check 9.2; refuse raw-2064 images with `sector-format-unsupported`.
3. **Target validity.** Check every edit target as in 9.1 item 4; refuse with
   `text-target-invalid` if any target is invalid, duplicate, names an unused or skipped area
   slot, or names a track outside `1` to `track count`.
4. **Master TOC copy consistency.** Read all three master TOC copies (LSN 510 to 519,
   520 to 529, 530 to 539), each as one 10-sector read (specification 1, 1.3). This check
   runs for **every** rewrite (even if no disc text edit is requested), because the master
   TOC locates every area.
   - If copy 2 or copy 3 cannot be read in full, refuse with `toc-copies-differ`, identifying
     which copy is unreadable.
   - If any of the 20 480 bytes of copy 2 or copy 3 differs from the corresponding byte of
     copy 1 (including reserved bytes, manufacturer data, and text channels after the first),
     refuse with `toc-copies-differ`, identifying which copy differs.
   - The refusal names **every** copy that fails: when copy 2 and copy 3 both differ or cannot
     be read, both are named. Copy 1 is never named, because the other copies are compared
     with it.
5. **Area TOC copy consistency.** For each area slot that has at least one edit in the
   request (an **edited slot**), with TOC size `T`, TOC-1 LSN `A`, and TOC-2 LSN `B`:
   - If TOC-1 cannot be read in full (`T` sectors at `A`), refuse with `toc-copies-differ`,
     naming the slot and `toc1`.
   - If `B != 0`: if TOC-2 cannot be read in full (`T` sectors at `B`), refuse with
     `toc-copies-differ`, naming the slot and `toc2`; if any of the `T x 2048` bytes of
     TOC-2 differs from TOC-1, refuse with `toc-copies-differ`, naming the slot and both
     copies.
   - (If `B = 0`, the area has only TOC-1; no comparison is made and only TOC-1 is written.)
   - The refusal names **every** copy that fails, of every edited slot: a copy that cannot be
     read is named by itself (`toc1` or `toc2`, so both when both cannot be read), and two
     copies that can be read and differ are both named.
   - Item 4 never names copy 1 and this item names both copies of a pair that differ: the
     difference is deliberate, because copy 1 is the reference of item 4 and neither copy of
     an area is. A slot that yielded its area from TOC-2 because TOC-1 could not be read
     (specification 3, 3.2 item 4) is still refused here, naming `toc1`.
   - A slot without edits is **not** examined by this item. Its copies may differ or be
     unreadable: that is no reason to refuse (see "Copies of an area that is not edited" below).
6. **Overlap check.** Every sector to be written (9.9 item 2) belongs to one **structure**, the
   master TOC copy or the area TOC copy it is stored in (9.3). The check compares it with the
   following **ranges** of logical sectors, which are all the ranges there are:
   - the three master TOC copies, LSN 510 to 519, 520 to 529 and 530 to 539;
   - for **every used slot** (specification 3, 3.1 item 1), edited or not, whether it yielded
     an area or a skipped area (whatever the reason): TOC-1, LSN `A` to `A + T - 1`, and, when
     `B != 0`, TOC-2, LSN `B` to `B + T - 1`, with `T` as the master TOC gives it (also when
     `T > 128`);
   - for every area that the reader yields (not a skipped area), the audio range, LSN first
     audio LSN to last audio LSN inclusive (specification 3, 3.3), also for an edited slot.

   A track text edit in a slot that has no recorded `SACDTTxt` has no sector: this item skips
   it, and item 7 refuses it afterwards. A disc text edit always has the sectors 511, 521
   and 531 here. The check fails, and the writer refuses with `text-layout-unsupported`, if any of these
   holds:
   - (a) a sector to be written lies in any range other than the range of its own structure
     (for example a master text sector inside a TOC range of a slot, or an area sector inside
     a master TOC copy, inside the audio range of any area, or inside a TOC copy of any other
     slot, **skipped or not**);
   - (b) the same logical sector is to be written twice (for example when two edited slots point
     at the same TOC LSN);
   - (c) for an edited slot with `B != 0`, TOC-1 and TOC-2 share any sector, whether or not a
     sector to be written lies in the shared part. This includes `B = A`, and a TOC-2 that
     starts inside TOC-1 or the other way round.

   Nothing else is checked. In particular:
   - The ranges of a slot that is not edited may overlap each other; that alone does not refuse
     a rewrite. They count only as ranges that a sector to be written must avoid.
   - The other sub-structures of an area TOC (the track lists, `SACD_IGL`, `SACD_ACC`, the
     other text channels) lie inside the range of their TOC copy. A sector to be written
     holds only the structure whose signature items 7 and 8 checked (area TOC sector 0, or the
     first `SACDTTxt`, which cannot be sector 0 because its signature is different), so it
     cannot coincide with any of them.
   - Track start LSNs outside the audio range of their area are a reader warning
     (`track-lsn-outside-area`, specification 3, 3.9.2 item 3), not a reason to refuse: a text
     rewrite neither reads nor writes any track position.
7. **Container presence.**
   - If the request edits any disc text item, byte `[0, 8)` of LSN 511 MUST equal `SACDText`;
     otherwise refuse with `text-container-missing`.
   - If the request edits any track text item for a slot, that slot's sub-structure walk
     (specification 3, 3.7.0) MUST have recorded a `SACDTTxt` structure; otherwise refuse
     with `text-container-missing`.
8. **Existing container layout sanity.** For each container that has at least one edit in the
   request:
   - **Master `SACDText`.** Every non-zero offset in `[16, 48)` MUST lie in `[48, 2048)` and
     its string MUST contain a `0x00` byte strictly before offset `2048`. Every byte in
     `[48, 64)` that is not part of a string referenced by `[16, 48)` MUST be `0x00`.
     Otherwise refuse with `text-layout-unsupported`.
   - **Area text.** Every non-zero offset in `[144, 152)` MUST lie in `[152, 2048)` and its
     string MUST contain a `0x00` byte strictly before offset `2048`. Every byte in
     `[152, 256)` that is not part of a string referenced by `[144, 152)` MUST be `0x00`.
     Otherwise refuse with `text-layout-unsupported`.
   - **Track `SACDTTxt`.** Every non-zero byte in `[8 + 2 x track count, 520)` is forbidden:
     refuse with `text-layout-unsupported`. For every track `i` in `0` to `track count - 1`
     whose offset `o` at `8 + 2i` is non-zero: `o` MUST lie in `[520, 2048)`, `o + 4 <= 2048`,
     and walking its `k` items (as in specification 3, 3.8.1, but bounded by the end of the
     `SACDTTxt` sector at offset `2048` instead of `E`) MUST NOT cross `2048`: every item
     starts at `q` with `q + 2 <= 2048` and ends with a `0x00` byte strictly before `2048`.
     Any item list running past `2048` is refused with `text-layout-unsupported`.
9. **Encoding.** Encode the new value of every edit as 9.7 says. If any character of any edited
   value cannot be represented, refuse with `text-unrepresentable-character`, reporting every
   such character of every edit (9.7.4). Nothing else is computed or reported then: no
   container is packed and no `needed_bytes` is given, because a value that has no encoding has
   no size.
10. **Fit.** Pack every edited container (9.5) and check it against its limit (9.6). If any
    does not fit, refuse with `text-does-not-fit`, reporting every container that does not fit
    (9.6 item 4).

When items 1 to 8 pass, a request in which both a character is unrepresentable (item 9) and a
container would not fit (item 10) is refused with `text-unrepresentable-character` only. A
writer MUST NOT size a value without its unrepresentable characters to report both: the
caller fixes the characters first, and the sizes it then sees are those of the text that will
be written. The refusals in 9.5.3 item 2 (more than 255 items) and 9.6 belong to item 10.

**Why refuse differing copies.** A backup copy that differs from copy 1 may hold a prior
version, a mastering correction, or corruption. Silently overwriting it would destroy data
that the owner may want to inspect, and silently writing only one copy would leave the image
inconsistent. Refusing and naming the differing copies is the only non-destructive rule.

**Copies of an area that is not edited.** A slot without edits is never written (9.9 item 3),
so a rewrite neither overwrites nor hides what its copies hold. Its copies may differ already
(the reader reports `area-toc-copies-differ`, specification 3, 3.2 item 4) without any harm
from the rewrite. Refusing every rewrite of an image because of an area that the request does
not touch would make the disc's other text impossible to correct, and would protect nothing.
This differs from the master TOC (item 4), which is checked for every rewrite because all
areas are located through it. A writer therefore does not refuse for an unedited slot whose
copies differ or cannot be read, and the verification of 9.9 item 5 asks only that such a slot
is unchanged. A refusal of this kind is possible only in the checks above, before any byte
is written: an image that passes 9.4 is never refused later because of its copies.

## 9.5 Packing, alignment, terminators, and offsets

Each modified container is repacked from scratch inside its own storage region (`[48, 2048)`
for `SACDText`, `[152, 2048)` for area text, `[520, 2048)` for `SACDTTxt`). Containers with
no edits in the request are not modified.

### 9.5.1 Terminators and alignment

1. **String terminator.** Every stored text string is terminated by a **single `0x00` byte**,
   for **all** character sets 0 to 7. (None of the two-byte sequences in
   `spec/charsets/set{3,4,5,6}-*.txt` contains the byte `0x00` or any byte below `0x20`.)
2. **4-byte alignment.** Every stored entry in a container starts at a byte offset divisible
   by 4 and is padded after its `0x00` terminator with zero or more `0x00` bytes so that its
   occupied size is a multiple of 4:
   - for a string of `b` payload bytes (excluding terminator), its aligned size is
     `aligned_str(b) = 4 x ceil((b + 1) / 4)` bytes;
   - for a `SACDTTxt` item of `b` payload bytes (excluding its 2-byte header and terminator),
     its aligned size is `aligned_item(b) = 4 x ceil((b + 3) / 4)` bytes.
3. **Unused tail bytes.** After the last placed entry, all remaining bytes up to offset
   `2048` are set to `0x00`.

### 9.5.2 Packing `SACDText` and area text

Let `M` be 16 for `SACDText` or 4 for area text, and `S` be the storage start (`48` for
`SACDText`, `152` for area text).

1. For each item index `i` from `0` to `M - 1`, determine its **new byte sequence** `B_i`:
   - If item `i` is **not** in the request: if its existing offset is `0`, `B_i` is absent;
     otherwise `B_i` is its existing raw bytes from that offset up to (not including) the
     first `0x00` byte. If `B_i` has length `0`, `B_i` is absent. Untouched bytes are copied
     verbatim without re-encoding or validation against 9.7.
   - If item `i` **is** in the request: if the new value is empty, `B_i` is absent; otherwise
     encode the new value per 9.7 to produce `B_i`.
2. **Placement and deduplication.** Set cursor `pos = S` and maintain a map from byte
   sequence to placed offset, initially empty. For `i = 0` to `M - 1`:
   - If `B_i` is absent, set offset entry `i` to `0`.
   - Otherwise, if `B_i` is already in the map, set offset entry `i` to the existing offset
     (sharing one stored copy).
   - Otherwise, let `sz = aligned_str(len(B_i))`. Record offset entry `i` as `pos` and add
     `B_i -> pos` to the map. Place `B_i`, followed by `sz - len(B_i)` bytes of `0x00`, at
     `[pos, pos + sz)` (checked against `2048` in 9.6). Advance `pos` by `sz`.
3. Write each offset entry `i` as a `u16` big-endian integer in the offset table (`[16, 48)`
   for `SACDText`, `[144, 152)` for area text).
4. Set `[pos, 2048)` to `0x00`.

*Why deduplication matters.* Existing discs frequently point both album and disc items (such
as album title and disc title) to the same string offset. Deduplicating by exact byte sequence
guarantees that editing only one of two previously shared items never corrupts the other, and
that setting both to the same new text stores only one copy.

### 9.5.3 Packing `SACDTTxt`

For each track `i` from `0` to `track count - 1`:

1. Build the track's **ordered item list** `L_i`, where each element is a triple
   `(type, reserved_byte, raw_bytes)`:
   - Start from the existing list parsed at the track's existing offset (if non-zero), keeping
     each item's `type`, `reserved_byte` (offset 1 of the item header), and raw bytes up to
     (not including) its first `0x00`. Items with an unknown `type`, phonetic items, and
     items with `0` payload bytes are kept verbatim without re-encoding.
   - Apply every edit in the request targeting track `i`, in ascending order of item `type`:
     - If the new value is **empty**, remove **all** existing items of that `type` from
       `L_i`.
     - If the new value is **non-empty**, encode it per 9.7 to produce `raw_bytes`. If `L_i`
       already contains one or more items of that `type`, keep the `reserved_byte` of the
       **last** such item (per specification 3, 3.8.1 item 4.4, where the last occurrence
       wins), remove all occurrences of that `type`, and place the single replacement item at
       the position of the last removed occurrence. If `L_i` had no item of that `type`,
       append `(type, 0x20, raw_bytes)` to the end of `L_i`.
   - (Tracks with no edits keep their existing items verbatim, including any duplicate item
     types.)
2. Check item count: if `len(L_i) > 255`, refuse with `text-does-not-fit` (a track text list
   header stores the item count as a `u8`, maximum 255).
3. If `L_i` is empty, track `i` has **no list** (offset entry `i` will be `0`).
4. Otherwise, serialize `L_i` into a **track-list byte block** `K_i`:
   - 4-byte header: `[len(L_i), 0x00, 0x00, 0x00]`.
   - For each `(type, reserved_byte, raw_bytes)` in `L_i`: emit `type`, `reserved_byte`,
     `raw_bytes`, and `aligned_item(len(raw_bytes)) - 2 - len(raw_bytes)` bytes of `0x00`
     (which always includes at least one `0x00` terminator).
   - Because the header is 4 bytes and every item is 4-byte aligned, `len(K_i)` is always a
     multiple of 4.
5. **Placement and deduplication.** Set cursor `pos = 520` and maintain a map from byte
   block to placed offset, initially empty. For `i = 0` to `track count - 1`:
   - If track `i` has no list, set offset entry `i` to `0`.
   - Otherwise, if `K_i` is already in the map, set offset entry `i` to the existing offset.
   - Otherwise, record offset entry `i` as `pos`, add `K_i -> pos` to the map, place `K_i` at
     `[pos, pos + len(K_i))` (checked against `2048` in 9.6), and advance `pos` by
     `len(K_i)`.
6. Write each offset entry `i` (`0` to `track count - 1`) as a `u16` big-endian integer at
   `8 + 2i`. Leave `[8 + 2 x track count, 520)` untouched.
7. Set `[pos, 2048)` to `0x00`.

*Note on zero-length untouched items.* An existing untouched item with `0` payload bytes has
`aligned_item(0) = 4` bytes (`[type, reserved, 0x00, 0x00]`), keeping the reader's
zero-skipping step (specification 3, 3.8.1 item 4.5) aligned to the next item's `type` byte.

## 9.6 The "fits" rule and capacity limits

A rewrite **never** moves sectors, allocates new sectors, spills into adjacent sectors, or
grows the image file. Every modified container has a fixed byte capacity:

| Container | Storage range | Limit `limit_bytes` |
|---|---|---|
| Master `SACDText` | `[48, 2048)` | **2000 bytes** |
| Area text (sector 0) | `[152, 2048)` | **1896 bytes** |
| Track `SACDTTxt` | `[520, 2048)` | **1528 bytes** |

1. After packing a container per 9.5 (including deduplication, `0x00` terminators, and 4-byte
   alignment), let `needed_bytes = pos - S`, where `S` is the storage start (`48`, `152`, or
   `520`) and `pos` is the final cursor position (ignoring the cap check).
2. The container **fits** if and only if `needed_bytes <= limit_bytes` (equivalently,
   `pos <= 2048`).
3. If `needed_bytes > limit_bytes`, the writer MUST refuse the entire rewrite with error
   `text-does-not-fit`, reporting for each overflowing container: the container identifier
   (`disc`, or `area` / `tracks` with its slot), `needed_bytes`, and `limit_bytes`.
4. The writer MUST compute `needed_bytes` for all edited containers even if an earlier one
   already overflows, so a planning report can list every container that does not fit. This
   is 9.4 item 10; it is reached only when every edited value has an encoding (9.4 item 9).
5. **All-or-nothing.** If any container does not fit, no container in the request is written.

*Example limit check.* A disc has `SACDText` with only two distinct items, album title and
album artist (and disc title/artist aliased to them). If album title is 100 bytes in ISO
8859-1, it takes `4 x ceil(101 / 4) = 104` bytes. An edit replacing album title with a
1900-byte ISO 8859-1 string takes `4 x ceil(1901 / 4) = 1904` bytes; together with the
remaining album artist string, `needed_bytes` exceeds `limit_bytes = 2000`, so the writer
refuses with `text-does-not-fit` and reports `needed_bytes` and `2000`.

## 9.7 Character encoding and unrepresentable characters

Each edited value is encoded using the character set of the container's **first locale entry**
(low 3 bits only, specification 2, 2.6.2):

- Master `SACDText`: master TOC offset `138`, low 3 bits (specification 2, 2.5.3 item 2).
- Area text and `SACDTTxt`: that area's TOC offset `90`, low 3 bits (specification 3, 3.5
  item 2).

The rule holds even when `text channel count` is `0` or the locale's language code is empty.
Locale entries are never modified by a text rewrite.

### 9.7.1 Control characters

1. Every scalar value strictly below `U+0020` (`U+0000` to `U+001F`) MUST be refused as
   unrepresentable for **all** character sets (0 to 7).
2. *Rationale.* `0x00` terminates every text string, and specification 2, 2.6.4 item 3
   replaces decoded code points below `U+0020` with `U+0020`, so no control character below
   `U+0020` can round-trip unchanged.

### 9.7.2 Encoding per character set

| Code (low 3 bits) | Character set | Encodable scalar values | Rule |
|---|---|---|---|
| 0 | not assigned | `U+0020` to `U+00FF` | 1 byte equal to the code point value |
| 1 | ISO 646 IRV (ASCII) | `U+0020` to `U+007F` | 1 byte equal to the code point value; `U+0080` and above are refused on edited values |
| 2 | ISO 8859-1 | `U+0020` to `U+00FF` | 1 byte equal to the code point value |
| 3 | Shift JIS for music | `charsets/set3-shift-jisx0213.txt` | greedy reverse lookup (9.7.3) |
| 4 | KS C 5601-1987 | `charsets/set4-euc-kr.txt` | reverse lookup (9.7.3) |
| 5 | GB 2312-80 | `charsets/set5-euc-cn.txt` | reverse lookup (9.7.3) |
| 6 | Big5 | `charsets/set6-big5.txt` | reverse lookup with canonical tie-break (9.7.3) |
| 7 | not assigned | `U+0020` to `U+00FF` | 1 byte equal to the code point value |

Note that for set 1, **untouched** existing items are copied verbatim (9.5.2, 9.5.3), so
legacy bytes `0x80` to `0xFF` in untouched items do not block rewriting other items.

### 9.7.3 Reverse lookup for sets 3 to 6

Walk the input sequence of Unicode scalar values from index `i = 0` to `len - 1`:

1. **Set 3 two-code-point match (mandatory first check).** `set3-shift-jisx0213.txt` contains
   25 two-byte sequences that decode to two code points (a base character followed by a
   combining mark or tone letter; 11 of those second code points also appear as standalone
   entries). If `i + 1 < len` and the pair `(s[i], s[i + 1])` matches a two-code-point entry
   in the table, emit its two bytes and advance `i` by `2`.
2. **Single-code-point match.** Look up `(s[i])` in the table:
   - If found, emit its byte sequence (1 or 2 bytes) and advance `i` by `1`.
   - For set 3, note the table's exact mappings: `U+005C` (reverse solidus) encodes as
     `0x815F` (not `0x5C`), `U+00A5` (yen sign) as `0x5C`, `U+007E` (tilde) as `0x81B0`
     (not `0x7E`), `U+203E` (overline) as `0x7E`, and `U+301C` (wave dash) as `0x8160`.
   - For **set 6 (Big5)**, exactly four code points have two encodings in
     `set6-big5.txt`. A writer MUST emit the numerically smallest two-byte sequence:

     | Code point | Table entries | Canonical encoding |
     |---|---|---|
     | `U+FF0F` | `0xA1FE`, `0xA241` | `0xA1FE` |
     | `U+FF3C` | `0xA240`, `0xA242` | `0xA240` |
     | `U+5341` | `0xA2CC`, `0xA451` | `0xA2CC` |
     | `U+5345` | `0xA2CE`, `0xA4CA` | `0xA2CE` |

3. **Unrepresentable.** If neither step 1 nor step 2 matches, record `s[i]` as
   unrepresentable (with its scalar-value index `i` and field target) and advance `i` by `1`
   so that every unrepresentable character in the string is collected.
4. **No vendor extensions or composition.** Characters added only by CP932, JIS X 0213:2004,
   Unified Hangul Code, GBK, GB 18030, CP950, or HKSCS are not in the normative tables and
   MUST be refused. KS X 1001:1998 composition sequences (beginning with `0xA4D4`) MUST NOT
   be emitted.
5. **Round-trip property.** In all four tables, no single-byte entry is a lead byte of any
   two-byte entry, and no two-byte entry contains `0x00` or any byte below `0x20`. Therefore
   any encoded byte sequence produced by 9.7.2 and 9.7.3 decodes back to the exact input
   scalar values under specification 2, 2.6.3 and 2.6.4.

### 9.7.4 Refusal on unrepresentable characters

If one or more characters in any edited value are unrepresentable, the writer MUST refuse
the entire rewrite with error `text-unrepresentable-character`. It MUST NOT silently
substitute `?`, U+FFFD, spaces, or transliterations. The refusal MUST report every offending
character (target, zero-based scalar-value index, and code point), of every edit. It is the
check of 9.4 item 9, made before any container is packed or sized: when a container would also
not fit, only this refusal is given (9.4, after item 10).

## 9.8 Text channels after the first

1. A writer modifies **only the first text channel**:
   - master TOC: sector 1 (`SACDText`, LSN 511, 521, 531);
   - area TOC: the first `SACDTTxt` found by the walk of specification 3, 3.7.0 (in TOC-1 and,
     when present, TOC-2).
2. Text channels after the first MUST be left **byte-for-byte unchanged**:
   - master TOC sectors 2 to 8 (LSN 512 to 518, 522 to 528, 532 to 538);
   - any second or subsequent `SACDTTxt` sector encountered in an area TOC chain.
3. A writer's plan/report MUST report:
   - the stored `text channel count` of the master TOC (offset 128), for every rewrite;
   - for **every edited slot**, whatever its edits are (area text, track text, or both): the
     stored `text channel count` of its area TOC (offset 80), and the number of sectors with
     the signature `SACDTTxt` that the walk of specification 3, 3.7.0 meets (the first, which
     is the one written, and the later ones, which are ignored), which is 0 when there is none.
   This lets the caller inform the user when additional languages exist and were not updated.
   The report SHOULD also carry the warnings of the read of the image (specification 7, 7.7),
   in particular `area-toc-copies-differ` for a slot that is not edited.

## 9.9 Consistency, other fields, and verification

1. **No other checksums or length fields.** Neither the master TOC nor the area TOC contains
   a checksum, CRC, or byte-length field covering descriptive text bytes. The master TOC is
   always 10 sectors; the area TOC size `T` (in the master TOC and at area header offset 10)
   and all sub-structure chain positions remain unchanged.
2. **Identical copies.** After packing a container, the exact same 2048-byte logical sector
   data is written to every copy listed in 9.3 (all 3 master TOC copies; both TOC-1 and TOC-2
   when `B != 0`). A container is **edited** if the request has at least one edit that targets
   it, even one whose new value equals the stored value. Every copy of every edited container
   is written, whether or not the repacked bytes differ from the stored bytes, and no other
   sector is written. The sectors written in this way are the sectors that the plan reports and
   that the corpus lists as `changed_lsns` (ascending, each once).
3. **All other bytes untouched.** Every byte in the image file outside the modified logical
   sectors' `[k x P + D, k x P + D + 2048)` ranges MUST remain byte-for-byte identical to the
   input image. In particular, all audio sectors, all non-data framing bytes (`[0, 6)` in
   raw-2054), all untouched text channels, and all TOC sectors not listed in 9.3 MUST NOT
   change.
4. **No partial writes.** Either every planned sector write completes or the rewrite fails
   with no partial changes left in the destination image. (The file-handling mechanism —
   writing to a temporary file and renaming, or writing and syncing an undo record before
   in-place modification — is outside this format specification.)
5. **Verification.** After writing, a writer SHOULD re-read the resulting image through the
   normal reading rules of specifications 1 to 3 and confirm that:
   - the image still opens without rejection and lists the same areas and tracks;
   - every edited item reads back equal (code point for code point) to its requested value
     (or absent if removed);
   - the three master TOC copies are byte-for-byte identical;
   - for every edited slot, TOC-1 and TOC-2 (when `B != 0`) are byte-for-byte identical;
   - every other sector of the image, and so every copy of a slot that is not edited, is
     byte-for-byte what it was in the input (item 3). Copies of a slot that is not edited that
     differed in the input differ in the same way; this is not a failure.

   The read of this item follows 9.4 item 1 (no recovery). A failed verification shows a fault
   of the writer, not a property of the input: every property of the input that makes a rewrite
   refuse is checked by 9.4 before any byte is written. A writer that fails the verification
   MUST discard the rewritten image (item 4) and report an internal error; this is not one
   of the refusal codes of 9.10.

## 9.10 Summary of refusal codes and limits

These codes are **writer refusal codes**. They are not reader diagnostic codes and never
appear in the reader warning sets of specification 7, 7.7.

| Code | Condition | Section |
|---|---|---|
| `sector-format-unsupported` | image uses raw-2064 stored sectors | 9.2 |
| `toc-copies-differ` | a master TOC copy (520/530) or the TOC-1/TOC-2 of an edited area is unreadable or differs byte-for-byte; the copies of an area that is not edited do not matter | 9.4 items 4 to 5 |
| `text-target-invalid` | unknown field/type, duplicate target, unused/skipped area slot, or track out of range | 9.1 item 4 |
| `text-container-missing` | `SACDText` absent for a disc text edit, or `SACDTTxt` absent for a track text edit | 9.4 item 7 |
| `text-layout-unsupported` | existing offset out of storage range, unterminated string, non-zero bytes in reserved gap region, item list crossing sector end, a sector to be written inside another structure's range, a sector written twice, or TOC-1 and TOC-2 of an edited slot sharing a sector | 9.4 items 6 and 8 |
| `text-unrepresentable-character` | control code point `< U+0020`, `>= U+0080` for set 1, or code point(s) absent from the container's character set; refused before any size is computed | 9.4 item 9, 9.7 |
| `text-does-not-fit` | repacked aligned size exceeds `limit_bytes` (or a track text list exceeds 255 items) | 9.4 item 10, 9.5.3 item 2, 9.6 |

Names used in reports (and by the corpus manifest): slots are `2ch` and `mch`; master copies
are `master-copy-2` and `master-copy-3`; area copies are `<slot>:toc1` and `<slot>:toc2`, for
example `2ch:toc1`; containers are `disc`, `area:<slot>` and `tracks:<slot>`. Lists in a
report (copies, overflows, unrepresentable characters) are ordered master first, then slot
`2ch`, then `mch`, and within a container by item index, then character index.

| Container | Storage range | Limit | Max items |
|---|---|---|---|
| Master `SACDText` | `[48, 2048)` | 2000 bytes | 16 |
| Area text | `[152, 2048)` | 1896 bytes | 4 |
| Track `SACDTTxt` | `[520, 2048)` | 1528 bytes | 255 tracks, 255 items per track |
