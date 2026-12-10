# Structure: PQCReady

This workspace holds no hand-written application source: PQCReady's "source" is the ODC model
itself, reached only through Mentor and the OutSystems MCP server. This doc maps two things —
the local repo layout, and the app's own internal organization inside ODC.

## Local repo layout

```
PQCOutsystems/
├── .git/
├── .kiro/
│   ├── specs/
│   │   └── pqc-ready/
│   │       ├── requirements.md   # User stories + acceptance criteria, by requirement number
│   │       ├── design.md         # Data model, screens, revision history, known limitations
│   │       └── tasks.md          # Build task breakdown
│   └── steering/
│       ├── pqc-ready.md          # Working agreement, identifiers, guardrails (read before any Mentor turn)
│       ├── product.md            # What the app is, who uses it, the core workflow
│       ├── tech.md               # Platform, AI integration, data model implementation, dependencies
│       └── structure.md          # This file
└── pqcready-architecture.html    # Generated app-architecture graph (outsystems-app-architecture skill)
```

- `requirements.md` and `design.md` are the authoritative record of *what* was built and *why*;
  `pqc-ready.md` is the authoritative record of *how* to work on this app (identifiers, turn
  discipline, publish confirmation). Don't duplicate content across them — update the one that
  owns that fact.
- `pqcready-architecture.html` is a point-in-time snapshot (as of its "deployed" timestamp inside
  the file); regenerate it via the `outsystems-app-architecture` skill rather than hand-editing it.

## App structure inside ODC

### UI flows and screens

```
PQCReady (Web Application)
├── Common flow                       (template-provided, left untouched)
│   ├── Login
│   ├── ChangePassword
│   ├── UserProfile
│   ├── InvalidPermissions
│   ├── RecoverPasswordRequest
│   └── RecoverPasswordReset
└── MainFlow                          (this app's business screens)
    ├── ScanQueue      — default/start screen; lists open scans
    ├── SubmitScan     — new-scan form + scan-source choice
    ├── ScanDetails    — full scan profile, comments, status control
    └── Dashboard      — open-scan count, category chart, avg. turnaround
```

A shared `Menu` navigation block links ScanQueue, SubmitScan, and Dashboard from every business
screen. `Common` screens are platform scaffolding — never add the three business roles to them,
and never treat them as a model for new screens.

### Data layer

```
System (entity)                 — the "scan" record
 ├─ CriticalityId          → Criticality (static)
 ├─ ExposureId             → Exposure (static)
 ├─ EncryptionAlgorithmId  → EncryptionAlgorithm (static)
 ├─ DigitalSignAlgorithmId → DigitalSignAlgorithm (static)
 ├─ KeyExchangeMethodId    → KeyExchangeMethod (static)
 ├─ CertificateDetailId    → CertificateDetail (static)
 ├─ CryptoLibraryId        → CryptoLibrary (static)
 ├─ ComplianceRequirementId→ ComplianceRequirement (static)
 ├─ PQCScanResultId        → PQCScanResult (static)
 ├─ StatusId               → ScanStatus (static)
 ├─ CategoryId             → ScanCategory (static)
 ├─ ScanSourceTypeId       → ScanSourceType (static)
 ├─ CreatedById            → User (built-in)
 └─ Comment (1:N, cascade delete)
     └─ AuthorId → User (built-in)

Structures (non-persisted, action-shaped data only):
 ├─ PQCAnalysisFindings   — AI's structured output from AnalyzeDocumentForPQC
 ├─ DocTextRow            — extracted document text (30,000-char bound)
 ├─ SystemSeed            — bootstrap shape for System rows
 └─ CommentSeed           — bootstrap shape for Comment rows
```

### Server/client actions (by area)

```
Scan lifecycle:        ScanSubmit, ScanChangeStatus, ScanAddComment
AI-assisted detection:  AnalyzeDocumentForPQC
Bootstrap:              BootstrapTimer → BootstrapData → BootstrapSystem / BootstrapComment
Built-in identity:      DoLogin, DoLogout, UpdateUser, SendResetPasswordEmail,
                        SendChangeEmail (template-provided, left untouched)
```

### Roles

```
PQCReady         — template's own infrastructure role (auth screens only; never reassigned)
Employee         — business role
ITAgent          — business role
ITManager        — business role
```

Every business screen under `MainFlow` carries exactly `Employee`, `ITAgent`, `ITManager` — never
more, never fewer, never `PQCReady`, never Anonymous/Public.

## How to navigate when making a change

1. Read `pqc-ready.md` first — it has the identifiers and the turn/publish discipline.
2. Check `requirements.md` for the acceptance criteria the change must satisfy, and `design.md`
   for how the existing model already implements related behavior, before prompting Mentor.
3. After a build, update `design.md`'s revision history table with the new revision and what
   changed — that table is the only place the per-publish history lives.
4. If the change affects what's described here (a new flow, a new entity, a new role), update
   this file in the same turn as the steering/spec update, not as a separate later pass.
