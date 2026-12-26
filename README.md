# fileshare

## zl_farmer-d_000.pst: nested items inside attachments, gap 3 (26 Dec 2026)

Folder [`farmer-d_000-gap3`](farmer-d_000-gap3):

- [Verdiq-vs-Relativity-farmer-d_000-gap3.md](farmer-d_000-gap3/Verdiq-vs-Relativity-farmer-d_000-gap3.md): the report (gap went from -331 items to +21)
- `farmer-nested-objects.csv`: the 153 embedded objects now extracted from legacy Office attachments, with their parents and the number of duplicate copies

## zl_farmer-d_000.pst: Verdiq re-run after the reconciliation (20 Dec 2026)

Folder [`farmer-d_000-rerun`](farmer-d_000-rerun):

- [Verdiq-vs-Relativity-farmer-d_000-rerun.md](farmer-d_000-rerun/Verdiq-vs-Relativity-farmer-d_000-rerun.md): the comparison report (what changed per gap)
- `farmer-unique-records.csv`: the 11,062 unique documents
- `farmer-duplicate-records.csv`: the 20,699 suppressed duplicates, each linked to the unique document it duplicates
- `farmer-exceptions.csv`: all 714 processing exceptions

## zl_farmer-d_000.pst: first Verdiq run vs Relativity (17 Dec 2026)

Folder [`farmer-d_000`](farmer-d_000):

- [Verdiq-vs-Relativity-farmer-d_000.md](farmer-d_000/Verdiq-vs-Relativity-farmer-d_000.md): the comparison report
- `farmer-unique-records.csv`: the 11,952 unique documents
- `farmer-duplicate-records.csv`: the 19,809 suppressed duplicates, each linked to the unique document it duplicates
- `farmer-exceptions.csv`: all 2,017 processing exceptions

### Full package (2.5 GB)

The full package (report, CSVs, DAT load file + extracted text, PDF production) is attached to the
[release `farmer-d_000-2026-12-17`](https://github.com/hitendra1851/fileshare/releases/tag/farmer-d_000-2026-12-17)
in three parts, because GitHub limits the size of a single file:

1. Download `suman-farmer-results.zip.part1`, `.part2`, `.part3` and `join.cmd` into the same folder.
2. Double-click `join.cmd` (Windows). It rebuilds `suman-farmer-results.zip` and prints its SHA-256.
   On macOS/Linux: `cat suman-farmer-results.zip.part1 suman-farmer-results.zip.part2 suman-farmer-results.zip.part3 > suman-farmer-results.zip`
3. Check the SHA-256 against `SHA256.txt`:
   `1BE68A7E888513D99F6A93CCD30F2608613CDBE7317813CE0A3954E8816ACFF3`
4. Unzip.

Contents of the zip (`suman-farmer-results\`):

| Path | Contents |
|---|---|
| `Verdiq-vs-Relativity-farmer-d_000.md` | comparison report |
| `farmer-*.csv` | unique records, duplicate records, exceptions |
| `LOADFILE\farmer-d_000.dat` | Concordance DAT (separator ASCII 20, qualifier þ, newline ®), 11,952 rows, 42 fields, TEXTPATH |
| `LOADFILE\TEXT\` | 11,816 extracted text files |
| `PRODUCTION\VOL001\` | PDF production: 11,952 documents, 28,989 pages, Bates FARMER0000001 - FARMER0028989, PDF + text per document, `DATA\production.dat` |
