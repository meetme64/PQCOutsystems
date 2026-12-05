# Design: PQCReady

## Platform and identifiers

- **Platform:** OutSystems Developer Cloud (ODC), built via the Mentor agentic builder (no
  Service Studio / O11 involvement).
- **Tenant:** `personal-pyocvwmt.outsystems.dev`
- **App:** `PQCReady` — Web Application, asset key `ce280fa2-144b-43ca-a206-92d23ea4e677`
- **Portfolio:** `Portfolio` (key `4f5f3680-ebd8-4bea-800a-d8450eff2994`, the tenant's main
  portfolio)
- **Development environment:** key `53cc5cc6-d078-426e-910d-061fcca003bb`,
  `personal-pyocvwmt-dev.outsystems.app`
- **Runtime URL:** `https://personal-pyocvwmt-dev.outsystems.app/PQCReady`
- **AI model connection used:** `TrialClaudeHaiku4_5` (existing tenant asset, used for document
  analysis only — not for any other feature)

## Data model

### `System` entity (the "scan")

| Attribute | Type | Notes |
|---|---|---|
| SystemID | Text | Unique. Also carries the generated ScanNumber value (kept in sync). |
| Subject | Text | Required. Short title shown in Scan Queue. |
| Description | Text | Long-form description. |
| BusinessOwner | Text | |
| Vendor | Text | |
| CriticalityId | Identifier → Criticality | |
| ExposureId | Identifier → Exposure | |
| EncryptionAlgorithmId | Identifier → EncryptionAlgorithm | |
| DigitalSignAlgorithmId | Identifier → DigitalSignAlgorithm | |
| KeyExchangeMethodId | Identifier → KeyExchangeMethod | |
| CertificateDetailId | Identifier → CertificateDetail | |
| CryptoLibraryId | Identifier → CryptoLibrary | |
| ComplianceRequirementId | Identifier → ComplianceRequirement | |
| PQCScanResultId | Identifier → PQCScanResult | Drives the Assessed/Not Assessed read. |
| ScanNumber | Text | Unique, auto-generated on submit (format `SCN-YYYYMMDD-#####`). |
| SubmittedDate | DateTime | Set on submit. |
| CompletedDate | DateTime | Set only when Status transitions to Completed. |
| ScannedDate | DateTime | Reserved for a future automated-scan timestamp. |
| CreatedById | Identifier → User (built-in) | |
| StatusId | Identifier → ScanStatus | |
| CategoryId | Identifier → ScanCategory | |
| ScanSourceTypeId | Identifier → ScanSourceType | Added for the Submit Scan source amendment. |
| GitRepositoryPath | Text | Populated only when source = Git Repository. Metadata only. |
| UploadedDocumentName | Text | Populated only when source = Document Upload. |
| UploadedDocumentContent | Binary Data | The uploaded file's bytes. |

Delete behaviour: deleting a `System` record cascades to delete its `Comment` records.

### `Comment` entity

| Attribute | Type | Notes |
|---|---|---|
| CommentText | Text | |
| CreatedDate | DateTime | |
| AuthorId | Identifier → User (built-in) | |
| ScanId | Identifier → System | Cascade delete from System. |

### Static entities

| Entity | Records |
|---|---|
| ScanStatus | New, Assigned, In Progress, Completed, Closed |
| ScanCategory | Hardware, Software, Network, Account Access, Other |
| Criticality | Critical, High, Medium, Low |
| Exposure | Public, Internal, Partner |
| EncryptionAlgorithm | AES-256, TLS1.2, RSA-2048, **CRYSTALS-Kyber** |
| DigitalSignAlgorithm | RSA-2048, ECDSA P-256, **CRYSTALS-Dilithium, SPHINCS+, FALCON** |
| KeyExchangeMethod | RSA, ECDHE P-256, **CRYSTALS-Kyber (KEM)** |
| CertificateDetail | Issuer, Expiry, Key Size |
| CryptoLibrary | OpenSSL, BouncyCastle |
| ComplianceRequirement | PCI DSS, ISO 27001, PDPA |
| PQCScanResult | Assessed, Not Assessed |
| ScanSourceType | Git Repository, Document Upload |

The bold records are the NIST-selected quantum-safe algorithms (FIPS 203/204/205, plus FALCON)
added specifically so the AI detection step (see below) has something to match against; without
them, no scan could ever be found "Assessed".

### Sample data bootstrap

`BootstrapSystem` and `BootstrapComment` each insert only when their entity is empty (checked at
runtime, not at design time), so a later publish does not duplicate data. Both are called from
`BootstrapData`, which is called by a Timer, `BootstrapTimer`, that runs on publish. 5 `System`
rows (one per category, differing status) and 7 `Comment` rows (1–2 per system) are created this
way. Known limitation: the bootstrap actions do not write their own log lines (an attempt to wire
the platform `LogMessage` action failed on a broken system-library reference); the only
verifiable evidence that bootstrap ran is the Timer's own "executed successfully" log line, or
visually inspecting the Scan Queue / entity data after publish.

## Screens

| Screen | Purpose | Roles |
|---|---|---|
| **Scan Queue** (`ScanQueue`) | App's default/start screen. Lists open scans (not Completed/Closed), newest first; columns ScanNumber/Subject/Category/Status/SubmittedDate; Status as an OutSystems UI Tag; search on Subject; filter by Status; each row opens Scan Details. | Employee, IT Agent, IT Manager |
| **Scan Details** (`ScanDetails`) | Shows all scan fields (Status as a Tag), comments oldest-first with author/date, an add-comment form, a Status dropdown (sets CompletedDate when moved to Completed), and (after the Submit Scan amendment) a read-only Scan Source / Source details block. | Employee, IT Agent, IT Manager |
| **Submit Scan** (`SubmitScan`) | Form: Subject/Description/Category (required) plus a Scan Source choice (Git Repository path, or Document Upload). On save: generates ScanNumber, sets SubmittedDate/CreatedById/StatusId=New, stores the chosen source, triggers AI detection for text document uploads, then opens Scan Details. | Employee, IT Agent, IT Manager |
| **Dashboard** (`Dashboard`) | Open-scans counter; scans-by-category chart (donut, OutSystems Charts, with legend and data-value labels); average-scanning-time counter (days, SubmittedDate→CompletedDate, over scans with CompletedDate). | Employee, IT Agent, IT Manager |

