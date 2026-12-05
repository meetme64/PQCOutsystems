# Requirements: PQCReady

## Overview

PQCReady is an OutSystems Developer Cloud (ODC) web application that lets employees submit
their systems for review against Post-Quantum Cryptography (PQC) readiness, track those
reviews ("scans") through a workflow, and see portfolio-level reporting. The acceptable baseline
for PQC compliance is the CyberSecurity Malaysia *Post-Quantum Cryptography Migration
Framework* (CD-4-RPT-2724-PQCMigration-V1): a system is compliant only if it uses a NIST-selected
quantum-safe algorithm (CRYSTALS-Kyber, CRYSTALS-Dilithium, SPHINCS+, or FALCON); systems
built only on RSA, ECC/ECDSA, classic Diffie-Hellman, or symmetric algorithms alone (e.g. AES-256,
TLS 1.2) are not yet compliant and need migration.

## Roles

| Role | Description |
|---|---|
| Employee | Submits scans and tracks their own and others' open scans. |
| IT Agent | Works scans: changes status, comments, triages submissions. |
| IT Manager | Same access as IT Agent, plus the reporting dashboard. |

Every application screen is restricted to exactly these three roles. No screen is Anonymous or
Public. (The app's built-in template auth screens — Login, ChangePassword, UserProfile,
InvalidPermissions, RecoverPasswordRequest/Reset — keep the template's own infrastructure
role; that role is not an end-user role and does not appear on any business screen.)

## Requirement 1: Data model for scans and reference data

**User story:** As the app, I need a data model that captures a system under review, its
cryptographic profile, its workflow status, and the people/comments around it.

**Acceptance criteria:**
1. WHEN a scan is created THEN the system SHALL assign a unique `ScanNumber` and a unique
   `SystemID`.
2. WHEN a scan is created THEN the system SHALL support recording: Subject, Description,
   BusinessOwner, Vendor, Criticality, Exposure, EncryptionAlgorithm, DigitalSignAlgorithm,
   KeyExchangeMethod, CertificateDetail, CryptoLibrary, ComplianceRequirement, ScannedDate,
   PQCScanResult, SubmittedDate, CompletedDate, the submitting user, its Status, and its Category.
2a. Criticality, Exposure, EncryptionAlgorithm, DigitalSignAlgorithm, KeyExchangeMethod,
    CertificateDetail, CryptoLibrary, ComplianceRequirement, and PQCScanResult SHALL each be
    a controlled list (static entity), not free text, so every scan's values are one of a fixed,
    reportable set.
3. WHEN a scan is deleted THEN the system SHALL delete its comments (cascade).
4. A comment SHALL record its text, author, creation date, and the scan it belongs to.
5. Static reference lists SHALL be:
   - ScanStatus: New, Assigned, In Progress, Completed, Closed.
   - ScanCategory: Hardware, Software, Network, Account Access, Other.
   - Criticality: Critical, High, Medium, Low.
   - Exposure: Public, Internal, Partner.
   - EncryptionAlgorithm: AES-256, TLS1.2, RSA-2048, CRYSTALS-Kyber.
   - DigitalSignAlgorithm: RSA-2048, ECDSA P-256, CRYSTALS-Dilithium, SPHINCS+, FALCON.
   - KeyExchangeMethod: RSA, ECDHE P-256, CRYSTALS-Kyber (KEM).
   - CertificateDetail: Issuer, Expiry, Key Size.
   - CryptoLibrary: OpenSSL, BouncyCastle.
   - ComplianceRequirement: PCI DSS, ISO 27001, PDPA.
   - PQCScanResult: Assessed, Not Assessed.
6. WHEN the app is published with no scan records THEN the system SHALL seed 5 sample scans
   spanning different categories and statuses, each with 1–2 comments, without re-seeding on
   later publishes once data exists.

## Requirement 2: Scan Queue

**User story:** As any user, I want to see active scans at a glance so I can triage or follow up.

**Acceptance criteria:**
1. WHEN a user opens the app's root URL THEN the system SHALL show the Scan Queue (it is the
   default/start screen).
2. The Scan Queue SHALL list only scans whose Status is not Completed and not Closed.
3. The list SHALL be ordered by SubmittedDate, newest first.
4. Each row SHALL show ScanNumber, Subject, Category, Status, and SubmittedDate.
5. Status SHALL render as an OutSystems UI Tag, not plain text.
6. The screen SHALL provide a search over Subject (contains match) and a filter by Status.
7. Clicking a row SHALL open Scan Details for that scan.
8. The screen SHALL be visible only to Employee, IT Agent, and IT Manager.

## Requirement 3: Scan Details

**User story:** As any user, I want to see a scan's full profile and discussion, and as an IT
Agent/Manager I want to progress its status.

