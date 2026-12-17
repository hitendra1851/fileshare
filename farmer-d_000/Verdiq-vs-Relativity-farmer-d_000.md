# zl_farmer-d_000.pst: Verdiq re-run vs Relativity

Re-processed on 16 Dec 2026 with the renewed Aspose licence (valid to 15 Jan 2027).
Workspace 312, source "zl_farmer-d_000 (licensed run 09:25)", finished 18:16 UTC, 0 failed items.

## Side by side

| | Relativity | Verdiq (your run, expired licence) | Verdiq re-run |
|---|---|---|---|
| Items discovered | 32,092 (2.25 GB) | 1,613 (~138 MB) | **31,761 (2.56 GB)** |
| Duplicates | 20,884 (1.60 GB) | 210 families (280 items) | **19,809 (1.78 GB)**: 14,366 duplicate emails + 5,443 of their attachments |
| Unique (published) | 11,208 (0.65 GB) | not shown | **11,952 (0.77 GB)**: 7,507 emails + 4,445 attachments |
| Text extracted | 31,896 of 32,092 (99.4%) | incomplete for 1,223 | **11,866 of 11,952 unique (99.3%)** |
| Exceptions | 0 | 1,287 | **2,017**, of which only 98 are real failures (see below) |
| "(Aspose.Email Evaluation)" in subjects | - | yes | **0** |

Independent check with readpst (pst-utils): 21,302 messages + 9,604 attachments = 30,906 items in 47 folders.

## Your three findings

1. **Text extraction (expired licence): fixed.** With the new licence the 1,223 partial-text errors are gone;
   text is extracted for 99.3% of unique documents, the same rate as Relativity.
2. **Odd-looking subjects: fixed.** No subject, original or duplicate, contains "(Aspose.Email Evaluation)".
3. **Old Office files: confirmed, still a gap.** These are Word 6.0/95 documents (checked by file signature),
   e.g. all 44 copies of fdlet.doc in the "First Delivery" emails. Aspose cannot read Word 95; Relativity can.
   Fix planned: a fallback text extractor for Word 6/95 and pre-97 Excel.

## Why the item count was so low before

Your run had the expired licence: Aspose.Email in evaluation mode reads only a limited number of items per
folder, so the PST burst stopped early (1,613 documents). With the licence, Verdiq burst 21,873 messages with
0 failures and the total (31,761) is within 1% of Relativity (32,092).

## Remaining differences (to investigate, not yet explained)

- **Unique: Verdiq 11,952 vs Relativity 11,208 (+744); duplicates 19,809 vs 20,884 (-1,075).** Verdiq de-duplicates
  whole email families by a strict fingerprint (from, to, cc, bcc, subject, sent time to the second, body hash and
  every attachment's hash; meetings also by start time). Relativity uses its own message hash with different fields,
  so emails it treats as the same can stay unique in Verdiq. Comparing Relativity's duplicate list (control number +
  hash) with Verdiq's DEDUP_HASH column would pin this down.
- **Total: Verdiq 31,761 vs Relativity 32,092 (-331).** Likely embedded objects (images inside Office files,
  signatures) that Relativity extracts as child items and Verdiq records as "EmbeddedSkipped" or does not split out.
- **Text volume: Relativity 0.43 GB of text vs Verdiq 53 MB** (Relativity's figure includes the 20,884 duplicates).
  Worth checking whether spreadsheet text is complete in Verdiq.

## Exceptions (farmer-exceptions.csv)

| Category | Count | Meaning |
|---|---|---|
| PlaceholderDate | 1,769 | informational: emails carrying a placeholder date (year 0002 / 1979) |
| ExtensionMismatch | 153 | informational: extension does not match content; file was still processed |
| Corrupt | 76 | 64 Word 6.0/95 .doc (34 distinct files), 3 Word 97 fast-saved .doc ("complex format"), 6 old .xls (Excel 5/95 or BIFF4) |
| EmbeddedSkipped | 14 | embedded objects not extracted |
| Unsupported | 2 | |
| OcrFailed / EncodingDetected / VirusScanPartial | 1 each | |

Relativity reports 0 exceptions because it reads the old formats and does not flag placeholder dates.

## Known issue in this run

50 documents (37 emails + 13 attachments, document ids 4321-4370) have metadata but no native or text file.
They were in flight when extraction was paused, and the resume did not redo them. They are in the DAT
without a TEXTPATH. This is a Verdiq bug in pause/resume and will be fixed.

## Files

- `LOADFILE\farmer-d_000.dat`: Concordance DAT (separator ASCII 20, qualifier þ, newline ®), 11,952 rows, 42 fields
- `LOADFILE\TEXT\`: 11,816 extracted text files
- `farmer-exceptions.csv`: all 2,017 exceptions
- `farmer-unique-records.csv`: the 11,952 unique documents (hashes, dedup hash, email fields, paths, duplicates suppressed per document)
- `farmer-duplicate-records.csv`: the 19,809 suppressed duplicates, each with the control number of the unique document it duplicates
- `PRODUCTION\VOL001`: production "Farmer PST - Suman review", 11,952 documents, 28,989 pages,
  Bates FARMER0000001 - FARMER0028989, one PDF + one text file per document, `DATA\production.dat`, `manifest.json`.
  Slip sheets instead of a rendition: the 50 documents of the pause issue, 30 old-format .xls and 2 PowerPoint 95 .ppt.
