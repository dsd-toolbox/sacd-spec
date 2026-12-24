# 1. Disc image layout

This specification defines how an SACD disc image stores logical sectors, how a reader
detects the storage format, how LSNs are addressed, and where the tables of contents (TOCs)
are. It is normative. Conventions are in [00-conventions.md](00-conventions.md).

## 1.1 Scope

1. An **image** is a finite sequence of bytes holding the Super Audio CD (Scarletbook) high
   density layer of one disc, from LSN 0 up to some last sector.
2. Images are assumed to hold **decrypted** data. Physical discs protect their audio areas;
   removing that protection is outside the scope of these specifications. An image whose
   audio is still encrypted is read like any other image; its audio sectors are then
   malformed (specification 4) and produce fill.
3. The CD layer of a hybrid disc is not part of an image.

## 1.2 Stored sector formats

An image stores each logical sector inside a **stored sector** of `P` bytes, with the 2048
bytes of user data at offset `D` within it. Three formats exist:

| Format | Stored sector size `P` | Data offset `D` | Bytes before the data | Bytes after the data |
|---|---|---|---|---|
| plain | 2048 | 0 | none | none |
| raw-2054 | 2054 | 6 | 6: sector ID (4) and ID error detection code (2) | none |
| raw-2064 | 2064 | 12 | 12: sector ID (4), ID error detection code (2), copyright management information (6) | 4: error detection code |

1. The bytes before and after the data in a raw format are not interpreted. A reader MUST NOT
   validate them, and their values MUST NOT change any outcome.
2. One image uses one format for all its sectors.

## 1.3 Addressing

For an image of `L` bytes in a format with stored sector size `P` and data offset `D`:

1. The image has `N = floor(L / P)` sectors. A trailing partial stored sector (when `L` is
   not a multiple of `P`) does not count, even if its user-data bytes are all present.
2. Logical sector `k` exists if and only if `k < N`. Its 2048 bytes are image bytes
   `[k x P + D, k x P + D + 2048)`.
3. A **read** of `n` sectors starting at LSN `a` (n >= 1) succeeds if and only if
   `a + n <= N`, computed without overflow. A read that does not succeed returns no data: a
   reader MUST NOT return the sectors that do exist from a read that fails.
4. LSNs read from an image are `u32` values. Any LSN, and any LSN plus a count, can exceed
   `N`; such reads fail as item 3 says. A reader MUST NOT wrap LSN arithmetic.
5. **I/O errors.** A read from a medium can also fail because the medium or the operating
   system reports an error (an **I/O error**) for sectors that exist. The specifications make
   no difference between the two: a read that fails with an I/O error is a read that does not
   succeed (item 3), returns no data, and is treated everywhere as a read of sectors that are
   missing. This holds for a reader that detects the format (1.4), reads the master TOC
   (specification 2, 2.2 item 1), compares copies (1.5.1 item 3), recovers (1.5.3) and reads
   area TOCs (specification 3, 3.2). A recovering reader
   decides whether to go on to a copy as for missing sectors. Because an I/O error can be
   temporary (a network share, a loose drive), a reader that rejects the image in the end,
   when at least one of the reads that led there failed with an I/O error, MUST let its caller
   see that: it returns the I/O error itself, or the code of 7.7.1 that missing sectors give
   with the I/O error attached, so that the result can be told apart from an image that
   lacks the sectors. A reader that does not recover MAY stop at the first I/O error and
   return it, and need not map it to a code. An image file cannot hold an I/O error, so
   the corpus has no case for it. A reader is tested by making reads fail itself, as the
   recovering corpus cases say (`corpus/README.md`).

## 1.4 Format detection

The master TOC begins with the signature `SACDMTOC` at LSN 510 (section 1.5). A reader detects
the format by looking for that signature:

1. For each candidate in this order: plain (`P = 2048`, `D = 0`), raw-2064 (`P = 2064`,
   `D = 12`), raw-2054 (`P = 2054`, `D = 6`):
   - take the 8 image bytes starting at byte position `510 x P + D`;
   - if all 8 bytes exist and equal `SACDMTOC`, the image has this format; stop. Bytes whose
     read fails with an I/O error (1.3 item 5) do not exist; the candidate does not match.
2. If no candidate matches, **reject the image** with error `not-scarletbook`.
3. The order is normative. An image that matches more than one candidate has the first
   matching format.
4. Detection looks at those 8 bytes only. It does not require LSN 510 to exist as a complete
   sector: an image whose length ends inside the master TOC is detected and then rejected by
   specification 2 (`master-toc-truncated`).
5. A reader MAY accept a caller's explicit choice of format instead of detecting it. When it
   detects, it MUST follow this section.

## 1.5 Disc layout

The high density layer is organised as follows. Only the structures marked "read" are used by
these specifications.

| LSN | Content | Read |
|---|---|---|
| 0 to 509 | file system and reserved sectors | no |
| 510 to 519 | master TOC, copy 1 (10 sectors; specification 2) | yes |
| 520 to 529 | master TOC, copy 2 | no |
| 530 to 539 | master TOC, copy 3 | no |
| from 540 | area TOCs and audio areas, at the positions the master TOC gives | yes |

### 1.5.1 Master TOC redundancy

