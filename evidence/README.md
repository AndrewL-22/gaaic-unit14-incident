# Evidence Directory

This directory is reserved for original exercise evidence and exported assessment reports.

## Current inventory

No cloud snapshots, memory captures, container exports, provider logs, ShipShield verdict, or CTOScore assessment PDFs were available when this repository record was assembled.

The following files are therefore not present:
- evidence/SHA256SUMS — no original evidence files were collected to hash.
- evidence/shipshield-verdict.pdf — no verified scan export.
- evidence/ctoscore-before-after.pdf — no before/after assessment export.

## Integrity procedure

When evidence is actually collected, preserve originals read-only, document custody, then generate and verify a SHA-256 manifest:

~~~bash
find evidence -maxdepth 1 -type f ! -name 'SHA256SUMS' -print0 | sort -z | xargs -0 -r sha256sum > evidence/SHA256SUMS
sha256sum -c evidence/SHA256SUMS
~~~

Do not create a manifest for this README and label it forensic evidence. The manifest must cover actual collected artifacts and be retained with the collection record.
