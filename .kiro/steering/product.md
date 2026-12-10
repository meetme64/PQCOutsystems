# Product: PQCReady

## What it is

PQCReady is an OutSystems Developer Cloud (ODC) web application that lets an organization track
which of its systems have been reviewed for Post-Quantum Cryptography (PQC) readiness. Employees
submit a system for review (a "scan"), IT staff work that scan through a status workflow, and IT
Managers get portfolio-level reporting on open work and turnaround time.

## Compliance baseline

The acceptable bar comes from the CyberSecurity Malaysia *Post-Quantum Cryptography Migration
Framework* (CD-4-RPT-2724-PQCMigration-V1): a system counts as quantum-safe only if it uses one of
the NIST-selected algorithm families — CRYSTALS-Kyber (FIPS 203), CRYSTALS-Dilithium (FIPS 204),
SPHINCS+ (FIPS 205), FALCON, or CRYSTALS-Kyber as a KEM. Anything resting only on RSA, ECC/ECDSA,
classic Diffie-Hellman, or symmetric algorithms alone (AES-256, TLS 1.2) is **Not Assessed** —
pre-quantum and needing migration. Symmetric crypto is weakened by Grover's algorithm but not
broken; RSA/ECC are broken outright by Shor's algorithm, so only the four NIST families clear the
bar in this app.

## Who uses it

| Role | What they do |
|---|---|
| Employee | Submits scans; tracks their own and others' open scans. |
| IT Agent | Works scans day to day — triages submissions, changes status, comments. |
| IT Manager | Same as IT Agent, plus the Dashboard (portfolio-level reporting). |

Every business screen is open to all three roles — PQCReady does not restrict by role beyond
"is one of these three." No screen is Anonymous or Public. The template's own built-in auth
screens (Login, Change Password, etc.) carry the template's infrastructure role, which is not one
of these three and is not used for access control on any business screen.

## Core workflow

1. **Submit a scan** — an employee names a system (Subject, Description, Category) and gives a
   scan source: either a Git repository path (recorded as metadata for a human or future
   automated reviewer — this app does not clone or statically scan code) or an uploaded document.
   A plain-text-compatible document is automatically read for cryptography indicators; other
   formats are stored for manual review.
2. **AI-assisted detection** — for a text-readable upload, the app sends the extracted text to the
   tenant's AI model connection with a prompt restricted to the app's own controlled vocabulary
   (the static-entity labels for encryption, signing, key exchange, etc.). Any NIST-selected
   algorithm found sets the scan's result to Assessed; anything else leaves it Not Assessed. A
   failed or inconclusive analysis never blocks the submission.
3. **Triage and work the queue** — the Scan Queue shows every open (not Completed/Closed) scan,
   newest first, searchable by subject and filterable by status. Opening a scan shows its full
   profile, its comment thread, and a status control. Moving a scan to Completed stamps a
   completion date.
3. **Report** — the Dashboard (built on request) gives IT Managers an open-scan count, a
   scans-by-category breakdown, and the average time from submission to completion.

## Known, deliberate limitations

These are accepted trade-offs, not bugs — see `pqc-ready.md` steering for the full list and don't
"fix" them without asking first:

- Git repository scanning is metadata capture only, not automated code analysis.
- Document analysis only covers plain-text-compatible formats (`.txt .md .csv .json .xml .yaml
  .yml .log .html`); binary formats (PDF, DOCX) are stored, not analyzed.
- Text extraction is single-byte, so non-Latin-script documents may not extract cleanly.
- Sample-data seeding doesn't log its own inserted/skipped lines; verify seeding by checking the
  Scan Queue or entity data directly.
- `SystemID` and the generated `ScanNumber` are kept identical by design, a simplification from a
  spec that implied they were two different concepts.

## Out of scope unless explicitly requested

- Automated git-repository cloning or static code scanning.
- Document-to-text conversion for binary formats.
- Any screen, role, or workflow beyond the three fixed roles and the scan lifecycle described
  above.
