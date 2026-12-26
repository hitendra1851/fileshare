# Verdiq vs Relativity: zl_farmer-d_000.pst, nested items (gap 3), 26 Dec 2026

The 20 Dec re-run closed gaps 1 and 2 of Suman's reconciliation. What remained was gap 3: **331 items nested inside
attachments** that Relativity extracts and Verdiq did not (Relativity level 3: 187 duplicates, 144 unique / primary).
This report covers the fix for gap 3 and its result on Farmer.

## Result

| Measure | Relativity | Verdiq 20 Dec | Verdiq with the gap 3 fix | Difference now |
|---|---:|---:|---:|---:|
| Total items | 32,092 | 31,761 | **32,113** | +21 |
| Duplicates suppressed | 20,884 | 20,699 | **20,898** | +14 |
| Unique documents | 11,208 | 11,062 | **11,215** | +7 |

The gap went from **−331 items to +21**. Verdiq now extracts every kind of nested item Relativity does. The remaining
+21 are a handful of objects that Verdiq extracts and Relativity does not (listed below), plus the ±2 residual already
present before.

**How these numbers were produced.** The fix only changes what is extracted from legacy Office attachments, so the
full Farmer run of 25 Dec (workspace 315, identical to the 20 Dec run item for item) was taken as the base. The new
extraction code was run on all 1,998 legacy `.doc` / `.xls` / `.ppt` / `.pps` documents of that run, and each object
found was counted once for the kept document and once for every suppressed duplicate copy of it, as the new
duplicate recording does. A full reprocess of Farmer with the new build is running to confirm these figures; the
final numbers will be sent when it completes.

## What was missing and what changed

All 331 items Relativity has and Verdiq did not are OLE objects embedded in legacy binary Office files: 133 in
PowerPoint 97-2003, 35 in Word 97-2003 and 19 in Excel 97-2003 (counted on Relativity's duplicate side). They are
Visio drawings, Paintbrush bitmaps, Word Pictures, embedded Word / Excel / PowerPoint files, OrgPlus organisation charts,
ClipArt and form controls.

| Cause in Verdiq | Fix |
|---|---|
| Legacy `.ppt` and `.xls` files returned no embedded objects at all (only the newer `.pptx` / `.xlsx` were read) | Their OLE objects are now read (Aspose.Slides / Aspose.Cells) |
| Legacy `.doc` files: 7 of 20 objects were missed (Word Pictures, Paintbrush / Photo Editor pictures, form buttons) | Objects read through Aspose.Words, which finds all of them |
| Objects were returned as raw OLE containers, so they could not be identified or searched | Each object is turned into the file it holds: an embedded `.doc` / `.xls` / `.ppt` / `.vsd`, the bitmap of a Paintbrush picture, the packaged file of a Packager object, or the object's data stream |
| An object holding a bitmap counted as an "embedded image" and was dropped by *Skip MS Office embedded images* | OLE objects follow the embedded-objects option, whatever they hold |
| A suppressed duplicate recorded only its direct attachments, never the objects nested in them | Every nested item of a suppressed family is recorded, so nested duplicates are counted |
| (Matching Relativity) Microsoft Graph charts | Not extracted: they are the chart drawn in the parent, as in Relativity |

For the 72 OrgPlus objects (Relativity type "Unknown") the extracted bytes are identical to Relativity's (same MD5).
For the other types both tools extract the same objects but write them out differently, so the hashes differ; this
does not affect the counts, because nested items are suppressed with their family, not on their own hash.

## Remaining difference: objects Verdiq extracts and Relativity does not

| Parent file | Object | Kept | Duplicates |
|---|---|---:|---:|
| `opldoconline.doc` | Paintbrush picture | 1 | 3 |
| `gas0426.doc` | Paintbrush picture | 1 | 2 |
| `DukeTecoTap.xls` | Paintbrush picture | 1 | 2 |
| `EWS Org1108.ppt` (and a second copy) | OrgPlus chart (OLE 1.0) | 2 | 1 |
| `contest.ppt` | one ClipArt object of seven | 1 | 2 |
| `Public Report1.ppt` | Adobe Photoshop image | 1 | 2 |
| `electricgasrfp6101.doc` | Microsoft Photo Editor picture | 1 | 0 |
| **Total** | | **8** | **12** |

The kept side is +9 against Relativity in total; one kept item is not yet pinned to a file (Relativity's list of unique
nested items gives no parent). With the ±2 already present before, this gives the +7 / +14 above.

Relativity does extract Paintbrush pictures embedded in PowerPoint, OrgPlus charts of the newer format and the other
ClipArt objects of the same presentation, so there is no consistent rule to copy without risking losing real content.
Verdiq keeps these objects as documents; they are listed in `farmer-nested-objects.csv`.

## Processing settings

Same as the 20 Dec re-run (UTC, Global deduplication, propagate deduplication data, *Deduplicate undated items by
content* on, OCR on, Office embedded images skipped, REL numbering), with one change: **Skip MS Office embedded objects
is off**, as Relativity extracts embedded objects.

## Files

| File | Rows | Content |
|---|---:|---|
| `farmer-nested-objects.csv` | 153 | Every embedded object now extracted: parent control number, file and folder, object name, size and MD5, number of suppressed duplicate copies of the parent, and whether the MD5 equals Relativity's |