**Acceptance criteria:**
1. The screen SHALL show all of the scan's fields, with Status as an OutSystems UI Tag.
2. The screen SHALL list the scan's comments in chronological order (oldest first), each with its
   author and creation date.
3. The screen SHALL let the current user add a new comment, recorded under their own identity
   with the current date/time.
4. The screen SHALL provide a control to change the scan's Status among all ScanStatus values.
5. WHEN the status is changed to Completed THEN the system SHALL set CompletedDate to the
   current date/time.
6. The screen SHALL be visible only to Employee, IT Agent, and IT Manager.

## Requirement 4: Submit Scan

**User story:** As an employee, I want to submit a new system for PQC review, either by pointing
at its source repository or by uploading its technical documentation.

**Acceptance criteria:**
1. The screen SHALL require Subject, Description, and Category.
2. WHEN the scan is saved THEN the system SHALL set SubmittedDate to now, CreatedById to the
   current user, Status to New, and SHALL generate a unique ScanNumber.
3. WHEN the scan is saved THEN the system SHALL navigate to that scan's Scan Details screen.
4. The screen SHALL offer a Scan Source choice: **Git Repository** or **Document Upload**.
5. WHEN Git Repository is chosen THEN the screen SHALL require a repository path/URL, which
   the system records on the scan for manual or future automated review. The system SHALL NOT
   claim to clone or statically scan the repository — no such engine exists in this app.
6. WHEN Document Upload is chosen THEN the screen SHALL require a file upload. For
   plain-text-compatible formats, the system SHALL attempt automatic PQC detection (Requirement
   5). For other formats (e.g. PDF, DOCX), the system SHALL store the file for manual review
   without attempting automatic detection.
7. An app menu SHALL offer Scan Queue and Submit Scan (and, once built, Dashboard) from every
   business screen.
8. The screen SHALL be visible only to Employee, IT Agent, and IT Manager.

## Requirement 5: AI-assisted PQC detection on uploaded documentation

**User story:** As an employee, when I upload a system's technical documentation, I want the app
to tell me whether the system already uses quantum-safe cryptography per the baseline framework,
without me having to read the document myself.

**Acceptance criteria:**
1. WHEN a plain-text-compatible document is uploaded THEN the system SHALL extract its text
   (best effort; up to a bounded character limit) and send it to the tenant's AI model connection
   with a prompt that lists only the exact labels already defined in the EncryptionAlgorithm,
   DigitalSignAlgorithm, KeyExchangeMethod, CertificateDetail, CryptoLibrary, and
   ComplianceRequirement static entities.
2. WHEN the AI identifies a matching label for a field THEN the system SHALL set that field on the
   scan; fields with no match SHALL be left unchanged.
3. WHEN the AI finds at least one of CRYSTALS-Kyber, CRYSTALS-Dilithium, SPHINCS+, FALCON, or
   CRYSTALS-Kyber (KEM) in use THEN the system SHALL set PQCScanResult to **Assessed**.
   Otherwise, PQCScanResult SHALL be/remain **Not Assessed**.
4. WHEN the document is a non-text format, is empty, or the AI call fails or times out THEN the
   system SHALL leave PQCScanResult as Not Assessed and SHALL still complete the save without
   blocking the user or surfacing an internal error.

## Requirement 6: Dashboard (built on request only)

**User story:** As an IT Manager, I want a single view of how many scans are open, how they
break down by category, and how long scans take to close.

**Acceptance criteria:**
1. The Dashboard SHALL show a count of open scans (Status not Completed and not Closed).
2. The Dashboard SHALL show scans broken down by Category, across all statuses, as a chart.
   The chart type (currently donut) is a presentation choice and may be changed on request.
3. The Dashboard SHALL show the average time from SubmittedDate to CompletedDate, in days,
   over scans that have a CompletedDate; WHEN no scan has a CompletedDate THEN it SHALL show
   "No completed scans yet" instead of a number.
4. The Dashboard SHALL be visible only to Employee, IT Agent, and IT Manager, and SHALL be
   reachable from the app menu.
5. This screen is built only when explicitly requested, not as part of the default build sequence.

## Non-functional / process requirements

1. Every screen SHALL be built using OutSystems UI blocks (e.g. Tag, Card, Chart, Counter);
   bare HTML layouts are not acceptable.
2. Every screen SHALL use ODC terminology in its implementation and in any Mentor instructions.
3. Each unit of work SHALL be built in its own Mentor turn, and the app SHALL NOT be published
   without the user's explicit, per-publish confirmation.
4. After the final publish of a work session, the user SHALL be given the app's runtime URL and
   told how to grant themselves an end-user role for testing (ODC Portal, Management > Govern >
   Users, Development stage).