1. The master TOC is stored three times, at LSN 510, 520 and 530. The copies are meant to be
   identical.
2. A reader MUST read the master TOC from LSN 510. Its outcome (accepted, rejected, and every
   value) MUST be exactly what LSN 510 to 519 yield. A reader MAY compare the copies and warn
   `master-toc-copies-differ` when they differ, but MUST NOT substitute a copy for LSN 510,
   except as 1.5.3 allows when LSN 510 to 519 cannot be used.
3. A reader that compares the copies does so as follows. Each copy at LSN 520 and 530 is read
   as one read of 10 sectors (1.3), like LSN 510 (specification 2, 2.2 item 1); a copy whose
   read fails is not compared and causes no warning. A copy that is read **differs** when any
   of its 20 480 bytes differs from the byte in the same position of LSN 510 to 519. All bytes
   take part, including reserved bytes, bytes no syntax table lists, text channels a reader
   does not decode, and the manufacturer data of sector 9 (0.2 item 6). The comparison is
   made only if the master TOC at LSN 510 was accepted (specification 2, 2.2).
   `master-toc-copies-differ` is reported at most once per image, with no context, whether one
   or both copies differ.

### 1.5.2 Areas

1. A disc has at most two audio **areas**: the **2-channel area** and the **multichannel
   area**. Either may be absent, but a readable disc has at least one (specification 7).
2. Each area has an area TOC stored twice, **TOC-1** and **TOC-2**, and a contiguous range of
   **audio sectors**. On real discs TOC-1 comes immediately before the audio sectors and TOC-2
   immediately after them, but readers MUST NOT assume this: the master TOC gives the
   position of each copy, and the area TOC gives the audio range.
3. The master TOC fields that locate the area TOCs are in specification 2, section 2.3. The
   way a reader chooses between TOC-1 and TOC-2 is in specification 3, section 3.2.
4. The area TOC fields that give the audio range (first and last audio LSN) are in
   specification 3, section 3.3. Audio sectors are read as specification 4 describes.
5. Structures may overlap or lie in implausible places in a hostile image. These
   specifications define the result of every such case; no structure is required to be at
   any particular LSN except the master TOC.

### 1.5.3 Recovery from an unusable copy (optional)

A disc whose first copy of a TOC is damaged can still hold an intact one. A reader MAY read such
a disc from the intact copy, as this section says. A reader that does so is a **recovering
reader**. It changes nothing for a disc whose first copies are usable: for that disc every
outcome, value and warning is the one the other sections give.

1. **Usable master copy.** A copy of the master TOC at LSN 510, 520 or 530 is **usable** when
   its 10 sectors can be read as one read (a read that fails with an I/O error cannot, 1.3 item 5), its first 8 bytes are `SACDMTOC`, and its version
   major number is 0 or 1 (specification 2, 2.2 items 1 to 3). Nothing else is part of this
   test. In particular, a copy whose area pointers or text are damaged is usable, and is read
   as it stands.
2. **Choice.** If the copy at LSN 510 is usable, a recovering reader MUST use it. Otherwise it
   uses the copy at LSN 520 if that is usable, else the copy at LSN 530 if that is usable. All
   ten sectors come from the chosen copy; copies are never combined.
3. **Detection.** If no candidate of 1.4 matches at LSN 510, a recovering reader looks for the
   signature at LSN 520 and then at LSN 530, trying the three formats in the order of 1.4 at
   each. The first match gives the format of the image, and items 1 and 2 are applied in that
   format.
4. **Warning.** A reader that uses the copy at LSN 520 or 530 MUST warn `master-toc-copy-used`
   with the LSN of that copy, once per image. `master-toc-copies-differ` is not reported for
   that image (1.5.1 item 3).
5. **No usable copy.** The image is rejected with the error the copy at LSN 510 gives without
   this section. When a read at LSN 510 failed with an I/O error, that error is the one a
   missing sector gives: `not-scarletbook` if no signature was found in any detection step,
   else `master-toc-truncated` (specification 2, 2.2 item 1). If a read failed with an I/O error,
   the rejection also keeps that error visible to the caller (1.3 item 5).
6. **Area TOCs.** The matching rule for TOC-1 and TOC-2 is specification 3, 3.2.1. A
   recovering reader applies both rules.
7. This section applies to image files. It does not change specification 6 (reading over the
   network). Specification 9 does not use it: a rewrite reads the image as a reader that does
   not recover (specification 9, 9.4 item 1), and refuses an image whose master TOC copies
   differ, or whose copies of an area to be edited differ (9.4 items 4 and 5). Whether the
   copies of an area that is not edited are equal does not matter to a rewrite.

## 1.6 Limits

| Item | Value |
|---|---|
| Logical sector size | 2048 bytes |
| Stored sector sizes | 2048, 2054, 2064 bytes |
| LSN range | 0 to 2^32 - 1 (`u32`); only LSNs below `N` exist |
| Master TOC position | LSN 510, 10 sectors (copies at 520 and 530: 1.5.1, 1.5.3) |
| Largest real disc | 4 173 824 sectors (dual-layer, 8.5 GB). A reader of image files MUST NOT rely on any upper bound on `N`. (A network client applies its own bound to the size a server reports, specification 6, 6.7.) |
