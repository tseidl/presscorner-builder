# Changelog

## 0.2.0 — 2026-12

Found during the December 2026 dataset refresh; each fix is covered by a test.

**Fixed**

- **Commissioner and policy-area filters did not work in 0.1.x.** The API accepts only
  internal numeric keys, so names and codes failed with HTTP 400 and the build stopped
  with an error (no incorrect data was written). They now accept names, codes, or keys;
  `presscorner lookup commissioners` and `presscorner lookup policies` list valid values.
- **Revised documents were never refreshed.** The Commission re-dates documents it revises
  (notably factsheets). Such rows kept their old date and text, and `audit` misreported
  the gap as "phantom" server counts. Re-dated documents are now re-fetched and replaced.
- **`update` missed documents published well after their date.** It looked back only 3 days
  before the cut-off, but many documents appear days or weeks after their date (speeches:
  median about 12 days). It now looks back 30 days. The December 2026 audit recovered
  7 documents missed this way.
- Several corpora in one output folder shared their pending-work files; each dataset now
  has its own.
- `audit` aborted on a single failed request after up to ten minutes of counting; failed
  windows are now reported and the run exits with code 2.
- Temporary server responses (HTTP 408/429) and dropped connections are now retried.
- `audit --granularity year --fix` re-fetched whole years at once; it now repairs month by month.
- `download --force` left stale pending-work files behind.
- Fixed references were uppercased entirely, breaking legacy references such as `AGENDA/08/a30`.
- Minor: atomic exports, no confirmation prompt on `update --full --dry-run`, missing
  document types (`COUNTRY`, `ETW`, `TRANS`) no longer trigger a warning.

**Added**

- The new document type `JP` (Joint press release, introduced October 2026) is part of the
  active types and gets its own `export --by-type` file.

**Changed**

- Filters in a build config now combine as expected: several values in one field are
  alternatives, different fields must all match. In 0.1.x different fields were combined
  as alternatives (e.g. a keyword *or* a commissioner).
- `build` refuses to resume a corpus whose data settings changed since it was built
  (use `--fresh` or a new `dataset_name`); `update` and `audit` refuse corpora built from a
  config, which they would otherwise fill with out-of-scope documents.

## 0.1.x — 2026-07

Initial releases.
