# Steering: PQCReady (OutSystems ODC app)

This steering doc applies to any work on the `PQCReady` app in this workspace. Read it before
sending Mentor a prompt or publishing anything for this app.

## Identifiers (don't re-discover these — ask the user only if one stops working)

- Tenant: `personal-pyocvwmt.outsystems.dev`
- App `PQCReady`: asset key `ce280fa2-144b-43ca-a206-92d23ea4e677` (Web Application)
- Portfolio: `Portfolio`, key `4f5f3680-ebd8-4bea-800a-d8450eff2994` (the tenant's main portfolio)
- Development environment: key `53cc5cc6-d078-426e-910d-061fcca003bb`
- Runtime URL (Development): `https://personal-pyocvwmt-dev.outsystems.app/PQCReady`
- AI model connection in use: `TrialClaudeHaiku4_5` (document PQC analysis only)

Full requirements/design/task history: `.kiro/specs/pqc-ready/`.

## Working agreement for this app

1. **One unit of work per Mentor turn.** One screen, one data-model change, or one scoped
   amendment per turn — not a batch of unrelated changes in one prompt.
2. **Confirm before every publish, every time.** Never publish as part of the same turn that
   built/edited something. Ask "ready to publish X?" and wait for an explicit yes.
3. **Every Mentor prompt for this app repeats these guardrails:**
   - Use OutSystems UI blocks on every screen (Tag for status, Card, Chart, Counter, Upload,
     etc.). Never bare HTML.
   - Give each screen exactly the roles it needs — Employee, IT Agent, IT Manager for every
     business screen today. Never Anonymous or Public.
   - Use ODC terminology only.
   - End the turn with a quick sanity check of what changed in that turn, not a full app audit.
4. **Reuse one Mentor session per logical task** (e.g. one session for the whole initial build,
   a fresh session for each later unrelated amendment). Close the session once its work is
   published.
5. **Roles are fixed at three:** Employee, IT Agent, IT Manager. Don't add, rename, or widen
   these without the user asking. The template's own auth-screen role is infrastructure, not an
   end-user role — leave it alone.
6. **After the last publish of a session**, give the user the runtime URL and remind them that
   opening the app needs an end-user role assigned in ODC Portal (Management > Govern > Users >
   their user > end-user roles for PQCReady > Development stage) — member/Studio access does not
   grant that automatically.

## PQC compliance baseline (CyberSecurity Malaysia framework)

Source: `CD-4-RPT-2724-PQCMigration-V1`, attached to this project. Use this mapping whenever a
scan's result needs to be judged, built, or explained — don't invent a different cutoff:

| Algorithm found | Verdict |
|---|---|
| CRYSTALS-Kyber (NIST FIPS 203), CRYSTALS-Dilithium (FIPS 204), SPHINCS+ (FIPS 205), FALCON, CRYSTALS-Kyber (KEM) | **Assessed** — quantum-safe |
| RSA, RSA-2048, ECC/ECDSA P-256, AES-256-only, TLS 1.2-only, or nothing recognisable | **Not Assessed** — pre-quantum, needs migration |

AES-256 is weakened (not broken) by Grover's algorithm; RSA/ECC are broken outright by Shor's
algorithm. Only the four NIST-selected families (plus their KEM variant) count as compliant in
this app's static entities — if a new PQC algorithm needs to be recognised later, add it as a
static-entity record first, otherwise the AI detection step has nothing to match it against.

## Known, accepted limitations (don't "fix" silently — ask first)

- **Git Repository** scan source is metadata only (path/URL). This app cannot clone or statically
  scan a code repository; that needs a separate External Library build, not a screen edit.
- **Document Upload** PQC analysis only runs for plain-text-compatible extensions (`.txt .md
  .csv .json .xml .yaml .yml .log .html`); binary formats (PDF, DOCX, etc.) are stored but not
  analysed — no document-to-text library is installed on this platform.
- Document text extraction is single-byte; non-Latin-script documents may not extract cleanly.
- The sample-data bootstrap actions (`BootstrapSystem`, `BootstrapComment`) don't emit their own
  "inserted/skipped" log lines — a platform `LogMessage` reference was broken when this was
  attempted. Only `BootstrapTimer`'s own log line is visible; verify seeding by checking the
  Scan Queue or entity data directly instead.
- `SystemID` and the generated `ScanNumber` are kept in sync/identical by design — a deliberate
  simplification from a spec that implied `SystemID` identifies the system under review rather
  than the scan record itself. Revisit only if the user asks to separate the two concepts.

## Out of scope unless the user explicitly asks

- Automated git-repository cloning/static code scanning for crypto module detection.
- Document-to-text conversion for binary formats.
- A Dashboard screen (it exists now, but only because the user asked for it — don't assume future
  apps or forks of this one should default to building it).