A shared `Menu` block (OutSystems UI navigation) on all four screens links to Scan Queue, Submit
Scan, and Dashboard.

The template's own `PQCReady` role and its auth screens (Login, ChangePassword, UserProfile,
InvalidPermissions, RecoverPasswordRequest/Reset) were left untouched by every build turn; they
are platform scaffolding, not part of this app's business screens, and were never given the
Employee/IT Agent/IT Manager roles.

## Submit Scan source & AI detection design

```
SubmitScan screen
 ├─ Subject, Description, Category (required, unchanged)
 └─ Scan Source (radio, default = Git Repository)
      ├─ Git Repository  → GitRepositoryPath (required text)
      │                     "recorded for manual or future automated review, not scanned
      │                      automatically"
      └─ Document Upload → file upload (required)
                            "plain-text formats are analysed automatically; other formats
                             are stored for manual review"

ScanSubmit (server action, extended)
 ├─ existing: ScanNumber, SubmittedDate, CreatedById, StatusId = New
 ├─ ScanSourceTypeId = selection
 ├─ if Git Repository: save GitRepositoryPath only
 └─ if Document Upload:
      ├─ save UploadedDocumentName / UploadedDocumentContent
      ├─ create the System record
      └─ call AnalyzeDocumentForPQC (only for recognised text-like extensions:
          .txt .md .csv .json .xml .yaml .yml .log .html)
           ├─ read first 30,000 characters (single-byte; non-Latin text may not extract
           │   cleanly — known limitation)
           ├─ send to TrialClaudeHaiku4_5 with a prompt restricted to the exact existing
           │   static-entity labels (incl. the PQC-safe additions)
           ├─ map each returned label onto the matching *Id field (unmatched fields
           │   untouched)
           └─ PQCScanResult = Assessed if any of {CRYSTALS-Kyber, CRYSTALS-Dilithium,
              SPHINCS+, FALCON, CRYSTALS-Kyber (KEM)} was found, else Not Assessed
      Any failure path (non-text format, empty extraction, AI error/timeout, unparsable
      reply) leaves PQCScanResult = Not Assessed and does not block the save or surface an
      error to the user.
 └─ navigate to ScanDetails for the new record (unchanged)
```

**Explicit non-goal:** this app does not clone or statically analyse a git repository's source
code. `GitRepositoryPath` is metadata captured for a human reviewer, or for a possible future
integration (e.g. a custom External Library that can run git + a code scanner) — not something
Mentor can build into a web screen in a single turn. Binary document formats (PDF, DOCX, etc.)
are stored but not analysed, since the platform has no general-purpose document-to-text library
installed.

## Compliance baseline mapping (CyberSecurity Malaysia framework)

| Found in document | PQCScanResult |
|---|---|
| CRYSTALS-Kyber (NIST FIPS 203), CRYSTALS-Dilithium (FIPS 204), SPHINCS+ (FIPS 205), FALCON, or CRYSTALS-Kyber (KEM) | **Assessed** (quantum-safe) |
| Only RSA, RSA-2048, ECC/ECDSA P-256, AES-256, TLS 1.2, or nothing recognisable | **Not Assessed** (pre-quantum / needs migration) |

This mirrors the framework's own position: symmetric algorithms like AES-256 are weakened but
not quantum-broken (Grover's algorithm), while RSA/ECC are broken outright by Shor's algorithm;
only the four NIST-selected families are treated as the quantum-safe bar in this app.

## Revision history (Development stage)

| Rev | Content |
|---|---|
| 1 | Data model: System, Comment, 12 static entities (original set), 3 roles, sample-data bootstrap |
| 2 | Scan Queue screen, set as default/start screen |
| 3 | Scan Details screen: fields, comments, add-comment form, status change with CompletedDate logic; Scan Queue rows wired to open it |
| 4 | Submit Scan screen + app menu (Scan Queue, Submit Scan) |
| 5 | Dashboard screen (open-scans counter, scans-by-category donut, average-scanning-time counter); menu gains a Dashboard entry |
| 6 | Submit Scan amendment: Scan Source choice (Git Repository path metadata, or Document Upload with AI-assisted PQC detection); ScanSourceType static entity; 4 new System fields; PQC-safe static-entity records added; Scan Details shows the scan's source |
| 7 | Dashboard: Scans-by-category chart changed donut → bar (with legend/labels) |
| 8 | Dashboard: Scans-by-category chart reverted bar → donut (with legend/labels) |

## Known limitations (carried forward, not hidden)

1. Bootstrap sample-data actions do not emit their own "inserted/skipped" log lines (platform
   `LogMessage` reference issue); only the Timer's own log line is visible.
2. Git Repository scanning is metadata capture only — no automated code scanning exists.
3. Document analysis only runs for plain-text-compatible file extensions; binary formats are
   stored, not analysed.
4. Document text extraction reads single-byte characters; non-Latin-script documents may not
   extract cleanly.
5. `SystemID` and `ScanNumber` are kept in sync by design (both carry the generated scan number),
   which is a simplification from the original spec's implication that `SystemID` identifies the
   *system being scanned* rather than the *scan itself* — flagged to the user at build time and
   accepted as-is.
