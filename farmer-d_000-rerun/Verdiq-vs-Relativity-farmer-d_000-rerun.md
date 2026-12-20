# Verdiq vs Relativity: zl_farmer-d_000.pst, re-run after the reconciliation (20 Dec 2026)

This re-run follows Suman's reconciliation of the first Verdiq run (`farmer-duplicate-records.csv`, 15–17 Dec) against
Relativity's duplicate list. That reconciliation found 1,075 items Relativity suppresses as duplicates and Verdiq kept,
in three groups. Two of them are fixed in this run; the third (items nested inside attachments) is planned separately.

## Result

| Measure | Relativity | Verdiq first run | Verdiq re-run | Re-run vs Relativity |
|---|---:|---:|---:|---:|
| Total items | 32,092 | 31,761 | 31,761 | −331 |
| Duplicates suppressed | 20,884 | 19,809 | **20,699** | −185 |
| Unique documents | 11,208 | 11,952 | **11,062** | −146 |

The whole remaining difference is the 331 nested items Verdiq does not yet extract (Relativity level 3: 187 duplicates
and 144 unique / primary). Adding them back puts Verdiq within 2 items of Relativity on both measures
(20,699 + 187 = 20,886 duplicates; 11,062 + 144 = 11,206 unique).

## What changed, per gap in the reconciliation

| Gap (reconciliation) | Items | Cause in Verdiq | Fix | Re-run |
|---|---:|---|---|---|
| Mar–Apr 2001 emails kept twice | 193 (+84 net attachments) | Both copies carry the same Message-ID, subject, sent time, recipients, body and attachments. In one copy the source EML had only a display name as sender (`From: Ricky Archer`) while the other had the address (`RickyA@calpine.com`); the Verdiq family hash included the sender address, so the copies differed. | Email family hash **V5**: the sender is compared by display name (the address only when there is no name). The stored From field still holds the address. | 1,188 Mar–Apr 2001 top-level emails suppressed (first run 995): **+193**, all closed |
| Undated Calendar / Drafts / Notes items | 611 | Items with no sent, start or due date were also matched on their Internet Message-ID, which the EDRM/ZL conversion makes unique per item, so no copy ever matched. This was deliberate: content-only matching can merge distinct recurring meetings with identical text. | New processing-profile option **Deduplicate undated items by content** (off by default). This run had it on. | 613 undated top-level items suppressed (first run 0) |
| Nested items inside attachments | 187 duplicates (331 items) | Objects embedded in Office attachments (bitmaps, Visio drawings, Word pictures, metafiles, embedded Word/Excel/PowerPoint files) are not extracted. | Planned separately | Unchanged |

## Other improvements visible in this run

- **Legacy Office files**: the 76 `.doc` / `.xls` files reported as corrupt in the first run are now extracted through a
  LibreOffice conversion (69 documents; the rest were duplicates); 0 corrupt-file exceptions.
- **Every document has its native file stored**; 11,054 of 11,062 documents have extracted text.
- **Exceptions**: 714 (first run 2,017; most of the drop is placeholder-date notices on items that are now duplicates).

| Exception category | Count |
|---|---:|
| PlaceholderDate (Info: sentinel dates such as 30 Nov 0002 / 1980-01-01 not used as the sort date) | 543 |
| ExtensionMismatch | 153 |
| EmbeddedSkipped (profile: skip MS Office embedded objects) | 13 |
| ConversionFailed (viewer rendition only: `Org Chart 001108.ppt`, dual PowerPoint 95/97 format) | 2 |
| OcrFailed / EncodingDetected / VirusScanPartial | 1 each |

## Processing settings

Same as the first run (UTC, Global deduplication, propagate deduplication data, OCR on, Office embedded images and
objects skipped, REL numbering), plus *Deduplicate undated items by content* on. Processed in a fresh workspace, so
nothing was deduplicated against the first run.

## Files

| File | Rows | Content |
|---|---:|---|
| `farmer-unique-records.csv` | 11,062 | Every document kept (control number, family, hashes, dedup hash and basis, email fields, path, duplicates suppressed) |
| `farmer-duplicate-records.csv` | 20,699 | Every suppressed item with the control number of the document it duplicates (`dedup_hash_basis` = `EMAIL_FAMILY_V5` for top-level items) |
| `farmer-exceptions.csv` | 714 | Every processing exception |

The load file (DAT + text) and the production from the first run were not regenerated; they can be on request.
