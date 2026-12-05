# Implementation Plan: PQCReady

Each task was executed as one Mentor turn in a single session per phase, confirmed with the user
before every publish. Checked items are built and published on the Development environment as
of revision 8.

- [x] 1. Create the app shell
  - Create a new Web Application `PQCReady` from the standard template, in portfolio `Portfolio`.
  - _Requirements: process requirement 3_

- [x] 2. Build the data model, roles, and sample data (published as revision 1)
  - [x] 2.1 Create the `System` and `Comment` entities with cascade delete from System to Comment
    - _Requirements: 1.1, 1.2, 1.3, 1.4_
  - [x] 2.2 Create the static reference entities (ScanStatus, ScanCategory, Criticality, Exposure,
        EncryptionAlgorithm, DigitalSignAlgorithm, KeyExchangeMethod, CertificateDetail,
        CryptoLibrary, ComplianceRequirement, PQCScanResult) and wire System's foreign keys to them
    - _Requirements: 1.2a, 1.5_
  - [x] 2.3 Create the Employee, IT Agent, and IT Manager roles (and leave the template's own role
        untouched on the auth screens)
    - _Requirements: Roles section_
  - [x] 2.4 Build the sample-data bootstrap (BootstrapSystem, BootstrapComment, BootstrapData,
        BootstrapTimer) and verify it runs on publish
    - _Requirements: 1.6_
  - [x] 2.5 Publish and confirm the bootstrap ran (log check; limited by a LogMessage reference
        issue — see design.md known limitations)

- [x] 3. Build Scan Queue (published as revision 2)
  - Build the open-scans list with search, status filter, Status as a Tag, and set it as the
    app's default screen
  - _Requirements: 2.1–2.8_

- [x] 4. Build Scan Details (published as revision 3)
  - [x] 4.1 Field display with Status as a Tag
    - _Requirements: 3.1_
  - [x] 4.2 Chronological comment list with author/date, and an add-comment form
    - _Requirements: 3.2, 3.3_
  - [x] 4.3 Status-change control that sets CompletedDate when moving to Completed
    - _Requirements: 3.4, 3.5_
  - [x] 4.4 Wire Scan Queue rows to open this screen
    - _Requirements: 2.7_

- [x] 5. Build Submit Scan and the app menu (published as revision 4)
  - [x] 5.1 Required Subject/Description/Category form with ScanNumber/SubmittedDate/
        CreatedById/Status=New on save, then navigate to Scan Details
    - _Requirements: 4.1, 4.2, 4.3_
  - [x] 5.2 App menu (Scan Queue, Submit Scan) visible on all business screens
    - _Requirements: 4.7_

- [x] 6. Build the Dashboard (published as revision 5, built on request)
  - Open-scans counter, scans-by-category chart, average-scanning-time counter; add a Dashboard
    menu entry
  - _Requirements: 6.1–6.5_

- [x] 7. Amend Submit Scan with a Scan Source choice and AI-assisted PQC detection (published as
      revision 6)
  - [x] 7.1 Add ScanSourceType static entity and the System fields (ScanSourceTypeId,
        GitRepositoryPath, UploadedDocumentName, UploadedDocumentContent)
    - _Requirements: 4.4_
  - [x] 7.2 Add the PQC-safe algorithm records (CRYSTALS-Kyber, CRYSTALS-Dilithium, SPHINCS+,
        FALCON, CRYSTALS-Kyber (KEM)) to the existing static entities so detection has something
        to match against
    - _Requirements: 5.1_
  - [x] 7.3 Add the Git Repository / Document Upload radio choice and conditional inputs to
        Submit Scan
    - _Requirements: 4.4, 4.5, 4.6_
  - [x] 7.4 Extend ScanSubmit to persist the chosen source, and call AnalyzeDocumentForPQC for
        text-compatible document uploads
    - _Requirements: 4.5, 4.6, 5.1, 5.2, 5.3, 5.4_
  - [x] 7.5 Show the scan's source read-only on Scan Details
    - _Requirements: design.md screens table_

- [x] 8. Dashboard chart iteration (published as revisions 7 and 8)
  - [x] 8.1 Change the scans-by-category chart from donut to bar, with legend and data-value
        labels
  - [x] 8.2 Revert the chart back to donut, keeping the legend and data-value labels
  - _Requirements: 6.2 (presentation-only; no acceptance criteria changed)_

## Not built (deferred / explicitly out of scope)

- [ ] 9. Automated git-repository cloning and static code scanning for cryptographic module
      detection. Needs a custom External Library (e.g. a C# service that can run `git` and parse
      source files) — a separate build effort from a Mentor screen turn. Currently
      `GitRepositoryPath` is metadata only.
- [ ] 10. Document-to-text extraction for binary formats (PDF, DOCX, etc.). Needs a document
      conversion library not currently installed on this platform; currently those uploads are
      stored but not analysed.
- [ ] 11. A fix for the sample-data bootstrap's missing "inserted/skipped" log lines (blocked on
      a broken system-library `LogMessage` reference at build time; retry if the library
      reference is later restored).
